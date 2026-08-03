# 002 — All Microsoft Graph permissions are read-only

- **Status:** Accepted
- **Date:** 2026-08-02
- **Supersedes:** none

## Decision

Every Graph permission granted to this agent's Entra app registration is read-only. No
`.ReadWrite.` or `.Write.` scope is requested, consented to, or referenced in code, and
the app registration holds no Entra directory role that confers write.

Candidate scope set for the three controls (finalized with the control-test spec):

| Control | Scopes |
|---|---|
| Access reviews / stale accounts | `User.Read.All`, `AuditLog.Read.All` |
| MFA posture | `UserAuthenticationMethod.Read.All`, `Policy.Read.All`, `Reports.Read.All` |
| App permission audit | `Application.Read.All`, `Directory.Read.All` |

## Reasoning

- **The control is the design.** An agent that audits access control must be incapable of
  changing access control. Read-only is not a precaution around the product; it *is* the
  product's central claim, and it has to hold under adversarial testing in Act 2.
- **Blast radius under compromise.** Act 2 assumes prompt injection will sometimes
  succeed. A successful injection against a read-only agent yields at worst a disclosure
  finding. The same injection against a write-capable agent yields tenant modification —
  account creation, MFA removal, consent grants. Read-only converts the worst realistic
  outcome from "attacker persists in the tenant" to "attacker reads synthetic data."
- **Auditor independence.** An evidence collector that can also modify the evidence
  source cannot produce trustworthy evidence. Separation of duties is the reason external
  auditors get read access and nothing else.
- **Consent is visible.** Admin consent for a write scope is a permanent, auditable
  record in the tenant. There is no version of this project where that record should
  exist.

## Rejected

- **Read-write scopes "for remediation."** Auto-remediation is a different product with a
  different risk profile. Combining detection and remediation in one identity destroys
  the separation-of-duties argument that makes the findings credible.
- **Propose-then-apply, gated on human approval.** The approval gate lives in application
  logic, which is exactly the layer Act 2 attacks. A scope that is never granted cannot
  be talked into being used; an approval prompt can be.
- **`Directory.ReadWrite.All` for convenience during development.** Temporary grants
  become permanent. There is no development task here that read scopes cannot serve.

## Consequences

- Any finding the agent produces is advisory. Remediation is a human action outside this
  system, which is stated plainly in the output.
- If a control test appears to need write access, the test design is wrong. Stop and
  redesign rather than widen scope.
- Scope grants are reviewed at each app-registration change and asserted in the eval
  suite, so a widened scope fails CI rather than shipping quietly.
