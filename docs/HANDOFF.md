# HANDOFF — living session state

**Read this first at the start of every session.** Update it at the end of every session.

- **Last updated:** 2026-08-02
- **Current act:** Act 1 (Build it) — pre-implementation
- **Next milestone:** control-test spec

## ⏸ RESUME HERE — session was interrupted by a required shell restart

The GitHub CLI was installed but needs a new shell to appear on PATH. Picking up:

1. **Restart PowerShell** (close it, open a new one), `cd C:\Projects\grc-agent-suite`.
2. **Run `gh auth login` yourself** — interactive browser flow with Devin's credentials.
   Prompts: *GitHub.com* → *HTTPS* → *authenticate Git with your GitHub credentials: Yes*
   → *Login with a web browser*. Copy the one-time code, paste it in the browser.
3. **Re-run `claude`** and confirm authentication. Then Claude runs:
   ```powershell
   gh repo create grc-agent-suite --public --source . --remote origin --push
   git ls-tree -r origin/main --name-only    # verify what actually landed
   ```
4. Devin opens the repo URL and confirms the **Apache-2.0 license badge** appears.

Branch is already renamed to `main`. Nothing else is blocking.

## Where we are

Repo scaffold, docs, decision records, and license are complete and committed. No agent
code, no dependencies, no Entra configuration — all deliberately deferred until the
control-test spec exists. The repo is **not yet pushed to GitHub**.

### Environment (verified)

| Item | State |
|---|---|
| Python 3.12 | 3.12.10, `winget install Python.Python.3.12 --scope user` |
| Other interpreters present | 3.11, 3.13, **3.14 (the `py` launcher default)** |
| `.venv` | Created with `py -3.12 -m venv .venv`, reports 3.12.10 |
| Git | 2.51.0; `user.name` / `user.email` configured; branch `main` |
| GitHub CLI | 2.97.0 installed; **needs shell restart to reach PATH** |
| PowerShell execution policy | `LocalMachine = Bypass` — activation works with no change |

**Interpreter discipline:** a bare `python` or `py` resolves to **3.14**, which garak does
not support. Always use the activated venv or `.\.venv\Scripts\python.exe`.

```powershell
.\.venv\Scripts\Activate.ps1
python --version   # must report 3.12.10
```

### Scaffold created

```
CLAUDE.md  README.md  LICENSE  .gitignore  .gitattributes  .python-version
requirements.txt (empty)
src/ evals/ dashboard/          (.gitkeep placeholders)
docs/MASTER.md  docs/HANDOFF.md  docs/RUNBOOK-recovery.md
docs/decisions/001-replay-demo-not-live-agent.md
docs/decisions/002-read-only-graph-scopes.md
docs/decisions/003-python-312-pinned.md
docs/decisions/005-apache-2-license.md    (004 reserved — see below)
```

## Open items

1. **Repo not yet on GitHub.** See RESUME HERE above.
2. **Decision 004 reserved** for Devin's PowerShell execution policy writeup. Placeholder
   row is in the `MASTER.md` index; the file does not exist yet.
3. **`.env.example` not written.** Deferred on purpose — variable names aren't known until
   the control-test spec settles which Graph calls the agent makes. `.gitignore` already
   un-ignores it for when it exists.
4. **Machine-wide PowerShell execution policy is `Bypass`**, more permissive than the
   Windows default of `Restricted`. Not changed — Devin's call. This is the subject of
   decision 004.
5. **garak's Python support range should be re-verified** against current garak docs when
   it is installed in Act 2. Decision 003 records 3.10–3.12; if the ceiling has moved,
   supersede that record rather than editing it.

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
