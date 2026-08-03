# 001 — Public dashboard replays captured runs; no live agent execution

- **Status:** Accepted
- **Date:** 2026-08-02
- **Supersedes:** none

## Decision

The public dashboard (Act 4) is a static site that replays agent runs from JSON exported
ahead of time. Public visitors cannot trigger agent execution, cannot supply input to the
agent, and cannot reach Microsoft Graph. No credential of any kind is present in the
deployed artifact or reachable from it.

## Reasoning

- A publicly reachable agent endpoint is an open prompt-injection target. Act 2 exists to
  demonstrate that this agent *can* be attacked; standing up a live instance invites
  strangers to attempt it against a real tenant instead of against a controlled harness.
- A live demo requires a credential in the serving path. A static replay has no
  credential to steal, so the entire class of key-exfiltration attacks is designed out
  rather than mitigated.
- Live execution means per-visitor Graph calls and LLM tokens — unbounded cost exposed to
  anonymous users, with rate limiting as the only control.
- Replay is deterministic. A reviewer sees exactly the run described in the writeup,
  which is the point of a portfolio artifact.

## Rejected

- **Live agent behind rate limiting and a WAF.** Cost and injection surface both remain;
  the controls mitigate rather than eliminate. More moving parts, strictly worse security
  posture, no added narrative value.
- **Live agent against a disposable tenant.** Still needs a credential in the serving path
  and still burns tokens per visitor. The synthetic tenant is already the demo data;
  running it live adds risk without adding information.
- **Serverless function invoked per visit.** Same credential and cost problems, plus an
  AWS execution role reachable from the public internet.

## Consequences

- Captured runs must be regenerated when agent behavior changes, or the dashboard drifts
  from the code. Export is a build step, not a manual copy.
- Exported run JSON is repo-visible output and is held to the same scrubbing standard as
  every other artifact: synthetic identifiers only.
- "Why isn't this live?" is a predictable question from reviewers. It is answered by
  linking this record — the absence of a live demo is the security argument, not a gap.
