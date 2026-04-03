#  Terraform Modular AWS Infrastructure Project

##  Overview

This project demonstrates a **production-style modular Terraform setup** to provision AWS infrastructure.
It follows best practices used by DevOps engineers to build **scalable, reusable, and maintainable infrastructure**.

---

##  Architecture

The project provisions:

* VPC (Virtual Private Cloud)
* Public Subnet
* Internet Gateway
* Route Table & Association
* Security Group (SSH & HTTP access)
* EC2 Instance

---

##  Project Structure

```
terraform-aws-vpc-ec2-prj/
│
├── modules/
│   ├── vpc/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   └── ec2/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
│
├── environments/
│   └── dev/
│       ├── main.tf
│       ├── variables.tf
│       └── terraform.tfvars
│
├── provider.tf
└── README.md
```

---

##  Key Features

 ✅ Modular Terraform architecture
 ✅ Reusable infrastructure components
 ✅ Environment-based configuration (dev)
 ✅ Clean separation of concerns
 ✅ Production-level folder structure

---

##  Technologies Used

* Terraform
* AWS (EC2, VPC, Networking)
* Git & GitHub

---

##  How to Deploy

### 1️ Clone the repository

```
git clone https://github.com/<your-username>/terraform-aws-vpc-ec2-prj.git
cd terraform-aws-vpc-ec2-prj
```

### 2️ Configure AWS

```
aws configure
```

### 3️ Navigate to environment

```
cd environments/dev
```

### 4️ Initialize Terraform

```
terraform init
```

### 5️ Plan infrastructure

```
terraform plan
```

### 6️ Apply configuration

```
terraform apply
```

---

##  Security Best Practices

* Sensitive data is excluded using `.gitignore`
* `.terraform/` and `terraform.tfstate` are not committed
* Credentials are managed via AWS CLI configuration

---

##  Key Learnings

* Importance of Terraform modules for scalability
* Managing dependencies between resources
* Handling real-world errors (AMI issues, instance type issues, Git large file issues)
* Clean Git practices and repository management

---

##  Future Enhancements

* Remote backend (S3 + DynamoDB)
* CI/CD integration (Jenkins / GitHub Actions)
* Multi-environment setup (dev, staging, prod)
* Auto-scaling & Load Balancer

---

##  Author

**Srushti Meshram**
DevOps Engineer | AWS Certified

---

##  If you found this useful, consider giving it a star!
