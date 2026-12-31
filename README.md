
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:09090B,20:002B36,55:006477,100:00E5FF&height=280&section=header&text=CloudScaleR&fontSize=76&fontColor=FFFFFF&fontAlignY=35&animation=fadeIn&desc=SECURE%20CLOUD%20INFRASTRUCTURE&descAlignY=57&descSize=20"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=20&duration=2500&pause=800&color=00E5FF&center=true&vCenter=true&width=900&height=75&lines=WELCOME+TO+CLOUDSCALER;AWS+INFRASTRUCTURE+PROOF+OF+CONCEPT;NETWORKING+%7C+COMPUTE+%7C+STORAGE;SECURITY+%7C+MONITORING+%7C+AUDITING;LEARN+%E2%80%A2+BUILD+%E2%80%A2+DEPLOY+%E2%80%A2+SECURE"/>

<br/>

<img src="https://img.shields.io/badge/CLOUD-AMAZON_WEB_SERVICES-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white"/>
<img src="https://img.shields.io/badge/PROJECT-INFRASTRUCTURE_POC-00E5FF?style=for-the-badge"/>
<img src="https://img.shields.io/badge/REGION-EU--NORTH--1-202027?style=for-the-badge"/>
<img src="https://img.shields.io/badge/YEAR-2026-00E5FF?style=for-the-badge"/>

<br/><br/>

**THINK BEYOND. BUILD BEYOND.**

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:09090B,50:00E5FF,100:09090B&height=3&section=header" width="100%"/>

</div>

# 01 — PROJECT OVERVIEW

## CloudScaleR – Secure & Auto-Scalable Cloud Platform on AWS

CloudScaleR is an independent AWS Infrastructure Proof of Concept (PoC) developed to demonstrate practical cloud infrastructure deployment and management using Amazon Web Services.

The project focuses on implementing core AWS infrastructure components, including networking, compute resources, storage, identity management, security controls, monitoring and audit logging.

The environment includes two EC2 instances:

- Ubuntu Linux EC2 instance hosting a website through NGINX.
- Windows Server EC2 instance hosting a website through IIS.

Additional AWS services are used to demonstrate cloud storage, access management, monitoring, notifications and activity logging.

### Project Vision

Build a practical understanding of how cloud infrastructure components work together to create a secure and manageable AWS environment.

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=16&duration=2500&pause=1000&color=00E5FF&center=true&vCenter=true&width=800&lines=DESIGN+THE+NETWORK;DEPLOY+THE+SERVERS;CONFIGURE+THE+SECURITY;MONITOR+THE+INFRASTRUCTURE;DOCUMENT+THE+RESULTS"/>

</div>

## Project Objectives

- Create a custom AWS VPC.
- Configure a public subnet and internet connectivity.
- Deploy Ubuntu and Windows EC2 instances.
- Configure NGINX and IIS web servers.
- Host websites on cloud infrastructure.
- Implement S3 object storage.
- Configure EBS block storage and snapshots.
- Configure IAM users, groups, roles and MFA.
- Implement Security Group access controls.
- Configure CloudWatch alarms.
- Configure SNS email notifications.
- Enable CloudTrail management event logging.
- Document infrastructure configuration and test evidence.

---

# 02 — PROJECT DETAILS

| Property | Details |
|---|---|
| Project | CloudScaleR |
| Full Name | Secure & Auto-Scalable Cloud Platform on AWS |
| Category | Cloud Computing |
| Type | Independent Self-Learning PoC |
| Provider | Amazon Web Services |
| Region | Europe (Stockholm) |
| Region Code | eu-north-1 |
| Linux OS | Ubuntu Server |
| Windows OS | Windows Server 2025 |
| Web Server | NGINX and IIS |
| Author | GhostMaskR |
| Year | 2026 |

## Project Scope

The project demonstrates:

1. Cloud network creation.
2. Server deployment.
3. Website hosting.
4. Storage configuration.
5. Identity and access management.
6. Network security.
7. Monitoring and alert configuration.
8. Audit logging.
9. Technical documentation.

---

# 03 — AWS ARCHITECTURE

## Infrastructure Architecture

CloudScaleR uses a custom VPC and a public subnet to host its Linux and Windows EC2 instances.

An Internet Gateway provides internet connectivity through the public route table. Security Groups control permitted network traffic.

Storage, IAM, monitoring and auditing services support the infrastructure.

<div align="center">

<img src="architecture/architecture-diagram.png" width="100%" alt="CloudScaleR AWS Architecture"/>

**Figure: CloudScaleR AWS Infrastructure Architecture**

</div>

> Upload the actual architecture image to `architecture/architecture-diagram.png`. The diagram must reflect deployed resources, not planned services.

## Network Architecture

| Component | Configuration |
|---|---|
| VPC | CloudScaleR-VPC |
| VPC CIDR | 10.0.0.0/16 |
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
                      /       \
                     /         \
                    /           \
              LINUX EC2      WINDOWS EC2
               NGINX             IIS
                 |                |
                 |                |
             WEBSITE           WEBSITE
```

## AWS Infrastructure Components

| Layer | Components |
|---|---|
| Networking | VPC, Subnet, Internet Gateway, Route Table |
| Compute | Linux EC2, Windows EC2 |
| Web Hosting | NGINX, IIS |
| Storage | S3, EBS, Snapshots |
| Identity | IAM User, Group, Role, MFA |
| Network Security | Security Groups |
| Monitoring | CloudWatch |
| Notifications | SNS |
| Auditing | CloudTrail |

---

# 04 — NETWORKING IMPLEMENTATION

## 4.1 Amazon VPC

**Purpose:** Create an isolated virtual network for AWS resources.

Implemented configuration:

- Custom VPC created.
- VPC CIDR configured.
- Public subnet created.
- Internet Gateway created and attached.
- Public route table configured.
- Default route added.
- Subnet association configured.

## 4.2 Internet Gateway

The Internet Gateway provides internet connectivity for eligible resources in the public subnet through the associated route table.

## 4.3 Route Table

| Route Destination | Target |
|---|---|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | CloudScaleR-IGW |

## 4.4 Public Subnet

The public subnet contains the Linux and Windows EC2 instances.

Subnet configuration:

- CIDR: 10.0.1.0/24
- Availability Zone: eu-north-1c
- Public IPv4 auto-assignment configured.

---

# 05 — COMPUTE IMPLEMENTATION

## 5.1 Linux EC2 Instance

**Instance Name:** CloudScaleR-Web-linux

| Configuration | Value |
|---|---|
| Instance ID | i-02baf92f22808cce1 |
| Operating System | Ubuntu Server |
| Instance Type | t3.micro |
| Private IP | 10.0.1.113 |
| Web Server | NGINX |
| Website Port | 8080 |

### Implementation

1. Launched Ubuntu Server EC2.
2. Configured key pair.
3. Connected through SSH.
4. Installed NGINX.
5. Enabled the NGINX service.
6. Started the service.
7. Uploaded website archive.
8. Configured website document directory.
9. Configured NGINX on port 8080.
10. Tested local HTTP response.
11. Tested browser access using public IP.

### NGINX Commands

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx
```

### HTTP Validation

```bash
curl -I http://localhost:8080
```

Recorded local response:

```text
HTTP/1.1 200 OK
```

## 5.2 Windows EC2 Instance

**Instance Name:** CloudScaleR-Web-windows

| Configuration | Value |
|---|---|
| Instance ID | i-0369b1d64f0105b53 |
| Operating System | Windows Server 2025 |
| Instance Type | t3.micro |
| Private IP | 10.0.1.24 |
| Web Server | IIS |
| Remote Access | RDP |

### Implementation

1. Launched Windows Server EC2.
2. Configured the Windows key pair.
3. Connected through Remote Desktop Protocol.
4. Opened Server Manager.
5. Configured Internet Information Services.
6. Created and started the website.
7. Tested browser access using the public IP.

---

# 06 — STORAGE IMPLEMENTATION

## 6.1 Amazon S3

**Purpose:** Object storage.

| Configuration | Value |
|---|---|
| Bucket Name | cloudscaler-storage-2026 |
| Region | eu-north-1 |
| Object | Blue Lock_ Rivalry and Evolution.png |
| Object Size | Approximately 2.6 MB |
| Storage Class | Standard |

The S3 bucket was used to demonstrate object uploading and storage management.

### S3 Evidence

- Bucket configuration.
- Object properties.
- Storage class.
- Block Public Access configuration.
- Unauthenticated access test.

## 6.2 Amazon EBS

**Purpose:** Persistent block storage for EC2 instances.

| Instance | Size | Type |
|---|---:|---|
| Linux EC2 | 8 GiB | gp3 |
| Windows EC2 | 30 GiB | gp3 |

EBS snapshots were created to demonstrate volume backup functionality.

### EBS Implementation

- Linux EBS volume.
- Windows EBS volume.
- Volume attachment.
- Snapshot creation.
- Snapshot completion verification.

---

# 07 — IDENTITY AND ACCESS MANAGEMENT

## 7.1 IAM User

| Property | Value |
|---|---|
| User | CloudScaleR-Admin |
| Group | CloudScaleR-Admins |
| MFA | Configured |

## 7.2 IAM Group

Group:

`CloudScaleR-Admins`

Attached policy:

`AdministratorAccess`

## 7.3 IAM Role

Role:

`CloudScaleR-EC2-Role`

Attached policies:

- AmazonS3ReadOnlyAccess
- CloudWatchAgentServerPolicy

The administrative group has broad permissions. Production systems should use least-privilege policies.

## 7.4 Multi-Factor Authentication

MFA was configured for the administrative IAM user to provide an additional authentication layer.

---

# 08 — NETWORK SECURITY

## Linux Security Group

`CloudScaleR-Web-SG`

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | My IP |
| HTTP | 80 | 0.0.0.0/0 |

## Windows Security Group

`CloudScaleR-Windows-SG`

| Type | Port | Source |
|---|---:|---|
| RDP | 3389 | My IP |
| HTTP | 80 | 0.0.0.0/0 |

The Linux website was configured on port 8080. Verify that port's actual Security Group rule before claiming public connectivity.

## Security Considerations

- Restrict SSH access.
- Restrict RDP access.
- Review public HTTP access.
- Review S3 public access configuration.
- Protect IAM credentials.
- Enable MFA.
- Avoid exposing private keys.

---

# 09 — MONITORING AND LOGGING

## 9.1 Amazon CloudWatch

Configured alarms:

- Linux CPU alarm.
- Linux instance status alarm.
- Windows CPU alarm.
- Windows instance status alarm.

### CPU Alarm Configuration

| Property | Configuration |
|---|---|
| Metric | CPUUtilization |
| Statistic | Average |
| Threshold | Greater than 80% |
| Evaluation Period | 5 minutes |

### Instance Status Monitoring

The instance-level status check metric was used to configure EC2 status alarms.

## 9.2 Amazon SNS

SNS topic:

`CloudScaleR-Alerts`

The email subscription was confirmed to receive notifications associated with configured alarms.

## 9.3 AWS CloudTrail

Trail:

`CloudScaleR-Trail`

Configuration:

- Management Read events.
- Management Write events.
- Logging enabled.
- Event History reviewed.

A PutMetricAlarm management event was observed in Event History.

---

# 10 — TESTING AND VALIDATION

| Test | Recorded Evidence |
|---|---|
| VPC | Custom network configured |
| Linux EC2 | Instance deployed |
| Windows EC2 | 3/3 checks passed |
| SSH | Remote login |
| RDP | Remote desktop |
| NGINX | Active and running |
| curl | HTTP 200 OK |
| Linux Website | Browser test |
| Windows Website | Browser test |
| S3 | Object uploaded |
| EBS | Volumes configured |
| Snapshots | Completion confirmed |
| IAM | User, group and role |
| MFA | Configured |
| CloudWatch | Alarms configured |
| SNS | Subscription confirmed |
| CloudTrail | Logging enabled |

Actual evidence should be used for every test result. Do not claim an alarm was triggered unless that event was tested.

---

# 11 — SCREENSHOT GALLERY

The project report includes detailed implementation evidence.

<div align="center">

### NETWORKING

<img src="screenshots/vpc/vpc-overview.png" width="85%" alt="VPC screenshot"/>

### LINUX EC2

<img src="screenshots/ec2-linux/linux-instance-summary.png" width="85%" alt="Linux EC2 screenshot"/>

### WINDOWS EC2

<img src="screenshots/ec2-windows/windows-instance-summary.png" width="85%" alt="Windows EC2 screenshot"/>

### STORAGE

<img src="screenshots/s3/s3-bucket.png" width="85%" alt="S3 screenshot"/>

### MONITORING

<img src="screenshots/cloudwatch/cloudwatch-alarms.png" width="85%" alt="CloudWatch screenshot"/>

</div>

> Add your real screenshots using these filenames or change the paths to match your uploaded files. Do not leave broken image paths in the published README.

## Complete Project Report

<div align="center">

<a href="CloudScaleR_Report.pdf">

<img src="https://img.shields.io/badge/OPEN-COMPLETE_AWS_PROJECT_REPORT-00E5FF?style=for-the-badge&logo=adobeacrobatreader&logoColor=white"/>

</a>

</div>

---

# 12 — PROJECT LIMITATIONS

CloudScaleR is an infrastructure Proof of Concept, not a production-ready deployment.

The following components are not implemented:

- Application Load Balancer.
- Auto Scaling Group.
- Amazon RDS PostgreSQL.
- AWS WAF.
- Amazon Route 53.
- Multi-AZ architecture.
- CI/CD pipeline.
- Terraform automation.

---

# 13 — FUTURE ROADMAP

## Phase 02 — Advanced AWS Infrastructure

| Planned Feature | Purpose |
|---|---|
| Application Load Balancer | Traffic distribution |
| Auto Scaling Group | Automatic capacity adjustment |
| Amazon RDS | Managed database |
| AWS WAF | Web application protection |
| Route 53 | DNS management |
| Multi-AZ | Availability improvement |
| Terraform | Infrastructure as Code |
| CI/CD | Deployment automation |

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=18&duration=2800&pause=900&color=00E5FF&center=true&vCenter=true&width=700&lines=PHASE+01%3A+INFRASTRUCTURE+POC;PHASE+02%3A+ADVANCED+CLOUD;PHASE+03%3A+AUTOMATION;PHASE+04%3A+SECURITY+ENHANCEMENT"/>

</div>

---

# 14 — TECHNOLOGY STACK

<div align="center">

<img src="https://skillicons.dev/icons?i=aws,linux,windows,nginx,git,github&theme=dark"/>

<br/><br/>

<img src="https://img.shields.io/badge/CLOUD-AWS-FF9900?style=for-the-badge&logo=amazonaws"/>
<img src="https://img.shields.io/badge/SERVER-LINUX-00E5FF?style=for-the-badge&logo=linux"/>
<img src="https://img.shields.io/badge/SERVER-WINDOWS-0078D4?style=for-the-badge&logo=windows"/>
<img src="https://img.shields.io/badge/WEB_SERVER-NGINX-009639?style=for-the-badge&logo=nginx"/>
<img src="https://img.shields.io/badge/VERSION_CONTROL-GITHUB-FFFFFF?style=for-the-badge&logo=github&logoColor=black"/>

</div>

---

# 15 — LEARNING OUTCOMES

The project provided practical experience in:

- AWS networking fundamentals.
- VPC and subnet configuration.
- EC2 instance deployment.
- Linux administration.
- Windows Server administration.
- NGINX and IIS configuration.
- S3 object storage.
- EBS storage and snapshots.
- IAM and MFA.
- Security Group configuration.
- CloudWatch monitoring.
- SNS notifications.
- CloudTrail management logging.
- Technical documentation.

---

# 16 — REPOSITORY STRUCTURE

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

# 17 — AUTHOR

<div align="center">

<img src="https://img.shields.io/badge/PROJECT_AUTHOR-GhostMaskR-00E5FF?style=for-the-badge&logo=github&logoColor=white"/>

### GHOSTMASKR

**Cloud Infrastructure • Cybersecurity • Technology**

Independent Self-Learning AWS Project

<a href="https://github.com/GhostMaskR">

<img src="https://img.shields.io/badge/VISIT-GITHUB_PROFILE-181717?style=for-the-badge&logo=github"/>

</a>

<br/><br/>

**THINK BEYOND. SECURE BEYOND.**

</div>

---

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=20&duration=3000&pause=1000&color=00E5FF&center=true&vCenter=true&width=750&lines=THANK+YOU+FOR+VISITING;KEEP+LEARNING.+KEEP+BUILDING.;THE+CLOUD+IS+YOUR+PLAYGROUND."/>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00E5FF,30:006477,70:002B36,100:09090B&height=190&section=footer&animation=fadeIn"/>

**CLOUDSCALER — LEARN • BUILD • DEPLOY • SECURE**

</div>
