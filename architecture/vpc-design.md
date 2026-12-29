# VPC Network Design & CIDR Allocation

## 1. IP Addressing Plan

- **VPC CIDR:** `10.0.0.0/16` (65,536 total IPv4 addresses)
- **Availability Zones:** `us-east-1a` and `us-east-1b` (2 AZs for high availability)

| Tier | Subnet Name | CIDR Block | Usable IPs | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| Public | `subnet-public-az1` | `10.0.1.0/24` | 251 | ALB, Bastion / NAT Gateway |
| Public | `subnet-public-az2` | `10.0.2.0/24` | 251 | ALB, Redundant NAT Gateway |
| Private App | `subnet-app-az1` | `10.0.11.0/24` | 251 | Application EC2 / Containers |
| Private App | `subnet-app-az2` | `10.0.12.0/24` | 251 | Application EC2 / Containers |
| Private DB | `subnet-db-az1` | `10.0.21.0/24` | 251 | RDS Primary / Cache |
| Private DB | `subnet-db-az2` | `10.0.22.0/24` | 251 | RDS Standby / Replica |

> Note: AWS reserves 5 IP addresses per subnet (`.0`, `.1`, `.2`, `.3`, and `.255` in a `/24`).

## 2. Routing Strategy

- **Public Route Table (`rt-public`)**:
  - `10.0.0.0/16` -> `local`
  - `0.0.0.0/0` -> `Internet Gateway (igw)`
- **Private App Route Table (`rt-private-app`)**:
  - `10.0.0.0/16` -> `local`
  - `0.0.0.0/0` -> `NAT Gateway` (outbound OS updates / API calls only)
- **Private DB Route Table (`rt-private-db`)**:
  - `10.0.0.0/16` -> `local` (no internet egress route)

## 3. Security Group Chaining

1. `sg-alb`: Allows `TCP/80` and `TCP/443` from `0.0.0.0/0`.
2. `sg-app`: Allows `TCP/8080` **only** from `sg-alb`.
3. `sg-db`: Allows `TCP/5432` **only** from `sg-app`.
