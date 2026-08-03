# HANDOFF — living session state

**Read this first at the start of every session.** Update it at the end of every session.

- **Last updated:** 2026-08-02
- **Current act:** Act 1 (Build it) — pre-implementation
- **Next milestone:** control-test spec
- **Repo:** https://github.com/DevinA69/grc-agent-suite (public, `main`, Apache-2.0)

## Where we are

Scaffold, docs, decision records, and license are complete, committed, and **pushed to
GitHub**. No agent code, no dependencies installed, no Entra configuration — all
deliberately deferred until the control-test spec exists.

### Environment (verified)

| Item | State |
|---|---|
| Python 3.12 | 3.12.10, `winget install Python.Python.3.12 --scope user` |
| Other interpreters present | 3.11, 3.13, **3.14 (the `py` launcher default)** |
| `.venv` | Created with `py -3.12 -m venv .venv`, reports 3.12.10 |
| Git | 2.51.0; `user.name` / `user.email` configured; branch `main` |
| GitHub CLI | 2.97.0, authenticated as `DevinA69` (HTTPS, keyring) |
| PowerShell execution policy | `LocalMachine = Bypass` — activation works with no change |

**Interpreter discipline:** a bare `python` or `py` resolves to **3.14**, which garak does
not support. Always use the activated venv or `.\.venv\Scripts\python.exe`.

```powershell
.\.venv\Scripts\Activate.ps1
python --version   # must report 3.12.10
```

### Repo contents (17 files, verified against the remote)

```
CLAUDE.md  README.md  LICENSE  .gitignore  .gitattributes  .python-version
requirements.txt (empty)
src/ evals/ dashboard/          (.gitkeep placeholders)
docs/MASTER.md  docs/HANDOFF.md  docs/RUNBOOK-recovery.md
docs/decisions/001-replay-demo-not-live-agent.md
docs/decisions/002-read-only-graph-scopes.md
docs/decisions/003-python-312-pinned.md
docs/decisions/005-apache-2-license.md    (004 reserved — see open items)
```

### Pre-push verification performed

Before the repo went public: working tree clean, all 17 tracked files reviewed, and a
regex scan across **all 6 commits** for AWS keys, GitHub tokens, private key headers,
GUIDs (tenant/client IDs), `client_secret=`, `password=`, and bearer tokens — no matches.
Post-push, the remote tree was confirmed three ways (local `ls-files`, `git ls-tree
origin/main` after a fresh fetch, and the GitHub tree API). **Repeat this scan before any
future push that adds files.**

## Open items

1. **Decision 004 reserved** for Devin's PowerShell execution policy writeup. A
   placeholder row sits in the `MASTER.md` index; the file does not exist yet.
2. **`.env.example` not written.** Deferred on purpose — variable names aren't known until
   the control-test spec settles which Graph calls the agent makes. `.gitignore` already
   un-ignores it for when it exists.
3. **Machine-wide PowerShell execution policy is `Bypass`**, more permissive than the
   Windows default of `Restricted`. Not changed — Devin's call, and the subject of
   decision 004.
4. **garak's Python support range should be re-verified** against current garak docs when
   it is installed in Act 2. Decision 003 records 3.10–3.12; if the ceiling has moved,
   supersede that record rather than editing it.
5. **Repo has no description, topics, or branch protection.** Cosmetic for now; worth
   setting before the project is shown to anyone.

## Next steps

**Next session: the control-test spec.** For each of the three controls, define:

- the precise question the control answers,
- the Graph calls and read-only scopes needed to answer it,
- the evidence artifact collected,
- the pass/fail logic and what constitutes a finding,
- the ISO 27001 Annex A and SOC 2 CC6 mappings,
- the eval that proves the control test works.

That spec determines the MCP tool boundaries — and per CLAUDE.md, tool definitions are
the permission boundary, so the spec comes before any agent code.

**Explicitly not yet:** installing dependencies, writing agent code, touching Entra.
