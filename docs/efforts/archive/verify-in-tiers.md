# Effort — Verify in tiers: `scripts/verify`

**Status:** Ready · **Summary:** A new `scripts/verify` lets the architect's review read the run record and puts Urbane
in jon-platform's nightly run on the mini. Urbane has one app target and no app tests, so both tiers run
`scripts/check-drift.sh`. No app code changes.

**Implements:** jon-platform [`docs/efforts/archive/verify-in-tiers.md`](https://github.com/jonphillips/jon-platform/blob/main/docs/efforts/archive/verify-in-tiers.md)
D1, and jon-platform `docs/ios/drift-control.md` § An app's `scripts/verify`. Branch `effort/verify-in-tiers`. One PR.
Queued after [one-sync-engine-available](one-sync-engine-available.md), which makes the app target compile again.
**Model:** Bright Lights' `scripts/verify` and `scripts/tests/verify.sh`.

## Why

The architect's review now reads `ran --required` instead of rerunning (jon-platform #369), and the night on the mini
runs every opted-in app's `scripts/verify --full` on `main`. Both need a `scripts/verify`. Urbane's app target was
broken from 2026-12-06 until the brief ahead of this one; a nightly run would have flagged it the next morning.

## Decisions pinned in this plan

1. **`scripts/verify` follows the drift-control contract.** `--list [<base>]` prints one command per line, exactly
   as `quiet-run` records it; it accepts a base (merge base with `origin/main` by default) even though the list
   doesn't depend on it yet. Without `--list`, it runs the list through `quiet-run` and stops at the first failure.
   The list is `scripts/check-drift.sh`, for any diff, and for `--full [--list]`.
2. **`docs/verification.md`:** § The gate names `scripts/verify` as the entry point before ready, `ran --required`
   as the record closeout checks, and `scripts/verify --full` as the nightly run's. Remove "M1 · S1 creates the
   script; until it exists…": it exists.

## Tests

`scripts/tests/verify.sh`, bash 3.2-safe. In a fixture git repo with an `origin/main`, `scripts/verify --list` prints
only `scripts/check-drift.sh` for a docs-only change and for an `Urbane/` change, and `--full --list` prints the same.
An unknown option exits nonzero.

## Done when

`scripts/tests/verify.sh` passes under both bashes, `scripts/verify` passes, and `ran --required` lists its command as
passed. No device gate.

**After merge (architect):** add `urbane` to jon-platform's `machine/nightly-verify.conf`.
