# batch-platform

## Overview
 
`batch-platform` is a cloud-native batch processing platform migrated from VM-based deployment to AWS container infrastructure.

The project demonstrates AWS infrastructure provisioning with Terraform, containerized Java microservices, automated CI/CD, centralized monitoring and security management.

## Core Components

| Component           | Responsibility                                                             |
|---------------------|----------------------------------------------------------------------------|
| Frontend Service    | Provides the user interface, job submission, and job status queries        |
| Backend Service     | Handles job requests, dispatching, execution tracking, and status recovery |
| Agent Service       | Coordinates job execution and communicates with the application container  |
| Application Service | Executes application-specific batch processing logic                       |
| Terraform           | Provisions and manages AWS infrastructure                                  |
| CI/CD               | Automates application build, image publishing, and deployment workflows    |


## Repository Structure

```text
batch-platform/
|-- frontend-service/
|-- backend-service/
|-- agent-service/
|-- application-service/
|-- terraform/
|-- docs/
|-- .dockerignore
|-- .gitignore
|-- pom.xml
|-- README.md
```

## Technology Stack

| Category               | Technologies                             |
|------------------------|------------------------------------------|
| Application            | Java 21, Spring Boot                     |
| Build                  | Maven                                    |
| Containerization       | Docker                                   |
| Compute                | AWS ECS Fargate                          |
| Container Registry     | Amazon ECR                               |
| Database               | Amazon RDS for Oracle 19c                |
| Networking             | VPC, ALB, Route 53, NAT Gateway          |
| Infrastructure as Code | Terraform                                |
| CI/CD                  | GitHub Actions, GitHub OIDC              |
| Monitoring             | Amazon CloudWatch, SNS                   |
| Security               | IAM, Secrets Manager, ECR Image Scanning |
| Automation             | Python, Bash                             |

## Documentation

Detailed technical documentation is available in the [`docs/`](docs/) directory.

| Document                             | Description                                                                      |
|--------------------------------------|----------------------------------------------------------------------------------|
| [Architecture](docs/architecture.md) | System architecture and service interactions                                     |
| [Deployment](docs/deployment.md)     | Application deployment procedures and configuration                              |
| [CI/CD](docs/deployment-cicd.md)     | Automated build, image publishing, and deployment workflows                      |
| [Monitoring](docs/monitoring.md)     | Monitoring architecture, CloudWatch metrics, alarms, and notifications           |
| [Network](docs/network.md)           | AWS networking architecture, VPC design, and connectivity                        |
| [Security](docs/security.md)         | IAM roles, access control, secrets management, and security configurations       |
| [Terraform](docs/terraform.md)       | Terraform project structure, infrastructure resources, and configuration details |
| [Scripts](docs/scripts/)             | Deployment and automation scripts                                                
