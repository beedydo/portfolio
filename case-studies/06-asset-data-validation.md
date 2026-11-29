---
type: case-study
title: Asset Data Model Mapping, Validation and Handover (Zscaler AEM)
role: Owned the data dictionary and validation; led the handover
status: Complete, handed over
tags: [Zscaler AEM, data model, data quality, data lineage, vendor management, AI-assisted extraction, handover]
last_updated: 2026-11
---

# Asset Data Model Mapping, Validation and Handover

## TL;DR
- **Problem:** a security team's risk tiers, SLA dates and tickets were computed from asset data in Zscaler AEM, but nobody had written down which connector field fed which AEM field, whether that data was usable, or how records were merged
- **What I did:** mapped and validated the data lineage for every connector and entity in scope, diagnosed a merge failure back to source data quality, and pulled the platform's merge rules into one reviewable workbook with AI-assisted extraction
- **Outcome:** risk outputs became explainable and auditable, data gaps had named owners, and the work was handed over cleanly when I moved teams

## Context
- The vendor configured the connectors, ingress mappings and merge/unification rules; my part was to document, extract, cross-check and validate them
- Field definitions lived in older dictionary versions whose IDs no longer matched the platform
- Merge and unification rules existed only in the platform UI, so they could not be reviewed against the data model

## What I Did

```mermaid
flowchart LR
    C[Connectors] --> M[Field lineage map<br/>connector field → AEM field]
    M --> V[Validation per source<br/>completeness · accuracy · timeliness · consistency]
    V --> G[Grade each required field<br/>Good / Partial / Fail]
    G --> F[Findings with named owners]
    F --> Z[Vendor fix requests]
    R[Merge + unification rules<br/>in platform UI] -->|AI-assisted extraction| W[Reviewable rules workbook]
```

- **Data dictionary:** owned it and agreed one way of identifying fields with the team
- **Lineage:** documented which connector field feeds each AEM field for every entity in scope
- **Validation:** graded every field the risk workflow needs, per source, as Good, Partial or Fail
- **Root cause:** assets from two key sources were failing to merge; traced it to poor hostname and serial-number data in one source and escalated a connector fix to the vendor; earlier mapping defects I raised were fixed
- **Hidden gaps:** found that the platform dashboard counted empty values as populated; logged each gap with an owner
- **Rules extraction:** used Claude to extract the merge and unification rules from the UI into one workbook, making it practical to cover every rule in days rather than weeks

## Handover and Enablement
- Consolidated work spread across Drive, local files, Confluence and GitLab into an 11-chapter handover document (successor map, open-items register, artefact index)
- Wrote 17 step-by-step runbook pages with diagrams, a start-here index and a worked example that follows one asset end to end
- Wrote an onboarding guide that has been reused for new engineers
- Stayed on hand after the handover to close out tasks and support the team

## Key Decisions and Trade-offs

| Decision | Why | Traded against |
|---|---|---|
| Validate per source, per field | Shows exactly where risk outputs can be trusted | More effort than a platform-level check |
| Escalate root cause to the vendor | Fixes the cause, not the symptom | Dependency on vendor timelines |
| AI-assisted extraction, human-checked | Covers every rule quickly | Needs careful spot checks |

## Tech Stack
- Zscaler AEM (Asset Exposure Management), spreadsheets/workbooks, Claude, Confluence, GitLab
