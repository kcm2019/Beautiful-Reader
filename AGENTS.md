# AGENTS.md — Beautiful Reader

Beautiful Reader is a Firefox + Orion (WebExtension, MV2) reader-mode
extension. One codebase, one `.xpi`, both browsers. Add-on ID
`orion-beautiful-reader@local` is historical and must not change —
existing installs update in place by ID.

## Layout

- `manifest.json` — MV2, non-persistent background (event page;
  WebKit on iOS/iPadOS rejects persistent backgrounds).
- `reader.js` + `reader-core.js` — content scripts (reader UI and
  pure logic core; core has no DOM access and is unit-tested).
- `wallbreaker.js` — document_start DOM-level paywall overlay
  handling.
- `br-background.js`, `update-check.js` — background event-page
  scripts. Every listener must register synchronously at top level;
  state lives in storage, never in memory across wake-ups.
- `popup.html` / `popup.js` — toolbar popup.
- `tests/` — Node suites (harness, e2e-*, test-manifest). Run before
  every release; `tests/test-manifest.js` pins manifest shape and
  version consistency across manifest/package/popup/update-check/
  README.
- `updates.json` — Firefox-style update feed, fetched
  unauthenticated from this public repo. Bump it in the same round
  as any release, with the hosted `.xpi` link.
- `context/` — architecture and design docs; keep current in the
  same round as any change that alters them.

## Compatibility rules

- Firefox and Orion are both first-class. Where a permission is
  dropped by a browser (e.g. `webRequestBlocking` under
  WKWebExtension), degrade gracefully — never hard-fail.
- No build step: plain JS, loadable as-is. The `.xpi` is a zip of
  the runtime files + `icons/`.
- Version lives in manifest.json, package.json, popup.html,
  popup.js, update-check.js, and the README title — bump all.

## Releases

One batched commit per round. Build the `.xpi`, record size +
SHA-256 in the delivery report, update `updates.json` here and
(while old installs still check it) in Orion-Extensions.
