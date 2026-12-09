Architecture Overview
This project demonstrates a complete cloud-native microservices based application where it'll have multiple layers including Frontend layer, Backend layer, Database layer, Access Layer and Integration layer.

![Architecture Diagram](docs/architecture-diagram.png)

AWS Services
Frontend: S3 + CloudFront + Route53
API Layer: API Gateway (HTTP API) + VPC Link + ALB
Compute: ECS/Fargate
Authentication: Cognito User Pools
Databases: DynamoDB and RDS PostgreSQL
Messaging: SNS + SQS (+SES)
Networking: VPC, Subnets, Security Groups, NAT Gateway
Logs and Management: CloudWatch, Systems Manager
Security: IAM

### AWS Services
- **Frontend**: S3 + CloudFront + Route53
- **API Layer**: API Gateway (HTTP API) + VPC Link + ALB
- **Compute**: ECS/Fargate
- **Authentication**: Cognito User Pools
- **Databases**: DynamoDB and RDS PostgreSQL
- **Messaging**: SNS + SQS (+SES)
- **Networking**: VPC, Subnets, Security Groups, NAT Gateway
- **Logs and Management**: CloudWatch, Systems Manager
- **Security**: IAM

### Microservices
- **Product Service** - Product catalog management (DynamoDB)
- **Cart Service** - Shopping cart operations (DynamoDB)  
- **User Service** - User profile management (RDS PostgreSQL)
- **Order Service** - Order processing and orchestration (RDS PostgreSQL)
- **Notification Service** - Asynchronous email notifications (SNS/SQS/SES)