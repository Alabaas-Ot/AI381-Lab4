# AI381 Lab 4 — Terraform Local Deployment

## Project Overview
Terraform manages a Docker-based deployment of the Customer Churn Prediction API.

## Architecture
- Docker image: ghcr.io/alabaas-ot/customer-churn-mlops:lab4
- Docker network: net-ai381-alabass
- API container: api-ai381-alabass
- API endpoint: http://localhost:8080

## Local Deployment
Run from infra-local/:
```bash
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan
terraform apply -auto-approve
curl http://localhost:8080/health
```

## Drift Detection
- Terraform detected and repaired a changed Docker restart policy.
- Terraform detected and recreated a manually removed API container.

## Rebuild Measurement
Measured rebuild time: 5 seconds.

## CI Pipeline
- Terraform formatting, initialization and validation.
- Trivy security scan.
- Terraform plan and pull request comment.

## Repository
https://github.com/Alabaas-Ot/AI381-Lab4
