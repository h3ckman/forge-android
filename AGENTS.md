# Agent guide: forge-android

Instructions for every agent in the Android app repo. The plan for every Thingforge repo lives in `../forge/docs/`; this file covers what's specific to Android.

## Status
Planned, after Thingforge 1.0 on iOS (D-29; the order is re-checked at G1, D-29's 2026-12-10 update). The engine comes first, as SlicerKit's Android AAR right after G1 (D-40), built in SlicerKit, not here. **No Android code before the Android kickoff.** Until then this repo holds docs only; keep them in step with `forge` and `forge-ios` when shared decisions change.

## Start of every session
- Start sessions here. Read `../forge` (plus `../forge-ios` to compare screens, `../SlicerKit` for engine work) by path; changes in those repos run in a session there (forge D-02).
- **Start with the kickoff steps** in `../forge/.claude/skills/kickoff/SKILL.md` (in Claude Code, `/kickoff`): read the docs, check them against this machine, and write your reading, plan and doubts before changing anything.
- **Session rules are forge's kit** (forge D-66): this repo's `.agents/rules/`, written by a kit release; read the ones that apply before you act (Claude Code loads them through `.claude/rules/` links). Track work with the `track-work` skill and forge's `tools/github/track.py`.
- Read first: `../forge/docs/decisions/README.md` (D-29, D-33, D-35, D-36, D-39, D-40), `../forge/docs/platforms.md`, `docs/app-structure.md`, `docs/architecture.md`.

## Working agreements
- **Use as much or as little as you want (D-36):** each destination and feature works alone and in any combination; no printer needed for Discover, slicing, or scanning; printers come through connectors and capabilities (D-39), including USB serial over OTG, and a Pi with Klipper is never required. Test every feature with the others absent.
- **Native on Android, same product (D-29):** Compose and Material 3 components, navigation, gestures, and system surfaces; the same sections, words, flows, files, tokens, and slicing results as iOS. Generic chrome uses Material Symbols; domain icons come from the shared `design/icons/` (in `forge-ios` until Android starts).
- **Look around before designing:** before a screen or control, review how other apps handle it on the web and mobile (including the Android versions of Mobileraker, OctoApp, Bambu Handy) and record what we take in `../forge/docs/research/ux-landscape.md`.
- **Layout by window size class** (compact / medium / expanded / large, the same dp breakpoints as iOS), never by device type.
- **Shared things change at their source first:** schemas, tokens, strings, PrinterKit's connectors and conformance kit (in `forge-ios` today; `forge` or their own repos once Android starts, D-35). Then this app moves its pin.
- **Track the work in GitHub (D-37, `forge` `docs/guides/github.md`):** every chunk of work has an issue in the repo where it lands (template, labels, milestone, the "Forge" Project), opened or found before the work starts. Commit messages reference it (`Refs h3ckman/<repo>#N`; `Fixes …` when it's done), any decision links it, and it closes with a short outcome comment (what changed, what we learned, follow-ups). Commits, issues, PRs and docs tell the same story; there is no session log (forge D-46). Do it with `~/Development/forge/tools/github/track.py` (open, start, note, close); Claude's `track-work` skill has the steps and the formats. Push branches as `feat/…`, `fix/…`, `docs/…`, `chore/…` (Conventional Commits types) and merge with the PR title as the subject, never the branch name.
- **Release note in every PR (forge D-57, forge `docs/guides/releases.md`):** fill the PR template's `release-note` block with one line per change for the people who use it (`New:`, `Improved:`, `Fixed:` or `Under the hood:`), or `none`. The required `release-note / check` enforces it; release notes are built from these lines with forge's `tools/release/notes.py`.
- **Keep the repos in sync:** when a change here affects another repo (forge, forge-ios, forge-android, SlicerKit, sampo-3d: docs, decisions, paths, shared settings), update that repo in the same session and say so in the issue's closing comment.
- **Decisions** are kept in `forge` (`../forge/docs/decisions/`). This repo's next work is in `docs/roadmap.md` (forge's roadmap holds the cross-repo gates). No session log (forge D-46): what a session learned and its cross-repo notes go in the issue's closing comment (`track.py close`), version bumps in the PR's release note, open questions in issues. Docs follow forge's layout and templates (D-46, `../forge/docs/README.md`).
- **Docs pass:** End every session with a docs pass on what you touched (D-46): status lines, links, finished plans to `docs/plans/done/`. The pre-commit hook runs `scripts/check.sh --staged` (the docs check, gitleaks and the parse checks) before every commit (`.githooks/pre-commit`, which Claude Code's `session-start` hook turns on; other agents run `git config core.hooksPath .githooks` once per checkout; the docs check needs forge cloned beside this repo): broken links and merge markers block the commit; read its warnings (related docs, status, drift) and fix what applies.
- **Releases (Alex, 2026-12-11):** library and asset releases are routine: SlicerKit, sampo-3d, OrcaCore cores, engine and Rust binaries, the AI model and other GitHub release assets. Publish them without asking once their tests pass. Ask Alex before anything that ships an app to the public: App Store, TestFlight or Google Play builds and submissions, store listings, public app downloads, and announcements.
- **Business detail stays private** (forge docs rule 11): pricing, paid plans, partners, detailed rollout and launch timing, legal work and the pitch kit go in the private `forge-business` repo (`~/Development/forge-business`); docs, issues, PRs and commits here may name it but never quote it.
- **Ask Alex before:** anything that moves the printer or starts a print, editing printer config on the real printer, flashing firmware, spending on paid APIs, creating repos, Google Play builds or submissions (library releases are routine, see Releases), or contacting upstream maintainers.

## Commands
- The repo check: `scripts/check.sh` for the whole branch, `--staged` for what the pre-commit hook runs, `--all` for every file. Claude Code's Stop hook runs it before a session finishes. It's a copy of forge's `tools/claude/check.sh` (forge `docs/guides/claude-config.md`).

## Hard constraints
- **Commercial option (D-38):** this app might be sold later (never SlicerKit); outside contributions need the CLA (D-23).
- **License (D-23):** AGPL-3.0 (the app will link SlicerKit's AGPL engines), public repo. Check the license of every new dependency, snippet, asset, or model against D-23 before it lands; every source file starts with its SPDX line.
- **Commits carry no Claude attribution:** no `Co-Authored-By: Claude` trailer or similar lines in commit messages or PR descriptions (Alex, 2026-12-09).
- **Public-repo hygiene:** never commit secrets (API keys, keystores, `google-services.json` with keys, Moonraker keys), signing configs, or personal network details (tailnet names, LAN ranges, IPs).
- **Units/axes:** millimeters and Z-up internally.

- **Comments in code say how it is and why, or nothing.** No history, status, plans or "changed from X" notes in functional code: those belong in commits, issues, `docs/plans/` and decisions. A comment may link the issue or decision that explains a non-obvious *why*.
