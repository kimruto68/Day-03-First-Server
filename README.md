### Day 3: Provisioning a Web Server
**Objective:** Deploy an EC2 instance with a Security Group and User Data script.

**Key Commands used:**
- `terraform init`: Downloaded the AWS Provider.
- `terraform plan`: Verified the creation of 2 resources (Instance + SG).
- `terraform apply`: Provisioned the server in `us-east-1`.
- `terraform destroy`: Cleaned up resources to avoid costs.

**Infrastructure Summary:**
- **AMI:** Amazon Linux 2
- **Instance Type:** t2.micro
- **Port Open:** 80 (HTTP)
