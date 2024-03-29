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
