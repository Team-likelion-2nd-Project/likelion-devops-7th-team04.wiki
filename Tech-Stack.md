# Technology Stack


| 파트 | 기술 스택 | 채택 이유 |
| --- | --- | --- |
| **협업 도구** | Git | `develop`/`main` 보호 브랜치 + PR 승인 정책으로 안정성 확보. |
|  | Jira | GitHub Actions로 워크플로우를 자동화해서 "이슈-브랜치-PR" 추적이 끊기지 않게 함. |
|  | Slack | 팀 커뮤니케이션 및 CI/CD, 칸반보드 알림수신 채널로 활용. |
| **프론트엔드** | React | 화면 단위 재사용과 상태 관리가 용이. React 19 + Vite 조합으로 빠른 개발 서버 구동과 빌드 속도 확보 가능 |
| **백엔드** | Typescript | 여러 마이크로서비스에 걸쳐 gRPC 메시지 타입을 일관되게 유지하는데 있어 정적 타입이 서비스 간 계약(요청/응답 형태) 불일치를 컴파일 타임에 잡아줌. <br>Typescript를 사용하는 React와의 연동성 확보 |
|  | NestJS | API-gateway + gRPC MSA 구조를 프레움워크 레벨에서 구현가능하며, 이를 그대로 EKS kubernetes 환경에 이식하기 용이함 |
|  | Swagger | REST API 게이트웨이의 엔드포인트 문서를 코드(DTO + class-validator + JSDoc)에서 자동 생성해, 프론트엔드 개발자가 별도 문서 없이 API 스펙을 확인/테스트 가능. |
| **DB** | MariaDB | 오픈소스라 라이선스 비용 없으며 MySQL 호환 생태계(TypeORM 등) 그대로 활용 가능. |
|  | AWS DynamoDB | 스키마가 자주 바뀌지 않고 세션ID 기반으로 단순 조회/추가가 반복되는 워크로드에 최적화된 NoSQL  |
|  | AWS elastiCache(redis) | JWT refresh token처럼 자주 읽고 쓰며 TTL(만료)이 필요한 데이터를 인메모리로 관리해 인증 흐름의 응답 속도를 확보. |
| **Infrastructure** | Docker/Kubernetes | 마이크로서비스 각각을 독립된 컨테이너로 패키징하고, EKS로 오케스트레이션해 서비스별 독립 배포·스케일링·장애 격리를 실현 |
|  | ArgoCD/Helm | GitOps 방식으로 "Git 저장소의 매니페스트 = 클러스터의 실제 상태"를 유지 |
|  | Terraform | AWS 인프라 전체를 코드로 관리해, 인프라 변경도 코드 리뷰(PR)를 거치게 하고 동일한 환경을 재현 가능하게 함 |
|  | AWS | 클라우드 인프라 제공자, 다양한 관리형 서비스 및 IAM 기반으로 서비스 간 권한을 세밀하게 제어 가능 |
| **Langchain & RAG** | n8n | 챗봇 서비스의 오케스트레이션 흐름을 로우코드 워크플로우로 구성, 파이프라인 변경 시 코드 재배포 없이 워크플로우만 수정 가능 |
|  | ollama | LLM(대화 생성)과 임베딩 모델을 자체 GPU 노드에서 셀프호스팅해, 외부 LLM API 호출 비용/데이터 유출 우려 없이 대화 생성과 RAG용 임베딩을 모두 인프라 내에서 처리 |