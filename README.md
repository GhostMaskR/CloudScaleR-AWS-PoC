
<div align="center">

<!-- ================= HERO ================= -->

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:09090B,20:002B36,55:006477,100:00E5FF&height=280&section=header&text=CloudScaleR&fontSize=76&fontColor=FFFFFF&fontAlignY=36&animation=fadeIn&desc=SECURE%20CLOUD%20INFRASTRUCTURE&descAlignY=58&descSize=20"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=20&duration=2500&pause=800&color=00E5FF&center=true&vCenter=true&width=900&height=75&lines=INITIALIZING+CLOUDSCALER...;AWS+INFRASTRUCTURE+PROOF+OF+CONCEPT;NETWORKING+%7C+COMPUTE+%7C+STORAGE;SECURITY+%7C+MONITORING+%7C+AUDITING;LEARN+%E2%80%A2+BUILD+%E2%80%A2+DEPLOY+%E2%80%A2+SECURE"/>

<br/>

<img src="https://img.shields.io/badge/CLOUD-AMAZON_WEB_SERVICES-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white"/>
<img src="https://img.shields.io/badge/PROJECT-INFRASTRUCTURE_POC-00E5FF?style=for-the-badge"/>
<img src="https://img.shields.io/badge/REGION-EU--NORTH--1-202027?style=for-the-badge"/>
<img src="https://img.shields.io/badge/AUTHOR-GHOSTMASKR-00E5FF?style=for-the-badge&logo=github"/>

<br/><br/>

**THINK BEYOND. BUILD BEYOND.**

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:09090B,50:00E5FF,100:09090B&height=3&section=header" width="100%"/>

</div>

<!-- ================= INTRODUCTION ================= -->

# 01 — PROJECT OVERVIEW

## CloudScaleR – Secure & Auto-Scalable Cloud Platform on AWS

CloudScaleR is an independent AWS Infrastructure Proof of Concept (PoC) developed to demonstrate practical cloud infrastructure deployment and management using Amazon Web Services.

The project focuses on implementing core cloud infrastructure components, including networking, compute resources, storage, identity management, security controls, monitoring and audit logging.

The infrastructure contains two EC2 instances:

- Ubuntu Linux EC2 instance hosting a website through NGINX.
- Windows Server EC2 instance hosting a website through IIS.

Additional AWS services demonstrate object storage, block storage, identity management, monitoring, notifications and activity logging.

<div align="center">

<img src="https://images.unsplash.com/photo-1451187580459-43490279c0fa?w=1200&q=85" width="95%" alt="Global digital cloud infrastructure"/>

**GLOBAL CONNECTIVITY • CLOUD COMPUTING • DIGITAL INFRASTRUCTURE**

</div>

## Project Objectives

- Design a custom AWS VPC.
- Configure a public subnet and internet connectivity.
- Deploy Ubuntu and Windows EC2 instances.
- Configure NGINX and IIS web servers.
- Host websites on cloud infrastructure.
- Implement Amazon S3 object storage.
- Configure Amazon EBS block storage and snapshots.
- Implement IAM users, groups, roles and MFA.
- Configure Security Group access controls.
- Monitor EC2 resources using CloudWatch.
- Configure email notifications using SNS.
- Record AWS management activities using CloudTrail.
- Document infrastructure configuration and test evidence.

---

# 02 — PROJECT INFORMATION

| Property | Details |
|---|---|
| Project Name | CloudScaleR |
| Full Name | Secure & Auto-Scalable Cloud Platform on AWS |
| Category | Cloud Computing / Infrastructure |
| Project Type | Independent Self-Learning PoC |
| Cloud Provider | Amazon Web Services |
| AWS Region | Europe (Stockholm) |
| Region Code | eu-north-1 |
| Linux Operating System | Ubuntu Server |
| Windows Operating System | Windows Server 2025 |
| Linux Web Server | NGINX |
| Windows Web Server | IIS |
| Project Author | GhostMaskR |
| Year | 2026 |

---

<!-- ================= ARCHITECTURE ================= -->

# 03 — AWS INFRASTRUCTURE ARCHITECTURE

## Architecture Overview

CloudScaleR uses a custom AWS Virtual Private Cloud with a public subnet.

An Internet Gateway provides internet connectivity through the public route table. Linux and Windows EC2 instances operate inside the public subnet.

Security Groups control permitted network traffic. Storage, identity, monitoring and auditing services support the infrastructure.

<div align="center">

<img src="https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=1200&q=85" width="95%" alt="Data center and cloud server infrastructure"/>

**CLOUD COMPUTE • NETWORKING • SERVER INFRASTRUCTURE**

</div>

## Network Configuration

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
                          v
                  INTERNET GATEWAY
                          |
                          v
                   PUBLIC ROUTE TABLE
                          |
                          v
                    CLOUDSCALER VPC
                     10.0.0.0/16
                          |
                          v
                     PUBLIC SUBNET
                      10.0.1.0/24
                       /       \
                      /         \
                     v           v
                LINUX EC2    WINDOWS EC2
                  NGINX          IIS
```

## Infrastructure Layers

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

<!-- ================= COMPUTE ================= -->

# 04 — COMPUTE INFRASTRUCTURE

## 4.1 Linux EC2 — Ubuntu Server

<div align="center">

<img src="https://images.unsplash.com/photo-1629654297299-c8506221ca97?w=1100&q=85" width="90%" alt="Linux terminal and command line environment"/>

**UBUNTU LINUX • NGINX • SERVER ADMINISTRATION**

</div>

| Configuration | Value |
|---|---|
| Instance Name | CloudScaleR-Web-linux |
| Instance ID | i-02baf92f22808cce1 |
| Operating System | Ubuntu Server |
| Instance Type | t3.micro |
| Private IP | 10.0.1.113 |
| Web Server | NGINX |
| Website Port | 8080 |

### Implementation

1. Launched Ubuntu Server EC2.
2. Configured the key pair.
3. Connected through SSH.
4. Installed NGINX.
5. Enabled the NGINX service.
6. Started the NGINX service.
7. Uploaded the website archive.
8. Configured the website directory.
9. Configured NGINX on port 8080.
10. Tested the local HTTP response.
11. Tested website access through the public IP.

### NGINX Installation

```bash
sudo apt update
sudo apt install nginx -y
```

### Enable and Start NGINX

```bash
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

## 4.2 Windows EC2 — Windows Server

<div align="center">

<img src="https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=1100&q=85" width="90%" alt="Enterprise server infrastructure"/>

**WINDOWS SERVER • IIS • REMOTE ADMINISTRATION**

</div>

| Configuration | Value |
|---|---|
| Instance Name | CloudScaleR-Web-windows |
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
6. Configured the website.
7. Started the website.
8. Tested browser access through the public IP.

---

<!-- ================= STORAGE ================= -->

# 05 — CLOUD STORAGE INFRASTRUCTURE

## 5.1 Amazon S3 — Object Storage

<div align="center">

<img src="https://images.unsplash.com/photo-1544197150-b99a580bb7a8?w=1100&q=85" width="90%" alt="Network storage infrastructure"/>

**OBJECT STORAGE • DATA MANAGEMENT • AMAZON S3**

</div>

| Configuration | Value |
|---|---|
| Bucket Name | cloudscaler-storage-2026 |
| Region | eu-north-1 |
| Uploaded Object | Blue Lock_ Rivalry and Evolution.png |
| Object Size | Approximately 2.6 MB |
| Storage Class | Standard |

The S3 bucket was used to demonstrate object uploading and storage management.

## 5.2 Amazon EBS — Block Storage

<div align="center">

<img src="https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=1100&q=85" width="90%" alt="Data center storage servers"/>

**BLOCK STORAGE • VOLUME MANAGEMENT • SNAPSHOTS**

</div>

| Instance | Volume Size | Volume Type |
|---|---:|---|
| Linux EC2 | 8 GiB | gp3 |
| Windows EC2 | 30 GiB | gp3 |

EBS snapshots were created to demonstrate volume backup functionality.

### EBS Implementation

- Linux EBS volume configured.
- Windows EBS volume configured.
- Volumes attached to EC2 instances.
- Snapshots created.
- Snapshot completion verified.

---

<!-- ================= IAM ================= -->

# 06 — IDENTITY AND ACCESS MANAGEMENT

<div align="center">

<img src="https://images.unsplash.com/photo-1550751827-4bd374c3f58b?w=1100&q=85" width="90%" alt="Cybersecurity technology and digital protection"/>

**IDENTITY • AUTHENTICATION • ACCESS CONTROL**

</div>

## IAM User

| Property | Configuration |
|---|---|
| IAM User | CloudScaleR-Admin |
| IAM Group | CloudScaleR-Admins |
| MFA | Configured |

## IAM Group

Group name:

`CloudScaleR-Admins`

Attached policy:

`AdministratorAccess`

## IAM Role

Role name:

`CloudScaleR-EC2-Role`

Attached policies:

- AmazonS3ReadOnlyAccess
- CloudWatchAgentServerPolicy

The administrative group policy provides broad permissions. Production environments should follow the principle of least privilege.

## Multi-Factor Authentication

MFA was configured for the administrative IAM user to provide an additional authentication layer.

---

<!-- ================= SECURITY ================= -->

# 07 — NETWORK SECURITY

## Linux Security Group

`CloudScaleR-Web-SG`

| Protocol | Port | Source |
|---|---:|---|
| SSH | 22 | My IP |
| HTTP | 80 | 0.0.0.0/0 |

## Windows Security Group

`CloudScaleR-Windows-SG`

| Protocol | Port | Source |
|---|---:|---|
| RDP | 3389 | My IP |
| HTTP | 80 | 0.0.0.0/0 |

The Linux website was configured on port 8080. Verify the corresponding inbound Security Group rule before claiming external access is fully configured.

## Security Considerations

- Restrict SSH access.
- Restrict RDP access.
- Review public HTTP access.
- Review S3 public access configuration.
- Protect IAM credentials.
- Enable MFA.
- Avoid exposing private keys.
- Apply least-privilege permissions.

---

<!-- ================= MONITORING ================= -->

# 08 — MONITORING AND AUDITING

<div align="center">

<img src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=1100&q=85" width="90%" alt="Monitoring and analytics dashboard"/>

**OBSERVABILITY • MONITORING • AUDITING**

</div>

## 8.1 Amazon CloudWatch

Configured alarms:

- Linux CPU utilization alarm.
- Windows CPU utilization alarm.
- Linux instance status check alarm.
- Windows instance status check alarm.

### CPU Alarm Configuration

| Parameter | Value |
|---|---|
| Metric | CPUUtilization |
| Statistic | Average |
| Threshold | Greater than 80% |
| Evaluation Period | 5 minutes |

## 8.2 Amazon SNS

SNS topic:

`CloudScaleR-Alerts`

The email subscription was confirmed for receiving monitoring notifications.

## 8.3 AWS CloudTrail

Trail:

`CloudScaleR-Trail`

Configuration:

- Management Read events.
- Management Write events.
- Logging enabled.
- Event History reviewed.

A PutMetricAlarm management event was observed in Event History.

---

<!-- ================= TESTING ================= -->

# 09 — TESTING AND VALIDATION

| Test | Recorded Evidence |
|---|---|
| VPC | Custom VPC and subnet configured |
| Linux EC2 | Instance deployed |
| Windows EC2 | 3/3 status checks passed |
| SSH | Remote Ubuntu login |
| RDP | Remote Windows desktop |
| NGINX | Active and running |
| Local HTTP | HTTP 200 OK |
| Linux Website | Browser access tested |
| Windows Website | Browser access tested |
| S3 | Object uploaded |
| EBS | Volumes configured |
| Snapshots | Completion confirmed |
| IAM | User, group and role configured |
| MFA | Configured |
| CloudWatch | Alarms configured |
| SNS | Email subscription confirmed |
| CloudTrail | Management logging enabled |

Actual evidence should support each test result. Do not claim an alarm was triggered unless it was actually tested.

---

<!-- ================= DOCUMENTATION ================= -->

# 10 — PROJECT DOCUMENTATION

<div align="center">

<img src="https://img.shields.io/badge/PROJECT_DOCUMENTATION-COMPLETE_REPORT-00E5FF?style=for-the-badge&logo=adobeacrobatreader&logoColor=white"/>

<br/><br/>

<a href="CloudScaleR_Report.pdf">

<img src="https://img.shields.io/badge/OPEN-PDF_PROJECT_REPORT-00E5FF?style=for-the-badge&logo=adobeacrobatreader&logoColor=white"/>

</a>

<br/><br/>

The complete PDF report includes project implementation details, AWS configuration records, screenshots and technical documentation.

</div>

---

<!-- ================= LIMITATIONS ================= -->

# 11 — PROJECT LIMITATIONS

CloudScaleR is an infrastructure Proof of Concept and is not a production-ready deployment.

The following features are not included in the implemented infrastructure:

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

<!-- ================= ROADMAP ================= -->

# 12 — FUTURE ROADMAP

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=18&duration=2600&pause=900&color=00E5FF&center=true&vCenter=true&width=800&lines=PHASE+02%3A+APPLICATION+LOAD+BALANCER;PHASE+03%3A+AUTO+SCALING;PHASE+04%3A+AMAZON+RDS;PHASE+05%3A+AWS+WAF;PHASE+06%3A+TERRAFORM+AUTOMATION"/>

</div>

| Planned Component | Objective |
|---|---|
| Application Load Balancer | Traffic distribution |
| Auto Scaling Group | Automatic capacity adjustment |
| Amazon RDS | Managed database |
| AWS WAF | Web application protection |
| Route 53 | DNS management |
| Multi-AZ | Improve availability |
| Terraform | Infrastructure as Code |
| CI/CD | Deployment automation |

---

<!-- ================= LEARNING ================= -->

# 13 — LEARNING OUTCOMES

This project provided practical experience in:

- AWS networking fundamentals.
- VPC and subnet configuration.
- EC2 deployment and administration.
- Linux server administration.
- Windows Server administration.
- NGINX and IIS configuration.
- Amazon S3 object storage.
- Amazon EBS and snapshots.
- IAM identity and permissions.
- Multi-Factor Authentication.
- Security Group configuration.
- CloudWatch monitoring.
- SNS notifications.
- CloudTrail audit logging.
- Technical project documentation.

---

<!-- ================= TECHNOLOGY ================= -->

# 14 — TECHNOLOGY STACK

<div align="center">

<img src="https://skillicons.dev/icons?i=aws,linux,windows,nginx,git,github&theme=dark"/>

<br/><br/>

<img src="https://img.shields.io/badge/CLOUD-AWS-FF9900?style=for-the-badge&logo=amazonaws"/>
<img src="https://img.shields.io/badge/OS-LINUX-00E5FF?style=for-the-badge&logo=linux"/>
<img src="https://img.shields.io/badge/OS-WINDOWS-0078D4?style=for-the-badge&logo=windows"/>
<img src="https://img.shields.io/badge/WEB_SERVER-NGINX-009639?style=for-the-badge&logo=nginx"/>
<img src="https://img.shields.io/badge/VERSION_CONTROL-GITHUB-FFFFFF?style=for-the-badge&logo=github&logoColor=black"/>

</div>

---

<!-- ================= REPOSITORY ================= -->

# 15 — REPOSITORY STRUCTURE

```text
CloudScaleR-AWS-PoC/
│
├── README.md
├── CloudScaleR_Report.pdf
├── LICENSE
│
└── Future Documentation
    ├── Architecture
    ├── Implementation Notes
    └── Project Evidence
```

---

<!-- ================= AUTHOR ================= -->

# 16 — PROJECT AUTHOR

<div align="center">

<img src="https://img.shields.io/badge/PROJECT_AUTHOR-GHOSTMASKR-00E5FF?style=for-the-badge&logo=github&logoColor=white"/>

### GHOSTMASKR

**Cloud Infrastructure • Cybersecurity • Technology**

Independent Self-Learning AWS Project

<a href="https://github.com/GhostMaskR">

<img src="https://img.shields.io/badge/VISIT_GITHUB_PROFILE-181717?style=for-the-badge&logo=github"/>

</a>

<br/><br/>

**LEARN • BUILD • DEPLOY • SECURE**

</div>

---

<!-- ================= FINAL FOOTER ================= -->

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=20&duration=2800&pause=1000&color=00E5FF&center=true&vCenter=true&width=750&lines=THANK+YOU+FOR+VISITING;KEEP+LEARNING.+KEEP+BUILDING.;THINK+BEYOND.+SECURE+BEYOND."/>

<br/><br/>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:00E5FF,30:006477,70:002B36,100:09090B&height=200&section=footer&animation=fadeIn"/>

**CLOUDSCALER**

**LEARN • BUILD • DEPLOY • SECURE**

</div>
