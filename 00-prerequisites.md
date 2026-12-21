# AWS Zero to Hero — Prerequisites and Environment Setup

**Document:** 00 — Prerequisites  
**Purpose:** Prepare a secure workstation and AWS account before Day 1.

> Cost guardrail: Do not launch billable resources until you have checked the service pricing, configured budget notifications, and know how to clean up the resource. Budget alerts are notifications, not hard spending caps.

## 1. What you need

- A computer, internet connection, modern browser, and terminal.
- Windows: Windows Terminal with PowerShell; macOS: Terminal; Linux: a supported shell.
- An email address, phone number, and payment method accepted by AWS for account registration.
- Visual Studio Code or another trusted editor.
- AWS CLI v2, Terraform, and Git.

## 2. Create an AWS account

1. Go to https://aws.amazon.com/ and choose **Create an AWS Account**.
2. Enter an email address and account name; verify the email.
3. Set a strong, unique root-user password.
4. Complete contact, payment, phone, and any requested identity verification.
5. Review the support-plan and billing screens before confirming.
6. Sign in to the AWS Management Console as the root user.

AWS may change its registration screens; follow the current official flow.

### Root-user security

The root user is the original identity for the AWS account and has extensive privileges.

- Enable MFA immediately using an authenticator app or supported security key.
- Do not use root for daily administration.
- Do not create root access keys.
- Never share passwords, MFA codes, recovery codes, access keys, secret keys, or session tokens.
- Protect the email account used for account recovery.

Official guidance: https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html

## 3. Root user, IAM user, role, and IAM Identity Center

| Identity | Meaning | Typical use |
|---|---|---|
| Root user | Original account identity with extensive privileges | Account ownership and tasks that specifically require root |
| IAM user | Long-term identity created in IAM | Legacy or specific cases; not the default for human access |
| IAM role | Identity with permissions assumed to obtain temporary credentials | AWS services, cross-account access, and federation |
| IAM Identity Center user | Workforce identity associated with account assignments and permission sets | Human Console and CLI access |

Prefer IAM Identity Center or federated role-based access for people where available. Day 2 will cover IAM users, roles, policies, and permission design. Do not grant broad administrator access just to make a lab convenient.

## 4. Install AWS CLI v2

AWS CLI sends authenticated requests to AWS service APIs.

### Windows
1. Follow the official AWS CLI v2 installation guide: https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html
2. Run the official installer.
3. Reopen PowerShell or Windows Terminal.
4. Verify:

```powershell
aws --version
```

### macOS with Homebrew

```bash
brew install awscli
aws --version
```

### Linux
Use the official installation guide above. Avoid unofficial installers.

## 5. Configure CLI access using IAM Identity Center

This is the preferred human-access method when IAM Identity Center is configured. You need an Identity Center user, an AWS account assignment, a permission set, the start URL, and the Identity Center Region.

```bash
aws configure sso
```

Follow the prompts and choose a profile name such as `aws-learning`.

Sign in:

```bash
aws sso login --profile aws-learning
```

Verify the authenticated identity:

```bash
aws sts get-caller-identity --profile aws-learning
```

Check the configured Region:

```bash
aws configure get region --profile aws-learning
```

`get-caller-identity` is a read-only identity check; it does not create infrastructure.

If Identity Center is not configured, do not assume SSO login will work. We will cover access provisioning in the IAM lesson. For a work account, use the organisation's approved access process. Avoid long-lived access keys for routine human access.

## 6. Install Terraform

Terraform declares desired infrastructure in configuration files and manages it through provider APIs.

### Windows
Use https://developer.hashicorp.com/terraform/install. Install the official binary or use a supported package manager, then reopen the terminal.

```powershell
terraform version
```

### macOS

```bash
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
terraform version
```

### Terraform safety
- `terraform plan` previews proposed changes.
- `terraform apply` can create or modify billable resources.
- `terraform destroy` can delete resources.
- State files can contain sensitive data. Protect them.
- Never commit credentials, secret values, or Terraform state to a public repository.

## 7. Install Git and an editor

Windows: https://git-scm.com/downloads  
macOS:

```bash
brew install git
git --version
```

Install Visual Studio Code from https://code.visualstudio.com/. Later, useful extensions include HashiCorp Terraform, AWS Toolkit, and YAML support.

## 8. EC2 connection from Windows or another terminal

We will launch and secure an EC2 instance in the compute module. Do not launch one just to test connectivity before learning its cost and network exposure.

### Linux EC2: SSH from Windows PowerShell / Windows Terminal

Requirements:
- Instance public IP/DNS or private network route.
- A permitted network path.
- Security group permits TCP 22 only from a trusted source IP, if using public SSH.
- Correct private key and OS username.
- Instance is running and SSH service is available.

Example:

```powershell
ssh -i "C:\path\to\key.pem" ec2-user@PUBLIC_IP
```

The username depends on the AMI. Common examples are `ec2-user` for Amazon Linux and `ubuntu` for Ubuntu. Keep the private key private. If SSH says the key permissions are too open, restrict file access to your Windows account and approved administrators.

### Systems Manager Session Manager

Session Manager can provide managed shell access without opening inbound SSH, if configured correctly.

Typical requirements:
- SSM Agent installed and running.
- Instance role has required Systems Manager permissions.
- Instance can reach Systems Manager endpoints through internet access or suitable VPC endpoints.
- Operator identity has permission to start a session.

Example:

```bash
aws ssm start-session --target i-INSTANCEID --profile aws-learning --region ap-south-1
```

Replace the example instance ID only after an appropriately configured instance exists.

### Windows EC2

Windows Server instances are commonly accessed using Remote Desktop Protocol (RDP). Restrict RDP to a trusted network or use a managed access design. Do not expose RDP broadly to the internet. Prefer managed access patterns such as Systems Manager where supported.

## 9. Cost and safety guardrails

1. Open AWS Billing and Cost Management.
2. Review the free-tier or free-plan terms that apply to your account; do not assume every service is free.
3. Configure an AWS Budget with email notifications.
4. Check pricing before each lab.
5. Record resources created and cleanup steps.
6. Check for running resources after each lab.

Pricing: https://aws.amazon.com/pricing/  
Budgets: https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html

## 10. Create the course workspace

### macOS / Linux

```bash
mkdir -p ~/aws-zero-to-hero/{day-01,day-02,terraform,scripts,architecture}
cd ~/aws-zero-to-hero
```

### Windows PowerShell

```powershell
$root = "$HOME\aws-zero-to-hero"
New-Item -ItemType Directory -Force -Path "$root\day-01","$root\day-02","$root\terraform","$root\scripts","$root\architecture"
Set-Location $root
```

Suggested structure:

```text
aws-zero-to-hero/
├── day-01/
├── day-02/
├── terraform/
├── scripts/
└── architecture/
```

## 11. Verification checklist

- [ ] AWS account created and email verified.
- [ ] Root-user MFA enabled; no root access keys created.
- [ ] AWS CLI v2 installed.
- [ ] Terraform installed.
- [ ] Git installed.
- [ ] Editor installed.
- [ ] AWS access method understood and provisioned.
- [ ] `aws sts get-caller-identity` succeeds if access is configured.
- [ ] Billing notifications reviewed.
- [ ] Course workspace created.
- [ ] No unnecessary billable resources launched.

## 12. Official references

- AWS getting started: https://aws.amazon.com/getting-started/
- Root-user best practices: https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html
- IAM best practices: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
- AWS CLI guide: https://docs.aws.amazon.com/cli/latest/userguide/
- Terraform install: https://developer.hashicorp.com/terraform/install
- EC2 connection methods: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect.html

**Completion gate:** Begin Day 1 after reviewing account security and verifying local tools. CLI authentication can be completed during the IAM lesson if Identity Center access has not yet been provisioned.
