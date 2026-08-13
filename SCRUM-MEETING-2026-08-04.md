# [SCRUM MEETING] 2026-08-04

## Meeting Information

- **Issue:** #1
- **Category:** SCRUM MEETING
- **Author:** @rbsxo135
- **Created:** 2026-08-04T00:28:37Z
- **Closed:** 2026-08-13T00:47:51Z

---

## Meeting Notes

### 일시

2026-08-04

### 참석자

김좌형, 김태균, 장세훈, 주병호

### 안건

1. 오늘 할 일


### 결정 사항

1. Jira 구축 및 Github action 구축

2. AWS 아키텍처 구조도 1차 완성

> ECS + Lambda 구조에서 EKS 구조로 변경되도록

### 액션 아이템

Jira 구축 및 Github action 구축 - 담당자: 김태균, 장세훈
AWS 아키텍처 구조도 1차 완성 - 담당자: 김좌형, 주병호 

### 다음 회의

_No response_

## Comments

### @JooShinJung

스크럼 미팅 진행 시 참석자 별 안건에 대해 진행 사항에 대해 댓글로 남겨주세요 ~

> Commented at: 2026-08-05T00:07:49Z

### @rbsxo135

이슈 생성 관련 깃허브 액션 구축 완료

> Commented at: 2026-08-05T00:27:57Z

### @wkdtpgns5016

깃허브 프로젝트 마일스톤 생성
feat 브랜치 생성 감지 워크플로우 깃액션 구현 완료
PR 생성 감지 워크플로우 깃액션 구현 완료
issue 닫힘 감지 워코플로우 깃액션 구현 완료

> Commented at: 2026-08-05T00:28:39Z

### @jack7051105

#AWS 아키텍처 수정 및 변경 사항#

AWS 아키텍처 다이어그램 1차 수정

#주요 변경사항#

- 기존 **Amazon ECS, Container Task Group, AWS Lambda 제거**
- 생성형 AI 서비스인 **Amazon Bedrock 제거**
- 백엔드와 챗봇 실행 환경을 **Amazon EKS로 통합**
- 기존 `NAT Subnet`으로 표시된 애플리케이션 실행 영역을 `Private Application Subnet`으로 수정
- 2개의 Availability Zone에 EKS Worker Node를 분산 배치
- EKS 내부 구성을 다음과 같이 설계
  - Ingress
  - AWS Load Balancer Controller
  - Backend Service / Backend Pod
  - Chatbot Service / Chatbot Pod
  - Managed Node Group
  - HPA 기반 Auto Scaling
- 일반 백엔드는 CPU Node Group에서 실행하도록 구성
- 챗봇은 Chatbot Pod 내부에서 자체 LLM 또는 경량 모델을 직접 실행하도록 변경
- 기존 Lambda와 Bedrock의 챗봇 처리 역할을 Chatbot Pod가 담당하도록 수정
- Amazon ECR은 Backend 및 Chatbot 컨테이너 이미지 저장소로 유지
- GitLab Runner를 제거하고 GitHub Actions Runner 기반 CI/CD 구조로 변경
- CI/CD 흐름을 `GitHub Actions → ECR → EKS`로 수정
- RDS, DynamoDB, S3 Vector Store, S3 Logging, CloudWatch는 유지
- 기존 ECS 및 Lambda와 연결된 서비스의 연결 대상을 EKS의 Backend Pod와 Chatbot Pod로 변경

#변경된 주요 트래픽 흐름#

- 일반 API  
  `CloudFront → ALB → EKS Ingress → Backend Service → Backend Pod → RDS`

- 챗봇  
  `CloudFront → ALB → EKS Ingress → Chatbot Service → Chatbot Pod`
  - DynamoDB: 챗봇 세션 저장
  - S3 Vector Store: RAG 및 호텔 정보 검색
  - Chatbot Pod: 자체 LLM 또는 경량 모델 추론

- CI/CD  
  `GitHub Repository → GitHub Actions Runner → ECR → EKS`

위 내용을 기준으로 EKS 기반 AWS 아키텍처 다이어그램 1차 수정 완료.

> Commented at: 2026-08-05T00:31:14Z

### @kimjhn4188-ctrl

**주요 진행 사항: 아키텍처 구조 변경, 검토** 
1. 기존 1차 프로젝트 아키텍처 ECS, Bedrock,  Lamda 제거. 
2. ECS와 Fargate 중심의 serverless 구조-> EKS Cluster (Worker node1+Worker node2+backend pod+chatbot pod) 중심으로 구조 변경.

-> 기존 Bedrock, lamda 의 챗봇 처리 역할을 EKS Cluster의 chatbot pod가 담당하게됨.
-> 기존 Bedrock, lamda와 연결되어 있던 ECR은 Chatbot 컨테이너의 이미지 저장소로 유지.

> Commented at: 2026-08-05T00:45:54Z

