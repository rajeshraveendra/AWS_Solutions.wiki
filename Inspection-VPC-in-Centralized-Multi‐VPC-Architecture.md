**Building a Centralized AWS Network Firewall Deployment for North-South & East-West Traffic Inspection**

In modern enterprise cloud architectures, security and traffic visibility are foundational requirements. With workloads distributed across multiple VPCs and traffic flowing in and out of AWS, implementing centralized traffic inspection becomes essential. In this post, we'll dive into an advanced and scalable **centralized deployment model for AWS Network Firewall**, designed to inspect both **north-south (Internet)** and **east-west (inter-VPC)** traffic using **Transit Gateway (TGW)**.

## CloudFormation Template
[Architecture - Centralized inspection by AWS NetworkDirewall](https://raw.githubusercontent.com/rajeshraveendra/AWS_Solutions/refs/heads/Inspection-VPC-in-Centralized-Multi%E2%80%90VPC-Architecture/Inspection-VPC-in-Centralized-Multi-VPC-Architecture-Ref1.yml)

# Architecture
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/69fbb9e3-95df-4a92-94f0-f97e154b715b" />

The architecture comprises **five VPCs** connected via **AWS Transit Gateway**, with traffic flowing through an **Inspection VPC** that hosts the **AWS Network Firewall**. Here's a breakdown of each VPC's role:

**1. Ingress VPC**

* **Purpose:** Entry point for north-south traffic coming from the Internet.

**Components:**

* **2 Public Subnets** (shared route table): Hosts an **Application Load Balancer (ALB)**.
* **2 TGW Subnets** (shared route table): Connects to the TGW.

**Routing:** 

* Forwards all ingress traffic (0.0.0.0/0) to the **Inspection VPC** via the TGW.
* **ALB** forwards traffic to the **EC2s in VPC1** using **IP target mode**.


**2. Egress VPC**

* **Purpose:** Centralized NAT and Internet egress point for all private VPCs.

**Components:**

* **2 Public Subnets:** Each with a **dedicated NAT Gateway**.
* **2 TGW Subnets:** Each with a **dedicated route table**.

**Routing:** 

* Accepts traffic from the Inspection VPC and routes it to the Internet via the NAT Gateways.

**3. Application VPC 1 (VPC1)**

* **Purpose:** Hosts application EC2 instances that serve front-end or back-end workloads.

**Components:**

* **2 Private Subnets** with a common route table: Hosts EC2 instances that receive traffic from ALB.
* **2 TGW Subnets** with a common route table: Connects to the TGW.

**Routing**

* All outbound traffic (0.0.0.0/0) goes through the **Inspection VPC**.

**4. Application VPC 2 (VPC2)**

* **Purpose:** Additional application tier or service zone, such as databases, APIs, or batch systems.

* Configuration mirrors VPC1, with its own private and TGW subnets.

**Routing**

**Similar **0.0.0.0/0 **route to Inspection VPC.**

**5. Inspection VPC**

* **Purpose:** Centralized inspection point for all traffic (east-west and north-south).

**Components:**

**2 TGW Subnets**: Each with **dedicated route tables**.

2 **Firewall Subnets**: Hosts **Network Firewall endpoints **with a **shared route table**.

**Routing**

* Forwards **0.0.0.0/0** to **Egress VPC** for **Internet-outbound traffic**.

* Forwards **CIDR blocks of each VPC **to the appropriate VPC via TGW.


# Transit Gateway Route Tables Configuration

To enable centralized traffic inspection through the **Inspection VPC**, each VPC attachment to the T**ransit Gateway (TGW)** is associated with specific **TGW route tables**. These route tables control how traffic is forwarded between VPCs and ensure that **all inter-VPC and Internet-bound traffic passes through the Network Firewall**.

Here’s how each route table is configured:

📥 **Ingress VPC Route Table**
The **Ingress VPC** is responsible for handling incoming Internet traffic via an Application Load Balancer (ALB). Its TGW attachment is associated with a **TGW route table **that has a **default route (0.0.0.0/0)** pointing to the **Inspection VPC**. This ensures that any inbound traffic first gets inspected by the Network Firewall before reaching the application workloads in VPC1.

📤 **Egress VPC Route Table**
The **Egress VPC** acts as the centralized NAT and Internet egress point for the entire environment. **It uses dedicated TGW route table**. This route table has a default route (**0.0.0.0/0**) pointing to the **Inspection VPC**, ensuring that all response traffic from internet gets inspected before reaching the source servers in AWS.

🏗️ **VPC1 & VPC2 Route Tables**
Both **Application VPCs** (VPC1 and VPC2) also use dedicated TGW route tables each, with their TGW attachments configured to forward all traffic destined for the Internet or any destination (0.0.0.0/0) to the **Inspection VPC**. This forces all outbound (north-south) and inter-VPC (east-west) traffic to pass through the Network Firewall.

🔎 **Inspection VPC Route Table**
The **Inspection VPC** plays a central role and has its TGW attachment associated with its own **dedicated route table**. This route table has:

* A **default route (0.0.0.0/0)** pointing to the **Egress VPC**, allowing Internet-outbound traffic to continue its journey through the NAT gateway **after inspection**.

* Additional routes for **each spoke VPC CIDR (e.g., VPC1 and VPC2)**, ensuring that east-west traffic destined for other VPCs is forwarded correctly **after inspection**.

This route configuration effectively forces **all traffic through the firewall**—no matter if it's coming from the Internet, destined for it, or moving between application VPCs.

# 🔐 Traffic Flow Scenarios

🔽 **North-South Inbound**

1. External user hits the **ALB in Ingress VPC**.
2. ALB forwards traffic to the private IP of EC2 in VPC1.
3. Traffic flows:
* Internet → Ingress VPC (ALB) → TGW → Inspection VPC (Firewall) → TGW → VPC1 (EC2)

🔼 **North-South Outbound**

1. EC2 instance in VPC1 wants to access the Internet.
2. Traffic path:
* VPC1 → TGW → Inspection VPC (Firewall) → TGW → Egress VPC → NAT Gateway → Internet

🔁 **East-West Traffic (VPC1 ↔ VPC2)**

1. EC2 in VPC1 initiates connection to EC2 in VPC2.
2. Traffic path:
* VPC1 → TGW → Inspection VPC (Firewall) → TGW → VPC2

This forces **inspection on lateral movement**, a key requirement for zero trust and microsegmentation architectures.

# 📦 Benefits of this Centralized Model

* ✅ **Centralized Security Control**: All traffic (N-S and E-W) passes through a single inspection layer.
* ✅ **Reduced Operational Overhead**: Avoid deploying firewall appliances in each VPC.
* ✅ **Scalability**: Easily add more VPCs by attaching them to the TGW and configuring route tables.
* ✅ **Granular Control**: Use AWS Network Firewall rules and Suricata-compatible rule groups for deep inspection.
* ✅ **Simplified Troubleshooting**: Central point for logging, alerting, and anomaly detection.

# 🧩 Final Thoughts
This centralized deployment model provides a clean, scalable way to enforce traffic inspection across a multi-VPC AWS environment. By centralizing the firewall in the Inspection VPC and using TGW route tables wisely, enterprises can meet security and compliance requirements without complex mesh-style connectivity or per-VPC inspection appliances.