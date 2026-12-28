# management-platform

## Overview

`management-platform` is a two-site microservices management platform designed to provide centralized service management, API governance, service discovery, configuration management, traffic control and observability.

The project demonstrates cloud infrastructure provisioning with Terraform, Java-based microservices, Kubernetes and EC2 workloads, automated CI/CD, cross-site service management, and centralized monitoring and logging on AWS.

## Core Components

| Component                                          | Responsibility                                                                                                                                                                                                                                                                   |
|----------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Management Plane                                   | Provides centralized service and API management, user access control and traffic governance. Integrates Prometheus and Grafana for metrics monitoring, SkyWalking for distributed tracing, ELK for centralized logging, and Alertmanager for alert management and notifications. |
| Global Registry / Discovery / Configuration (GRDC) | Provides service registration, discovery and centralized configuration across both sites                                                                                                                                                                                         |
| Gateway                                            | Provides API authentication, authorization, routing, access control and traffic policy enforcement                                                                                                                                                                               |
| Global Load Balancer                               | Distributes incoming traffic across sites based on service availability                                                                                                                                                                                                          |
| Application Plane                                  | Hosts application services and agent clients for service registration, discovery, monitoring and log collection                                                                                                                                                                  |
| Terraform                                          | Provisions and manages AWS infrastructure                                                                                                                                                                                                                                        |
| CI/CD                                              | Automates infrastructure provisioning, application builds, artifact publishing and deployment workflows                                                                                                                                                                          |

## Repository Structure

```text
management-platform/
|-- application-plane/
|-- management-plane/
|-- platform-common/
|-- gateway/
|-- global-lb/
|-- grdc/
|-- terraform/
|-- docs/
|-- .dockerignore
|-- .gitignore
|-- pom.xml
|-- README.md
```

## Technology Stack

| Category                                     | Technologies                                            |
|----------------------------------------------|---------------------------------------------------------|
| Application                                  | Java 21, Spring Boot 3.5                                |
| Build                                        | Maven                                                   |
| Containerization                             | Docker                                                  |
| Container Orchestration                      | Kubernetes, Amazon EKS                                  |
| Compute                                      | Amazon EKS Managed Node Groups, Amazon EC2              |
| Operating System                             | Red Hat Enterprise Linux (RHEL)                         |
| Container Registry                           | Amazon ECR                                              |
| Database                                     | Amazon RDS for Oracle 19c, Amazon ElastiCache for Redis |
| Service Registry / Discovery / Configuration | Nacos                                                   |
| Networking                                   | VPC, ALB, NLB, NAT Gateway                              |
| Infrastructure as Code                       | Terraform                                               |
| CI/CD                                        | GitHub Actions, GitHub OIDC, AWS CodeBuild              |
| Monitoring                                   | Prometheus, Grafana, Alertmanager                       |
| Distributed Tracing                          | Apache SkyWalking                                       |
| Centralized Logging                          | Filebeat, Logstash, Elasticsearch                       |
| Security                                     | IAM, IRSA, Secrets Manager, ECR Image Scanning          |
| Automation                                   | Python, Bash, Helm, kubectl                             |

## Documentation

Detailed technical documentation is available in the [`docs/`](docs/) directory.

| Document | Description |
|--------------------------------------|----------------------------------------------------------------------------------|
| [Architecture](docs/architecture.md) | System architecture, core components, site interactions and application traffic flows |
| [Deployment](docs/deployment.md) | Infrastructure preparation, application deployment procedures and configuration |
| [CI/CD](docs/deployment-cicd.md) | GitHub Actions workflows, OIDC authentication, artifact publishing and deployment processes |
| [Monitoring](docs/monitoring.md) | Monitoring architecture, Prometheus metrics, Grafana dashboards, tracing and centralized logging |
| [Network](docs/network.md) | AWS networking architecture, subnet design, route tables and connectivity |
| [Security](docs/security.md) | IAM roles, IRSA, network access control, secrets management and data encryption |
| [Terraform](docs/terraform.md) | Terraform project structure, infrastructure resources and configuration details |
| [Scripts](docs/scripts/) | Infrastructure setup, application deployment, configuration and automation scripts |
