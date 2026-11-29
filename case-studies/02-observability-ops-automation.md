---
type: case-study
title: Automating an Observability Team's Operations (Dynatrace + Ansible Automation Platform)
role: Led discovery, design and build; handed the jobs to the team
status: Delivered
tags: [Ansible Automation Platform, Dynatrace, ActiveGate, SNMP, OS patching, discovery, on-prem]
last_updated: 2026-11
---

# Automating an Observability Team's Operations

## TL;DR
- **Problem:** an observability platform team running Dynatrace wanted to automate its operations but had no agreed list of what to automate first, and routine maintenance meant engineers travelling to the data centre
- **What I did:** ran use-case discovery with their engineers and operations staff, prioritised a backlog, then built SNMP walks, an API-driven ActiveGate rolling update and OS patching as reusable job templates on the shared automation platform
- **Outcome:** an agreed, prioritised automation backlog, and routine data-centre work now runs remotely as jobs the team owns

## My Role
- Led the work end to end: discovery → prioritisation → design → build → handover
- Split of responsibilities: I built and packaged the automation and supported the platform; the observability team validated, provided access, ran UAT and owns the jobs after go-live

## Discovery
- Researched how Dynatrace and Ansible Automation Platform work together and compiled 20+ candidate use cases across 6 areas: agent lifecycle, self-healing, onboarding, compliance, dashboards and alerting, and cloud operations
- Ran a discovery session with the team's platform engineers and operations staff: classified each use case as validated, parked or not applicable, and ranked priorities
- Designed routine data-centre tasks (OS patching, agent installs and updates, file distribution, update status checks) as reusable job templates
- Tracked delivery as one epic with a story and checklist per use case

## What I Built

### Foundations
- Host inventories per data-centre site through the GitOps inventory pipeline ([case study 01](01-self-service-automation-platform.md))
- Credentials and connectivity tests per site using the correct instance group

### SNMP walk
- One playbook, two job templates (SNMP v2c and v3), each with a survey for runtime inputs; validated by the team's engineers

### ActiveGate rolling update through the Dynatrace API

```mermaid
flowchart TD
    A[Read-only inventory of ActiveGates<br/>versions, network zones, status] --> B{Dry run?}
    B -->|yes, default| R[Report planned changes only]
    B -->|no| C[Pick one ActiveGate<br/>never two in the same network zone]
    C --> D{Zone partner online?}
    D -->|no| X[Stop]
    D -->|yes| E[PUT auto-update override<br/>enabled, pinned major.minor]
    E --> F[Wait for update and reconnect]
    F --> G[Revert override to inherited]
    G --> H{Partner still online?}
    H -->|yes| I[Next ActiveGate]
    H -->|no| X
```

- Fact-finding showed the UI "update now" route is deprecated, environment-level auto-update is deliberately off, and most network zones have no fallback — so only one member of an ActiveGate pair can be touched at a time
- Design: per-ActiveGate auto-update override (`PUT /api/v2/activeGates/{agId}/autoUpdate`), with the Settings API as the alternative route
- Safety built in: read-only inventory first, dry run by default, one member per network zone per run, partner health checks before and after, dedicated least-privilege token (`activeGates.read`, `activeGates.write`)
- API-only, so no SSH or host credentials are needed on the gateway hosts
- Also reviewed and rewrote an existing draft playbook (22 findings)

### OS patching
- Automated monthly RHEL patching of the gateway hosts: `dnf localupdate` from the staged patch directory, conflict handling with `--exclude`, then `dnf needs-restarting -r` to decide on a reboot
- Fixed privilege-escalation failures on specific hosts before rollout

## Key Decisions and Trade-offs

| Decision | Why | Traded against |
|---|---|---|
| Discovery before building | Effort goes to what the operators need first; unneeded use cases ruled out early | Slower start |
| API instead of host access for ActiveGates | Fewer network dependencies, no credentials on gateway hosts | Depends on API token scope and API behaviour |
| Safety-first rollout (read-only → dry run → one → pair by pair) | Protects monitoring coverage during updates | Takes longer to roll out |
| Team owns the jobs after go-live | Scales without the platform team becoming a bottleneck | Requires enablement and documentation |

## Tech Stack
- Ansible Automation Platform (job templates, surveys, instance groups), `ansible.builtin.uri`
- Dynatrace ActiveGate and Settings APIs, SNMP v2c/v3, RHEL `dnf`
- GitLab CI/CD

## What I'd Do Next
- Self-healing use cases from the backlog, triggered by monitoring events
