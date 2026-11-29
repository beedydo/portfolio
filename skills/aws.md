---
type: skill
name: AWS
level: competent
last_updated: 2026-11
---

# AWS

## Proficiency: Competent
- **Certifications:** AWS Solutions Architect – Associate, AWS Cloud Practitioner
- **Background:** Associate Specialist Solutions Architect at AWS — Graviton migrations, serverless architectures, Well-Architected reviews, IoT

## Proof
- Serverless ingestion pipeline across 10 services (Batch on Fargate, Lambda, SQS, EventBridge, DynamoDB, S3, ECR, IAM, CloudWatch Logs, private VPC endpoints), all in Terraform — [case study 05](../case-studies/05-serverless-ingestion-pipeline.md)
- Account-wide discovery with AWS Resource Explorer and AssumeRole-only access design — [case study 03](../case-studies/03-ai-terraform-codification.md)
- Cloud ↔ on-prem integration through execution nodes per site — [case study 01](../case-studies/01-self-service-automation-platform.md)

## Design Habits
- Managed and serverless services first, to cut patching and upkeep
- Private VPC endpoints to keep data off the public internet
- AssumeRole with external ID for cross-account access; never static keys

## Growing
- Multi-account strategy (Organizations, SCPs, Control Tower)
- Advanced networking (Transit Gateway, PrivateLink at scale)
- Security services at scale (Security Hub, GuardDuty, Config)
