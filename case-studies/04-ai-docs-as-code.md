---
type: case-study
title: AI Docs-as-Code Workflow with a Claude Code Skill
role: Designed, built and handed over
status: Live, running unattended
tags: [Claude Code, MCP, GitLab CI/CD, Confluence, Python, docs-as-code, guardrails]
last_updated: 2026-11
---

# AI Docs-as-Code Workflow with a Claude Code Skill

## TL;DR
- **Problem:** team documentation was skipped or written late; AI-written Confluence pages had no review or history; some engineers had no access to the MCP gateway; and my testing found that updating a page through MCP **silently overwrote other people's unpublished edits**
- **What I built:** a Claude Code skill and a 7-job GitLab pipeline: engineers describe what they changed and where the proof is, the skill drafts a previewed merge request, and CI publishes to Confluence on merge
- **Outcome:** documentation managed from Git with zero broken links, running unattended since handover

## Architecture

```mermaid
flowchart LR
    E[Engineer] -->|what changed + proof| S[Claude Code skill]
    S -->|preview, then open MR after approval| G[(GitLab: Markdown docs)]
    G --> CI[7-job pipeline]
    CI -->|validate every MR| CI
    CI -->|publish on merge| C[Confluence]
    CI -->|nightly: revert manual edits| C
    CI -->|nightly: mirror space + redact secrets| M[(Git mirror)]
    M -->|searchable without MCP| E
```

## What I Built
- **Skill:** turns "what I changed and where the proof is" into a merge request on the right page and section, shown as a preview and opened only after the user approves; works without MCP access
- **Guardrails:** every fact needs a source; secrets are refused; pages are never deleted or edited through MCP; pages owned by business analysts stay in Confluence and only receive proposals
- **Converter:** Markdown-to-Confluence (~900 lines of Python), with a round-trip check on every migrated page
- **Pipeline:** validates every MR, publishes on merge, reverts manual Confluence edits nightly so pages cannot drift, mirrors the space to Git with automatic secret redaction (which flagged possible real secrets already in Confluence)
- **Safe page lifecycle:** create, adopt and retire pages from Git; CI can never delete a page

## How I Got It Working
- Tested 17 connectivity routes between Claude Code, GitLab CI, Confluence and internal AI platforms, and compared 3 AI platforms
- Decision: writes go through merge requests and CI; answers come from an internal retrieval platform
- Met signed-commit push rules by committing through the GitLab API; adapted the CI image to runner limits
- README with a ~10-minute setup, supporting guides and recorded design decisions; handed over with named owners

## Key Decisions and Trade-offs

| Decision | Why | Traded against |
|---|---|---|
| Git as source of truth, Confluence as output | Review, history and audit; no silent overwrites | Engineers edit Markdown, not the wiki |
| Nightly revert of manual edits | Pages cannot drift from Git | Wiki-only editors must use proposals |
| AI drafts, human approves | Speed of AI with accountability | One approval step per change |
| Works without MCP | Every engineer can use it | Extra mirror to maintain |

## Tech Stack
- Claude Code skills, MCP, GitLab CI/CD and API, Python, Confluence API
