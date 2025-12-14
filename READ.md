# Terraform AWS EC2 Module

This module creates an EC2 instance.

## Usage
```hcl
module "ec2" {
  source = "github.com/your-username/terraform-aws-ec2"

  ami_id        = "ami-0ebf411a80b6b22cb"
  instance_type = "t3.micro"
  instance_name = "demo"
}
