---
type: case-study
title: AI-Assisted Terraform Codification Tool
role: Co-designed at a hackathon; built the correctness loop, packaging and refactor myself
status: Prototype works and is in use; refactoring into a 3-tier web app
tags: [Terraform, AWS, Resource Explorer, Claude API, AI agents, IaC, Node.js]
last_updated: 2026-11
---

# AI-Assisted Terraform Codification Tool

## TL;DR
- **Problem:** AWS resources built by hand are not managed as code, and writing Terraform for them manually is slow and error-prone; open-source extractors were unmaintained and too limited
- **What I built:** a tool that discovers resources with AWS Resource Explorer, generates Terraform with an LLM, then reruns `terraform plan` in a correctness loop until the generated code matches real infrastructure
- **Outcome:** a working tool published to the internal tool catalogue and used by a platform team to bring hand-built AWS resources under Terraform

## My Role
- Evaluated Terraformer and Terracognita first ([case study 07](07-brownfield-iac-extraction.md)) and took the findings into an internal hackathon, where I co-led the design in a team of five
- After the hackathon I carried it on alone: engineered the `terraform plan` correctness loop, packaged and documented the tool, published it, and am leading the refactor

## How It Works

```mermaid
flowchart LR
    D[AWS Resource Explorer<br/>read-only discovery] --> P[Pre-processor<br/>group and order resources]
    P --> L[LLM generates Terraform]
    L --> TP[terraform plan]
    TP -->|diff ≠ 0| F[Feed plan diff back as context]
    F --> L
    TP -->|diff = 0| C[Commit Terraform<br/>for review in Git]
```

- `terraform plan` is the correctness oracle: a zero diff means the code describes the real infrastructure, so the output can be trusted rather than checked line by line
- Once resources are in Terraform, every change is reviewed in Git, auditable and repeatable, and environments can be rebuilt from code instead of drifting

## Refactor: Standalone 3-Tier Web App (in progress)

```mermaid
flowchart LR
    U[User] --> FE[Web UI]
    FE --> API[REST API]
    API --> Q[(Job queue)]
    Q --> W[Worker: agent loop]
    W -->|AssumeRole + external ID| AWS[Customer AWS account]
    W --> TF[Terraform workspace]
    API --> DB[(PostgreSQL + JSONB)]
    W --> DB
```

- **Tenancy model first:** single-tenant-per-deployment vs multi-tenant with per-tenant isolation — the decision everything else depends on
- **Auth:** auth-as-a-service for users; AWS access by AssumeRole with an external ID only — never stored static keys
- **Data:** PostgreSQL with JSONB (relational for users, workspaces, runs and audit log; JSONB for plan diffs and resource maps), replacing ephemeral SQLite
- **API:** job queue instead of a long-lived SSE stream — returns a job ID immediately, survives dropped connections, supports retry and resume
- **Stateless agent loop** so runs can resume from the queue

## Build vs Buy
- **Wiz** is not a comparator: it flags misconfigurations (CNAPP) rather than generating code; it could complement this tool by scanning generated Terraform before merge
- **Firefly** is the real comparator: its codification agent does the same core job and adds drift detection, policy governance and multi-cloud coverage
- **Differentiator:** plan-diff-to-zero as a pass/fail gate in a closed loop, rather than explaining plan output in plain English
- **Where building wins:** regulated or air-gapped environments, self-hosted Git as the commit target, and custom identity requirements — constraints SaaS platforms rarely meet; running cost is roughly LLM API tokens

## Tech Stack
- Terraform, AWS (Resource Explorer, IAM, STS), Claude API, Node.js
- Refactor: PostgreSQL, job queue (BullMQ + Redis or pg-boss), REST

## What I'd Do Next
- Deploy on Kubernetes with observability and an evaluation harness for the agent loop
- Optional orchestration from Ansible Automation Platform for drift management across many accounts
