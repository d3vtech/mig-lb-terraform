# GCP VM with Nginx using Terraform

This project provisions a MIG and a Load balancer on Google Cloud Platform (GCP) with **Nginx** installed using a startup script.  
Terraform is used for Infrastructure as Code (IaC).

## Prerequisites
- [Terraform](https://developer.hashicorp.com/terraform/downloads) installed
- A GCP project with billing enabled
- Service Account with required IAM roles

## Setup

1. **Create a Service Account and Key**
   - In GCP Console, create a Service Account with appropriate roles.
   - Download the JSON key file and place it in this project directory.

2. **Update `terraform.tfvars`**
   - Set the path to your Service Account key and update variables as needed.
   ```hcl
   credentials_file = "path/to/service-account.json"
   project_id       = "your-gcp-project-id"
   region           = "us-central1"
   zone             = "us-central1-a"

# Run Terraform
terraform init
terraform plan
terraform apply -auto-approve
