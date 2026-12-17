# AWS Infrastructure Automation Using Terraform

An **Infrastructure as Code (IaC)** project that provisions and manages AWS networking and compute resources in **`ap-south-2`** using **Terraform** (`hashicorp/aws ~> 6.0`), **Visual Studio Code**, and **Windows PowerShell**.

---

## Tech Stack

| Category | Tools & Services |
| --- | --- |
| **IaC & Provider** | Terraform, AWS Provider (`hashicorp/aws` `v6.74.0`) |
| **Cloud Networking** | Amazon VPC, Public Subnet, Internet Gateway, Route Table |
| **Compute & OS** | Amazon EC2 (`t3.micro`), Amazon Linux 2023, Nginx |
| **Workstation** | Visual Studio Code, Windows PowerShell, Git & GitHub |

---

## Architecture

![AWS Infrastructure Automation Architecture](screenshot/architecture-diagram.png)

1. **Terraform Configuration** defines the AWS provider (`provider.tf`), VPC networking (`network.tf`), and EC2 web server (`main.tf`).
2. **PowerShell & Terraform CLI** initialize, validate, plan, and apply changes through the AWS Provider API.
3. **AWS Cloud (`ap-south-2`)** hosts the **`DevOps-VPC` (`10.0.0.0/16`)**, **`DevOps-Public-Subnet` (`10.0.1.0/24` in `ap-south-2a`)**, **`DevOps-Internet-Gateway`**, and **`DevOps-Public-Route-Table`** routing `0.0.0.0/0` to the Internet Gateway.

> **Note:** The newly created VPC and its networking resources are separate from the existing Terraform-managed EC2 instance (`Terraform-Web-Server`). The existing EC2 instance was not moved or replaced.

---

## Project Configuration

| Setting | Value |
| --- | --- |
| **AWS Region** | `ap-south-2` |
| **VPC CIDR** | `10.0.0.0/16` (`DevOps-VPC`) |
| **Public Subnet CIDR** | `10.0.1.0/24` (`DevOps-Public-Subnet`) |
| **Availability Zone** | `ap-south-2a` |
| **EC2 Instance** | `t3.micro` (`Terraform-Web-Server`) |
| **Operating System / Web** | Amazon Linux 2023 / Nginx |

---

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) installed (check with `terraform -version`)
- [AWS CLI](https://aws.amazon.com/cli/) configured with `aws configure`, using an IAM user with EC2 and VPC permissions
- An AWS account (review pricing for your region before applying)

---

## How to Run

```bash
git clone https://github.com/Nadesh-M/aws-terraform-infrastructure.git
cd aws-terraform-infrastructure
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

### Cleanup

To avoid unnecessary AWS charges, destroy the resources when you are done:

```bash
terraform destroy
```

---

## Setup & Execution Walkthrough

### 1. Define Infrastructure in VS Code
Configure the AWS provider (`provider.tf`), VPC networking stack (`network.tf`), and EC2 definition (`main.tf`) inside the workspace:

![VS Code Terraform Configuration](screenshot/vscode-terraform-config.png)

### 2. Initialize, Format, Validate & Plan
Run Terraform setup and pre-deployment checks from Windows PowerShell:

```powershell
terraform init
terraform fmt
terraform validate
terraform plan
```

![PowerShell Terraform Init Format Validate Plan](screenshot/powershell-terraform-init-plan.png)

### 3. Apply Infrastructure & Verify State
Deploy the five networking resources and inspect the Terraform state:

```powershell
terraform apply
terraform state list
```

![PowerShell Terraform Apply and State List](screenshot/powershell-terraform-apply.png)

### 4. Provisioned AWS Resources

**Created in this apply (5):**

| Resource Address | AWS Resource | Name Tag | Description |
| --- | --- | --- | --- |
| `aws_vpc.main` | VPC | `DevOps-VPC` | Dedicated virtual network (`10.0.0.0/16`) |
| `aws_subnet.public` | Public Subnet | `DevOps-Public-Subnet` | Public subnet (`10.0.1.0/24`, `ap-south-2a`) |
| `aws_internet_gateway.igw` | Internet Gateway | `DevOps-Internet-Gateway` | Provides internet access for the VPC |
| `aws_route_table.public` | Route Table | `DevOps-Public-Route-Table` | Routes `0.0.0.0/0` to Internet Gateway |
| `aws_route_table_association.public` | Route Table Association | n/a | Associates `DevOps-Public-Subnet` with `DevOps-Public-Route-Table` |

**Previously deployed (1):**

| Resource Address | AWS Resource | Name Tag | Description |
| --- | --- | --- | --- |
| `aws_instance.web_server` | EC2 Instance | `Terraform-Web-Server` | Existing Terraform-managed web server (`t3.micro`) |

![AWS Provisioned Resources Overview](screenshot/aws-resources-overview.png)

---

## Project Structure

```text
.
├── .gitignore
├── .terraform.lock.hcl
├── README.md
├── main.tf
├── network.tf
├── provider.tf
└── screenshot/
    ├── architecture-diagram.png
    ├── vscode-terraform-config.png
    ├── powershell-terraform-init-plan.png
    ├── powershell-terraform-apply.png
    └── aws-resources-overview.png
```

---

## Project Result

Successfully provisioned five new AWS networking resources using Terraform:

```text
Apply complete! Resources: 5 added, 0 changed, 0 destroyed.
```

---

## Security Notes

- AWS credentials are never committed to this repository.
- `.gitignore` excludes `.terraform/`, `*.tfstate`, and `*.tfvars` so state files and secrets stay local.
- `.terraform.lock.hcl` is committed on purpose to pin provider versions.

---

## Future Improvements

- Store Terraform state remotely in S3 with DynamoDB state locking
- Add a security group for the EC2 instance (restrict SSH, allow HTTP)
- Add a private subnet with a NAT Gateway
- Refactor networking into reusable Terraform modules
- Add a GitHub Actions workflow to run `terraform fmt`, `validate`, and `plan` on every pull request

---

## Skills Demonstrated

- Infrastructure as Code (IaC) & Terraform Configuration
- AWS VPC, Public Subnet, Internet Gateway & Route Table Management
- Amazon EC2, Amazon Linux 2023 & Nginx Deployment
- PowerShell & Visual Studio Code DevOps Workflow
- Git & GitHub Version Control
