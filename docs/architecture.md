# Architecture (planned)

_Status: proposed, 2026-12-10 (D-39 connectors; D-40 and D-29's update: the engine comes first). Nothing here is decided until the Android kickoff, after Forge 1.0 on iOS (D-29); the app's order is re-checked at G1. The source for everything shared is `forge` `docs/platforms.md`; this page only says how the Android app would use it. Spike S13 (`forge` `docs/roadmap.md`) decides the open choices._

## Stack (proposed)
- **Kotlin, Jetpack Compose, Material 3** (adaptive scaffolds). Coroutines and Flow for state.
- **Device floor (proposed in `forge`):** flagship-class chips from 2023 on with at least 8 GB of RAM. Measured with the shared slicing fixtures before it's final.
- **Build:** Gradle with version catalogs; one app module plus feature and core modules once there's code.

## What comes from where
| Need | Source | How |
|---|---|---|
| Design tokens (colors, spacing, type roles, motion, layout classes, G-code feature colors) | `design/tokens/` (DTCG JSON; in `forge-ios` today, moving with the shared pieces) | Generated into Kotlin from a tagged release |
| Domain icons (nozzle, bed, spool, layers…) | `design/icons/` (SVG; same) | Exported as vector drawables; generic chrome uses Material Symbols |
| Strings | The String Catalog (in `forge-ios` now, moving to `forge`) | Exported to `strings.xml` per language |
| File formats (`forge.json`, `slice.json`, hardware snapshots) | `spec/` (JSON Schemas + examples; in `forge-ios` today, moving to `forge` when Android starts, D-35) | Kotlin models validated against the same examples in tests |
| Domain logic (`ForgeCore`, `PrinterKit` connectors and capabilities, `ProjectFormat`) | The portable Swift packages (in `forge-ios/Packages/` today; PrinterKit is published as its own library once its connector refactor lands, D-35) | **Option A:** the same Swift packages through the Swift SDK for Android (swift-java/JNI). **Option B:** Kotlin ports that pass the shared test vectors. Spike S13 decides |
| Slicing | SlicerKit's **Android AAR from Maven Central** (Kotlin API; OrcaSlicer first), published right after G1 (D-40), long before this app starts | The AAR carries per-ABI `.so` files (arm64-v8a; x86_64 for the emulator) built from OrcaCore's Android archive behind the same C interface (`abi/sk_engine.h`), with 16 KB page alignment, which Google Play requires for apps targeting Android 15 and later. SlicerKit's core is built with the Swift SDK for Android at the same time. When the app starts, only the UI is new |
| 3D canvas and G-code preview | Same preview data and feature-color tokens | A native renderer (Filament or Vulkan); same camera and gesture spec as iOS |
| Printer | Connectors and capabilities, the same model as iOS (D-39): tier 0 export (Storage Access Framework, share sheet), tier 1 network connectors (Moonraker, OctoPrint, PrusaLink, Elegoo SDCP, Bambu LAN Developer Mode opt-in), tier 2 **USB serial over OTG**, tier 3 a Pi with Klipper as an upgrade | PrinterKit's connectors (Option A) or Kotlin ports; either way they pass PrinterKit's printer conformance kit (recorded sessions per connector) |

## Android-specific
- **Long slices:** the engine runs in a separate process (`android:process`), so an engine crash or a memory kill doesn't take the UI down; user-started slices run as a foreground service with a progress notification.
- **Projects storage:** the Storage Access Framework for a folder the person picks (the Android counterpart of iOS's security-scoped bookmark), with an app-private fallback. Never moves, renames, or deletes the person's files (D-12).
- **Scanning:** no Object Capture on Android; options (ARCore depth, photo capture with reconstruction on the hub or a computer) are open and decided with Phase 4's results on iOS.
- **On-device design help:** Gemini Nano through Android's on-device AI APIs is the counterpart of Apple's Foundation Models; templates and parameters (`DesignKit`'s schemas) are shared. Open.
- **USB serial (D-39 tier 2, Android first):** a Marlin printer plugged in over USB OTG, driven by a serial connector with [usb-serial-for-android](https://github.com/mik3y/usb-serial-for-android) (MIT, compatible with D-23; check the version at kickoff). It streams G-code line by line, so it needs a foreground service and its own conformance recordings; its capabilities (no webcam, no immediate E-stop unless the firmware offers one) shape the Printer destination and the preflight (D-17). Android has this and iOS doesn't, which is one reason to re-check the app order at G1 (D-29's update).
- **Secrets:** Android Keystore for printer credentials (Moonraker and OctoPrint keys); no catalogue or model API keys in the app.

## Open questions (for the Android kickoff)
1. Swift SDK for Android for the portable logic, or Kotlin ports (S13)?
2. Search as a destination or a search bar (`docs/app-structure.md`)?
3. Minimum Android version and device floor, from measurements.
4. Scanning approach on Android.
5. Distribution: Play Store, F-Droid, or direct APKs (AGPL source availability either way).
6. App order (D-29's update): with the engine AAR out after G1, one stale Android slicer (SliceBeam) and USB serial, should the Android app start earlier? Re-checked at G1.
