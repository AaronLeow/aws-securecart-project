# SecureCart: Secure Application Deployment on AWS

## 📌 Project Overview
**SecureCart** is a fast-growing e-commerce platform that initially launched with a primary focus on speed rather than security. As a result, its legacy infrastructure left key backend resources—including EC2, S3, and RDS—exposed directly to the public internet, posing massive data breach risks and compliance issues.

In this project, I acted as a **Cloud Security-focused Solutions Architect**. My mission was to take this vulnerable cloud environment and completely transform it into a secure, production-ready architecture following security-first design principles aligned with the **AWS Well-Architected Framework (Security Pillar)**.

### 🗺️ Target Secure Architecture
![SecureCart Target Architecture](./images/architecture-diagram.png)

---

## 🛠️ The Insecure Baseline (Vulnerabilities Identified)
To understand real-world security oversights, the initial phase involved deploying an intentionally insecure baseline that mirrored common cloud deployment mistakes:
- **Network Permissiveness:** No network segmentation existed. All compute and database tiers were placed in public subnets. Overly permissive Security Groups allowed SSH (Port 22) and HTTP (Port 80) traffic from anywhere (`0.0.0.0/0`).
- **Data Exposure:** The Amazon RDS MySQL database was given a public IP and exposed globally. Data was transmitted and stored without encryption, and the Amazon S3 bucket was left open for public access with a risky bucket policy.
- **Identity & Monitoring Gaps:** The architecture lacked IAM role-based access controls, logging, and application-layer threat detection.

---

## 🏗️ Rebuilt Secure Architecture (Defense-in-Depth)
I systematically resolved each vulnerability by implementing a layered security model to minimize risk by default:

1. **Network Isolation & Segmentation:**
   - Designed a custom VPC from scratch, establishing distinct public and private subnets across multiple Availability Zones for high availability.
   - **Public Subnets:** Limited strictly to internet-facing components: the Application Load Balancer (ALB) and a **Bastion Host** utilized for secure administrative SSH access.
   - **Private Subnets:** Isolated the application tier (Node.js backend hosted on EC2) and the database tier (Amazon RDS MySQL), stripping them of public IP addresses to eliminate direct internet exposure.

2. **Strict Traffic Control & Least Privilege:**
   - **NAT Gateway:** Configured inside the public subnet to grant private EC2 instances secure, outbound-only internet connectivity for software updates while completely blocking incoming external connection attempts.
   - **Security Group Hardening:** Restructured firewall rules so that the private EC2 instances accept HTTP traffic *only* from the public ALB, and the private RDS database accepts incoming MySQL traffic *only* from the app server's security group.

3. **Data Protection & Encryption:**
   - Enabled storage encryption at rest for the Amazon RDS instance.
   - Re-configured the Amazon S3 bucket to activate **Block Public Access** settings and applied Server-Side Encryption with Amazon S3 Managed Keys (SSE-S3) to safeguard static assets.

4. **Application-Layer Firewall Protection:**
   - Integrated **AWS WAF (Web Application Firewall)** seamlessly with the public Application Load Balancer.
   - Deployed free AWS Managed Rule Groups—including the *Core rule set*, *Known bad inputs*, and *SQL database protection*—to automatically detect and block common Layer 7 vulnerabilities such as SQL injection, Cross-Site Scripting (XSS), and malicious bot traffic.

---

## 🚀 Services & Tech Stack Used
- **Cloud Provider:** Amazon Web Services (AWS)
- **Core Infrastructure:** Amazon VPC, Amazon EC2, Amazon RDS (MySQL), Amazon S3, Application Load Balancer (ALB)
- **Security & Networking:** AWS WAF, NAT Gateway, Internet Gateway, AWS IAM, Security Groups
- **Environment:** Node.js, Linux, Docker, AWS CLI

---

## 📖 Key Takeaways & Learnings
- **Secure by Default:** Cloud security is not merely about stacking advanced tools, but rather about designing an underlying network architecture that restricts access naturally.
- **Layered Defense:** Implementing subnets, least-privilege security groups, and encryption ensures that even if one element is compromised, adjacent layers continue to guard sensitive enterprise data.
- **Hands-on Hardening:** Gained practical experience transitioning an application from a vulnerable environment to an enterprise-grade cloud architecture that complies with modern industry standards.

---

## 📜 References & Acknowledgments
> 💡 *This project was built as part of the hands-on curriculum from the **Zero to Cloud** course by **Tech with Lucy**. Special thanks to Lucy and the course team for the exceptional architectural scenarios and security design challenges.*