
📘 Terraform AWS EC2 Deployment — BloomyTech Project

This repository demonstrates how to deploy, configure, and manage an AWS EC2 instance using Terraform.
It walks through every step of the Infrastructure as Code (IaC) workflow — from initialization to destruction — with detailed screenshots for clarity.

🧩 Project Overview

Terraform is an open-source IaC (Infrastructure as Code) tool that allows you to define and provision infrastructure using code.
This project automates the deployment of an EC2 instance on AWS, including Nginx installation via user_data, and demonstrates Terraform’s core lifecycle commands.

🏗️ Project Structure
.
├── main.tf                          # Terraform configuration file
├── terraform.tfstate                # Current state of deployed infrastructure
├── terraform.tfstate.backup         # Backup of previous Terraform state
├── .terraform/                      # Terraform working directory (auto-created)
├── .terraform.lock.hcl              # Provider dependency lock file
├── step1-terraform-init-fmt-validate.jpg
├── step2-terraform-plan-output1.jpg
├── step3-terraform-plan-output2.jpg
├── step4-terraform-apply-output1.jpg
├── step5-terraform-apply-output2.jpg
├── step6-terraform-apply-output3.jpg
├── step7-aws-terraform-apply-output.jpg
├── step8-ssh-login-to-the-instance-and-checking-nginx-install-from-userdata.jpg
├── step9-terraform-destroy-output1.jpg
├── step10-terraform-destroy-output2.jpg
├── step11-terraform-destroy-output3.jpg
├── step12-terraform-destroy-aws-output.jpg
└── step13-terraform-destroy-cli-output.jpg

⚙️ Prerequisites

Before running the Terraform scripts, ensure the following:

🟢 Terraform is installed → Install Terraform

🟢 AWS CLI is installed and configured (aws configure)

🟢 You have valid AWS credentials (Access Key & Secret Key)

🟢 An active AWS account with permissions to create EC2 instances

🟢 Basic understanding of terminal or Git Bash commands

🚀 Terraform Workflow Steps

Below is the full workflow you can follow to recreate the deployment.
Each step is also illustrated with screenshots (stepX-*.jpg) stored in this repository.

STEP 1 — Initialize and Validate Terraform

Run the following commands to initialize and validate your configuration:

terraform init
terraform fmt
terraform validate


📸 Screenshot: 

![Initialize and Validate Terraform](step1-terraform-init-fmt-validate.jpg)



STEP 2 — Plan Infrastructure

Preview the resources Terraform will create:

terraform plan -out=tfplan
terraform show tfplan


📸 Screenshots:

![Plan Infrastructure](step2-terraform-plan-output1.jpg)


![Plan Infrastructure 2](step3-terraform-plan-output2.jpg)




STEP 3 — Apply Configuration

Apply the configuration to create resources on AWS:

terraform apply -auto-approve


📸 Screenshots:


![Apply Configuration](step4-terraform-apply-output1.jpg)

![Apply Configuration](step5-terraform-apply-output2.jpg)

![Apply Configuration](step6-terraform-apply-output3.jpg)

✅ Output: Terraform provisions an EC2 instance with a security group allowing SSH and HTTP traffic.




STEP 4 — Verify AWS Deployment

Login to your AWS Console → EC2 Dashboard → confirm the instance is running.
You can also view this in the CLI output.

📸 Screenshot: 

![Verify AWS Deployment](step7-aws-terraform-apply-output.jpg
)



STEP 5 — SSH into the Instance

Use the public IP from the output to SSH into the EC2 instance:

ssh -i your-key.pem ubuntu@<ec2-public-ip>


Check Nginx installation (installed via user_data script):

systemctl status nginx

📸 Screenshot:

![SSH into the Instance](step8-ssh-login-to-the-instance-and-checking-nginx-install-from-userdata.jpg
)



STEP 6 — Destroy the Infrastructure

Once done, clean up all AWS resources:

terraform destroy -auto-approve


📸 Screenshots:

![Destroy the Infrastructure1](step9-terraform-destroy-output1.jpg
)

![Destroy the Infrastructure2](step9-terraform-destroy-output2.jpg
)

![Destroy the Infrastructure3](step9-terraform-destroy-output3.jpg
)

![aws destroyed output](step12-terraform-destroy-aws-output.jpg
)

![cli destroyed output](step13-terraform-destroy-cli-output.jpg
)

🧠 Key Concepts Demonstrated
Concept	Description
Infrastructure as Code (IaC)	Managing infrastructure using code rather than manual setup.
Terraform State Management	Keeping track of current resources with .tfstate files.
Terraform Workflow	Core commands: init, plan, apply, and destroy.
AWS EC2 Provisioning	Automatically creating virtual machines in the cloud.
User Data Automation	Bootstrapping instances with Nginx installation.
Reproducible Infrastructure	Ensures identical environments across teams or regions.
🧾 Terraform Configuration file (main.tf)

Below is the main.tf file:

terraform {
  required_version = ">= 1.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-2"
}

# Variables
variable "environment" {
  description = "Environment name"
  type        = string
  default     = "dev"
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t2.micro"
}

# Data source - Get latest Ubuntu AMI
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }
}

# Security Group
resource "aws_security_group" "web_sg" {
  name        = "${var.environment}-web-sg"
  description = "Security group for web servers"
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name        = "${var.environment}-web-sg"
    Environment = var.environment
  }
}

# EC2 Instance
resource "aws_instance" "web" {
  ami                    = data.aws_ami.ubuntu.id
  instance_type          = var.instance_type
  key_name               = "segun-peering"
  vpc_security_group_ids = [aws_security_group.web_sg.id]

  user_data = <<-EOF
              #!/bin/bash
              apt-get update
              apt-get install -y nginx
              echo "<h1>Hello from Terraform</h1>" > /var/www/html/index.html
              systemctl start nginx
              systemctl enable nginx
              EOF

  tags = {
    Name        = "${var.environment}-web-server"
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

# Outputs
output "instance_id" {
  description = "ID of the EC2 instance"
  value       = aws_instance.web.id
}

output "instance_public_ip" {
  description = "Public IP of the EC2 instance"
  value       = aws_instance.web.public_ip
}

output "instance_public_dns" {
  description = "Public DNS of the EC2 instance"
  value       = aws_instance.web.public_dns
}




🧰 Useful Commands Reference
Command	Description
terraform init	Initialize Terraform configuration directory.
terraform fmt	Format Terraform files to standard style.
terraform validate	Validate configuration syntax and logic.
terraform plan	Preview infrastructure changes before applying.
terraform apply	Create or modify resources in AWS.
terraform show	Show current state or plan details.
terraform destroy	Remove all managed infrastructure.

All process screenshots are included in this repository for visual reference:

Initialization → step1-terraform-init-fmt-validate.jpg

Planning → step2, step3

Applying → step4, step5, step6, step7

Verification & SSH → step8

Destruction → step9 to step13



🧑‍💻 Author

Name: Agbedeyi Segun
Project: BloomyTech Terraform AWS EC2 Automation
Tools Used: Terraform, AWS, Bash, Git and vscode

🏁 Conclusion

This project serves as a hands-on guide for beginners and intermediate users looking to understand how Terraform automates cloud resource management on AWS.
It covers the complete lifecycle — from initialization to destruction — providing both command-line and visual evidence for each step.

⭐ How to Use / Contribute

Clone the repository:

git clone https://github.com/agbedeyisegun/terraform-aws-ec2-demo.git
cd terraform-aws-ec2-demo


Configure AWS credentials:

aws configure


Initialize and deploy with:

terraform init
terraform apply -auto-approve


Modify the main.tf to suit your needs (e.g., AMI, region, instance type, key_name).

Destroy resources when done:

terraform destroy -auto-approve

🏷️ License

This project is released under the MIT License — you are free to use, modify, and distribute it for personal or commercial purposes.
