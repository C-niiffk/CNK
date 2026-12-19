# Security 

## 1. Overview

The project applies security controls across identity management, network access, container execution, database access and CI/CD authentication.

Key principles:
- Least Privilege
- Network Segmentation
- Secure Secret Management
- Encrypted Data Storage and Transmission
- Non-root Container Execution

## 2. IAM Roles

**ECS Task Execution Role** (Used by ECS to start and manage containers)

- Separate execution roles for Frontend, Backend, App and Init.
- Attached `AmazonECSTaskExecutionRolePolicy`.
- Additional permission: `secretsmanager:GetSecretValue`.
- Used by ECS to pull images, publish logs and retrieve runtime secrets.

**ECS Task Role** (Used by applications to access AWS services)

- Assumed by ECS application tasks.
- Shared task role across project services.
- No additional application-specific AWS permissions are currently attached.

**GitHub Actions IAM Role**

- Authenticates through GitHub OIDC.
- Uses `sts:AssumeRoleWithWebIdentity`.
- Trust policy restricts access by GitHub repository identity and the `app-lab` environment.
- Permissions cover Terraform operations, ECR image publishing and ECS deployment.
- `iam:PassRole` is restricted to project task roles and the ECS Tasks service.

## 3. GitHub OIDC Authentication

GitHub Actions accesses AWS without storing long-lived AWS access keys.

Authentication flow:

```mermaid
flowchart TD
    A[GitHub Actions] --> B[GitHub OIDC Token]
    B --> C[AWS IAM OIDC Provider]
    C --> D{Trust Policy Validation}
    D -->|Valid| E[Assume GitHub IAM Role]
    D -->|Invalid| F[Access Denied]
    E --> G[AWS API Access]
```

Key configurations:
- OIDC Provider: `token.actions.githubusercontent.com`
- Audience: `sts.amazonaws.com`
- Subject: Restricted to the configured repository and `app-lab` environment.
- Temporary credentials are used instead of static AWS credentials.

## 4. Network Security

Security Groups enforce service-to-service communication.

| Component    | Allowed Access              |
|--------------|-----------------------------|
| Public ALB   | Trusted client CIDRs        |
| Frontend     | Public ALB                  |
| Internal ALB | Frontend and App            |
| Backend      | Internal ALB                |
| App          | Backend Agent communication |
| Database     | Frontend, Backend and Init  |
| Init         | Database                    |

- ECS tasks run in private subnets.
- Database runs in dedicated database subnets.
- Inbound and outbound application traffic is restricted through Security Group references.
- NAT Gateways provide outbound internet connectivity for private subnets.

## 5. Secrets Management

AWS Secrets Manager stores runtime credentials.

Secrets include:
- Database owner password
- Database reader password
- Internal service token
- UI password

Security controls:
- Secrets are injected into ECS containers through task definition secret references.
- IAM execution roles control secret retrieval.
- Database master credentials are managed by Amazon RDS.
- Runtime secret values are supplied out-of-band rather than stored in Terraform configuration.

## 6. Data Encryption

| Component         | Security Configuration             |
|-------------------|------------------------------------|
| RDS Storage       | Encryption at rest                 |
| RDS Network       | Oracle Native Network Encryption   |
| Oracle Encryption | AES256                             |
| Oracle Checksum   | SHA256                             |
| ALB Logs          | S3 Server-Side Encryption (AES256) |
| ECR Images        | AES256 encryption                  |
| GitHub Actions    | Temporary OIDC credentials         |

## 7. Container Security

ECS container definitions apply several runtime security controls:

- Non-root user: `10001:10001`
- Read-only root filesystem
- Writable temporary directories mounted separately
- Immutable ECR image tags
- ECR image scanning on push

## 8. Key Terraform Resources

| Resource                              | File          |
|---------------------------------------|---------------|
| `aws_iam_role`                        | `iam.tf`      |
| `aws_iam_role_policy`                 | `iam.tf`      |
| `aws_iam_openid_connect_provider`     | `cicd-iam.tf` |
| `aws_iam_role_policy` (CI/CD)         | `cicd-iam.tf` |
| `aws_security_group`                  | `network.tf`  |
| `aws_vpc_security_group_ingress_rule` | `network.tf`  |
| `aws_vpc_security_group_egress_rule`  | `network.tf`  |
| `aws_secretsmanager_secret`           | `database.tf` |
| `aws_db_option_group`                 | `database.tf` |
| `aws_ecr_repository`                  | `ecs.tf`      |
| `aws_db_instance`                     | `database.tf` |
