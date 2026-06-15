# elastic-copy

A self-contained, browser-only tool for copying documents between Elasticsearch indices or clusters.  
No installation. No server. Just open `index.html`.

---

## How it works

1. **Open `index.html`** in any modern browser (File → Open, or double-click)
2. Enter your source cluster URL and credentials
3. Pick a source index
4. Define a filter — time range, field criteria, document limit — and watch the live match count update as you type
5. Set a target index name and click **Start Copy**

Documents are read with `search_after` pagination and written in bulk. Progress, throughput, and errors are shown in real time.

---

## Features

**Connection**
- Source and target can be the same cluster or two different ones
- Basic auth (username + password) and API Key auth
- Connects to Elasticsearch 7.x and 8.x

**Index and data stream browser**
- Lists all indices and data streams via `_resolve/index/*` — works without `monitor` privilege
- Shows doc counts and shard sizes when `monitor` is available (graceful fallback otherwise)
- Filters system and hidden indices by default
- Data streams shown with a purple badge indicating backing-index count

**Filter builder — Simple mode**
- Time range with one-click shortcuts: Last 1h, 24h, 7d, 30d, Today, or custom date pickers
- Document limit: stop after N documents regardless of total matches
- Field criteria: one or more `field = value` rows joined with AND; field names are auto-suggested from sample documents

**Filter builder — JSON mode**
- Full Elasticsearch Query DSL editor for any query the simple mode can't express

**Live document count**
- Displays how many documents match the current filter in real time
- Updates 550 ms after any change; race conditions between in-flight requests are handled correctly

**Copy engine**
- Stateless `search_after` pagination (no scroll contexts on the server)
- `_bulk` writes, up to 10 000 documents per request
- Supports both regular index and data stream targets: auto-detects existing data streams, uses `create` action and omits `_id` for data stream writes
- Optionally copies the source mapping and settings to create the target index automatically
- Preserves document `_id` by default (no-op for data stream targets)
- Pause, Resume, and Stop controls
- Per-batch error reporting without halting the copy

---

## Requirements

### Browser
Any modern browser with `fetch` and `async/await` support — Chrome, Firefox, Safari, Edge. No extensions required.

### Elasticsearch
Version 7.x or 8.x. The following privileges are needed on the source cluster:

| Action | Minimum privilege |
|--------|------------------|
| List indices | `view_index_metadata` or `read` on `*` |
| Read documents | `read` on the source index |
| Get doc counts and sizes | `monitor` (optional — columns show `—` without it) |

And on the target cluster:

| Action | Minimum privilege |
|--------|------------------|
| Create index | `create_index` on the target index |
| Write documents | `write` on the target index |

### CORS

Because the app is served from `file://`, the browser enforces strict cross-origin rules. The Elasticsearch cluster must explicitly allow requests from a `file://` origin:

```yaml
# elasticsearch.yml
http.cors.enabled: true
http.cors.allow-origin: "*"
http.cors.allow-headers: "Authorization,Content-Type,Content-Length"
```

**Alternative for local development** — launch Chrome without CORS enforcement:
```bash
google-chrome --disable-web-security --user-data-dir=/tmp/ec-dev
```

> **Note:** Elasticsearch Security (enabled by default since 8.0) may also require TLS. If your cluster uses HTTPS with a self-signed certificate, you will need to add a security exception in the browser before the app can connect.

---

## No build step

There is nothing to install or compile. The entire application is a single `index.html` file — all HTML, CSS, and JavaScript are inlined. Open it in a browser and use it.

---

## Documentation

- [`doc/features.md`](doc/features.md) — detailed walkthrough of every UI option
- [`doc/implementation.md`](doc/implementation.md) — architecture and design decisions
