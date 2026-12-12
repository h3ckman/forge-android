# Thingforge for Android

The Android app of **[Thingforge](https://thingforge.app)** ("Thingforge: Make It Real"), built on [Forge](https://github.com/h3ckman/forge), the project's internal name for its repos and packages (forge D-58): find a model, or scan or describe one; slice it on the device; print it on your printer at home or away; and keep a record of every version.

> **Status: planned, after Thingforge 1.0 on iPhone and iPad.** No code yet. This repo holds the plan for the Android app so that the iOS work stays port-friendly (decision D-29 in `forge/docs/decisions/README.md`). Everything here is a proposal until the Android kickoff.

**Use as much or as little as you want.** Like the iOS app, each part works on its own: only browse models, only scan, only slice, only control the printer, or any mix. No printer is needed to start (D-36). Printers connect through connectors (D-39): export for any printer, Moonraker, OctoPrint and others over the network, and USB serial for older printers with no network; a Raspberry Pi with Klipper is an upgrade, not a requirement.

## Native, and the same product
Jetpack Compose with Material 3, so it feels like an Android app, not an iPhone app ported over. What carries over from iOS is what people learn: the same sections, words, flows, files, and slicing results.

| Destination | For |
|---|---|
| Discover | Finding something to print: Featured, Thingforge Originals, Saved, import from a link |
| Create | Making something: import, scan, describe a part |
| Projects | Your projects: iterations, slices, print records |
| Printer | Live status, webcam, controls, tunes, files |
| Search | One search over Discover and your projects |

Details: [`docs/app-structure.md`](docs/app-structure.md). How it's built: [`docs/architecture.md`](docs/architecture.md).

## How the repos fit

| Repo | Holds |
|---|---|
| [forge](https://github.com/h3ckman/forge) | The plan for every app, the Raspberry Pi setup, the optional hub |
| [forge-ios](https://github.com/h3ckman/forge-ios) | The iPhone and iPad app (built first), with the portable Swift packages, file-format schemas, and design tokens for now |
| **forge-android** (this repo) | The Android app |
| [SlicerKit](https://github.com/h3ckman/SlicerKit) | Slicing engines (OrcaSlicer, later PrusaSlicer) behind one interface; its Android AAR on Maven Central comes right after G1 (D-40) |

When this app starts, the shared pieces (portable Swift packages, schemas, tokens, strings) move out of `forge-ios` into `forge` or their own repos, and both apps pin tagged releases; slicing comes from SlicerKit's Android AAR. No submodules (D-35).

## Contributing
Ideas and corrections to the plan are welcome as issues. Outside contributions take the Forge CLA: [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License
[AGPL-3.0](LICENSE), like the iOS app, because it will link slicing engines built on libslic3r. Shared packages keep their own licenses (MPL-2.0). The Thingforge and Forge names and the Thingforge icon aren't licensed. Details: D-23 in `forge/docs/decisions/`.
