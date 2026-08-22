# IAM 권한 명세

IAM 역할 | entity | 정책 | 권한(Custom 정책)
-- | -- | -- | --
EKS cluster role | EKS control plane | AmazonEKSClusterPolicy | -
EKS node role | EKS Worker node | AmazonEKSWorkerNodePolicyAmazonEC2ContainerRegistryPullOnlyCloudWatchAgentServerPolicy | -
AWS Load Banalcer Cotroller Role | ALB Controller Pod | Custom | EC2&nbsp;---------ec2:DescribeAccountAttributesec2:DescribeAddressesec2:DescribeAvailabilityZonesec2:DescribeInstancesec2:DescribeInternetGatewaysec2:DescribeNetworkInterfacesec2:DescribeSecurityGroupsec2:DescribeSubnetsec2:DescribeTagsec2:DescribeVpcsec2:CreateSecurityGroupec2:DeleteSecurityGroupec2:AuthorizeSecurityGroupIngressec2:RevokeSecurityGroupIngressec2:CreateTagsec2:DeleteTagsELB---------elasticloadbalancing:CreateLoadBalancerelasticloadbalancing:DeleteLoadBalancerelasticloadbalancing:CreateTargetGroupelasticloadbalancing:DeleteTargetGroupelasticloadbalancing:RegisterTargetselasticloadbalancing:DeregisterTargetselasticloadbalancing:ModifyTargetGroupelasticloadbalancing:ModifyTargetGroupAttributeselasticloadbalancing:CreateListenerelasticloadbalancing:DeleteListenerelasticloadbalancing:ModifyListenerelasticloadbalancing:AddTagselasticloadbalancing:RemoveTagsIAM---------iam:CreateServiceLinkedRole
Chatbot Service Role | Chatbot Pod | Custom | DynamoDB---------dynamodb:GetItemdynamodb:PutItemdynamodb:UpdateItemdynamodb:QueryS3 Vector---------s3vectors:QueryVectorss3vectors:GetVectorsS3 Logging----------s3:PutObject
CI/CD Role | GitHub Actions | Custom | S3----PutObjectDeleteObjectListBucketCloudFront----------CreateInvalidation
CloudWatch Agent Role | EKS/EC2 | AmazonEC2ContainerRegistryPowerUserCustom | EKS---------eks:DescribeClusterS3---------s3:PutObjects3:DeleteObjects3:ListBucketCloudFront---------cloudfront:CreateInvalidation

