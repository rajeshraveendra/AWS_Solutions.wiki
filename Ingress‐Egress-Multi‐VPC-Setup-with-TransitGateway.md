
This architecture implements a scalable and secure multi-VPC design with centralized ingress and egress controls using **Transit Gateway (TGW)**. The design consists of 4 VPCs: **Ingress VPC**, **Egress VPC**, **VPC1**, and **VPC2**, each with specific roles and route table configurations. 

## CloudFormation Template

[Multi-VPC-Ingress-Egress-Setup-Ref2](https://raw.githubusercontent.com/rajeshraveendra/AWS_Solutions/refs/heads/Multi-VPC-Ingress-Egress-Setup-Ref2/Multi-VPC-Ingress-Egress-Setup.yml)

# Architecture Diagram

<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/81babad4-6ed8-4f0e-8f85-c04d820ea2f2" />


**1. Ingress VPC**

* Purpose: Acts as the entry point for external HTTP/HTTPS traffic.

**Subnets**

* 2 **public subnets** associated with **Route Table RT1**
* 2 **TGW subnets** associated with **Route Table RT2**

**Resources:**

* An **Application Load Balancer (ALB)** deployed in the public subnets

**Routing:**

* Public subnets route to IGW (internet)
* TGW subnets route to TGW to forward traffic to other VPCs (e.g., VPC1)

**Role:** External clients access ALB, which forwards traffic to private webservers in VPC1.


**2. Egress VPC**

* Purpose: Centralized outbound internet access for VPC1 and VPC2

**Subnets**

* 2 **public subnets** with **Route Table RT3**
* 2 **TGW subnets**, each **with dedicated Route Tables RT4 & RT5**

**Resources**

* One **NAT Gateway** in each public subnet for high availability

**Routing**

* TGW subnets route internet-bound traffic to NAT Gateways via public subnets
* Private VPCs route all internet-bound traffic to TGW, which forwards to the Egress VPC


**3. VPC1 (Application VPC)**

* Purpose: Hosts internal web servers (application layer)

**Subnets**

* 2 **private subnets** with **Route Table RT7**
* 2 **TGW subnets** with **Route Table RT6**

**Resources**

Web servers in private subnets (registered as **targets of the ALB** in Ingress VPC)

**Routing**

* Private subnets forward internet traffic to TGW
* TGW forwards to Egress VPC for NAT access
* Inbound traffic from ALB (Ingress VPC) enters through TGW



**4. VPC2 (Spoke VPC/Another Application VPC - _not used in this architecture_)**

* Purpose: Supports additional workloads (e.g., database, internal services)

**Subnets**

* 2 **private subnets** with **Route Table RT9**
* 2 **TGW subnets** with **Route Table RT8**

**Routing**

* Similar to VPC1 — uses TGW for both internal communication (Between VPC1 & VPC2) and outbound internet via Egress VPC


# Centralized Flow Summary

* **Ingress VPC** handles incoming internet traffic and **forwards to VPC1 and VPC2** via TGW.
* **Web servers** in **VPC1** respond to requests and access the internet _(for patching, package download, or connect with any external service through internet)_ via TGW → **Egress VPC** → NAT Gateways.
* **VPC2** can use the same TGW and Egress path for internet-bound traffic or internal communications.