# Case Studies

Each case study opens with a TL;DR (problem → what I built → outcome), then my role, an architecture diagram, key decisions and trade-offs, and the tech stack.

| # | Case study | What it shows | Tech |
|---|---|---|---|
| 01 | [Self-Service Automation Platform](01-self-service-automation-platform.md) | Platform governance built into CI pipelines; moved teams from no access to self-service | Ansible Automation Platform, GitLab CI/CD, GitOps |
| 02 | [Automating an Observability Team's Operations](02-observability-ops-automation.md) | Discovery with operators → prioritised backlog → safe, API-driven automation | Ansible Automation Platform, Dynatrace API, SNMP, RHEL |
| 03 | [AI-Assisted Terraform Codification Tool](03-ai-terraform-codification.md) | LLM output verified by a `terraform plan` correctness loop; 3-tier refactor design | Terraform, AWS, Claude API, Node.js |
| 04 | [AI Docs-as-Code Workflow](04-ai-docs-as-code.md) | AI tooling with guardrails; found and designed around a silent-overwrite risk | Claude Code, MCP, GitLab CI/CD, Python |
| 05 | [Serverless Asset Ingestion Pipeline](05-serverless-ingestion-pipeline.md) | Event-driven AWS architecture, fully in Terraform | AWS Batch, Fargate, Lambda, SQS, EventBridge, Terraform |
| 06 | [Asset Data Model Mapping, Validation and Handover](06-asset-data-validation.md) | Data lineage, root-cause analysis with a vendor, clean handover | Zscaler AEM, Claude, Confluence |
| 07 | [Brownfield IaC Extraction PoC](07-brownfield-iac-extraction.md) | Evaluating open-source tools before building | Terraformer, Terracognita, Bash |
