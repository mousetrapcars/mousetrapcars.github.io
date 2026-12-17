# mousetrapcars.github.io

Public GitHub Pages site for the long-distance mousetrap car build log: https://mousetrapcars.github.io

## Source of truth

`index.html` is a byte-for-byte copy of the Claude artifact **"Mousetrap Car Project"**
(slug `06650d06-7db9-439e-b7fe-93f2cb8cedc7`, https://claude.ai/artifact/1noNuMF2aYogJqdPTY9jJN).
The artifact and this file must always hold the same HTML. Never edit one without the other.

## Keeping them in sync

After any change to the page (in the artifact or here):

1. Compare: `list_files` on the artifact gives the sha256 of its `index.html`; compare it with `sha256sum index.html`.
2. If the artifact is newer, save it with `read_file` (`paths: ["index.html"]`) and copy it over `index.html`.
   If this file is newer, publish it to the artifact with `publish_files`.
3. Set `<lastmod>` in `sitemap.xml` to today's date.
4. Commit and push to `main`. GitHub Pages redeploys in a minute or two.

## Rules for page edits (so the public site keeps working)

- Keep the head tags for search: meta description, canonical (`https://mousetrapcars.github.io/`), Open Graph,
  JSON-LD, the `claude:search` meta, and the `google-site-verification` meta (removing it un-verifies
  Google Search Console). Update the description and JSON-LD if the page's scope changes.
- The page must work both inside Claude and on a normal website:
  - Downloads use `window.claude.use("downloads")` inside Claude and fall back to a normal browser download
    elsewhere (the fallback saves `*.dxf.txt` as `*.dxf`). Keep both paths.
  - Browser storage stays wrapped in try/catch.
  - Only load scripts, styles and fonts from cdnjs.cloudflare.com and fonts.googleapis.com / fonts.gstatic.com
    (the artifact viewer blocks other hosts).
- Change logs: add `["YYYY-MM-DD","Sentence."]` to the end of the section's `log` array (or `subsLog` /
  `toolsLog` for the Subsystems group and the Calculation Tools tab). `logHtml` draws each log as a collapsed `<details>`, shows the newest day first and
  merges entries from the same day into one row, so never pre-sort or pre-merge by hand. The header's
  "Last updated" date is computed from the newest date in any change log.
- Section and change log headings turn grey (`--mute`), not blue, on hover; text selection uses the browser
  default. The header email link uses the ink colour, not blue.
- Never write the email address as plain text anywhere in the page (HTML, JSON-LD, comments). The header link
  `#em` is filled in at load time from reversed character codes so simple scrapers can't read it.
- Images must be embedded (data: URIs or inline SVG). The artifact viewer cannot load image files by URL.
  Exception: the favicon files (`favicon.png` 192x192, `favicon.ico`, `apple-touch-icon.png`) are separate files,
  linked by relative path, and live in both the repo and the artifact (publish them with `publish_files` too).
  Google Search needs a crawlable, stable favicon URL, so never rename them or go back to a data: URI icon.
- Check phone widths (360 px, 412 px) for sideways overflow after layout changes.

## Other files

- `robots.txt`: allows all crawlers, points to the sitemap.
- `sitemap.xml`: one URL; bump `lastmod` on every content change.
- `.nojekyll`: serve files as-is (no Jekyll build).
- Google Search Console verification file (`google*.html`), if present: do not delete.
