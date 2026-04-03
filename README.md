# acme-webarchives


A Jekyll-based static site to display snapshots of OERs from web archive formats (WARC or WACZ). Uses Replay.w

## Contents

- **`_data/`** — Publication metadata
- **`_layouts/`** — Jekyll page templates
- **`_plugins/`** — Custom Jekyll plugins
- **`assets/`** — CSS, fonts, images, and archived WARC/WACZ files
- **`_config.yml`** — Jekyll configuration

## Building

```bash
bundle install
bundle exec jekyll build
```

## Preview

```bash
bundle exec jekyll serve
```

Browse to `http://localhost:4000`

## Replay.web

This site uses [Replay.web](https://replayweb.io/) to serve archived web content (WARC and WACZ files) directly in the browser. Archives are stored in `assets/pubs/` and can be played back without extraction or conversion.

### Local Hosting

Web archives require local HTTP hosting to function properly due to browser security restrictions (CORS). To preview archives locally:

1. Start the Jekyll development server: `bundle exec jekyll serve`
2. Visit publication pages at `http://localhost:4000/publications/[publication-slug]/`
3. Replay.web will stream the archived content interactively

Do **not** open HTML files directly in the browser (`file://` URLs) as Replay.web playback will not work.

### Archive Formats

- **WARC** — Web ARChive format; works with Replay.web for interactive browsing
- **WACZ** — Web Archive Collection Zipped; compressed WARC container for smaller file sizes
