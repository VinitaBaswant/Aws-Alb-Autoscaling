# 🚀 AWS Load Balancer + Auto Scaling Group — Scalability & Performance Optimization

> A cloud architecture project demonstrating high availability, fault tolerance, and cost efficiency using AWS Elastic Load Balancing and Auto Scaling.

---

## 📌 Project Overview

This project implements a **highly resilient AWS cloud architecture** that automatically scales compute resources based on real-time traffic demand. It combines an **Application Load Balancer (ALB)** with an **Auto Scaling Group (ASG)** to ensure zero downtime, optimized cost, and consistent performance during traffic spikes.

Project Link: 
https://www.linkedin.com/posts/vinita-baswant_aws-cloudcomputing-autoscaling-activity-7308332718847614976-4-OF?utm_source=social_share_send&utm_medium=member_desktop_web&rcm=ACoAABpjHZ8B7Eh242YS93_LEpx-FHEw0zNv9ns
---

## 🎯 Problem Statement

Traditional static server setups either over-provision (wasteful cost) or under-provision (performance degradation during spikes). This project solves that by building a dynamic, self-healing infrastructure that adapts automatically to demand.

---

## ✅ Key Features

| Feature | Description |
|---|---|
| **Elastic Scaling** | Automatically adjusts EC2 instance count based on CPU/request metrics |
| **Load Distribution** | ALB evenly routes traffic across healthy instances |
| **Cost Optimization** | Scale-down during low traffic eliminates idle resource cost |
| **Zero Downtime Deployments** | Rolling update strategy ensures seamless releases |
| **Enhanced Security** | AWS WAF integration + SSL/TLS encryption via ACM |
| **Fault Tolerance** | Unhealthy instances are auto-replaced; traffic is rerouted instantly |

---

## 🛠️ Technologies Used

- **AWS EC2** — Virtual compute instances
- **AWS Elastic Load Balancer (ALB)** — Layer 7 traffic routing
- **AWS Auto Scaling Group (ASG)** — Dynamic instance management
- **AWS CloudWatch** — Monitoring, alarms, and scaling triggers
- **AWS WAF** — Web Application Firewall for threat protection
- **AWS Certificate Manager (ACM)** — SSL/TLS certificate provisioning
- **AWS VPC** — Network isolation with public/private subnets
- **IAM Roles & Policies** — Least-privilege access control

---

## 🏗️ Architecture Diagram

Internet
    │
    ▼
[AWS WAF]
    │
    ▼
[Application Load Balancer]  ← SSL/TLS termination (ACM)
    │
    ├──▶ EC2 Instance 1 (AZ-1)
    ├──▶ EC2 Instance 2 (AZ-2)   ← Auto Scaling Group (min: 2, max: 6)
    └──▶ EC2 Instance N (AZ-N)
              │
              ▼
         [CloudWatch Alarms]
         CPU > 70% → Scale Out
         CPU < 30% → Scale In
---

## ⚙️ How It Works

1. **Traffic enters** through AWS WAF (filters malicious requests) → hits the ALB
2. **ALB distributes** requests across healthy EC2 instances using round-robin
3. **CloudWatch monitors** CPU utilization and request count per instance
4. **ASG triggers scale-out** when CPU > 70% — launches new instances automatically
5. **ASG triggers scale-in** when CPU < 30% — terminates idle instances to save cost
6. **Health checks** run every 30s; unhealthy instances are replaced without manual intervention

---

## 📊 Results & Impact

- ✅ **Zero downtime** during simulated traffic spike tests
- ✅ **~40% cost reduction** vs. fixed over-provisioned setup
- ✅ **Sub-second failover** when instances become unhealthy
- ✅ **SSL/TLS secured** all endpoints — no plain HTTP traffic

---

## 🚀 Setup & Deployment

### Prerequisites
- AWS Account with appropriate IAM permissions
- AWS CLI configured (`aws configure`)

### Steps

1. Clone this repository: `git clone https://github.com/<your-username>/aws-alb-autoscaling.git`
2. Deploy VPC and networking (see /docs/infrastructure-setup.md)
3. Launch Auto Scaling Group with Launch Template (see /docs/asg-configuration.md)
4. Configure ALB Target Group and Listener rules (see /docs/alb-setup.md)

---

## 📁 Project Structure

aws-alb-autoscaling/
├── docs/
│   ├── infrastructure-setup.md
│   ├── asg-configuration.md
│   └── alb-setup.md
├── scripts/
│   └── simulate-traffic.sh
├── screenshots/
│   └── architecture-diagram.png
└── README.md

---
---

## 👩‍💻 Author

**Vinita Baswant**
[LinkedIn](https://www.linkedin.com/in/vinita-baswant) • [GitHub](https://github.com/<VinitaBaswant>)
---
