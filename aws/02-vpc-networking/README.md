# AWS VPC Networking

This track explains how workloads are isolated, routed, exposed, and connected to AWS services.

## Articles and labs

| Topic | What it answers | Status |
|---|---|---|
| [VPC and subnet fundamentals](01-vpc-and-subnets/ARTICLE.md) | How is a VPC divided into public and private network segments? | Draft |
| Bastion host | How do administrators reach private instances? | Planned |
| NAT Instance | How can private IPv4 workloads initiate outbound internet connections using a self-managed EC2 appliance? | Planned |
| NAT Gateway | How can private IPv4 workloads initiate outbound connections using an AWS-managed service? | Planned |
| VPC endpoints | How can workloads access supported AWS services without NAT-based internet egress? | Planned |
| Production VPC | How do we design for multiple AZs, availability, security, and cost? | Planned |

## Core principle

A subnet's classification follows its route table. A subnet with a route to an Internet Gateway is public. A subnet without a direct route to an Internet Gateway is private. Public IPv4 addressing, security groups, and route tables are related but separate controls.

See the [first article](01-vpc-and-subnets/ARTICLE.md).
