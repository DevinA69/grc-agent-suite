# 005 — Apache License 2.0

- **Status:** Accepted
- **Date:** 2026-08-02
- **Supersedes:** none

> Numbering note: 004 is reserved for the PowerShell execution policy record, written
> separately.

## Decision

The project is licensed under the Apache License, Version 2.0. `LICENSE` holds the
canonical license text downloaded directly from
`https://www.apache.org/licenses/LICENSE-2.0.txt`, unmodified except for the appendix
placeholder, which was filled in as the appendix itself instructs:
`Copyright 2026 Devin Anderson`.

## Reasoning

- **Express patent grant (§3).** Apache 2.0 grants users a patent license from every
  contributor and terminates that grant for anyone who initiates patent litigation over
  the work. This project publishes security auditing techniques and control-test logic —
  subject matter where patent claims are conceivable. A license silent on patents leaves
  users relying on an implied grant; Apache 2.0 states it outright.
- **Explicit inbound contribution terms (§5).** Contributions are licensed under the same
  terms by default. For a public repo likely to attract drive-by pull requests, this
  settles provenance without needing a separate CLA.
- **Matches the norms of the surrounding ecosystem.** Much of the security and AI tooling
  this project depends on or sits beside — garak, the Microsoft Graph SDKs, a large share
  of OWASP-adjacent tooling — is Apache 2.0. Matching reduces friction for anyone
  vendoring or redistributing this work alongside them, and signals familiarity with the
  conventions of the space.
- **Change notices (§4b).** Derivative works must state what they changed. For a tool
  that produces compliance evidence, whether you are running the original logic or
  someone's fork is a substantive question, not a formality.
- **Permissive, not copyleft.** Self-hosting against your own tenant (Act 4) has to be
  frictionless, including commercially. Reciprocal terms would deter exactly the adoption
  this project exists to demonstrate.

## Rejected

- **MIT.** Shorter and simpler, and that brevity is a real advantage. Rejected because it
  is **silent on patents** — no express grant, no retaliation clause, so patent risk is
  left to implication. For security tooling aimed at corporate users, an express grant is
  worth the extra length. This was the closest call of the set.
- **BSD-3-Clause.** Same patent silence as MIT, plus a non-endorsement clause that adds
  nothing here.
- **GPL-3.0 / AGPL-3.0.** Strong copyleft obstructs the self-hosting story: an
  organization running this against its own tenant should not have to reason about
  whether internal modifications trigger distribution obligations. AGPL would be actively
  hostile to the intended use.
- **No license.** Default copyright means nobody may legally reuse the work, which
  contradicts calling the project open source.

## Consequences

- Contributions are inbound-licensed under Apache 2.0 automatically (§5). No CLA is
  planned; adopting one would need a new record.
- Per-file license headers are optional under this license and are **not** being added.
  `LICENSE` plus the README section is the notice.
- **No `NOTICE` file exists, deliberately.** Under §4(d) a `NOTICE` file creates a
  permanent obligation on every downstream redistributor to reproduce it. That is an
  ongoing cost with no current benefit; adding one later is a decision, not an oversight.
- The license text must stay byte-identical to canonical apart from the copyright line.
  If it ever needs re-fetching, download it rather than reconstructing it by hand.
