# INSP-014 — Single-File All-in-One Bundle (`inspector.js` + Inlined CSS) & Artifact/CDN Serving Without Git Pollution

- **Status:** **NEW (2026-12-17)** — filed; awaiting implementation.
- **Created:** 2026-12-17
- **Depends on:** —
- **Related:** INSP-001 (registry/release bootstrap), INSP-012 (release sidecars), DEVBLOG-046 (single-tag embed copy button on blog)
- **Origin-Session:** `antigravity:aca72dcb-f176-4f0b-a267-2f15c44c27b6`
- **Repo:** `311ecode/html-inspector` (`/home/imre/dev/html-inspector`)
- **Owns:**
  - `scripts/publish-inspector.cjs`
  - `scripts/check-inspector-registry.cjs`
  - `.github/workflows/ci.yml` (or new `.github/workflows/pages.yml` / release workflow)
  - `extension/tools/sync-vendor.mjs`
  - `inspector/` build config & `AGENTS.md` (update invariants once git-committed `registry/` is replaced by artifact deploy)
- **Must not touch:** consumer `menu-dashboard` runtime (keep backwards-compatible redirect/shim or coordinated cutover if needed).

---

## Context

Currently `html-inspector` publishes two separate files (`inspector.css` + `inspector.js`) and commits the generated `registry/inspector/` output as tracked text in git. The operator wants:
1. **One all-in-one bundle:** CSS inlined/injected by `inspector.js` so any site embeds HTML Inspector with **one `<script defer src="...">` tag** (no separate `<link rel="stylesheet">` tag).
2. **No compiled artifacts committed into git:** stop polluting the source repo with generated `registry/` builds—build and serve the bundle from CI/GitHub Pages artifacts / GitHub Release assets / CDN (e.g. Pages artifact deployment from tag/main + optional jsDelivr CDN URL) instead of committing compiled output.

## Where to look

- `AGENTS.md` — frozen invariants around `registry/`, `extension/vendor/`, and releases.
- `scripts/publish-inspector.cjs` — builds `inspector.js` + `inspector.css` into `registry/`.
- `.github/workflows/ci.yml` — current CI workflow.
- `extension/tools/sync-vendor.mjs` — syncs extension vendor bundle from the build output.

## Deterministic check

```bash
cd ~/dev/html-inspector && npm test && npm run test:e2e
```
