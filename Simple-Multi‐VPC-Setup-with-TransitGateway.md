# Objective
To implement and test a **Multi-VPC Hub and Spoke architecture** on AWS using **Transit Gateway (TGW)** as the centralized routing hub for four VPCs (VPC1 to VPC4). Each VPC will contain structured subnets and route configurations enabling inter-VPC communication via the TGW.

## CloudFormation Template
[multi-vpc-Basic-setup.yml](https://raw.githubusercontent.com/rajeshraveendra/AWS_Solutions/refs/heads/Multi-VPC-Basic-Setup-Ref1/multi-vpc-Basic-setup.yml)

# Architecture Diagram
<img width="3256" height="400" alt="image" src="https://github.com/user-attachments/assets/2f5993c5-b729-4d28-a130-32537a709462" />

# Components
* VPCs	            4
* Subnets per VPC	    6
* Route Tables	    6 per VPC (24 total)
* Transit Gateway	    1
* TGW Attachments	    4
* Internet Gateways   4
* Bastion Host        1

# VPC and Subnet Configuration
Each VPC has:
* A unique /24 CIDR block
* 2x TGW Subnets (/28) – for TGW attachments in different AZs
* 2x Private Subnets (/27)
* 2x Public Subnets (/27)
* An Internet Gateway (IGW)
* Dedicated Route Tables per subnet category

# VPC Details
Note: The CIDR blocks for the VPCs can be customized as per your requirements. The VPC CIDRs provided in this document are intended for reference purposes only.

<img width="440" height="273" alt="image" src="https://github.com/user-attachments/assets/633d09fa-ebc7-42f4-9733-08be286ab046" />
<img width="438" height="272" alt="image" src="https://github.com/user-attachments/assets/952b46b2-9c77-4797-bbf7-f6fabe08ed32" />
<img width="437" height="271" alt="image" src="https://github.com/user-attachments/assets/b42998d6-f21e-4bb8-807c-f06c97125960" />
<img width="437" height="272" alt="image" src="https://github.com/user-attachments/assets/e84ed16c-bc96-4583-a090-dc20024eece5" />

# Transit Gateway Details
<img width="329" height="258" alt="image" src="https://github.com/user-attachments/assets/78228d1b-a915-42c3-bc18-bd22bdd3a4c6" />


