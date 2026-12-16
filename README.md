
# AWS ECS Fargate CI/CD Pipeline

[![AWS](https://img.shields.io/badge/AWS-ECS%20Fargate-orange)](https://aws.amazon.com/ecs/)
[![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC)](https://www.terraform.io/)
[![Docker](https://img.shields.io/badge/Container-Docker-2496ED)](https://www.docker.com/)
[![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF)](https://github.com/features/actions)
[![Region](https://img.shields.io/badge/AWS%20Region-ap--south--1-orange)](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/)

An automated CI/CD deployment pipeline for a containerized Node.js application using **GitHub Actions, Docker, Amazon ECR, Amazon ECS Fargate and Terraform**.

This repository is my portfolio adaptation of the upstream project, with repository-specific configuration, Mumbai AWS region settings, workflow permission improvements, ECR lifecycle refinements and independent local validation.

## Project Overview

The objective is to automate the application delivery process, from source-code changes to container deployment on AWS.

The pipeline is designed to:

- Run automated Node.js unit tests.
- Build and test Docker containers.
- Provision AWS infrastructure using Terraform.
- Authenticate GitHub Actions to AWS using OpenID Connect (OIDC).
- Push immutable Docker images to Amazon ECR.
- Deploy new task-definition revisions to Amazon ECS Fargate.
- Verify deployments and use ECS automatic rollback.
- Monitor application infrastructure using CloudWatch and SNS.

**Current deployment status:** Local application tests, Docker verification, Terraform validation and the first GitHub Actions CI run have passed. AWS infrastructure deployment and live ECS verification are pending.

## Architecture

The following diagram describes the planned application and delivery architecture.
![AWS ECS Fargate CI/CD Architecture](docs/images/architecture-portfolio.png)

[View full-resolution architecture diagram (SVG)](docs/images/architecture-portfolio.svg)

```mermaid
flowchart TB
    DEV["Developer"]
    GH["GitHub Repository"]
    ACTIONS["GitHub Actions"]

    DEV --> GH
    GH --> ACTIONS

    subgraph PIPELINE["CI/CD Pipeline"]
        CI["Quality Gate<br/>Unit Tests"]
        DOCKER["Docker Build<br/>Container Smoke Test"]
        OIDC["GitHub OIDC"]
        IAM["AWS IAM Deploy Role"]
        ECR["Amazon ECR<br/>Immutable Image Tags"]
        DEPLOY["ECS Task Definition<br/>Registration & Deployment"]

        ACTIONS --> CI
        CI --> DOCKER
        DOCKER --> OIDC
        OIDC --> IAM
        IAM --> ECR
        ECR --> DEPLOY
    end

    subgraph AWS["AWS ap-south-1"]
        subgraph VPC["VPC - Two Availability Zones"]
            ALB["Application Load Balancer"]

            subgraph AZ1["Availability Zone 1"]
                TASK1["Fargate Task 1<br/>Node.js Application"]
            end

            subgraph AZ2["Availability Zone 2"]
                TASK2["Fargate Task 2<br/>Node.js Application"]
            end

            ALB --> TASK1
            ALB --> TASK2
        end

        CW["Amazon CloudWatch<br/>Logs & Alarms"]
        SNS["Amazon SNS<br/>Optional Email Alerts"]

        TASK1 --> CW
        TASK2 --> CW
        CW --> SNS
    end

    USERS["Application Users"] --> ALB
    DEPLOY --> VPC
```

### Infrastructure Design

| Component | Configuration |
|---|---|
| AWS Region | Mumbai (`ap-south-1`) |
| VPC | `10.0.0.0/16` |
| Availability Zones | 2 |
| Subnets | 2 public subnets |
| Load Balancer | Application Load Balancer |
| Container Registry | Amazon ECR |
| Container Orchestration | Amazon ECS |
| Compute | AWS Fargate |
| Initial Task Count | 2 |
| Autoscaling | Minimum 2, maximum 4 tasks |
| Container Port | 3000 |
| Health Endpoint | `/health` |
| Infrastructure as Code | Terraform |
| Remote State | S3 with native lockfile |

**Networking note:** The current demonstration configuration places Fargate tasks in public subnets with public IP assignment. Task ingress is restricted to the ALB security group. Private subnets, VPC endpoints and HTTPS are documented as potential production improvements.

## Technology Stack

| Category | Technology |
|---|---|
| Application | Node.js |
| Runtime | Node.js 24 |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| Container Registry | Amazon ECR |
| Container Platform | Amazon ECS Fargate |
| Infrastructure as Code | Terraform |
| Authentication | GitHub OIDC and AWS IAM |
| Networking | Amazon VPC, ALB |
| Monitoring | Amazon CloudWatch |
| Notifications | Amazon SNS |
| State Management | Amazon S3 |

## CI/CD Workflow

1. Developer pushes code to the `main` branch.
2. GitHub Actions starts the deployment workflow.
3. The CI quality gate runs application tests.
4. Docker builds the application image and performs a smoke test.
5. Terraform formatting and validation checks run.
6. GitHub Actions obtains temporary AWS credentials using OIDC.
7. Docker image is tagged with the Git commit SHA.
8. Image is pushed to Amazon ECR.
9. A new ECS task-definition revision is registered.
10. ECS updates the running service.
11. Deployment status is verified.
12. ECS deployment circuit breaker provides automatic rollback on deployment failure.

## Application Endpoints

| Endpoint | Description |
|---|---|
| `/` | Returns `Hello from CI/CD Pipeline!` |
| `/health` | Returns application health as JSON |

## Repository Structure


```text
aws-ecs-fargate-cicd-pipeline/
|
|-- .github/
|   |-- dependabot.yml
|   `-- workflows/
|       |-- ci.yml
|       `-- deploy.yml
|
|-- app/
|   |-- src/
|   |   |-- app.js
|   |   `-- server.js
|   |-- test/
|   |   `-- app.test.js
|   `-- package.json
|
|-- docs/
|   |-- ECS-Fargate-CICD-Project-Evidence.pdf
|   `-- images/
|       |-- 01-pipeline-success.png
|       |-- 02-alb-targets-healthy.png
|       |-- 03-ecs-tasks-running.png
|       |-- 04-live-app.png
|       |-- 05-terraform-apply.png
|       |-- 06-ecs-deployment.png
|       |-- 07-ecr-images.png
|       |-- 08-task-definition-image.png
|       |-- 09-oidc-debug.png
|       |-- 10-immutable-tag.png
|       |-- 11-rollout-race.png
|       |-- 12-deploy-job-steps.png
|       |-- architecture.png
|       |-- architecture-portfolio.png
|       `-- architecture-portfolio.svg
|
|-- infra/
|   |-- bootstrap/
|   |   |-- .terraform.lock.hcl
|   |   `-- main.tf
|   |-- .terraform.lock.hcl
|   |-- alb.tf
|   |-- backend.hcl.example
|   |-- ecr.tf
|   |-- ecs.tf
|   |-- github_oidc.tf
|   |-- locals.tf
|   |-- monitoring.tf
|   |-- network.tf
|   |-- outputs.tf
|   |-- terraform.tfvars.example
|   |-- variables.tf
|   `-- versions.tf
|
|-- scripts/
|   |-- first-push.sh
|   `-- set-github-config.sh
|
|-- .dockerignore
|-- .gitattributes
|-- .gitignore
|-- Dockerfile
|-- LICENSE
|-- Makefile
`-- README.md
```


## Local Setup and Testing

### Prerequisites

- Git
- Node.js 24 or newer
- Docker Desktop
- Terraform 1.10 or newer
- AWS CLI
- An AWS account with appropriate permissions

### 1. Clone the repository

```bash
git clone https://github.com/amitnaidu6103/aws-ecs-fargate-cicd-pipeline.git
cd aws-ecs-fargate-cicd-pipeline
```

### 2. Run application tests

```bash
cd app
npm test
```

### 3. Build the Docker image

From the repository root:

```bash
docker build -t aws-ecs-fargate-cicd:local .
```

### 4. Run the container

```bash
docker run --rm -p 3000:3000 aws-ecs-fargate-cicd:local
```

Test the application:

```bash
curl http://localhost:3000/
curl http://localhost:3000/health
```

## AWS Infrastructure Deployment

The following is the intended deployment procedure. AWS deployment has not yet been performed from this repository.

### 1. Configure AWS CLI

```bash
aws configure
aws sts get-caller-identity
```

Use an IAM identity with the required permissions. Do not use root credentials.

### 2. Create Terraform remote-state storage

```bash
terraform -chdir=infra/bootstrap init
terraform -chdir=infra/bootstrap apply -var="state_bucket_name=YOUR-GLOBALLY-UNIQUE-BUCKET"
```

The bootstrap configuration creates a versioned, encrypted S3 bucket with public access blocked and HTTPS-only access enforced.

### 3. Configure Terraform

Create local configuration files from the examples:

```powershell
Copy-Item .\infra\backend.hcl.example .\infra\backend.hcl
Copy-Item .\infra\terraform.tfvars.example .\infra\terraform.tfvars
```

Set your actual state bucket name in `backend.hcl`.

The Terraform variables should identify this repository and its GitHub numeric owner and repository IDs.

### 4. Initialize Terraform

```powershell
terraform -chdir=infra init -backend-config=backend.hcl
terraform -chdir=infra validate
terraform -chdir=infra plan
```

Review the complete plan before applying it.


### 5. Create ECR and push the initial image

The ECS task definition references the `bootstrap` image. Create the ECR repository first.

Verify your AWS identity:

```powershell
aws sts get-caller-identity
```

Create the ECR repository:

```powershell
terraform -chdir=infra apply -target=aws_ecr_repository.app
```

Retrieve the repository URL and AWS region:

```powershell
$Region = terraform -chdir=infra output -raw aws_region
$RepoUrl = terraform -chdir=infra output -raw ecr_repository_url
$Registry = $RepoUrl.Split('/')[0]
```

Authenticate Docker with Amazon ECR:

```powershell
aws ecr get-login-password --region $Region |
    docker login --username AWS --password-stdin $Registry
```

Build and push the initial image:

```powershell
docker build --platform linux/amd64 -t "${RepoUrl}:bootstrap" .
docker push "${RepoUrl}:bootstrap"
```

### 6. Provision the remaining AWS infrastructure

After the bootstrap image has been pushed successfully:

```powershell
terraform -chdir=infra plan
terraform -chdir=infra apply
```

Review the Terraform plan before applying it.

### 7. Configure GitHub Actions

Create a GitHub Environment named `production`.

Configure the following repository variables using Terraform outputs:

- `AWS_REGION`
- `AWS_ROLE_ARN`
- `ECR_REPOSITORY`
- `ECS_CLUSTER`
- `ECS_SERVICE`
- `ECS_TASK_FAMILY`
- `CONTAINER_NAME`
- `DEPLOY_ENABLED`

Set `DEPLOY_ENABLED` to `false` initially. The CI quality gate will still run, but AWS deployment will be skipped.

After provisioning AWS infrastructure and configuring all required variables, set `DEPLOY_ENABLED` to `true` to activate automated deployments.

The AWS IAM trust policy restricts GitHub OIDC authentication to this repository and the configured production environment.

No long-lived AWS access keys are required in GitHub Actions.

### 8. Deploy the application

After the infrastructure and GitHub variables are configured, push a new commit to `main` or manually trigger the deployment workflow.

GitHub Actions will run the quality gate, publish the image to ECR and update ECS.

## Security Considerations

- GitHub OIDC authentication instead of long-lived AWS access keys.
- Restricted IAM permissions for the deployment role.
- Immutable ECR image tags.
- ECR image scanning on push.
- AES256 encryption for ECR images.
- Restricted ECS task ingress through the ALB security group.
- Read-only container root filesystem.
- ECS deployment circuit breaker and rollback.
- Terraform remote state encryption and native locking.
- VPC Flow Logs and CloudWatch monitoring.

## Monitoring and Scaling

CloudWatch monitors:

- Unhealthy load-balancer targets.
- Application target 5xx errors.
- ECS application logs.
- VPC network flow logs.

SNS can deliver alarm notifications to a confirmed email subscription.

ECS Service Auto Scaling uses average CPU utilization with a target of 60%, scaling between two and four tasks by default.

## Validation Status

| Validation | Status |
|---|---|
| Node.js application unit tests | Passed: 6/6 |
| Docker image build | Passed |
| Docker container smoke test | Passed |
| Application health endpoint | Passed |
| Main Terraform validation | Passed |
| Bootstrap Terraform validation | Passed |
| AWS infrastructure deployment | Pending |
| GitHub Actions CI | Passed (first push) |
| Live ECS application verification | Pending |

**Evidence attribution:** The existing PDF and screenshots under `docs/` were included in the upstream project. They are retained as attributed reference material and are not presented as evidence of an AWS deployment performed by me. My own AWS deployment evidence will be added after an independent deployment.

## Future Improvements

- HTTPS using AWS Certificate Manager and a custom domain.
- Private ECS subnets and VPC endpoints.
- AWS WAF integration.
- ALB access logging.
- Container image signing and vulnerability management.
- Pin GitHub Actions dependencies to commit SHAs.
- Additional automated deployment smoke tests.

## Credits and License

This repository is an adaptation of the project originally published by **Yemi Abiona**:

[Original ECS Fargate CI/CD Pipeline](https://github.com/yemabion/ECS-Fargate-CICD-Pipeline)

The original project is licensed under the MIT License. The original license and copyright notice are retained in this repository.

See [LICENSE](LICENSE) for details.

---

**Maintained by Amitkumar Naidu**

GitHub: [@amitnaidu6103](https://github.com/amitnaidu6103)
