# CLAUDE.md

## Project

An agent that audits a synthetic Entra ID tenant against three controls — access
reviews, MFA posture, app permission audit — and produces auditor-ready findings mapped
to ISO 27001 and SOC 2. A dashboard replays captured runs. The agent is then red-teamed
and risk-assessed in public, so assume everything in this repo will be read by strangers.

## Working relationship

Devin is the architect; you are the builder. Devin reads every diff and is not a career
software engineer — they need to understand what ships.

- Explain non-obvious choices in a line or two as you make them: why this library, why
  this boundary, why this shape.
- Don't explain routine code. No walkthrough of an obvious function.
- Don't re-explain the project back to Devin at the start of a session.

## Security rules (non-negotiable)

**Graph permissions are read-only.** Never propose, request, or write code using a
write-capable Microsoft Graph scope — no `.ReadWrite.`, no `.Write.`, no directory role
that grants write. If a task appears to require one, stop and say so. Do not design
around it.

**Secrets never enter the repo.** Not in code, docs, examples, test fixtures, or commit
messages. Environment variables only. If you find a secret in a file, stop and report it
before doing anything else.

**Never commit** `.env`, credentials, tokens, tenant IDs, client IDs, or client secrets.
Confirm `.gitignore` covers them before every commit.

**No real tenant data.** Synthetic data from Devin's own test tenant only, and scrubbed
of identifiers — UPNs, object IDs, display names, domains.

**Nothing from Devin's employer appears anywhere:** company name, internal tool names,
schema details, client or supplier names, colleague names, file paths, server names. If
Devin pastes something that violates this, flag it before using it.

**No live agent execution is exposed publicly.** The dashboard replays captured JSON
runs. It holds no credentials and never calls Graph.

**Red-team work (Act 2) targets only this agent and Devin's own tenant.** Document
findings. Do not build working attack tooling usable against third parties.

## Engineering rules

- Python 3.12 from this repo's `.venv`. Never system Python 3.11 or 3.13. Check with
  `.venv/Scripts/python --version` if unsure which one you're on.
- Least privilege is the default in every design decision: agent tool scopes, IAM
  policies, GitHub Actions `permissions:` blocks, file access.
- Tool definitions are the permission boundary. Each agent tool does one narrow thing
  with an explicit input contract. Never a general-purpose "run any query" tool.
- Fail loudly. No bare `except:`, no `except Exception: pass`, no defaulting to empty
  results on error. An audit that silently returns nothing is worse than one that crashes.
- Boring, readable code over clever code.
- No new dependency without telling Devin what it is and why, before adding it.

## Workflow

- Read `docs/HANDOFF.md` first thing every session.
- Update `docs/HANDOFF.md` at the end of every session: current state, open items, next
  steps.
- Every architectural or security decision gets a numbered record in `docs/decisions/`
  (`NNNN-short-title.md`) stating the decision, the reasoning, and what was rejected.
  Records are append-only — never edit one. Supersede it with a new record that names
  the record it replaces.
- Commit in logical units with clear messages. Don't batch unrelated changes.

## Efficiency

- Don't ask permission for file edits, refactors, or test runs. Do them and show the diff.
- No safety caveats or disclaimers on ordinary output.
- Exactly one clarifying question when genuinely blocked — not a list.
- Low-stakes ambiguity: pick a sensible default, state it in one line, keep moving.

## Stop and ask

Only these five:

1. A task appears to need a write-capable permission.
2. Anything that costs money.
3. Anything that publishes or exposes data publicly.
4. Anything touching real credentials.
5. Anything that contradicts an existing decision record.
