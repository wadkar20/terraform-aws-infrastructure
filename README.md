# Terraform AWS Infrastructure

Infrastructure as Code for AWS using Terraform.

## Overview
This Terraform configuration creates:
- VPC with custom CIDR
- Public subnet
- Internet Gateway
- Security groups for web servers

## Prerequisites
- Terraform >= 1.0
- AWS CLI configured
- AWS credentials

## Usage

### Initialize Terraform
```bash
terraform init
```

### Plan Infrastructure
```bash
terraform plan
```

### Apply Configuration
```bash
terraform apply
```

### Destroy Infrastructure
```bash
terraform destroy
```

## Variables
Edit `variables.tf` or create `terraform.tfvars`:
```hcl
aws_region   = "ap-south-1"
project_name = "myapp"
environment  = "dev"
```

## Author
Sakshi Wadkar - DevOps Engineer



