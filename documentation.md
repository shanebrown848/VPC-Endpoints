<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# VPC Endpoints

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-endpoints)

**Author:** Shane Brown  
**Email:** shanebrown848@gmail.com

---

## VPC Endpoints

![Image](http://learn.nextwork.org/encouraged_yellow_silly_yeti/uploads/aws-networks-endpoints_09bcaa8a)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon VPC is a service that lets you create an isolated virtual network inside AWS where you control IP ranges, subnets, routing, and network security. It is useful because it gives you full control over how your resources communicate, allowing you to securely launch services like EC2, manage traffic flow, and connect privately to other AWS services such as S3 using tools like VPC endpoints, without exposing traffic to the public internet.

### How I used Amazon VPC in this project

In today’s project, I used Amazon VPC to create a private network for my AWS resources, launch an EC2 instance inside that network, and control how traffic flows between the instance and other services. I configured routing and a VPC endpoint so the EC2 instance could access an S3 bucket securely through a private AWS connection instead of the public internet, demonstrating how VPC enables isolation, traffic control, and secure service access.

### One thing I didn't expect in this project was...

One thing I didn’t expect in this project was how simply changing route tables and policies could completely control whether my EC2 instance could access S3. It was surprising to see that even with valid credentials, access would fail unless traffic was explicitly routed through the VPC endpoint, which really highlighted how powerful and precise VPC networking and policy controls are.

### This project took me...

This project took me about 1 hour, probably would have taken me longer but I still had my resources from the projects before this one.

---

## In the first part of my project...

### Step 1 - Architecture set up

In this step, I will create the core infrastructure needed for the project by setting up a new Amazon VPC, launching an EC2 instance inside that VPC, and creating an S3 bucket. I am doing this to establish a secure network environment and a compute resource that I can connect to using EC2 Instance Connect, so I can later test how the instance accesses S3. These resources form the foundation for learning how VPC networking works and how services inside a VPC interact with AWS services like S3.

### Step 2 - Connect to EC2 instance

In this step, you’re connecting to your EC2 instance and testing access to Amazon S3 without a VPC endpoint in place. This shows how, by default, traffic from your VPC to S3 goes out over the public internet, which sets the baseline before you improve security with a VPC endpoint in the next steps.

### Step 3 - Set up access keys

In this step, I will create and configure AWS access keys for my EC2 instance because the instance needs credentials to authenticate with AWS and securely access services like Amazon S3 using the AWS CLI.

### Step 4 - Interact with S3 bucket

In this step, I will connect to my EC2 instance and configure AWS credentials so it can access Amazon S3, because EC2 instances do not have permission to interact with AWS services by default. By setting up access keys and testing access with the AWS CLI, I can verify that my instance can communicate with S3 and understand how services inside a VPC access resources outside the VPC through the public internet.

---

## Architecture set up

I started my project by launching an Amazon VPC with a single public subnet and an EC2 instance inside that VPC. The EC2 instance was configured with Amazon Linux 2023, a t2.micro instance type, a public IPv4 address, and a security group that allows SSH access so I could connect using EC2 Instance Connect.

I also set up an Amazon S3 bucket in the same Region as my VPC, using a globally unique bucket name. After creating the bucket, I uploaded two files into it so the bucket contained objects that I could later access and manage from my EC2 instance using the AWS CLI.

![Image](http://learn.nextwork.org/encouraged_yellow_silly_yeti/uploads/aws-networks-endpoints_4334d777)

---

## Access keys

### Credentials

To set up my EC2 instance to interact with my AWS environment, I configured four things:

Access Key ID – identifies the IAM user making AWS CLI requests

Secret Access Key – authenticates and signs those requests securely

Default AWS Region – tells the CLI which regional services to interact with

Default output format – defines how CLI responses are displayed (JSON by default)

Together, these settings allow the EC2 instance to securely run AWS CLI commands and access services like Amazon S3.

Access keys are AWS credentials made up of an access key ID and a secret access key that allow applications, scripts, or EC2 instances to authenticate with AWS and interact with AWS services through the AWS CLI or APIs.
They act like a username and password for programmatic access, enabling resources to perform actions such as listing S3 buckets, uploading files, or managing AWS resources based on the permissions assigned to the IAM user or role they belong to.

Secret access keys are the confidential part of an AWS credential that works together with an access key ID to authenticate requests to AWS services. They act like a password for programmatic access, allowing applications, scripts, or EC2 instances to securely interact with AWS resources through tools like the AWS CLI or SDKs.

### Best practice

Although I’m using access keys in this project, a best practice alternative is to use IAM roles attached to the EC2 instance, so the instance inherits permissions automatically without storing long-term credentials like access keys.

---

## Connecting to my S3 bucket

The first command I ran was aws s3 ls.
This command is used to list all Amazon S3 buckets that the EC2 instance has permission to access. It helps verify whether the instance can communicate with S3 and confirms whether valid AWS credentials are configured.

The terminal responded with a list of S3 buckets in my AWS account, including nextwork-vpc-project-shaneb. This indicated that the access keys I set up were valid and that my EC2 instance was successfully authenticated and authorized to access Amazon S3 using the AWS CLI.

![Image](http://learn.nextwork.org/encouraged_yellow_silly_yeti/uploads/aws-networks-endpoints_4334d778)

---

## Connecting to my S3 bucket

I also tested the command  aws s3 ls s3://nextwork-vpc-project-shaneb, which returned a list of the items inside my bucket that I just created.

![Image](http://learn.nextwork.org/encouraged_yellow_silly_yeti/uploads/aws-networks-endpoints_4334d779)

---

## Uploading objects to S3

To upload a new file to my bucket, I first ran the command sudo touch /tmp/nextwork.txt,This command creates a file named nextwork.txt file.

The second command I ran was aws s3 cp /tmp/nextwork.txt s3://nextwork-vpc-project-shaneb, This command will make a copy of the nextwork.txt file and move it into the bucket.

The third command I ran was  aws s3 ls s3://nextwork-vpc-project-shaneb, which validated that the command worked and included the files I created on the CLI.

![Image](http://learn.nextwork.org/encouraged_yellow_silly_yeti/uploads/aws-networks-endpoints_3e1e79a2)

---

## In the second part of my project...

### Step 5 - Set up a Gateway

In this step, I will create an S3 VPC endpoint for my VPC because it lets my EC2 instance communicate with Amazon S3 privately over the AWS network instead of routing traffic through the public internet.

### Step 6 - Bucket policies

In this step, I will update my S3 bucket policy to deny all access by default and explicitly allow only requests that come from my VPC endpoint, because this lets me confirm that my EC2 instance can still access S3 privately through the endpoint and is no longer using the public internet.

### Step 7 - Update route tables

In this step, I will test my VPC endpoint configuration by trying to access my S3 bucket from my EC2 instance, because this confirms that traffic between my VPC and S3 is using the private VPC endpoint instead of the public internet and verifies that my bucket policy is working correctly.

### Step 8 - Validate endpoint conection

In this step, I tested my VPC endpoint setup by running AWS CLI commands from my EC2 instance to access the S3 bucket again. Because my bucket policy only allows access through the VPC endpoint, a successful response confirmed that traffic was going through the endpoint and not the public internet. This also restricted my VPC’s access to S3 so that only private, endpoint-based traffic was allowed.

---

## Setting up a Gateway

I set up an S3 Gateway, which is a type of VPC endpoint that allows resources in my VPC to access Amazon S3 directly through the AWS network by adding a route in the VPC’s route table, so traffic to S3 does not go over the public internet.

### What are endpoints?

An endpoint is a private connection that allows resources inside a VPC to communicate directly with AWS services, like Amazon S3, without sending traffic over the public internet.

![Image](http://learn.nextwork.org/encouraged_yellow_silly_yeti/uploads/aws-networks-endpoints_09bcaa8a)

---

## Bucket policies

A bucket policy is an access control policy that defines who can access an S3 bucket and what actions they are allowed to perform.

In this step, I added a bucket policy that denies all S3 actions for everyone by default, unless the request comes from my specific VPC endpoint. The policy checks the aws:sourceVpce condition and only allows access when the request originates from that endpoint.

This means my S3 bucket is now completely locked down from the public internet, and the only way to access it is through the private VPC endpoint. This confirms that my EC2 instance is communicating with S3 securely over the AWS network instead of the internet.

My bucket policy denies all S3 actions to everyone by default and only allows access when requests come from my specific VPC endpoint. It uses a condition that checks the aws:sourceVpce value, ensuring that any traffic not originating from the endpoint is blocked.

This means my S3 bucket cannot be accessed from the public internet or other AWS resources, and only EC2 instances within my VPC using the endpoint can interact with the bucket. This confirms that all S3 access happens privately within the AWS network, improving security and reducing exposure to external threats.

![Image](http://learn.nextwork.org/encouraged_yellow_silly_yeti/uploads/aws-networks-endpoints_7316a13d)

---

## Bucket policies

Right after saving my bucket policy, my S3 bucket page showed “denied access” warnings because the policy explicitly blocks all S3 actions unless the request comes through my VPC endpoint.

When I access the bucket from the AWS Management Console, that request does not originate from the VPC endpoint, so it is denied by the policy. This behavior is expected and confirms that the bucket is now locked down to private, endpoint-only access, preventing access from the public internet or other non-endpoint sources.

I also had to update my route table because my public subnet did not have a route directing S3 traffic to the VPC endpoint, so requests from my EC2 instance were still trying to reach S3 through the public internet. By associating the route table with the S3 gateway endpoint, traffic destined for S3 is now correctly routed through the endpoint, allowing private access and satisfying the bucket policy.

![Image](http://learn.nextwork.org/encouraged_yellow_silly_yeti/uploads/aws-networks-endpoints_4ec7821f)

---

## Route table updates

To update my route table, I went to the VPC console, selected Endpoints, chose my S3 gateway endpoint, and opened Route tables. I then selected my public route table and associated it with the endpoint. This added a route that directs S3 traffic from my subnet to the VPC endpoint instead of the internet, allowing my EC2 instance to access the S3 bucket privately.

After updating my public subnet's route table, my terminal could return with the list of items in my bucket.

![Image](http://learn.nextwork.org/encouraged_yellow_silly_yeti/uploads/aws-networks-endpoints_d116818e)

---

## Endpoint policies

An endpoint policy is a resource-based policy attached to a VPC endpoint that controls which AWS services and actions can be accessed through that endpoint. It acts as an additional security layer by allowing or denying traffic at the endpoint itself, even if IAM roles or bucket policies would otherwise permit access.

I updated my endpoint’s policy by editing it and changing the rule’s Effect from Allow to Deny. I could see the effect right away because my EC2 instance immediately lost access to the S3 bucket when I ran AWS CLI commands, which confirmed that the endpoint policy was actively blocking traffic through the VPC endpoint.

![Image](http://learn.nextwork.org/encouraged_yellow_silly_yeti/uploads/aws-networks-endpoints_3e1e79a3)

---

---
