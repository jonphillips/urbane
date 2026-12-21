# Efforts

Briefs for work outside the milestone arc (jon-platform ADR-0005 D4), handed to the executor through
`docs/NEXT_UP.md`. The root holds only live briefs, and a brief's location is its status (ADR-0005 D10).
Finished and parked briefs move to [archive/](archive/) with `jon-platform/scripts/archive-brief`.

## Live
- [one-sync-engine-available.md](one-sync-engine-available.md) — **Ready** · Urbane uses CloudSyncKit's
  `syncEngineAvailable` and deletes its own, so the app target compiles again (broken since 2026-12-06).
- [verify-in-tiers.md](verify-in-tiers.md) — **Ready** · A `scripts/verify` that runs `check-drift.sh`, so the review
  reads the run record and jon-platform's nightly run covers Urbane.
