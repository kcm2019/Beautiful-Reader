# Architecture

Beautiful Reader is a Manifest V2 WebExtension serving Firefox
(desktop/Android) and Orion (iOS/iPadOS/macOS) from one codebase,
plus other WebExtension hosts (e.g. Navi/WKWebExtension).

## Pieces

- **Content scripts** (`wallbreaker.js`, then `reader-core.js` +
  `reader.js`, all_frames false, document_start, `<all_urls>`):
  wallbreaker handles paywall overlays at DOM level; reader-core
  is the pure, DOM-free logic (extraction helpers, typography,
  stitching math) shared with the Node tests; reader.js builds
  the reader overlay UI, image viewer, settings sheet, library.
- **Background event page** (`update-check.js`, `br-background.js`,
  `persistent: false`): message/port hub, access-helper fetches
  for supported sites, wall-host request cancelling via
  `webRequestBlocking` where granted, and the update checker.
  Listeners register synchronously at top level; all state is in
  `storage` so the page can be torn down between events (required
  by WebKit on iOS/iPadOS).
- **Popup** (`popup.html`/`popup.js`): per-site controls, library,
  update status.
- **Update feed** (`updates.json` in this repo): Firefox-style
  `{addons:{<id>:{updates:[{version,update_link}]}}}`. The
  extension cannot self-install; the popup/reader menu offer the
  `.xpi` link and the user installs from file.

## Compatibility seams

- `webRequestBlocking`: granted in Firefox/Orion; dropped under
  WKWebExtension — network-layer wall-host cancel is skipped
  there, DOM wallbreaker still runs. Registration is defensive.
- Overscroll: reader overlay uses `overscroll-behavior: auto
  contain` so Firefox trackpad swipe back/forward still works;
  inner horizontal scrollers contain the x axis.
- Pointer capture: image viewer never captures presses on its
  close button (Firefox retargets click to the capture element).

## Testing

Node suites in `tests/` (jsdom): `harness.js` core behavior,
`e2e-*` feature suites, `test-manifest.js` manifest/version
pinning. Gesture behavior that needs real hardware (trackpad
swipe, touch) is verified on-device, not headless.
