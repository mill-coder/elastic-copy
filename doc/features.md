# Features

elastic-copy is a four-step wizard. Each step unlocks the next once completed; completed steps collapse to a summary line and can be re-opened by clicking their header.

---

## Step 1 — Configure Clusters

### Source cluster
- **URL** — HTTP or HTTPS endpoint (e.g. `http://localhost:9200`)
- **Username / Password** — optional; used for Basic auth
- **API Key mode** — when toggled, the username is treated as the key ID and the password as the key value; the `Authorization: ApiKey <base64(id:key)>` header is sent instead of `Basic`

### Target cluster
- **Same as source** (default) — documents are written back to the same cluster (useful for index-to-index copies within one cluster)
- **Different cluster** — a separate URL + credentials form appears

Clicking **Connect** pings both clusters (`GET /`) to verify reachability and displays the cluster name and version in the step summary.

### CORS
When opened via `file://`, the browser enforces the same-origin policy for `fetch()` calls. Elasticsearch must be configured to accept cross-origin requests:

```yaml
http.cors.enabled: true
http.cors.allow-origin: "*"
http.cors.allow-headers: "Authorization,Content-Type,Content-Length"
```

Alternatively, Chrome can be launched without CORS enforcement:
```
google-chrome --disable-web-security --user-data-dir=/tmp/ec-dev
```

---

## Step 2 — Select Source Index

Displays a table of all indices on the source cluster. Columns: name, doc count, size, status/state.

- **Search** — filters by index name (substring, case-insensitive)
- **Show system indices** — toggle to include indices whose name starts with `.` or that carry the `system` or `hidden` attribute from `_resolve`
- **Refresh** — reloads the index list
- **Status badge** — green/yellow/red when `monitor` privilege is available (from `_cat/indices`); falls back to `open`/`closed` derived from `_resolve` attributes when not

Click a row to select it, then **Select →** to proceed.

---

## Step 3 — Configure Copy

### Target index
- **Target index name** — defaults to `<source-index>-copy`; must be set before starting
- **Copy mapping + settings** — when the target index does not yet exist, the source mapping and safe index settings are copied to create it automatically
- **Preserve `_id`** — re-indexes documents under their original `_id`; disable to let Elasticsearch generate new IDs

### Document filter

Two modes, toggled with the **Simple / JSON** tabs:

#### Simple mode

**Time Range** — quick shortcuts populate `datetime-local` pickers automatically:

| Pill | Range |
|------|-------|
| None | No time filter |
| Last 1h | now−1 h → now |
| Last 24h | now−24 h → now |
| Last 7d | now−7 d → now |
| Last 30d | now−30 d → now |
| Today | Midnight → now (local time) |
| Custom… | Manual date/time pickers |

The **Time Field** input (default `@timestamp`) accepts any date field name. Field names discovered from sample documents are offered as autocomplete suggestions, with temporal field names sorted to the top.

**Document Limit** — when enabled, the copy stops after the specified number of documents regardless of how many match the query. The final batch is automatically shrunk so exactly the requested number is copied (no over-fetching).

**Field Criteria** — one or more `field = value` rows, all combined with AND. Each row is a `match` query, which works for both text and keyword fields. Field names are offered as autocomplete suggestions (sourced from 20 sample documents, flattened up to 2 nesting levels). New rows default to the first discovered field name. Rows with an empty field or value are ignored.

#### JSON mode

A raw textarea accepting any valid Elasticsearch `query` object:

```json
{
  "bool": {
    "must": [
      { "term": { "status": "active" } },
      { "range": { "age": { "gte": 18 } } }
    ]
  }
}
```

### Live document count

A large counter below the filter section shows in real time how many documents match the current filter (via `_count`). It updates automatically 550 ms after any filter change, independent of batch size or the document limit setting.

- **Blue** — documents found
- **Amber** — zero matches (possible misconfiguration)
- Spinner visible while the request is in flight

### Options
- **Batch size** — number of documents fetched per search request and per bulk write. Range 1–10 000 (Elasticsearch's default `index.max_result_window`). Default: 10 000.

### Preview
**Preview (10 docs)** fetches the first 10 matching documents and displays them with their `_id` and `_source`. Useful to validate the filter before starting a full copy.

---

## Step 4 — Copy Progress

### Stats

| Counter | Meaning |
|---------|---------|
| Total | Documents matching the query (capped by limit if set) |
| Copied | Successfully indexed documents so far |
| Errors | Documents that the bulk API rejected |
| Docs/sec | Throughput since the copy started |

A progress bar fills from left to right and turns green on success, amber on user stop, or red if there were errors.

### Controls
- **Pause / Resume** — suspends between batches (the current in-flight batch completes first)
- **Stop** — requests an abort; the copy finishes the current batch then exits
- **New Copy** — resets step 3 and step 4 so another copy can be configured (connection and index selection are preserved)

### Log
Timestamped entries for each significant event: document count, mapping creation, bulk errors (first error per batch shown), completion or stop summary.
