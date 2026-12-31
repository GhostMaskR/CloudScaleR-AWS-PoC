
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:09090B,40:003B49,100:00E5FF&height=220&section=header&text=CloudScaleR&fontSize=65&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=SECURE%20%7C%20SCALABLE%20%7C%20CLOUD%20INFRASTRUCTURE&descAlignY=59&descSize=16" width="100%" />

<br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=3000&pause=1000&color=00E5FF&center=true&vCenter=true&width=850&lines=Welcome+to+CloudScaleR;AWS+Infrastructure+Proof+of+Concept;Cloud+Networking+%7C+Compute+%7C+Storage;Identity+%7C+Security+%7C+Monitoring;LEARN+%E2%80%A2+BUILD+%E2%80%A2+DEPLOY+%E2%80%A2+SECURE" />

<br/><br/>

<p>
  <img src="https://img.shields.io/badge/Amazon_Web_Services-Cloud-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white"/>
  <img src="https://img.shields.io/badge/Project-Infrastructure_PoC-00E5FF?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Region-eu--north--1-202027?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Status-Implemented-16A34A?style=for-the-badge"/>
</p>

### THINK BEYOND. BUILD BEYOND.

**An Independent AWS Infrastructure Proof of Concept**

</div>

---

# 01 — Project Overview

## What is CloudScaleR?

CloudScaleR is an independent cloud infrastructure Proof of Concept (PoC) built using Amazon Web Services (AWS).

The project demonstrates the practical implementation of core AWS infrastructure components, including cloud networking, compute resources, storage, identity and access management, security controls, monitoring, notifications and audit logging.

The infrastructure uses a custom Amazon VPC with Linux and Windows EC2 instances. The Linux server hosts a website through NGINX, while the Windows Server hosts a website through Internet Information Services (IIS).

CloudScaleR focuses on understanding how individual AWS services work together to build and manage a cloud infrastructure environment.

<div align="center">

**LEARN • BUILD • DEPLOY • SECURE**

</div>

## Project Objectives

- Design and configure a custom AWS Virtual Private Cloud.
- Establish internet connectivity using an Internet Gateway.
- Deploy and manage Ubuntu Linux and Windows Server EC2 instances.
- Configure NGINX and IIS for website hosting.
- Implement object storage using Amazon S3.
- Configure block storage using Amazon EBS.
- Create EBS snapshots for backup purposes.
- Implement IAM users, groups, roles and MFA.
- Configure security groups to control network traffic.
- Monitor EC2 resources using Amazon CloudWatch.
- Configure email notifications using Amazon SNS.
- Record AWS management activities using CloudTrail.

---

# 02 — Project Information

| Property | Details |
|---|---|
| Project Name | CloudScaleR |
| Full Name | Secure & Auto-Scalable Cloud Platform on AWS |
| Project Category | Cloud Computing / AWS Infrastructure |
| Project Type | Independent Self-Learning PoC |
| Cloud Provider | Amazon Web Services |
| AWS Region | Europe (Stockholm) |
| Region Code | eu-north-1 |
| Linux Server | Ubuntu Server |
| Windows Server | Windows Server 2025 |
| Web Server | NGINX and IIS |
| Database | Not implemented |
| Deployment Year | 2026 |
| Project Author | GhostMaskR |

---

# 03 — Cloud Architecture

## Infrastructure Overview

CloudScaleR uses a custom AWS VPC with a public subnet to host the Linux and Windows EC2 instances.

The Internet Gateway provides internet connectivity through the public route table. Security Groups control permitted inbound and outbound network traffic.

Storage, identity management, monitoring and audit services support the infrastructure.

<div align="center">

<img src="architecture/architecture-diagram.png" width="100%" alt="CloudScaleR AWS infrastructure architecture diagram"/>

**Figure: CloudScaleR AWS Infrastructure Architecture**

</div>

> Add your actual AWS architecture diagram at `architecture/architecture-diagram.png`. Do not use a proposed architecture as evidence of deployed resources.

## Network Configuration

| Component | Configuration |
|---|---|
| VPC Name | CloudScaleR-VPC |
| VPC CIDR | 10.0.0.0/16 |
| Public Subnet | CloudScaleR-Public-Subnet |
| Subnet CIDR | 10.0.1.0/24 |
| Availability Zone | eu-north-1c |
| Internet Gateway | CloudScaleR-IGW |
| Route Table | CloudScaleR-Public-RT |
| Default Route | 0.0.0.0/0 → Internet Gateway |

## Network Flow

1. Internet traffic reaches the AWS VPC through the Internet Gateway.
2. The public route table directs internet-bound traffic through the Internet Gateway.
3. Public subnet resources receive traffic according to their Security Group rules.
4. EC2 instances provide the configured website services.
5. Security Groups control which inbound and outbound connections are permitted.

---

# 04 — AWS Services and Components

## 4.1 Amazon VPC

**Purpose:** Provides the logically isolated virtual network for the infrastructure.

Implemented components:

- Custom VPC.
- Public subnet.
- Internet Gateway.
- Public route table.
- Default internet route.
- Subnet association.

## 4.2 Amazon EC2

**Purpose:** Provides virtual compute instances for hosting the websites.

### Linux EC2

| Configuration | Value |
|---|---|
| Name | CloudScaleR-Web-linux |
| Instance ID | i-02baf92f22808cce1 |
| Operating System | Ubuntu Server |
| Instance Type | t3.micro |
| Private IP | 10.0.1.113 |
| Web Server | NGINX |
| Website Port | 8080 |

### Windows EC2

| Configuration | Value |
|---|---|
| Name | CloudScaleR-Web-windows |
| Instance ID | i-0369b1d64f0105b53 |
| Operating System | Windows Server 2025 |
| Instance Type | t3.micro |
| Private IP | 10.0.1.24 |
| Web Server | IIS |
| Remote Access | RDP |

## 4.3 NGINX Website Hosting

The Ubuntu EC2 instance was configured with NGINX.

Implementation:

- Installed NGINX.
- Enabled and started the NGINX service.
- Configured the website document directory.
- Configured NGINX to listen on port 8080.
- Tested the local HTTP response using curl.
- Tested website access through the public IP.

Local validation command:

```bash
sudo systemctl status nginx
```

HTTP validation command:

```bash
curl -I http://localhost:8080
```

## 4.4 Windows IIS Website Hosting

The Windows EC2 instance was configured with Internet Information Services.

Implementation:

- Connected to the Windows Server using RDP.
- Opened IIS Manager.
- Configured the website.
- Started the website service.
- Tested website access through the public IP.

## 4.5 Amazon S3

**Purpose:** Object storage for project files.

| Configuration | Value |
|---|---|
| Bucket Name | cloudscaler-storage-2026 |
| Region | eu-north-1 |
| Uploaded Object | Blue Lock_ Rivalry and Evolution.png |
| Storage Class | Standard |
| Object Size | Approximately 2.6 MB |

The bucket was used to demonstrate object uploading and storage management.

Public access settings must be evaluated separately from object upload functionality.

## 4.6 Amazon EBS

**Purpose:** Persistent block storage for EC2 instances.

| Instance | Volume Size | Type |
|---|---:|---|
| Linux EC2 | 8 GiB | gp3 |
| Windows EC2 | 30 GiB | gp3 |

EBS snapshots were created to demonstrate volume backup functionality.

## 4.7 AWS IAM

**Purpose:** Identity and access management.

Implemented IAM components:

- IAM user: CloudScaleR-Admin
- IAM group: CloudScaleR-Admins
- Group policy: AdministratorAccess
- MFA configuration.
- EC2 IAM role: CloudScaleR-EC2-Role.
- AmazonS3ReadOnlyAccess policy.
- CloudWatchAgentServerPolicy.

The administrative group policy provides broad permissions. A production deployment should use least-privilege policies.

## 4.8 Security Groups

**Linux Security Group:** CloudScaleR-Web-SG

| Protocol | Port | Source |
|---|---:|---|
| SSH | 22 | My IP |
| HTTP | 80 | 0.0.0.0/0 |

**Windows Security Group:** CloudScaleR-Windows-SG

| Protocol | Port | Source |
|---|---:|---|
| RDP | 3389 | My IP |
| HTTP | 80 | 0.0.0.0/0 |

The Linux website was configured on port 8080. Its corresponding inbound rule must be verified in AWS before claiming external access is configured correctly.

## 4.9 Amazon CloudWatch

**Purpose:** Infrastructure monitoring and alarm configuration.

Configured monitoring:

- Linux CPU utilization alarm.
- Windows CPU utilization alarm.
- Linux instance status check alarm.
- Windows instance status check alarm.

CPU alarm threshold:

- Metric: CPUUtilization
- Statistic: Average
- Threshold: Greater than 80%
- Evaluation period: 5 minutes

Instance status alarms monitor the instance-level status check metric.

## 4.10 Amazon SNS

**Purpose:** Email notification delivery.

Configured SNS topic:

`CloudScaleR-Alerts`

The email subscription was confirmed for receiving notifications associated with the configured monitoring alarms.

## 4.11 AWS CloudTrail

**Purpose:** AWS account activity and management event logging.

Configured components:

- Trail: CloudScaleR-Trail
- Management events: Read and Write
- Logging: Enabled

CloudTrail Event History was used to review management events, including a PutMetricAlarm event.

---

# 05 — Security Implementation

Security was considered during the infrastructure configuration.

## Identity Security

- IAM administrative user created.
- IAM group configured.
- MFA enabled for the administrative user.
- EC2 IAM role configured with attached policies.

## Network Security

- SSH access restricted to the permitted IP.
- RDP access restricted to the permitted IP.
- HTTP access configured through Security Groups.
- Inbound and outbound traffic rules reviewed.

## Storage Security

- S3 object storage configured.
- Bucket public access configuration reviewed.
- Object access should be tested without authentication.
- EBS snapshots created.

## Monitoring and Auditing

- CloudWatch alarms configured.
- SNS email subscription confirmed.
- CloudTrail management event logging enabled.

---

# 06 — Testing and Validation

The following table describes the validation activities performed or configured during the PoC.

| Test | Expected / Recorded Evidence |
|---|---|
| Linux EC2 | Instance running |
| Windows EC2 | 3/3 status checks passed |
| SSH | Remote Ubuntu login |
| RDP | Remote Windows desktop |
| NGINX | Active and running |
| Linux HTTP | curl returned HTTP 200 OK |
| Linux website | Browser access tested |
| Windows website | Browser access tested |
| S3 | Object uploaded |
| EBS | Volumes attached |
| Snapshots | Snapshot completion confirmed |
| IAM MFA | MFA configured |
| CloudWatch | Monitoring alarms configured |
| SNS | Email subscription confirmed |
| CloudTrail | Management logging enabled |

Detailed screenshots and test evidence are included in the project report.

---

# 07 — Project Evidence

<div align="center">

### Implementation Documentation

</div>

The complete project report contains the implementation steps, AWS configuration details and screenshot evidence.

<div align="center">

<a href="CloudScaleR_Report.pdf">

<img src="https://img.shields.io/badge/OPEN-COMPLETE_PROJECT_REPORT-00E5FF?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" />

</a>

</div>

Evidence categories:

- VPC networking.
- Security Group configuration.
- Linux EC2 deployment.
- Windows EC2 deployment.
- NGINX website hosting.
- IIS website hosting.
- S3 bucket and object properties.
- EBS volumes and snapshots.
- IAM users, policies, MFA and roles.
- CloudWatch alarms and SNS.
- CloudTrail events.

---

# 08 — Project Limitations

CloudScaleR is an infrastructure Proof of Concept.

The following components are not included in the implemented infrastructure:

- Application Load Balancer.
- Auto Scaling Group.
- Amazon RDS PostgreSQL.
- AWS WAF.
- Amazon Route 53.
- Multi-AZ application architecture.
- Automated CI/CD pipeline.
- Terraform-based infrastructure provisioning.

These are identified as future improvements, not completed implementation features.

---

# 09 — Future Improvements

## Phase 2 — Advanced Cloud Infrastructure

| Improvement | Objective |
|---|---|
| Application Load Balancer | Distribute incoming traffic |
| Auto Scaling Group | Automatically adjust EC2 capacity |
| Amazon RDS | Managed relational database |
| AWS WAF | Web application protection |
| Route 53 | DNS management |
| Multi-AZ | Improve availability |
| Terraform | Infrastructure as Code |
| CI/CD | Automate application deployment |

---

# 10 — Learning Outcomes

This project provided practical experience with:

- AWS networking fundamentals.
- EC2 instance deployment and management.
- Linux and Windows server administration.
- Web server configuration.
- Cloud storage management.
- IAM identity and permission management.
- Network security controls.
- Cloud monitoring and alarm configuration.
- AWS activity auditing.
- Infrastructure documentation.

---

# 11 — Repository Structure

```text
CloudScaleR-AWS-PoC/
│
├── README.md
├── CloudScaleR_Report.pdf
├── LICENSE
│
├── architecture/
│   └── architecture-diagram.png
│
└── screenshots/
    ├── vpc/
    ├── security-groups/
    ├── ec2-linux/
    ├── ec2-windows/
    ├── s3/
    ├── ebs/
    ├── iam/
    ├── cloudwatch/
    └── cloudtrail/
```

---

# 12 — Project Author

<div align="center">

<img src="https://img.shields.io/badge/CREATED_BY-GhostMaskR-00E5FF?style=for-the-badge&logo=github&logoColor=white"/>

### GhostMaskR

**Cloud • Cybersecurity • Infrastructure**

Independent Self-Learning Project

<br/>

<a href="https://github.com/GhostMaskR">
<img src="https://img.shields.io/badge/GitHub-GhostMaskR-181717?style=for-the-badge&logo=github"/>
</a>

<br/><br/>

**LEARN. BUILD. SECURE.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00E5FF,50:003B49,100:09090B&height=130&section=footer" width="100%"/>

</div>
