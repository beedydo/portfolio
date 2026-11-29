---
type: case-study
title: Automating an Observability Team's Operations (Dynatrace + Ansible Automation Platform)
role: Led discovery, design and build; handed the jobs to the team
status: Delivered
tags: [Ansible Automation Platform, Dynatrace, ActiveGate, SNMP, OS patching, Nutanix, discovery, on-prem]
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

### A reusable onboarding method
- Built a context pack for the onboarding: people and responsibilities, platform facts, inventory and connectivity, one file per use case, and a running list of open items and decisions
- Wrote an intake framework for the first working session: the questions to ask a new team so every fact a playbook needs (hosts, credentials, network paths, change windows, owners) is gathered up front, not discovered mid-build
- Checked network assumptions with small test jobs instead of trusting diagrams, and fed the results back into the design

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
Turned the operator's manual monthly runbook into one job template per data-centre site, launched from a survey, one host at a time.

```mermaid
flowchart TD
    A[Preflight: SSH, sudo, disk space,<br/>staged RPMs, VM found in Nutanix] --> B{Preflight only?}
    B -->|yes, default| R[Simulated update, nothing changed]
    B -->|no| C[Nutanix recovery point<br/>through Prism Central API]
    C --> D{Recovery point COMPLETE?}
    D -->|no| X[Stop, no patch applied]
    D -->|yes| E[dnf localupdate from staged directory]
    E --> F{Packages skipped<br/>or conflicts?}
    F -->|yes| X2[Stop before reboot,<br/>re-run with exclusions]
    F -->|no| G[dnf needs-restarting -r]
    G --> H[Reboot and wait]
    H --> I[Service status, kernel<br/>and uptime before and after]
```

- **Backup is not optional:** every run takes a Nutanix recovery point through the Prism Central API (`nutanix.ncp` collection) before any change; if Prism Central cannot be reached, nothing is patched
- **Preflight by default:** the first run only checks and simulates, so everything that can fail cheaply fails before the backup
- **One host at a time:** gateways run in pairs and only one member may be down, so the batch size is 1 and the operator picks the order
- **Stops, does not guess:** dnf errors, skipped packages, an unexpected `needs-restarting` exit code or an incomplete recovery point stop the host before reboot, with the failed stage named in the output
- **Site guard:** each template is bound to its site's execution nodes, and a hostname check stops a host being patched from the wrong site
- **Credentials only in the platform:** a custom credential type for the Prism Central API key and a machine credential for SSH and sudo; nothing in the repo
- **Packaging:** prepared a dedicated Execution Environment definition with the Nutanix collection and SDKs, built through the governed EE pipeline ([case study 01](01-self-service-automation-platform.md))
- Wrote a runbook for the operator who runs it each month
- Fixed privilege-escalation failures on specific hosts before rollout
- **Status:** playbook, survey and runbook built and syntax-checked; first run on a non-critical host pending

## Key Decisions and Trade-offs

| Decision | Why | Traded against |
|---|---|---|
| Discovery before building | Effort goes to what the operators need first; unneeded use cases ruled out early | Slower start |
| API instead of host access for ActiveGates | Fewer network dependencies, no credentials on gateway hosts | Depends on API token scope and API behaviour |
| Safety-first rollout (read-only → dry run → one → pair by pair) | Protects monitoring coverage during updates | Takes longer to roll out |
| Mandatory recovery point before patching | A bad patch can be rolled back at the hypervisor | Needs Prism Central API access per site |
| Team owns the jobs after go-live | Scales without the platform team becoming a bottleneck | Requires enablement and documentation |

## Tech Stack
- Ansible Automation Platform (job templates, surveys, instance groups), `ansible.builtin.uri`
- Dynatrace ActiveGate and Settings APIs, SNMP v2c/v3, RHEL `dnf`
- Nutanix Prism Central API (`nutanix.ncp`), custom credential types, Execution Environments
- GitLab CI/CD

## What I'd Do Next
- Self-healing use cases from the backlog, triggered by monitoring events
