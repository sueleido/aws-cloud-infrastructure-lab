<div align="center">
  <h1>☁️ AWS Cloud Infrastructure Lab</h1>
  <p><b>Multi-AZ VPC Architecture, Least-Privilege IAM Policies & CloudFormation Reference Lab</b></p>
  <p>
    <img src="https://img.shields.io/badge/AWS-Architecture-0d1117?style=for-the-badge&logo=amazonaws&logoColor=38bdf8" alt="AWS" />
    <img src="https://img.shields.io/badge/VPC-Multi--AZ-0d1117?style=for-the-badge&logo=amazonaws&logoColor=a855f7" alt="VPC" />
    <img src="https://img.shields.io/badge/IAM-Least_Privilege-0d1117?style=for-the-badge&logo=amazonaws&logoColor=38bdf8" alt="IAM" />
    <img src="https://img.shields.io/badge/CloudFormation-IaC-0d1117?style=for-the-badge&logo=amazonaws&logoColor=a855f7" alt="CloudFormation" />
  </p>
</div>

---

## 🎯 Objective

This repository provides a **production-inspired AWS Cloud Infrastructure reference lab** focused on network segmentation, high availability across Availability Zones, least-privilege IAM access control, and declarative provisioning with AWS CloudFormation.

> ⚠️ **Safety & Cost Notice:** This repository is designed for architectural study, template validation (`cfn-lint` / `aws cloudformation validate-template`), and security review. Do **not** deploy resources to a live AWS account without reviewing cost implications (e.g., NAT Gateways, Application Load Balancers, and RDS instances incur hourly charges).

---

## 🏗️ Reference Architecture

```mermaid
flowchart TB
    Internet(["🌐 Internet / Users"]) --> R53["Route 53 (DNS)"]
    R53 --> IGW["Internet Gateway (IGW)"]

    subgraph VPC["AWS VPC (10.0.0.0/16)"]
        IGW --> ALB["Application Load Balancer"]

        subgraph AZ1["Availability Zone A"]
            PubA["Public Subnet A\n10.0.1.0/24"]
            PrivA["Private App Subnet A\n10.0.11.0/24"]
            DBA["Private DB Subnet A\n10.0.21.0/24"]
        end

        subgraph AZ2["Availability Zone B"]
            PubB["Public Subnet B\n10.0.2.0/24"]
            PrivB["Private App Subnet B\n10.0.12.0/24"]
            DBB["Private DB Subnet B\n10.0.22.0/24"]
        end

        ALB --> PrivA
        ALB --> PrivB
        PrivA --> DBA
        PrivB --> DBB
    end

    PrivA -.->|"Metrics & Logs"| CW["Amazon CloudWatch"]
    PrivB -.->|"Metrics & Logs"| CW
    IAM["IAM Roles (Least Privilege)"] -.->|"Instance Profile"| PrivA
    IAM -.->|"Instance Profile"| PrivB
```

---

## 🧰 Technologies & AWS Services

| Service / Tool | Purpose in Architecture |
| :--- | :--- |
| **Amazon VPC** | Isolated virtual network (`10.0.0.0/16`) with public and private tiers across 2 AZs |
| **Amazon EC2** | Application tier compute running in private subnets behind an ALB |
| **Amazon S3** | Encrypted object storage for application artifacts and access logs |
| **AWS IAM** | Role-based access control using least-privilege policies and instance profiles |
| **Amazon CloudWatch** | Centralized metrics, log aggregation, and threshold-based alarms |
| **Amazon Route 53** | DNS routing and health checks |
| **AWS CloudFormation** | Declarative YAML template for reproducible network provisioning |

---

## 📁 Directory Structure

```text
aws-cloud-infrastructure-lab/
├── README.md
├── .gitignore
├── architecture/
│   └── vpc-design.md                  # CIDR plan, subnetting, routing & NAT strategy
├── cloudformation/
│   └── vpc-network.yaml               # Validated CloudFormation VPC + Subnets + SG template
├── docs/
│   └── security-best-practices.md     # IAM, SG, NACL, S3 & CloudWatch security checklist
└── iam/
    ├── assume-role-trust-policy.json  # EC2 service role trust policy
    └── least-privilege-ec2-policy.json# Scoped S3 & CloudWatch Logs permissions
```

---

## 🚀 Practical Usage & Validation (Zero-Cost)

You can validate the CloudFormation template and IAM JSON policies locally without creating any AWS resources:

### 1. Validate IAM Policies (JSON Syntax)
```bash
python3 -m json.tool iam/least-privilege-ec2-policy.json > /dev/null && echo "Valid IAM Policy JSON"
python3 -m json.tool iam/assume-role-trust-policy.json > /dev/null && echo "Valid Trust Policy JSON"
```

### 2. Lint CloudFormation Template (Optional: requires `cfn-lint`)
```bash
pip install cfn-lint
cfn-lint cloudformation/vpc-network.yaml
```

### 3. Validate with AWS CLI (Dry Validation Only — No Provisioning)
```bash
aws cloudformation validate-template --template-body file://cloudformation/vpc-network.yaml
```

---

## 🔐 Security Best Practices Applied

- **Zero Hardcoded Credentials:** Applications in EC2 assume an IAM Instance Profile rather than storing `AWS_ACCESS_KEY_ID` or `AWS_SECRET_ACCESS_KEY`.
- **Network Isolation:** Application and database workloads reside in private subnets with no direct public IP exposure.
- **Least-Privilege IAM:** `iam/least-privilege-ec2-policy.json` scopes S3 access to a specific bucket prefix and restricts CloudWatch actions to log streams and metrics.
- **Defense in Depth:** Security Groups enforce stateful port-level filtering between ALB, App, and DB tiers.

See [docs/security-best-practices.md](docs/security-best-practices.md) for the full checklist.

---

## 🔮 Future Improvements

- Add AWS WAF rules in front of the Application Load Balancer.
- Integrate VPC Flow Logs forwarding to CloudWatch Logs / S3 for network forensics.
- Add GitHub Actions CI workflow to automatically run `cfn-lint` and `checkov` on pull requests.
