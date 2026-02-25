# Drag-and-Drop Multi-Window Upgrade Notes

This document describes the drag-and-drop (DnD) multi-window upgrade implemented in this repo.

## What We Changed

Primary code change:

- `src/features/DragAndDrop.ts`

Main implementation updates:

1. Replaced single global `document` usage with per-window/per-document DnD contexts.
2. Added workspace lifecycle handling for new and closed windows:
   - `workspace.on("window-open", ...)`
   - `workspace.on("window-close", ...)`
3. Created and cleaned up DnD drop-zone DOM elements per `Document`.
4. Registered mouse/keyboard listeners per `Document` instead of only on the main window document.
5. Routed DnD events to the correct window using event document detection.
6. Scoped DnD CSS body classes (`outliner-plugin-dnd`, `outliner-plugin-dragging`) to each window document.
7. Added null-safety guards for editor/view/position/list lookups to prevent edge-case runtime errors.

## Why We Made These Changes

Obsidian pop-out windows run in separate `window`/`document` contexts.

The previous DnD implementation assumed a single global `document` and `document.body`, which caused DnD behavior to fail or become inconsistent in pop-out windows.

This upgrade removes the single-document assumption and makes DnD lifecycle-aware across multiple Obsidian windows.

## New Functionality Unlocked

After this change, DnD is expected to work consistently in:

1. Main workspace window
2. Pop-out windows
3. Multiple pop-out windows open at the same time
4. Open/close/reopen pop-out workflows without duplicate handlers

Additional robustness gains:

1. Listener cleanup when windows close
2. Per-window drag state isolation
3. Reduced chance of cross-window drag interference

## Validation Completed

Automated checks run:

1. `npm run lint`
2. `npm run test:unit` (all suites passed)
3. `npm run build`

Manual validation:

1. DnD behavior was verified interactively in a local test plugin build, including pop-out behavior.

## Scope Intentionally Kept Small

This patch is DnD-only by design.

Other features in the plugin that still use global document/window assumptions (for example IME detector, style/body-class polling, etc.) were not changed in this pass.

## Upstream Contribution Readiness

The implementation was kept focused and minimal to improve reviewability for future upstream contribution.

- Change footprint is limited to DnD logic in one source file.
- No unrelated refactors were introduced.
