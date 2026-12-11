# Automated AWS Infrastructure with Terraform, Docker & GitHub Actions

## Architecture Overview
- **Infrastructure as Code (Terraform):** Provisions an AWS EC2 instance (`t3.micro`) and Security Group (ports 22 & 80) in `ap-southeast-2`.
- **Containerization (Docker):** Lightweight Nginx container serving the web application.
- **CI/CD Automation (GitHub Actions):** Automatically checks Terraform formatting, validates configuration, and builds the Docker image on every push to `main`.

## Quick Start
```bash
terraform init
terraform plan
terraform apply
```

