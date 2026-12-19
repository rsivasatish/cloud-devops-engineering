# Cloud & DevOps Engineering

A practical, architecture-first engineering knowledge base covering cloud infrastructure, DevOps, Kubernetes, SRE, platform engineering, and DevSecOps.

**Learning path:** Fundamentals → Architecture → Implementation → Verification → Troubleshooting → Production engineering.

## Why this repository exists

This repository documents engineering problems and the reasoning behind their solutions. It is not just a collection of commands. Each major topic aims to explain:

1. The business or operational problem.
2. The underlying concepts and system architecture.
3. How requests and responses flow through the system.
4. How to implement the design using the AWS Console, CLI, and Infrastructure as Code.
5. How to verify, troubleshoot, secure, monitor, and operate it.
6. Which alternatives exist and when to choose them.

## Repository map

```text
cloud-devops-engineering/
├── aws/
│   ├── 01-cloud-fundamentals/
│   ├── 02-vpc-networking/
│   │   ├── 01-vpc-and-subnets/
│   │   ├── 02-internet-gateway/
│   │   ├── 03-bastion-host/
│   │   ├── 04-nat-instance/
│   │   ├── 05-nat-gateway/
│   │   ├── 06-vpc-endpoints/
│   │   └── 07-production-vpc/
│   ├── 03-compute-ec2/
│   ├── 04-identity-iam/
│   ├── 05-storage-s3/
│   ├── 06-container-registry-ecr/
│   └── 07-load-balancing/
├── docker/
├── kubernetes/
├── terraform/
├── cicd/
├── sre-observability/
├── devsecops/
├── diagrams/
├── scripts/
└── docs/
    ├── learning-roadmap.md
    ├── documentation-standard.md
    └── architecture-decisions/
```

## Start here

- [Documentation standard](docs/documentation-standard.md)
- [Learning roadmap](docs/learning-roadmap.md)
- [AWS VPC networking article](aws/02-vpc-networking/README.md)
- [VPC networking: Medium-ready article](aws/02-vpc-networking/01-vpc-and-subnets/ARTICLE.md)

## Diagrams

Diagram source files are stored alongside the topic they describe. Mermaid diagrams use `.mmd` files and can be previewed by GitHub. Editable Draw.io files (`.drawio`) and exported images (`.png` or `.svg`) can be added as a topic matures.

## Safety and cost

Examples are educational. Review CIDRs, account IDs, regions, IAM permissions, security-group rules, and costs before applying anything. Never commit credentials, private keys, access tokens, `.env` files, or unredacted account-specific output. Clean up billable resources after completing a lab.

## Publishing workflow

Each article should link to its matching implementation directory. Each topic README should link back to its Medium article once published. Keep the technical source of truth in this repository; Medium is the reader-friendly publication.

## Status

This repository is being built incrementally. A topic is marked complete only after its architecture, implementation notes, verification, and limitations have been reviewed.
