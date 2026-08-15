# AWS EC2 Nginx Web Server Deployment

## Overview
Deployed a web server on AWS using EC2, serving a custom webpage accessible over the public internet.

## Architecture
- **Compute:** EC2 instance (t3.micro, Ubuntu 26.04 LTS)
- **Web Server:** Nginx
- **Networking:** VPC with public subnet, Security Group allowing SSH (port 22) and HTTP (port 80)
- **Region:** eu-north-1 (Stockholm)

## What I Did
1. Launched an EC2 instance with Ubuntu 26.04 LTS AMI
2. Created a key pair for secure SSH access
3. Configured Security Group to allow inbound SSH and HTTP traffic
4. Connected to the instance via SSH
5. Installed and started Nginx web server
6. Replaced the default page with a custom HTML page

## Key AWS Services Used
- **EC2** — Virtual server in the cloud
- **VPC** — Isolated network for the instance
- **Security Groups** — Firewall rules controlling inbound/outbound traffic
- **Key Pairs** — SSH authentication for secure remote access

## Skills Demonstrated
- Launching and managing EC2 instances
- Linux command line (SSH, apt, nano, file management)
- Nginx web server installation and configuration
- AWS networking fundamentals (VPC, subnets, security groups)
