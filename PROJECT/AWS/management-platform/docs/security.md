# Security

## 1. Overview

The project applies security controls across identity management, network access, Kubernetes workloads, EC2 instances, database services, secrets and CI/CD authentication.

Key principles:
- Least Privilege
- Network Segmentation
- Secure Secret Management
- Encrypted Data Storage and Transmission
- Workload Identity through EKS OIDC and IRSA

## 2. IAM Roles

**EKS Cluster Role** (Used by the EKS control plane)

- Attached `AmazonEKSClusterPolicy`.
- Trusted service: `eks.amazonaws.com`.

**EKS Node Role** (Used by EKS managed worker nodes)

- Attached `AmazonEKSWorkerNodePolicy`.
- Attached `AmazonEC2ContainerRegistryReadOnly`.
- Attached `AmazonEKS_CNI_Policy`.
- Attached `AmazonSSMManagedInstanceCore`.

**EKS Pod IAM Roles** (Used by Kubernetes workloads to access AWS services)

- EKS OIDC provider is created from the cluster issuer.
- Trust policies restrict the audience to `sts.amazonaws.com` and the subject to the configured Kubernetes service account.
- EBS CSI role uses `AmazonEBSCSIDriverPolicy`.
- Load Balancer Controller role is restricted to describing EC2/ELB resources and registering or deregistering project target groups.
- Routing Controller role can describe target health, modify configured listener rules and update the routing DynamoDB table.
- Prometheus role can describe EC2 instances for monitoring target discovery.

**EC2 Instance Roles**

- App2 role uses `AmazonSSMManagedInstanceCore` and `AmazonEC2ContainerRegistryReadOnly`.
- App2 role has `secretsmanager:GetSecretValue` permission for the platform runtime secret.
- Elasticsearch role uses `AmazonSSMManagedInstanceCore`.
- Separate instance profiles are attached to App2 and Elasticsearch EC2 instances.

**GitHub Actions IAM Roles**

- Separate roles are defined for Terraform Plan, Terraform Apply, image Build and application Deploy.
- Plan role uses `ReadOnlyAccess` and scoped Terraform state/artifact permissions.
- Apply role is attached to `AdministratorAccess` for the lab provisioning workflow.
- Build role can publish images to project ECR repositories and upload candidate artifacts.
- Deploy role can access EKS, ECR, CI/CD artifacts, runtime secrets and SSM deployment operations.

## 3. GitHub OIDC Authentication

When optional CI/CD is enabled, GitHub Actions accesses AWS without storing long-lived AWS access keys.

Authentication flow:

```mermaid
flowchart TD
    A[GitHub Actions] --> B[GitHub OIDC Token]
    B --> C[AWS IAM OIDC Provider]
    C --> D{Trust Policy Validation}
    D -->|Valid| E[Assume Dedicated GitHub IAM Role]
    D -->|Invalid| F[Access Denied]
    E --> G[AWS API Access]
```

Key configurations:
- OIDC Provider: `token.actions.githubusercontent.com` (unless an existing provider ARN is supplied).
- Audience: `sts.amazonaws.com`.
- Subject: Restricted to the configured repository and GitHub environment (`aws-terraform-plan`, `aws-terraform-apply`, `aws-build` or `aws-application`).
- Uses `sts:AssumeRoleWithWebIdentity`.
- Separate IAM roles are used for plan, apply, build and deployment workflows.
- CI/CD resources are created only when `enable_cicd` is set to `true`.

## 4. Network Security

Security Groups enforce service-to-service communication.

| Component               | Allowed Access                                                                    |
|-------------------------|-----------------------------------------------------------------------------------|
| Public ALB              | Configured trusted CIDRs on HTTP 80 or HTTPS 443                                  |
| Internal Load Balancers | VPC CIDR on application, Nacos, SkyWalking and Logstash ports                     |
| EKS Workloads           | Public ALB and internal load-balancer traffic on explicitly defined service ports |
| App2 EC2                | Internal load-balancer traffic; EKS metrics traffic; Oracle database access       |
| Elasticsearch           | EKS-originated traffic on TCP 9200                                                |
| Oracle Database         | EKS workloads and App2 EC2 on TCP 1521                                            |
| Redis                   | EKS workloads on TCP 6379                                                         |

- EKS worker nodes and App2/Elasticsearch EC2 instances run in private subnets.
- Oracle and Redis use dedicated database subnets; the database route table has no default internet route.
- EKS private API endpoint access is enabled; public API access is restricted to `allowed_cidrs`.
- Inbound application traffic is restricted through CIDR and Security Group references.
- NAT Gateways provide outbound internet connectivity for private subnets, with one NAT Gateway per Availability Zone.

## 5. Secrets Management

AWS Secrets Manager stores application runtime credentials and the Redis authentication token.

**Secrets include:**

- Database owner password
- Database reader password
- Internal service token
- UI password
- Redis AUTH token
- RDS master user credentials managed by Amazon RDS

**Security controls:**

- Platform runtime secret is created in Terraform and populated out-of-band after manual database initialization.
- Runtime credentials are maintained as fields within the platform runtime secret rather than stored directly in Terraform configuration.
- Redis AUTH token is generated by Terraform and stored as a Secrets Manager secret version.
- RDS master credentials are managed by Amazon RDS through `manage_master_user_password`.
- Platform runtime and Redis secrets use a seven-day recovery window.
- App2 IAM role is scoped to retrieve the platform runtime secret.
- CI/CD deployment permissions optionally allow retrieval of platform runtime and Redis secrets.
- Secret retrieval permissions are controlled through IAM policies.
## 6. Data Encryption

| Component              | Security Configuration                         |
|------------------------|------------------------------------------------|
| Oracle RDS Storage     | Encryption at rest using encrypted gp3 storage |
| Oracle Network         | Oracle Native Network Encryption required      |
| Oracle Encryption      | AES256                                         |
| Oracle Checksum        | SHA256                                         |
| Redis                  | Encryption at rest and in transit              |
| App2 EBS Volumes       | Encrypted gp3 root and data volumes            |
| Elasticsearch EBS      | Encrypted gp3 root volumes                     |
| ECR Images             | AES256 encryption                              |
| CI/CD Artifacts        | S3 Server-Side Encryption (AES256)             |

## 7. Container Security

EKS container images and workload access apply the following controls:

- ECR repositories use immutable image tags.
- ECR image scanning is enabled on push.
- ECR repositories use AES256 encryption.
- Kubernetes workloads run on EKS managed node groups in private subnets.
- IRSA roles provide workload-specific AWS permissions for the EBS CSI driver, Load Balancer Controller, Routing Controller and Prometheus.
- The App2 Node Exporter container runs as UID `65534` and mounts the host root filesystem read-only.

## 8. Key Terraform Resources

| Resource                                         | File          |
|--------------------------------------------------|---------------|
| `aws_iam_role`                                   | `iam.tf`      |
| `aws_iam_role_policy_attachment`                 | `iam.tf`      |
| `aws_iam_role_policy`                            | `iam.tf`      |
| `aws_iam_openid_connect_provider` (EKS IRSA)     | `iam.tf`      |
| `aws_iam_openid_connect_provider` (GitHub CI/CD) | `cicd-iam.tf` |
| `aws_iam_role_policy` (CI/CD)                    | `cicd-iam.tf` |
| `aws_security_group`                             | `security.tf` |
| `aws_vpc_security_group_ingress_rule`            | `security.tf` |
| `aws_vpc_security_group_egress_rule`             | `security.tf` |
| `aws_secretsmanager_secret`                      | `secrets.tf`  |
| `aws_secretsmanager_secret_version`              | `secrets.tf`  |
| `aws_db_option_group`                            | `database.tf` |
| `aws_db_instance`                                | `database.tf` |
| `aws_elasticache_replication_group`              | `database.tf` |
| `aws_ecr_repository`                             | `eks.tf`      |
