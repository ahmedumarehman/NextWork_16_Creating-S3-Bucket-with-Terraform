<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Create S3 Buckets with Terraform

**Project Link:** [View Project](https://nextwork.ai/projects/10d3e52a-a2ad-597e-9e1c-33526bde77ba)

**Author:** Ahmed Umar Rehman

---

## Overview of the project

I built an S3 bucket using Terraform configuration code over 57 minutes of hands-on work. I downloaded the Terraform binary, set up a permanent system directory, configured my AWS CLI credentials, and verified the newly provisioned infrastructure in the ap-south-1 region.

## Tech stack

- IAM: reviewed 3 pages to check my user settings and permissions.
- PowerShell: ran commands to configure environment paths, initialize the workspace, and test authentication.
- Terraform: used version 1.17.3 to define infrastructure declaratively in a main.tf file and initialize the workspace.
- AWS CLI: used commands to configure credentials and verify caller identity and bucket existence.

## Highlights

- Ran 21 prompts to an AI assistant for troubleshooting and configuration code.
- Edited the main.tf configuration file with region ap-south-1 and bucket name nextwork-terraform-ahmed-20\[PHONE\]1.
- Ran aws configure and aws sts get-caller-identity to authenticate credentials and verify my user details.
- Ran terraform init which installed hashicorp/aws v6.75.0 and created a lock file.
- Ran aws s3api head-bucket which returned a 403 Forbidden response confirming the bucket deployment.

## Steps I took

- Step 1: Opened the official Terraform installation page and downloaded version 1.17.3 for Windows amd64.
- Step 2: Asked an AI assistant for troubleshooting help when the downloaded executable closed immediately upon opening.
- Step 3: Created a new directory named C:\\terraform and copied the terraform executable into it.
- Step 4: Tested the command line tool and ran where.exe terraform to check which executable paths the system detected.
- Step 5: Opened the IAM dashboard and viewed the list of users, then clicked on the admin user profile to check its details.
- Step 6: Asked an AI assistant for the main.tf configuration code containing the provider and S3 bucket resources, and tailored the region and bucket name.
- Step 7: Ran the terraform init command in the project directory which installed the AWS provider and created a lock file.
- Step 8: Ran the aws configure command in PowerShell to input my access keys, region, and output format.
- Step 9: Ran the aws sts get-caller-identity command which failed with an InvalidClientTokenId error, then re-ran aws configure with the correct credentials and successfully verified my caller identity.
- Step 10: Copied and ran the aws s3api head-bucket command specifying the unique bucket name and region, receiving a 403 Forbidden response indicating the bucket existed.

## The hardest problem I solved

When I tested my credentials, AWS returned an InvalidClientTokenId error indicating that the security token was invalid. I found it by running the aws sts get-caller-identity command, which failed due to mismatched access keys. I fixed it by re-running the aws configure command and providing the correct credentials from my credentials file, which resolved the authentication failure and successfully returned my user details.
