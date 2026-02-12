[WATCH ME BUILD THE LAB HERE](https://www.loom.com/share/c3013df013b741bea5a21ec70c3458a4)

# Setting-Up-AWS-VPC-and-EC2-


🌐 AWS VPC & EC2 Deployment Guide with Git Integration
📘 Project Overview

This guide walks through creating a custom Virtual Private Cloud (VPC) and launching an EC2 instance within Amazon Web Services.

You will configure networking components (subnets, route tables, internet gateway), set up security groups, launch an EC2 instance, and clone a Git repository to deploy application files.

This project is ideal for beginners learning AWS networking fundamentals and infrastructure deployment.

🎯 Objectives

Create a custom VPC

Configure public subnets

Attach and configure an Internet Gateway

Configure route tables for internet access

Launch an EC2 instance

Configure security groups

Connect to the instance via SSH

Clone a Git repository to deploy project files

🏗 Architecture Overview

The infrastructure will include:

Custom VPC

Public Subnet

Internet Gateway (IGW)

Route Table with internet route

Security Group (HTTP & SSH access)

Amazon EC2 Instance

Git repository for application files

🚀 Step-by-Step Deployment
1️⃣ Create a Custom VPC

Navigate to VPC Dashboard.

Click Create VPC.

Select:

Name: Project-VPC

IPv4 CIDR block: 10.0.0.0/16

Create VPC.

Why?

A VPC isolates your AWS resources in a logically separated network.

2️⃣ Create a Public Subnet

Go to Subnets → Create Subnet

Select your newly created VPC.

Configure:

Subnet name: Public-Subnet

Availability Zone: (choose one)

CIDR block: 10.0.1.0/24

Enable Auto-assign Public IP.

Why?

A public subnet allows instances to receive public IP addresses for internet access.

3️⃣ Create and Attach Internet Gateway

Navigate to Internet Gateways

Click Create Internet Gateway

Name it Project-IGW

Attach it to your VPC.

Why?

An Internet Gateway enables communication between your VPC and the internet.

4️⃣ Configure Route Table

Go to Route Tables

Select the main route table (or create a new one)

Edit Routes:

Add Route:

Destination: 0.0.0.0/0

Target: Internet Gateway (Project-IGW)

Associate the route table with the Public Subnet.

Why?

The 0.0.0.0/0 route allows outbound internet traffic.

5️⃣ Create Security Group

Navigate to Security Groups

Click Create Security Group

Configure inbound rules:

Type	Protocol	Port	Source
SSH	TCP	22	Your IP
HTTP	TCP	80	0.0.0.0/0

Outbound:

Allow all traffic (default)

Why?

SSH (22) allows administrative access.

HTTP (80) allows web traffic.

6️⃣ Launch EC2 Instance

Go to EC2 → Launch Instance

Configure:

AMI: Amazon Linux 2

Instance type: t2.micro

Network: Project-VPC

Subnet: Public-Subnet

Auto-assign Public IP: Enabled

Security Group: Project Security Group

Create or select key pair.

Launch instance.

7️⃣ Connect to EC2 via SSH

From your terminal:

ssh -i your-key.pem ec2-user@your-public-ip


Verify connection.

8️⃣ Install Required Packages

Update system:

sudo yum update -y


Install Git:

sudo yum install git -y


Install web server (optional if required):

sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd

9️⃣ Clone Git Repository

Clone your project:

git clone https://github.com/your-username/your-repo.git


Move files to web directory if needed:

sudo cp -r your-repo/* /var/www/html/


Restart web server:

sudo systemctl restart httpd
