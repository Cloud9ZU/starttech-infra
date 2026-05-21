# StartTech Infrastructure

Terraform definitions for the StartTech `cloud` environment live in this repository. The stack provisions networking, backend compute, frontend delivery infrastructure, caching, and basic monitoring.

## What This Repo Owns

- VPC, subnets, route tables, internet gateway, and NAT gateway
- Security groups for the ALB, backend EC2 instances, and Redis
- Backend ALB, target group, launch template, and Auto Scaling Group
- Backend ECR repository
- Frontend S3 bucket and CloudFront distribution
- Redis ElastiCache subnet group and cluster
- CloudWatch log group for backend logs

## Current Runtime Topology

```text
Browser
  -> CloudFront
  -> S3 frontend bucket

Browser
  -> ALB
  -> EC2 Auto Scaling Group
  -> Backend container
  -> MongoDB Atlas + Redis
```

## Repository Layout

```text
starttech-infra/
|-- .github/workflows/infrastructure-deploy.yml
|-- monitoring/
|   |-- alarm-definitions.json
|   |-- cloudwatch-dashboard.json
|   `-- log-insights-queries.txt
|-- scripts/deploy-infrastructure.sh
`-- terraform/
    |-- main.tf
    |-- outputs.tf
    |-- variables.tf
    `-- modules/
        |-- compute/
        |-- monitoring/
        |-- networking/
        `-- storage/
```

## Important Defaults

- AWS region: `us-east-1`
- Terraform environment: `cloud`
- Backend target group health check: `GET /ping`
- Backend instances read secrets from SSM under `/starttech/cloud/*`

## Local Usage

```bash
cd starttech-infra/terraform
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

Helper script:

```bash
./scripts/deploy-infrastructure.sh
```

## Useful Outputs

After apply, the root module exports:

- `alb_dns_name`
- `cloudfront_domain_name`
- `frontend_bucket_name`
- `ecr_repository_url`
- `redis_endpoint`
- `backend_log_group_name`

## Operational Notes

- Backend EC2 instances run in private subnets and rely on the NAT gateway for outbound access.
- The ALB is the only public entry point for the API.
- The launch template bootstraps instances with Docker, AWS CLI, SSM Agent, and the backend container runtime configuration.
- CloudFront fronts the private frontend bucket through Origin Access Control.

## Related Docs

- [ARCHITECTURE.md](/C:/Sch.Cl/Amazu/starttech-infra/ARCHITECTURE.md)
- [RUNBOOK.md](/C:/Sch.Cl/Amazu/starttech-infra/RUNBOOK.md)
