# HANDOFF — living session state

**Read this first at the start of every session.** Update it at the end of every session.

- **Last updated:** 2026-08-02
- **Current act:** Act 1 (Build it) — pre-implementation
- **Next milestone:** control-test spec

## Where we are

Environment and repo scaffold are complete. No agent code, no dependencies, no Entra
configuration yet — all deliberately deferred until the control-test spec exists.

### Environment (verified this session)

| Item | State |
|---|---|
| Python 3.12 | 3.12.10, installed via `winget install Python.Python.3.12 --scope user` |
| Other interpreters present | 3.11, 3.13, **3.14 (the `py` launcher default)** |
| `.venv` | Created with `py -3.12 -m venv .venv`, reports 3.12.10 |
| Git | 2.51.0; `user.name` and `user.email` configured |
| PowerShell execution policy | `LocalMachine = Bypass` — venv activation works with no change |

**Interpreter discipline:** a bare `python` or `py` on this machine resolves to **3.14**,
which garak does not support. Always use the activated venv or
`.\.venv\Scripts\python.exe` directly.

Activate with:

```powershell
.\.venv\Scripts\Activate.ps1
python --version   # must report 3.12.10
```

### Scaffold created

```
CLAUDE.md  README.md  .gitignore  .gitattributes  .python-version
requirements.txt (empty)
src/ evals/ dashboard/          (.gitkeep placeholders)
docs/MASTER.md  docs/HANDOFF.md  docs/RUNBOOK-recovery.md
docs/decisions/001-replay-demo-not-live-agent.md
docs/decisions/002-read-only-graph-scopes.md
docs/decisions/003-python-312-pinned.md
```

## Open items

1. **GitHub repo does not exist yet.** Devin runs the create-and-push commands (listed at
   the end of the previous session's output; also reproduced below).
2. **License not selected.** README says "to be selected." Needed before the repo goes
   public.
3. **`.env.example` not written.** Deferred on purpose — the variable names aren't known
   until the control-test spec settles which Graph calls the agent makes. `.gitignore`
   already un-ignores it for when it exists.
4. **Machine-wide PowerShell execution policy is `Bypass`.** Not changed (Devin's call,
   machine-wide setting). More permissive than the Windows default of `Restricted`.
5. **garak's Python support range should be re-verified** against current garak docs when
   it is actually installed in Act 2. Decision 003 records 3.10–3.12 from Devin's
   research; if the ceiling has moved, supersede that record.

## Next steps

**Next session: the control-test spec.** For each of the three controls, define:

- the precise question the control answers,
- the Graph calls and read-only scopes needed to answer it,
- the evidence artifact collected,
- the pass/fail logic and what makes a finding,
- the ISO 27001 Annex A and SOC 2 CC6 mappings,
- the eval that proves the control test works.

That spec determines the MCP tool boundaries — and per CLAUDE.md, tool definitions are
the permission boundary, so the spec has to come before any agent code.

**Explicitly not yet:** installing dependencies, writing agent code, touching Entra.

## Commands to create and push the GitHub repo

Run these yourself. Public repo, since it's the portfolio anchor:

```powershell
gh repo create grc-agent-suite --public --source . --remote origin --push
```

Or without the `gh` CLI — create the empty repo in the GitHub UI first (no README, no
.gitignore, no license), then:

```powershell
git remote add origin https://github.com/DevinA69/grc-agent-suite.git
git branch -M main
git push -u origin main
```
