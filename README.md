# StartTech Infrastructure

StartTech infrastructure is provisioned with Terraform and deployed through GitHub Actions. The stack includes networking, compute, storage, and monitoring components for the application environment.

## Project Structure

```text
starttech-infra/
├── .github/
│   └── workflows/
│       └── infrastructure-deploy.yml
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── modules/
│   │   ├── networking/
│   │   ├── compute/
│   │   ├── storage/
│   │   └── monitoring/
│   └── terraform.tfvars.example
├── scripts/
│   └── deploy-infrastructure.sh
├── monitoring/
│   ├── cloudwatch-dashboard.json
│   ├── alarm-definitions.json
│   └── log-insights-queries.txt
└── README.md
```

## Terraform Modules

- `networking`: VPC, public/private subnets, NAT, route tables, and security groups.
- `compute`: EC2 launch template, Auto Scaling Group, ALB, IAM role/profile, and ECR repository.
- `storage`: S3 static website bucket and Redis infrastructure.
- `monitoring`: CloudWatch log group for the backend.

## Local Usage

```bash
cd starttech-infra/terraform
terraform init
terraform plan
terraform apply
```

## Deployment Script

```bash
./scripts/deploy-infrastructure.sh
```

## Monitoring Assets

- `monitoring/cloudwatch-dashboard.json`: starter dashboard definition
- `monitoring/alarm-definitions.json`: starter alarm definitions
- `monitoring/log-insights-queries.txt`: ready-to-run log queries for `/starttech/backend`
