# Employee Management Portal – Architecture

## Application Architecture

The application follows a three-tier architecture.

1. Presentation Layer – HTML, CSS and Bootstrap.
2. Application Layer – Python Flask.
3. Database Layer – MySQL.

## DevOps Architecture

- GitHub – Source code management.
- Jenkins – Continuous Integration.
- Docker – Application containerization.
- AWS ECR – Container image registry.
- Terraform – Infrastructure provisioning.
- Amazon EKS – Kubernetes orchestration.
- Argo CD – GitOps-based Continuous Deployment.
- Prometheus and Grafana – Monitoring.
- CloudWatch – AWS monitoring and logging.

## Deployment Workflow

1. Developer pushes application code to GitHub.
2. Jenkins triggers the CI pipeline.
3. Jenkins builds and tests the application.
4. Docker image is created.
5. Image is pushed to AWS ECR.
6. Jenkins updates the Kubernetes manifest repository.
7. Argo CD detects the Git change.
8. Argo CD synchronizes the deployment to Amazon EKS.
9. Application health and metrics are monitored.