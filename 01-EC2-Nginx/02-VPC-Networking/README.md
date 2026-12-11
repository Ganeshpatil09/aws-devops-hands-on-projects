
# Project 02: AWS VPC Networking

## Objective
Create a custom AWS VPC and configure public networking.

## AWS Services
- Amazon VPC
- Public Subnet
- Internet Gateway
- Route Table

## Configuration

VPC Name: Ganesh-DevOps-VPC

VPC CIDR: 10.0.0.0/16

Subnet: Public-Subnet-1

Subnet CIDR: 10.0.1.0/24

Internet Gateway: Ganesh-IGW

Route: 0.0.0.0/0 -> Internet Gateway

## Implementation Steps
1. Create a custom VPC.
2. Create a public subnet.
3. Create an Internet Gateway.
4. Attach the Internet Gateway to the VPC.
5. Create a route table.
6. Add the default route to the Internet Gateway.
7. Associate the public subnet with the route table.

## Learning Outcomes
- Understand VPC and CIDR.
- Create public subnets.
- Configure Internet Gateway.
- Configure route tables.

## Status
Completed - Hands-on Practice
