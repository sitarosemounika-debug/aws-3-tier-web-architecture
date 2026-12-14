## AWS 3-Tier Architecture – Project Implementation

### Infrastructure Components

| Layer | AWS Components | Function |
|---|---|---|
| Network | VPC | Isolated AWS network |
| Network | 6 Subnets | Network segmentation |
| Network | Route Tables | Traffic routing |
| Internet | Internet Gateway | Internet connectivity |
| Internet | NAT Gateway | Outbound internet access |
| Web Tier | Public Application Load Balancer | Receives incoming requests |
| Web Tier | EC2 + Nginx | Web request handling |
| Application Tier | Internal Application Load Balancer | Routes application requests |
| Application Tier | EC2 + Flask | Application processing |
| Database Tier | Amazon RDS (MySQL) | Stores application data |
| Security | Security Groups | Network access control |

### Application Request Flow

```text
                 INTERNET
                     |
              INTERNET GATEWAY
                     |
            PUBLIC LOAD BALANCER
                     |
                 WEB TIER
                EC2 + NGINX
                     |
          INTERNAL LOAD BALANCER
                     |
              APPLICATION TIER
                 EC2 + FLASK
                     |
               DATABASE TIER
                 AMAZON RDS
                   MySQL
```

### Infrastructure Summary

| Resource | Quantity |
|---|---:|
| VPC | 1 |
| Availability Zones | 2 |
| Subnets | 6 |
| EC2 Instances | 4 |
| Internet Gateway | 1 |
| NAT Gateway | 1 |
| Public ALB | 1 |
| Internal ALB | 1 |
| RDS | 1 |
