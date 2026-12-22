# Effort — One `syncEngineAvailable`, CloudSyncKit's

Status: Ready
Summary: Urbane's app target hasn't compiled since 2026-12-06. CloudSyncKit and `UrbaneSchema` both declare `DependencyValues.syncEngineAvailable`, and `SyncAndShareSettings.swift` imports both, so every use is ambiguous. Delete Urbane's copy and use CloudSyncKit's, which has the same values.

Related: jon-platform #254 (CloudSyncKit's suspension controller) · jon-platform #318 (where it surfaced) ·
[Efforts index](../README.md)

## Why

jon-platform #254 (2026-12-06) added a public `syncEngineAvailable` on `DependencyValues` in
`packages/CloudSyncKit/Sources/CloudSyncKit/SyncSuspension.swift:195`, for its `DatabaseSuspensionController`.
Urbane already had its own in `UrbaneLibrary/Sources/UrbaneSchema/UrbaneStorage.swift:66–75`, with the same
live value (`false`) and test value (`true`). Inside `UrbaneSchema`, Swift prefers the module's own declaration,
so `swift test` in `UrbaneLibrary` still passes. The app target imports both modules, so
`Urbane/SyncAndShareSettings.swift:17` and `:85` are ambiguous and the app build fails. Codex found it while
verifying jon-platform #318 on 2026-12-14. It fails on `main` whichever SQLiteData copy is in use.

Jon may mothball Urbane soon. This brief keeps the fix written down so the next dispatch doesn't start on a
broken build.

## Decisions

1. **CloudSyncKit's property is the only one.** In `UrbaneStorage.swift`, delete Urbane's
   `public var syncEngineAvailable` and its `private enum SyncEngineAvailableKey`, and add `import CloudSyncKit`.
   `UrbaneSchema` already depends on CloudSyncKit (`UrbaneLibrary/Package.swift`). The bootstrap lines that set
   it (`$0.syncEngineAvailable = true` / `false`, around lines 44 and 47) stay as written and now set
   CloudSyncKit's key.
2. **Every reader stays as written:** `UrbaneCloudSync.startIfManuallyEnabled` (`UrbaneCloudSync.swift:73`) and
   the two models in `SyncAndShareSettings.swift`. With one declaration, `\.syncEngineAvailable` resolves to
   CloudSyncKit's.
3. **No behavior change.** The values are the same, so this only fixes the compile. A side effect: if Urbane
   adopts `DatabaseSuspensionController` later, it reads the same key the bootstrap sets. Note that in the PR
   body. Don't adopt it here.
4. **Nothing else.** If anything beyond these lines fails to compile, stop and ask in the PR, labelled
   `question-for-architect`.

## Verification

`docs/verification.md`'s gate: `scripts/check-drift.sh`, which runs SwiftLint, `swift test` in `UrbaneLibrary`,
and the app target's `build-for-testing`. The app target's build is the check that matters: it fails on `main`
today and passes after the change. Put both results in the PR body.

## Owed

No device pass: the values and every reader are unchanged.

## After this

`NEXT_UP.md` returns to M1 · S9, "A Tuesday here", as it read before this brief:
**Slices:** M1 · S9; **Briefs:** docs/milestones/M1-browse.md §S9, docs/decisions/0004-words-are-ours.md.
