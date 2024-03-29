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
    <td>non-prod.mydomain.com</td>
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

1. Setup a VPN Connection between On-premises and AWS
2. Configure a DNS Server in private network of On-premises with domain mydomain.corp
3. Create a Route 53 private hosted zone for non-prod.mydomain.corp in AWS. And add a record for app server.
4. Create Route 53 Inbound, Outbound resolvers and forward rules in AWS
5. Modify the on-premises DNS server for sub domain zone and forwarding the traffic to Inbound resolver IPs.

