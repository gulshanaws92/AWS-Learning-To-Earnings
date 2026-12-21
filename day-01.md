# AWS Zero to Hero — Day 1

**Lesson:** Cloud Computing and AWS Fundamentals  
**Level:** Beginner foundation  
**Outcome:** Explain what AWS is, why organisations use it, and how AWS global infrastructure is organised.

## 1. Learning objectives

By the end of this lesson, you should be able to:
1. Explain cloud computing in simple language.
2. Compare on-premises and cloud infrastructure.
3. Explain AWS and identify common services.
4. Explain why organisations adopt AWS and understand trade-offs.
5. Distinguish Region, Availability Zone (AZ), data centre, and Edge Location.
6. Explain multi-AZ availability and the Shared Responsibility Model.
7. Compare AWS Console, CLI, and Terraform.
8. Draw and explain a basic multi-tier AWS architecture.

## 2. What is cloud computing?

Cloud computing is the on-demand delivery of computing resources—such as compute, storage, databases, networking, and software—over a network, usually with usage-based pricing.

Instead of buying and operating every physical server and storage device, an organisation can provision services from a cloud provider.

### Banking example

A bank launching a payment application traditionally needs physical servers, storage, network switches, firewalls, load balancers, data-centre space, power, cooling, operating systems, databases, backup, and DR facilities.

With cloud infrastructure, the bank can provision virtual compute, storage, networking, and managed databases through provider services. It still has to design, secure, operate, and govern the application.

### On-premises versus cloud

| Area | On-premises | Cloud |
|---|---|---|
| Hardware | Organisation purchases and owns it | Provider owns underlying infrastructure |
| Provisioning | Procurement and installation may take time | Often provisioned through console or APIs |
| Capacity | Purchased and planned in advance | Can often be scaled on demand |
| Physical maintenance | Organisation manages equipment | Provider manages physical infrastructure |
| Cost model | Capital and operating expenditure | Often usage-based operating expenditure |
| Control | Direct physical control | Control depends on service model |
| Responsibility | Organisation manages the stack | Provider and customer share responsibility |

Cloud is not automatically cheaper. Idle, oversized, or poorly governed resources can become expensive.

## 3. What is AWS?

Amazon Web Services (AWS) is Amazon's cloud computing platform. It offers services to build, deploy, secure, and operate applications.

| Requirement | AWS service | Purpose |
|---|---|---|
| Virtual server | Amazon EC2 | Resizable compute instances |
| Object storage | Amazon S3 | Objects such as documents, images, and backups |
| Virtual network | Amazon VPC | Logically isolated networking |
| Relational database | Amazon RDS | Managed relational database services |
| Kubernetes | Amazon EKS | Managed Kubernetes control plane |
| Load balancing | Elastic Load Balancing | Distributes incoming traffic |
| DNS | Amazon Route 53 | DNS and routing capabilities |
| Identity and permissions | AWS IAM | Identity and access control |
| Monitoring | Amazon CloudWatch | Metrics, logs, alarms, and monitoring |
| Secrets | AWS Secrets Manager | Secret storage and rotation capabilities |
| Serverless compute | AWS Lambda | Runs code in response to events |
| Infrastructure as code | CloudFormation / Terraform | Defines and manages infrastructure through code |

## 4. Why do organisations use AWS?

### 4.1 Agility
Teams can provision infrastructure through console, API, CLI, or infrastructure-as-code tools instead of waiting for physical procurement.

### 4.2 Elasticity
Resources can be increased or decreased as demand changes. This must be designed and configured; it is not automatic for every resource.

### 4.3 Global reach
AWS operates infrastructure in multiple geographical Regions. Organisations select locations based on latency, resilience, regulatory, and business requirements.

### 4.4 Managed services
Services such as RDS and EKS reduce some infrastructure-management tasks. They do not remove customer responsibility for application design, data protection, permissions, and operational readiness.

### 4.5 Resilience options
Multiple AZs and Regions can support high availability and disaster recovery when the workload is designed appropriately.

### 4.6 Usage-based pricing
Many services charge based on consumption or provisioned capacity. Cost governance is essential.

### 4.7 Automation
AWS APIs can be used through CLI, SDKs, Terraform, CloudFormation, and CI/CD pipelines.

### Cloud trade-offs and risks

- Misconfigured IAM permissions can expose resources.
- Public network access can expose systems.
- Uncontrolled usage can increase costs.
- Service or Region outages can affect workloads.
- Vendor-specific services can increase migration complexity.
- Data residency, privacy, and regulatory requirements must be assessed.
- Teams need cloud security, networking, operations, and cost-management skills.

Cloud is a different operating model, not a guarantee of security, availability, or low cost.

## 5. AWS global infrastructure

Understand four terms: Region, Availability Zone, data centre, and Edge Location.

### 5.1 Region

An AWS Region is a separate geographical area where AWS operates infrastructure.

Examples:
- `ap-south-1` — Asia Pacific (Mumbai)
- `ap-south-2` — Asia Pacific (Hyderabad)
- `ap-southeast-1` — Asia Pacific (Singapore)
- `us-east-1` — US East (N. Virginia)
- `eu-west-1` — Europe (Ireland)

A Region is selected based on:
- Customer location and latency.
- Data residency and regulatory requirements.
- Service availability.
- Resilience and DR strategy.
- Cost.
- Connectivity to other systems.

A Region is not the same as an Availability Zone.

### 5.2 Availability Zone (AZ)

An AZ is an isolated location within an AWS Region. An AZ consists of one or more discrete data centres with independent power, networking, and connectivity infrastructure. A Region contains multiple AZs, connected through AWS networking infrastructure designed for low latency and high throughput.

**Why AZs exist:** They provide fault isolation. If infrastructure in one AZ is affected, a workload designed across multiple AZs may continue operating in another AZ.

An AZ is not simply another name for a data centre; it can contain multiple data centres.

### 5.3 Data centre

A data centre is a physical facility containing servers, storage systems, networking equipment, power systems, cooling systems, and physical security controls.

AWS operates the physical data-centre infrastructure. Customers generally interact with AWS services rather than managing the physical facility.

### 5.4 Edge Location

An Edge Location is part of AWS edge infrastructure, used by services such as CloudFront to deliver content closer to users.

Example request flow:
1. A customer requests an image or static asset.
2. CloudFront checks whether a valid cached copy is available at an edge location.
3. If available, it can serve the cached content.
4. If not, CloudFront may retrieve it from the configured origin and cache it according to the distribution behaviour.

Edge Locations are not Regions or AZs.

### 5.5 Compare the terms

| Term | Meaning | Main purpose |
|---|---|---|
| Region | Geographical AWS area | Geographic deployment and service location |
| AZ | Isolated location inside a Region | Fault isolation and high availability |
| Data centre | Physical facility | Houses physical infrastructure |
| Edge Location | Edge network location | Content delivery closer to users |

## 6. Why deploy across multiple AZs?

Imagine a payment application deployed only in AZ-A. If that AZ becomes unavailable, the application may become unavailable.

A multi-AZ design places suitable application components across at least two AZs.

### Simplified architecture

```text
                       Customers
                           |
                        Internet
                           |
                    Application entry
                           |
                     Load Balancer
                       /       \
                      /         \
               Availability   Availability
                  Zone A         Zone B
                ----------     ----------
                App server    App server
                      \         /
                       \       /
                    Database tier
                   (HA configuration)
```

### Request flow

1. Customer sends a request.
2. Request reaches the application entry point.
3. Load balancer forwards traffic to a healthy target.
4. Application processes the request.
5. Application accesses the database.
6. Response returns to the customer.

### AZ failure scenario

If AZ-A becomes unavailable, a correctly designed system may:
1. Detect unhealthy application targets.
2. Stop sending new traffic to unhealthy targets.
3. Continue through healthy targets in AZ-B.
4. Fail over the database if its architecture supports it.
5. Raise monitoring alerts.
6. Require engineers to verify application health and transaction integrity.

**Important:** Two EC2 instances in different AZs do not automatically make the complete application highly available. Database, load balancer, network paths, dependencies, application state, and operational procedures must also support resilience.

### Multi-AZ versus Multi-Region

| Multi-AZ | Multi-Region |
|---|---|
| Multiple AZs in one Region | Multiple geographical Regions |
| Commonly used for high availability | Commonly used for geographic resilience and DR |
| Usually lower complexity | Often more complex and costly |
| Helps with AZ-level failures | Can help with Region-level failures |
| Does not protect against full Region outage by itself | Requires data replication, routing, and failover design |

## 7. Shared Responsibility Model

AWS and the customer share security responsibilities.

### AWS: Security of the Cloud

AWS is responsible for underlying cloud infrastructure, including physical facilities, physical servers, physical networking, hardware, infrastructure operations, and physical access controls.

### Customer: Security in the Cloud

Depending on the service, customer responsibilities can include IAM permissions, data classification and protection, application security, network configuration, encryption configuration, guest OS patching on EC2, secrets, and workload monitoring.

### EC2 versus managed database

With EC2, the customer manages the guest operating system, application, and relevant security configuration.

With a managed database, AWS manages more of the underlying infrastructure and service maintenance. The customer still manages database users, access, data, network exposure, and suitable configuration.

The exact responsibility boundary depends on the service.

## 8. Three ways to manage AWS

### 8.1 AWS Management Console (UI)

The Console is a browser-based graphical interface.

Example EC2 workflow:
- Open EC2.
- Choose Launch instance.
- Select an AMI.
- Select an instance type.
- Configure networking and storage.
- Review and launch.

Useful for learning, visual inspection, and manual operations.

### 8.2 AWS CLI

The CLI sends requests to AWS APIs.

```bash
aws sts get-caller-identity
```

This asks AWS to return details about the currently authenticated identity.

CLI is useful for scripting, repeated operations, automation, troubleshooting, and CI/CD integration.

### 8.3 Terraform

Terraform is an infrastructure-as-code tool. Engineers declare desired infrastructure in configuration files.

```hcl
provider "aws" {
  region = "ap-south-1"
}

resource "aws_s3_bucket" "learning" {
  bucket = "replace-with-a-globally-unique-name"
}
```

This is illustrative only. Do not apply it without choosing a unique bucket name and understanding the resource and its costs.

Terraform workflow:

```text
Write configuration
       |
       v
terraform init
       |
       v
terraform fmt
       |
       v
terraform validate
       |
       v
terraform plan
       |
       v
Review proposed changes
       |
       v
terraform apply
```

### How do all three communicate with AWS?

```text
AWS Management Console ----\
                            \
AWS CLI ---------------------> AWS service APIs
                            /
Terraform AWS Provider -----/
```

The Console, CLI, and Terraform provider use AWS service APIs through different interfaces and authentication mechanisms. Terraform is not a cloud provider; it manages infrastructure through provider integrations.

## 9. First AWS CLI checks

After CLI installation and authentication:

Check version:

```bash
aws --version
```

Check current identity:

```bash
aws sts get-caller-identity
```

Check configured Region:

```bash
aws configure get region
```

List Regions:

```bash
aws ec2 describe-regions \
  --all-regions \
  --query "Regions[].{Region:RegionName,Status:OptInStatus}" \
  --output table
```

These are inspection commands. They do not launch EC2 instances or create application infrastructure. With a named profile, add `--profile PROFILE_NAME`.

## 10. Banking example: connect the concepts

A simplified AWS payment application could use:

| Layer | Possible components | Responsibility |
|---|---|---|
| DNS and delivery | Route 53, CloudFront where appropriate | Resolve names and deliver content |
| Network | VPC, subnets, route tables | Isolate and route traffic |
| Entry | Application Load Balancer | Distribute application requests |
| Compute | EC2 or EKS | Run application workloads |
| Database | RDS or suitable database | Persist application data |
| Security | IAM, Security Groups, KMS, Secrets Manager | Identity, network, encryption, secrets |
| Monitoring | CloudWatch and other telemetry tools | Observe health and performance |

This is conceptual, not a complete production design. A real payment system also needs transaction integrity, idempotency, encryption, auditability, capacity planning, resilience, DR, regulatory assessment, and controlled operational access.

## 11. Day 1 practical assignment

### Exercise A — Explain in your own words

Write short explanations for:
1. Cloud computing.
2. AWS.
3. AWS Region.
4. Availability Zone.
5. Edge Location.
6. Shared Responsibility Model.

### Exercise B — Draw an architecture

Draw a diagram containing:
- Customer and Internet.
- One AWS Region.
- Two Availability Zones.
- Load balancer.
- Application servers.
- Database.

Label the request flow.

### Exercise C — Command-line checks

Run:

```bash
aws --version
terraform version
git --version
```

If authentication is configured:

```bash
aws sts get-caller-identity
```

Record the result without storing credentials or tokens.

### Exercise D — Production reasoning

Answer:
1. What happens if one AZ becomes unavailable?
2. Why might an application still fail if EC2 instances run in two AZs?
3. Why might a bank choose Mumbai rather than another Region?
4. What are the trade-offs of multiple Regions?

## 12. Day 1 knowledge quiz

1. What is cloud computing?
2. What is an AWS Region?
3. What is an Availability Zone?
4. Can one AZ contain more than one data centre?
5. What is an Edge Location primarily used for?
6. What is the difference between Multi-AZ and Multi-Region?
7. Who patches the guest OS on EC2?
8. Do Console, CLI, and Terraform interact with AWS service APIs?
9. What does `terraform plan` do?
10. Does multi-AZ deployment automatically guarantee application availability?

## 13. Teach-back assessment

Imagine teaching a new engineer who has never worked on AWS. Explain why companies use AWS, how Regions and AZs are organised, why multi-AZ matters, how Console/CLI/Terraform differ, and how shared responsibility works.

Use a banking payment application as your example. Do not just memorise definitions; explain the reason behind each design choice.

## 14. Day 1 completion criteria

- [ ] Explain cloud computing without reading notes.
- [ ] Explain what AWS provides.
- [ ] Compare cloud and on-premises infrastructure.
- [ ] Explain Region, AZ, data centre, and Edge Location.
- [ ] Explain Multi-AZ and Multi-Region.
- [ ] Explain the Shared Responsibility Model.
- [ ] Describe Console, CLI, and Terraform.
- [ ] Draw and explain a basic multi-AZ architecture.
- [ ] Complete CLI version and identity checks where access is configured.
- [ ] Complete the quiz and teach-back exercise.

**Target:** At least 90% understanding before moving to the next lesson.

## Official references

- AWS: https://aws.amazon.com/
- AWS global infrastructure: https://aws.amazon.com/about-aws/global-infrastructure/
- AWS Regions and AZs: https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions.html
- Shared Responsibility Model: https://aws.amazon.com/compliance/shared-responsibility-model/
- AWS CLI guide: https://docs.aws.amazon.com/cli/latest/userguide/
- Terraform AWS provider: https://registry.terraform.io/providers/hashicorp/aws/latest/docs
