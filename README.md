
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:09090B,25:002B36,65:006477,100:00E5FF&height=270&section=header&text=CloudScaleR&fontSize=75&fontColor=FFFFFF&fontAlignY=37&animation=fadeIn&desc=SECURE%20CLOUD%20INFRASTRUCTURE&descAlignY=58&descSize=19"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=21&duration=2500&pause=800&color=00E5FF&center=true&vCenter=true&width=900&height=70&lines=WELCOME+TO+CLOUDSCALER;BUILDING+ON+AMAZON+WEB+SERVICES;NETWORKING+%7C+COMPUTE+%7C+STORAGE;SECURITY+%7C+MONITORING+%7C+LOGGING;LEARN+%E2%80%A2+BUILD+%E2%80%A2+DEPLOY+%E2%80%A2+SECURE"/>

<br/><br/>

<img src="https://img.shields.io/badge/AWS-CLOUD_INFRASTRUCTURE-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white"/>
<img src="https://img.shields.io/badge/PROJECT-PROOF_OF_CONCEPT-00E5FF?style=for-the-badge"/>
<img src="https://img.shields.io/badge/REGION-EU--NORTH--1-202027?style=for-the-badge"/>
<img src="https://img.shields.io/badge/YEAR-2026-00E5FF?style=for-the-badge"/>

<br/><br/>

**THINK BEYOND. BUILD BEYOND.**

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:09090B,50:00E5FF,100:09090B&height=3&section=header" width="100%"/>

### ◈ CLOUDSCALER — PROJECT INTRODUCTION ◈

</div>

# 01. Project Overview

**CloudScaleR – Secure & Auto-Scalable Cloud Platform on AWS**

CloudScaleR is an independent AWS Infrastructure Proof of Concept (PoC) developed to demonstrate practical cloud infrastructure deployment and management using Amazon Web Services.

The project focuses on building a cloud environment using AWS networking, compute, storage, identity management, security controls, monitoring and audit logging.

The infrastructure includes two EC2 instances:

- Ubuntu Linux EC2 instance running NGINX.
- Windows Server EC2 instance running IIS.

Both servers were configured to demonstrate website hosting and remote server administration.

The project also includes Amazon S3, Amazon EBS, AWS IAM, Amazon CloudWatch, Amazon SNS and AWS CloudTrail.

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:003B49,50:00E5FF,100:003B49&height=2&section=header" width="85%"/>

**LEARN • BUILD • DEPLOY • SECURE**

</div>

## Project Objectives

- Design a custom AWS VPC.
- Configure public subnet networking.
- Establish internet connectivity using an Internet Gateway.
- Deploy Ubuntu and Windows EC2 instances.
- Configure NGINX and IIS web servers.
- Host websites on cloud infrastructure.
- Implement Amazon S3 object storage.
- Configure Amazon EBS block storage.
- Create EBS snapshots.
- Implement IAM users, groups and roles.
- Configure Multi-Factor Authentication.
- Control network traffic using Security Groups.
- Monitor EC2 resources using CloudWatch.
- Configure email notifications using SNS.
- Record AWS management events using CloudTrail.

---

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=17&duration=2500&pause=1000&color=00E5FF&center=true&vCenter=true&width=650&lines=PROJECT+IDENTITY;KNOW+THE+INFRASTRUCTURE;UNDERSTAND+THE+ARCHITECTURE"/>

</div>

# 02. Project Information

| Property | Details |
|---|---|
| Project Name | CloudScaleR |
| Full Name | Secure & Auto-Scalable Cloud Platform on AWS |
| Project Category | Cloud Computing |
| Project Type | Independent Self-Learning PoC |
| Cloud Provider | Amazon Web Services |
| AWS Region | Europe (Stockholm) |
| Region Code | eu-north-1 |
| Linux Operating System | Ubuntu Server |
| Windows Operating System | Windows Server 2025 |
| Linux Web Server | NGINX |
| Windows Web Server | IIS |
| Author | GhostMaskR |
| Year | 2026 |

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:09090B,50:00E5FF,100:09090B&height=3&section=header" width="100%"/>

### ◈ CLOUD ARCHITECTURE ◈

</div>

# 03. AWS Infrastructure Architecture

## Architecture Overview

CloudScaleR uses a custom AWS Virtual Private Cloud with a public subnet.

The Internet Gateway provides internet connectivity through a public route table. Linux and Windows EC2 instances operate within the public subnet.

Security Groups control the permitted network traffic. Storage, identity, monitoring and logging services support the infrastructure.

<div align="center">

<img src="architecture/architecture-diagram.png" width="100%" alt="CloudScaleR AWS Architecture Diagram"/>

**CloudScaleR — AWS Infrastructure Architecture**

</div>

> Add your actual architecture diagram to `architecture/architecture-diagram.png`.

## Network Architecture

| Component | Configuration |
|---|---|
| VPC | CloudScaleR-VPC |
| CIDR | 10.0.0.0/16 |
| Public Subnet | CloudScaleR-Public-Subnet |
| Subnet CIDR | 10.0.1.0/24 |
| Availability Zone | eu-north-1c |
| Internet Gateway | CloudScaleR-IGW |
| Route Table | CloudScaleR-Public-RT |
| Default Route | 0.0.0.0/0 → Internet Gateway |

## Network Flow

```text
                   INTERNET
                      |
                      |
              INTERNET GATEWAY
                      |
                      |
              PUBLIC ROUTE TABLE
                      |
                      |
               CLOUDSCALER VPC
                  10.0.0.0/16
                      |
                      |
              PUBLIC SUBNET
                10.0.1.0/24
                  /      \
                 /        \
                /          \
          LINUX EC2      WINDOWS EC2
           NGINX             IIS
```

---

# 04. AWS Services

## 4.1 Amazon VPC

**Purpose:** Provides an isolated virtual network for AWS resources.

Implemented components:

- Custom VPC.
- Public subnet.
- Internet Gateway.
- Public route table.
- Default internet route.
- Subnet association.

## 4.2 Amazon EC2

**Purpose:** Provides virtual compute resources.

### Linux EC2 Instance

| Configuration | Value |
|---|---|
| Name | CloudScaleR-Web-linux |
| Instance ID | i-02baf92f22808cce1 |
| OS | Ubuntu Server |
| Instance Type | t3.micro |
| Private IP | 10.0.1.113 |
| Web Server | NGINX |
| Website Port | 8080 |

### Windows EC2 Instance

| Configuration | Value |
|---|---|
| Name | CloudScaleR-Web-windows |
| Instance ID | i-0369b1d64f0105b53 |
| OS | Windows Server 2025 |
| Instance Type | t3.micro |
| Private IP | 10.0.1.24 |
| Web Server | IIS |
| Remote Access | RDP |

## 4.3 NGINX Web Hosting

The Ubuntu Linux instance was configured with NGINX.

Implementation steps:

1. Connected to the Ubuntu instance through SSH.
2. Installed the NGINX web server.
3. Enabled the NGINX service.
4. Started the NGINX service.
5. Configured the website directory.
6. Configured the NGINX website on port 8080.
7. Tested the local HTTP response.
8. Tested website access through the public IP.

### NGINX Service Verification

```bash
sudo systemctl status nginx
```

### HTTP Response Verification

```bash
curl -I http://localhost:8080
```

Recorded local response: `HTTP/1.1 200 OK`.

## 4.4 Windows IIS Web Hosting

The Windows Server EC2 instance was configured with Internet Information Services.

Implementation steps:

1. Connected to Windows Server using RDP.
2. Opened Server Manager.
3. Accessed IIS Manager.
4. Configured the website.
5. Started the website.
6. Tested website access through the public IP.

## 4.5 Amazon S3

**Purpose:** Object storage.

| Property | Value |
|---|---|
| Bucket | cloudscaler-storage-2026 |
| Region | eu-north-1 |
| Object | Blue Lock_ Rivalry and Evolution.png |
| Size | Approximately 2.6 MB |
| Storage Class | Standard |

The S3 bucket was used to demonstrate object uploading and storage management.

## 4.6 Amazon EBS

**Purpose:** Persistent block storage for EC2 instances.

| Instance | Size | Volume Type |
|---|---:|---|
| Linux | 8 GiB | gp3 |
| Windows | 30 GiB | gp3 |

EBS snapshots were created for backup demonstration.

## 4.7 AWS IAM

**Purpose:** Identity and access management.

Implemented components:

- IAM user: `CloudScaleR-Admin`
- IAM group: `CloudScaleR-Admins`
- Group policy: `AdministratorAccess`
- MFA configuration.
- EC2 role: `CloudScaleR-EC2-Role`
- AmazonS3ReadOnlyAccess.
- CloudWatchAgentServerPolicy.

The AdministratorAccess policy grants broad administrative permissions. Least-privilege policies should be used for production environments.

## 4.8 Security Groups

### Linux Security Group

`CloudScaleR-Web-SG`

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | My IP |
| HTTP | 80 | 0.0.0.0/0 |

### Windows Security Group

`CloudScaleR-Windows-SG`

| Type | Port | Source |
|---|---:|---|
| RDP | 3389 | My IP |
| HTTP | 80 | 0.0.0.0/0 |

The Linux website uses port 8080. Verify the corresponding inbound Security Group rule before claiming public access is fully configured.

## 4.9 Amazon CloudWatch

**Purpose:** Infrastructure monitoring.

Configured alarms:

- Linux CPU utilization alarm.
- Windows CPU utilization alarm.
- Linux instance status check alarm.
- Windows instance status check alarm.

CPU alarm configuration:

| Parameter | Value |
|---|---|
| Metric | CPUUtilization |
| Statistic | Average |
| Threshold | Greater than 80% |
| Evaluation Period | 5 minutes |

## 4.10 Amazon SNS

**Purpose:** Email notification delivery.

SNS topic:

`CloudScaleR-Alerts`

The email subscription was confirmed for monitoring notifications.

## 4.11 AWS CloudTrail

**Purpose:** Management activity logging.

| Configuration | Value |
|---|---|
| Trail | CloudScaleR-Trail |
| Management Events | Read and Write |
| Logging | Enabled |

CloudTrail Event History was used to review recorded management events.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:003B49,50:00E5FF,100:003B49&height=3&section=header" width="90%"/>

### ◈ SECURITY AND MONITORING ◈

</div>

# 05. Security Implementation

Security controls were configured across identity management, networking, storage and monitoring.

## Identity Security

- IAM administrative user created.
- IAM group configured.
- MFA configured.
- EC2 IAM role created.
- Managed policies attached.

## Network Security

- SSH access restricted to the permitted IP.
- RDP access restricted to the permitted IP.
- HTTP access configured through Security Groups.
- Inbound and outbound rules reviewed.

## Storage Security

- S3 bucket configured.
- Public access configuration reviewed.
- EBS volumes attached.
- EBS snapshots created.

## Monitoring and Auditing

- CloudWatch alarms configured.
- SNS email subscription confirmed.
- CloudTrail logging enabled.

---

# 06. Testing and Validation

| Test Area | Recorded Evidence |
|---|---|
| VPC | Custom VPC and subnet configured |
| Linux EC2 | Instance deployed |
| Windows EC2 | 3/3 status checks passed |
| SSH | Remote Ubuntu login |
| RDP | Remote Windows connection |
| NGINX | Active and running |
| Linux HTTP | HTTP 200 OK response |
| Linux Website | Browser access tested |
| Windows Website | Browser access tested |
| S3 | Object uploaded |
| EBS | Volumes configured |
| Snapshots | Completion confirmed |
| IAM | User, group and role configured |
| MFA | Configured |
| CloudWatch | Alarms configured |
| SNS | Subscription confirmed |
| CloudTrail | Management logging enabled |

---

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=19&duration=3000&pause=1000&color=00E5FF&center=true&vCenter=true&width=650&lines=DOCUMENTATION+AND+EVIDENCE;REAL+IMPLEMENTATION;REAL+CONFIGURATION;REAL+PROJECT+LEARNING"/>

</div>

# 07. Project Documentation and Evidence

The complete PDF report contains the project implementation, AWS configurations, screenshots and supporting documentation.

<div align="center">

<a href="CloudScaleR_Report.pdf">

<img src="https://img.shields.io/badge/VIEW-CLOUDSCALER_PROJECT_REPORT-00E5FF?style=for-the-badge&logo=adobeacrobatreader&logoColor=white"/>

</a>

<br/><br/>

**Evidence Categories**

</div>

| Category | Evidence |
|---|---|
| Networking | VPC, Subnet, Route Table, IGW |
| Security | Security Group rules |
| Linux | EC2, SSH, NGINX, website |
| Windows | EC2, RDP, IIS, website |
| Storage | S3 bucket and object |
| EBS | Volumes and snapshots |
| IAM | Users, groups, MFA and roles |
| Monitoring | CloudWatch and SNS |
| Auditing | CloudTrail events |

---

# 08. Project Limitations

This project is an infrastructure Proof of Concept, not a production-ready cloud platform.

The following features are not part of the implemented infrastructure:

- Application Load Balancer.
- Auto Scaling Group.
- Amazon RDS PostgreSQL.
- AWS WAF.
- Amazon Route 53.
- Multi-AZ architecture.
- Automated CI/CD pipeline.
- Terraform infrastructure provisioning.

These components are reserved for future improvements.

---

# 09. Future Roadmap

## Phase 02 — Advanced Cloud Infrastructure

| Feature | Objective |
|---|---|
| Application Load Balancer | Distribute application traffic |
| Auto Scaling Group | Automatically adjust EC2 capacity |
| Amazon RDS | Managed relational database |
| AWS WAF | Web application protection |
| Route 53 | DNS management |
| Multi-AZ | Improve availability |
| Terraform | Infrastructure as Code |
| CI/CD | Automated deployment |

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:09090B,50:00E5FF,100:09090B&height=3&section=header" width="100%"/>

**THE JOURNEY DOES NOT END HERE.**

</div>

---

# 10. Technology Ecosystem

<div align="center">

<img src="https://skillicons.dev/icons?i=aws,linux,windows,nginx,git,github&theme=dark"/>

<br/><br/>

<img src="https://img.shields.io/badge/CLOUD-AWS-FF9900?style=for-the-badge&logo=amazonaws"/>
<img src="https://img.shields.io/badge/OPERATING_SYSTEM-LINUX-00E5FF?style=for-the-badge&logo=linux"/>
<img src="https://img.shields.io/badge/OPERATING_SYSTEM-WINDOWS-0078D4?style=for-the-badge&logo=windows"/>
<img src="https://img.shields.io/badge/WEB_SERVER-NGINX-009639?style=for-the-badge&logo=nginx"/>
<img src="https://img.shields.io/badge/VERSION_CONTROL-GITHUB-FFFFFF?style=for-the-badge&logo=github&logoColor=black"/>

</div>

---

# 11. Learning Outcomes

Through this project, practical experience was gained in:

- Cloud networking and VPC configuration.
- EC2 deployment and administration.
- Linux server management.
- Windows Server administration.
- NGINX and IIS website hosting.
- Cloud storage and volume management.
- IAM identity and permissions.
- Network access control.
- CloudWatch monitoring.
- SNS notifications.
- CloudTrail audit logging.
- Technical documentation.

---

# 12. Repository Structure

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

# 13. About the Author

<div align="center">

<img src="https://img.shields.io/badge/PROJECT_AUTHOR-GhostMaskR-00E5FF?style=for-the-badge&logo=github&logoColor=white"/>

### GHOSTMASKR

**Cloud Infrastructure | Cybersecurity | Technology**

Independent Self-Learning Project

<a href="https://github.com/GhostMaskR">
<img src="https://img.shields.io/badge/GITHUB-GHOSTMASKR-181717?style=for-the-badge&logo=github"/>
</a>

</div>

---

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=20&duration=3000&pause=1000&color=00E5FF&center=true&vCenter=true&width=750&lines=THANK+YOU+FOR+VISITING;KEEP+LEARNING+%E2%80%A2+KEEP+BUILDING;THINK+BEYOND.+SECURE+BEYOND."/>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00E5FF,35:006477,70:002B36,100:09090B&height=190&section=footer&animation=fadeIn"/>

**CLOUDSCALER**

**LEARN • BUILD • DEPLOY • SECURE**

</div>
