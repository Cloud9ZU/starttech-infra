# StartTech Infrastructure Architecture

This document describes the current Terraform architecture for the StartTech infrastructure repository.

## Repository Structure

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

## Module Responsibilities

### `networking`

- VPC
- public and private subnets
- internet gateway
- NAT gateway
- route tables
- ALB, backend, and Redis security groups

### `compute`

- backend ECR repository
- IAM role and instance profile for EC2
- launch template
- Auto Scaling Group
- ALB and target group

### `storage`

- frontend S3 static website bucket
- Redis subnet group and ElastiCache cluster

### `monitoring`

- backend CloudWatch log group

## High-Level Traffic Flow

```text
Browser
  -> S3 Static Website
  -> Application Load Balancer
  -> EC2 Auto Scaling Group
  -> MongoDB Atlas / Redis
```

## Deployment Flow

- GitHub Actions workflow: `starttech-infra/.github/workflows/infrastructure-deploy.yml`
- local helper script: `starttech-infra/scripts/deploy-infrastructure.sh`
- Terraform root: `starttech-infra/terraform`

## Monitoring Assets

The `monitoring/` directory contains supporting assets for CloudWatch dashboards, alarms, and log insights queries. These files are intended to be used alongside the Terraform-managed infrastructure.
