# IAM 권한 명세

IAM 역할 | entity | 정책 | 권한(Custom 정책)
-- | -- | -- | --
EKS cluster role | EKS control plane | AmazonEKSClusterPolicy | -
EKS node role | EKS Worker node | AmazonEKSWorkerNodePolicy<br>AmazonEC2ContainerRegistryPullOnly<br>CloudWatchAgentServerPolicy | -
AWS Load Banalcer Cotroller Role | ALB Controller Pod | Custom | EC2<br>---------<br>ec2:DescribeAccountAttributes<br>ec2:DescribeAddressesec2:DescribeAvailabilityZones<br>ec2:DescribeInstancesec2:DescribeInternetGateways<br>ec2:DescribeNetworkInterfaces<br>ec2:DescribeSecurityGroups<br>ec2:DescribeSubnets<br>ec2:DescribeTags<br>ec2:DescribeVpcs<br>ec2:CreateSecurityGroup<br>ec2:DeleteSecurityGroup<br>ec2:AuthorizeSecurityGroupIngress<br>ec2:RevokeSecurityGroupIngress<br>ec2:CreateTagsec2:DeleteTags<br><br>ELB<br>---------<br>elasticloadbalancing:CreateLoadBalancer<br>elasticloadbalancing:DeleteLoadBalancer<br>elasticloadbalancing:CreateTargetGroup<br>elasticloadbalancing:DeleteTargetGroup<br>elasticloadbalancing:RegisterTargets<br>elasticloadbalancing:DeregisterTargets<br>elasticloadbalancing:ModifyTargetGroup<br>elasticloadbalancing:ModifyTargetGroupAttributes<br>elasticloadbalancing:CreateListener<br>elasticloadbalancing:DeleteListener<br>elasticloadbalancing:ModifyListener<br>elasticloadbalancing:AddTags<br>elasticloadbalancing:RemoveTags<br><br>IAM<br>---------<br>iam:CreateServiceLinkedRole
Chatbot Service Role | Chatbot Pod | Custom | DynamoDB<br>---------<br>dynamodb:GetItem<br>dynamodb:PutItem<br>dynamodb:UpdateItem<br>dynamodb:Query<br><br>S3 Vector<br>---------<br>s3vectors:QueryVectors<br>s3vectors:GetVectors<br><br>S3 Logging<br>----------<br>s3:PutObject
CI/CD Role | GitHub Actions | Custom | S3<br>----<br>PutObject<br>DeleteObject<br>ListBucket<br><br>CloudFront<br>----------<br>CreateInvalidation
CloudWatch Agent Role | EKS/EC2 | AmazonEC2ContainerRegistryPowerUser<br>Custom | EKS<br>---------<br>eks:DescribeCluster<br><br>S3<br>---------<br>s3:PutObject<br>s3:DeleteObject<br>s3:ListBucket<br><br>CloudFront<br>---------<br>cloudfront:CreateInvalidation

