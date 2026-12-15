# INSP-013 — Include element geometry, viewport, and color metadata in copied snapshots

- **Status:** NEW (2026-12-15)
- **Created:** 2026-12-15
- **Related:** none
- **Repo:** html-inspector (`~/dev/html-inspector`), branch main
- **Owns:** `inspector/src/inspector.js`, `inspector/test/protocol.test.js`, `inspector/test/ui.spec.js`, generated `registry/` + `extension/vendor/` (via `node scripts/publish-inspector.cjs --write` + `node extension/tools/sync-vendor.mjs`)
- **Must not touch:** `menu-dashboard/` (consumer repo)

## Summary

`buildPayload(el)` in `inspector/src/inspector.js` currently copies `URL:`, `Path:`, optional `Context:` / `Evidence:` islands, and `HTML:`. It omits rendered geometry and color information, so an agent reading a pasted inspection cannot tell where the element sits in the viewport, how big it is, or what foreground/background colors are actually painted. Add a compact `Layout:` (or `Geometry:` / `Colors:`) section before `HTML:` with element rect, viewport size, scroll offset, and computed colors (no full CSS rule dump).

```text
URL: https://...
Path: ...
Context: ...        (if present)
Captured: ...       (if present)
Evidence: ...       (if present)
Layout:
  rect: 120,480 180×28          (rounded getBoundingClientRect: left,top width×height)
  viewport: 390×844 scroll 0,120
  color: rgb(201, 212, 224) on rgb(18, 22, 28)   (element color + effective background / page bg)
HTML:
<...>
```

## Where to look

- `inspector/src/inspector.js` — `buildPayload(el)` (around line 881) and `parseSnapshot()` (so `Layout:` stays before `HTML:` and never breaks snapshot parsing).
- `inspector/test/protocol.test.js` — pure protocol/parser unit tests for `buildPayload` and `parseSnapshot`.
- `inspector/test/ui.spec.js` — Playwright UI spec verifying picked snapshot text.
- `scripts/publish-inspector.cjs` & `extension/tools/sync-vendor.mjs` — regenerate `registry/` and `extension/vendor/` after `inspector/src/` changes (`AGENTS.md` invariant).

## Acceptance criteria

- [ ] `buildPayload(el)` emits a compact `Layout:` block before `HTML:` with `rect` (`left,top width×height` from `getBoundingClientRect()`), `viewport` (`innerWidth×innerHeight` + `scrollX,scrollY`), and computed `color` / `backgroundColor` + page background (`body` / `html` `backgroundColor`) — no CSS rule dump.
- [ ] `parseSnapshot()` continues to parse `URL:`, `Path:`, `Context:`, `Captured:`, `Evidence:`, and `HTML:` cleanly with the new block present.
- [ ] `node scripts/publish-inspector.cjs --write` and `node extension/tools/sync-vendor.mjs` are run so `registry/` and `extension/vendor/` stay in sync.
- [ ] `protocol.test.js` and `ui.spec.js` cover the new `Layout:` fields and pass.

## Deterministic check

```bash
node --test inspector/test/protocol.test.js
```
