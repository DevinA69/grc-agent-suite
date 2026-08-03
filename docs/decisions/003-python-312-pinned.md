# 003 — Python 3.12 pinned for the whole project

- **Status:** Accepted
- **Date:** 2026-08-02
- **Supersedes:** none

## Decision

The project targets Python 3.12 exclusively, via the repo-local `.venv` created with
`py -3.12 -m venv .venv`. `.python-version` pins `3.12`. No other interpreter is used for
any part of the project — agent, evals, or tooling.

## Reasoning

- **garak sets the ceiling.** garak (Act 2 red-teaming) supports Python 3.10–3.12 and does
  not support 3.13 or 3.14. Red-teaming is not an optional add-on here; Act 2 is half the
  project's thesis, so the tool that performs it constrains the runtime.
- **3.12 over 3.10/3.11.** It is the newest version inside garak's supported range, so it
  buys the longest runway before this pin needs revisiting, and avoids adopting an
  interpreter already near end of security support.
- **The machine makes accidents likely.** This machine has 3.11, 3.13, and 3.14 installed,
  and **3.14 is the `py` launcher default**. A bare `python` or `py` silently selects an
  unsupported interpreter. The pin needs to be explicit and enforced, not assumed.

## Rejected

- **Run on 3.13/3.14 and isolate garak in its own 3.12 venv.** Two interpreters means
  evals and red-team runs execute against different runtimes than the agent, so a
  version-dependent bug could pass one and fail the other. Split toolchains also
  complicate the recovery runbook and CI matrix for no benefit.
- **Drop garak, use only hand-written injection tests.** Hand-written tests only find
  attacks already imagined. A generated probe suite is the difference between "I tested my
  agent" and "I tested my agent systematically," which is the Act 2 claim.
- **Leave the version unpinned and use whatever is current.** Guarantees a future session
  creates the venv from 3.14 by accident and burns time diagnosing garak install failures.

## Consequences

- CI pins 3.12. A version bump is a new decision record, not a config edit.
- garak's supported range should be re-verified against its current docs when it is
  actually installed in Act 2; if the ceiling has moved, supersede this record.
- Python 3.12 reaches end of security support in October 2028. Revisit well before then.
