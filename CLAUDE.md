# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**elastic-copy** is a browser-only single-page web application for replicating documents between Elasticsearch clusters. Users connect to a source cluster, pick an index, define a filter, and copy matching documents into a target index on the same or a different cluster.

The app must work when opened directly from the filesystem via `File > Open` — no web server, no build step, no package manager.

## Core Constraint: Zero-Dependency, File-Protocol Compatible

The hardest constraint: the app must load and run as a standalone `index.html` opened via `file://`. This means:

- **No ES module imports** from external URLs — `file://` blocks cross-origin fetches
- **No npm / bundler** — no Webpack, Vite, Rollup, etc.
- All JS, CSS, and assets are **inlined** inside `index.html`
- Third-party libraries, if ever added, must be fully inlined (no CDN `<script src>`)
- Elasticsearch API calls go browser → cluster directly, which **requires CORS** on the cluster

## Architecture

Single `index.html` containing:

- `<style>` — all CSS, dark theme with CSS custom properties
- HTML — four step-card divs (`#step-1` … `#step-4`)
- `<script>` — all vanilla JS (ES2020, no transpilation)

### Step Flow

| Step | Purpose | Key ES API |
|------|---------|-----------|
| 1 — Configure Clusters | Enter source + optional target URL and credentials | `GET /` (cluster info) |
| 2 — Select Source Index | Browse and pick an index | `GET /_resolve/index/*` + optional `GET /_cat/indices` |
| 3 — Configure Copy | Filter, limit, target index name, batch size | `POST /<index>/_count`, `POST /<index>/_search` (preview) |
| 4 — Copy Progress | Live progress, pause/resume/stop | `POST /<index>/_search` (search_after) + `POST /_bulk` |

### State Object (`S`)

All mutable state lives in a single module-level `const S = { … }`. No `localStorage` (avoids security prompts on `file://`). Key groups:

- `S.src` / `S.tgt` — cluster connection params (`url`, `user`, `pass`, `apiKey`)
- `S.selIndex`, `S.allIndices` — index browser state
- `S.filterMode`, `S.timeShortcut`, `S.sampleFields`, `S.criteria` — filter builder state
- `S.running`, `S.paused`, `S.abort`, `S.copied`, `S.errors`, `S.total`, `S.t0` — copy runtime

## Elasticsearch API Usage

### Index listing
`GET /_resolve/index/*?expand_wildcards=all` — requires only `view_index_metadata` or `read` privilege (not `monitor`). Returns index names and attributes (`open`, `closed`, `hidden`, `system`). Doc counts and sizes come from `GET /_cat/indices?format=json` which is attempted separately and **silently ignored** on failure (requires `monitor`).

### Filter / count
`POST /<index>/_count` with the current query — used for the live count display, debounced at 550 ms with a sequence number to discard superseded responses.

### Pagination (copy loop)
`POST /<index>/_search` with `sort: [{"_doc": "asc"}]` and `search_after` on the last hit's sort value. Chosen over the `scroll` API because it is stateless and does not hold open server-side scroll contexts. Batch size is capped at 10 000 to respect ES's default `index.max_result_window`.

### Bulk write
`POST /_bulk` with `Content-Type: application/x-ndjson`. Each document is written as an `index` action, preserving `_id` by default. The batch size dynamically shrinks for the last batch when a document limit is active.

### Authentication
`Authorization: Basic <btoa(user:pass)>` for basic auth.  
`Authorization: ApiKey <btoa(id:key)>` for API key auth (username = key ID, password = key value).  
Credentials are never placed in the URL.

### Mapping copy
When the target index does not exist, `GET /<source>` fetches the full index definition. The `mappings` block is copied verbatim; `settings.index` is copied with these keys stripped (they are auto-generated and non-portable): `creation_date`, `uuid`, `version`, `provided_name`, `lifecycle`, `history`.

### Field discovery (filter builder)
`POST /<index>/_search` with `size: 20` — 20 sample documents are fetched and their `_source` is flattened up to 2 levels of nesting to populate the field name `<datalist>` elements. Temporal fields (`timestamp`, `date`, `time`, `created`, `updated` substring match) are sorted to the top of the time-field suggestions. Silently ignored on failure.

## Development

```bash
# Open directly in browser (no server needed)
xdg-open index.html        # Linux
open index.html            # macOS

# During dev, bypass CORS in Chrome:
google-chrome --disable-web-security --user-data-dir=/tmp/ec-dev
```

Edit `index.html` directly. No build, no hot-reload.

## Key Design Decisions

- `search_after` over `scroll` — scroll contexts consume server resources and can expire; search_after is stateless
- `_resolve/index/*` over `_cat/indices` as primary — works with minimal privileges; `_cat/indices` is a best-effort enrichment
- `match` query for field criteria — works for both text and keyword fields without knowing the mapping; users needing term-exact matches use the JSON tab
- Batch size capped at 10 000 — respects `index.max_result_window` default; user configurable down to 1
- Live count uses a sequence counter (`_countSeq`) — prevents stale responses from a slow earlier request overwriting a newer one
- `color-scheme: dark` on `:root` — causes native browser widgets (date pickers, scrollbars) to render in dark mode without custom styling
- No `localStorage` — state is ephemeral per page load; avoids `file://` security prompts in some browsers
