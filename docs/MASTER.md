# GRC Agent Suite — Master Reference

Stable reference for the project. Session-to-session state lives in `HANDOFF.md`;
this file changes only when the shape of the project changes.

## Overview

An agent that audits a synthetic Microsoft Entra ID tenant against three security
controls, collects evidence, and produces auditor-ready findings mapped to ISO 27001
Annex A and SOC 2 CC6. The agent is then red-teamed and risk-assessed in public.

The three controls:

| # | Control | Question it answers |
|---|---|---|
| 1 | Access reviews | Which accounts are stale or hold dormant access? |
| 2 | MFA posture | Where is MFA missing, unenforced, or weakly enforced? |
| 3 | App permission audit | Which app registrations hold excessive Graph scopes? |

## The four acts

**Act 1 — Build it.** MCP-based agent querying Microsoft Graph with scoped read-only
permissions. Eval suite (promptfoo + pytest) and Langfuse observability from the start,
not bolted on later — Act 2 needs traces to point at.

**Act 2 — Break it.** Red-team the agent: direct and indirect prompt injection, tool
misuse, scope escalation, data leakage. Findings mapped to the OWASP Agentic Top 10 and
OWASP LLM Top 10. Tooling: garak plus hand-written adversarial evals.

**Act 3 — Govern it.** NIST AI RMF risk assessment where the subject system is the agent
itself. Act 2 findings become entries in the risk register with treatment decisions.

**Act 4 — Explain it.** Static dashboard replaying captured runs (see decision 001),
quickstart docs so others can self-host against their own tenant, and public writeups.

## Stack

| Layer | Choice |
|---|---|
| Runtime | Python 3.12 (pinned — decision 003) |
| Agent | MCP Python SDK |
| Auth | MSAL for Python |
| Data source | Microsoft Graph API, free Entra ID tenant |
| Observability | Langfuse |
| Evals | promptfoo + pytest |
| Red-teaming | garak |
| Dashboard | Astro (static) |
| Hosting | Terraform + AWS S3 / CloudFront / Route 53 / ACM |
| CI/CD | GitHub Actions |
| Analytics | GoatCounter |

## Repo layout

```
CLAUDE.md              operating instructions for Claude
.python-version        3.12
requirements.txt       Python dependencies (empty until Act 1)
src/                   agent + MCP server
evals/                 promptfoo + pytest suites
dashboard/             Astro static site
docs/
  MASTER.md            this file
  HANDOFF.md           living session state — read first every session
  RUNBOOK-recovery.md  rebuild from nothing on a new machine
  decisions/           append-only decision records
```

## Decision index

Records are append-only. To change a decision, add a new record that supersedes the old
one; never edit a record in place.

| # | Decision | Status |
|---|---|---|
| [001](decisions/001-replay-demo-not-live-agent.md) | Public dashboard replays captured runs; no live agent execution | Accepted |
| [002](decisions/002-read-only-graph-scopes.md) | All Microsoft Graph permissions are read-only | Accepted |
| [003](decisions/003-python-312-pinned.md) | Python 3.12 pinned for the whole project | Accepted |
| 004 | *Reserved* — PowerShell execution policy | Pending |
| [005](decisions/005-apache-2-license.md) | Apache License 2.0 | Accepted |

## Current state

Act 1, pre-implementation. Environment and repo scaffold complete; no agent code, no
dependencies installed, no Entra tenant configured yet. Next milestone is the
control-test spec. See `HANDOFF.md`.
