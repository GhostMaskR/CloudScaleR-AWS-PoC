
<div align="center">

<!-- ANIMATED HERO -->

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:050505,20:001C26,50:00566B,100:00E5FF&height=300&section=header&text=CLOUDSCALER&fontSize=76&fontColor=FFFFFF&fontAlignY=36&animation=fadeIn&desc=NEXT%20GENERATION%20CLOUD%20INFRASTRUCTURE&descAlignY=57&descSize=17"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=21&duration=2200&pause=700&color=00E5FF&center=true&vCenter=true&width=900&height=80&lines=INITIALIZING+CLOUDSCALER...;AWS+CLOUD+INFRASTRUCTURE;SECURE+NETWORKING;LINUX+%26+WINDOWS+COMPUTE;CLOUD+STORAGE+%26+MONITORING;LEARN+%E2%80%A2+BUILD+%E2%80%A2+DEPLOY+%E2%80%A2+SECURE"/>

<br/>

<img src="https://img.shields.io/badge/AWS-INFRASTRUCTURE-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white"/>
<img src="https://img.shields.io/badge/PROJECT-POC-00E5FF?style=for-the-badge"/>
<img src="https://img.shields.io/badge/REGION-EU--NORTH--1-202027?style=for-the-badge"/>
<img src="https://img.shields.io/badge/AUTHOR-GHOSTMASKR-00E5FF?style=for-the-badge&logo=github"/>

<br/><br/>

**THINK BEYOND. BUILD BEYOND.**

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:09090B,50:00E5FF,100:09090B&height=3&section=header" width="100%"/>

# ◈ THE CLOUDSCALER PROJECT ◈

</div>

## 01 — Project Introduction

CloudScaleR is an independent AWS Infrastructure Proof of Concept (PoC) designed to demonstrate practical cloud infrastructure deployment, configuration, security, storage and monitoring.

The project uses Amazon Web Services to create a cloud environment containing Linux and Windows compute instances, web hosting, object storage, block storage, identity management and monitoring services.

### Project Mission

**Build a practical cloud environment. Understand every layer. Configure security. Monitor infrastructure. Document the implementation.**

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&duration=2500&pause=900&color=00E5FF&center=true&vCenter=true&width=750&lines=DESIGN+THE+INFRASTRUCTURE;DEPLOY+THE+COMPUTE;CONFIGURE+THE+SECURITY;MONITOR+THE+CLOUD;DOCUMENT+EVERYTHING"/>

</div>

---

## 02 — Project Identity

| Property | Details |
|---|---|
| Project | CloudScaleR |
| Full Name | Secure & Auto-Scalable Cloud Platform on AWS |
| Category | Cloud Infrastructure |
| Type | Independent Self-Learning PoC |
| Cloud | Amazon Web Services |
| Region | Europe (Stockholm) |
| Region Code | eu-north-1 |
| Linux | Ubuntu Server |
| Windows | Windows Server 2025 |
| Web Server | NGINX + IIS |
| Author | GhostMaskR |
| Year | 2026 |

---

## 03 — Cloud Infrastructure Visuals

<div align="center">

### THE CLOUD ENVIRONMENT

<img src="https://images.unsplash.com/photo-1451187580459-43490279c0fa?w=1100&q=85" width="95%" alt="Digital global cloud infrastructure"/>

**GLOBAL CONNECTIVITY • CLOUD COMPUTING • DIGITAL INFRASTRUCTURE**

<br/><br/>

<img src="https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=1100&q=85" width="95%" alt="Cloud data center server infrastructure"/>

**SERVER INFRASTRUCTURE • COMPUTE • STORAGE**

</div>

---

## 04 — AWS Architecture

The CloudScaleR infrastructure uses a custom Virtual Private Cloud with a public subnet.

An Internet Gateway provides internet connectivity through the public route table. Linux and Windows EC2 instances host websites through NGINX and IIS.

<div align="center">

<img src="https://images.unsplash.com/photo-1518770660439-4636190af475?w=1000&q=85" width="90%" alt="Technology infrastructure"/>

</div>

### Network Configuration

| Component | Configuration |
|---|---|
| VPC | CloudScaleR-VPC |
| CIDR | 10.0.0.0/16 |
| Public Subnet | CloudScaleR-Public-Subnet |
| Subnet CIDR | 10.0.1.0/24 |
| Availability Zone | eu-north-1c |
| Internet Gateway | CloudScaleR-IGW |
| Route Table | CloudScaleR-Public-RT |
| Default Route | 0.0.0.0/0 → IGW |

### Architecture Flow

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
              NGINX           IIS
```

---

## 05 — AWS Services Ecosystem

<div align="center">

<img src="https://skillicons.dev/icons?i=aws,linux,windows,nginx,git,github&theme=dark"/>

<br/><br/>

<img src="https://img.shields.io/badge/NETWORKING-VPC_%7C_SUBNET_%7C_IGW-00E5FF?style=for-the-badge"/>
<img src="https://img.shields.io/badge/COMPUTE-EC2-FF9900?style=for-the-badge"/>
<img src="https://img.shields.io/badge/STORAGE-S3_%7C_EBS-16A34A?style=for-the-badge"/>
<img src="https://img.shields.io/badge/IDENTITY-IAM-7C3AED?style=for-the-badge"/>
<img src="https://img.shields.io/badge/MONITORING-CLOUDWATCH-0EA5E9?style=for-the-badge"/>
<img src="https://img.shields.io/badge/AUDITING-CLOUDTRAIL-64748B?style=for-the-badge"/>

</div>

### Implemented AWS Components

| Service | Purpose |
|---|---|
| Amazon VPC | Virtual network |
| Internet Gateway | Internet connectivity |
| Amazon EC2 | Compute resources |
| Amazon S3 | Object storage |
| Amazon EBS | Block storage |
| EBS Snapshots | Backup |
| AWS IAM | Identity and permissions |
| Security Groups | Network access control |
| CloudWatch | Monitoring |
| SNS | Email notifications |
| CloudTrail | Management activity logging |

---

## 06 — Compute Infrastructure

### Linux EC2

<div align="center">

<img src="https://images.unsplash.com/photo-1518770660439-4636190af475?w=850&q=80" width="85%" alt="Linux technology infrastructure"/>

</div>

| Property | Configuration |
|---|---|
| Name | CloudScaleR-Web-linux |
| Instance ID | i-02baf92f22808cce1 |
| OS | Ubuntu Server |
| Instance Type | t3.micro |
| Private IP | 10.0.1.113 |
| Web Server | NGINX |
| Website Port | 8080 |

NGINX implementation:

- Installed NGINX.
- Enabled and started the service.
- Configured website directory.
- Configured NGINX on port 8080.
- Tested local HTTP response using curl.
- Tested website access through public IP.

```bash
sudo systemctl status nginx
curl -I http://localhost:8080
```

Recorded local response: HTTP 200 OK.

### Windows EC2

<div align="center">

<img src="https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?w=850&q=80" width="85%" alt="Modern technology infrastructure"/>

</div>

| Property | Configuration |
|---|---|
| Name | CloudScaleR-Web-windows |
| Instance ID | i-0369b1d64f0105b53 |
| OS | Windows Server 2025 |
| Instance Type | t3.micro |
| Private IP | 10.0.1.24 |
| Web Server | IIS |
| Remote Access | RDP |

Windows implementation:

- Deployed Windows Server EC2.
- Connected through RDP.
- Configured IIS.
- Created and started the website.
- Tested browser access through the public IP.

---

## 07 — Cloud Storage

<div align="center">

<img src="https://images.unsplash.com/photo-1544197150-b99a580bb7a8?w=950&q=85" width="90%" alt="Cloud data storage infrastructure"/>

</div>

### Amazon S3

| Property | Value |
|---|---|
| Bucket | cloudscaler-storage-2026 |
| Region | eu-north-1 |
| Object | Blue Lock_ Rivalry and Evolution.png |
| Size | Approximately 2.6 MB |
| Storage Class | Standard |

### Amazon EBS

| Instance | Size | Type |
|---|---:|---|
| Linux | 8 GiB | gp3 |
| Windows | 30 GiB | gp3 |

EBS snapshots were created and their completion status confirmed.

---

## 08 — Identity and Access Management

<div align="center">

<img src="https://images.unsplash.com/photo-1550751827-4bd374c3f58b?w=950&q=85" width="90%" alt="Cybersecurity technology"/>

</div>

### IAM Configuration

| Component | Name / Policy |
|---|---|
| IAM User | CloudScaleR-Admin |
| IAM Group | CloudScaleR-Admins |
| Group Policy | AdministratorAccess |
| MFA | Configured |
| EC2 Role | CloudScaleR-EC2-Role |
| Role Policy 1 | AmazonS3ReadOnlyAccess |
| Role Policy 2 | CloudWatchAgentServerPolicy |

The administrative group policy is broad. A production implementation should use least-privilege permissions.

---

## 09 — Network Security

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

Linux website uses port 8080. Verify the actual Security Group rule for this port.

---

## 10 — Monitoring and Auditing

<div align="center">

<img src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=950&q=85" width="90%" alt="Monitoring analytics dashboard"/>

</div>

### CloudWatch

Configured alarms:

- Linux CPU alarm.
- Windows CPU alarm.
- Linux instance status alarm.
- Windows instance status alarm.

CPU alarm threshold: greater than 80%, Average statistic, 5-minute evaluation period.

### SNS

Topic: `CloudScaleR-Alerts`

Email subscription confirmed.

### CloudTrail

Trail: `CloudScaleR-Trail`

- Management Read events.
- Management Write events.
- Logging enabled.
- Event History reviewed.

---

## 11 — Testing and Validation

| Test | Recorded Evidence |
|---|---|
| Linux EC2 | Instance deployed |
| Windows EC2 | 3/3 status checks passed |
| SSH | Remote login |
| RDP | Remote desktop |
| NGINX | Active and running |
| curl | HTTP 200 OK |
| Linux Website | Browser tested |
| Windows Website | Browser tested |
| S3 | Object uploaded |
| EBS | Volumes configured |
| Snapshots | Completion confirmed |
| IAM | User and role configured |
| MFA | Configured |
| CloudWatch | Alarms configured |
| SNS | Subscription confirmed |
| CloudTrail | Logging enabled |

---

## 12 — Project Documentation

<div align="center">

<img src="https://img.shields.io/badge/DOCUMENTATION-COMPLETE_PROJECT_REPORT-00E5FF?style=for-the-badge&logo=adobeacrobatreader&logoColor=white"/>

<br/><br/>

<a href="CloudScaleR_Report.pdf">

**OPEN COMPLETE AWS PROJECT REPORT**

</a>

</div>

The report includes implementation details, configuration records, screenshot evidence and project documentation.

---

## 13 — Future Roadmap

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=18&duration=2500&pause=800&color=00E5FF&center=true&vCenter=true&width=800&lines=PHASE+02%3A+APPLICATION+LOAD+BALANCER;PHASE+03%3A+AUTO+SCALING;PHASE+04%3A+AMAZON+RDS;PHASE+05%3A+AWS+WAF;PHASE+06%3A+TERRAFORM+AUTOMATION"/>

</div>

| Future Component | Objective |
|---|---|
| Application Load Balancer | Traffic distribution |
| Auto Scaling Group | Automatic capacity adjustment |
| Amazon RDS | Managed database |
| AWS WAF | Web application protection |
| Route 53 | DNS management |
| Multi-AZ | Availability improvement |
| Terraform | Infrastructure as Code |
| CI/CD | Deployment automation |

These are future improvements, not implemented features.

---

## 14 — Project Learning Outcomes

- AWS networking.
- EC2 deployment.
- Linux administration.
- Windows Server administration.
- NGINX and IIS.
- S3 and EBS.
- IAM and MFA.
- Security Groups.
- CloudWatch monitoring.
- SNS notifications.
- CloudTrail auditing.
- Technical documentation.

---

## 15 — Project Limitations

CloudScaleR is an infrastructure Proof of Concept and is not production-ready.

The following components have not been implemented:

- Application Load Balancer.
- Auto Scaling Group.
- Amazon RDS.
- AWS WAF.
- Route 53.
- Multi-AZ.
- CI/CD.
- Terraform.

---

## 16 — Author

<div align="center">

<img src="https://img.shields.io/badge/PROJECT_AUTHOR-GHOSTMASKR-00E5FF?style=for-the-badge&logo=github"/>

### GHOSTMASKR

**Cloud Infrastructure • Cybersecurity • Technology**

<a href="https://github.com/GhostMaskR">

<img src="https://img.shields.io/badge/VISIT_GITHUB_PROFILE-181717?style=for-the-badge&logo=github"/>

</a>

<br/><br/>

**LEARN • BUILD • DEPLOY • SECURE**

</div>

---

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=20&duration=2800&pause=1000&color=00E5FF&center=true&vCenter=true&width=750&lines=THANK+YOU+FOR+VISITING;KEEP+LEARNING+AND+BUILDING;THINK+BEYOND.+SECURE+BEYOND."/>

<br/><br/>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:00E5FF,30:006477,70:002B36,100:09090B&height=200&section=footer&animation=fadeIn"/>

</div>
