# VPC Endpoints

**Project Link:** https://learn.nextwork.org/projects/aws-networks-endpoints  
**Author:** Shane Brown  

---

## Overview

This project focuses on using VPC endpoints to securely connect resources inside an Amazon Virtual Private Cloud (VPC) to Amazon S3 without routing traffic over the public internet. The goal is to understand how private service access works in AWS and how routing, bucket policies, and endpoint policies enforce secure connectivity.

This project builds on earlier VPC and S3 access concepts and introduces private, endpoint-based communication.

---

## What I built

I configured a private access path from an EC2 instance to Amazon S3 using a VPC endpoint. This included:

- Creating a VPC and launching an EC2 instance  
- Creating and populating an Amazon S3 bucket  
- Accessing S3 from EC2 using the AWS CLI  
- Creating an S3 Gateway VPC Endpoint  
- Updating route tables to use the endpoint  
- Applying S3 bucket policies to restrict access to the endpoint  
- Testing and validating private connectivity  

This setup demonstrates how AWS services can be accessed privately from within a VPC.

---

## Key concepts learned

- What VPC endpoints are and why they are used  
- The difference between public internet access and private endpoint access  
- How S3 Gateway Endpoints work  
- How route tables control service traffic flow  
- How bucket policies restrict access using `aws:sourceVpce`  
- How endpoint policies add an additional security layer  

---

## Accessing S3 privately

Before configuring the VPC endpoint, my EC2 instance accessed S3 over the public internet using valid AWS credentials. After creating the S3 Gateway Endpoint and updating the route table, all S3 traffic from the VPC flowed through the private AWS network.

By applying a bucket policy that only allows requests from the VPC endpoint, I confirmed that public access to the bucket was fully blocked and that only endpoint-based access was permitted.

---

## Security and policies

This project demonstrated how multiple controls work together to secure service access:

- **Route tables** direct S3 traffic to the VPC endpoint  
- **Bucket policies** restrict access to requests from the endpoint  
- **Endpoint policies** control what actions are allowed through the endpoint  

Changing the endpoint policy to deny access immediately blocked S3 access, confirming that the endpoint policy was actively enforcing restrictions.

---

## Why this project matters

Private access to AWS services is a critical security best practice. VPC endpoints reduce exposure to the public internet, improve security posture, and provide more predictable traffic flow.

This project shows how networking, routing, and policy controls combine to enforce private, secure access to AWS services.

---

## Documentation

📄 **Full project documentation:**  
[documentation.md](./documentation.md)

This file includes setup steps, CLI commands, policy examples, routing changes, and validation results from completing the project.

---

## Credits

Built as part of the **NextWork** AWS networking learning series.
