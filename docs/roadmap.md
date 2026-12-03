# Viewportable Roadmap

Last updated: 2026-09-21

The roadmap is ordered by product value and architectural leverage, not by feature count.

## Now: establish reusable product seams

- [x] Keep device data separate from Electron.
- [x] Keep scale calculations pure.
- [x] Introduce `src/core/board.ts` as the single source of truth for board selection and reconcile rules.
- [ ] Move workspace/preset state transitions into core.
- [x] Move layout decisions into a pure core layout module.
- [x] Define normalized scroll-sync semantics in pure core before wiring Electron events.
- [ ] Keep React components dependent on core/protocol, never Electron APIs directly.
- [ ] Reduce `ViewportManager` to orchestration + WebContentsView/CDP lifecycle.

Exit criterion: board selection, ordering, scaling and sync state can be tested without React, Electron, DOM or IPC.

## Next: make the Device Board feel native

- [ ] Correct partially visible viewport behavior. Current safety behavior hides native content and shows an explicit reveal hint; true clipped native rendering still needs a dedicated solution.
- [x] Add horizontal scroll snapping.
- [x] Coalesce native viewport layout updates to one commit per frame and skip unchanged bounds/CDP metrics.
- [x] Send one transactional board-layout snapshot from React to Electron instead of per-card bounds IPC.
- [x] Route horizontal trackpad / Shift+wheel gestures over native viewports to the Device Board while preserving vertical page scroll.
- [x] Define scroll zones explicitly: native webpage scroll stays local; shell/gutters drive global scrolling only when Sync Scroll is enabled.
- [ ] Preserve selected/revealed device during board changes.
- [ ] Add clear loading/error states per viewport.
- [ ] Add keyboard navigation across devices.
- [ ] Keep off-screen native views resource-aware without corrupting board state.

## Next: synchronized interaction

First vertical slice:

- [x] `Sync scroll` toggle.
- [x] Synchronize document scroll by normalized progress.
- [x] Prevent feedback loops.
- [x] Handle different document heights.
- [x] Add deterministic integration coverage for sync-on and sync-off behavior.
- [x] Make Sync Scroll shell-driven: vertical wheel/trackpad outside native webpages scrolls all viewports together, while scrolling inside a webpage stays local.

Then:

- [ ] Click sync.
- [ ] Input/form sync with safety rules.
- [ ] Hover/focus sync.
- [ ] Configurable navigation sync.

## Device workflow

- [ ] Custom viewport: width, height, DPR.
- [ ] Portrait/landscape rotate.
- [ ] Reorder devices.
- [ ] Favorites.
- [ ] Named board presets: Mobile, Tablet, Smoke, custom project sets.
- [ ] Persist ordering and preset selection.

## Truthful scale

- [x] Fit.
- [x] Proportional.
- [ ] True 1:1 mode.
- [ ] Per-display calibration using a known physical object/card.
- [ ] Calibration persistence.
- [ ] Display-change handling.
- [ ] Explain logical CSS size vs rendered size vs physical size in UI.

## Responsive diagnostics

The **Viewportable Engine** is maintained in the separate [viewportable/engine](https://github.com/viewportable/engine) repository. Keep it as a headless diagnostics layer rather than coupling detector logic to the Electron host. Desktop will consume the version-pinned `@viewportable/engine` library once package extraction is complete; this is not an existing dependency. See the [accepted distribution ADR](https://github.com/viewportable/engine/blob/main/docs/adr/0003-unified-product-distribution.md).

The desktop application should become a consumer of stable Engine request/finding contracts. Engine research, ReDeCheck benchmarking, structural detectors and canonical finding semantics remain owned by the Engine repository.

- [ ] Wire the desktop app to the stable Engine scan/finding contract.
- [ ] Isolated-world page probe.
- [ ] Shadow DOM overlay.
- [ ] Overflow detection.
- [ ] Clipping detection.
- [ ] Collision/occlusion detection.
- [ ] Stable finding identity across reruns.
- [ ] Per-device findings.
- [ ] Cross-device summary.
- [ ] Machine-readable diagnostics export.

## Developer tooling

- [ ] Chromium DevTools entry point per viewport.
- [ ] Screenshot single viewport.
- [ ] Screenshot whole board.
- [ ] Record selected viewport.
- [x] Record whole Device Board, including native `WebContentsView` content.
- [x] Recording controls: start/stop, elapsed time, save/export.
- [x] V1 records video only; audio is intentionally excluded.
- [ ] Verify cursor inclusion consistently across macOS, Windows and Linux.
- [ ] Add a recording evidence bundle (`video + session.json`) with device/scale/action timeline.
- [ ] Breakpoint discovery from page CSS.
- [ ] Relevant media/user preference emulation.
- [ ] Network throttling where useful.

## Automation and agents

- [ ] Stable command protocol.
- [ ] CLI/headless board configuration.
- [ ] JSON findings output.
- [ ] Agent-facing commands for open URL, select devices, inspect and capture.
- [ ] CI use case for responsive regressions.

## Package extraction / React merge readiness

Only after internal seams are stable:

```text
apps/desktop
packages/core
packages/react
packages/electron
packages/protocol
```

Extraction is complete when another React application can render and control a board by importing `core` + `react` without importing Electron.

## Product priority rule

Before implementing a feature, ask whether it improves the multi-device testing loop, strengthens truthful comparison, produces deterministic responsive evidence, makes the core more reusable/automatable, or closes a table-stakes competitor gap.
