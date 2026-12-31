# ☁️ CloudScaleR – Secure & Auto-Scalable Cloud Platform on AWS

\<p align="center">
&#x20; \<img src="images/project-banner.jpg" width="100%" alt="CloudScaleR AWS Project Banner"/>
\</p>

\<p align="center">
&#x20; \<strong>Secure Cloud Infrastructure | AWS | Networking | Compute | Storage | Monitoring\</strong>
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/AWS-Cloud-orange?logo=amazonaws](https://img.shields.io/badge/AWS-Cloud-orange?logo=amazonaws)" alt="AWS Cloud"/>
&#x20; \<img src="[https://img.shields.io/badge/Platform-AWS-232F3E?logo=amazonaws](https://img.shields.io/badge/Platform-AWS-232F3E?logo=amazonaws)" alt="AWS Platform"/>
&#x20; \<img src="[https://img.shields.io/badge/OS-Ubuntu%20%7C%20Windows-blue](https://img.shields.io/badge/OS-Ubuntu%20%7C%20Windows-blue)" alt="Operating Systems"/>
&#x20; \<img src="[https://img.shields.io/badge/Status-Completed%20PoC-success](https://img.shields.io/badge/Status-Completed%20PoC-success)" alt="Project Status"/>
&#x20; \<img src="[https://img.shields.io/badge/License-MIT-green](https://img.shields.io/badge/License-MIT-green)" alt="MIT License"/>
\</p>

---

## 📌 Project Overview

**CloudScaleR** is an AWS Infrastructure Proof of Concept (PoC) developed to understand and implement secure cloud infrastructure using Amazon Web Services.

The project demonstrates how to configure cloud networking, deploy Linux and Windows virtual servers, host websites, manage storage, configure identity and access management, and monitor infrastructure using AWS services.

The primary objective is to gain practical experience in AWS infrastructure deployment, cloud administration, networking, security, and monitoring.

## 🎯 Project Objectives

- Build a custom AWS Virtual Private Cloud (VPC).
- Configure a public subnet and internet connectivity.
- Deploy Ubuntu Linux and Windows Server EC2 instances.
- Configure NGINX and Microsoft IIS web servers.
- Implement Amazon S3 object storage.
- Configure EBS volumes and snapshots.
- Manage access using AWS IAM.
- Configure Security Groups and network access rules.
- Monitor EC2 resources using Amazon CloudWatch.
- Configure SNS email notifications.
- Enable AWS CloudTrail activity logging.

---

## 🏗️ AWS Architecture

\<p align="center">
&#x20; \<img src="images/aws-architecture.jpg" width="95%" alt="CloudScaleR AWS Architecture"/>
\</p>

### Infrastructure Components

| Layer         | AWS Service       | Purpose                        |
| ------------- | ----------------- | ------------------------------ |
| Networking    | Amazon VPC        | Isolated cloud network         |
| Networking    | Public Subnet     | Public resource placement      |
| Networking    | Internet Gateway  | Internet connectivity          |
| Compute       | Amazon EC2        | Virtual servers                |
| Web Server    | NGINX             | Linux website hosting          |
| Web Server    | Microsoft IIS     | Windows website hosting        |
| Storage       | Amazon S3         | Object storage                 |
| Storage       | Amazon EBS        | Block storage                  |
| Security      | AWS IAM           | Identity and access management |
| Security      | Security Groups   | Instance-level traffic control |
| Monitoring    | Amazon CloudWatch | Resource monitoring and alarms |
| Notifications | Amazon SNS        | Email alerts                   |
| Auditing      | AWS CloudTrail    | API activity logging           |

---

## 🌐 1. Cloud Infrastructure

\<p align="center">
&#x20; \<img src="images/cloud-infrastructure.jpg" width="90%" alt="Cloud Infrastructure"/>
\</p>

CloudScaleR uses AWS cloud infrastructure to deploy and manage computing, networking, storage, and monitoring resources.

**AWS Region:** Europe (Stockholm) – `eu-north-1`

---

## 🔌 2. Networking – Amazon VPC

\<p align="center">
&#x20; \<img src="images/network-security.jpg" width="90%" alt="Cloud Network Security"/>
\</p>

Created a custom Virtual Private Cloud with public internet connectivity.

### VPC Configuration

| Configuration     | Value                        |
| ----------------- | ---------------------------- |
| VPC Name          | CloudScaleR-VPC              |
| IPv4 CIDR         | 10.0.0.0/16                  |
| Public Subnet     | CloudScaleR-Public-Subnet    |
| Subnet CIDR       | 10.0.1.0/24                  |
| Availability Zone | eu-north-1c                  |
| Internet Gateway  | CloudScaleR-IGW              |
| Route Table       | CloudScaleR-Public-RT        |
| Default Route     | 0.0.0.0/0 → Internet Gateway |

### Implemented Tasks

- Created a custom VPC.
- Created a public subnet.
- Created and attached an Internet Gateway.
- Configured a public route table.
- Associated the route table with the subnet.
- Enabled automatic public IPv4 assignment.
- Configured instance Security Groups.

---

## 🖥️ 3. Linux EC2 – Ubuntu Server

\<p align="center">
&#x20; \<img src="images/linux-ec2.jpg" width="90%" alt="Ubuntu Linux EC2 Server"/>
\</p>

Deployed an Ubuntu Server EC2 instance and configured NGINX.

### Instance Details

| Configuration    | Value                 |
| ---------------- | --------------------- |
| Instance Name    | CloudScaleR-Web-linux |
| Instance Type    | t3.micro              |
| Operating System | Ubuntu Server         |
| Private IP       | 10.0.1.113            |

### NGINX Configuration

- Installed NGINX.
- Enabled the NGINX service.
- Started the NGINX service.
- Configured the website on port `8080`.
- Tested the local web server using curl.
- Verified an HTTP 200 OK response.

**Test command:**

```bash
curl -I http://localhost:8080
```

---

## 🪟 4. Windows EC2 – Windows Server

\<p align="center">
&#x20; \<img src="images/windows-ec2.jpg" width="90%" alt="Windows Server EC2"/>
\</p>

Deployed a Windows Server EC2 instance and configured Microsoft IIS.

### Instance Details

| Configuration    | Value                   |
| ---------------- | ----------------------- |
| Instance Name    | CloudScaleR-Web-windows |
| Instance Type    | t3.micro                |
| Operating System | Windows Server 2025     |
| Private IP       | 10.0.1.24               |

### Implemented Tasks

- Launched Windows Server EC2.
- Connected using Remote Desktop Protocol (RDP).
- Installed and configured IIS.
- Hosted a test website.
- Verified website access through a browser.

---

## 🌍 5. Web Server Configuration

### NGINX – Linux Web Server

\<p align="center">
&#x20; \<img src="images/nginx-server.jpg" width="85%" alt="NGINX Web Server"/>
\</p>

NGINX was installed and configured on the Ubuntu EC2 instance to host a website.

### Microsoft IIS – Windows Web Server

\<p align="center">
&#x20; \<img src="images/iis-server.jpg" width="85%" alt="Microsoft IIS Web Server"/>
\</p>

Microsoft IIS was configured on Windows Server to host and test a website.

---

## 🪣 6. Amazon S3 – Object Storage

\<p align="center">
&#x20; \<img src="images/amazon-s3.jpg" width="85%" alt="Amazon S3 Storage"/>
\</p>

Created an Amazon S3 bucket to understand cloud-based object storage.

### Bucket Details

| Configuration    | Value                    |
| ---------------- | ------------------------ |
| Bucket Name      | cloudscaler-storage-2026 |
| Region           | eu-north-1               |
| Storage Class    | S3 Standard              |
| Object Ownership | Bucket Owner Enforced    |

### Implemented Tasks

- Created an S3 bucket.
- Uploaded an object.
- Verified object storage.
- Reviewed bucket access settings.

---

## 💾 7. Amazon EBS – Block Storage

\<p align="center">
&#x20; \<img src="images/amazon-ebs.jpg" width="85%" alt="Amazon EBS Storage"/>
\</p>

Configured Elastic Block Store volumes for EC2 instances.

### EBS Volume Configuration

| Instance    | Volume Type |   Size |
| ----------- | ----------- | -----: |
| Linux EC2   | gp3         |  8 GiB |
| Windows EC2 | gp3         | 30 GiB |

### Implemented Tasks

- Reviewed EBS volume configuration.
- Created EBS snapshots.
- Verified snapshot completion.

---

## 🔐 8. AWS IAM – Identity & Access Management

\<p align="center">
&#x20; \<img src="images/iam-security.jpg" width="85%" alt="AWS IAM Security"/>
\</p>

Configured IAM users, groups, policies, MFA, and an EC2 IAM role.

### IAM Resources

| Resource  | Name                 |
| --------- | -------------------- |
| IAM User  | CloudScaleR-Admin    |
| IAM Group | CloudScaleR-Admins   |
| IAM Role  | CloudScaleR-EC2-Role |
| MFA       | Enabled for IAM user |

### Policies Configured

- `AdministratorAccess` – attached to the admin group.
- `AmazonS3ReadOnlyAccess` – attached to the EC2 role.
- `CloudWatchAgentServerPolicy` – attached to the EC2 role.

**Security Note:** AdministratorAccess provides broad administrative permissions. A production deployment should use least-privilege IAM policies.

---

## 🛡️ 9. Security Groups

Configured instance-level inbound traffic rules.

### Linux Security Group

| Security Group     | Port | Purpose |
| ------------------ | ---: | ------- |
| CloudScaleR-Web-SG |   22 | SSH     |
| CloudScaleR-Web-SG |   80 | HTTP    |

### Windows Security Group

| Security Group         | Port | Purpose |
| ---------------------- | ---: | ------- |
| CloudScaleR-Windows-SG | 3389 | RDP     |
| CloudScaleR-Windows-SG |   80 | HTTP    |

SSH and RDP access were restricted to the configured source IP where applicable.

---

## 📊 10. Amazon CloudWatch – Monitoring

\<p align="center">
&#x20; \<img src="images/cloudwatch-monitoring.jpg" width="90%" alt="Amazon CloudWatch Monitoring"/>
\</p>

Configured CloudWatch alarms to monitor EC2 resources.

### Implemented Monitoring

- Linux EC2 CPU utilization alarm.
- Windows EC2 CPU utilization alarm.
- CPU threshold: greater than 80%.
- Evaluation period: 5 minutes.
- EC2 instance status check alarms.

CloudWatch helps identify resource utilization and instance health issues.

---

## 🔔 11. Amazon SNS – Notifications

\<p align="center">
&#x20; \<img src="images/sns-notifications.jpg" width="85%" alt="Amazon SNS Notifications"/>
\</p>

Created an SNS topic for infrastructure notifications.

### SNS Configuration

| Configuration       | Value              |
| ------------------- | ------------------ |
| Topic Name          | CloudScaleR-Alerts |
| Subscription        | Email              |
| Subscription Status | Confirmed          |

SNS can deliver notifications when connected to supported CloudWatch alarm actions.

---

## 📜 12. AWS CloudTrail – Activity Logging

\<p align="center">
&#x20; \<img src="images/cloudtrail-logging.jpg" width="85%" alt="AWS CloudTrail Logging"/>
\</p>

Configured CloudTrail to record AWS account activity.

### CloudTrail Configuration

| Configuration     | Value             |
| ----------------- | ----------------- |
| Trail Name        | CloudScaleR-Trail |
| Management Events | Read and Write    |
| Logging           | Enabled           |

### Implemented Tasks

- Created a CloudTrail trail.
- Enabled management event logging.
- Reviewed Event History.
- Verified recorded management activity.

CloudTrail provides visibility into API activity and supports auditing and troubleshooting.

---

## 🗄️ 13. Cloud Storage Overview

\<p align="center">
&#x20; \<img src="images/cloud-storage.jpg" width="90%" alt="Cloud Storage Infrastructure"/>
\</p>

CloudScaleR demonstrates two AWS storage services:

- **Amazon S3:** Object storage for files and data.
- **Amazon EBS:** Block storage attached to EC2 instances.

---

## 🧪 14. Project Validation

The following tasks were implemented and tested during the PoC.

| Test                           | Result               |
| ------------------------------ | -------------------- |
| Custom VPC creation            | Completed            |
| Public subnet configuration    | Completed            |
| Internet Gateway attachment    | Completed            |
| EC2 Linux deployment           | Completed            |
| EC2 Windows deployment         | Completed            |
| NGINX website test             | Completed            |
| IIS website test               | Completed            |
| S3 object upload               | Completed            |
| EBS snapshot creation          | Completed            |
| IAM user and role setup        | Completed            |
| MFA configuration              | Completed            |
| CloudWatch alarm configuration | Completed            |
| SNS email subscription         | Confirmed            |
| CloudTrail logging             | Enabled and reviewed |

---

## 🚀 15. Future Improvements

The following services are planned for future development and are not part of the currently completed PoC.

- Application Load Balancer (ALB).
- EC2 Auto Scaling Group.
- Amazon RDS PostgreSQL.
- AWS WAF.
- Amazon Route 53.
- Multi-AZ architecture.
- Infrastructure as Code using Terraform.
- CI/CD pipeline.
- Advanced security and cost optimization.

---

## 📚 16. Skills & Learning Outcomes

Through this project, practical experience was gained in:

- AWS Cloud Fundamentals.
- VPC and Networking.
- Linux Server Administration.
- Windows Server Administration.
- EC2 Deployment.
- NGINX and IIS Configuration.
- Cloud Storage Management.
- IAM and Access Control.
- Security Group Configuration.
- Cloud Monitoring.
- CloudTrail Auditing.
- Cloud Infrastructure Troubleshooting.

---

## ⚠️ 17. Project Disclaimer

CloudScaleR is an educational Infrastructure Proof of Concept developed for practical learning and demonstration.

It is not a production-ready cloud platform. Security, availability, scalability, backup, monitoring, and cost controls require further implementation and validation before production use.

---

## 👨‍💻 Author

\<p align="center">
&#x20; \<strong>Rohit Kushwah\</strong>
\</p>

\<p align="center">   \<a href="[https://github.com/GhostMaskR](https://github.com/GhostMaskR)">     \<img src="[https://img.shields.io/badge/GitHub-GhostMaskR-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-GhostMaskR-181717?style=for-the-badge\&logo=github)" alt="GitHub Profile"/>   \</a> \</p>

\<p align="center">   \<a href="[https://github.com/GhostMaskR/CloudScaleR-AWS-PoC](https://github.com/GhostMaskR/CloudScaleR-AWS-PoC)">     View CloudScaleR Repository   \</a> \</p>

---

\<p align="center">   \<strong>CloudScaleR\</strong>\<br/>   Secure Infrastructure. Scalable Cloud. Reliable Operations. \</p>

\<p align="center">   ⭐ If you find this project useful, consider giving it a star! \</p>
