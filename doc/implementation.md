# Implementation Notes

## File-protocol constraint

The app is a single `index.html` that must work when opened via `file://` (browser File > Open, or double-click). This is the most important constraint and drives every architectural decision:

- No ES module `import` from external URLs — `file://` origin blocks cross-origin fetches (CORS policy)
- No CDN `<script src>` tags — same reason
- No build step, no bundler, no package manager
- All CSS, JS, and markup are inlined inside the single file
- Elasticsearch calls go directly browser → cluster, which requires CORS enabled on the cluster (or a CORS-bypass launch flag on the browser for local development)

## Code structure

Everything lives inside `index.html`:

```
<style>          CSS custom properties + all component styles
<body>           Four .step cards (#step-1 … #step-4)
<script>         All JS — state, ES API helpers, step handlers, utils
```

The JavaScript is organised into clearly delimited sections with line-comment banners:

```
STATE            — const S = { … }  (single source of truth)
STEP NAVIGATION  — navStep / unlockAndGo / markDone
ES API HELPERS   — cluster / authHeader / esReq / esBulk / esHead
STEP 1           — handleConnect
STEP 2           — loadIndices / filterIndices / handleSelectIndex
STEP 3/FILTER    — live count, filter mode, time shortcuts, criteria, query builder, field discovery
STEP 4/COPY      — runCopy loop, pause/resume/stop, stats display
UTILS            — val / checked / showErr / esc / fmt / fmtDur / sleep
```

## State management

All mutable state lives in a single top-level object `S`. No `localStorage`, no `sessionStorage` (both can trigger security prompts under `file://` in some browsers, and state does not need to survive a page reload).

```js
const S = {
  src / tgt,         // cluster connection params
  selIndex,          // currently selected index name
  allIndices,        // full list from _resolve
  filterMode,        // 'simple' | 'advanced'
  timeShortcut,      // 'none' | '1h' | '24h' | '7d' | '30d' | 'today' | 'custom'
  sampleFields,      // string[] from 20-doc sample, for datalist autocomplete
  criteria,          // [{field, value}]  — active field criteria rows
  running/paused/abort/copied/errors/total/t0,  // copy runtime
};
```

## Elasticsearch API choices

### Index listing: `_resolve/index/*` as primary

`GET /_cat/indices` requires the `monitor` cluster privilege. `GET /_resolve/index/*?expand_wildcards=all` requires only `view_index_metadata` (or `read`) on the matching indices — it works in minimal-privilege setups. The response includes index names and an `attributes` array (`open`, `closed`, `hidden`, `system`) which drives the system-index filter toggle.

`_cat/indices` is attempted as a **secondary, best-effort** call to enrich with doc counts and shard sizes. Any error from it is silently swallowed; the columns show `—` when unavailable.

### Pagination: `search_after` not `scroll`

The `scroll` API opens a server-side scroll context per session, which holds an index snapshot in memory and can exhaust heap on large clusters. `search_after` is stateless — it uses the sort value of the last returned hit as a cursor. Sort is `[{"_doc": "asc"}]` (natural Lucene document order, the fastest option). Batch size is capped at 10 000 to respect the ES default `index.max_result_window` setting.

When a document limit is active, the final batch size is dynamically shrunk: `Math.min(batchSize, maxDocs - copiedSoFar)`. This prevents over-fetching and means the loop naturally terminates without discarding documents.

### Bulk write: NDJSON

Documents are written via `POST /_bulk` with `Content-Type: application/x-ndjson`. Each document produces two lines.

**Regular index target:**
```
{"index":{"_index":"target","_id":"<original-id>"}}
{"field1":"value1",...}
```
`_id` is included when "Preserve `_id`" is enabled. The `_source` is taken verbatim from the search response; no field filtering or transformation is applied.

**Data stream target:**
```
{"create":{"_index":"target"}}
{"@timestamp":"2024-01-01T00:00:00Z","field1":"value1",...}
```
Data streams require the `create` action (not `index`) and do not accept a user-supplied `_id` — Elasticsearch auto-generates one. The `_source` is passed verbatim.

Bulk errors are per-document: `bulkResp.errors === true` signals at least one failure. The code checks `items[].index?.error || items[].create?.error` (the key depends on the action used) to count failed vs succeeded docs, logs the first error message, and continues with the next batch.

### Data stream target creation

When the "Copy mapping + settings" option is enabled and the target does not exist:

- **Regular index**: existing behaviour — `GET /<source>` to fetch mapping + settings, `PUT /<target>` to create.
- **Data stream**: `PUT /_data_stream/<name>` (no body). This requires a matching index template on the target cluster; `elastic-copy` logs a warning but does not create the template.

At the start of `runCopy`, a `GET /_resolve/index/<tgtIdx>` is issued against the target cluster. If the target already exists as a data stream, `tgtIsDS` is forced to `true` regardless of the UI toggle — preventing an attempt to write `index` actions to a data stream.

### Authentication headers

```js
// Basic auth
'Authorization': 'Basic ' + btoa(user + ':' + pass)

// API Key auth
'Authorization': 'ApiKey ' + btoa(id + ':' + key)
```

Credentials are never placed in the URL (URL credentials are logged by proxies and deprecated in browsers).

### Mapping copy

`GET /<source>` returns the full index definition. When copying to a new target index:

1. `mappings` is copied verbatim
2. `settings.index` is copied after stripping non-portable keys:
   - `creation_date`, `uuid`, `version`, `provided_name` — auto-generated by ES, rejected on PUT
   - `lifecycle`, `history` — ILM-related, may not exist on the target cluster

If the target already exists (HEAD returns 200), the mapping step is skipped entirely.

## Filter / query building

### Simple mode query assembly

```
musts = []

if timeShortcut !== 'none':
    musts.push({ range: { [timeField]: { gte: from, lte: to } } })

for each criterion with non-empty field and value:
    musts.push({ match: { [field]: value } })

if musts.length === 0:   return { match_all: {} }
if musts.length === 1:   return musts[0]
else:                    return { bool: { must: musts } }
```

`match` is used for criteria rather than `term` because it works on both analyzed text fields and keyword fields without needing to know the mapping. Users who need exact keyword matching, range filters, nested queries, etc. switch to the JSON tab.

Time range values from `datetime-local` inputs (`YYYY-MM-DDTHH:MM`) are passed to ES as `YYYY-MM-DD HH:MM` (the `T` is replaced with a space). ES accepts both ISO 8601 and this relaxed format.

### Live document count

Every filter change calls `scheduleCountRefresh()`, which debounces 550 ms before issuing `POST /<index>/_count`. Two mechanisms prevent stale results:

1. **Debounce** — rapid keystrokes collapse into a single request
2. **Sequence counter** (`_countSeq`) — each call increments the counter and captures its value; when the response arrives, it is discarded if the counter has since advanced

The live count intentionally ignores the document limit setting — it reflects how many documents exist in the cluster matching the query, not how many will be copied.

### Field discovery

On entering step 3, `fetchSampleFields()` fires a `POST /<index>/_search` with `size: 20` and recursively flattens `_source` up to 2 levels deep into a sorted list of dot-notation field paths. These populate two `<datalist>` elements: one for the time-field input and one shared by all criterion-row field inputs. The function silently no-ops on error — field names can always be typed manually.

Temporal field detection heuristic: fields whose name matches `/timestamp|@timestamp|created|updated|date|time/i` are sorted to the top of the time-field suggestions.

## UI patterns

### Step cards

Each step is a `.step` div with three possible CSS classes:
- `disabled` — greyed out, pointer-events: none (future steps not yet unlocked)
- `active` — body visible (the current step)
- `done` — body hidden, step number badge shows ✓ in green

`unlockAndGo(n)` sets steps 1..n as non-disabled, step n as active, steps n+1..4 as disabled.  
`navStep(n)` allows jumping to any non-disabled step without changing disabled states (used by step header clicks).

### Dark theme

CSS custom properties (`--bg`, `--surface`, `--border`, `--text`, `--accent`, etc.) are set on `:root`. `color-scheme: dark` on `:root` causes native browser UI elements (date pickers, number spinners, scrollbars) to render in dark mode without requiring custom CSS for each.

### Native HTML autocomplete

Field names use `<datalist>` elements paired with `<input list="…">` — native browser autocomplete with no JS library. A single shared `<datalist id="field-dl">` serves all criterion rows; a separate `<datalist id="time-field-dl">` serves the time-field input.

### XSS safety

All user-supplied or cluster-supplied strings rendered into HTML go through `esc()`, which escapes `&`, `<`, `>`, and `"`. Dynamic `innerHTML` assignments always use `esc()` on external data. `onclick` attribute values built from index names use `esc()` to prevent attribute injection.
