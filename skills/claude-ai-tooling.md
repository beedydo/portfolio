---
type: skill
name: Claude / AI Tooling for Engineering
level: competent
last_updated: 2026-11
---

# Claude / AI Tooling for Engineering

## Proficiency: Competent
- **Certification in progress:** Claude Certified Architect – Foundations

## Proof
- LLM agent loop generating Terraform, verified by `terraform plan` — [case study 03](../case-studies/03-ai-terraform-codification.md)
- Claude Code skill + CI pipeline for docs-as-code, with guardrails; found an MCP silent-overwrite risk — [case study 04](../case-studies/04-ai-docs-as-code.md)
- AI-assisted extraction of vendor platform rules into reviewable workbooks — [case study 06](../case-studies/06-asset-data-validation.md)

## Principles
- Verify AI output against ground truth (plan diffs, round-trip checks), not by eyeballing
- Scope agents tightly: least privilege, preview before write, human approval for changes
- Keep AI-written artefacts in version control behind review

## Growing
- Agent evaluation harnesses, retrieval and vector stores, deploying agent apps on Kubernetes
