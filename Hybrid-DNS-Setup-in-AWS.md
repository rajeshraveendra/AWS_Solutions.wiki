
Author: rajeshraveendra@gmail.com <br>
Date: 29-03-2024 <br>
Version: 1.0 <br>
<br>


## Use Case
<p>The master DNS server (mydomain.corp) is in the customer datacentre. Its subdomain (non-prod.mydomain.corp) is configured as a private hosted zone in AWS.</p>
<p>The web server in datacentre must reach the app server in AWS and app server in AWS should fetch the data from database which is in datacentre. The application has inter-communication configured with FQDN of resources.</p>

![image](https://github.com/rajeshraveendra/AWS_Solutions/assets/144806783/f4b5e6a7-6d7f-4b48-b495-652e368ad220)

## DNS Details
<table>
  <tr>
    <th>Domain Name</th>
    <th>Located at</th>
    <th>DNS Server</th>
  </tr>
  <tr>
    <td>mydomain.corp</td>
    <td>Datacentre</td>
    <td>192.168.11.240</td>
  </tr>
  <tr>
    <td>non-prod.mydomain.corp</td>
    <td>AWS</td>
    <td>Route 53 Private HZ</td>
  </tr>
</table>

## Server Details

<table>
  <tr>
    <th>Purpose</th>
    <th>Server Name</th>
    <th>IP Address</th>
    <th>Located at</th>
  </tr>
  <tr>
    <td>VPN Server – Open Swan</td>
    <td>vpn.mydomain.corp</td>
    <td>192.168.1.179</td>
    <td>DC – Public Network</td>
  </tr>
  <tr>
    <td>Web Server</td>
    <td>web.mydomain.corp</td>
    <td>192.168.11.100</td>
    <td>DC – Private Network</td>
  </tr>
  <tr>
    <td>Database Server</td>
    <td>db.mydomain.corp</td>
    <td>192.168.11.150</td>
    <td>DC – Private Network</td>
  </tr>
  <tr>
    <td>DNS Server</td>
    <td>dns.mydomain.corp</td>
    <td>192.168.11.240</td>
    <td>DC – Private Network</td>
  </tr>
  <tr>
    <td>App Server</td>
    <td>app.non-prod.mydomain.corp</td>
    <td>10.16.11.20</td>
    <td>AWS – Private Subnet</td>
  </tr>
</table>

## Architecture Diagram

![image](https://github.com/rajeshraveendra/AWS_Solutions/assets/144806783/877a03b9-95e2-481f-9d03-61e647780bb6)

## Task Lists
<p><ol>
<li> Setup a VPN Connection between On-premises and AWS. </li>
<li> Configure a DNS Server in private network of On-premises with domain mydomain.corp </li>
<li> Create a Route 53 private hosted zone for non-prod.mydomain.corp in AWS. And add a record for app server. </li>
<li> Create Route 53 Inbound, Outbound resolvers and forward rules in AWS. </li>
<li> Modify the on-premises DNS server for sub domain zone and forwarding the traffic to Inbound resolver IPs. </li>
</ol></p>

## Task 1: VPN Setup
<p><ol>
<li> Spin up a VM with static public IP (EIP in case the system in AWS) </li>
<li> Disable source & destination check of the VM </li>
<li> Attach a Security group (Firewall rules) with it with below rules in it. </li>
<p>Inbound Rule: Allow Port 22 TCP from 0.0.0.0/0 <br>
   Inbound Rule: Allow Port 53 UDP from 192.168.0.0/16</p>
<li> Go to AWS account, setup VPC, Create TGW and attach VPC to TGW. </li>
<li> Create VPN Connection </li>
<p>Go to VPC --> Site to Site VPN Connections --> Create VPN Connection </p>
<p>Name: Rajesh_R_S2S_VPN <br>
Target Gateway Type: Transit Gateway <br>
Transit Gateway ID: Select the right TGW ID <br>
Customer Gateway: New <br>
IP Address: Public IP of OpenSwan server in Datacentre <br>
Certificate ARN: Leave it as it is <br>
BGP ASN: 65001 <br>
Routing Options: Static <br>
Tunnel Inside IP version: IP4 <br>
Local IP4 Network CIDR: On-prem Private CIDR [192.168.0.0/16] <br>
Remote IP4 Network CIDR: AWS side CIDR [10.16.0.0/16] <br>
Outside IP Address type: PublicIpv4 </p>

<p>Leave tunnel options as it is and create VPN connection.</p>
<li> Once the VPN created go to TGW Route table and add static route to On-prem network through VPN attachment. </li>
<li> Come back to Site to Site VPN connections, select the VPN connection and Download configuration [Select vendor as OpenSwan and Download] </li>
<li> Go to On-prem Openswan server, login to it and install the Openswan Package. Follow <a href="https://github.com/rajeshraveendra/AWS_Solutions/wiki/Hybrid-DNS-Setup-in-AWS#openswan-installation-in-amazon-linux-2023">OpenSwan Installation in Amazon Linux 2023</a> procedure to install the package.</li>
<li> Follow the procedure in downloaded configuration file to complete the setup. </li>
<p>Make a note of these changes in the tunnel configuration.</p>

<p>
conn Tunnel1 <br>
        &nbsp;&nbsp;&nbsp;&nbsp; authby=secret <br>
        &nbsp;&nbsp;&nbsp;&nbsp; auto=start <br>
        &nbsp;&nbsp;&nbsp;&nbsp; left=%defaultroute <br>
        &nbsp;&nbsp;&nbsp;&nbsp; leftid=65.2.105.139 <br>
        &nbsp;&nbsp;&nbsp;&nbsp; right=34.201.190.163 <br>
        &nbsp;&nbsp;&nbsp;&nbsp; type=tunnel <br>
        &nbsp;&nbsp;&nbsp;&nbsp; ikelifetime=8h <br>
        &nbsp;&nbsp;&nbsp;&nbsp; keylife=1h <br>
        &nbsp;&nbsp;&nbsp;&nbsp; phase2alg=<strong>aes_gcm</strong> <br>
        &nbsp;&nbsp;&nbsp;&nbsp; ike=<strong>aes256-sha1</strong> <br>
        &nbsp;&nbsp;&nbsp;&nbsp; <strong>#auth=esp</strong> <br>
        &nbsp;&nbsp;&nbsp;&nbsp; keyingtries=%forever <br>
        &nbsp;&nbsp;&nbsp;&nbsp; keyexchange=ike <br>
        &nbsp;&nbsp;&nbsp;&nbsp; leftsubnet=<strong>192.168.0.0/16</strong> <br>
        &nbsp;&nbsp;&nbsp;&nbsp; rightsubnet=<strong>10.16.0.0/16</strong> <br>
        &nbsp;&nbsp;&nbsp;&nbsp; dpddelay=10 <br>
        &nbsp;&nbsp;&nbsp;&nbsp; dpdtimeout=30 <br>
        &nbsp;&nbsp;&nbsp;&nbsp; dpdaction=restart_by_peer </p>

<li> Proceed with further configuration as per the downloaded configuration file. </li>
<li> Restart ipsec service </li>
# service ipsec restart
<li> Enable ipsec service </li>
# chkconfig ipsec on
<li> Go to on-premises network configuration and add a route to private network to route the traffic to AWS network through the openswan instance. </li>
<li> Now the tunnel 1 will come up. </li>
</ol></p> </p>

## Task 2: DNS Server Setup
<p><ol>
<li> Spin up a VM in the private network within the Datacentre. </li>
<li> Allow following firewall rules </li>
Inbound:  Allow Port 53 UDP from 192.168.0.0/16 <br>
Inbound: Allow Port 53 UDP from 10.16.0.0/16
<li> Login to server as root and install the named packages. </li>
# yum install bind bind-utils -y
<li> Create /var/named/mydomain.zone file. Refer the page <a href="https://raw.githubusercontent.com/rajeshraveendra/AWS_Solutions/Linux-DNS-Configuration/var_named_mydomain.zone-Normal.txt">/var/named/mydomain.zone</a> for the configuration. </li>
<li> Create /var/named/reverse.zone file. Refer the page <a href="https://raw.githubusercontent.com/rajeshraveendra/AWS_Solutions/Linux-DNS-Configuration/var_named_reverse.zone.txt">/var/named/reverse.zone</a> for the configuration. </li>
<li> Create /etc/named.conf file. Refer the page <a href="https://raw.githubusercontent.com/rajeshraveendra/AWS_Solutions/d82d828c013e62fdd9661ceaf99c110c0fc3e0bc/etc_named.conf-Normal.txt">/etc/named.conf </a> for the configuration. </li>
<li> Restart and enable the service. </li>
# service named restart <br>
# chkconfig named on
<li> n the web & db servers, add the DNS server details to /etc/sysconfig/network-scripts/ifcfg-eth0 </li>
DNS1=192.168.11.240
<li> Reboot the web & db servers. </li>
<li> If the setup is in AWS, If the above steps for configuring the DNS client servers did not work, create a DHCP host set with name server as 192.168.11.240 (The DNS server IP) and domain name as mydomain.corp and attach to the VPC. Restart the servers in VPC to get that effected. </li>
</ol></p>

## Task 3: Route 53 Private Hosted Zone Setup
<p>
<ol>
<li> Go to AWS account, region where the VPC configuration exists. </li>
<li> Create a stack by CloudFormation for The private hosted zone to create. Refer <a href="https://raw.githubusercontent.com/rajeshraveendra/AWS_Solutions/Linux-DNS-Configuration/Route53PrivateHostZone.yml">AWS Route 53 Private Hosted Zone Template</a> for CFT Template. </li> <br>
The parameters used are: <br>

* HostedZoneName: Domain Name of sub domain [non-prod.mydomain.corp]
* RevCIDRReverseZone1: CIDR in reverse order[ example for CIDR 10.16.0.0/16 the input should be given as 0.16.10]
* VPCID: ID of VPC where the hosted zone to be associated with.<br>

![image](https://github.com/rajeshraveendra/AWS_Solutions/assets/144806783/44956aad-dac6-43bb-b434-ecfc26447cc4)

![image](https://github.com/rajeshraveendra/AWS_Solutions/assets/144806783/3d3910ed-9829-4d58-9e7f-e9e709cc6a2d)

![image](https://github.com/rajeshraveendra/AWS_Solutions/assets/144806783/a67ad4b7-5930-4fb8-91c0-cb4178a6f731)

![image](https://github.com/rajeshraveendra/AWS_Solutions/assets/144806783/579af972-2aa2-48b4-bd01-b4f9f76a5657)

<li> Go to hosted zone “non-prod.mydomain.corp” and add below A record for app server in AWS environment. </li><br>

![image](https://github.com/rajeshraveendra/AWS_Solutions/assets/144806783/d0efe42c-7890-44e8-8943-237709247a2e)
<br>
<li> Login to App server and check whether it is resolving the FQDN. </li><br>

![image](https://github.com/rajeshraveendra/AWS_Solutions/assets/144806783/58c343cd-7331-462b-b420-16ede66b1782)

</ol>
</p>

## Task4: Rout 53 Inbound Outboud Resolvers Setup

<p>
<ol>
<li> Go to AWS account, region where the VPC configuration exists. </li>
<li> A Security Group with following rules for the endpoints will be created as part of below mentioned CF Stack. </li>
Security Group Name: Route53_Inbound_Outbound_Resolver_SG <br>
Rules:<br>
Inbound: Allow Port 53 UDP from 192.168.0.0/16 [On-prem network]
<li> Create a stack by CloudFormation for the inbound and Outbound Resolver Endpoints. Refer <a href="https://raw.githubusercontent.com/rajeshraveendra/AWS_Solutions/Linux-DNS-Configuration/DNS%20Resolvers.yml">AWS Route 53 Inbound Outbound Resolvers Template</a> for CFT. </li>

Requirements are:<br>
* Two private subnets in separate AZ (in same AZ also work).
* Minimum 2 IPs per subnet selected.<br>

The parameters used are:
* pDomainName: mydomain.corp [external/on-prem domain name]
* pDomainservers: 192.168.11.240, 8.8.8.8 [external/on-prem domain IP address]
* pR53ResolverSecurityGroup: Route53_Inbound_Outbound_Resolver_SG [Select the Security Group created for Inbound Outbound endpoints.]
* pSharingResoverRule: false [Select true only if you need to share the forwarder rule with another account.]
* pDestinationAccountOwner: xxxxxxxxxx [Mandatory, if the value of parameter pSharingResolverRule is true]
* pVPCID: <VPC ID where the endpoints to be created>
* pSubnet1Name: <ID of first subnet where the first interface created. Better to select the subnet from one availability zone>
* pSubnet2Name: <ID of second subnet where the second interface created. Better to select the subnet from another availability zone than the one selected for pSubnet1Name>
* pVPCName: <VPC name where the Outbound rule to be associated with>

<li> Once the stack is created, login to app server in AWS and check whether the on-prem dns can be resolved. </li>

![image](https://github.com/rajeshraveendra/AWS_Solutions/assets/144806783/e0c7984e-d2fa-415e-beac-b5e5ce30427c)

</ol>
</p>

## Task 5: Subdomain setup in On-premises DNS Server

<p>
<ol>
<li> Get the IP addresses of Inbound Resolver Endpoints from the AWS console. </li>

![image](https://github.com/rajeshraveendra/AWS_Solutions/assets/144806783/cba632cb-6598-4341-aba7-1afe79c8c827)

<li> Edit the file /etc/named.conf in the on-prem dns server and add the forwarder zone in it. Refer the file <a href="https://raw.githubusercontent.com/rajeshraveendra/AWS_Solutions/Linux-DNS-Configuration/etc_named.conf.txt"> /etc/named.conf </a> for the configuration of forwarding in DNS. </li>
<strong>In case of a subdomain:</strong><br>

![image](https://github.com/rajeshraveendra/AWS_Solutions/assets/144806783/122e1570-3d3d-433f-8152-5c3ecc84214f)

* If the forwarded zone is a subdomain of existing domain, then add the below entry in zone file of parent dans. In this case it is /var/named/mydomain.zone. Refer file <a href="https://raw.githubusercontent.com/rajeshraveendra/AWS_Solutions/Linux-DNS-Configuration/var_named_mydomain.zone.txt">/var/named/mydomain.zone</a> for sub domain configuration.

![image](https://github.com/rajeshraveendra/AWS_Solutions/assets/144806783/bf190c81-7419-43fd-91df-f2d782fc7576)

* If the DNS name in AWS private zone is an entirely different DNS name from the on-prem domain, this this step can be ignored.<br>

<strong>In case of a different domain name:</strong><br>

![image](https://github.com/rajeshraveendra/AWS_Solutions/assets/144806783/f07a4391-ab08-4d7a-83b1-b34f70c6322f)

<li> Restart the DNS service in the server. </li>
# service named restart

<li> Check whether the DNS server can resolve the AWS domain name. </li>

![image](https://github.com/rajeshraveendra/AWS_Solutions/assets/144806783/524279d7-9a5f-4b27-8d94-cbb7ad325182)

</ol>
</p>






## APPENDIX

### OpenSwan Installation in Amazon Linux 2023

* Login to Openswan server as root
* Create a repo file with below content.
<p><strong> # vim /etc/yum.repos.d/fedora.repo </strong>

[fedora] <br>
name=Fedora 36 - $basearch <br>
#baseurl=http://download.example/pub/fedora/linux/releases/36/Everything/$basearch/os/ <br>
metalink=https://mirrors.fedoraproject.org/metalink?repo=fedora-36&arch=$basearch <br>
enabled=0 <br>
countme=1 <br>
metadata_expire=7d <br>
repo_gpgcheck=0 <br>
type=rpm <br>
gpgcheck=1 <br>
gpgkey=https://getfedora.org/static/fedora.gpg <br>
skip_if_unavailable=False <br>

* Install the package using below command
<p><strong># yum install libreswan -y </strong></p>
</p>
