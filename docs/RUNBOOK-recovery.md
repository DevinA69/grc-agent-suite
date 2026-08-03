# Runbook — Recovering this project from nothing

Assumption: a brand-new machine, this Git repo, and portal access (Entra admin, AWS,
Langfuse, GitHub). Nothing else — no backups, no copied files, no saved secrets.

**Design intent: secrets are not recoverable, they are regenerated.** Nothing in this
runbook restores a credential from a backup, because no credential is ever backed up.
Every secret below is destroyed and reissued. That is the intended path, not a fallback.

## 1. Base tooling

```powershell
winget install Git.Git
winget install Python.Python.3.12 --scope user
winget install Microsoft.VisualStudioCode
```

`--scope user` installs to the user profile and avoids a UAC elevation prompt. Machine
scope works too if you are at an interactive console.

**Install 3.12 specifically.** Do not accept whatever `winget install Python.Python.3`
resolves to, and do not assume a preinstalled Python is usable — garak supports 3.10–3.12
only (decision 003). Verify before continuing:

```powershell
py --list          # 3.12 must appear
py -3.12 --version # expect Python 3.12.x
```

If `py --list` shows 3.12 but a bare `python` shows something else, that is normal and
fine — everything below invokes 3.12 explicitly.

## 2. Git identity

```powershell
git config --global user.name  "<your name>"
git config --global user.email "<your email>"
```

## 3. Clone and build the environment

```powershell
git clone <repo-url> grc-agent-suite
cd grc-agent-suite
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python --version              # must report 3.12.x
pip install -r requirements.txt
```

If activation fails with `running scripts is disabled on this system`, PowerShell's
execution policy is blocking the script. Fix for your user only:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

`RemoteSigned` allows local scripts to run and requires downloaded scripts to be signed.
It is scoped to your user account and does not change machine-wide policy.

## 4. Entra app registration — regenerate, do not restore

If the app registration still exists, keep it and skip to secret rotation. If it is gone,
recreate it in the Entra admin center:

1. **App registrations → New registration.** Single tenant. No redirect URI (this is a
   daemon app, not interactive).
2. **API permissions → Microsoft Graph → Application permissions.** Add only the
   read-only scopes listed in `docs/decisions/002-read-only-graph-scopes.md`. If you find
   yourself reaching for a `.ReadWrite.` scope, stop — the design is wrong, not the scope
   list.
3. **Grant admin consent** and confirm the consent record shows read-only scopes only.
4. **Certificates & secrets → New client secret.** Copy the value once; it is never shown
   again.

**Rotate rather than recover.** If a previous secret exists and you do not have its
value, delete it and issue a new one. Never store a client secret anywhere outside the
local `.env` — not in the repo, not in docs, not in a password field in this runbook, not
in a commit message. A lost secret costs two minutes to reissue; a leaked one costs the
tenant.

Record the tenant ID, client ID, and new client secret directly into a local `.env`.
`.env` is gitignored and must stay that way — verify with `git check-ignore -v .env`
before your first commit.

## 5. Other credentials — all reissued, none restored

| Service | Recovery action |
|---|---|
| Langfuse | Create a new project or new API key pair in the Langfuse UI. Old keys stay revoked. |
| AWS | Issue new access keys, or preferably configure SSO. Never reuse an old key pair. |
| GitHub | New PAT or fresh SSH key. Delete the old one from the account. |

## 6. Infrastructure

Terraform state is **not** in the repo (`*.tfstate` is gitignored — state files store
secrets in plaintext). If remote state exists, point Terraform at it and run
`terraform plan` to confirm drift is zero. If state is lost entirely, either import the
existing AWS resources or destroy and re-apply — the hosting layer is stateless static
files plus DNS, so re-applying is cheap.

## 7. Verify the recovery

```powershell
python --version                      # 3.12.x
pytest evals/ -q                      # eval suite passes
git check-ignore -v .env              # .env is ignored
git log --oneline -5                  # history intact
```

Then run one agent audit against the synthetic tenant and confirm a trace appears in
Langfuse. If findings match a previously captured run in `dashboard/`, recovery is
complete.

## What is genuinely unrecoverable

- **The synthetic tenant's contents.** If the test tenant is deleted, the seed data must
  be recreated. Keep the tenant seeding scripted in `src/` so this is a rerun, not a
  rebuild by hand.
- **Nothing else.** Code, docs, decisions, evals, and captured runs all live in Git.
  Every credential is reissuable. That is the point.
