
# Project 03: EC2 in Custom VPC

## Objective
Deploy an Ubuntu web server inside a custom AWS VPC.

## AWS Services
- Amazon EC2
- Amazon VPC
- Public Subnet
- Internet Gateway
- Security Groups
- Nginx

## Configuration
VPC: Ganesh-DevOps-VPC

Subnet: Public-Subnet-1

Operating System: Ubuntu 24.04

Web Server: Nginx

HTTP Port: 80

SSH Port: 22 (My IP only)

## Implementation Steps
1. Launch an Ubuntu EC2 instance.
2. Select the custom VPC.
3. Select Public-Subnet-1.
4. Enable Auto-assign Public IP.
5. Configure Security Group.
6. Install and start Nginx.
7. Deploy a custom webpage.
8. Test the website using the public IP.

## User Data Script
```bash
#!/bin/bash
apt update -y
apt install nginx -y
systemctl enable nginx
systemctl start nginx

echo "<h1>Ganesh - AWS DevOps</h1>" > /var/www/html/index.html
```

## Result
Update this section after confirming successful website access.

## Learning Outcomes
- Deploy EC2 inside a custom VPC.
- Configure public subnet networking.
- Configure Security Groups.
- Automate Nginx installation using User Data.

## Status
In Progress - Pending deployment verification
