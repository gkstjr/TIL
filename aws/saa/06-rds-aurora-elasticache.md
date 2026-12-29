# 06. RDS + Aurora + ElastiCache

> 🚧 진행 중: RDS · Aurora까지 정리. 백업·복원, 보안, RDS Proxy, ElastiCache는 이어서 정리 예정

## 1. RDS 개요
- RDS = Relational Database Service. SQL을 쓰는 DB의 **관리형 서비스**
- 지원 엔진: PostgreSQL, MySQL, MariaDB, Oracle, MS SQL Server, IBM DB2, **Aurora**(AWS 자체 DB)

### EC2에 직접 DB 설치 대비 장점
- 프로비저닝, OS 패치 자동화
- 지속 백업 + **특정 시점 복원(Point in Time Restore)**
- 모니터링 대시보드
- 읽기 성능용 **Read Replica**
- 재해 복구용 **Multi-AZ**
- 업그레이드용 유지 관리 기간(Maintenance Window)
- 수직·수평 확장
- 스토리지는 EBS 기반
- ⚠️ 단, 인스턴스에 **SSH 접속 불가**

## 2. 스토리지 Auto Scaling
- 남은 저장 공간이 부족하면 RDS가 **자동으로 스토리지 확장**
- **최대 스토리지 임계값(Maximum Storage Threshold)** 을 꼭 설정
- 자동 확장 조건 (모두 충족 시)
  - 남은 공간 < 할당량의 **10%**
  - 저공간 상태가 **5분 이상** 지속
  - 마지막 수정 후 **6시간** 경과
- 워크로드 예측이 어려운 앱에 유용. 모든 RDS 엔진 지원

## 3. Read Replica vs Multi-AZ
| 구분 | Read Replica | Multi-AZ |
|---|---|---|
| 목적 | **읽기 확장** | **재해 복구(가용성)** |
| 복제 방식 | **비동기(ASYNC)** → 최종 일관성 | **동기(SYNC)** |
| 개수 | 최대 **15개** | Standby 1개 |
| 위치 | 같은 AZ / 다른 AZ / **다른 리전** | 다른 AZ |
| 읽기 처리 | O (SELECT만) | X (Standby는 대기만) |
| 연결 | 앱이 Replica 연결 문자열로 변경 필요 | **DNS 이름 하나**로 자동 장애 조치 |
| 기타 | 독립 DB로 **승격(promote)** 가능 | 확장 용도로는 안 씀 |

- Read Replica 활용 예: 운영 DB는 그대로 두고, Replica를 만들어 **리포팅·분석 쿼리**를 돌림 → 운영 영향 없음
- **네트워크 비용**: AZ 간 데이터 전송은 원래 유료지만, **같은 리전 내 Read Replica 복제는 무료**. 다른 리전은 유료
- Multi-AZ 장애 조치 상황: AZ 장애, 네트워크 장애, 인스턴스·스토리지 장애 → 앱 수정 없이 Standby로 전환
- Read Replica도 Multi-AZ로 구성 가능

### Single-AZ → Multi-AZ 전환
- **무중단**: DB 중지 없이 콘솔에서 "수정(modify)" 클릭만
- 내부 동작: 스냅샷 생성 → 다른 AZ에 스냅샷으로 새 DB 복원 → 두 DB 간 동기 복제 시작

## 4. RDS Custom
- **Oracle, MS SQL Server** 전용. OS와 DB를 직접 커스터마이징 가능한 관리형 DB
- 하위 EC2에 **SSH / SSM Session Manager** 로 접근해 설정 변경, 패치 설치, 네이티브 기능 활성화
- 커스터마이징 전 **자동화 모드(Automation Mode) 비활성화**, 미리 스냅샷 권장

| RDS | RDS Custom |
|---|---|
| DB와 OS 전부 AWS가 관리 | OS·DB에 **전체 관리자 권한** |

## 5. Aurora
- AWS 자체 기술(오픈소스 X). **MySQL, PostgreSQL 호환** → 기존 드라이버 그대로 사용
- 성능: RDS MySQL 대비 **5배**, RDS PostgreSQL 대비 **3배**
- 스토리지: **10GB 단위로 자동 증가, 최대 256TB**
- Replica 최대 **15개**, 복제 지연 **10ms 미만**
- 장애 조치가 즉시 이뤄짐. 기본이 고가용성(HA)
- 비용은 RDS보다 **약 20% 비쌈**, 대신 효율적

### 고가용성 구조
- **3개 AZ에 데이터 6벌** 저장
  - 쓰기: 6개 중 **4개**만 있으면 됨
  - 읽기: 6개 중 **3개**만 있으면 됨
- P2P 복제로 자가 치유(Self Healing), 수백 개 볼륨에 스트라이핑
- 쓰기는 **Master 1개**만 담당, **30초 이내** 자동 장애 조치
- Master + Read Replica 최대 15개가 읽기 처리, 리전 간 복제 지원

### DB 클러스터 엔드포인트
| 엔드포인트 | 역할 |
|---|---|
| Writer Endpoint | 항상 Master를 가리킴 (장애 조치돼도 그대로) |
| Reader Endpoint | Replica들에 **연결 로드 밸런싱** |
| Custom Endpoint | 일부 인스턴스만 묶음 (예: 고사양 Replica에서 분석 쿼리). 정의하면 보통 Reader Endpoint는 안 씀 |

- **Replica Auto Scaling**: 읽기 요청이 많아져 CPU가 오르면 Replica 자동 추가 → Reader Endpoint에 포함

### Aurora 주요 기능
- 자동 장애 조치, 백업·복구, 격리·보안, 규정 준수
- 버튼 하나로 확장, **무중단 자동 패치**, 고급 모니터링
- **Backtrack**: 백업 없이 원하는 시점으로 데이터 되돌리기

### Aurora Serverless
- 실제 사용량에 따라 DB 생성·**자동 확장**
- **간헐적·예측 불가** 워크로드에 적합, 용량 계획 불필요
- **초 단위 과금** → 비용 효율적일 수 있음

### Global Aurora
| 방식 | 내용 |
|---|---|
| Cross Region Read Replica | 재해 복구용, 구성 간단 |
| **Aurora Global Database** (권장) | Primary 리전 1개(읽기/쓰기) + 보조 리전 최대 **10개**(읽기 전용) |

- 보조 리전당 Read Replica 최대 **16개**, 복제 지연 **1초 미만** → 지연 시간 감소
- 다른 리전 승격(재해 복구) 시 **RTO 1분 미만**

### Aurora Machine Learning
- **SQL로** ML 예측 결과를 앱에 추가. ML 경험 불필요
- 연동: **SageMaker**(모든 ML 모델), **Comprehend**(감정 분석)
- 활용: 사기 탐지, 광고 타겟팅, 감정 분석, 상품 추천

### Babelfish for Aurora PostgreSQL
- Aurora PostgreSQL이 **MS SQL Server 명령(T-SQL)** 을 이해하게 해줌
- SQL Server 기반 앱을 코드 변경 거의 없이 Aurora PostgreSQL에서 사용
- DB 마이그레이션(AWS SCT, DMS) 후에도 같은 앱 사용 가능

## 시험 키워드 → 정답
- "읽기 부하 분산 / 분석 쿼리를 운영 DB와 분리" → **Read Replica**
- "AZ 장애 대비, 자동 장애 조치" → **Multi-AZ**
- "같은 리전 Replica 복제 비용" → **무료**
- "DB 중지 없이 Multi-AZ 전환" → **수정(modify)만으로 가능**
- "스토리지 자동 증설" → **Storage Auto Scaling** (최대 임계값 설정)
- "Oracle/SQL Server인데 OS 접근 필요" → **RDS Custom**
- "예측 불가·간헐적 워크로드, 용량 계획 X" → **Aurora Serverless**
- "리전 장애 대비, RTO 1분 미만" → **Aurora Global Database**
- "특정 Replica에서만 분석 쿼리" → **Aurora Custom Endpoint**
- "백업 없이 특정 시점으로 되돌리기" → **Aurora Backtrack**
- "SQL Server 앱을 Aurora로" → **Babelfish**
