# Project-14-AWS-VPC-Peering-Lab-Private-Network-Connectivity
# 🚀 AWS VPC Peering Lab – Private Network Connectivity

## 📘 Project Overview
This lab demonstrates how to establish secure, private network communication between two Amazon Virtual Private Clouds (VPCs) using VPC Peering.

The project covers:

- Creating isolated VPC environments  
- Establishing a VPC peering connection  
- Configuring route tables for private traffic flow  
- Launching EC2 instances for validation  
- Securing traffic using Security Groups  
- Verifying connectivity using private IP addresses  

This lab was completed as part of hands-on cloud infrastructure training with Damian Igbe and Cloud Technology Experts.

---

## 🧱 Architecture Diagram (Conceptual)

VPC-A (10.0.0.0/16)  ←→  VPC Peering Connection  ←→  VPC-B (10.1.0.0/16)

Subnet-A → EC2 Instance A  
Subnet-B → EC2 Instance B  

All traffic flows privately over AWS’s backbone network.

---

## 🎯 Objectives

By completing this lab, you will:

- Understand CIDR planning for multi-VPC environments  
- Configure VPC Peering Connections  
- Modify route tables for inter-VPC communication  
- Apply Security Group rules for controlled access  
- Validate private network connectivity  

---

## 🛠 Prerequisites

- AWS Account  
- Basic understanding of:
  - VPCs & Subnets  
  - EC2 instances  
  - Route Tables  
  - Security Groups  

---

## 📌 Step-by-Step Implementation

### ✅ Step 1 — Create Two VPCs

**VPC-A**
- CIDR Block: 10.0.0.0/16  
- Subnet-A: 10.0.1.0/24  

**VPC-B**
- CIDR Block: 10.1.0.0/16  
- Subnet-B: 10.1.1.0/24  

⚠ CIDR ranges must not overlap

---

### 🔗 Step 2 — Create VPC Peering Connection

AWS Console → VPC → Peering Connections → Create

Requester: VPC-A  
Accepter: VPC-B  

Create connection.

---

### ✅ Step 3 — Accept Peering Connection

VPC → Peering Connections → Select connection  
Actions → Accept Request  

Status should become:

Active

---

### 🗺 Step 4 — Update Route Tables

**VPC-A Route Table**

| Destination | Target |
|------------|-------|
| 10.1.0.0/16 | Peering Connection |

**VPC-B Route Table**

| Destination | Target |
|------------|-------|
| 10.0.0.0/16 | Peering Connection |

---

### 🚀 Step 5 — Launch EC2 Instances

**EC2-A**
- VPC: VPC-A  
- Subnet: Subnet-A  

**EC2-B**
- VPC: VPC-B  
- Subnet: Subnet-B  

Private IP only (no public IP required).

---

### 🔐 Step 6 — Configure Security Groups

**On EC2-A Security Group**

| Type | Source |
|-----|-------|
| ICMP (All) | 10.1.0.0/16 |
| SSH (optional) | 10.1.0.0/16 |

**On EC2-B Security Group**

| Type | Source |
|-----|-------|
| ICMP (All) | 10.0.0.0/16 |
| SSH (optional) | 10.0.0.0/16 |

---

### 🧪 Step 7 — Test Connectivity

Connect to EC2-A (via AWS Console or Bastion Host).

Run:

ping <Private-IP-of-EC2-B>

✅ Successful replies confirm:

- Peering works  
- Routing is correct  
- Security groups are properly configured  

---

## ⚠ Common Troubleshooting

| Issue | Fix |
|------|----|
| Ping fails | Check route tables |
| Timeout | Check security groups |
| No connection | Confirm CIDRs don’t overlap |
| Peering inactive | Accept request |

---

## 📚 Key Takeaways

- VPC Peering enables private network communication  
- Route tables control traffic flow between VPCs  
- Security Groups control instance-level access  
- No transitive routing is supported in VPC Peering  

---

## 🏗 Future Enhancements

- Add Bastion (Jump Host) for secure access  
- Implement Terraform automation  
- Monitor traffic using VPC Flow Logs  
- Expand to cross-account peering  

---

## 📎 Repository Structure (Suggested)

aws-vpc-peering-lab/
│
├── README.md
├── architecture-diagram.png
├── steps-performed.md
└── screenshots/

