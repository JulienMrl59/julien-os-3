# JULIEN OS 3.0

**One operating layer. Many AI agents.**

JULIEN OS is an independent builder project exploring how a coordinating AI and specialized agents can turn scattered personal workflows into a structured, accountable system.

[Project portfolio](https://julien-os-3.flashyoctet4096.chatgpt.site)

## Project status

This repository documents the existing assistant configuration and the proposed 3.0 architecture. It is not a production-ready multi-agent platform or a downloadable operating system.

| Existing 2.0 prototype | Planned 3.0 architecture |
| --- | --- |
| VOLT coordinator and defined specialist identities | Modular agent routing and task execution |
| Coordination rules and a private Notion cockpit | n8n workflow orchestration |
| Configured evening briefing and priority-alert schedules in ChatGPT | Telegram interface and model API adapters |
| Human review of priorities | Explicit approval gates, auditability and evaluation |

## Architecture

```mermaid
flowchart TD
  H[Human operator] -->|Goals and approval| V[VOLT - Coordinator]
  V --> A[13 specialist agents]
  V --> W[Workflow orchestration - planned]
  V --> K[Shared knowledge context]
  A --> R[Review and synthesis]
  W --> R
  K --> R
  R --> H
```

This is a conceptual system design, not a live runtime diagram.

### Agent roster

VOLT is the lead coordinator. The 13 specialist identities are PULSE, SENTRY, SCOUT, MIDAS, TEMPO, ORION, HERMES, GARAGE, NEXUS, TRACKER, ECHO, RADAR and PIXEL. Each specialist is intended to focus on a defined responsibility; independent execution is not being claimed.

### Illustrative briefing workflow (proposed)

1. Collect authorized events or a scheduled request.
2. Delegate scoped tasks to relevant specialists.
3. Consolidate findings and flag missing or conflicting evidence.
4. Return a briefing with priorities and suggested next steps for human review.

## Development roadmap

- [x] Define the coordinating agent, specialist roster and operating rules.
- [x] Configure scheduled assistant briefings and priority alerts.
- [ ] Prototype a narrow n8n workflow with synthetic data.
- [ ] Design Telegram interaction and model API adapters.
- [ ] Evaluate task routing, synthesis quality and error handling.
- [ ] Introduce permission boundaries, audit records and explicit human approval for consequential actions.

## Why Grok?

I want to explore Grok as a potential reasoning component for task routing, specialist workflows and synthesis. The next step is to compare output quality and latency using representative, non-sensitive tasks, rather than make unverified performance claims.

## Privacy and scope

This public repository intentionally excludes private workspace links, records, account information, API credentials and real briefing data. Permission-based access, data minimization and human oversight are design goals for 3.0.

The 3.0 runtime remains a development roadmap; this repository currently contains documentation rather than operational agent code.
