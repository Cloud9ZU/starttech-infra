# StartTech Infrastructure Runbook

This runbook covers the day-to-day operational checks for the infrastructure repository and the AWS resources it provisions.

## Environment

- environment: `cloud`
- region: `us-east-1`

## Core Commands

```bash
cd starttech-infra/terraform
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

Or run:

```bash
./scripts/deploy-infrastructure.sh
```

## Key AWS Resources

- ALB: `cloud-backend-alb`
- target group: `cloud-backend-tg`
- Auto Scaling Group: `cloud-backend-asg`
- ECR repository: `cloud-starttech-backend`
- SSM parameter namespace: `/starttech/cloud/*`

## Normal Verification

After a successful infrastructure apply, verify:

1. `terraform output alb_dns_name`
2. `terraform output cloudfront_domain_name`
3. `terraform output frontend_bucket_name`
4. `terraform output redis_endpoint`

Then confirm AWS health:

```bash
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>
```

Healthy targets should report:

```text
"State": "healthy"
```

## Backend Health Model

There are two checks with different purposes:

- ALB readiness check: `GET /ping`
- application smoke check: `GET /health`

`/ping` only verifies that the API process is serving HTTP.

`/health` verifies deeper dependencies such as MongoDB and Redis.

## SSM Parameters Required By Userdata

Backend EC2 userdata expects:

- `/starttech/cloud/mongo_uri`
- `/starttech/cloud/jwt_secret`
- `/starttech/cloud/db_name`
- `/starttech/cloud/redis_host`

If any are missing, userdata fails and no backend container starts.

## Most Common Failure: ALB Returns 502

Symptoms:

- browser shows `502 Bad Gateway`
- target group reports `Target.FailedHealthChecks`
- GitHub backend deploy does not become healthy

Primary checks:

```bash
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>
```

```bash
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names cloud-backend-asg
```

```bash
aws ssm describe-instance-information
```

## SSM Diagnostics

Use SSM because backend instances are in private subnets.

List containers:

```bash
aws ssm send-command \
  --instance-ids <instance-id> \
  --document-name AWS-RunShellScript \
  --parameters commands="sudo docker ps -a"
```

Check backend logs:

```bash
aws ssm send-command \
  --instance-ids <instance-id> \
  --document-name AWS-RunShellScript \
  --parameters commands="sudo docker logs --tail 200 backend"
```

Check cloud-init bootstrap output:

```bash
aws ssm send-command \
  --instance-ids <instance-id> \
  --document-name AWS-RunShellScript \
  --parameters commands="sudo tail -n 200 /var/log/cloud-init-output.log"
```

Check local instance readiness:

```bash
aws ssm send-command \
  --instance-ids <instance-id> \
  --document-name AWS-RunShellScript \
  --parameters commands="curl -i http://localhost:8080/ping"
```

## Known Root Cause To Remember

If you see `ParameterNotFound` in cloud-init, check whether userdata and SSM are using the same namespace. The current correct namespace is:

```text
/starttech/cloud/*
```

Not:

```text
/starttech/prod/*
```

## Frontend Delivery Checks

Confirm CloudFront and S3 outputs:

```bash
terraform output cloudfront_domain_name
terraform output frontend_bucket_name
```

If frontend deployment looks stale:

1. rebuild `frontend/dist` in the application repo
2. redeploy to the bucket
3. invalidate CloudFront if needed

## Monitoring References

- log group: `/starttech/backend`
- dashboard asset: `monitoring/cloudwatch-dashboard.json`
- alarm definitions: `monitoring/alarm-definitions.json`
- logs queries: `monitoring/log-insights-queries.txt`

## Safe Repair Order For Backend Incidents

1. verify target health
2. verify EC2 instances are online in SSM
3. inspect cloud-init logs
4. inspect Docker container state
5. confirm SSM parameter paths
6. re-apply Terraform if launch template/userdata changed
7. redeploy backend image if runtime changed
