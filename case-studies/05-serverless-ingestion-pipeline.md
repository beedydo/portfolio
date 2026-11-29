---
type: case-study
title: Serverless Asset Ingestion Pipeline on AWS
role: Gathered requirements, designed the architecture, wrote all the Terraform
status: Proven in staging; handed over
tags: [AWS, Terraform, serverless, AWS Batch, Fargate, Lambda, SQS, EventBridge, DynamoDB, data pipeline]
last_updated: 2026-11
---

# Serverless Asset Ingestion Pipeline on AWS

## TL;DR
- **Problem:** some asset data sources had no native connector into the asset-visibility platform, so those assets were invisible
- **What I built:** an event-driven, serverless ingestion pipeline on AWS, fully defined in Terraform across 10 services
- **Outcome:** proven in staging with a real ingestion run; production becomes a deployment rather than a rebuild

## My Role
- Gathered data volume and data type requirements
- Designed the architecture, reusing an existing on-prem connectivity design
- Wrote the Terraform for the whole stack and component architecture decision records (ADRs)

## Architecture

```mermaid
flowchart LR
    SRC[Sources without<br/>a native connector] --> S3[(S3)]
    subgraph VPC[Private VPC + private endpoints]
      EB[EventBridge] --> L[Lambda]
      L --> Q[SQS]
      Q --> B[AWS Batch on Fargate<br/>images from ECR]
      B --> DDB[(DynamoDB)]
    end
    S3 --> L
    B --> T[Asset-visibility platform]
    B --> CW[CloudWatch Logs]
```

## Key Decisions and Trade-offs

| Decision | Why | Traded against |
|---|---|---|
| Managed and serverless services | No servers to patch; low upkeep | Service limits and cold starts |
| Batch on Fargate for heavy jobs | Long-running containers without managing EC2 | Slower start-up than always-on compute |
| SQS between trigger and worker | Buffering, retries, decoupling | More moving parts |
| Private VPC endpoints | Data stays off the public internet | Endpoint cost |
| Everything in Terraform | Repeatable environments; production is a deployment | Upfront effort |

## Tech Stack
- AWS: VPC and private endpoints, ECR, Batch on Fargate, Lambda, SQS, DynamoDB, EventBridge, S3, IAM, CloudWatch Logs
- Terraform
