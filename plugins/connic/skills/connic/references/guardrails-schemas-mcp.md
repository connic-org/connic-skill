# Guardrails, output schemas, MCP, and API spec tools

These four features all live in the agent YAML and shape what the agent *can* take in, send out, or call.

## Output schemas

Set a JSON Schema for an LLM agent's structured output. Files live in `schemas/<name>.json`. Reference one by its bare name, without the extension, in YAML. If the file is missing or invalid, `connic lint` and deployment fail.

```yaml
# agents/sentiment.yaml
version: "1.0"
name: sentiment
type: llm
model: connic/gpt-5.6-luna
description: "Classify input sentiment"
system_prompt: "Classify the user input as positive, neutral, or negative."
output_schema: sentiment-result   # schemas/sentiment-result.json
```

`schemas/sentiment-result.json`:

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "sentiment": { "type": "string", "enum": ["positive", "neutral", "negative"] },
    "score":     { "type": "number" },
    "reason":    { "type": "string" }
  },
  "required": ["sentiment", "score"]
}
```

Schemas follow the JSON Schema standard. connic honors the keywords the model needs to produce conforming output and validates the parsed response against them. If the final answer contains invalid JSON or fails schema validation, connic can ask the model to correct it once. The correction counts toward `max_iterations`. The run fails if the corrected answer is still invalid.

| Category | Keywords |
| --- | --- |
| Structure | `type`, `properties`, `required`, `items`, `description`, `default`, `additionalProperties` (set to `false` to forbid extras), `nullable` / `"type": ["...", "null"]` |
| Values | `enum`, `const` |
| Numbers | `minimum`, `maximum`, `exclusiveMinimum`, `exclusiveMaximum`, `multipleOf` |
| Strings | `minLength`, `maxLength`, `pattern` |
| Arrays | `minItems`, `maxItems` |

The top-level schema must have `"type": "object"`. Properties can use `string`, `number`, `integer`, `boolean`, `array`, `object`, or `null`.

Output schemas apply only to LLM agents.

## Guardrails

Set rules in the agent YAML under `guardrails.input` for requests, `guardrails.tools` for individual tool calls and `guardrails.output` for replies.

**Ordering matters.** The normal flow is input → input guardrails → `before` middleware → agent execution → `after` middleware → output guardrails → `cleanup` middleware → response. Input guardrails therefore cannot see values that middleware sets on `context` — `context["user_id"]`, `context["permissions"]`, anything you hydrate from a JWT — because none of it is populated yet. Input guardrails see the raw `content` string (plus auto-populated system fields such as `context["payload"]` and `run_id`). Output guardrails run after `after` middleware, so they see its final response and the fully enriched `context`.

Concrete consequences:

- **Don't do user-permission gating in a custom input guardrail** — there's no middleware-set `user_id` to check against. Either parse the credential out of `content` / `context["payload"]` inside the guardrail itself, or do the permission check in middleware (use `StopProcessing` to reject) or with conditional tools in the agent YAML. The latter two are the recommended path.
- **Reading from `context["payload"]` in an input guardrail is fine** — `payload` is a system field, populated before guardrails fire.
- **Output guardrails can use middleware-set context** for anything that depends on identity, tenancy, or per-run state.

```yaml
guardrails:
  input:
    - type: prompt_injection
      mode: block                    # block | warn | review
    - type: pii
      mode: redact                   # block | warn | review | redact
      entities: [email, phone, ssn, credit_card, iban, ip_address, api_key]
    - type: topic_restriction
      mode: block                    # block | warn | review (no redact)
      allowed_topics: [support, billing]
      off_topic_message: "I can only help with support or billing."
    - type: regex
      mode: block                    # block | warn | review (no redact)
      patterns:
        - pattern: "secret.*"
          message: "Request blocked."
    - type: moderation
      mode: block
      categories: [hate, harassment, self_harm, violence, sexual, illegal_activity, dangerous_instructions]
    - type: custom
      name: domain_check             # guardrails/domain_check.py
      mode: block
      fail_run: true                 # mark blocked runs as 'failed' instead of 'completed'

  output:
    - type: moderation
      mode: block
    - type: pii_leakage
      mode: redact                   # block | warn | review | redact
      entities: [ssn, credit_card, api_key]
    - type: system_prompt_leakage
      mode: block
    - type: data_exfiltration
      mode: block
    - type: relevance
      mode: warn
    - type: regex
      mode: block
      patterns:
        - pattern: "internal-only"
          message: "Output contains internal-only content"
```

Older files nest these settings under `config:`. That still loads, and `connic lint --fix` moves them onto the rule. A setting can't appear in both places.

### Modes

- `block` rejects the request or replaces the response with a rejection message. For tool calls, the agent receives an error and can continue without executing the tool.
- `warn` — log it and continue.
- `redact` replaces each detected entity with a placeholder such as `[EMAIL_REDACTED]`, `[SSN_REDACTED]` or `[CREDIT_CARD_REDACTED]` and continues. Only input and output rules of type `pii` or `pii_leakage` can redact content.
- `review` — pause the run until a person approves or rejects in **Project → Approvals**. `on_rejection` sets what a rejection does; see [Questions in guardrails](decisions.md#questions-in-guardrails).

### Decision questions

A rule can ask the [decision model](https://connic.co/docs/v1/build/connic-models#decision-model) about the request (input), the reply (output), or a tool call's parameters (`guardrails.tools.<tool-ref>`). Use a question in place of `type`.

```yaml
guardrails:
  input:
    - check: Does the message ask for another customer's data?
      mode: block
      min_confidence: 0.7
      on_uncertain: review       # a person decides when the answer is uncertain
```

A `check` triggers the rule on yes; `classify` and `score` need a `when` expression, and `use: <decision>.<question>` asks a question from `decisions/`. See [decisions.md](decisions.md#questions-in-guardrails) for all fields.

Every guardrail evaluation is recorded as a trace span. Violations appear in the trace timeline with the rule name, status, direction, provider, and detection details. A guardrail span has status `passed`, `blocked`, `warned`, `review` or `redacted` and direction `input`, `tool` or `output`.

### Built-in types

**Input**: `prompt_injection`, `pii`, `moderation`, `topic_restriction`, `regex`, `custom`.

**Output**: `moderation`, `pii_leakage`, `system_prompt_leakage`, `data_exfiltration`, `relevance`, `regex`, `custom`.

Tool rules can run built-in or custom checks on the call arguments. See [Approvals](agent-yaml.md#approvals) for conditional reviews.

`topic_restriction` and `relevance` use the agent model by default. Set `model` on the rule to choose another model.

### Provider-backed guardrails

Configure a supported managed provider with `provider`:

```yaml
guardrails:
  input:
    - type: prompt_injection
      mode: block
      provider: lakera           # default | lakera (for prompt_injection)
```

Set `provider` to `openai` or `perspective` for `moderation`, or to `lakera` for `prompt_injection`. The remaining built-in types do not need a provider setting. For `topic_restriction` and `relevance`, see [decision questions in guardrails](decisions.md#questions-in-guardrails) for confidence thresholds and handling uncertain answers.

### Common rule fields

- `mode` accepts `block`, `warn`, `review` or `redact` (see [Modes](#modes)).
- `rejection_message` sets the reply for a blocked input or output.
- `fail_run: true` marks a run blocked on input or output as `failed`. The default is `completed`.
- `off_topic_message` (topic_restriction only): the canned response.

### Type-specific settings

| Type | Typical direction | Important settings |
| --- | --- | --- |
| `prompt_injection` | input | `sensitivity: low \| medium \| high` (default `medium`); optional `provider: lakera` |
| `pii` | input | `entities`: any of `email`, `phone`, `ssn`, `credit_card`, `iban`, `ip_address`, `api_key`, `de_tax_id`, `de_vat_id`, `de_social_security`, `de_id_card`, `de_passport` (default all). Card, IBAN, tax ID, VAT ID and social security numbers must pass their check digit; tax IDs, ID card and passport numbers, and digit-only phone numbers need a context word before them (`Steuer-ID`, `Ausweis`, `Tel.`) |
| `moderation` | input/output | `categories`; external-provider `threshold` (default `0.7`); optional `provider: openai \| perspective` |
| `topic_restriction` | input | `allowed_topics` or `blocked_topics`; `off_topic_message`; optional `model` (default agent model) |
| `regex` | input/output | `patterns`: a list of `{pattern, message}` objects |
| `pii_leakage` | output | `entities` (default `ssn`, `credit_card`, `api_key`) |
| `system_prompt_leakage` | output | `similarity_threshold` from 0 to 1 (default `0.6`) |
| `relevance` | output | optional relevance `context`; optional `model` (default agent model) |
| `data_exfiltration` | output | `allowed_domains` (default none, so every external domain is flagged) |

### Blocking and the `after` middleware

When an **input** guardrail blocks, the agent and `middleware/<agent>.py::before` are skipped and the rejection message is returned. The `after` middleware still runs on that rejection message by default — so it post-processes every response, blocked or not. To skip it on a block (matching how `before` and output guardrails are skipped), set the top-level `run_after_on_block` key under `guardrails:`:

```yaml
guardrails:
  run_after_on_block: false   # default true — skip `after` middleware when an input guardrail blocks
  input:
    - type: topic_restriction
      mode: block
      allowed_topics: [support, billing]
```

`run_after_on_block` is a top-level guardrails key (a sibling of `input`/`output`), not a rule setting.

### Custom guardrails

The filename must match `name:` exactly.

```yaml
guardrails:
  input:
    - type: custom
      name: domain_check          # guardrails/domain_check.py
      mode: block
```

```python
# guardrails/domain_check.py
from connic import GuardrailResult

ALLOWED_DOMAINS = ("acme.com", "example.com")

async def check(content: str, context: dict) -> GuardrailResult:
    if not any(d in content for d in ALLOWED_DOMAINS):
        return GuardrailResult(passed=False, message="Off-topic.")
    return GuardrailResult(passed=True)
```

The `check` function can be synchronous or asynchronous, and its signature is **exactly** `(content: str, context: dict)` — no `config` argument is passed in. `GuardrailResult` fields are `passed: bool`, `message: Optional[str]`, `details: Optional[dict]`. `content` holds the response text for output rules and the call arguments as a JSON string for tool rules. Only the built-in `pii` and `pii_leakage` types support redaction.

`print`, `sys.stderr`, and stdlib `logging` output is captured under `guardrail.<name>` in Logs and the run detail. If a custom guardrail raises, connic logs the traceback under that source and handles it as a violation according to the rule's [mode](#modes).

## MCP servers

Connect external MCP (Model Context Protocol) servers to expose their tools to the agent. Tools from a configured server are **auto-loaded** into the agent — you do **not** list them again under `tools:`.

`mcp_servers:` connects a connic agent to remote Streamable HTTP endpoints. These connections are separate from the plugin's bundled connic MCP connection, which uses OAuth.

```yaml
mcp_servers:
  - name: docs
    url: https://mcp.context7.com/mcp
    headers:
      X-Tenant-Id: "${TENANT_ID}"               # ${VAR} resolves at deploy time from Project variables
      X-User-Id: "${context.user_id}"           # ${context.<path>} resolves per run from the run context
      X-Customer: "${context.customer.id}"      # dotted paths into nested dicts work
    tools: [read_file, list_directory]          # optional filter — limits which tools are exposed
    discoverable: false                          # true = LLM searches for tools on demand

  - name: internal
    url: http://mcp.internal:8080/mcp
    bridge: ${INTERNAL_BRIDGE_ID}                # tunnel through connic bridge for private endpoints
```

If a server requires authentication, use credentials issued for that server and configure them in **Project Settings → Variables** before referencing them in its required headers. If it requires each end user's own account, use [per-user credentials](#per-user-credentials).

The optional `tools:` field **inside** the `mcp_servers[]` block filters which of the server's tools the agent sees. There is no `api:` prefix for MCP tools — that prefix is reserved for API-spec tools (next section). MCP tools appear in the agent's tool list under their own names.

With `discoverable: true`, the LLM searches for matching tools by natural-language query during a run instead of seeing them all upfront. Use it when a server exposes hundreds of tools.

### Header interpolation: deploy-time vs per-run

Two substitution syntaxes are supported inside `headers:` values. They run in this order and don't conflict:

| Syntax | Resolved | Source | Typical use |
| --- | --- | --- | --- |
| `${VAR}` | Once, at deploy time | Environment variables (Project Settings → Variables) | Service-level secrets that are the same for every run — bearer tokens, API keys |
| `${context.<dotted.path>}` | On every run | The run's `context` dict (populated by `middleware/<agent>.py::before`) | Per-user identity propagation — `X-User-Id`, `X-Customer`, anything else that must change per invocation |

**Rules and gotchas for `${context.<path>}`:**

- The path is a dotted lookup into the per-run `context` dict — `${context.user_id}`, `${context.customer.id}`, etc. Only dict keys, no arbitrary attribute access.
- Keys starting with `_` are reserved and not interpolable (paths like `${context._system}` are rejected).
- Resolution is **strict**: a missing key raises `KeyError`, a `None` value raises `ValueError`, and the run fails. This is deliberate — identity propagation that silently falls back to an unauthenticated call would be worse than a hard failure. When the key is legitimately absent for some runs, add a `condition:` to the server (next section) so it is skipped instead.
- `${context.*}` only works in `headers:`. The `url:` field, the `bridge:` field, and the `tools:` list resolve `${VAR}` env-vars only.
- Populate the referenced keys in `middleware/<agent>.py::before` (the user-auth pattern in [tools-and-python.md](tools-and-python.md#end-user-authentication-and-per-run-permissions) shows the full flow). Tools that run before middleware can't see them.

This is the right way to forward the **authenticated end user's identity** to a downstream MCP server that needs to know who is acting (compliance servers, per-tenant data servers, anything that gates on user). connic itself doesn't propagate user identity for you; you set the headers, and you set what goes into them in middleware.

### Conditional and optional servers

Two per-server fields decide how a server takes part in a run:

- `condition:` is evaluated at the start of every run, after `before` middleware, with the same grammar as conditional tools (`context.*`, `input.*`, `true`, `false`, `null`). When it is false or references a missing key, the server is not connected and its tools are hidden for that run. It is checked before header interpolation, so a condition on the header's context key skips the server when that key is missing instead of failing the run.
- `optional: true` lets the run continue without the server when connecting or listing its tools fails, for example with a 401 because a stored token was revoked. Without it, that failure fails the run. It does not relax header interpolation.

Per-user credentials that only some users have, with a fallback tool for everyone else:

```yaml
mcp_servers:
  - name: analytics
    url: https://analytics.example.com/mcp
    headers:
      Authorization: "Bearer ${context.analytics_token}"
    condition: context.analytics_token != null
    optional: true

tools:
  - analytics.get_connect_link: context.analytics_token == null
```

MCP failures are recorded in `context["mcp_errors"]`, keyed by server name, for example `{"analytics": {"stage": "discovery", "status": 401}}`. `stage` is `discovery` (connecting or listing tools) or `call` (a tool call). `status` is `401` when the server rejected the credentials and `None` otherwise. Read it in `after` middleware to drop a revoked credential so the next run offers the reconnect path:

```python
async def after(response, context):
    if context.get("mcp_errors", {}).get("analytics", {}).get("status") == 401:
        await delete_analytics_token(context["user_id"])
    return response
```

A discovery failure on a server without `optional: true` fails the run, so `after` does not run for it.

### Per-user credentials

Use this when a service acts for one person and accepts only that person's token, with no shared API key. A user credential, set per environment in **Settings → User Credentials & Passkeys**, has one of two kinds:

- **OAuth sign-in (`oauth`):** authorization URL, token URL, client ID and secret, client authentication (request body or basic header), scopes, optional `resource`, return URLs, and an optional bridge for token URLs inside a private network. Register the client with the provider first, using the redirect URL shown on that page; connic does not discover authorization servers or register clients automatically.
- **API token (`token`):** only return URLs. End users paste a token they created in the service, or the customer's backend stores it.

```yaml
mcp_servers:
  - name: sisense
    url: https://bi.example.com/mcp
    credential:
      name: sisense           # user credential name in the deployment's environment
      user: context.user_id   # context.* path set by before middleware after verifying the user
      connect_tool: true      # only for agents with a person who can open a link
```

`credential` cannot be combined with an `Authorization` header; connic sends `Authorization: Bearer <token>`. Deploying fails when a referenced credential is missing from the environment. The former `oauth: {app, user, connect_tool}` still works; `connic lint` warns and prints the `credential` replacement.

Users connect in one of three ways:

- **Connect link from the customer's application:** `POST /v1/projects/{project_id}/user-credentials/{credential_id}/connect-links` with a project API key and `{"user_id": "...", "return_url": "..."}` returns a single-use `url` valid for 10 minutes. The user signs in with the provider (`oauth`) or pastes their API token (`token`). `user_id` must be the value middleware later puts at the `user` path. `return_url` must match one of the credential's return URLs; the browser returns there with `connic_oauth=connected`, `denied`, or `failed`. Without it, connic shows a confirmation page. `GET` and `DELETE` on `/user-credentials/{credential_id}/users?user_id=...` check and disconnect a user. connic MCP exposes the same operations. The `/oauth-apps` paths still work.
- **Token from the customer's backend (`token` only):** `PUT /v1/projects/{project_id}/user-credentials/{credential_id}/users` with `{"user_id": "...", "token": "...", "expires_at": "..."}` stores the token; `expires_at` is optional. connic MCP has no tool for this, so tokens never pass through a model.
- **From a conversation:** with `connect_tool: true`, a user without a token gets a `connect_<server name>` tool instead of the server's tools. It returns `{url, expires_at}`; the agent shares the link and the user's next message (a new run) can use the server. Voice agents never get the tool. Agents without a person in the loop, such as Kafka or cron consumers, should leave it off and rely on users who already connected.

Custom tools read the token with `connic.tools.user_credential(name, user)`, which returns the current token or `None` and masks it in traces. After the service rejects it, call `user_credential(name, user, rejected=token)`: connic refreshes an OAuth token, or deletes a pasted one so the user connects again.

At run time:

- No value at the `user` path, or no stored token for that user: the server is left out of the run, like a false `condition`.
- OAuth tokens expiring within five minutes are refreshed first when the provider issued a refresh token. Tokens past their `expires_at` count as missing.
- On a 401 from the server, connic refreshes once and retries. Without a refresh token the stored token is deleted, `mcp_errors` records the 401, and the user has to connect again.
- A failure to load the token follows `optional`.
- Refresh tokens never reach the runner, and tokens are not logged or traced.

Notes:

- Bridge IDs come from **Project Settings → Bridge** and are how you reach private MCP servers running inside your network.
- The server's host and port must be present in the bridge agent's `ALLOWED_HOSTS`.
- A single agent can declare up to 50 MCP servers.
- MCP is supported only on LLM agents. External servers must use remote Streamable HTTP; stdio is not supported. connic consumes tools only, not standalone resources, prompts, subscriptions, Tasks, or MCP Apps extensions.
- Authentication uses static or interpolated headers, or `credential` for per-user OAuth sign-in or API tokens through an environment user credential. Automatic OAuth discovery and dynamic client registration are not supported.
- Tools are listed at the start of every run. If a server can't be reached or rejects the request, the run fails unless the server sets `optional: true`. A later MCP tool error is traced and returned to the LLM in the current run; connic does not replay the agent or blindly retry a tool that may have produced side effects.
- Tool calls are traced. MCP tool annotations, structured results, and UI resource metadata attached to tools are preserved.

## API spec tools

Import an OpenAPI 3.x spec and the SDK auto-generates one tool per operation. Configure in **Dashboard → composer Settings → Add API Spec**.

Steps:

1. Set a name used as the prefix, e.g. `stripe`: at most 64 characters, starting with a lowercase letter and containing only lowercase letters, digits, and underscores.
2. Upload a JSON/YAML spec or supply a URL (refresh on demand).
3. Override the base URL if needed. Only public HTTP(S) destinations are supported.
4. Configure auth: Bearer token, API Key (header), or basic. Credentials are stored securely and injected at request time.

`$ref` expansion must be acyclic and is capped at 50 levels, 100,000 traversals, 100,000 resolved nodes, and 8 MiB of resolved output.

Tool naming:

- With `operationId`: converted to snake_case with the action verb at the end (`createCharge` → `charge_create`). If no verb is detected, the HTTP method is appended.
- Without: derived from path + verb (`GET /users` → `users_get`, `GET /users/{id}` → `users_by_id_get`).
- Common prefixes like `/api/v1` and `/v2` are stripped.

Reference in agent YAML:

```yaml
tools:
  - api:stripe.charge_create
  - api:stripe.*                # all operations
  - api:stripe.charge_*         # prefix wildcard
```

Each API spec lives in its own namespace — `api:stripe.charge_create` and `api:internal.charge_create` are independent tools.

After import, individual tools can be enabled or disabled and given custom names or descriptions. Disabled tools do not resolve through exact references or wildcards. Refreshing a URL-sourced spec synchronizes operations by HTTP method and path while retaining custom names, descriptions, and enabled states for matching operations. Redeploy agents in standard environments after editing or refreshing a spec they use. A `connic dev` session reads API spec tool configuration from its dev environment when it loads agent files.

Tool hooks in `hooks/<agent>.py` fire for local custom tools, predefined connic tools, `api:` tools, and tools served by MCP servers. See [tools-and-python.md](tools-and-python.md#tool-hooks-hooksagent-namepy) for what `after` receives and can return.

## When to use which

- **Output schemas** — when downstream code parses the agent's response. Replaces brittle prompt-engineering for JSON.
- **Guardrails** — when you need policy enforcement for PII, topic scope, or prompt injection at run boundaries.
- **MCP servers** — when the tools you need already exist as an MCP server (Context7, your internal tools, third-party MCP catalogs).
- **API spec tools** — when you want endpoints of a public HTTP(S) REST API exposed without writing wrapper functions.
- **Custom Python tools** — when you need project-specific logic, want to combine multiple API calls, or need to bake in defaults the LLM shouldn't have to think about.
