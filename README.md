# Building Scalable, Secure, and High-Performance Web Applications with AWS 3-Tier Architecture

## Project Overview

This project demonstrates the design and implementation of a scalable, secure, and highly available web application infrastructure using Amazon Web Services (AWS) 3-Tier Architecture.

The architecture separates the application into three independent layers: Presentation Layer, Application Layer, and Database Layer.

The primary objective is to implement secure network isolation, load balancing, application hosting, database management, monitoring, and cost optimization using AWS services.

## Architecture Overview

The project follows a traditional 3-Tier Architecture:

1. **Presentation Tier:** Handles incoming user requests through an Application Load Balancer.
2. **Application Tier:** Hosts application workloads on Amazon EC2 instances in private subnets.
3. **Database Tier:** Stores application data using Amazon RDS in private subnets.

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Isolated virtual network |
| Public Subnet | Hosts internet-facing resources |
| Private Subnet | Hosts application and database resources |
| Internet Gateway | Provides internet connectivity |
| NAT Gateway | Enables outbound internet access from private subnets |
| Route Tables | Controls network traffic routing |
| Amazon EC2 | Application hosting |
| Application Load Balancer | Distributes incoming application traffic |
| Amazon RDS | Managed relational database |
| Amazon S3 | Object storage |
| Amazon CloudWatch | Monitoring and logging |
| Elastic IP | Static public IPv4 address |

## Network Architecture

The infrastructure is deployed inside a custom Amazon VPC.

The network is divided into public and private subnets to provide security and isolation.

### Public Subnet
- Application Load Balancer
- NAT Gateway
- Internet Gateway connectivity

### Private Application Subnet
- EC2 application instances
- Outbound internet connectivity through NAT Gateway

### Private Database Subnet
- Amazon RDS database
- No direct public internet access

## Security Implementation

The project follows AWS security best practices:

- Network isolation using public and private subnets.
- Security Groups to control inbound and outbound traffic.
- Database access restricted to the application tier.
- No direct public access to private EC2 instances.
- RDS deployed without public accessibility.
- IAM-based access control.
- Controlled outbound internet connectivity through NAT Gateway.

## Monitoring

Amazon CloudWatch is used for infrastructure monitoring.

Monitoring areas include:
- EC2 CPU utilization.
- Application Load Balancer health.
- Request metrics.
- RDS database metrics.
- Infrastructure performance.

## Cost Optimization

Cost optimization considerations include:

- Starting and stopping EC2 instances when not required.
- Monitoring NAT Gateway charges.
- Reviewing Elastic IP allocation.
- Using appropriate RDS instance sizing.
- Monitoring S3 storage usage.
- Configuring CloudWatch monitoring according to requirements.
- Reviewing AWS billing regularly.

**Note:** Some networking and managed AWS resources continue generating charges even when EC2 instances are stopped.

## Repository Structure

```text
aws-3-tier-web-architecture/
│
├── README.md
│
├── architecture/
│   └── aws-3-tier-architecture.png
│
├── documentation/
│   └── project-report.pdf
│
├── screenshots/
│
├── application/
│
└── LICENSE
```

## Project Learning Outcomes

- Understanding AWS 3-Tier Architecture.
- Configuring VPC and subnet networking.
- Implementing public and private network isolation.
- Configuring Internet Gateway and NAT Gateway.
- Deploying EC2 instances.
- Configuring Application Load Balancer.
- Understanding Amazon RDS.
- Implementing AWS monitoring using CloudWatch.
- Understanding AWS infrastructure security.
- Implementing cloud cost optimization strategies.

## Project Status

**Status:** In Progress

Implementation screenshots, architecture diagrams, configuration details, and testing results will be added as the project progresses.

## Author

**Project:** Building Scalable, Secure, and High-Performance Web Applications with AWS 3-Tier Architecture.

**Platform:** GUVI HCL

**Repository:** aws-3-tier-web-architecture
