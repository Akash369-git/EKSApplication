# Three-Tier DevSecOps Application on AWS EKS

A to-do application (React, Node.js, MongoDB) deployed on Amazon EKS, with Jenkins pipelines that scan, build and publish Docker images.

## Architecture

```mermaid
flowchart LR
  U[User] --> ALB[AWS ALB Ingress]
  ALB -->|/| FE[React frontend :3000]
  ALB -->|/api| BE[Node.js API :3500]
  BE --> DB[(MongoDB :27017)]
```

```mermaid
flowchart LR
  G[GitHub] --> J[Jenkins] --> S[SonarQube, OWASP, Trivy] --> D[Docker build] --> E[Amazon ECR] --> I[Trivy image scan] --> M[Update manifest tag]
```

## Tech stack

React, Node.js, Express, MongoDB, Docker, Kubernetes (Amazon EKS), Jenkins, Terraform, SonarQube, OWASP Dependency-Check, Trivy, Amazon ECR

## Repository layout

| Folder | Contents |
|---|---|
| `Application-Code/` | Frontend and backend source with Dockerfiles |
| `Jenkins-Pipeline-Code/` | One Jenkinsfile each for frontend and backend |
| `Jenkins-Server-TF/` | Terraform for the Jenkins server on AWS |
| `Kubernetes-Manifests-file/` | Deployments, services, storage, secret and ingress |

## Prerequisites

- AWS account, AWS CLI, Terraform, kubectl, eksctl and Helm
- An EC2 key pair in `us-east-1`
- An S3 bucket and DynamoDB table for Terraform state

## Setup

### 1. Jenkins server

Set your bucket and table in `backend.tf` and your key pair in `variables.tfvars`, then run:

```bash
cd Jenkins-Server-TF
terraform init
terraform apply -var-file=variables.tfvars
```

Jenkins runs on port 8080 and SonarQube on port 9000.

### 2. Jenkins configuration

- Tools: `jdk`, `nodejs`, `sonar-scanner`, `DP-Check`
- SonarQube server: `sonar-server`
- Credentials: `ACCOUNT_ID`, `ECR_REPO1` (frontend), `ECR_REPO2` (backend), `GITHUB`, `github` (token), `sonar-token`

Create the two ECR repositories, then create a pipeline job for each Jenkinsfile. Change the repository URL, Git user and email in both files to your own.

### 3. EKS cluster

Create a cluster with `eksctl`, then install the AWS Load Balancer Controller with Helm.

### 4. Deploy

Update the ECR image URLs and the domain in the manifests. Create the `ecr-registry-secret` image pull secret in the `three-tier` namespace.

```bash
kubectl create namespace three-tier
kubectl apply -f Kubernetes-Manifests-file/Database/
kubectl apply -f Kubernetes-Manifests-file/Backend/
kubectl apply -f Kubernetes-Manifests-file/Frontend/
kubectl apply -f Kubernetes-Manifests-file/ingress.yaml
```

Point your domain's DNS record to the ALB address shown by `kubectl get ingress -n three-tier`.

## Limitations

This is a learning project, not a production setup.

- The Jenkins IAM role has `AdministratorAccess`.
- SSH, Jenkins and SonarQube ports are open to the internet.
- The ingress uses HTTP only.
- MongoDB uses `hostPath` storage, so data is tied to one node.
- The SonarQube quality gate does not stop a failing build.

## Cleanup

Delete the ingress, then the EKS cluster, then run `terraform destroy -var-file=variables.tfvars` to avoid charges.

## Credits

Based on [End-to-End Kubernetes Three-Tier DevSecOps Project](https://github.com/AmanPathak-DevOps/End-to-End-Kubernetes-Three-Tier-DevSecOps-Project) by Aman Pathak.
