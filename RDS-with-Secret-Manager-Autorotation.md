## Resources
* RDS
* Secret Manager- Secret
* Lambda for Secret rotation
* VPC Endpoint to connect the Secret Manager

## CloudFormation Templates
* [VPC Setup - Basic VPC](https://raw.githubusercontent.com/rajeshraveendra/AWS_Solutions/refs/heads/RDS-with-SecretManager/Simple-vpc-setup.yml)
* [RDS & Secret Setup](https://raw.githubusercontent.com/rajeshraveendra/AWS_Solutions/refs/heads/RDS-with-SecretManager/RDS-with-SecretManager-Secrets.yml)

## Architecture Diagram
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/de2c4e51-b2dc-46ea-a7ca-2406c9ce23aa" />

## Lambda Source Code
Download the code from [here](https://github.com/rajeshraveendra/AWS_Solutions/raw/refs/heads/RDS-with-SecretManager/lambda_function.zip). Create a bucket or use an existing one in the local region of your account and upload the lambda code to it.
Include below section in the CFT to create the lambda from this source code. (Note: Replace the "S3Bucket" name and "S3Key" name accordingly.

<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/1f293375-14a3-4238-80e9-74381b9ddbab" />
