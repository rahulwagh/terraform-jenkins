# terraform-jenkins

Terraform that builds a Jenkins server on AWS: a VPC, security groups, an EC2 instance with Jenkins installed by user data, an Application Load Balancer with an ACM certificate, and a Route 53 record. It is phase 1 of my DevOps project; phase 2, the pipeline that Jenkins runs, is in [rahulwagh/devops-project-1](https://github.com/rahulwagh/devops-project-1).

- **Step-by-step write-up:** https://jhooq.com/devops-project-terraform-jenkins-aws-flask-rest-api/
- **Video:** https://youtu.be/otQqd7GRVK0

## Layout

`main.tf` wires these modules: `networking`, `security-groups`, `jenkins`, `load-balancer-target-group`, `load-balancer`, `hosted-zone`, `certificate-manager`. The script that installs Jenkins is `jenkins-runner-script/jenkins-installer.sh`. The remote state backend is in `remote_backend_s3.tf` and the inputs are in `terraform.tfvars`.

## Run it

```bash
git clone https://github.com/rahulwagh/terraform-jenkins && cd terraform-jenkins
terraform init
terraform plan
terraform apply
```

Change the S3 backend bucket, the domain and the key pair to your own first; the write-up lists every value. This creates billable AWS resources, so run `terraform destroy` when you are done.

## Free tools for the networking part

- [VPC Subnet Planner](https://jhooq.com/tools/vpc-subnet-planner/) - plan the VPC range and the subnets per zone, check them against the ranges you already use, export Terraform.
- [CIDR Calculator](https://jhooq.com/tools/cidr-calculator/) - usable hosts per cloud, IP range to CIDR, overlap, merge and split.
- All my Terraform tutorials: https://jhooq.com/terraform-index/

Built by [Rahul Wagh](https://jhooq.com/about/) - [YouTube](https://www.youtube.com/@RahulWagh).
