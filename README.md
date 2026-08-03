# GRC Agent Suite

An AI agent that audits a Microsoft Entra ID tenant against three security controls,
collects evidence, and produces auditor-ready findings mapped to ISO 27001 Annex A and
SOC 2 CC6 — then gets red-teamed and risk-assessed in public.

> **Status: in development.** Act 1 is being built. This README is a placeholder; the
> findings below are the structure it will take, not results.

## Findings

<!-- Findings-first: what the agent found comes before how it was built. Populated from
     captured runs at the end of Act 1. -->

*Pending first full audit run.*

## Red-team findings

<!-- Act 2. Attacks attempted against this agent, what worked, what didn't, mapped to
     OWASP Agentic Top 10 and OWASP LLM Top 10. -->

*Pending Act 2.*

## Risk assessment

<!-- Act 3. NIST AI RMF assessment where the subject system is this agent. -->

*Pending Act 3.*

## How it works

*Pending Act 1.*

## Security posture

Three properties this project holds by design, not by policy:

- **Read-only.** Every Microsoft Graph permission is read-only. The agent that audits
  access control is incapable of changing it.
  ([decision 002](docs/decisions/002-read-only-graph-scopes.md))
- **No live public execution.** The dashboard replays captured runs from exported JSON.
  There is no public endpoint that reaches Graph and no credential in the serving path.
  ([decision 001](docs/decisions/001-replay-demo-not-live-agent.md))
- **Synthetic data only.** All tenant data comes from a dedicated test tenant and is
  scrubbed of identifiers.

## Self-hosting

*Pending Act 4.* Will cover pointing this at your own tenant with your own read-only
app registration.

## Documentation

- [Master reference](docs/MASTER.md) — overview, four acts, stack, decision index
- [Decision records](docs/decisions/) — append-only architectural and security decisions
- [Recovery runbook](docs/RUNBOOK-recovery.md) — rebuild from nothing

## License

Licensed under the [Apache License, Version 2.0](LICENSE).

Apache 2.0 was chosen over MIT for its express patent grant and its explicit inbound
contribution terms — both of which matter more than usual for security tooling intended
for corporate use. Reasoning and rejected alternatives:
[decision 005](docs/decisions/005-apache-2-license.md).

```
Copyright 2026 Devin Anderson

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
