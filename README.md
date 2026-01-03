# 🚀 AWS RDS Multi-AZ Web Application

![AWS](https://img.shields.io/badge/AWS-RDS-orange) ![Runtime](https://img.shields.io/badge/Runtime-MySQL-blue) ![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Project Overview

This project demonstrates deploying a highly available Amazon RDS MySQL database and securely integrating it with a web application. The solution addresses the need for managed, fault-tolerant relational databases while minimizing operational overhead.

## Architecture

![Architecture Diagram](./Assets/Architecture/architecture-draw.io.png)

**Flow:**

1. User accesses the web application hosted on EC2.
2. Web server connects securely to Amazon RDS MySQL.
3. RDS is deployed in Multi-AZ mode for high availability.
4. Security groups restrict access between layers.
5. Data is replicated automatically across AZs.

## Key Features

- Multi-AZ RDS MySQL deployment
- Secure DB access via security groups
- High availability and data persistence
- Simple web-based DB interaction

## Tech Stack

| Layer      | Technology                    |
| ---------- | ----------------------------- |
| Database   | Amazon RDS (MySQL)            |
| Compute    | Amazon EC2                    |
| Networking | VPC, Subnets, Security Groups |
| Monitoring | Amazon CloudWatch             |

## Prerequisites

- AWS Account
- Basic knowledge of RDS and EC2
- IAM permissions for RDS, EC2, VPC

## Deployment Steps

1. Create a DB subnet group across two AZs.
2. Configure an RDS security group.
3. Launch a Multi-AZ MySQL RDS instance.
4. Deploy EC2 web server.
5. Connect web app to RDS endpoint.

## Configuration / Code

```bash
# Application DB configuration
DB_HOST=<REPLACE_RDS_ENDPOINT>
DB_USER=<REPLACE_DB_USER>
DB_PASS=<REPLACE_DB_PASSWORD>
DB_NAME=<REPLACE_DB_NAME>

# Sample input:
connect_to_db

# Expected output:
connection_successful
```

## Cost Analysis

| Service       | Estimated Monthly Cost (INR) |
| ------------- | ---------------------------- |
| Amazon RDS    | --                           |
| EC2           | --                           |
| Data Transfer | --                           |

## Limitations

- Manual scaling of EC2
- No automated backups configured
- Basic web application only

## Future Roadmap

- Add RDS read replicas
- Implement IAM DB authentication
- Add CI/CD for app deployment

## Proof of Work

### 1. Database & Networking Setup

**RDS and subnet group creation verified**

> Confirmed Multi-AZ RDS deployment and subnet group across AZs.

![RDS Instance](./Assets/ScreenShots/rds-1.png)
![RDS Instance](./Assets/ScreenShots/rds-2.png)
![Subnet Group](./Assets/ScreenShots/subnet.png)

### 2. Security Configuration

**Security groups restricting DB access**

> Verified only EC2 security group allowed to access RDS.

![Security Group](./Assets/ScreenShots/security-group.png)

### 3. Application Validation

**Web app successfully interacts with DB**

> Data submission and retrieval tested.

![EC2 App](./Assets/ScreenShots/ec2-instance.png)

## License & Author

MIT License  
Author: https://github.com/SoulByte07/

## LinkedIn Summary

Built a highly available Amazon RDS MySQL setup integrated with a web application, showcasing secure networking and managed database services on AWS. This project highlights best practices for reliability and scalability in cloud-native architectures.

**Hashtags:**  
#AWS #RDS #CloudComputing #MySQL #DevOps #Portfolio
