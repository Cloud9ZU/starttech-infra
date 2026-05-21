# StartTech Infrastructure Architecture

This document describes the infrastructure currently defined in Terraform for the StartTech `cloud` environment.

## High-Level Design

```text
Internet
  -> CloudFront -> Private S3 bucket (frontend assets)
  -> ALB -> EC2 Auto Scaling Group -> Dockerized Go API
                                   -> MongoDB Atlas
                                   -> Redis ElastiCache
```

The frontend and backend are deployed separately, but both rely on infrastructure from this repository.

## Module Overview

### `networking`

Creates:

- a dedicated VPC
- 2 public subnets
- 2 private subnets
- an internet gateway
- a NAT gateway
- public and private route tables
- security groups for the ALB, backend, and Redis

Traffic model:

- ALB lives in public subnets
- backend EC2 instances live in private subnets
- Redis lives in private subnets

### `compute`

Creates:

- backend ECR repository
- EC2 IAM role and instance profile
- ALB target group
- internet-facing ALB and listener
- backend launch template
- backend Auto Scaling Group
- CPU target-tracking scaling policy

Important behavior:

- target group listens on port `8080`
- target group health check is `GET /ping`
- instances bootstrap from `modules/compute/userdata.sh`
- userdata reads runtime configuration from SSM paths under `/starttech/cloud/*`

### `storage`

Creates:

- private frontend S3 bucket
- CloudFront Origin Access Control
- CloudFront distribution
- S3 bucket policy allowing CloudFront access
- Redis subnet group
- Redis cluster

This means the current frontend delivery path is CloudFront plus private S3, not public S3 website hosting.

### `monitoring`

Creates:

- backend CloudWatch log group

The repo also includes starter dashboard, alarm, and log query assets under `monitoring/`.

## Backend Flow

```text
Client
  -> ALB :80
  -> target group :8080
  -> backend container on EC2
```

The ALB is the public API entry point. Backend instances are not exposed directly.

## Bootstrap Flow

Each backend instance launches with userdata that:

1. installs Docker, AWS CLI, and SSM Agent
2. fetches runtime values from AWS Systems Manager Parameter Store
3. logs in to ECR
4. pulls the backend image
5. starts the backend container on port `8080`

Required SSM parameters:

- `/starttech/cloud/mongo_uri`
- `/starttech/cloud/jwt_secret`
- `/starttech/cloud/db_name`
- `/starttech/cloud/redis_host`

## Frontend Flow

```text
Client
  -> CloudFront
  -> S3 bucket
  -> index.html and static assets
```

CloudFront provides the public frontend URL. The S3 bucket remains private and is accessed through OAC.

## Security Model

- Only the ALB accepts public inbound traffic.
- Backend instances only accept port `8080` from the ALB security group.
- Redis only accepts port `6379` from the backend security group.
- Secrets are not stored in Terraform variables or the repository; they come from SSM at runtime.

## Failure Modes To Watch

### Userdata bootstrap failure

If SSM paths are wrong or missing, cloud-init exits early and the backend container never starts.

Common symptom:

- ALB returns `502 Bad Gateway`
- target health shows `Target.FailedHealthChecks`

### Health check mismatch

Infrastructure readiness is based on:

- `GET /ping`

Application smoke testing can still fail later if:

- `GET /health`

returns `503` because MongoDB or Redis is unavailable.

## Outputs Used By Other Systems

The infrastructure exports:

- ALB DNS name for backend consumers
- CloudFront domain name for frontend access
- frontend bucket name for CI deployment
- ECR repository URL for backend image publishing
- Redis endpoint for backend runtime configuration

## Related Docs

- [README.md](/C:/Sch.Cl/Amazu/starttech-infra/README.md)
- [RUNBOOK.md](/C:/Sch.Cl/Amazu/starttech-infra/RUNBOOK.md)
