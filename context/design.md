# Design

A calm, themed reader view: the article, set well, with nothing
competing for attention.

- **Typography first:** per-site type settings (font, size,
  measure, line height), themes for light/dark/sepia-style
  reading, device-width text column.
- **Minimal chrome:** controls live in a sheet/menu inside the
  overlay, not persistent toolbars. Close is always one obvious
  tap/click, including clicking off an opened image.
- **Focus Guard:** distraction blocking integrated with the
  reader rather than bolted on.
- **Library:** highlights and save-for-later live with the
  reader, exportable from the popup.
- **Multi-page stitching:** paginated articles read as one
  continuous piece.
- **Access helper:** for supported sites the reader can fetch a
  cached copy automatically, with an honest loading state
  ("The article is being fetched") instead of a blank page.
- **Same experience in Firefox and Orion:** no browser-specific
  UI forks; platform differences are absorbed at the
  compatibility seams (see architecture.md), never surfaced as
  missing features without a fallback.
