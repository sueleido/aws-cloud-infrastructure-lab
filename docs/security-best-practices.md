# AWS Security Best Practices Checklist

1. **Identity & Access Management (IAM)**
   - Never use the AWS root account for daily operations; enforce MFA on root and all IAM users.
   - Prefer temporary credentials via IAM Roles / STS over long-lived IAM access keys.
   - Scope policies to specific ARNs and conditions (see `iam/least-privilege-ec2-policy.json`).

2. **Network Security (VPC)**
   - Place compute and database tiers in private subnets without public IP addresses (`MapPublicIpOnLaunch: false`).
   - Restrict Security Group ingress rules using Security Group references instead of `0.0.0.0/0` whenever possible.
   - Enable VPC Flow Logs for visibility into accepted and rejected network traffic.

3. **Data Protection & Logging**
   - Enable S3 Block Public Access at both account and bucket levels.
   - Enforce encryption at rest (SSE-S3 or SSE-KMS) and in transit (TLS 1.2+).
   - Centralize audit logs with AWS CloudTrail and monitor anomalies via Amazon CloudWatch Alarms.
