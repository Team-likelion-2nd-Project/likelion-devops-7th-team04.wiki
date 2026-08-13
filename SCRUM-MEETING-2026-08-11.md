# [SCRUM MEETING] 2026-08-11

## Meeting Information

- **Issue:** #134
- **Category:** SCRUM MEETING
- **Author:** @rbsxo135
- **Created:** 2026-08-11T00:42:17Z
- **Closed:** 2026-08-13T00:50:45Z

---

## Meeting Notes

### 일시

2026-08-11

### 참석자

김좌형, 김태균, 장세훈, 주병호

### 안건

1. 어제 18시 이후 진행한 작업
2. 오늘 할 일


### 결정 사항

1. 18시 이후 진행된 작업

- Swagger 작업(docs 문서 작업 및 세팅) #130 
- 프론트엔드-백엔드 테스트 #133 
- github wiki 작성 40% #74 
- 네트워크 및 보안 기반 인프라 구축 (VPC & Security) #33 
- DB 전용 EC2 인스턴스 프로비저닝 #35 

2. 오늘 할 일

- Milestone - 테라폼 기반 클라우드 인프라 구축 이어서 진행
- 유저 서비스 개발 시작: #24 #25 
- 호텔 서비스 개발 시작: #62 #29 

### 액션 아이템

- [ ] @rbsxo135  —  호텔 서비스 개발 시작: #62 #29
- [ ] @wkdtpgns5016   —  유저 서비스 개발 시작: #24 #25 
- [ ] @jack7051105 @kimjhn4188-ctrl — Milestone - 테라폼 기반 클라우드 인프라 구축 이어서 진행


### 다음 회의

_No response_

## Comments

### @JooShinJung

4팀은 팀원들과 함께 고민하고 협의하여 실제 현업에서 쓰는 툴을 새롭게 도입하는 모습, 정말 인상적입니다.
이런 시도 자체가 이미 훌륭한 기술적 도전이자, 채용 담당자에게 깊은 실무 진정성을 보여주는 강력한 무기가 됩니다.
여러분의 이런 소중한 경험이 포트폴리오에서 더욱 빛날 수 있도록 2가지 팁을 전달해 드립니다.

툴 활용법: 다재다능한 기능 중 '핵심'에 집중하기
실무 툴은 기능이 매우 방대합니다.
모든 기능을 쓰려 하기보다는 우리 팀의 체계적인 협업을 보여주는 핵심 기능 위주로 밀도 있게 설정해 보세요.

EX) 칸반 보드(Kanban Board) 활용 예시
일감 처리 대시보드, 스프린트 단위 일정, Due Date(기한), 담당자 지정, Git Branch 연동 등 핵심 흐름을 유기적으로 연결해 보는 것을 추천합니다.

GitHub 가독성 개선 (포트폴리오 가치 UP)
GitHub 작성 내역은 채용 담당자에게 직접 보여지는 실전 포트폴리오가 됩니다.
이슈를 생성하거나 스크럼 미팅을 마감할 때, 해당 마일스톤에 포함된 세부 일감을 이슈 티켓 본문에 명확히 작성해 주세요.
가독성이 높아지면 여러분의 고민과 노력이 타인에게도 훨씬 잘 전달됩니다.
작은 기록의 차이가 포트폴리오의 퀄리티를 만듭니다. 모두 화이팅입니다! 🔥

> Commented at: 2026-08-11T01:13:30Z

### @rbsxo135

완료한 이슈

- #62 
- #25 
- #143 
- #147 
- #47 

마무리하지 못 한 이슈
- #74 

내일 진행해야 할 이슈
- 호텔 관련 백엔드 완성: #57 #32 #58 
- 호텔 프론트 개발 진행 시작

> Commented at: 2026-08-11T08:09:45Z

### @jack7051105

완료한 작업

1. [DEV-57]  IAM 권한 명세 및 현재 Terraform 코드 비교/점검
2. EKS Node Role에 CloudWatchAgentServerPolicy 추가
3. DEV-57의 Chatbot / CI-CD Role은 실제 Resource ARN 필요로 보류
4. DEV-37 백엔드 CI Workflow 1차 구성
    -npm ci
    -Lint / Test 실행
    -NestJS 7개 서비스 Build 검증
5. 백엔드 7개 서비스 Build 정상 성공 확인
6. .github/workflows/backend-ci-cd.yml 작성 및 DEV-37 브랜치에 작업 보관


확인된 이슈

1. Backend Lint: 218 errors / 8 warnings
2. Backend Test: 9 failed / 6 passed
3. 기존 Backend 코드 문제이므로 DEV-37에서는 Lint/Test를 임시 non-blocking 처리
4. DEV-57은 DEV-47/50의 실제 Resource ARN 필요
5. DEV-37 CD는 DEV-46의 ECR / EKS / ArgoCD 구축 후 진행 필요

다음 작업

1. DEV-47 / DEV-50 Merge 후 DEV-57 재개
2. Chatbot / CI-CD IAM Permission Policy 완성
3. DEV-57 validate / plan 검증 후 PR → infra
4. 이후 DEV-46 ECR / EKS / ALB Controller / ArgoCD 구축
5. DEV-46 완료 후 DEV-37 CD(ECR Push → ArgoCD → EKS) 마무리

[DEV-57]: https://likelion-kdt7-team4.atlassian.net/browse/DEV-57?atlOrigin=eyJpIjoiNWRkNTljNzYxNjVmNDY3MDlhMDU5Y2ZhYzA5YTRkZjUiLCJwIjoiZ2l0aHViLWNvbS1KU1cifQ

> Commented at: 2026-08-11T08:17:24Z

### @wkdtpgns5016

개발 완료한 이슈
- #24 
- #25 
- #31 
- #98 

마무리하지 못한 이슈
- #42 
- #144 

내일 진행해야 할 이슈 - 웹 페이지 구현 (프론트엔드)
- #45 
- #48 
- #49 

마무리하지 못한 이슈에 대해서는
내일 스크럼 미팅 전까지 마무리 해오도록 하겠습니다.

> Commented at: 2026-08-11T08:19:25Z

### @kimjhn4188-ctrl

# 금주 담당 이슈

- #41 (병호, 좌형 공동 작업) -> 2026/08/10 에 완료
- #132  -> 완료.
- #135  -> 완료.
- #141  -> 완료.
- #149  -> 완료.
- #46  -> branch만 생성해둠. 08/11 저녁~ 08/12 오전 중까지 완료 예정.
- #27  -> 되도록 2026/08/13 중으로 완료. Dead line 2026/08/14 오전 11시

# ⭐오늘 진행한 작업 요약. 

**1. DEV-43 DB 전용 EC2 인스턴스 프로비저닝 완료** 
- MariaDB EC2 구축: Private Subnet 내 MariaDB 데이터베이스 전용 EC2 인스턴스 프로비저닝
- 보안그룹 설정: EKS 및 애플리케이션 계층에서만 DB 포트(3306)로 접근 가능하도록 Security Group 제어
- CloudWatch 연동 준비: 시스템 메트릭 및 로그 수집을 위한 CloudWatch Agent 및 IAM Instance Profile 구성 기반 마련
- 검증 & PR: dev 환경 연동 후 terraform apply 테스트 및 PR 머지 완료
------------------------------------------------------------------
**2. DEV-45 ElastiCache (Redis) 클러스터 구축 완료** 
- 캐시 레이어 세팅: Private Subnet 영역에 세션 및 캐시 저장용 AWS ElastiCache for Redis 클러스터 구축
- 네트워크 및 보안: Subnet Group 지정 및 백엔드/EKS 노드에서만 접근 가능하도록 Redis 전용 포트(6379) 보안그룹 연동
- 검증 & PR: dev 환경 연동 후 terraform apply 테스트 및 PR 머지 완료
---------------------------------------------------------------------
**3. DEV-47 프론트엔드 배포 및 CDN 인프라 구축 완료** 
- S3 버킷: React 정적 웹 호스팅용 S3 버킷 구축
- CloudFront & ACM: 글로벌 CDN 연동 및 SSL/TLS 인증서 설정
- PR & Merge: GitHub 이슈 번호(#40) 매핑 및 infra 브랜치 PR 머지 완료
--------------------------------------------------------------------------
**4. DEV-50 AI 챗봇 전용 데이터 인프라 구축 완료** 
- ai_data 모듈 작성: infra/terraform/modules/ai_data 생성
- DynamoDB: AI 챗봇 대화 세션/히스토리 저장용 테이블(team04-dev-chat-history) 생성 (PK: SessionId, SK: CreatedAt)
- S3 Vector Store: 벡터 데이터 및 임베딩 문서 저장용 버킷 생성 및 퍼블릭 액세스 전면 차단
- 검증 & PR: dev 환경 연동 후 terraform apply 테스트 및 PR 머지 완료
------------------------------------------------------------------------
**5. DEV-57 IAM 연동용 정보 공유 (병호 님께 전달 완료)**
- 완성된 DEV-43, DEV-45, DEV-47, DEV-50 모듈의 Output 명칭(DynamoDB ARN, S3 Bucket ARN, CloudFront ID 등)을 정리하여 팀원 IAM 모듈 연동용 데이터 공유
--------------------------------------------------------------------------
# 😂 2026/08/11까지  테라폼 기반 클라우드 인프라 구성 완료 예정이였으나 terraform destroy 과정에서 걸리는 시간이 점점 배로 불어나는 중. 
"DEV-53-모니터링-구축-CloudWatch" 해당 이슈만 완료하면 담당 인프라 구성은 완료. 08/11~08/12 오전 중에 완료 예정.
08/12 오후 1시 부터는 CI/CD 이슈를 진행 하는 것이 목표.

> Commented at: 2026-08-11T08:40:32Z

