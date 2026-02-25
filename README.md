# Terraform AWS Deployment Guide

**A Step-by-Step Guide to Deploying AWS Resources**

*Environment-Agnostic | Beginner-Friendly | Production-Ready*

---

## Table of Contents

1. [Overview](#1-overview)
2. [Prerequisites](#2-prerequisites)
3. [Project Structure](#3-project-structure)
4. [Deployment Workflow](#4-deployment-workflow)
   - [Step 1: Clone the Repository](#step-1-clone-the-repository)
   - [Step 2: Initialize Terraform](#step-2-initialize-terraform)
   - [Step 3: Generate an Execution Plan](#step-3-generate-an-execution-plan)
   - [Step 4: Review the Plan](#step-4-review-the-plan)
   - [Step 5: Apply the Changes](#step-5-apply-the-changes)
5. [Post-Deployment Verification](#5-post-deployment-verification)
6. [Common Commands Reference](#6-common-commands-reference)
7. [Troubleshooting](#7-troubleshooting)
8. [Best Practices](#8-best-practices)
9. [Quick Deployment Checklist](#9-quick-deployment-checklist)
10. [Appendix: .gitignore for Terraform](#appendix-gitignore-for-terraform)

---

## 1. Overview

This guide walks you through deploying AWS resources using Terraform, from initial setup to production deployment. It is designed to be environment-agnostic, meaning the same workflow applies whether you are deploying to development, staging, or production.

> **ℹ️ Who This Guide Is For**
>
> Engineers who need to deploy infrastructure changes using Terraform. No prior Terraform experience is required, but basic familiarity with AWS and the command line is assumed.

---

## 2. Prerequisites

Before you begin, ensure you have the following tools installed and configured on your workstation.

| Tool | Minimum Version | How to Verify |
|------|----------------|---------------|
| Terraform | v1.5+ | `terraform --version` |
| AWS CLI | v2.x | `aws --version` |
| Git | v2.x | `git --version` |
| AWS Credentials | Configured via SSO or IAM keys | `aws sts get-caller-identity` |

> **⚠️ Important**
>
> Always verify your AWS identity before running any Terraform commands. Run: `aws sts get-caller-identity` — Confirm the account number and role match your target environment.

---

## 3. Project Structure

A well-organized Terraform project follows a standard directory layout. Below is the recommended structure used across all environments.

```
terraform-project/
├── modules/                  # Reusable infrastructure modules
│   ├── vpc/
│   ├── ec2/
│   └── rds/
├── environments/             # Environment-specific configurations
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   ├── terraform.tfvars
│   │   └── backend.tf
│   ├── staging/
│   └── prod/
├── .gitignore
└── README.md
```

| File | Purpose |
|------|---------|
| `main.tf` | Core resource definitions and module calls |
| `variables.tf` | Input variable declarations with types and descriptions |
| `outputs.tf` | Values exported after deployment (IDs, endpoints, etc.) |
| `terraform.tfvars` | Environment-specific variable values (not committed for prod) |
| `backend.tf` | Remote state configuration (S3 bucket, DynamoDB lock table) |

---

## 4. Deployment Workflow

Every Terraform deployment follows the same five-step workflow regardless of environment.

```
1. Clone  →  2. Init  →  3. Plan  →  4. Review  →  5. Apply
```

### Step 1: Clone the Repository

Start by cloning the infrastructure repository and navigating to the correct environment directory.

```bash
git clone <repository-url>
cd terraform-project/environments/<environment>
```

> **✅ Tip**
>
> Replace `<environment>` with your target: `dev`, `staging`, or `prod`. Each environment directory contains its own state configuration and variable values.

### Step 2: Initialize Terraform

Initialization downloads provider plugins, configures the remote backend, and prepares the working directory. This must be run once per environment or whenever backend configuration changes.

```bash
terraform init
```

**What `terraform init` does:**

- Downloads required provider plugins (e.g., AWS provider) to `.terraform/`
- Configures the remote backend (S3 + DynamoDB) for state storage and locking
- Downloads and caches module source code from the `modules/` directory or remote registries

**Expected output:**

```
Initializing the backend...
Initializing provider plugins...
Terraform has been successfully initialized!
```

> **⚠️ Troubleshooting**
>
> If init fails with a backend error, verify: (1) Your AWS credentials have access to the S3 state bucket, (2) The DynamoDB lock table exists, (3) The `backend.tf` configuration matches your environment.

### Step 3: Generate an Execution Plan

The plan command compares your Terraform configuration against the current state and shows exactly what will change. Nothing is modified at this stage.

```bash
terraform plan -out=tfplan
```

**The `-out=tfplan` flag** saves the plan to a file. This ensures the exact changes you reviewed are what get applied in Step 5 — no surprises.

**Reading the plan output:**

| Symbol | Meaning | Action |
|--------|---------|--------|
| `+` (green) | Resource will be created | New infrastructure added |
| `-` (red) | Resource will be destroyed | Existing infrastructure removed |
| `~` (yellow) | Resource will be updated in-place | Modification without replacement |
| `-/+` (red/green) | Resource will be replaced (destroy + create) | Forced recreation — potential downtime |

> **⚠️ Critical Warning**
>
> Pay close attention to any `-/+` (replace) operations. These destroy and recreate resources, which can cause downtime, data loss, or IP address changes. Always verify these are expected before proceeding.

### Step 4: Review the Plan

This is the most important step. Before applying, carefully verify the plan output against your expectations.

**Review checklist:**

- [ ] **Correct resource count:** Does the number of additions, changes, and destructions match what you expect?
- [ ] **No unexpected destroys:** Are any resources being destroyed that should not be?
- [ ] **Correct environment:** Verify resource names and tags reference the right environment (dev/staging/prod).
- [ ] **No sensitive data exposed:** Ensure passwords, keys, or secrets are not in plain text in the output.
- [ ] **Replace operations justified:** If any `-/+` operations exist, confirm they are intentional and downtime is acceptable.

> **✅ Best Practice**
>
> For production deployments, have a second engineer review the plan output before proceeding to apply. Share the plan output via your team's review process (e.g., PR comment, Slack thread).

### Step 5: Apply the Changes

Once the plan has been reviewed and approved, apply it to create or modify the AWS resources.

```bash
terraform apply tfplan
```

By passing the saved plan file (`tfplan`), Terraform applies exactly what was reviewed — it will not re-calculate or prompt for confirmation.

**Expected output:**

```
Apply complete! Resources: 3 added, 1 changed, 0 destroyed.

Outputs:
  vpc_id = "vpc-0abc123def456"
  public_subnet_ids = ["subnet-0aa...", "subnet-0bb..."]
```

---

## 5. Post-Deployment Verification

After a successful apply, verify your resources were created correctly.

**Verify outputs:**

```bash
terraform output
```

**Verify state:**

```bash
terraform state list
```

**Verify in AWS Console or CLI:**

```bash
# Example: verify an EC2 instance
aws ec2 describe-instances --filters "Name=tag:Environment,Values=<env>" \
  --query "Reservations[].Instances[].{ID:InstanceId,State:State.Name}" \
  --output table
```

---

## 6. Common Commands Reference

| Command | Description |
|---------|-------------|
| `terraform init` | Initialize working directory and download providers |
| `terraform plan` | Preview changes without modifying infrastructure |
| `terraform apply` | Apply the planned changes to create/modify resources |
| `terraform destroy` | Destroy all resources managed by the current state |
| `terraform output` | Display output values from the state |
| `terraform state list` | List all resources tracked in state |
| `terraform fmt` | Format configuration files to canonical style |
| `terraform validate` | Validate configuration syntax and internal consistency |
| `terraform import <addr> <id>` | Import an existing AWS resource into Terraform state |
| `terraform taint <addr>` | Mark a resource for recreation on next apply |

---

## 7. Troubleshooting

| Issue | Cause | Resolution |
|-------|-------|------------|
| State lock error | Another process or user is running Terraform against the same state | Wait for the other process to finish, or run: `terraform force-unlock <LOCK_ID>` |
| Provider authentication error | AWS credentials expired or misconfigured | Run: `aws sts get-caller-identity` to verify, then refresh credentials |
| Resource already exists | Resource was created outside of Terraform | Import it: `terraform import <resource_address> <aws_id>` |
| Plan shows unexpected changes | Manual changes were made in AWS console | Run: `terraform refresh` to sync state, then re-plan |
| Module source not found | Module path changed or init not run after changes | Run: `terraform init -upgrade` |

---

## 8. Best Practices

### State Management

- Always use remote state (S3 + DynamoDB) to prevent state conflicts and enable team collaboration.
- Never manually edit the state file. Use `terraform state mv` or `terraform import` instead.
- Enable S3 versioning on the state bucket so you can recover from accidental state corruption.

### Security

- Never commit secrets, API keys, or passwords to version control. Use AWS Secrets Manager or SSM Parameter Store.
- Mark sensitive variables with `sensitive = true` in `variables.tf` to prevent them from appearing in plan output.
- Use IAM roles with least-privilege permissions for Terraform execution.

### Code Quality

- Run `terraform fmt` before committing to maintain consistent formatting across the team.
- Run `terraform validate` to catch syntax errors before planning.
- Tag all resources with `Environment`, `Team`, and `ManagedBy = "terraform"` for traceability.
- Use modules for reusable components. Keep environment directories thin — they should only call modules and set variables.

---

## 9. Quick Deployment Checklist

| # | Action |
|---|--------|
| 1 | Verify AWS identity: `aws sts get-caller-identity` |
| 2 | Navigate to the correct environment directory |
| 3 | Pull latest changes: `git pull origin main` |
| 4 | Initialize Terraform: `terraform init` |
| 5 | Generate plan: `terraform plan -out=tfplan` |
| 6 | Review plan output for unexpected changes |
| 7 | Get peer approval (required for production) |
| 8 | Apply changes: `terraform apply tfplan` |
| 9 | Verify outputs: `terraform output` |
| 10 | Validate resources in AWS Console or CLI |
| 11 | Commit any configuration changes and push to Git |

---

## Appendix: .gitignore for Terraform

Add this to your `.gitignore` to prevent committing sensitive or unnecessary files.

```gitignore
# Terraform
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
tfplan
crash.log

# Sensitive variable files
*.tfvars
!example.tfvars

# OS files
.DS_Store
```
