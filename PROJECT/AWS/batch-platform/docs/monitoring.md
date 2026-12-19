# Monitoring Components

| Monitoring Object | Monitoring Method / AWS Resource | Monitoring Content | Configuration / Threshold | Defined Location |
|---|---|---|---|---|
| ECS Cluster | CloudWatch Container Insights | Cluster, Service and Task metrics | Container Insights enabled | `terraform/ecs.tf` |
| ECS Containers | Container Health Checks | Application liveness | `/health/liveness`; interval: 15–30s; retries: 3; timeout: 5s | `terraform/ecs.tf` |
| ECS Deployment | Deployment Circuit Breaker | Deployment failure detection | Enabled; automatic rollback | `terraform/ecs.tf` |
| ALB Target Groups | ALB Health Checks / CloudWatch Alarm | Target availability and health | `/health/readiness`; healthy threshold: 2; unhealthy threshold: 3; interval: 30s; alarm when HealthyHostCount < 1 for 3 evaluation periods | `terraform/load-balancers.tf` (health check); `terraform/monitoring.tf` (alarm) |
| RDS Oracle | CloudWatch Metrics / CloudWatch Alarm | Database CPU utilization | CPUUtilization > 80%; period: 300s; evaluation periods: 3 | `terraform/monitoring.tf` |
| Application Logs | CloudWatch Logs | Application events, errors and execution logs | ECS `awslogs` driver; retention: 30 days; stream prefix: `ecs` | `terraform/ecs.tf` |
| RDS Logs | CloudWatch Logs Export | Oracle Alert Log and Listener Log | Alert and Listener logs exported to CloudWatch | `terraform/database.tf` |
| Application Job Status | CloudWatch Logs Metric Filter / Custom Metric | `status=UNKNOWN` and `recovered_unknown=` log patterns | Namespace: `BatchPlatform/${local.name}`; metric: `UnknownJobs`; alarm when value > 0 | `terraform/monitoring.tf` |
| SNS Notifications | Amazon SNS Topic / Subscription | CloudWatch Alarm notifications | Optional email subscription through `alarm_email`; email confirmation required | `terraform/monitoring.tf` |
| ALB Access Logs | S3 Bucket | HTTP requests, client information and target response details | S3 storage; AES-256 encryption; public access blocked; lifecycle expiration: 30 days | `terraform/load-balancers.tf` |
