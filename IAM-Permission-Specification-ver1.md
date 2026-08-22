# IAM 권한 명세

IAM 역할 | entity | 정책 | 권한(Custom 정책)
-- | -- | -- | --
EKS cluster role | EKS control plane | AmazonEKSClusterPolicy | -
EKS node role | EKS Worker node | AmazonEKSWorkerNodePolicy<br>AmazonEC2ContainerRegistryPullOnly<br>CloudWatchAgentServerPolicy | -
AWS Load Banalcer Cotroller Role | ALB Controller Pod | Custom | EC2<br>---------<br>ec2:DescribeAccountAttributes<br>ec2:DescribeAddressesec2:DescribeAvailabilityZones<br>ec2:DescribeInstancesec2:DescribeInternetGateways<br>ec2:DescribeNetworkInterfaces<br>ec2:DescribeSecurityGroups<br>ec2:DescribeSubnets<br>ec2:DescribeTags<br>ec2:DescribeVpcs<br>ec2:CreateSecurityGroup<br>ec2:DeleteSecurityGroup<br>ec2:AuthorizeSecurityGroupIngress<br>ec2:RevokeSecurityGroupIngress<br>ec2:CreateTagsec2:DeleteTags<br><br>ELB<br>---------elasticloadbalancing:CreateLoadBalancerelasticloadbalancing:DeleteLoadBalancerelasticloadbalancing:CreateTargetGroupelasticloadbalancing:DeleteTargetGroupelasticloadbalancing:RegisterTargetselasticloadbalancing:DeregisterTargetselasticloadbalancing:ModifyTargetGroupelasticloadbalancing:ModifyTargetGroupAttributeselasticloadbalancing:CreateListenerelasticloadbalancing:DeleteListenerelasticloadbalancing:ModifyListenerelasticloadbalancing:AddTagselasticloadbalancing:RemoveTagsIAM---------iam:CreateServiceLinkedRole
Chatbot Service Role | Chatbot Pod | Custom | DynamoDB---------dynamodb:GetItemdynamodb:PutItemdynamodb:UpdateItemdynamodb:QueryS3 Vector---------s3vectors:QueryVectorss3vectors:GetVectorsS3 Logging----------s3:PutObject
CI/CD Role | GitHub Actions | Custom | S3----PutObjectDeleteObjectListBucketCloudFront----------CreateInvalidation
CloudWatch Agent Role | EKS/EC2 | AmazonEC2ContainerRegistryPowerUser<br>Custom | EKS---------eks:DescribeClusterS3---------s3:PutObjects3:DeleteObjects3:ListBucketCloudFront---------cloudfront:CreateInvalidation

