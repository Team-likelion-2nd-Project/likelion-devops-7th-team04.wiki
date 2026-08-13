# [SCRUM MEETING] 2026-08-10

## Meeting Information

- **Issue:** #112
- **Category:** SCRUM MEETING
- **Author:** @jack7051105
- **Created:** 2026-08-10T00:26:21Z
- **Closed:** 2026-08-13T00:50:26Z

---

## Meeting Notes

### 일시

2026-08-10

### 참석자

김태균,장세훈,김좌형,주병호

### 안건

1. 업무 배정 및 기한 선정



### 결정 사항

1.  업무 분담 배정 

- 8/10~8/14 까지 프로젝트 초기 개발 환경 구축, 테라폼 기반 클라우드 인프라 구축, 프로젝트 문서화 진행 (일부), 유저 서비스 개발,
호텔 서비스 개발 부분 마일스톤 개발


2. terraform 작성 

### 액션 아이템

@rbsxo135 @wkdtpgns5016 / 할 일 :  정해진 마일스톤 부분 개발하기 /  2026-08-10 ~ 2026-08-14
@jack7051105 @kimjhn4188-ctrl / 할 일 : 테라폼 작성하기 /  2026-08-10


### 다음 회의

_No response_

## Comments

### @rbsxo135

진행한 테스크
- Nest.js 초기 프로젝트 생성 #34 
- DB 세팅 및 Connection #44 
- CORS 세팅 #54 

진행하지 못한 테스크
- 프론트엔드-백엔드 연결 테스트 #92 
-  github wiki 작성 #74

> Commented at: 2026-08-10T08:40:51Z

### @wkdtpgns5016

완료한 작업
- gitignore 작성 (#30)
- React 초기 프로젝트 생성 (#37)
- 챗봇서비스 디렉토리 명 수정 및 서비스 디렉토리 추가 (#121)
- MSA 간 통신 모듈 세팅 (#59)

미완료한 작업
- Swagger 자동화 세팅 (#52)

> Commented at: 2026-08-10T08:43:04Z

### @kimjhn4188-ctrl

## #120 테라폼 인프라 초기 구축 완료.

- AWS CLI 및 IAM 자격 증명 재설정
- S3 Remote Backend 구축(bootstrap)
- 환경별 백앤드 구성 및 연동(backend-config, environments)
[검증 완료]
dev 환경에서 terraform init 및 terraform validate 성공 확인 (Success! The configuration is valid

## 금일 추가적으로 해야할 작업
- DEV-43
- DEV-45
- DEV-50
- DEV-47
- DEV-53

> Commented at: 2026-08-10T08:56:01Z

### @jack7051105

### 완료한 작업

- Terraform S3 Remote Backend 연동 및 검증 ✅ [DEV-111]
- VPC / Public / Private Subnet 구성 ✅ [DEV-41]
- IGW / NAT Gateway / Route Table 구성 ✅ [DEV-41]
- ALB / EKS / DB / Redis Security Group 구성 ✅ [DEV-41]
- Terraform `fmt`, `init`, `validate`, `plan` 검증 ✅ [DEV-41]
  - `33 to add, 0 to change, 0 to destroy`

### 미완료한 작업

- Terraform `apply` 및 AWS 리소스 생성 확인 🟢 [DEV-41]
- DEV-41 Commit / Push / PR 생성 🟢 [DEV-41]
- 실습 종료 후 `terraform destroy` 🟢 [DEV-41]

[DEV-111]: https://likelion-kdt7-team4.atlassian.net/browse/DEV-111?atlOrigin=eyJpIjoiNWRkNTljNzYxNjVmNDY3MDlhMDU5Y2ZhYzA5YTRkZjUiLCJwIjoiZ2l0aHViLWNvbS1KU1cifQ
[DEV-41]: https://likelion-kdt7-team4.atlassian.net/browse/DEV-41?atlOrigin=eyJpIjoiNWRkNTljNzYxNjVmNDY3MDlhMDU5Y2ZhYzA5YTRkZjUiLCJwIjoiZ2l0aHViLWNvbS1KU1cifQ
[DEV-41]: https://likelion-kdt7-team4.atlassian.net/browse/DEV-41?atlOrigin=eyJpIjoiNWRkNTljNzYxNjVmNDY3MDlhMDU5Y2ZhYzA5YTRkZjUiLCJwIjoiZ2l0aHViLWNvbS1KU1cifQ
[DEV-41]: https://likelion-kdt7-team4.atlassian.net/browse/DEV-41?atlOrigin=eyJpIjoiNWRkNTljNzYxNjVmNDY3MDlhMDU5Y2ZhYzA5YTRkZjUiLCJwIjoiZ2l0aHViLWNvbS1KU1cifQ
[DEV-41]: https://likelion-kdt7-team4.atlassian.net/browse/DEV-41?atlOrigin=eyJpIjoiNWRkNTljNzYxNjVmNDY3MDlhMDU5Y2ZhYzA5YTRkZjUiLCJwIjoiZ2l0aHViLWNvbS1KU1cifQ
[DEV-41]: https://likelion-kdt7-team4.atlassian.net/browse/DEV-41?atlOrigin=eyJpIjoiNWRkNTljNzYxNjVmNDY3MDlhMDU5Y2ZhYzA5YTRkZjUiLCJwIjoiZ2l0aHViLWNvbS1KU1cifQ
[DEV-41]: https://likelion-kdt7-team4.atlassian.net/browse/DEV-41?atlOrigin=eyJpIjoiNWRkNTljNzYxNjVmNDY3MDlhMDU5Y2ZhYzA5YTRkZjUiLCJwIjoiZ2l0aHViLWNvbS1KU1cifQ
[DEV-41]: https://likelion-kdt7-team4.atlassian.net/browse/DEV-41?atlOrigin=eyJpIjoiNWRkNTljNzYxNjVmNDY3MDlhMDU5Y2ZhYzA5YTRkZjUiLCJwIjoiZ2l0aHViLWNvbS1KU1cifQ

> Commented at: 2026-08-10T08:56:46Z

