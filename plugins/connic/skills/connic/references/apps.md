# Apps

Apps are static frontends declared in code. connic builds each one on every deploy, serves it on its own URL (`https://<key>-<8 hex characters>.connic.app`, plus an optional custom domain), signs visitors in, lets the browser call the app's connectors, and gives browser code read and write access to the environment's database, files, runs, sessions, and approvals, plus search in chosen Retrieval namespaces, under access rules declared next to it. Apps are available on developer, pro, and enterprise.

Apps are unrelated to **user credentials**, which let MCP servers and tools use each end user's own OAuth sign-in or API token (see [guardrails-schemas-mcp.md](guardrails-schemas-mcp.md#per-user-credentials)).

## Files

```
apps/
├── portal.yaml            # declares the app; the file name is its key
└── portal/                # sources: package.json plus a lockfile
    ├── package.json
    ├── package-lock.json  # or pnpm-lock.yaml or yarn.lock
    └── src/
```

- One `apps/<key>.yaml` per app, directly in `apps/`, with the `.yaml` extension. The key starts with a letter or digit and uses letters, digits, `-` and `_` (100 characters max); it can't be set inside the file.
- `apps/<key>/` must exist with a `package.json` and a lockfile, unless the file has no `build` (only with `instances_only: true`); then the folder must not exist. A folder without a matching `.yaml` fails lint.
- Deploys upload the sources without `node_modules`, hidden files, and `dist`, `build`, `out`, and `coverage` folders at the top of each app. Allowed source types: `.js .mjs .cjs .jsx .ts .mts .cts .tsx .vue .svelte .astro .html .htm .css .scss .sass .less .json .jsonc .md .mdx .txt .yaml .yml .toml .svg .xml .webmanifest .graphql .gql .lock` (UTF-8 text) and `.png .jpg .jpeg .gif .webp .avif .ico .woff .woff2 .ttf .otf .mp3 .mp4 .webm .pdf`. Anything else, including files without an extension, fails with `File type '...' not allowed in apps/`.

## `apps/<key>.yaml`

```yaml
# apps/portal.yaml
name: Support portal                # optional, defaults to the key
build:
  command: npm run build            # runs in apps/portal/
  output: dist                      # folder with index.html, relative to apps/portal/
  install: npm ci                   # optional, defaults to the lockfile's install command
  node: "24"                        # "22" or "24" (default)
auth:                               # optional; omit to manage sign-in in the dashboard
  mode: oidc                        # public, oidc or connic
  issuer: https://login.example.com
  client_id: ${PORTAL_CLIENT_ID}
  client_secret: ${PORTAL_CLIENT_SECRET}
  allowed_domains: [example.com]    # optional email domains
  allowed_groups: [support]         # optional, matched against groups_claim
connectors: [support-chat]          # apps_only connectors the browser may call
domain: portal.example.com          # optional active custom domain of the project
embed:                              # optional; sites that may show the app in an iframe
  origins: [https://app.example.com, https://*.example.com]
allowed_ips: [203.0.113.0/24]       # optional; networks that may open the app
lookups:                            # documents resolved once per request
  member:
    collection: members
    where: doc.email == user.email
access:                             # what the browser may read and change; the rest is denied
  database:
    tickets:
      read: doc.author_id == user.id or member.role == "agent"
      insert: user.signed_in == true
      update: doc.author_id == user.id
      set:
        author_id: user.id
  files:
    reports/:
      read: "'support' in user.groups"
  runs:
    read: run.context.end_user.id == user.id
  retrieval:                        # Retrieval namespaces the browser may search
    help:
      search: true
environments:                       # omit to deploy to every environment
  Staging:
    auth:
      mode: connic
      groups: [Admin]
  Production: {}
dev:                                # connic dev environments the list doesn't name
  auth:
    mode: connic
```

| Field | Rules |
| --- | --- |
| `name` | 1 to 200 characters, no `${VAR}`. |
| `build` | Required unless `instances_only: true`. |
| `build.command` | Required, one line, no `${VAR}`. |
| `build.output` | Required folder inside the app, such as `dist`. It must contain `index.html`. |
| `build.install` | Defaults to `npm ci`, `pnpm install --frozen-lockfile`, or `yarn install --frozen-lockfile` by lockfile. |
| `build.node` | `"22"` or `"24"`, default `"24"`. |
| `auth` | See [Sign-in](#sign-in). |
| `connectors` | Keys of `connectors/*.yaml` files with `apps_only: true`. See [Calling agents](#calling-agents-through-connectors). |
| `domain` | Hostname or ID of an active custom domain of the project that no connector or other app uses. |
| `content_security_policy` | One line, up to 4,000 characters; replaces the default policy. |
| `instances_only` | `true` serves only the instances agents publish; every other page answers 404. See [Instances](#instances-published-by-agents). |
| `embed.origins` | Up to 20 origins that may frame the app: `https://host[:port]`, `https://*.example.com`, or `http://localhost`, `http://127.0.0.1`, `http://<name>.localhost`. Omit `embed` to manage them in the dashboard. See [Embedding](#embedding-and-embed-links). |
| `allowed_ips` | Up to 100 IPv4 or IPv6 addresses and CIDR ranges (`203.0.113.0/24`, `2001:db8::/48`); a single address becomes `/32` or `/128`, and a range with host bits set fails. Visitors from other addresses get 403 on every page, file, data API call, and connector call. Omit it to manage the list in the dashboard (`update_app` `allowed_ips`). |
| `lookups`, `access` | See [Access rules](#access-rules). |
| `environments` | Environment names, matched exactly; a name that doesn't exist fails the deploy. An override replaces the whole top-level value of `name`, `auth`, `connectors`, `domain`, `content_security_policy`, `embed`, `allowed_ips`, `lookups`, or `access`; `null` removes a top-level `domain`, `content_security_policy`, `lookups`, or `access`. Set `allowed_ips: null` to manage the list in the dashboard. The app keeps its current list until you change it. `build` and `instances_only` are the same everywhere. |
| `dev` | Same fields as an override, for every `connic dev` environment that `environments` doesn't name (quick tests included). With `environments`, those get the app only when `dev` is set; `dev: {}` keeps the top of the file. Dev environments have their own Variables (quick tests start without any), so put Variable-based sign-in overrides and `domain: null` here. |

`${VAR}` works only in `domain` and in `auth.issuer`, `auth.client_id`, and `auth.client_secret`, resolved at deploy from the target environment's Variables; `client_secret` must be a variable.

## Building

- Static output only. Vite (React, Vue, Svelte, Solid), Angular, Astro, Next.js with `output: "export"`, SvelteKit with adapter-static, and Nuxt `generate` work. Server rendering, API routes, framework middleware, and on-request image optimization don't run: put that logic in an agent behind an `apps_only` connector (a `type: tool` agent can answer without a model call).
- A deploy installs with the install command in a clean Node environment, runs `build.command`, checks for `<output>/index.html`, and fails with the build output in the deployment log otherwise. A rollback serves the older build again.
- Builds get no Variables. The app reads its settings at runtime from `/_connic/config.json`, so one build serves every environment.
- Paths without an extension try `<path>.html`, `<path>/index.html`, then `index.html`, so client-side routing works. A missing file with an extension gets the build's `404.html` when it has one.
- Default `Content-Security-Policy`: `default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; font-src 'self' data:; connect-src 'self'; frame-ancestors 'self'; base-uri 'self'; form-action 'self'; object-src 'none'`. Calls to other origins, third-party scripts, or frames need `content_security_policy`; Next.js static exports need `script-src 'self' 'unsafe-inline'`. The app's embed origins are added to `frame-ancestors` of the default; with `content_security_policy`, set `frame-ancestors` there.

## Sign-in

| Mode | Who can open the app | `user.id` |
| --- | --- | --- |
| `public` | Anyone with the link | An ID connic derives per app from a secret visitor cookie |
| `oidc` | People your OpenID Connect provider signs in, optionally limited by `allowed_domains` (email domains) and `allowed_groups` (matched against the `groups_claim` claim, default `groups`) | The ID token's `sub` |
| `connic` | Members of the project, optionally limited to the permission groups in `groups`; the owner always passes | The connic user ID |

- `oidc` needs `issuer` (https), `client_id`, and `client_secret`. Register a web app at the provider with the redirect URI `https://api.connic.co/v1/apps/auth/callback` (shown as `sign_in.redirect_uri` in the dashboard and connic MCP `get_app`). `openid`, `profile`, and `email` are always requested; `scopes` adds more. An ID token with `email_verified: false` gives the visitor no email, so `allowed_domains` turns them away. In the dashboard and connic MCP, changing `issuer` or `client_id` needs the client secret again.
- `connic` suits internal tools and staging apps. Customers' users belong on `oidc` or `public`; don't make them project members.
- **Where it's set, per setting (sign-in and custom domain):** declared in `apps/<key>.yaml`, code wins and the dashboard and connic MCP can't change it (409). Not declared, it's managed under **Apps → Details → Settings** in the dashboard or with connic MCP `update_app` (permission `apps.manage`). A new app with no `auth` anywhere uses `connic` for every project member. When a file stops declaring a setting, its last value stays and the dashboard takes it over, so a deploy never silently changes who can open an app.
- Changing sign-in ends the app's sessions. Sessions last up to 12 hours; connic renews the short-lived sign-in token on the visitor's requests and checks access again each time (project membership for `connic`, the domain and group rules for `oidc`).
- Without a session, page navigations redirect to sign-in and every other request gets 401 `{"error": "Sign-in required"}`. On 401, send the visitor to `/_connic/login?return=<path>`.

Reserved paths on every app host:

| Path | What it does |
| --- | --- |
| `/_connic/config.json` | `{app: {key, name}, environment, auth, connectors, login_url, logout_url}`; the URLs are `null` on public apps |
| `/_connic/me` | The visitor: `{user: {id, email, name, groups, signed_in}, app: {key, name}}` |
| `/_connic/login?return=/path`, `/_connic/logout` | Start sign-in, sign out |
| `/_connic/c/<connector key>` | The app's connectors |
| `/_connic/db/...`, `/_connic/files/...`, `/_connic/retrieval/search`, `/_connic/runs...`, `/_connic/sessions...`, `/_connic/approvals...` | [Data endpoints](#data-endpoints) |

## Calling agents through connectors

```yaml
# connectors/support-chat.yaml
type: webhook
config:
  sync: true          # apps call webhooks that wait for the result, or websocket connectors
apps_only: true
triggers: [support-assistant]
```

```js
const response = await fetch("/_connic/c/support-chat", {
  method: "POST",
  headers: { "content-type": "application/json" },
  body: JSON.stringify({ message: "Where is my order?" }),
});
const { result } = await response.json(); // the webhook's response with sync: true
```

- `apps_only: true` is a top-level connector field for `webhook` connectors with `config.sync: true` and `websocket` connectors. Such a connector accepts only requests connic forwards from the apps that list it; its secret and **Require Authentication** no longer apply.
- Calls must come from the app's own pages: a request with another `Origin` or a cross-site `Sec-Fetch-Site` gets 403 `{"error": "Only same-origin requests are allowed"}`, and a WebSocket handshake must carry the app's `Origin`.
- A connector listed by an app must be deployed to every environment the app is; lint reports a mismatch.
- WebSocket: ``new WebSocket(`wss://${location.host}/_connic/c/support-chat`)``, with the [websocket message protocol](connectors.md#websocket). An optional last segment, `/_connic/c/<key>/<connection id>`, names the connection; IDs are per end user. A new connection with the ID of an open one replaces it (the older gets `CONNECTION_REPLACED`, close 4009), and answers the visitor missed while disconnected arrive once they reconnect with that ID, e.g. after a phone locks. Keep one ID per tab and see [reconnect](connectors.md#websocket).
- The connector's `rate_limit` works as on its regular URL, and `per_ip` sees the visitor's IP.
- Runs started through an app get `context["app"]` (`{"id", "key"}`) and `context["end_user"]` (`{"id", "email", "name", "groups", "signed_in", "claims"}`), set by connic from the forwarded request, never from the payload. `claims` are the visitor's OIDC ID token claims and show in run traces like the rest of the context. On public apps `end_user` is the anonymous visitor: the per-app `id` from the visitor cookie, `email` and `name` null, `groups` and `claims` empty, `signed_in` false. The agent's access rules see the same visitor as `user`. Agents it starts with `trigger_agent` get the same `end_user` in their context and as `user`.

```python
# middleware/support-assistant.py
from connic import StopProcessing


async def before(content, context):
    user = context.get("end_user") or {}
    if not user.get("signed_in"):
        raise StopProcessing("Sign in to use the assistant.")
    context["customer_email"] = user["email"]
    return content
```

`session: {key: context.end_user.id}` keeps one conversation per visitor, and `credential.user: context.end_user.id` in `mcp_servers` uses the visitor's own token for an MCP server.

In the Playground, enable **Run as app visitor**, select an app in the environment, and enter the visitor details. The visitor's `claims` are empty. This option requires `apps.embed`. A rerun keeps the original visitor and app when it runs in the same environment and the caller has `apps.embed`. Test cases set the app and visitor with [`app` and `end_user`](cli-and-dev.md#connic-test).

## Access rules

Apps use the same access rules as agents (`access` and `lookups` in agent YAML; see the agent-yaml reference). Docs: `https://connic.co/docs/v1/build/access-rules`.

`access` lists, per resource, the operations the browser may perform. A missing resource or operation is denied. Each rule is an expression string; YAML `true` and `false` become `"true"` and `"false"`. The key `"*"` (quoted) covers every collection, folder, or namespace without its own entry; a named entry wins even when empty (`secrets: {}` next to `"*": {read: true}` denies everything on `secrets`).

| Resource | Operations | Record name |
| --- | --- | --- |
| `database.<collection>` | `read`, `insert`, `update`, `delete`, plus `set` and `fields` | `doc`: stored fields plus `doc.id`, `doc.created_at`, `doc.updated_at` |
| `files.<folder>` | `read`, `write`, `update`, `delete`, plus `set` (metadata) | `file`: `path`, `folder`, `name`, `size`, `mime_type`, `metadata.<key>`, `session_id`, `created_at`, `updated_at` |
| `runs` | `read`, `cancel` | `run`: `id`, `agent`, `status`, `context`, `input`, `output`, `queued_at`, `ended_at`, `duration_ms` |
| `sessions` | `read`, `delete` | `session`: `id`, `agent`, `state`, `created_at`, `updated_at` |
| `approvals` | `read`, `decide` | `approval`: `id`, `agent`, `tool`, `params`, `status`, `context` (its run's), `created_at` |
| `retrieval.<namespace>` | `search` | none: the rule decides for the whole namespace |

Every rule may use `user` (`id`, `email`, `name`, `groups`, `claims`, `signed_in`) and the lookup names. Database `insert` and `update` and files `write` and `update` may also use `new`, always the record after the write including `set` fields: on insert each document the browser sends, on database update each document after the change (the fields in `update` plus the stored values of the rest; a field set to `null` is gone), on upload `{path, size, mime_type, metadata}`, on file update the file after the change. In database `update` rules use `new` only through its fields (`new.status`) and don't compare two fields of `new`. `set` values may use `user` and lookups only. `user.groups` holds the OIDC groups claim or the connic permission group names; `user.claims` holds the OIDC ID token claims (`{}` otherwise).

```yaml
access:
  database:
    tickets:
      read: doc.author_id == user.id or member.role == "agent"
      set:
        author_id: user.id               # plain value: written on insert
        updated_by:
          value: user.id
          writes: [insert, update]
      fields:
        internal_notes: member.role == "agent"   # per-field rule over doc
  files:
    uploads:
      set:
        uploaded_by: user.id             # metadata written on upload
```

`fields` rules: a field comes back only from documents where its rule holds (checked on the document as returned, so a find's `fields` list must include what the rule reads); a filter, sort, or distinct on a field whose rule doesn't hold for every document is denied; an insert or update that sends the field needs its rule for that document. `set` and `fields` names and each part of a lookup's `values` path must not start with `_` or `$` or contain dots.

Grammar: comparisons (`==`, `!=`, `<`, `<=`, `>`, `>=`, `in`, `not in`, and `is`, `is not` with `null`, `true`, or `false` only), `and`, `or`, `not`, parentheses, dot and subscript paths, and string, number, boolean, null, list, and object literals. Comparisons take values, not other conditions. No calls, arithmetic, unary minus, or `_`-prefixed attributes; 2,000 characters max.

How rules apply:

- `read`, `delete`, and the stored-record part of `update`, `cancel`, and `decide` are **filters**. connic evaluates the parts that don't use the record per request and turns the rest into a query filter ANDed with the browser's filter, so results, counts, and paging only ever include allowed records. A rule that is false for every record returns 403 `Access denied`; a single record the rule excludes returns 404.
- `insert` and files `write` are checked against `new` before the write. `set` fields are written by connic, overriding what the browser sent; if one can't be evaluated the write is denied. An update that names a `set` field returns 400, and so does an insert that sends a field `set` writes only on update.
- `upsert` needs `insert` and `update`: it updates the first document the rules let change or inserts one the insert rule allows, and returns 403 when the filter matches only documents the rules hide.
- **Three-valued logic.** A comparison whose side is missing or null (a missing field, a null `user.email`, a lookup that found nothing) is unknown. `not` keeps it unknown, `and` and `or` combine it the usual way (`false and unknown` is false, `true or unknown` is true), and a rule that ends unknown denies. Only a comparison with the literal `null` tests for null: `doc.x == null` holds when `x` exists and is null, and `doc.x != "v"` doesn't match documents where `x` is null or missing.
- **Typed values.** Each JSON type equals only its own (`true` isn't `1`, `"1"` isn't `1`); `<`, `<=`, `>`, `>=` compare two numbers or two texts. `x in [...]` compares typed list items, `x in <object>` checks its keys, and `x in <text>` is exact equality, not a substring test (`"x" in doc.tags` matches a tags array or object key). Timestamps compare as instants, written as ISO 8601 strings. `doc.id`, `run.id`, `approval.id`, and `status` take only `==`, `!=`, `in`, `not in`.
- **Size.** A rule's database or files filter must stay within depth 10, 100 branches per `and`/`or`, 256 terms, and 1,000 values per `in`. The deploy rejects rules that exceed it; if values known only per request (such as a long `user.groups`) push a filter over, the request fails with 500 `An access rule makes a database filter that is too large: ...`.
- Files: folder keys are normalized without slashes (`reports/` is `reports`). A rule covers its folder and everything below; the most specific folder wins, and `"*"` covers the whole tree including the root. Moving a file also needs the target folder's `write` rule. Uploads never overwrite: a taken path gets a numbered name, and the completed file's `_path` is the real one.
- File listing is one level deep and shows only subfolders that hold files the visitor can read under their own folder's rule. A folder no entry covers can be listed when a rule folder below it is readable; it returns those subfolders with `files: []`. With no readable rule folder at or below it, listing returns 403.
- Retrieval: a namespace follows the most specific entry that holds it, `"*"` covers the rest. A search covers the namespace searched and every namespace below it whatever their own rules (searching `help` also returns `help.internal`), and the visitor can read the content and metadata of every entry there; keep content for different audiences in separate namespaces such as `public.help` and `internal.help`. Entries without a namespace can't be searched from an app. Retrieval search stays off the REST API and connic MCP, so apps and agents (`retrieval_query`) are the only ways to search outside the dashboard.

**Lookups** resolve once per request, only when a rule uses them: the oldest document in `collection` matching `where` (which may use `doc` and `user` only), as its fields plus `id`, `created_at`, `updated_at`, or `null` when nothing matches. With `values: <field path>`, the lookup is instead the list of that field's values in every matching document (`doc.team_id in teams`); more than 1,000 matching documents fail the request with 500 `The lookup <name> found more than 1000 documents. Narrow its where.` Every comparison with a null lookup is unknown, so it denies even under `not`. Names must be identifiers other than `user`, `doc`, `new`, `file`, `run`, `session`, `approval`, `true`, `false`, `null`.

**Public visitors.** On a public app, `user` is `{id, email: null, name: null, groups: [], claims: {}, signed_in: false}`. The `id` is derived per app from a secret visitor cookie, so knowing it doesn't let anyone act as that visitor, but clearing cookies or switching browsers gives a new ID and loses access to records tied to the old one. Rules on `user.email` or `user.name` never match a public visitor, not even documents whose field is null. Sign-in can be switched to public in the dashboard, so state the intent explicitly where it matters: `user.signed_in == true and doc.author_id == user.id`.

**Checks and errors.** `connic lint` checks syntax and which names each rule may use. The deploy (and every `connic dev` upload) also compiles each rule and fails with `apps/<key>.yaml: <yaml path>: <reason>`:

| Error | Fix |
| --- | --- |
| `'new' isn't available here; use doc, user` | Only insert, update, and files write/update see `new`. |
| `unknown name 'x'` | Declare the lookup or fix the name. |
| `unsupported expression element Call` (or `BinOp`, `USub`) | No calls or arithmetic; compare values directly. |
| `use is and is not only with null, true or false` | Use `==` or `!=` for other values. |
| `compare values, not conditions; combine comparisons with and, or and not` | Don't nest a comparison inside another, such as `(doc.a == 1) == true`. |
| `it compiles to a database filter that is too large: ...` | Shorten long `or` chains and `in` lists. |
| `private attribute '_id' isn't allowed` | Use `doc.id`, `doc.created_at`, `doc.updated_at`. |
| `can't compare two fields of doc` | Compare a record field with a value, `user`, or a lookup. |
| `can't compare fields of doc with new` | Check `new` and `doc` in separate comparisons. |
| `compare fields of new, such as new.status` | In database `update` rules, use `new` only through its fields. |
| `can't compare two fields of new; compare a field with a value` | In database `update` rules, compare each field of `new` with a value. |
| `compare doc fields with a value, e.g. doc.done == true` | No bare record fields. |
| `doc.id can only be compared with ==, !=, in and not in` | No ordering on ids or `status`. |
| `file has no field x; use path, folder, ...` / `compare file.metadata fields, e.g. file.metadata.owner` | Custom file fields live under `file.metadata.<key>`. |
| `connector 'x' needs apps_only: true in connectors/x.yaml` | Set it, or remove the connector from `connectors`. |
| `auth.groups: permission group 'x' doesn't exist in this project` | Use an existing permission group name. |
| `Apps aren't enabled for this project's plan` | Apps need developer, pro, or enterprise. |

## Data endpoints

Browser code calls these paths on its own host. A request with another `Origin` or a cross-site `Sec-Fetch-Site` is refused. Writes (every method except GET and HEAD) also need `Origin` equal to the app's origin and `Content-Type: application/json`, including the bodyless `POST /_connic/runs/<id>/cancel` and `DELETE /_connic/sessions/<id>`; anything else gets 403 `{"error": "Only same-origin JSON requests are allowed"}`. Bodies are limited to 1 MB (413). A `fetch` from the page meets these rules; other sites and servers can't use the endpoints. Data requests never start runs: call a connector for that.

| Request | Body or query | Response |
| --- | --- | --- |
| `GET /_connic/me` | | `{user, app}` |
| `POST /_connic/db/<collection>/find` | `{filter?, sort?: {field: 1 \| -1}, limit? (default 25, max 100), skip?, fields?}` | `{documents, count, total}` |
| `POST /_connic/db/<collection>/count` | `{filter?}` | `{count}` |
| `POST /_connic/db/<collection>/insert` | `{document}` or `{documents}` (max 50) | 201 `{inserted, inserted_count}` |
| `POST /_connic/db/<collection>/update` | `{filter, update}` (non-empty filter; `null` removes a field) | `{updated}` |
| `POST /_connic/db/<collection>/upsert` | `{filter, update, insert_only?}` (insert takes filter equalities, `update`, `insert_only`) | `{id, operation: "updated" \| "inserted"}` |
| `POST /_connic/db/<collection>/delete` | `{filter}` (non-empty) | `{deleted}` |
| `POST /_connic/files/list` | `{folder?, filter?, limit?, cursor?}` | `{folder, folders, files, count, total, next_cursor}` |
| `POST /_connic/files/download` | `{path}` | `{url, expires_at}` |
| `POST /_connic/files/upload` | `{path, size, mime_type?, metadata?}` | 201 `{upload_id, path, size, part_bytes, part_count, upload_url, token, expires_at}` |
| `POST /_connic/files/update` | `{path, new_path?, metadata?}` (metadata merges; `null` removes a key) | the file |
| `POST /_connic/files/delete` | `{path}` | `{deleted}` |
| `POST /_connic/retrieval/search` | `{namespace, query (max 1,000 characters), limit? (default 5, max 20), min_score? (0 to 1, default 0.3)}` | `{results: [{entry_id, namespace, content, score, metadata, file_path?}]}`, best match first |
| `GET /_connic/runs` | `?agent&status&limit&cursor` | `{runs, next_cursor}` |
| `GET /_connic/runs/stats` | `?agent&days` (1 to 90, default 7) | `{days, total, statuses, average_duration_ms, daily: [{day, runs}]}` |
| `GET /_connic/runs/<id>` | | run |
| `POST /_connic/runs/<id>/cancel` | | run |
| `GET /_connic/sessions` | `?limit&cursor` (default 25, max 100) | `{sessions, next_cursor}`, most recently updated first, without events; a page can hold fewer than `limit` and still have a `next_cursor` |
| `GET /_connic/sessions/<id>` | | `{session: {id, agent, state, created_at, updated_at}, events}` |
| `DELETE /_connic/sessions/<id>` | | `{deleted: true}` |
| `GET /_connic/approvals` | `?status=pending\|approved\|rejected\|timeout` | `{approvals}` (up to 100, pending first) |
| `POST /_connic/approvals/<id>/decide` | `{approved, message?, response?}` | approval |

- A run is `{id, agent, status, input, output, error, context, queued_at, started_at, ended_at, duration_ms}`, with `input` and `output` as raw strings. An approval is `{id, run_id, agent, tool, params, message, response_label, status, created_at, resolved_at, reason}`; `decide` needs `response` when `response_label` is set.
- Filters use the [`db_find` operators](predefined-tools.md#filter-operators-and-shorthand). Collection system fields are `_id`, `_created_at`, `_updated_at`; file filters use `_path`, `_folder`, `_name`, `_size`, `_mime_type`, `_created_at`, `_updated_at`, and metadata keys at the top level.
- Errors are `{"error": "..."}`: 400 `<field>: <message>` (unknown body keys are rejected too), 401 `Sign-in required`, 403 `Access denied`, 404 for records the rules exclude, 429 `Too many requests. Try again in a minute.` Each visitor gets 300 reads, 60 writes, and 30 Retrieval searches per minute, each app 6,000, 1,200, and 600; public visitors are counted by IP. Debounce search-as-you-type.

```js
async function connic(path, body) {
  const response = await fetch(`/_connic/${path}`, {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify(body ?? {}),
  });
  if (response.status === 401) {
    location.href = `/_connic/login?return=${encodeURIComponent(location.pathname)}`;
  }
  if (!response.ok) throw new Error((await response.json()).error);
  return response.json();
}

const { documents } = await connic("db/tickets/find", { filter: { status: "open" }, sort: { _created_at: -1 } });
```

### File transfers

`upload_url` and the download `url` are same-origin paths under `/_connic/files/transfer/`. Requests from other sites are refused, writes need the app's `Origin`, and on sign-in apps every transfer needs a session.

1. `POST /_connic/files/upload` checks the folder's `write` rule and returns `upload_url` (`/_connic/files/transfer/uploads/<upload_id>`), `token`, `part_bytes`, and `part_count`.
2. Send each part with `PUT {upload_url}/parts/{n}?token=<token>`, `n` from 1, exactly `part_bytes` bytes except the last (at most 16 MiB, with a `Content-Length`: send a `Blob` slice, not a stream).
3. Finish with `POST {upload_url}/complete?token=<token>`, which returns the file. `DELETE {upload_url}?token=<token>` aborts.

```js
const upload = await connic("files/upload", { path: `reports/${file.name}`, size: file.size, mime_type: file.type || undefined });
const token = encodeURIComponent(upload.token);
for (let n = 1; n <= upload.part_count; n++) {
  const part = file.slice((n - 1) * upload.part_bytes, n * upload.part_bytes);
  await fetch(`${upload.upload_url}/parts/${n}?token=${token}`, { method: "PUT", body: part });
}
const stored = await (await fetch(`${upload.upload_url}/complete?token=${token}`, { method: "POST" })).json();
```

`POST /_connic/files/download` checks the `read` rule and returns `{url: "/_connic/files/transfer/download?token=...", expires_at}`, a short-lived link to GET (Range requests work), for example as an `href` or `src`.

A Retrieval search result has `file_path` when the entry's file is kept in Files, under `retrieval/<namespace parts>/<entry id>` (see [platform.md](platform.md#retrieval)). To open it, request a link with `files/download`; that needs a `read` rule for the folder, such as `files: {retrieval/help: {read: true}}` next to `retrieval: {help: {search: true}}`.

## `connic dev`

- `connic dev` uploads `apps/*.yaml` and `connectors/*.yaml` with the other project files (not the app sources) and applies them to the session's test environment like a deploy: routes, sign-in, access rules, and connectors. Rule and connector errors show as `Upload failed: ...`.
- The session's environment gets an app whose file has no `environments`, names it in `environments`, or sets `dev`. For any other app, it prints the reason instead of building it. The app's connectors must reach the dev environment the same way, so a connector file with `environments` needs `dev` too.
- It builds each app locally by running `build.command` in `apps/<key>/` and uploads the output folder, then prints `<key> → <url>`. It doesn't run the install command: install dependencies in `apps/<key>/` first. Node.js must be on `PATH`.
- It watches `apps/<key>/` (ignoring `node_modules`, hidden files, the output folder, and the top-level build folders) and rebuilds when contents change, or when the app's `build` settings change. A failed build prints its output and keeps the last good build live.
- `/_connic/` paths only exist on the app's host, so test sign-in, connectors, and data against the printed URL rather than the framework's own dev server. Test environments serve apps uncached.

## Limits

| | developer | pro | enterprise |
| --- | --- | --- | --- |
| Apps per environment | 2 | 5 | 5 (custom plans can differ) |
| Build output per app | 25 MB | 25 MB | 25 MB |
| App build time per deploy | 10 minutes | 10 minutes | 10 minutes |

The free plan has no apps; a deploy that declares one fails. Build output is also limited to 20,000 files per deploy. App sources count toward the 50 MB deploy upload, with a 20 MB budget of their own. Custom domains need pro or enterprise. `connic dev` uploads have the same output limit.

## Bot protection on public apps

Anyone who opens a public app can call its connectors, and every call starts a run. Before putting an LLM agent behind a public app:

- Set the connector's `rate_limit` (`total` and `per_ip`; see [connectors.md](connectors.md)).
- Add a challenge widget from a bot-protection service to the page and send its token with each request, for example in an `x-challenge-token` header. Verify the token in the agent's middleware with the service's server-side verification API, keeping its secret in Variables, and stop the run when it fails.
- Add the service's script and frame origins to `content_security_policy`; the default policy only allows the app's own origin.
- Challenge tokens are usually single-use, so prefer a webhook connector with `sync: true` and a fresh token per request; on a WebSocket every message is its own run.

```python
# middleware/support-assistant.py (requirements.txt: httpx)
import os

import httpx
from connic import StopProcessing


async def before(content, context):
    token = (context.get("request") or {}).get("headers", {}).get("x-challenge-token")
    if not token:
        raise StopProcessing("Verification required.", publish_outbound=False)
    async with httpx.AsyncClient(timeout=10) as client:
        response = await client.post(
            os.environ["CHALLENGE_VERIFY_URL"],  # the service's verification endpoint
            data={"secret": os.environ["CHALLENGE_SECRET"], "response": token},
        )
    if not response.json().get("success"):  # field names depend on the service
        raise StopProcessing("Verification failed.", publish_outbound=False)
    return content
```

Webhook runs carry the request in `context["request"]` with lowercase header names; see [verifying the sender](connectors.md#webhook).

## Instances published by agents

Agents publish pages (a report with charts, a dashboard for one question) as instances of an app. Each instance is served at `https://<app host>/i/<instance id>/` with the app's sign-in, data access rules, connectors, and CSP.

```yaml
# agents/analyst.yaml (LLM agents only)
apps:
  - app: reports                        # key of apps/reports.yaml; each app once
    condition: context.user.role != null   # optional, conditional-tools grammar
    max_age_days: 90                    # optional; default: kept until deleted
    user: context.user                  # optional; ID or {id, email?, name?, groups?} from middleware
```

```yaml
# apps/reports.yaml
instances_only: true    # pages outside /i/<id>/ answer 404; base files stay reachable
build:                  # optional with instances_only: components, styles, chart libraries
  command: npm run build
  output: dist
auth:
  mode: connic
```

- Declare every app the agent lists in `apps/` and include it in the agent's target environment. `connic lint` checks that the declaration exists. `connic plan --env <name>` and the deploy warn when the app isn't deployed to that environment; the agent can't publish to it there.
- The agent gets the `app_publish` and `app_preview` tools automatically in each run where at least one entry's `condition` holds and its app is deployed to the run's environment; `app_publish`'s `app` argument only offers those apps. Don't list either under `tools`.
- Flow: the agent writes static files with `file_write` into a folder (with `index.html` at its top), then calls `app_publish(app, folder, instance=None)`. Result: `{"instance", "url", "version", "expires_at", "embed_url"?}`. `embed_url` is there when the entry sets `user` and the context holds one.
- Publishing again with `instance` replaces all files and keeps the URL; `version` increments. The instance must belong to the same app.
- `app_preview(instance, full_page=False)` opens a page published in the same run (through its `embed_url` when there is one) in the run's browser and returns `{"instance", "console_messages", "page_errors"}` plus a screenshot: the errors and warnings the page logged, including files its CSP blocked, and uncaught script errors. The agent fixes the files and publishes the same instance again. It counts as browser usage. Prefer it over `web_browser_*` for checking published pages.
- The agent can only publish files its file access rules let it read. Allowed file types are the app source types; the total size is capped by the plan's build output per app, each file by 16 MiB, and the count by 20,000 files. Errors come back as the tool's error.
- Instance pages load the base build's files by absolute path (`/assets/...`), so put shared components and styles in the app's build and let the agent write only the page. The default CSP keeps instance pages on the app's own host.
- Lifetime: kept until deleted, or `max_age_days` after the first publish (republishing doesn't extend it). Instances outlive their run and session. Deleting one removes its files and ends its embed links. Retired apps stop serving their instances; deleting the environment deletes them.
- No limit on the number of instances. A copy of each instance's files lives in Files under `apps/<key>/<instance id>/` and counts as Files storage; agents and Files can read `apps/` but never write, move, or delete there.
- Custom code: `from connic.tools import app_publish` takes the same arguments and returns the same result. The app must be listed under `apps` and deployed in the run's environment. The entry's `condition` only controls which apps the model sees.

## Embedding and embed links

- `embed.origins` (or **Settings → Embedding** in the dashboard when the file omits `embed`) decides which sites may show the app in an iframe.
- An embed link opens the app, or one instance, signed in as a user you name (`id` required; `email`, `name`, `groups` optional), on any sign-in mode, also inside an iframe. Rules see that user as `user`; runs started from the app get it as `context.end_user` with `signed_in: True`.
- Lifetime: whole-app links 30 days, instance links as long as the instance; `expires_in_days` overrides. Links are reusable until they expire or are revoked; each opening starts a 12-hour session. A revoked link's sessions end at the next renewal (within 10 minutes).
- An instance link opens only that instance; other pages of the app answer 404 for that visitor.
- The session lives in the `__Host-connic_app_embed` cookie (`SameSite=None; Partitioned`). Browsers that refuse cookies in iframes get an "Open in new tab" page.
- Ways to create one:
  - Agent: `user: context.<path>` on the `apps` entry; `app_publish` returns `embed_url`. The user always comes from the context, never from the model.
  - Custom code: `from connic.tools import app_embed_link`; `await app_embed_link(app, user, instance=None, expires_in_days=None)` returns `{"url", "expires_at"}` for apps listed under `apps` and deployed in the run's environment.
  - Backend: `POST /v1/projects/{project_id}/apps/{app_id}/embed-links` with an API key that has `apps.embed`; body `{"user": {...}, "instance_id"?, "expires_in_days"?}`; returns `{"id", "url", "expires_at"}`. `GET` on the same path lists links (`apps.view`, optional `?instance_id=`); `DELETE .../embed-links/{link_id}` revokes (`apps.embed`).
  - connic MCP: `create_app_embed_link`, `list_app_embed_links`, `revoke_app_embed_link`.
- A link signs in whoever holds it: create it when it's shown and keep `expires_in_days` short for whole-app links.

## Managing apps

The dashboard's **Apps** page lists each environment's apps with their URL, sign-in, and last-7-day stats; **Details** has **Settings** (custom domain, sign-in, embedding origins), **Instances**, **Embed links** (list and revoke), **Stats**, and **Access** (the deployed rules). Viewing needs `apps.view`; changing settings and deleting instances needs `apps.manage`; creating and revoking embed links needs `apps.embed`. connic MCP has `list_apps`, `get_app`, `update_app` (including `embed_origins`), `get_app_stats`, `list_app_instances`, `delete_app_instance`, `create_app_embed_link`, `list_app_embed_links`, and `revoke_app_embed_link` (see [platform-mcp.md](platform-mcp.md)). The only public REST routes for apps are the embed-link routes.

Two per-app settings live only in **Details → Settings** and `update_app`, never in `apps/<key>.yaml`:

- `default_url` (default `true`): an app with a custom domain answers on both its `connic.app` address and the domain. `false` redirects the `connic.app` address to the custom domain, keeping path and query. It needs an active custom domain, and removing the domain turns it back to `true`.
- `powered_by` (default `true`): every HTML page the app serves ends with a small "Powered by connic" line in the page's own font and color, except pages shown in an iframe. `false` turns it off for that app.
