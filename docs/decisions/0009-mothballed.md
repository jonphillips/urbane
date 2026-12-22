# ADR-0009: Urbane is mothballed

*Status: accepted — 2026-12-21.*

## Context

Urbane exists to help find a New York apartment. Jon, 2026-12-21: "We have an apartment in nyc, so we
should really consider urbane mothballed."

## Decision

1. **Nothing is dispatched here.** `NEXT_UP.md` opens `# Next Up — Mothballed` and names the first brief a
   revival would run. The live briefs moved to `docs/efforts/archive/`.
2. **jon-platform's rollouts skip Urbane** (jon-platform `docs/agent-collaboration.md` § Conventions, A
   mothballed app). It isn't kept building against jon-platform's packages, it isn't in the nightly run, and
   `jon-todo` leaves its owed device passes out of the across-all-apps count.
3. **The code, the data and the TestFlight build stay as they are.** Nothing is deleted.

## Consequences

- The app target already fails to compile on `main` (since 2026-12-06), and package changes will add to that.
  Reviving starts with the archived `one-sync-engine-available` brief.
- The sharing seam in jon-platform's `SEAM-LEDGER.md` waited on Urbane's M1 · S8b pass; it now waits on Bright
  Lights' with-Wendy pass.
