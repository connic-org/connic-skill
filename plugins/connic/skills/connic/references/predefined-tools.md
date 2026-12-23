# Predefined tools

Built-in tools that ship with the SDK. Reference them in an agent's `tools:` list by bare name — no module prefix.

```yaml
tools:
  - retrieval_query
  - trigger_agent
  - db_find
  - file_list
  - web_search
```

You can also call them from your own Python tools by importing from `connic.tools`:

```python
from connic.tools import retrieval_query, db_find, trigger_agent, web_search
```

## Agent orchestration

### `trigger_agent(agent_name, payload, wait_for_response=True, timeout_seconds=60)`

Run another agent in the same project and environment.

```python
result = await trigger_agent(
    "billing-assistant",
    payload={"invoice_id": "INV-123"},
    wait_for_response=True,
    timeout_seconds=60,
)
# {"run_id": "...", "status": "completed"|"failed"|"blocked"|"cancelled"|"skipped"|"awaiting_approval"|"timeout", "response": ..., "error": ...?}
```

Pass a dict or list for structured JSON. Strings can contain plain text or encoded JSON.

When `wait_for_response=False`, it returns immediately with just `run_id` (no `status` or `response`).

`timeout_seconds` has no upper limit of its own, but the calling run's `timeout` still applies. When the wait ends, the child run keeps running under its own timeout and the result has `status: "timeout"`. The wait includes any time the child spends queued behind its agent's `max_concurrent_runs`.

Tests can assert on agents invoked through `trigger_agent` or `trigger_agent_at` with `expected_child_agents` in `tests/*.yaml`. See [cli-and-dev.md](cli-and-dev.md#asserting-on-triggered-agents).

#### Passing files to the triggered agent

`trigger_agent` has no `files` parameter. To send files, include a top-level `files` list in its payload:

```python
import base64
from connic.tools import trigger_agent

with open("/tmp/invoice.pdf", "rb") as f:
    encoded = base64.b64encode(f.read()).decode("ascii")

result = await trigger_agent(
    "invoice-extractor",
    payload={
        "message": "Extract totals from this invoice.",   # becomes the leading text part
        "files": [
            {
                "data": encoded,                          # MUST be base64
                "mime_type": "application/pdf",
                "name": "invoice.pdf",
            }
        ],
        "customer_id": "cus_123",                         # optional structured data
    },
    wait_for_response=True,
)
```

Shape rules:

- `files` is a list. Each entry needs `data` (base64-encoded bytes as an ASCII string), `mime_type`, and `name`.
- The receiving agent keeps every non-`files` key at the top level of `context["payload"]`.
- The receiving LLM sees the payload with only `files` removed. A `{message, files}` payload renders as the plain `message` string; any richer shape is JSON-serialised, so structured fields like `mode`, `data_points`, or `customer_id` are visible to the model.

The parent run's trace lists each inline file's MIME type, size, and name if supplied. The triggered agent receives the file contents.

Base64 increases payload size. For large files, pass a reference such as a presigned S3 URL, Retrieval `entry_id`, or project-database document ID and let the receiving agent fetch the binary through a tool.

### `trigger_agent_at(agent_name, payload, delay=None, unix_timestamp=None)`

Schedule a future run. **Maximum scheduling window is 30 days.** Use a cron connector + self-rescheduling pattern for longer windows.

```python
await trigger_agent_at(
    "followup",
    payload={"user_id": "u1"},
    delay={"h": 2, "m": 30},      # OR unix_timestamp=1730000000
)
# {"run_id": "...", "scheduled_at": "...", "status": "scheduled"}
```

`payload` accepts the same dict, list, and string forms as `trigger_agent`.

Provide **exactly one** of `delay` or `unix_timestamp`. A delay uses only `d`, `h`, `m`, and `s`, must be positive, and the absolute timestamp must be a future Unix timestamp. Scheduling is limited to 30 days. The tool returns immediately; `scheduled_at` is ISO 8601 in UTC.

## Retrieval

Managed semantic retrieval for each environment, optionally divided into namespaces. Use **dot-separated** names for hierarchy (e.g. `policies.hr.leave`, `products.pricing`), with a maximum depth of 10. Namespace scoping covers the whole subtree: querying `policies` also searches `policies.hr.leave` — the same inclusion rule deletes use. `access.retrieval` rules in agent YAML (`search`, `store`, `delete` per namespace) limit these tools; see the agent-yaml reference.

```python
# Search by meaning and exact terms (names, contract numbers); best match first
result = await retrieval_query(
    query="refund policy",
    namespace="policies",        # optional; omit to search all namespaces
    min_score=0.3,               # default 0.3; clamped to 0.0–1.0; filters on the similarity `score`
    max_results=3,               # default 3; clamped to 1–20
    metadata_filter={"source": "handbook"},  # optional; see "Metadata filters" below
    share_links=False,           # True adds file_url and file_url_expires_at to results with a kept file
)
# {"results": [{"score": 0.95, "relevance_score": 0.98, "content": "...", "metadata": {...}, "entry_id": "...", "namespace": "policies", "file_path": "..."}, ...]}
# file_path is only present when the entry's file is kept (see "Kept files and share links" below)

# Insert or update — indexing is async
await retrieval_store(
    content="Refunds are issued within 7 days.",
    entry_id="refund-policy",    # optional; auto-generated if omitted
    namespace="policies",
    metadata={"source": "handbook"},
)
# {"entry_id": "...", "job_id": "...", "status": "pending", "queued": true, "success": true}

# Import a file from project files instead of text, e.g. one saved with web_browser_download(save_to=...)
await retrieval_store(
    file_path="downloads/price-list.pdf",
    namespace="products",        # entry_id defaults to the file name, price-list.pdf
    keep_file=True,              # default; also keeps the file at retrieval/products/price-list.pdf
)

# Delete — three modes (see below)
await retrieval_delete(entry_id="refund-policy", namespace="policies")            # single entry
await retrieval_delete(namespace="confluence",                                    # bulk by metadata
                       metadata_filter={"root_page_id": page_id,
                                        "run_id": {"$ne": current_run_id}})
await retrieval_delete(namespace="meetings.q1")                                   # wipe a subtree

# List namespaces — default depth=1; depth=0 returns all descendants (max depth 10)
top = await retrieval_list_namespaces(parent=None, depth=1)
# {"namespaces": [{"name": "policies", "entry_count": N, "total_entry_count": N, "has_children": true}, ...]}
children = await retrieval_list_namespaces(parent="policies", depth=1)
# {"parent": {...}, "namespaces": [...]}
```

`relevance_score` is 0–1 and sets the result order when available. If reranking is unavailable, it is null and results use the combined ranking from meaning and exact-term matches.

`retrieval_query` inherits the current run's remaining deadline. If the deadline has already been reached or expires before a response arrives, it returns `{"error": "...", "results": []}` instead of matches.

Retrieval queries and metadata-filter deletes operate on committed index entries. A pending `retrieval_store` job is not searchable; for an existing namespace and `entry_id`, its committed content and metadata remain queryable until the replacement job commits atomically. Agents cannot poll a `job_id`, so schedule dependent cleanup as a later run with `trigger_agent_at` rather than inline.

### Kept files and share links

`retrieval_store` takes either `content` or `file_path`, never both. `file_path` is a path in project files; the file is extracted like an upload (PDF, Office, images, scans), up to 100 MiB, and the agent needs read access to it through its `access.files` rules. Without `entry_id`, the entry ID is the file name.

With `keep_file=True` (the default), the file is also kept in project files at `retrieval/<namespace parts>/<entry id>`, the same place dashboard, REST, and MCP uploads keep theirs (see [platform.md](platform.md#retrieval)). Search results then include `file_path`. `retrieval_query(share_links=True)` adds `file_url`, a link anyone can open, and `file_url_expires_at` to each result whose file is kept and readable under the agent's `access.files` rules. Default `False`; set it when the agent will show or send the source, such as a help-center answer that links the document it is based on. Links follow the share-link rules under [Files](#files).

### Metadata filters on `retrieval_query` and `retrieval_delete`

Both tools accept an optional `metadata_filter: dict` that narrows the operation to entries whose `metadata` matches. The filter uses the same MongoDB-style syntax as `db_find` — shorthand `{"field": value}` is equality, operators are explicit, dot-notation works for nested keys.

Supported operators: `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`, `$exists`, `$regex`, `$contains` (array contains), `$elemMatch`, `$and`, `$or`, `$nor`, `$not`.

Operator semantics worth knowing (the filter syntax also applies to `db_find`):

- Multiple operators on one field AND together: `{"article_id": {"$exists": True, "$nin": dead_ids}}`.
- Negation operators (`$ne`, `$nin`) also match entries where the field is **missing** — add `"$exists": True` to restrict to entries that have the field. (The orphan-cleanup `run_id $ne` pattern relies on this: entries never stamped with a `run_id` also match.)
- `$in`/`$nin` compare values as text — keep ids as strings.
- `$in`/`$nin` lists accept at most 1,000 values.

```python
# Narrow semantic search to entries with specific metadata
await retrieval_query(
    query="status update",
    namespace="products",
    metadata_filter={"product_id": "X", "status": {"$ne": "archived"}},
)

# Compound conditions
await retrieval_query(
    query="incident timeline",
    metadata_filter={"$or": [{"priority": "high"}, {"score": {"$gte": 0.9}}]},
)
```

### `retrieval_delete` modes

The signature is `retrieval_delete(entry_id=None, namespace=None, metadata_filter=None)`. You must supply either `entry_id` or `namespace`. If any matching entry is [from code](platform.md#retrieval-in-code), the tool returns an error and leaves all entries in place.

1. **Single entry by id** — `entry_id` (optionally with `namespace` to disambiguate same-id-in-different-namespaces).
2. **Bulk by namespace + filter** — `namespace` + `metadata_filter`. Deletes every entry inside `namespace` (and its sub-namespaces) whose metadata matches. The canonical "orphan cleanup" pattern: re-ingest with the current `run_id`, then delete everything in scope where `run_id != current_run_id`. Sequencing matters: run the delete only after the re-ingest jobs have finished — entries still being indexed keep their previous `run_id` and would match the delete filter (see the async-indexing note above).
3. **Whole-subtree wipe** — `namespace` only (no `metadata_filter`). Deletes every entry under `namespace` and its sub-namespaces. Be careful — this is the bluntest tool here.

Rules:

- `metadata_filter` requires a `namespace`. There's no project-wide metadata-only delete.
- `metadata_filter` must be a dict; non-dict values are rejected.
- Wipe operations include sub-namespaces by default — `retrieval_delete(namespace="meetings")` also clears `meetings.q1`, `meetings.q2.standup`, etc.
- A successful delete returns `{"ok": true, "deleted_chunks": N}`. Entry IDs are namespace-local, so supply `namespace` when the same ID may exist more than once.

```python
# Orphan cleanup pattern keyed by the active ingestion run
await retrieval_delete(
    namespace="confluence",
    metadata_filter={
        "root_page_id": page_id,
        "run_id": {"$ne": current_run_id},
    },
)
```

## Database (schemaless document store)

Per-environment, MongoDB-like. Use it for state that needs to persist across runs. `access.database` rules in agent YAML limit which collections, documents and fields these tools reach; a denied call returns an `error`. See the agent-yaml reference.

```python
# Insert (single or batch); the collection is auto-created on first write
await db_insert("orders", {"order_id": "ORD-1", "amount": 99.0, "status": "pending"})
await db_insert("orders", [{"order_id": "ORD-2"}, {"order_id": "ORD-3"}])
# {"inserted": [{...full document plus system fields...}], "inserted_count": N}

# Find — note `fields` is a list of field paths, not a mongo-style projection map
result = await db_find(
    "orders",
    filter={"status": {"$in": ["pending", "shipped"]}, "amount": {"$gt": 50}},
    sort={"amount": -1},
    limit=10,                          # default 100, max 1000
    skip=0,
    fields=["customer", "amount"],     # include only these fields (list, not dict); "a.b" comes back as {"a": {"b": ...}}
    distinct="customer",               # unique values of this field
)
# {"documents": [...], "count": N}
# When distinct is set: {"values": [...], "count": N}
# distinct ignores sort, limit, skip, and fields

# Update — sets fields on all matching docs; an empty filter updates every document
# Set a field to None to remove it.
await db_update("orders", filter={"order_id": "ORD-1"}, update={"status": "shipped"})
# {"updated_ids": [...], "updated_count": N}

# Upsert — update the first matching doc, or insert one if none match
await db_upsert(
    "orders",
    filter={"order_id": "ORD-1"},      # natural-key identifier
    update={"status": "shipped"},      # applied on both branches
    insert_only={"source": "etl"},     # applied only when inserting
)
# {"upserted_id": "<uuid>", "operation": "inserted" | "updated"}

# Upsert many — up to 500 items per call, written together (one invalid item writes none)
await db_upsert("orders", items=[
    {"filter": {"order_id": "ORD-1"}, "update": {"status": "shipped"}},
    {"filter": {"order_id": "ORD-2"}, "update": {"status": "pending"}, "insert_only": {"source": "etl"}},
])
# {"results": [{"upserted_id": ..., "operation": ...}, ...], "inserted_count": N, "updated_count": N}

# Delete (filter MUST be non-empty — no accidental drop-all)
await db_delete("orders", filter={"status": "cancelled"})
# {"deleted_ids": [...], "deleted_count": N}

# Count
await db_count("orders", filter={"status": "pending"})
# {"count": N}

# List collections with size info
await db_list_collections()
# {"collections": [{"name": "orders", "document_count": 100, "size_bytes": 50000}, ...], "total": 1}
```

System fields on every document (read-only): `_id` (UUID), `_created_at`, `_updated_at`.

Collection names are at most 50 characters, start with a lowercase letter, and contain only lowercase letters, digits, and underscores. Each upsert needs non-empty `filter` and `update` dicts and updates only the first match. Pass them directly for a single upsert or in each entry of `items` for a batch. On insert, it merges top-level equality fields from `filter`, then `update`, then `insert_only` (later values win). Operator, logical, and dotted filter fields are not copied into the inserted document. A `None` value in `update` removes the field on the update branch and is omitted from an inserted document. `update` keys in `db_update` and `db_upsert` are top-level field names: keys that start with `$` or contain `.` are rejected, so change a nested value by writing its whole top-level field.

Upserts on the same collection run one at a time, so concurrent runs that upsert the same `filter` never create two documents, and each upsert’s `operation` shows whether it inserted or updated a document. Use `db_upsert` with a natural key for deduplication; `db_insert` has no uniqueness check. On failure, database tools return an `error` key with an empty result instead of raising, so Python code must check `error` before using the result. `db_find`, `db_count`, and `db_list_collections` retry timeouts and temporary storage errors twice. `db_upsert` also retries when repeating the call cannot add a second document. For every upsert in the call, the filter must match top-level fields to strings, numbers, or booleans. Filter keys cannot start with `_` or `$`. Both `update` and `insert_only` must keep those values. Other writes are not retried.

### Filter operators and shorthand

Field-equality shorthand: `{"status": "pending"}` is the same as `{"status": {"$eq": "pending"}}`. Use it for simple matches.

Operators: `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`, `$and`, `$or`, `$not`, `$nor`, `$exists`, `$contains`, `$elemMatch`, `$regex`, `$near`. `$regex` matching is always case-insensitive. Once a collection gets large, mark each field searched with `$regex` as searchable (collection **Schema** in the dashboard, the REST API or connic MCP) so those filters use an index; the queries stay the same.

Nested fields use dot notation: `{"address.city": "Berlin"}`.

```python
filter = {
    "$and": [
        {"status": {"$in": ["pending", "shipped"]}},
        {"$or": [{"amount": {"$gt": 100}}, {"priority": "high"}]},
        {"tags": {"$contains": "rush"}},
        {"address.country": "DE"},
    ]
}
```

### Distance search with `$near`

Store coordinates as a `{"lat": number, "lng": number}` object. `$near` matches documents within `maxDistance` meters (optional) by great-circle distance. `db_find` returns them nearest first unless `sort` is set, and adds `_distance` in meters to each document. Use one `$near` per filter, at the top level (not inside `$or`, `$not`, or `$elemMatch`). Documents without numeric `lat`/`lng` never match. In `db_count`, `db_update`, `db_upsert`, and `db_delete` it only filters.

```python
await db_insert("workshops", {
    "name": "Garching",
    "services": ["tires", "inspection"],
    "location": {"lat": 48.2489, "lng": 11.6532},
})

result = await db_find("workshops", filter={
    "services": {"$contains": "tires"},
    "location": {"$near": {"lat": 48.137, "lng": 11.575, "maxDistance": 25000}},
}, limit=10)
# {"documents": [{"name": "Garching", ..., "_distance": 13726.69...}, ...], "count": N}
```

## Files

Project files: one folder tree per environment that keeps files between runs. Agents choose the path when they save; folders are just path prefixes and appear once a file lands in them.

- `file_list(folder="", recursive=False, filter=None, scope="all", sort=None, limit=100, skip=0)` returns `{"folder", "folders", "files", "count", "total"}`. `count` is the number of files on the current page; `total` counts all matching files across pages. `folders` lists direct subfolders when not recursive. `scope="session"` or `"run"` keeps only files written in the current session or run.
- `file_read(path)` returns file metadata and an attachment when the agent calls it directly. The same [model input requirements](https://connic.co/docs/v1/build/connic-models#file-input) apply as for run attachments. The full text of supported text files must fit in the model’s context window. For JPEG, PNG, GIF and WebP images, the model receives a text note if the file signature does not match the MIME type. For MP4, MOV and WebM, the agent receives timestamped frames and motion estimates with the same [zoom options and limits as attached videos](tools-and-python.md#returning-files). Run attachments and files the agent reads directly share a limit of 50 files and 32 MiB per run. Videos from custom tools also count toward the 32 MiB limit. In custom tools, `file_read` returns `{"file": {...}, "content": bytes}` for any file type on a successful read. To get the same result in `run_code`, list `file_read` under `tools`.
- `file_write(path, content=None, mime_type=None, metadata=None, overwrite=False, input_file=None)` writes a file and creates missing folders. Content over 16 MiB is uploaded in parts. A direct model call passes text as `content`. Custom tools also accept bytes, for example to save a PDF for `web_browser_upload(path=...)`. To write bytes in `run_code`, list `file_write` under `tools`. Save an attachment from the run input by passing its name to `input_file`, or its number when names repeat. Provide either `content` or `input_file`. Agents with `file_write` get a numbered "Attached files" list in their input text, and the stored file keeps the attachment's MIME type unless `mime_type` is set. `input_file` works during the run that received the attachment. Under `access.files`, creating a file requires `write`. Replacing a file with `overwrite=True` also requires `read` and `update` on that file. If the file is visible but the update rule denies the change, the write fails. With `overwrite=False` or a hidden file, a taken path stores the new file as `name (2).ext`. The result's `_path` is the real path.
- `file_update(path, new_path=None, metadata=None)` moves or renames a file or a whole folder, and merges metadata into a file (`None` removes a field). Moving onto a taken path fails.
- `file_delete(path, recursive=False)` deletes a file, or a folder with `recursive=True`.
- `file_share_link(paths)` creates links anyone can open to download files, for up to 50 paths the agent can read, and returns `{"links": [{"path", "url", "expires_at"}]}`. Use it to send a report by email or chat. Add it to `tools:` like the other file tools.

Share links: a link works until the environment's share link lifetime ends (`file_share_link_days`, 1 to 365, default 30, in the environment settings), it is revoked, or the file is replaced or deleted. Deleting the environment or project invalidates the link immediately. Sharing the same file version again within a day returns the same link. Downloads through share links count as file downloads. The dashboard Files page lists a file's share links (creator, expiry, status) and revokes them; REST has `POST /v1/projects/{project_id}/files/{environment_id}/share-links/list` (`files.view`) and `.../share-links/revoke` (`files.manage`), connic MCP has `list_file_share_links` and `revoke_file_share_link`.

The `retrieval/` folder holds the files Retrieval keeps for its entries (see [Kept files and share links](#kept-files-and-share-links)). Retrieval manages it: file tools can list and read its files, but `file_write`, `file_update`, and `file_delete` fail there. The `apps/` folder works the same way for the copies of published app instances (see [Apps](#apps)).

Run attachments are kept in the read-only `inputs/` folder. The stored run input gives their paths, such as `inputs/<run ID>/1-invoice.pdf`. Deleting the run removes those files.

Every file carries system fields (`_path`, `_folder`, `_name`, `_mime_type`, `_size`, `_source`, `_agent`, `_run_id`, `_session_id`, `_id`, `_created_at`, `_updated_at`) plus custom metadata. Filters use the `db_find` operators on both. Custom metadata keys must not start with `_`.

```python
from connic.tools import file_list, file_update

result = await file_list("invoices", recursive=True, filter={"status": "new", "_mime_type": "application/pdf"})
for invoice in result["files"]:
    await file_update(invoice["_path"], metadata={"status": "processing"})
```

Files are up to 1 GiB through the dashboard and REST API, 100 MiB through the browser tools. Browser saves evaluate write rules without file size or MIME type and are denied when the folder sets metadata on insert. Restrict an agent with `access.files` rules in agent YAML (see agent-yaml reference); `file.session_id == session.id` limits a rule to files of the current session. The same rules decide which files `file_share_link` can share, which files `retrieval_store(file_path=...)` can import, and which `retrieval_query(share_links=True)` results get links.

## Web

`max_results` is capped at 10.

Each successful `web_search` costs €0.015. `web_read_page` costs €0.015 per extracted page, including each extracted PDF page.

`web_read_page` does not support `x.com`, `twitter.com`, or their subdomains. These requests return an `error` and are not charged.

```python
await web_search(query="connic.co pricing", max_results=5, country=None, include_news=False)
# {"results": [{"title": "...", "url": "...", "content": "..."}]}

await web_read_page(url="https://example.com", follow_redirects=True)
# {"markdown": "...", "url": "..."}  # url = the actually-scraped page (final URL after redirects)
# With follow_redirects=False, a redirect returns an error instead of the target page:
# {"markdown": None, "error": "URL redirected. Set follow_redirects=true to follow the redirect.", "redirect_url": "https://..."}
```

`follow_redirects` defaults to `True`. Pass `False` when you only want to read the exact URL you asked for — the call errors and returns the target in `redirect_url`.

### Browser control

Use `web_browser_*` in the agent's `tools:` list to enable browser control:

```yaml
tools:
  - web_browser_*
```

This enables `web_browser_open`, `web_browser_observe`, `web_browser_read`, `web_browser_act`, `web_browser_close`, `web_browser_screenshot`, `web_browser_mouse`, `web_browser_tabs`, `web_browser_dialog`, `web_browser_eval`, `web_browser_console`, `web_browser_network`, `web_browser_upload`, `web_browser_download`, and `web_browser_pdf`. The agent calls these tools directly. Custom Python tools can import the individual functions from `connic.tools`.

```python
# tools/browser.py
from connic.tools import web_browser_open, web_browser_observe, web_browser_close

await web_browser_open("https://example.com")
# {"status": "active", "url": "...", "snapshot": "..."}
await web_browser_observe()
await web_browser_close()
```

Each run uses one browser, selected automatically for every browser tool call. Calling `web_browser_open(url)` again returns `{"status": "active", "message": "Browser already open"}` without navigating. Use `web_browser_tabs(action="new", url="...")` for another page.

`web_browser_open(url, country="EU", timezone=None)` browses from `country` (an ISO 3166-1 alpha-2 code, or `EU`) and sets the IANA `timezone` that pages use for dates and times, such as `Europe/Berlin`. `timezone` defaults to the main timezone of `country`, and to `Europe/Berlin` for `EU`; it applies to every page and tab until the browser closes. The result includes the `country` and `timezone` in use; `timezone: null` means it could not be set.

`web_browser_observe(interactive_only=False, selector=None, include_urls=False)` reads the current page. Snapshots are cut off at 32000 characters, so narrow long pages with `interactive_only=True` (only elements the agent can act on) or a CSS `selector` such as `main`. `include_urls=True` adds link URLs. `web_browser_read()` returns the current page as Markdown in `content`, using the rendered page and its login state; content over 32000 characters sets `content_truncated`.

`web_browser_act(action, target=None, value=None)` performs an action and returns a new snapshot. Use element references from the latest snapshot, because navigation or page updates can change them.

| Action | `target` | `value` |
| --- | --- | --- |
| `click`, `double_click`, `hover` | Current element reference, such as `@e1` | Omit |
| `check`, `uncheck` | Current checkbox or radio reference | Omit |
| `scroll_into_view` | Current element reference | Omit |
| `fill` | Current input reference | Text to replace the field contents |
| `type` | Optional current element reference; omit for the focused field | Text to insert |
| `select` | Current select reference | Option value |
| `press` | Optional current element reference | Key, such as `Enter` |
| `keydown`, `keyup` | Optional current element reference | Key to hold or release, such as `Shift` |
| `scroll` | Omit | `up`, `down`, `left`, or `right` |
| `navigate` | Omit | HTTP or HTTPS URL |
| `back`, `forward`, `reload` | Omit | Omit |
| `wait` | Omit | Milliseconds from `100` to `10000` |
| `wait_for_text` | Omit | Text to appear on the page |
| `wait_for_url` | Omit | URL or pattern, such as `**/dashboard` |
| `wait_for_selector` | Omit | CSS selector to appear on the page |
| `wait_for_network_idle` | Omit | Omit |

The `wait_for_*` actions give up after 10 seconds and return an error with the current page.

`web_browser_screenshot(full_page=False)` returns a PNG attachment. Check the [model catalog](https://connic.co/docs/v1/build/connic-models#available-models) for image input support. `full_page=True` captures the whole scrollable page. Use viewport screenshots for mouse coordinates. `web_browser_mouse(action, ...)` controls the pointer using viewport coordinates. `web_browser_tabs(action="list")` returns tab IDs for switching or closing tabs. `web_browser_dialog(action, text=None)` accepts or dismisses a pending JavaScript dialog.

`web_browser_eval(script=None, include_snapshot=False, script_path=None, save_to=None)` runs a JavaScript expression of up to 16384 characters in the active tab and returns its JSON value in `result` plus the page `url`. Pass exactly one of `script` or `script_path`; `script_path` runs a JavaScript file from project files of up to 8 MiB. `include_snapshot=True` also waits for the page to settle and returns a fresh snapshot. Promises are awaited; wrap statements that use `return` or `await` in `(async () => { ... })()`. Results over 32000 characters are cut off and set `result_truncated: true`; non-string values then come back as JSON text. `save_to` stores the full result in project files instead (strings as text, other values as JSON, up to 100 MiB) and returns `saved_path` and `size`; a `save_to` ending in `/` keeps the name `result.txt` or `result.json`. A thrown error returns `error_code: "script_error"` with the message in `error`.

```python
from connic.tools import web_browser_eval

await web_browser_eval("[...document.querySelectorAll('h2')].map(h => h.textContent.trim())")
# {"status": "active", "result": ["Pricing", "FAQ"], "url": "...", "snapshot": "..."}
await web_browser_eval(script_path="scripts/collect-rows.js", save_to="exports/rows.json")
# {"status": "active", "saved_path": "exports/rows.json", "size": 812345, ...}
```

`web_browser_console()` returns `console_messages` (`type` and `text`, the 50 most recent) and `page_errors` (`text`, `line`, and `column`, the 20 most recent). Entries accumulate while the browser is open, newest last; `console_truncated` means older entries or long text were cut off.

`web_browser_network(action, filter=None, request_id=None, save_to=None)` records the requests the page makes, such as the JSON its own front end loads. Recording continues across tool calls until `stop` or until the browser closes, so start it before the page loads the data.

| Action | Returns |
| --- | --- |
| `start` | `recording: true`. Clears earlier requests. |
| `list` | `requests` (`id`, `method`, `url`, `status`, `type`, `size` from `Content-Length` when sent), newest last, and `request_count`. `filter` is a URL substring such as `/api/`. `requests_truncated` means only the most recent requests that fit in 32000 characters are listed. |
| `get` | `request` for `request_id`, with `method`, `url`, `status`, `mime_type`, `request_headers`, `response_headers`, `post_data`, and `body` (cut at 32000 characters with `body_truncated`). `body` is `null` once the browser no longer holds it, such as after navigating away, or for binary responses. With `save_to`, the full body is stored in project files. |
| `stop` | `recording: false` and `request_count`. With `save_to`, the recording is stored as a HAR file, which keeps text response bodies up to 2 MB each across navigations. |

With `save_to`, the result includes `saved_path` and `size`; a `save_to` ending in `/` keeps the name `response.json` (or the matching extension) or `network.har`. `Authorization`, `Cookie`, `Set-Cookie`, and `Proxy-Authorization` header values are replaced with `[redacted]` in everything returned or saved, including HAR cookies. Request and response bodies are not redacted. Custom code that must send its own authenticated requests can call `get` with `include_credentials=True` to receive these values unredacted (not allowed with `save_to`); never return them to the model or store them.

```python
from connic.tools import web_browser_network

await web_browser_network("start")
# ... navigate or click so the page loads its data ...
listed = await web_browser_network("list", filter="/api/")
await web_browser_network("get", request_id=listed["requests"][-1]["id"], save_to="exports/")
await web_browser_network("stop")
```

`web_browser_download(target, include_content, save_to=None)` returns `download_id`, `name`, `mime_type`, and `size`. It also captures a download the page starts in a new tab or popup, even one that closes itself. Set `include_content=True` to attach the file for the agent to read, or `False` for metadata only. `web_browser_pdf(include_content, save_to=None)` saves the current page as a PDF and returns the same fields. `web_browser_upload(target, download_id=None, path=None)` selects a downloaded file or saved PDF (`download_id`), or a file from project files (`path`); pass exactly one. Downloads are limited to 25 MiB and remain available until the browser closes. With `save_to`, the file is also stored in project files (see Files below), up to 100 MiB, and the result includes `saved_path`; a `save_to` ending in `/` is a folder that keeps the downloaded name. Files over 25 MiB are saved without an attachment.

The browser closes when its run ends. With sessions enabled, `session.browser` defaults to `true`: runs in the same connic session reuse saved cookies and local storage. `session: true` shares one session across the agent’s runs. Set `session.history: false` to retain the browser profile without conversation history. Runs without a session or with `session.browser: false` use a fresh profile. See [pricing](https://connic.co/pricing) for browser usage rates and environment limits.

For sites that accept passkeys, add a passkey per environment in **Settings → User Credentials & Passkeys** and list its name in the agent's `browser.passkeys`. Every page, tab, and popup then answers that domain's passkey prompts, so the agent signs in by clicking the site's passkey button, and sites with passkey autofill sign in when the page loads. `web_browser_open` returns `passkeys` with each name, domain, and `status`. A `pending` passkey stores the first passkey that the browser registers on its domain (the action's result lists it in `passkeys_saved`); existing passkeys are imported in the dashboard with credential ID, private key, and optional user handle. Private keys never appear in tool results, traces, or logs. The REST API and MCP list, create pending, reset, and delete passkeys but cannot import keys.

Errors are returned in `error`. If an action returns `outcome_unknown`, observe the browser before deciding whether to act again.

## Apps

`app_publish` and `app_preview` are never listed under `tools:`. An LLM agent gets them in every run where an `apps:` entry matches and its app is deployed in the run's environment (see [agent-yaml.md](agent-yaml.md) and [apps.md](apps.md#instances-published-by-agents)).

- `app_publish(app, folder, instance=None)` publishes the static files in a Files folder (with `index.html` at its top) as an instance of the app at `https://<app host>/i/<instance id>/`, or replaces the files of `instance` and keeps its URL. Returns `{"instance", "url", "version", "expires_at", "embed_url"?}`; `embed_url` comes when the entry sets `user` and the context holds one. The model only sees the apps whose `condition` holds. The tool's description includes a guide to each of those apps as deployed (Content-Security-Policy, accepted files and limits, data API endpoints, the app's access rules, lookups and connectors), so the agent's prompt only covers what the pages are for and any shared files of the app's own build.
- `app_preview(instance, full_page=False)` (model-facing only) opens a page published in the same run in the run's browser, through its `embed_url` when there is one, and returns a screenshot with `{"instance", "console_messages", "page_errors"}`: the page's logged errors and warnings (including files its CSP blocked) and uncaught script errors. Counts as browser usage.
- `app_embed_link(app, user, instance=None, expires_in_days=None)` (custom code only) returns `{"url", "expires_at"}`: a link that opens the app, or only that instance, signed in as `user` (an ID, or `{"id", "email"?, "name"?, "groups"?}`), also inside an iframe. Whole-app links default to 30 days, instance links to the instance's lifetime.

`app_publish` and `app_embed_link` work from custom tools and middleware through `connic.tools` for apps listed under the agent's `apps:` and deployed in the run's environment.

```python
from connic.tools import app_embed_link, app_publish

result = await app_publish("reports", "reports/drafts/q3")
link = await app_embed_link("reports", context["user"], instance=result["instance"])
```

## When to use predefined tools vs custom wrappers

Predefined tools are generic. For most projects you'll want thin custom wrappers that bake in project-specific defaults (namespace, collection, filter conventions). This makes the LLM's job easier — it sees `find_pending_orders()` instead of having to construct `$in` filters.

```python
# tools/orders.py
from connic.tools import db_find, db_insert

async def find_pending_orders(limit: int = 10) -> list:
    """List orders with status=pending, newest first.

    Args:
        limit: Max orders to return.

    Returns:
        List of order dicts.
    """
    result = await db_find(
        "orders",
        filter={"status": "pending"},
        sort={"_created_at": -1},
        limit=limit,
        fields=["order_id", "customer", "amount", "_created_at"],
    )
    return result["documents"]


async def save_order(order_id: str, amount: float) -> dict:
    """Persist a new pending order.

    Args:
        order_id: Unique order identifier.
        amount: Total in USD.

    Returns:
        The inserted document.
    """
    return await db_insert("orders", {
        "order_id": order_id,
        "amount": amount,
        "status": "pending",
    })
```

Then reference `orders.find_pending_orders` and `orders.save_order` from the agent. Skip `db_find` in the agent's `tools:` list entirely if you don't want the LLM forming raw queries.
