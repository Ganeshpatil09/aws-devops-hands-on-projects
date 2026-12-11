
# Project 01: AWS EC2 Nginx Web Server

## Objective
Deploy a website using an Ubuntu EC2 instance and Nginx.

## AWS Services and Tools
- Amazon EC2
- Ubuntu Linux
- Nginx
- Security Groups

## Implementation Steps
1. Launch an Ubuntu EC2 instance.
2. Configure SSH (port 22).
3. Allow HTTP traffic (port 80).
4. Connect to EC2 using SSH.
5. Install Nginx.
6. Start and enable the Nginx service.
7. Access the website using the EC2 public IP.

## Commands
```bash
sudo apt update -y
sudo apt install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
```

## Result
Successfully deployed a custom website on AWS EC2.

## Skills Learned
- EC2 instance creation
- Linux commands
- Security Groups
- Nginx installation
- Web server deployment

## Status
Completed
