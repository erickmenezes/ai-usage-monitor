# Design: native macOS widget (Notification Center + desktop)

Status: **proposed, not started.** This captures the plan so it can be picked up later.

## Context

The macOS surface today is a Tauri menu-bar app (`widget/`): a borderless
always-on-top window, revealed by a tray click, that polls the native Rust
collector every 60s. It works, but it is not a *macOS widget* in the platform
sense — nothing appears in Notification Center or on the desktop, where a
glanceable quota readout would be most useful.

The goal is a real WidgetKit widget showing the per-provider gauges (Claude,
Codex, Cursor) in Notification Center and on the desktop, kept current without
opening anything.

## Reality check: what a macOS widget is

A Notification Center / desktop widget is **WidgetKit + SwiftUI**, built as a
native app **extension** embedded in a host app. There is no Tauri or web path
to one — Tauri cannot emit a WidgetKit extension. So this is a **new native
surface in Swift**, not an extension of the existing web frontend.

Three platform constraints drive the whole design:

1. **Widgets do not run continuously.** A widget is timeline-based: it hands the
   system future snapshots (`TimelineProvider`) and the system refreshes on a
   *budget* (roughly a few dozen times a day), not on a schedule you control.
   You cannot drive live OAuth refresh + multi-provider fetch off the widget's
   own cadence.
2. **Widgets are sandboxed.** The extension can only read from a shared **App
   Group** container, not arbitrary paths like `~/.config/ai-usage-monitor/`.
3. **The host app is mandatory.** A widget extension must ship inside a
   containing macOS app bundle.

## Prerequisites (hard gates)

- **Full Xcode** (`Xcode.app`, ~7GB from the App Store). Command Line Tools
  alone cannot build a widget extension — the extension is an app-extension
  target with its own signing and entitlements that need Xcode's build system.
  Swift the compiler is already present; that is not sufficient.
- **App Group entitlement** (e.g. `group.dev.erickmenezes.ai-usage`), which
  needs an Apple ID team registered. A free Apple ID works for local-only use
  with automatic signing; **distribution** would need a paid developer account.

## Architecture

Decision (from planning): a **WidgetKit widget** fed by a **background helper +
cache**, rather than the widget fetching directly.

```
┌─ Swift app (accessory, background — no Dock icon) ─┐
│  timer every 60s:                                  │
│    1. run  ai-usage-widget --probe   (subprocess)  │  ← reuses the existing Rust binary
│    2. write usage.json → App Group container       │
│    3. WidgetCenter.shared.reloadAllTimelines()     │
└────────────────────────────────────────────────────┘
                     │  App Group container
                     ▼
┌─ Widget extension (WidgetKit + SwiftUI) ───────────┐
│  TimelineProvider: read usage.json (file, fast)    │
│  Views: .systemSmall / .systemMedium gauge list    │
└────────────────────────────────────────────────────┘
```

### Components

- **Accessory host app (Swift/SwiftUI).** Runs in the background with no Dock
  icon (`NSApplication` accessory / `LSUIElement`), mirroring the current Tauri
  app's role. On a 60s timer it: (1) runs the collector, (2) writes the JSON to
  the App Group container, (3) calls `WidgetCenter.shared.reloadAllTimelines()`.
  It also declares the App Group entitlement that creates the container.
- **Widget extension (WidgetKit).** A `TimelineProvider` that simply reads
  `usage.json` from the container — a fast file read, no network, no budget
  pressure — plus SwiftUI views for the `.systemSmall` and `.systemMedium`
  families. Decodes the `Provider`/`Meter` JSON.
- **Rust collector — reused as-is.** Invoked as a **subprocess**; its existing
  `--probe` already prints the exact JSON. At most add an `--output <path>`
  convenience flag. No code rewrite.

### Two decisions that shaped this

- **No Rust FFI needed.** FFI (compiling the collector as a `cdylib` and calling
  it from Swift) was considered, but the caching-helper model makes it
  unnecessary: the helper just runs the shipped binary as a subprocess and
  redirects `--probe`. FFI stays available as a later polish (avoids a second
  process, cleaner bundling) but is not required to ship.
- **The helper is a Swift app, not a bare LaunchAgent.** Pushing fresh data
  promptly needs `WidgetCenter.reloadAllTimelines()`, and that call must come
  from an App-Group-aware app, not a plain launchd job. So the "helper" and the
  widget host collapse into one accessory app — which conveniently matches what
  the current Tauri app already is (background, no Dock icon), with its job
  changed from "draw a window" to "feed the widget."

## Contract to keep in sync

The widget's Swift `Codable` structs are a **third** mirror of `Provider` /
`Meter`, after the Python (`cli/usage_monitor.py`) and Rust
(`widget/src-tauri/src/collector/mod.rs`) implementations. When the shape of
`Provider`/`Meter` or the user-visible labels/`details` change, this becomes a
third place to update. Add it to the "two implementations of the same contract"
note in `CLAUDE.md` when the widget lands.

## Milestones

1. **Install Xcode.** Create an Xcode project with an accessory app target + a
   widget extension target; wire up the App Group (`group.dev.erickmenezes.ai-usage`).
   This is the fiddly signing/entitlement step.
2. **Prove the data path.** Helper timer → shell out to the existing binary →
   write `usage.json` to the container → widget reads it and renders a static
   gauge list. **Real data on screen is the milestone.**
3. **SwiftUI gauge views** for the small/medium families — port the visual
   language from `widget/src/main.js` (per-provider colors in `ACCENT`, the
   `meterColor` thresholds, the bar fills).
4. **Later, optional.** Interactive refresh via App Intents; `.systemLarge`; and
   the consolidation decision below.

## Open decisions (defer until build time)

- **Coexistence with Tauri.** Cleanest long-term is a single native Swift app
  providing both the menu-bar panel *and* hosting the widget, retiring the Tauri
  app on macOS — but that is a bigger lift. Low-risk start: a standalone widget
  app alongside the existing Tauri one, consolidate later.
- **Signing scope.** Local-only use is fine on a free Apple ID with automatic
  signing. Distribution (notarized `.app`/`.dmg` with a widget extension) needs
  a paid developer account.

## References

- Existing collector (reused verbatim): `widget/src-tauri/src/collector/` —
  `collect_all() -> Vec<Provider>`, fully Tauri-free; `--probe` prints the JSON.
- Visual language to port: `widget/src/main.js` (`ACCENT`, `meterColor`, the bar
  rendering) and the screenshots in `docs/widget.png`, `docs/widget-desktop.png`.
- Apple: WidgetKit, `TimelineProvider`, `WidgetCenter`, App Groups, App Intents
  (for interactive widgets, macOS 14+).
