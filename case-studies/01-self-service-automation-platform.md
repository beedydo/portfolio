---
type: case-study
title: Self-Service Automation Platform on Ansible Automation Platform
role: Platform engineer — designed and built the tenant-facing pipelines
status: Live in production
tags: [Ansible Automation Platform, GitLab CI/CD, GitOps, governance, Private Automation Hub, Execution Environments, AWS, on-prem]
last_updated: 2026-11
---

# Self-Service Automation Platform on Ansible Automation Platform

## TL;DR
- **Problem:** engineering teams could not be given access to a shared Ansible Automation Platform (AAP), because audit required a record of every inventory change and control over what goes into Execution Environments — and there was no governed way to do either
- **What I built:** four GitLab CI pipelines that put those controls inside the platform: GitOps inventory management, governed Execution Environment builds, Private Automation Hub sync with a retention policy, and repository structure checks
- **Outcome:** teams moved from no access to self-service, with compliance enforced by the pipeline rather than by policy documents

## My Role
- Joined the build mid-way: AAP 2.6, on-prem execution nodes and Private Automation Hub already existed
- Designed and built all four tenant-facing pipelines; proposed the GitOps inventory design and the collection retention policy
- Wrote the Execution Environment and collection-sync documentation and tested the full tenant onboarding flow end to end

## Architecture

```mermaid
flowchart LR
    T[Tenant team] -->|merge request: inventory YAML| G[(GitLab repo)]
    G -->|CI: git diff| P1[Inventory pipeline]
    P1 -->|AAP API: launch job template| AAP[Ansible Automation Platform]
    AAP -->|infra.aap_configuration| INV[(Inventories<br/>Production / Non-Production)]
    T -->|ee-requirements.yml| P2[EE build pipeline]
    P2 -->|approved registries + security scans| EE[Execution Environment]
    RH[Red Hat Automation Hub] -->|monthly sync + retention policy| PAH[(Private Automation Hub)]
    PAH --> EE
    T -->|automation repo| P4[Repo structure checks]
    AAP --> EN[On-prem execution nodes<br/>per data-centre site]
```

## What I Built

### 1. GitOps inventory management
- Teams commit inventory YAML under `<track>/<environment>/<inventory>.yml` and open a merge request — every change is reviewed and versioned
- CI detects added, changed and deleted files with `git diff`, generates `latest_config.yml` and launches an AAP job template through the API
- The job template uses the `infra.aap_configuration` collection to create, update or delete inventories idempotently, routing `prod` to the Production organisation and `non-prod` to Non-Production
- Secrets only in CI/CD variables; generated config is a pipeline artifact, never committed back

### 2. Governed Execution Environment builds
- Teams request an EE by committing `ee-requirements.yml`
- The pipeline only allows collections from the approved Red Hat registry and base images from the approved container registry, and runs security and compliance scans before any build
- On pass, it builds the EE with the right credentials attached; every EE follows one standard

### 3. Private Automation Hub collection sync
- Monthly scheduled job syncs Private Automation Hub with Red Hat Automation Hub
- **Retention policy I proposed:** keep the latest version plus up to two minor versions below it; older versions are deprecated with alerts first
- Pre-sync snapshots committed to Git for change tracking

### 4. Repository structure checks
- CI enforces a standard layout on every team's automation repo (`collections/`, `environments/`, `execution_environments/`, `playbooks/`, `roles/`, `.ansible-lint.yml`, `.gitlab-ci.yml`, `ansible.cfg`, `README.md`) so support issues are quick to investigate

## Key Decisions and Trade-offs

| Decision | Why | Traded against |
|---|---|---|
| GitOps instead of AAP-native inventory management | Version history, review gates, single source of truth; teams cannot bypass review | Slightly slower changes than clicking in the UI |
| `infra.aap_configuration` instead of raw API calls | Idempotent, declarative, Ansible-native | Learning curve for the collection's data model |
| Governance inside the pipeline | Controls cannot be skipped; audit evidence is automatic | More pipeline logic to maintain |
| Teams own their automation content | The platform team is not a bottleneck as adoption grows | Teams need enablement and standards |
| On-prem execution nodes per site | Cloud-hosted AAP reaches intranet systems through targeted network paths | More nodes to operate |

## Tech Stack
- Ansible Automation Platform 2.6 (containerized), Private Automation Hub, Execution Environments (`ansible-builder`)
- GitLab CI/CD, GitLab API, AAP API, `infra.aap_configuration`
- Python (retention logic), YAML, AWS, RHEL

## What I'd Do Next
- Service-level targets and alerting for the pipelines (success rate, time to onboard a team)
- Event-Driven Ansible for auto-remediation use cases
