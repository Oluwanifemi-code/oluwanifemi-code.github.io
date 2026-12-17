# Emperio Autos — AWS EKS Infrastructure Project

## Project Overview

Emperio Autos is a collaborative cloud infrastructure project focused on deploying and managing containerized applications on Amazon Web Services (AWS) using Infrastructure as Code and CI/CD automation.

The project demonstrates how cloud infrastructure can be provisioned, automated, and secured using modern DevOps tools.

## Project Objectives

- Provision AWS infrastructure using Terraform.
- Deploy and manage a Kubernetes environment using Amazon EKS.
- Configure public and private networking across multiple Availability Zones.
- Automate infrastructure workflows with GitHub Actions.
- Apply cloud security practices, including IAM roles and OIDC authentication.

## Architecture

The infrastructure was designed in AWS's us-west-1 region and included:

- A Virtual Private Cloud (VPC).
- Two public and two private subnets across two Availability Zones.
- Amazon EKS for Kubernetes orchestration.
- Worker nodes deployed in private subnets.
- NAT Gateway for outbound connectivity.
- Amazon EFS for persistent shared storage.
- Amazon EBS storage classes.
- IAM roles and security groups.

## Tools and Technologies

- Amazon Web Services (AWS)
- Amazon EKS
- Terraform
- GitHub Actions
- Kubernetes
- Amazon EFS
- Amazon EBS
- IAM
- Docker

## Automation and Security

GitHub Actions was used to automate infrastructure workflows.

OpenID Connect (OIDC) was configured to allow GitHub Actions to authenticate with AWS using short-lived credentials rather than storing long-lived AWS access keys in GitHub secrets.

Terraform state was stored in a pre-created Amazon S3 bucket.

## Key Learning Outcomes

Through this collaborative project, I gained practical exposure to:

- AWS networking and infrastructure design.
- Kubernetes and Amazon EKS.
- Infrastructure as Code with Terraform.
- CI/CD automation using GitHub Actions.
- Cloud identity and access management.
- Persistent storage in Kubernetes environments.
- Cloud infrastructure security considerations.

## My Contribution

This was a collaborative project. My individual responsibilities and contributions will be documented here accurately.

## Project Evidence

Architecture diagrams, deployment screenshots, and relevant implementation evidence will be added here.

## Conclusion

The project provided practical experience with cloud infrastructure automation, container orchestration, and security practices used in modern cloud and DevOps environments.
