# 🚀 Terraform AWS VPC Infrastructure

> Provision AWS VPC, public subnet, Internet Gateway, route table, security group, and EC2 instance using Terraform (Infrastructure as Code).

![AWS](https://img.shields.io/badge/Cloud-AWS-orange?logo=amazonaws)
![Terraform](https://img.shields.io/badge/IaC-Terraform-purple?logo=terraform)
![Windows](https://img.shields.io/badge/Terminal-Windows%20CMD-blue?logo=windows)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📋 Project Information

- **Project Name:** Terraform AWS VPC Infrastructure
- **Author:** Rushikesh Kulkarni
- **Year:** 2026
- **Platform:** Amazon Web Services (AWS)
- **Technology:** Terraform (Infrastructure as Code)

## 📄 Project Report

[View Project Report PDF](project-report/terraform-aws-vpc-infrastructure-project-report.pdf.pdf)

## 📌 Project Overview
# Provision a VPC on AWS with Terraform
This project demonstrates how to provision AWS networking infrastructure using **Terraform (Infrastructure as Code)**.

The objective is to create a custom Virtual Private Cloud (VPC), configure a public subnet, establish internet connectivity, configure security rules, and deploy an Ubuntu EC2 instance.

Instead of manually creating resources through the AWS Console, Terraform automates infrastructure provisioning using reusable configuration files.

## 🏗️ AWS Architecture Diagram

The following diagram illustrates the AWS infrastructure:

![AWS VPC Architecture](architecture/terraform-aws-vpc-architecture.png)

## ☁️ AWS Resources Created

| Resource | Description |
|---|---|
| VPC | Custom network with CIDR 10.0.0.0/16 |
| Public Subnet | Subnet with CIDR 10.0.1.0/24 |
| Internet Gateway | Provides internet connectivity |
| Route Table | Routes internet traffic through the IGW |
| Route Table Association | Associates the public subnet with the route table |
| Security Group | Controls inbound and outbound traffic |
| EC2 Instance | Ubuntu virtual server |
| Key Pair | SSH authentication for EC2 |
| TLS Private Key | Generates SSH key material |

## 🛠️ Technologies Used

- Amazon Web Services (AWS)
- Terraform
- Infrastructure as Code (IaC)
- AWS CLI
- Ubuntu Linux
- SSH

## 📋 Prerequisites

Before deploying this project, install:

1. AWS account
2. AWS CLI
3. Terraform
4. Git
5. SSH client

Configure AWS credentials before running Terraform:

```bash
aws configure
```

## ⚙️ Project Deployment

### 1️⃣ Initialize Terraform

Downloads the required Terraform providers.

```bash
terraform init
```

### 2️⃣ Validate Configuration

Checks Terraform configuration for syntax errors.

```bash
terraform validate
```

### 3️⃣ Preview Infrastructure

Displays the resources Terraform plans to create.

```bash
terraform plan
```

### 4️⃣ Deploy Infrastructure

Creates the AWS resources.

```bash
terraform apply
```

Review the plan and type `yes` when prompted.

### 5️⃣ Connect to EC2

Extract the generated private key:

```bash
terraform output -raw private_key > my-key.pem
```

Set appropriate key permissions:

```bash
chmod 400 my-key.pem
```

Connect to your Ubuntu EC2 instance:

```bash
ssh -i my-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

Replace `YOUR_EC2_PUBLIC_IP` with the actual public IP address.

## 🔐 Security Configuration

The project uses an AWS Security Group to control network traffic.

- SSH access uses TCP port 22.
- Outbound traffic is allowed as configured.
- SSH access should be restricted to your own public IP address rather than allowing access from everyone.
- The EC2 instance uses SSH key-based authentication.

**Security Best Practice:** Never upload private SSH keys, AWS credentials, or Terraform state files containing secrets to GitHub.

## 📸 Project Screenshots

### 1️⃣ ⚙️ Terraform Version and Providers

![Terraform Version](screenshots/screenshots01-terraform-version.png)

### 2️⃣ 📋 Terraform Execution Plan

![Terraform Plan](screenshots/screenshots02-terraform-plan.png)

### 3️⃣ ✅ Terraform Validation

![Terraform Validate](screenshots/screenshots03-terraform-validate.png)

### 4️⃣ 📦 Terraform State List

![Terraform State](screenshots/screenshots04-terraform-state-list.png)

### 5️⃣ 🔐 EC2 SSH Connection

![EC2 SSH Connection](screenshots/screenshots05-ec2-ssh-connection.png)

### 6️⃣ 🧹 Terraform Infrastructure Cleanup

![Terraform Destroy](screenshots/screenshots06-terraform-destroy.png)

## 🧹 Cleanup and Resource Management

To avoid unnecessary AWS charges, destroy the infrastructure when it is no longer needed.

```bash
terraform destroy
```

Review the resources and type `yes` when prompted.

## 🎯 Key Learnings

Through this project, I learned:

- Creating AWS infrastructure using Terraform.
- Understanding VPC and subnet configuration.
- Configuring Internet Gateways and route tables.
- Managing network access through Security Groups.
- Provisioning EC2 instances using Infrastructure as Code.
- Generating SSH keys and connecting to Ubuntu EC2.
- Managing the Terraform deployment lifecycle.

## 👨‍💻 Author

**Rushikesh**

Cloud Engineering | AWS | Terraform | Linux | DevOps



