# AWS 6대 원칙

| 원칙 | 우리 아키텍처 적용 내용 | 보완 필요·리스크 |
| --- | --- | --- |
| **운영 우수성**(Operational Excellence) | 3-tier 구성(Public/Private App/Private Data)으로 계층 분리. Terraform으로 인프라 코드화, GitHub Actions(self-hosted runner)로 CI/CD 자동화. dev/prod 환경을 완전히 분리해 실험과 운영을 격리 | prod 배포 파이프라인이 아직 미확정 상태(트리거 브랜치를 의도적으로 잠가둠) — 운영 배포 절차를 확정하고 자동화해야 함. 인프라 변경 시 실제 데이터로 검증하는 절차(오늘 한 부하테스트 같은)가 더 체계화될 필요 있음 |
| **보안**(Security) | 3-tier로 DB/Redis를 Private Data Subnet에 격리해 외부 직접 접근 차단. 보안그룹으로 계층별 최소 트래픽만 허용. IAM은 서비스별로 개별 Role + 최소 권한 커스텀 정책(IRSA)으로 분리, 시크릿은 git에 미노출(gitignore된 tfvars) | **AWS WAF/Shield는 실제로 구성돼 있지 않음** (ALB Controller의 IAM 정책엔 관련 권한이 있지만 실제 WebACL 리소스는 없음) — CloudFront/ALB 앞단에 WAF 붙이는 게 필요. DB가 자체 관리 EC2라 RDS 대비 패치/암호화 관리 부담이 더 큼 |
| **안정성**(Reliability) | 2개 가용영역(AZ)에 서브넷 이중화. api-gateway는 HPA(2~10 replica)로 파드 오토스케일링, Cluster Autoscaler로 노드까지 자동 확장 | **DB가 단일 인스턴스(MariaDB EC2, Multi-AZ/이중화 없음)** — 여기 장애 나면 전체 서비스가 멈춤, 오늘 부하테스트에서도 DB 커넥션 풀 부족으로 병목 추정됨. Redis도 단일 노드 |
| **성능 효율성**(Performance Efficiency) | CloudWatch Container Insights로 실시간 리소스 모니터링, HPA로 부하에 따라 자동 확장. 챗봇은 RAG(S3 Vectors) + 자체 호스팅 LLM(Ollama, GPU 노드)으로 구성 | 오늘 확인한 대로 **DB 커넥션 풀이 기본값**이라 동시 부하 시 병목 발생 — 서비스별 풀 크기 튜닝 필요. GPU 노드가 1대뿐이라 챗봇 동시 처리량 한계 있음 |
| **비용 최적화**(Cost Optimization) | Fargate(파드 단위 과금)와 EC2(고정 워크로드용)를 워크로드 특성에 맞게 혼용. GPU 노드는 `desired_size`를 0으로 낮춰서 안 쓸 때 비용 절감 가능 | DB/Redis가 `t3.micro`로 최소 사양인데, 이게 실제로 성능 병목의 원인이 되고 있어서 **"저렴하지만 재작업 비용 발생"** 상황 — 비용과 성능 사이 재조정 필요. 리소스 태그 기반 비용 추적 체계는 아직 없음 |
| **지속 가능성**(Sustainability) | 필요 없을 때 GPU/컴퓨팅 리소스를 0으로 낮춰 낭비 최소화하는 운영 방식을 실제로 적용 중 | 단일 리전(us-east-1)만 사용 — 코드에 `secondary_region` provider가 선언은 돼 있지만 **실제로 어떤 리소스에도 쓰이지 않아 사실상 미사용 상태**. 리전 장애 시 대응 불가 |