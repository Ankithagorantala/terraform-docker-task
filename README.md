# TASK 3: Infrastructure as Code (IaC) Using Terraform and Docker

## 1. Task Objective
To create and manage Docker infrastructure using Terraform. This task demonstrates Infrastructure as Code (IaC) by automating the creation of a Docker image and container.

## 2. Tools Used
- Terraform
- Docker
- Docker Desktop
- Visual Studio Code
- Nginx

## 3. Task Implementation

1. Installed and verified Terraform and Docker.
2. Configured the Docker provider in Terraform.
3. Downloaded the Nginx Docker image.
4. Created a Docker container using Terraform.
5. Verified the running container using the `docker ps` command.
6. Accessed the Nginx web server through localhost.
7. Checked infrastructure details using Terraform state commands.
8. Verified the container in Docker Desktop.
9. Destroyed the infrastructure using Terraform.

## 4. Terraform Configuration

File: `main.tf`

The Terraform configuration file contains the Docker provider, Docker image resource and Docker container resource.

## 5. Terraform Commands Executed

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
docker ps
terraform state list
terraform state show docker_container.nginx
terraform destroy
```

## 6. Docker Configuration

- Docker Image: nginx:latest
- Container Name: terraform-nginx
- Internal Port: 80
- External Port: 8082

## 7. Execution Screenshots

The following screenshots are included as proof of task execution:

1. main.tf – Terraform configuration code.
2. Terraform Init – Provider initialization.
3. Terraform Fmt, Validate and Plan – Code formatting, validation and execution plan.
4. Terraform Apply – Successful resource creation.
5. Docker PS – Running container verification.
6. Localhost – Nginx welcome page.
7. Terraform State List and Show – Infrastructure state verification.
8. Docker Desktop – Running container verification.
9. Terraform Destroy – Successful infrastructure deletion.

All execution screenshots are available in the `screenshots` folder.

## 8. Result

Successfully created, verified, managed and destroyed a local Docker container using Terraform.

This task demonstrates the practical implementation of Infrastructure as Code (IaC) using Terraform and Docker.