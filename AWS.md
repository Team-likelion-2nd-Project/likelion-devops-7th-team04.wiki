# Infrastructure Diagram

![AWS Infrastructure Architecture](https://github.com/Team-likelion-2nd-Project/likelion-devops-7th-team04/blob/develop/docs/images/Hotel-Reservation-Web-Service-architecture.png)

# 구성요소 명세
| AWS 서비스 | 역할 | 선택 이유 | 검토한 대안 | 비고 |
| --- | --- | --- | --- | --- |
| **CloudFront** | CDN | 정적 프론트엔드 캐싱 + 글로벌 가속, S3 프론트엔드 버킷을 OAC로 보호하며 배포 | - | 커스텀 도메인(`www.team04hotel.kro.kr`) alias 연결 |
| **Internet Gateway** | Gateway | Public 서브넷 인터넷 출입구 | - | - |
| **ALB** | 웹 트래픽 분산 | AWS Load Balancer Controller가 Ingress 기반으로 동적 생성, L7 라우팅 | 정적 Terraform 리소스로 직접 생성 | IRSA로 인증(OIDC), Access Log를 S3로 전달 |
| **NAT Gateway** | Gateway | Private App 서브넷(EKS 노드)이 외부(ECR/패키지 등)로 나가기 위한 경로 | - | **Private Data 서브넷은 의도적으로 제외** (3-tier 격리, NAT 라우트 없음) |
| **VPC Endpoint (S3 Gateway)** | S3 전용 사설 경로 | Private Data 서브넷 완전 격리 후에도 MariaDB EC2가 `dnf install` 등 패키지 설치 가능하게 함 | NAT를 그대로 열어둠 | Gateway 타입이라 비용 없음 |
| **EKS** | Compute (컨테이너 오케스트레이션) | 마이크로서비스 구조(8개 백엔드 서비스)를 컨테이너로 운영 | ECS | Fargate + 전용 EC2 노드그룹(api-gateway) + GPU 노드그룹(챗봇) **하이브리드 구성** |
| ㄴ EKS Fargate | 대부분 백엔드 서비스 실행 | 서버 관리 부담 없이 pod 단위 과금 | EC2 관리형 노드그룹 | DaemonSet 계열 도구(Fluent Bit 등) 사용 제약 있음 |
| ㄴ api-gateway 전용 EC2 노드그룹 | api-gateway/n8n 실행 | Fargate에서 이미지 pull이 느리고(레이어 캐시 미공유) 모니터링 지표 수집이 불안정해서 이전 | Fargate 유지 | Cluster Autoscaler로 관리 |
| ㄴ GPU 노드그룹 | 챗봇(Ollama) 추론 | Fargate가 GPU를 지원하지 않음 | - | 비용 큰 자원이라 필요시에만 desired_size 조정 |
| **EC2 (MariaDB)** | 웹서비스 DB | 학습/비용 목적으로 직접 구성 | **RDS**, Aurora | Private Data 서브넷, EBS 볼륨에 데이터 저장 |
| **ElastiCache (Redis)** | 세션/캐시 | 관리형 캐시 서비스로 운영 부담 최소화 | EC2에 직접 설치 | Private Data 서브넷 |
| **Self-hosted GitHub Runner (EC2)** | CI/CD 빌드·배포 | 계정 SCP가 GitHub-hosted runner의 OIDC(`AssumeRoleWithWebIdentity`)를 차단해서 우회 | GitHub-hosted Runner + OIDC | Instance Profile로 ECR push/S3 배포 권한 직접 부여 |
| **Ollama (self-hosted, EKS)** | 챗봇 생성형 AI 모델 서빙 | 자체 호스팅으로 운영 | **Bedrock** | GPU 노드그룹에서 실행, `qwen2.5:7b-instruct` 모델 |
| **n8n** | 챗봇 요청 오케스트레이션 | 챗봇 요청을 llm-service로 라우팅하는 워크플로우 도구 | 백엔드 코드에서 직접 처리 | api-cpu 노드그룹에서 실행 |
| **ECR** | 컨테이너 이미지 저장 | EKS/self-hosted runner에서 쓰는 이미지 저장소 | - | 백엔드 서비스별 + AI 파이프라인용 리포지토리 |
| **S3 (Front Web)** | 정적 프론트엔드 호스팅 | 비용 효율적, CloudFront 캐싱과 결합 | EC2 인스턴스 | OAC로 CloudFront만 접근 허용 |
| **S3 Vectors** | RAG 챗봇 벡터 DB | 임베딩 검색을 위한 벡터 저장/쿼리 | (초기엔 Neptune 그래프 DB도 같이 구축했으나 **실제 사용 안 해 제거함**) | `awscc` 프로바이더 사용 (신규 서비스) |
| **S3 (Logging)** | CloudFront/ALB 액세스 로그 저장 | Lifecycle Rule로 오래된 로그 자동 삭제 | EC2에서 bash 스크립트로 외부 전송 | CloudFront는 ACL, ALB는 버킷 정책으로 각각 권한 부여 방식이 다름 |
| **DynamoDB** | 챗봇 세션/대화 이력 저장 | 세션 데이터 저장에 부담 없는 확장성 | - | `ChatSessions`(세션당 1행), `ChatMessages`(대화 append-only) |
| **CloudWatch** | 모니터링 | AWS 표준 모니터링, EC2/EKS 지표 시각화 | EC2 직접 접속 모니터링 | Container Insights(Fargate 대응), HPA 대시보드, SNS 알람 연동 |
| **IAM / OIDC (IRSA·Pod Identity)** | 서비스별 세분화된 AWS 권한 부여 | 고정 액세스 키 없이 최소 권한 원칙 적용 | 고정 IAM 사용자 키 | ALB Controller는 IRSA, 나머지 대부분은 Pod Identity |

# 비용 추정

| 서비스 | prod 사양 | 월 예상(USD) | dev 대비 |
| --- | --- | --- | --- |
| **EKS 클러스터** (control plane) | 동일 | ≈ 73.00 | 동일 |
| **GPU 노드그룹** | `g4dn.xlarge` × **2대** (desired_size=2) | ≈ **767.96** | dev(1대, $383.98)의 **2배** — 수직 확장 대신 수평 확장 선택 |
| **api-gateway 전용 노드그룹** | `t3.large` × **3대** (dev: `t3.medium`×2) | ≈ **182.21** | dev($60.74) 대비 **3배** — HPA 부하테스트 병목 대응 |
| **EKS Fargate** | 구조 동일 | ≈ 30~50 (추정) | 큰 변화 없음 |
| **NAT Gateway** | × 2, 동일 | ≈ 65.70+ | 동일 (실 트래픽 늘면 데이터 처리비만 증가) |
| **VPC Endpoint (S3)** | Gateway 타입 | $0 | 동일 |
| **ALB** | 동일 | ≈ 16.43+ | 동일 |
| **MariaDB EC2** | `t3.small` + 루트 20GB + **영구 데이터 볼륨 20GB** (신규) | ≈ 18.38 | dev($9.19) 대비 2배 — 스펙업 + 볼륨 하나 더 생김 |
| **Redis** | `cache.t3.small` | ≈ 24.82 | dev($12.41) 대비 2배 |
| **GitHub Runner EC2** | prod 전용 `t3.medium` 별도 존재 | ≈ 32.77 | **dev 러너랑 별개로 하나 더** (둘 다 켜져있으면 총 2대분 과금) |
| **S3 (frontend/logging/vectors + DB Seed)** | 신규 시딩 버킷 추가 | ≈ 3~4 | 소폭 증가 |
| **CloudFront / ECR / DynamoDB** | 구조 동일, 리소스만 분리 | ≈ 5~8 | 큰 변화 없음 |
| **CloudWatch** | 노드 수 늘어서 지표량 증가 | ≈ 20~30 | 소폭 증가 |
| **합계 (GPU 2대 기준)** |  | **≈ $1,250~1,300** | dev(≈$715)의 **약 1.8배** |
