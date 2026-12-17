# Emperio Autos — AWS EKS Infrastructure Project

## 1. Project Overview

Emperio Autos is a collaborative cloud infrastructure project focused on deploying and managing containerized applications on Amazon Web Services (AWS).

The project combines Infrastructure as Code (IaC), Kubernetes orchestration, and CI/CD automation to demonstrate modern cloud and DevOps practices.

## 2. Project Objectives

- Provision AWS infrastructure using Terraform.
- Deploy a Kubernetes environment using Amazon EKS.
- Configure secure networking across multiple Availability Zones.
- Automate infrastructure workflows using GitHub Actions.
- Apply cloud security practices through IAM and OIDC authentication.

## 3. Cloud Architecture

The infrastructure was deployed in the AWS us-west-1 region.

### Architecture Diagram

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[GitHub Actions]
    C -->|OIDC Authentication| D[AWS IAM Role]
    D --> E[Terraform]
    E --> F[AWS Infrastructure]

    F --> G[VPC]
    G --> H[Public Subnets]
    G --> I[Private Subnets]

    H --> J[NAT Gateway]
    J --> I

    I --> K[Amazon EKS Worker Nodes]
    K --> L[Containerized Applications]

    K --> M[Amazon EFS]
    K --> N[Amazon EBS]

    E --> O[Amazon S3 Terraform State]
```

### Infrastructure Components

- **VPC:** Provides an isolated network environment.
- **Public and Private Subnets:** Two of each across two Availability Zones.
- **Amazon EKS:** Managed Kubernetes service for container orchestration.
- **Worker Nodes:** Deployed in private subnets.
- **NAT Gateway:** Enables outbound connectivity from private subnets.
- **Amazon EFS:** Provides shared persistent file storage.
- **Amazon EBS:** Provides block storage through Kubernetes storage classes.
- **IAM:** Manages permissions and access to AWS resources.
- **Amazon S3:** Stores Terraform state.

## 4. Tools and Technologies

- Amazon Web Services (AWS)
- Amazon EKS
- Terraform
- GitHub Actions
- Kubernetes
- Docker
- Amazon EFS
- Amazon EBS
- IAM

## 5. Automation and Security

GitHub Actions was used to automate infrastructure workflows.

OIDC authentication allowed GitHub Actions to authenticate with AWS through an IAM role using short-lived credentials instead of relying on long-lived AWS access keys.

Terraform state was stored in a pre-created Amazon S3 bucket.

## 6. Key Learning Outcomes

Through this collaborative project, I gained practical exposure to:

- AWS networking and infrastructure architecture.
- Kubernetes and Amazon EKS.
- Infrastructure as Code using Terraform.
- CI/CD automation using GitHub Actions.
- Identity and Access Management.
- Persistent storage in Kubernetes.
- Cloud infrastructure security.

## 7. My Contribution

This was a collaborative project. My individual responsibilities and contributions will be documented accurately.

## 8. Project Evidence

Architecture diagrams, implementation screenshots, and relevant deployment evidence will be added here.

## 9. Conclusion

The project provided practical exposure to cloud infrastructure automation, container orchestration, and security practices used in modern cloud and DevOps environments.
