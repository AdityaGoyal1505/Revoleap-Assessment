# AWS Placement Portal – Deployment Architecture

## 1. Architecture Overview

The placement portal is designed to handle normal traffic of 20 requests per second and peak traffic of 200 requests per second for 30 minutes.

The infrastructure uses AWS services across two Availability Zones to provide high availability, horizontal scaling, fault tolerance and secure communication.

### Architecture Diagram

![AWS Architecture](aws-architecture.svg)

## 2. Request Flow

1. Students access the portal using its domain name.
2. Amazon Route 53 resolves the domain to the Application Load Balancer (ALB).
3. The ALB terminates HTTPS traffic using an AWS Certificate Manager (ACM) certificate.
4. The ALB distributes incoming requests across healthy ECS tasks.
5. Amazon ECS manages containers running on EC2 instances distributed across two Availability Zones.
6. The application communicates with Amazon RDS for PostgreSQL through private networking.
7. CloudWatch collects application and infrastructure metrics and logs. CloudWatch alarms can notify the operations team through SNS.

## 3. Network Architecture

A dedicated Amazon VPC provides network isolation.

The VPC spans two Availability Zones.

- **Public subnets:** Host the internet-facing Application Load Balancer.
- **Private application subnets:** Host EC2 instances running ECS container workloads.
- **Private database subnets:** Host the RDS PostgreSQL deployment.

An Internet Gateway provides internet connectivity to public subnets. NAT Gateways or VPC endpoints provide controlled outbound connectivity for private resources.

The database is never exposed directly to the public internet.

## 4. Security Groups

| Security Group | Inbound Rules |
|---|---|
| ALB-SG | HTTPS 443 from internet |
| ECS-SG | Application port 8080 from ALB-SG |
| RDS-SG | PostgreSQL 5432 from ECS-SG |

All unnecessary inbound traffic is denied.

## 5. Scaling Strategy

Amazon ECS runs containers on EC2 instances managed through an Auto Scaling Group.

- Maintain at least two application instances across different Availability Zones.
- Configure ECS Service Auto Scaling based on CPU utilization, memory utilization and ALB requests per target.
- Configure EC2 Auto Scaling to provide additional container capacity.
- Use scheduled scaling to increase capacity before the predictable 09:00 traffic spike.
- Scale down gradually after traffic stabilizes.

The ECS capacity provider can coordinate container demand with EC2 Auto Scaling capacity.

## 6. Database Availability

Amazon RDS for PostgreSQL uses a Multi-AZ deployment.

The primary database handles application reads and writes, while a standby database in another Availability Zone provides failover capability.

Database security groups restrict access to the application layer.

Database backups and automated snapshots support recovery.

Application-level idempotency and database constraints prevent duplicate applications when students retry requests.

## 7. Security and Access Management

- IAM roles provide least-privilege permissions to EC2 instances and ECS tasks.
- AWS Secrets Manager securely stores database credentials.
- Applications retrieve secrets through authorized IAM permissions.
- HTTPS protects communication between clients and the load balancer.
- Private application and database subnets prevent direct public access.

## 8. Monitoring and Alerting

Amazon CloudWatch monitors:

- CPU and memory utilization.
- ALB request count and target response time.
- Application p95 latency.
- HTTP 5xx error rate.
- RDS CPU, connections and storage.
- ECS task health and availability.

CloudWatch alarms notify the operations team through Amazon SNS when defined thresholds are breached.

## 9. Cost Considerations and Failure Handling

The architecture balances availability and operational cost.

EC2 Auto Scaling reduces unnecessary compute capacity outside peak periods. NAT Gateways and VPC endpoints should be selected based on availability requirements and expected traffic.

If an Availability Zone fails, the ALB routes traffic to healthy targets in the remaining zone. RDS Multi-AZ provides database failover.

The architecture aims to maintain p95 latency below 800 ms and HTTP 5xx responses below 1% during peak traffic.

These targets must be validated through load testing and failure simulations before production readiness.