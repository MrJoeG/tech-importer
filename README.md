# Page Pilot (formerly Tech Importer)

WordPress plugin for capitaloftechs.com. Upload a content zip under Page Pilot in the left sidebar, and it creates draft pages and posts with their Elementor layout, Yoast fields and images.

## Releasing a new version
1. Bump `Version:` and `VERSION` in `tech-importer/tech-importer.php`.
2. Build `dist/tech-importer-X.Y.Z.zip`. The folder inside the zip must be `tech-importer/`.
3. Update `update.json`: set `version` and `package`, and add a changelog entry.
4. Push to `main`. The Page Pilot screen shows an Update button when a newer version is on GitHub (checked every 6 hours, or 15 minutes after a failed check).

## Updates to existing pages (1.0.5)
A zip's manifest.json can include a `changes` list. Each change is reviewed on the Tech Importer screen before anything is saved.
- `{"type": "link", "page": "slug", "find": "exact words", "url": "/target/"}` links the first match that isn't already a link.
- `{"type": "replace", "page": "slug", "find": "exact text", "replace": "new text or HTML", "note": "where", "paste": "fallback text"}` replaces text that appears exactly once.
- `{"type": "insert", "page": "slug", "label": "name", "after_section": ["Navigator name"], "after_heading": ["words in a heading"], "section": {Elementor container}}` adds a new top-level section.
`page` is the page or post slug, or `home`. Every applied change saves a backup, checks the live page, rolls back on failure, and gets an Undo button.

## IndexNow for Bing (1.1.5)
Page Pilot > IndexNow (Bing). Tick **Send pings**, then **Save IndexNow**. Every publish, update, unpublish or trash of a page or post (including Page Pilot updates and price changes) is sent to `https://api.indexnow.org/indexnow`, at most once per URL every 5 minutes. The key is taken from a `<32 hex>.txt` file in the site root if one exists; otherwise Page Pilot generates one and serves `/<key>.txt` itself. **Last pings** lists the answers (200/202 good, 403 key problem, 422 wrong host, 429 slow down). If a Code Snippets snippet containing "indexnow" is active, editor publishes are left to it to avoid double pings.
