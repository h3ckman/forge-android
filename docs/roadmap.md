# Roadmap

**Status:** docs only until the Android kickoff, after Forge 1.0 on iOS (D-29; the order is re-checked at G1). The engine comes first, as SlicerKit's Android AAR right after G1 (D-40), built in SlicerKit. The gates and the shared order of work: forge [`docs/roadmap.md`](https://github.com/h3ckman/forge/blob/main/docs/roadmap.md) (*Later: Android and the web apps*).

## Before the kickoff
- [ ] Keep `app-structure.md` and `architecture.md` in step with forge and forge-ios when shared decisions change (D-29, D-33, D-39, D-40)
- [ ] Spike S13: forge's portable packages on the Swift SDK for Android; one screen with Skip ([h3ckman/forge-android#1](https://github.com/h3ckman/forge-android/issues/1))

## At the kickoff
- [ ] Decide the shared-logic route (Option A Swift packages or Option B Kotlin ports, `architecture.md`) from S13
- [ ] Gradle project, CI, licence headers, the CLA check (D-23)
- [ ] Use the SlicerKit AAR pinned to a release; the shared schemas, tokens and strings from their sources
