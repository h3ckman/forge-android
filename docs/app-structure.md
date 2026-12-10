# App structure: navigation and top-level screens (Android)

_Status: proposed, 2026-12-09. The Android counterpart of `forge-ios/docs/app-structure.md`. The plan behind both: `forge-ios` `docs/ios-app.md` (screens and flows), `forge` `docs/ui-design.md` (layout classes, the Workspace), `forge` `docs/platforms.md` (what's shared, what's native), decisions D-29, D-33, D-36. When the two app docs disagree on anything shared (sections, words, flows), fix both in the same change._

## Principle: use what you want (D-36)
Every destination works without the others being set up. Discover, Create, and Projects need no printer; slicing with no printer connected ends in Save or Share instead of Print; the Printer destination needs no projects folder. First run asks "What would you like to do?" (Find a model · Scan something · Slice a file · Connect a printer · Set up everything) and goes straight there.

## Top level
- **`NavigationSuiteScaffold`** (Material 3 adaptive): a navigation bar on compact windows, a navigation rail on medium, a drawer or rail on expanded and wider. Same window size classes as iOS (compact < 600, medium 600–839, expanded 840–1199, large ≥ 1200 dp), from the shared tokens.
- **Destinations:** Discover · Create · Projects · Printer · Search, the same five as iOS (D-33). Open at kickoff: Search as the fifth destination (matching iOS) or as a search bar at the top of Discover and Projects; decide with Material's current guidance and a quick test.
- **Settings:** an action in the top app bar of each destination's root screen (and the foot of the rail or drawer), not a destination. Same contents as iOS.
- **Current print:** a persistent strip above the navigation bar while printing (file, progress, time left, temperatures; tap → Printer), plus Android 16's progress-centric notification outside the app.

| Destination | First version (phase, iOS numbering) |
|---|---|
| **Discover** | Saved + import from a link or the share sheet (1) · Featured with fit and time estimates (after 2b) · Originals (5) · cross-site search (after 1.0) |
| **Create** | Import (1) · Scan (4) · Describe (5) |
| **Projects** | Browse + import (1) · Slice (2b) |
| **Printer** | Phase 1; sections follow the connector's capabilities, down to "export only" (D-39) |
| **Search** | Projects only (1) · plus Discover (after Featured) |

## Platform differences (native on purpose)
| | iOS | Android |
|---|---|---|
| Navigation | Sidebar-adaptable `TabView` | `NavigationSuiteScaffold` |
| Bottom panels | Sheets with detents | Modal and standard bottom sheets |
| Inspector beside the canvas | `.inspector` | Supporting pane (`SupportingPaneScaffold`) |
| Lists → detail | `NavigationSplitView` | `ListDetailPaneScaffold` |
| Back | Swipe from the edge | Predictive back |
| Print progress outside the app | Live Activity | Progress-centric notification (Android 16) |
| Quick actions | Control Center control, App Intents | Quick Settings tile, App Actions |
| Chrome colors | System materials | Dynamic color; brand tokens for content |

## Discover (D-33)
Same rules as iOS: imported models keep source URL, author, and license; licenses show on every card and export; No-Derivatives models stay out of Design; no catalogue-site API keys in the app.
