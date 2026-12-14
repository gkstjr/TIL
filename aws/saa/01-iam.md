# 01. IAM & 계정 관리

## IAM 기본 구성
| 요소 | 설명 |
|---|---|
| 루트 사용자 | 계정 생성 시 만들어지는 최고 권한 계정. MFA 걸고 일상 작업엔 쓰지 않음 |
| User | 사람 한 명(또는 애플리케이션)에 대응하는 영구 자격 증명 |
| Group | User 묶음. 정책을 그룹에 붙여 권한 관리. 그룹 안에 그룹은 불가 |
| Role | 임시 자격 증명을 받는 "역할". EC2, Lambda 같은 서비스나 다른 계정이 맡음(AssumeRole) |
| Policy | 권한을 정의한 JSON 문서. User/Group/Role에 붙임 |

- IAM은 **글로벌 서비스**라 리전이 없음.
- **최소 권한 원칙**: 필요한 권한만 부여.

## 정책(Policy)
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject"],
    "Resource": "arn:aws:s3:::my-bucket/*",
    "Condition": { "IpAddress": { "aws:SourceIp": "1.2.3.4/32" } }
  }]
}
```
- **평가 순서**: 명시적 Deny > 명시적 Allow > 기본 Deny(암묵적 거부)
- **자격 증명 기반 정책**: User/Group/Role에 붙임
- **리소스 기반 정책**: S3 버킷 정책처럼 리소스에 붙임. `Principal`로 누가 접근하는지 지정
- **권한 경계(Permission Boundary)**: User/Role이 가질 수 있는 최대 권한의 상한선

## STS & Role
- STS(Security Token Service)가 Role을 맡을 때 **임시 자격 증명**(Access Key + Secret + Session Token) 발급.
- EC2에 Access Key를 넣지 말고 **Instance Profile(Role)** 을 붙임.
- **교차 계정 접근**: B 계정의 Role을 A 계정 사용자가 AssumeRole.
- **자격 증명 페더레이션**: 외부 IdP(SAML, OIDC) 사용자가 Role을 맡아 AWS 접근.

## 멀티 계정 관리
| 서비스 | 설명 |
|---|---|
| Organizations | 여러 계정을 하나로 묶음. 통합 결제, OU(조직 단위) 구조 |
| SCP | OU/계정에 거는 권한 **상한선**. 권한을 주진 않고 제한만 함. 관리 계정에는 적용 안 됨 |
| IAM Identity Center | (구 AWS SSO) 여러 계정에 한 번 로그인으로 접근 |
| Control Tower | 모범 사례 기반 멀티 계정 환경을 자동 구성 |

## 보안 도구
- **MFA**: 루트와 권한 높은 사용자에게 필수
- **IAM Credential Report**: 계정 단위, 모든 사용자의 자격 증명 상태
- **IAM Access Advisor**: 사용자 단위, 서비스별 마지막 사용 시각 → 안 쓰는 권한 제거
- **IAM Access Analyzer**: 외부에 공유된 리소스 탐지

## 헷갈리는 비교
| 구분 | SCP | IAM 정책 | 권한 경계 |
|---|---|---|---|
| 적용 대상 | 계정/OU | User/Group/Role | User/Role |
| 권한 부여 | X (제한만) | O | X (상한만) |

→ 실제 권한 = SCP ∩ 권한 경계 ∩ IAM 정책 (교집합)

## 시험 키워드 → 정답
- "EC2가 S3에 접근" → **IAM Role(Instance Profile)**, Access Key 저장 X
- "다른 계정 리소스 접근" → **교차 계정 Role + AssumeRole**
- "여러 계정에서 특정 서비스 사용 금지" → **Organizations + SCP**
- "여러 계정 통합 결제 / 볼륨 할인" → **Organizations 통합 결제**
- "회사 AD 계정으로 AWS 로그인" → **IAM Identity Center** 또는 SAML 페더레이션
- "안 쓰는 권한 찾기" → **IAM Access Advisor**
- "모든 사용자 자격 증명 감사" → **Credential Report**
