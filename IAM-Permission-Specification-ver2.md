# IAM 권한 명세

| IAM 역할 | entity | 정책 | 권한(Custom 정책) |
| --- | --- | --- | --- |
| **EKS Cluster Role** | EKS Control Plane | `AmazonEKSClusterPolicy` | - |
| **EKS Node Role** | EKS Worker Node(EC2) | `AmazonEKSWorkerNodePolicy`<br>`AmazonEC2ContainerRegistryPullOnly`<br>`CloudWatchAgentServerPolicy` | - |
| **CloudWatch Agent Role** | MariaDB EC2 | `CloudWatchAgentServerPolicy`<br>`AmazonSSMManagedInstanceCore` | Custom — S3: `GetObject` (DB 시딩 번들 버킷 한정) |
| **Fargate Pod Execution Role**(신규) | Fargate 인프라 | `AmazonEKSFargatePodExecutionRolePolicy` | - |
| **AWS Load Balancer Controller Role** | ALB Controller Pod (IRSA) | Custom | EC2(SG 생성/수정/삭제, 태그)<br>ELB(LB/TargetGroup/Listener/Rule 전체 CRUD, RegisterTargets)<br>ACM/WAF/Cognito(Describe/List)<br>IAM(`CreateServiceLinkedRole`) — AWS 공식 정책 원본 그대로 |
| **CloudWatch Observability Role**(신규) | Container Insights Pod (IRSA) | `CloudWatchAgentServerPolicy` | - |
| **Chatbot Service Role** | Chatbot Pod (IRSA) | Custom | S3 Vectors: `QueryVectors`, `GetVectors`<br>DynamoDB: **`PutItem`, `Query`만<br>** (⚠️ 기존 문서엔 `GetItem`/`UpdateItem`도 있었지만 사용되지 않는 것으로 판단)|
| **CI/CD Role** | GitHub Actions(`infra` 브랜치, OIDC) | Custom | S3: `ListBucket`/`PutObject`/`DeleteObject`(프론트엔드 버킷)<br> CloudFront: `CreateInvalidation` |
| **Backend CD Role**(신규) | GitHub Actions(`develop` 브랜치, OIDC) | Custom | ECR: `GetAuthorizationToken`, `BatchCheckLayerAvailability`, `BatchGetImage`<br>`InitiateLayerUpload`, `UploadLayerPart`, `CompleteLayerUpload`, `PutImage` |
| **GitHub Runner Role**(신규) | Self-hosted Runner EC2 | `AmazonSSMManagedInstanceCore` | Backend CD ECR 정책 + CI/CD(S3/CloudFront) 정책 재사용 (SCP가 GitHub-hosted runner의 OIDC를 막아서 EC2 Instance Profile 방식으로 대체) |
| **VPC CNI Role**(신규) | `kube-system/aws-node` (Pod Identity) | `AmazonEKS_CNI_Policy` | - |
| **Cluster Autoscaler Role**(신규) | `kube-system/cluster-autoscaler` (IRSA) | Custom | EC2: `DescribeInstanceTypes`, `DescribeLaunchTemplateVersions` <br>AutoScaling: `SetDesiredCapacity`, `TerminateInstanceInAutoScalingGroup` (태그 `k8s.io/cluster-autoscaler/enabled=true`인 ASG로만 제한) |

# 인증 방식 정리

| 방식 | 대상 |
| --- | --- |
| **IAM Role for Service Account (IRSA, OIDC)** | ALB Controller, CloudWatch Observability, Chatbot Service, Cluster Autoscaler — 전부 **Fargate에서 Pod Identity(DaemonSet 기반)가 동작하지 않는 문제**(DEV-170) 때문에 IRSA로 설계됨 |
| **EKS Pod Identity** | VPC CNI (`aws-node`) — 이건 DaemonSet 자체이자 애드온이라 예외적으로 Pod Identity 사용 |
| **EC2 Instance Profile** | EKS Node, CloudWatch Agent(MariaDB), GitHub Runner |
| **GitHub OIDC** | CI/CD Role(`infra` 브랜치), Backend CD Role(`develop` 브랜치) |
| **AWS 서비스 자체** | EKS Cluster Role, Fargate Pod Execution Role |toscaler Role**(신규) | `kube-system/cluster-autoscaler` (IRSA) | Custom | AutoScaling: Describe* / EC2: `DescribeInstanceTypes`, `DescribeLaunchTemplateVersions` / AutoScaling: `SetDesiredCapacity`, `TerminateInstanceInAutoScalingGroup` (태그 `k8s.io/cluster-autoscaler/enabled=true`인 ASG로만 제한) |

# 변경 사유
- CPU를 사용하는 서비스들을 CPU EC2 instance node에서 동작하는 것이 아닌 Fargate로 동작하게 하는 과정에서 필요한 IAM 권한 수정
- 필요없는 권한(Chatbot service - DynamoDB 권한)을 제거하여 최소 권한 원칙 준수
- 클러스터 관측성 도구가 Cloudwatch로 확정됨에 따라 추가 권한 명세