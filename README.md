# VPC Terraform Project

## What this project does
Creates AWS networking infrastructure using Terraform:
- VPC (10.0.0.0/16)
- Public Subnet (10.0.2.0/24)
- Private Subnet (10.0.1.0/24)
- Internet Gateway
- Route Table with public internet access

## How to run
```bash
terraform init
terraform plan
terraform apply
terraform destroy
```

## Region
eu-north-1 (Stockholm)
