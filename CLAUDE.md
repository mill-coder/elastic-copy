# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**elastic-copy** is a browser-only single-page web application for replicating data between Elasticsearch clusters. Users select documents from a source cluster and copy them to a target cluster (same or different). The app must work when opened directly from the filesystem via the browser's `File > Open` action — no web server required.

## Core Constraint: Zero-Dependency, File-Protocol Compatible

The single hardest constraint: the app must load and run as a standalone `index.html` when opened via `file://` protocol. This means:

- **No ES module imports** from external URLs (CORS blocks them on `file://`)
- **No npm/bundler required** — no Webpack, Vite, Rollup, etc.
- All JS, CSS, and assets must be **inlined** into `index.html`, or loaded from the same local directory using relative paths (since `file://` cannot do XHR to external origins)
- If third-party libraries are used, they must be vendored as local files or inlined as `<script>` tags with CDN content copied in
- Elasticsearch API calls go directly from the browser to the cluster (requires CORS enabled on the cluster, or user runs with CORS relaxed — document this)

## Architecture

Single `index.html` file containing everything:

- **HTML structure** — all UI markup
- **CSS** — embedded in `<style>` tags
- **JavaScript** — embedded in `<script>` tags, vanilla JS (no build step)

### Application Flow

1. **Connection panel** — user enters source cluster URL + credentials (and optionally a separate target cluster)
2. **Index/alias browser** — query `/_cat/indices` or `/_aliases` to list available indices
3. **Query builder** — user constructs a filter/query to select documents (or selects all)
4. **Preview** — shows sample documents matching the query, document count
5. **Replication** — scroll through source with `scroll` API or `search_after`, bulk-index into target with `_bulk` API

### Elasticsearch API Usage

- Source reads: `GET /<index>/_search` with `scroll` or `search_after` for pagination
- Target writes: `POST /_bulk` with `index` action
- Authentication: Basic auth via `Authorization: Basic <base64>` header (inline btoa encoding, no Buffer needed)
- CORS: user must enable `http.cors.enabled: true` and `http.cors.allow-origin: "*"` on the Elasticsearch cluster (or use a local proxy)

## Development

No build step. Edit `index.html` directly and open it in a browser.

To test: `open index.html` (macOS) or `xdg-open index.html` (Linux), or drag the file into a browser tab.

For Elasticsearch CORS issues during development, launch Chrome without CORS enforcement:
```
google-chrome --disable-web-security --user-data-dir=/tmp/chrome-dev
```

## Key Design Decisions

- Prefer `fetch()` with `Authorization` header over basic-auth in URL (credentials in URL are deprecated and logged)
- Use `search_after` over `scroll` API when possible (scroll contexts are expensive on the cluster)
- All state lives in JS variables — no localStorage (avoid security prompts on `file://` in some browsers)
- Chunk bulk writes to stay under the default 100MB Elasticsearch limit; 500–1000 docs per bulk request is a safe default
