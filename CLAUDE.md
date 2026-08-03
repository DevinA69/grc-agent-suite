# CLAUDE.md

## Project

GRC Agent Suite — a public, open-source agent that audits a synthetic Microsoft Entra ID
tenant against three controls (access reviews / stale accounts, MFA posture, app
permission audit), collects evidence, and produces auditor-ready findings mapped to
ISO 27001 Annex A and SOC 2 CC6.

Four acts:

1. **Build it** — MCP-based agent over Microsoft Graph, read-only scopes, eval suite,
   Langfuse observability.
2. **Break it** — red-team the agent (direct + indirect prompt injection, tool misuse,
   scope escalation, data leakage), mapped to OWASP Agentic Top 10 and OWASP LLM Top 10.
3. **Govern it** — NIST AI RMF risk assessment where the subject system *is* the agent;
   Act 2 findings feed the risk register.
4. **Explain it** — static dashboard replaying captured runs, self-host quickstart,
   public writeups.

**Stack:** Python 3.12, MCP Python SDK, MSAL, Microsoft Graph, Langfuse, promptfoo +
pytest, garak, Astro, Terraform + AWS (S3/CloudFront/Route 53/ACM), GitHub Actions,
GoatCounter.

This is Devin's public portfolio anchor. Assume every file will be read by strangers,
including hiring managers and people looking for holes in it.

## Working relationship

Devin is the architect; you are the builder. Devin reads every diff and is not a career
software engineer — background is GRC, sales, and IT, currently learning Entra ID,
CI/CD, Git, and PowerShell.

- Explain non-obvious choices in a line or two as you make them: why this library, why
  this boundary, why this shape.
- Flag anything Devin should verify independently rather than take on your word.
- Don't explain routine code. Don't re-explain the project at session start.

## Security rules (non-negotiable)

**Graph permissions are read-only.** Never propose, request, or write code using a
write-capable Graph scope — no `.ReadWrite.`, no `.Write.`, no directory role granting
write. The agent that audits access must be incapable of changing it. If a task appears
to require write, stop and say so. Do not design around it. See `docs/decisions/002`.

**Secrets never enter the repo.** Not in code, docs, examples, test fixtures, exported
run JSON, or commit messages. Environment variables only. If you find a secret in a
file, stop and report it before doing anything else.

**Never commit** `.env`, credentials, tokens, tenant IDs, client IDs, client secrets, or
`*.tfstate` (Terraform state stores secrets in plaintext). Confirm `.gitignore` covers
them before every commit.

**No real tenant data.** Synthetic data from Devin's own test tenant only, scrubbed of
identifiers — UPNs, object IDs, tenant/client GUIDs, display names, domains.

**Nothing from Devin's employer appears anywhere:** company name, internal tool names,
schema details, client or supplier names, colleague names, file paths, server names. If
Devin pastes something that violates this, flag it before using it.

**No live agent execution is exposed publicly.** The dashboard replays captured JSON
runs. It holds no credentials and never calls Graph. See `docs/decisions/001`.

**Red-team work (Act 2) targets only this agent and Devin's own tenant.** Document
findings. Do not build working attack tooling usable against third parties.

## Engineering rules

- **Python 3.12 from this repo's `.venv`, always.** This machine also has 3.11, 3.13,
  and 3.14 — and **3.14 is the `py` default**, so a bare `python` or `py` is wrong.
  Use `.venv\Scripts\python.exe` or an activated venv. 3.12 is pinned for garak
  compatibility; see `docs/decisions/003`.
- Least privilege in every design decision: agent tool scopes, IAM policies, GitHub
  Actions `permissions:` blocks, file access.
- Tool definitions are the permission boundary. Each agent tool does one narrow thing
  with an explicit input contract. Never a general-purpose "run any query" tool.
- Fail loudly. No bare `except:`, no `except Exception: pass`, no defaulting to empty
  results on error. An audit that silently returns nothing is worse than one that crashes.
- Boring, readable code over clever code.
- No new dependency without telling Devin what it is and why, before adding it.

## Workflow

- Read `docs/HANDOFF.md` first thing every session.
- Update `docs/HANDOFF.md` at the end of every session: current state, open items,
  next steps.
- Every architectural or security decision gets a numbered record in `docs/decisions/`
  (`NNN-short-title.md`) stating the decision, the reasoning, and what was rejected.
  Records are append-only — never edit one. Supersede it with a new record that names
  the record it replaces. Index new records in `docs/MASTER.md`.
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
