# Roboshop AWS Development Infrastructure

Terraform infrastructure for building the AWS foundation of the Roboshop environment.

## Infrastructure Areas
- VPC
- Security Groups
- Bastion host
- VPN
- Security group rules
- Databases
- Backend ALB
- Catalogue component
- ACM
- Frontend ALB
- Application components

## Structure
```text
00-vpc/ 10-sg/ 20-bastion/ 21-vpn/ 30-sg-rules/ 40-databases/
50-backend-alb/ 60-catalogue/ 70-acm/ 80-frontend-alb/ 90-components/
```

## Technologies
Terraform, AWS VPC, EC2, Security Groups, Application Load Balancer, ACM, and AWS networking.

## Learning Outcome
Demonstrates a component-based Terraform approach to provisioning Roboshop AWS infrastructure.
