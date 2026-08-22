# Network Schema
| 항목 | 값 · 설계 내용 |
| --- | --- |
| **VPC CIDR** | `10.0.0.0/16` |
| **Availability Zone** | `us-east-1a`, `us-east-1b` |
| **Public Subnet** | `10.0.0.0/24 (AZ-a)`, `10.0.1.0/24 (AZ-b)` |
| **Private App Subnet** | `10.0.10.0/24 (AZ-a)`, `10.0.11.0/24 (AZ-b)` |
| **Private Data Subnet** | `10.0.20.0/24 (AZ-a)`, `10.0.21.0/24 (AZ-b)` |
| **라우팅 테이블** | Public → IGW / Private App·Data → NAT Gateway |
| **Internet / NAT Gateway / ALB** | IGW → VPC 연결
NAT Gateway(AZ-a) → Public Subnet AZ-a
NAT Gateway(AZ-b) → Public Subnet AZ-b
ALB → Public Subnet 2개에 배치 |
| **보안 그룹 규칙** | **ALB:** In `80/443` from Internet / Out → EKS

**EKS Node:** In from ALB / Out → DB·Redis·외부 서비스

**MariaDB EC2:** In `3306` from EKS

**ElastiCache Redis:** In `6379` from EKS |
| **네트워크 ACL / 기타** | 기본 NACL 사용 / 계층별 Security Group 적용 |

# Network Flow
- 본 서비스는 `10.0.0.0/16` 대역의 VPC를 기준으로 2개의 Availability Zone에 Public, Private App, Private Data Subnet을 분산 구성한다.
- Public Subnet에는 Application Load Balancer와 NAT Gateway를 배치하며, EKS Node 및 애플리케이션 Pod는 Private App Subnet에 위치한다. 
- MariaDB EC2와 ElastiCache Redis는 Private Data Subnet에 배치하여 외부 인터넷으로부터 직접 접근할 수 없도록 구성한다. 
- 외부 사용자의 Backend 요청은 Internet Gateway와 ALB를 거쳐 EKS로 전달되며, EKS에서 필요한 데이터 요청만 Security Group을 통해 MariaDB와 Redis로 전달된다.
- Private Subnet에서 외부 통신이 필요한 경우 NAT Gateway를 통해 인터넷에 접근하며, 각 계층별 Security Group을 분리하여 최소한의 트래픽만 허용하도록 구성한다.


