# 01. IAM & AWS CLI

> IAM = Identity and Access Management. **글로벌 서비스**(리전 없음)

## 1. 사용자 & 그룹
| 요소 | 설명 |
|---|---|
| 루트 계정 | 계정 생성 시 기본으로 만들어짐. 계정 초기 설정 외엔 **사용·공유 금지** |
| User | 조직 내 실제 사람 1명 = AWS User 1개 |
| Group | User만 담을 수 있음. **그룹 안에 그룹 불가** |

- User는 그룹에 속하지 않아도 되고, **여러 그룹에 동시에** 속할 수 있음.

## 2. 권한 & 정책(Policy)
- User/Group에 **JSON 문서(정책)** 를 붙여 권한 정의.
- **최소 권한 원칙**: 필요한 것 이상은 주지 않음.
- **상속**: 그룹에 붙인 정책은 그룹 내 모든 User에게 적용. 여러 그룹에 속하면 모두 합쳐짐.
- **인라인 정책**: 그룹 없이 User 한 명에게만 직접 붙이는 정책.

### 정책 구조
| 필드 | 필수 | 설명 |
|---|---|---|
| Version | O | 정책 언어 버전. 항상 `"2012-10-17"` |
| Id | | 정책 식별자 |
| Statement | O | 문장 1개 이상 |
| └ Sid | | 문장 식별자 |
| └ Effect | O | `Allow` / `Deny` |
| └ Principal | | 정책이 적용되는 계정/사용자/역할 |
| └ Action | O | 허용·거부할 작업 목록 (예: `ec2:Describe*`) |
| └ Resource | O | 작업 대상 리소스 목록 |
| └ Condition | | 정책이 적용되는 조건 |

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "ec2:Describe*",
    "Resource": "*"
  }]
}
```

## 3. 계정 보호
### 비밀번호 정책
- 최소 길이 설정
- 문자 종류 강제: 대문자 / 소문자 / 숫자 / 특수문자
- IAM User가 직접 비밀번호를 바꿀 수 있게 허용
- 일정 기간 후 변경 강제(만료)
- 이전 비밀번호 재사용 금지

### MFA (Multi Factor Authentication)
- MFA = **아는 것(비밀번호) + 가진 것(보안 장치)**
- 장점: 비밀번호가 털려도 계정은 안전.
- 루트 계정과 IAM User 모두 보호 대상.

| MFA 장치 | 예시 | 특징 |
|---|---|---|
| 가상 MFA | Google Authenticator, Authy | 휴대폰 앱. 한 기기에 여러 토큰 |
| U2F 보안 키 | YubiKey | 키 하나로 루트·여러 IAM User 지원 |
| 하드웨어 키 Fob | Gemalto | 물리 토큰 |
| GovCloud용 키 Fob | SurePassID | AWS GovCloud(US) 전용 |

## 4. AWS 접근 방법
| 방법 | 보호 수단 |
|---|---|
| Management Console | 비밀번호 + MFA |
| CLI | Access Key |
| SDK (코드) | Access Key |

- **Access Key**: 콘솔에서 발급, 각 User가 직접 관리. **비밀번호처럼 절대 공유 금지**
  - Access Key ID ≈ 아이디
  - Secret Access Key ≈ 비밀번호
- **CLI**: 터미널 명령으로 AWS 퍼블릭 API 직접 호출, 스크립트 자동화. 오픈소스
- **SDK**: 언어별 라이브러리(Java, Python, JS, Go …), 애플리케이션에 내장. AWS CLI도 Python SDK 기반

## 5. IAM Role (서비스용 역할)
- AWS **서비스**가 사용자 대신 작업하려면 권한이 필요 → **IAM Role** 로 부여.
- 대표 예: **EC2 인스턴스 역할**, Lambda 함수 역할, CloudFormation 역할

## 6. 보안 도구
| 도구 | 범위 | 내용 |
|---|---|---|
| Credentials Report | **계정** 단위 | 모든 User와 자격 증명 상태 목록 |
| Access Advisor | **User** 단위 | 부여된 서비스 권한 + 마지막 사용 시각 → 안 쓰는 권한 정리 |

## 7. 모범 사례
- 루트 계정은 계정 설정 때만 사용
- 실제 사람 1명 = AWS User 1개
- User는 그룹에 넣고, **권한은 그룹에** 부여
- 강력한 비밀번호 정책 + MFA 강제
- AWS 서비스에는 **Role** 로 권한 부여
- 프로그래밍 접근(CLI/SDK)엔 Access Key 사용
- Credentials Report & Access Advisor로 권한 감사
- **IAM User와 Access Key는 절대 공유 금지**

## 한눈에 요약
| 키워드 | 한 줄 |
|---|---|
| Users | 실제 사람과 매핑, 콘솔 비밀번호 보유 |
| Groups | User만 포함 |
| Policies | User/Group 권한을 정의한 JSON |
| Roles | EC2 등 AWS 서비스용 |
| Security | MFA + 비밀번호 정책 |
| CLI / SDK | 명령줄 / 프로그래밍 언어로 AWS 관리 |
| Access Keys | CLI·SDK 접근용 키 |
| Audit | Credentials Report & Access Advisor |

## 시험 키워드 → 정답
- "EC2가 S3에 접근" → **IAM Role(인스턴스 역할)**, Access Key를 EC2에 저장 X
- "모든 사용자의 자격 증명 상태 감사" → **Credentials Report**
- "User가 안 쓰는 권한 찾기" → **Access Advisor**
- "비밀번호 유출돼도 계정 보호" → **MFA**
- "그룹 안에 그룹?" → **불가**
