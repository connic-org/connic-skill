# Tools, middleware, hooks, and the context dict

The Python side of a connic project. All four file types (`tools/*.py`, `middleware/*.py`, `hooks/*.py`, `guardrails/*.py`) are auto-discovered — no decorators, no registration, no imports of the SDK except for SDK result types, special exceptions, `decide`, or predefined tools.

## Tools (`tools/*.py`)

Tools are plain Python functions. connic uses their type hints and docstrings to build the schema shown to the LLM. The docstring tells the model when to call the tool, so write it for the model.

A type-hinted parameter without a default is required. A parameter with a default, including `Optional[T] = None`, is optional.

A parameter typed as a Pydantic model, dataclass, TypedDict, or Enum (also inside `list[...]`, `dict[str, ...]` or `Optional[...]`) gets that type's JSON schema, field descriptions included, and the tool receives an instance, not the raw JSON. Arguments that fail the type's validation return the validation error to the model. A union of several types becomes `anyOf`; `Any` becomes an unconstrained schema. Types Pydantic can't describe fall back to `{"type": "string"}`.

```python
def lookup_invoice(invoice_id: str) -> dict:
    """Look up the status and amount of an invoice.

    Args:
        invoice_id: The invoice identifier (e.g. INV-123)

    Returns:
        A dict with keys: invoice_id, status, amount, currency.
    """
    return {
        "invoice_id": invoice_id,
        "status": "paid",
        "amount": 199.0,
        "currency": "USD",
    }
```

Async is supported and preferred for I/O:

```python
import httpx

async def web_lookup(url: str, timeout: int = 10) -> dict:
    """Fetch a URL and return its body as text.

    Args:
        url: Absolute URL to fetch.
        timeout: Seconds before giving up.

    Returns:
        Dict with status_code and body.
    """
    async with httpx.AsyncClient(timeout=timeout) as client:
        r = await client.get(url)
        return {"status_code": r.status_code, "body": r.text}
```

### Returning files

Return `ToolFile` when the agent needs to inspect a document, image, audio file, video or other binary result. Set the MIME type and supply either inline bytes in `data` or a `uri`.

```python
from connic import ToolFile


def export_invoice(invoice_id: str) -> ToolFile:
    """Generate an invoice PDF for the agent to inspect."""
    pdf = build_invoice_pdf(invoice_id)
    return ToolFile(
        mime_type="application/pdf",
        name=f"invoice-{invoice_id}.pdf",
        data=pdf,
    )
```

`name` and `size_bytes` are optional. Inline byte size is inferred; if supplied, `size_bytes` must match the data length. A tool may return one `ToolFile` or include files alongside JSON and text values in a list or tuple. Raw `bytes` are rejected because they do not identify a MIME type. Check the [connic model catalog](https://connic.co/docs/v1/build/connic-models#file-input) for file input requirements.

For [video analysis](https://connic.co/docs/v1/build/connic-models#video-input), return MP4, MOV or WebM bytes, for example `ToolFile(data=clip_bytes, mime_type="video/mp4")`. connic does not fetch video URLs. For a clip in project files, the agent can call [`file_read`](predefined-tools.md#files) directly.

The agent can analyze up to three clips per turn across run attachments and tool results. Run attachments and files the agent reads directly with `file_read` share a limit of 50 files and 32 MiB per run. Videos from custom tools also count toward the 32 MiB limit. connic tracks motion and selects up to 24 timestamped frames across the clips, prioritizing sudden changes. The overview omits audio. The agent can call `inspect_video` up to twice per turn to check a shorter interval or zoom in. Session history excludes the videos and sampled frames.

### The `context` parameter (auto-injected)

If a tool declares a parameter **named** `context`, connic fills it in and hides it from the LLM. The parameter name controls this behavior, not its type hint: `context` works the same as `context: dict`. Use another name for any parameter the LLM should supply.

```python
async def get_user_orders(context: dict, limit: int = 10) -> list:
    """Return recent orders for the current user.

    Args:
        limit: Max orders to return.

    Returns:
        List of order dicts.
    """
    user_id = context["user_id"]     # set earlier by middleware
    context["tool_calls"] = context.get("tool_calls", 0) + 1
    return await fetch_orders(user_id, limit)
```

`context` carries system fields (`run_id`, `agent_name`, `connector_id`, `timestamp`), the original connector `payload`, and whatever middleware or tools put there. `token_usage` and `duration_ms` are added when agent execution completes and are available to middleware `after()`, not during earlier tool calls.

### Special control flow

```python
from connic import StopProcessing

def gated(resource: str, context: dict) -> str:
    """Edit a resource. Requires write access."""
    if not context.get("allow_write"):
        raise StopProcessing("Write access denied.")  # ends the run, status=completed
    return f"Edited {resource}"
```

- `StopProcessing(msg, publish_outbound=True)` — raise from a tool, middleware, or hook. Ends the *entire run* gracefully (status `completed`, the message becomes the run's output). Used when a precondition isn't met but it's not an error. Pass `publish_outbound=False` to send no [results](connectors.md#results) for this completed run. It does not undo connector tool calls the run already made.
- `AbortTool(result)` — **only** valid inside a `hooks/<agent>.py::before()`. Aborts just *this* tool call, returns `result` to the LLM in place of the real result, and the agent continues. Not for use from inside tool functions.
- `TransferCall(number)` — voice agents only. Raise from a tool or hook to transfer the caller to an E.164 number listed in the voice connector's transfer numbers. See [agent-yaml.md](agent-yaml.md#voice-llm-agent).
- Any other unhandled exception → tool call fails, LLM sees the error and may retry or give up.

These Python exceptions apply to project code. Errors from a remote MCP server are returned to the LLM as tool failures instead. If parallel project tool calls raise `StopProcessing`, the first one observed ends the run.

### Decisions

Use `from connic import decide` to call the [decision model](https://connic.co/docs/v1/build/connic-models#decision-model) from a tool or middleware. Call `await decide("support-triage", input=text)` for a file in `decisions/`, or use `decide.check(...)`, `decide.classify(...)` or `decide.score(...)` for one question. Read `answer.value` and `answer.uncertain` explicitly. Using an answer as a boolean raises `TypeError`. See [decisions.md](decisions.md#decide-in-code).

### Logging

`print(...)` is captured at INFO level, writes to `sys.stderr` at ERROR, and stdlib `logging` at the level you called. Logger names must start with `tools.`, `middleware.`, `hooks.`, or `guardrails.`; `logging.getLogger(__name__)` naturally does so for discovered project modules. Lines appear in **Dashboard → Logs** and the run detail with a source such as `tool.<tool_name>`, `middleware.before`, `hook.<tool_name>`, or `guardrail.<name>`. connic retains up to 500 lines per run. Unhandled custom-code exceptions capture the traceback; intentional `StopProcessing` and `AbortTool` control flow does not log as an error. Environment redaction can replace configured, case-sensitive JSON paths in new structured log records. Serialize the object with `json.dumps(...)` and log that JSON string without a text prefix. Plain text, invalid JSON, and JSON embedded in a longer message are not redacted, so do not log secrets in those forms.

### Environment variables

Project tools read their runtime variables with `os.environ.get(...)`. Configure these in **Dashboard → Project Settings → Variables** (per environment). Sensitive variables are masked in logs. This example reads a non-secret URL setting.

```python
import os
base_url = os.environ.get("BASE_URL", "https://api.example.com")
```

## Middleware (`middleware/<agent-name>.py`)

Auto-attached to the agent with the matching `name`. Defines any of an optional `before`, `after`, and `cleanup`. Each can be sync or async. Middleware and tool hooks can call predefined tools from `connic.tools`, including the browser tools (`web_browser_*`). A browser opened in `before()` uses the session's saved browser profile when the session key can already be resolved.

**Both functions must return their primary argument** — `before` returns `content`, `after` returns `response`. The returned value feeds into the LLM for `before` and goes to the caller for `after`. An implicit `return None` makes the run fail. Modifying `content` or `context` in place is fine; return the primary argument at the end.

```python
from typing import Dict, Any
from datetime import datetime

async def before(content: Dict[str, Any], context: Dict[str, Any]) -> Dict[str, Any]:
    """Runs once before the agent reasons. Mutate content/context, then return content."""
    # Inject the current date as a leading user message part
    today = datetime.now().strftime("%A, %B %d, %Y")
    content["parts"].insert(0, {"text": f"[Today: {today}]"})

    # Put values into context for tools and {placeholders} in system_prompt
    context["user_id"] = content.get("user_id", "anonymous")
    context["tier"] = lookup_tier(context["user_id"])
    return content   # <-- REQUIRED, even if you didn't visibly change `content`


async def after(response: str, context: Dict[str, Any]) -> str:
    """Runs once after the agent finishes. Mutate response, then return it."""
    return response.strip()   # <-- REQUIRED
```

### Delegating to a helper module

When the actual work lives in a helper (`middleware/_auth.py`, `middleware/_common.py`, etc.), the `before`/`after` functions are still the contract surface — they still have to return. A common mistake is to write a thin delegate that drops the return value:

```python
# WRONG — implicit `return None`, the run will fail
from middleware._auth import authenticate

async def before(content, context):
    await authenticate(content, context)
```

```python
# RIGHT — pass `content` through after the helper mutates it/context
from middleware._auth import authenticate

async def before(content, context):
    await authenticate(content, context)   # mutates context in place
    return content
```

```python
# ALSO RIGHT — helper that explicitly returns the (possibly transformed) content
from middleware._auth import authenticate_and_normalize

async def before(content, context):
    return await authenticate_and_normalize(content, context)
```

Either shape is fine — the value returned from `before` is what the LLM sees, and the value returned from `after` is what the caller sees. connic skips `middleware/_*.py` files during discovery, so they can hold shared helpers.

### The `content` shape

`content` is the **LLM-facing message** the agent will reason over. It always has `role: "user"` and a list of `parts`; each part is either text or a binary attachment.

```python
content = {
    "role": "user",   # always "user" on input
    "parts": [
        {"text": "the user's message"},
        {"data": b"raw bytes", "mime_type": "application/pdf"},   # attached file
    ],
}
```

Attach files dynamically by appending another part:

```python
with open("docs/pricing.pdf", "rb") as f:
    content["parts"].append({"data": f.read(), "mime_type": "application/pdf"})
```

File uploads arrive as separate parts next to the text part. To change the text the LLM reads, replace only the text part; setting `content["parts"]` to a text-only list drops every attachment:

```python
files = [part for part in content["parts"] if "text" not in part]
content["parts"] = [{"text": new_text}, *files]
```

### The raw connector payload (`context["payload"]`)

`content` is **not** the raw thing the connector received — connic has already shaped it into the LLM-facing message. The original connector payload (webhook JSON body, form fields, GET query string, Kafka message, etc.) is preserved in `context["payload"]` so middleware can read fields the LLM should never see — auth tokens, identity claims, routing metadata, idempotency keys.

```python
async def before(content, context):
    payload = context.get("payload", {})    # original, untransformed
    # For a JSON webhook body {"auth_token": "abc", "question": "Hello"}:
    #   payload["auth_token"] == "abc"
    #   payload["question"]   == "Hello"
    # For a GET webhook <url>?user_id=123&query=hello:
    #   payload["user_id"] == "123"
    #   payload["query"]   == "hello"
    return content
```

Use `context["payload"]` when you want **request metadata** that the agent shouldn't reason about — most commonly an auth token you're going to verify in middleware:

```python
from connic import StopProcessing

async def before(content, context):
    payload = context.get("payload", {})
    token = payload.get("auth_token")
    if not token:
        raise StopProcessing("Authentication required")
    context["user_id"] = verify_token(token)   # token never reaches the LLM
    return content
```

Use `content` when you want to **change what the agent sees** — attach a document, prepend customer context, redact PII before reasoning, etc. The two are independent: mutating `content` doesn't change `context["payload"]`, and vice versa.

### Calling connector tools from code

`connector(key)` from `connic.tools` calls the [agent tools](connectors.md#agent-tools) of any connector in the run's environment, by the connector's key, from middleware, tools, and hooks while a run is active. Await a tool with its arguments as keyword arguments; it returns the system's answer.

```python
from connic.tools import connector

async def after(response, context):
    if context.get("payload", {}).get("priority") == "urgent":
        await connector("ops-slack").post_message(channel_id="C0123456789", text=response)
    return response
```

- Any tool of the connector's type works: the agent doesn't list it, and the connector needs no trigger or result for the agent. Tool names are in each type's section of [connectors.md](connectors.md).
- connic resolves the connector's credentials, defaults, and formatting server-side; none of them reach the code.
- Calls skip tool hooks and `guardrails.tools`, so put any checks in the code.
- A failure raises an exception with the error and its `code`, such as `The connector <name> is paused`. Calling again after an error is a new call; after `outcome_unknown`, check the system first.
- Each call is a connector run with `trigger_type: tool`. In deployment tests calls never reach the system: mocks answer them as for the model's calls and they are recorded under `<key>__<tool>`.

`send_connector(action_name, payload)` is deprecated: it keeps working until 2027-04-30 for the agents of old middleware outbound links and logs a warning on each run that uses it. Call the type's send tool through `connector(key)` instead, such as `post_message`, `send_email`, or `publish`.

### Recording external costs on the run

When a tool or middleware pays for something outside connic (a translation API, an OCR service), record it on the current run with `record_cost`. The item shows on the run and counts in its cost, Token Usage, dashboards, and token-cost alerts and limits; connic never bills it.

```python
from decimal import Decimal
from connic.tools import record_cost

await record_cost("ocr", Decimal("0.0015"), "USD", description="Invoice scan", quantity=1, unit="pages", external_id=job_id)
```

`record_cost(source, amount, currency, description=None, quantity=None, unit=None, external_id=None)`: `currency` is `"EUR"` or `"USD"`, amounts take up to 12 decimal places (pass a string or `Decimal`, not a float). Recording an `external_id` the run already holds replaces that item. Costs known only after the run go through `POST /v1/projects/{project_id}/runs/{run_id}/cost-items` (permission `runs.costs.record`) or the MCP tool `record_run_costs`. A run holds up to 1,000 items.


### When middleware re-runs

By default `before` runs once. On `type: tool` and `type: workflow` operation retries, it only runs again when `retry_options.rerun_middleware: true`. Each retry rebuilds content from the original payload, while the same `context` accumulates state and exposes the zero-based attempt as `context.get("retry_attempt", 0)`. `after` runs once after all attempts, unless `before` raised `StopProcessing` or the workflow ended with `status: skipped`. LLM model-request, fallback, and tool-reflection retries stay inside the existing run, so they never re-run middleware and the option is ignored for `type: llm`. Any ordinary exception in `before` or `after` fails the entire request.

### Cleanup after every run

`after` only runs when the agent finishes. To release what `before` set up (a lock, a claimed record), define `cleanup(run, context)`. It runs when the run ends, even if `before` stopped or failed. `run` is `{"status": "completed" | "skipped" | "failed" | "cancelled", "error": str | None, "output": str}`. A timeout counts as `failed`. `cleanup` receives `completed` for `StopProcessing` and `skipped` for a skipped workflow.

```python
from connic import StopProcessing

async def before(content, context):
    order_id = context["payload"]["order_id"]
    if not await claim_order(order_id):
        raise StopProcessing("Order is already being processed")
    context["claimed_order_id"] = order_id   # mark that this run holds the claim
    return content

async def cleanup(run, context):
    order_id = context.get("claimed_order_id")
    if order_id:   # skip when before() stopped or failed before claiming
        await release_order(order_id, status=run["status"], error=run["error"])
```

- Runs after `after` and output guardrails; connectors that wait for the result return the response only after it finishes, and it has 30 seconds.
- Exceptions and timeouts in `cleanup` are logged on the run and never change its status.
- Skipped while the run waits for an approval or a workflow step. It runs when the resumed run ends.
- Never runs for a run cancelled before it starts, a run that fails or is cancelled while waiting for an approval, or when the agent process stops unexpectedly. Locks should also carry a timestamp so stale ones expire.

To reject a request from middleware:

```python
from connic import StopProcessing
async def before(content, context):
    if not is_valid(content):
        raise StopProcessing("Invalid request format.")
    return content
```

### End-user authentication and per-run permissions

This is distinct from connic's project **membership and permission groups**, which control who can sign in to the dashboard and manage the project. They do not authenticate the end users whose requests trigger agents.

Authenticating end users — and propagating their identity, permissions, customer scope, etc. into the run — is done in `middleware/<agent>.py::before`. The connector secret authenticates the *caller* (your gateway, your app); the middleware authenticates the *end user* whose data is in the payload.

When the inbound payload already carries a per-user credential like a JWT, you can disable the connector-level secret too (the `Require Authentication` toggle on the webhook/websocket/mcp connector — default on, can be turned off). That collapses both layers into one middleware-side verification step instead of stacking a static shared secret on top of a JWT that already proves more. Leave the connector secret on when the caller is just another service of yours and there's no per-user credential to verify.

A typical pattern: your backend (or a thin proxy in front of the connector) attaches a JWT / OIDC token to the payload. Middleware verifies it, looks up permissions, and hydrates them into `context`. Conditional tools then gate sensitive actions on `context.permissions` from the agent YAML, without duplicating access checks inside tools.

```python
# middleware/support-assistant.py
import os
import jwt  # PyJWT
from connic import StopProcessing

JWKS_URL = os.environ["AUTH0_JWKS_URL"]
AUDIENCE = os.environ["AUTH0_AUDIENCE"]
_jwks_client = jwt.PyJWKClient(JWKS_URL)

async def before(content, context):
    # Read the auth token from the raw connector payload — not from `content`,
    # which has already been shaped into the LLM-facing message.
    payload = context.get("payload", {})
    token = payload.get("auth_token")
    if not token:
        raise StopProcessing("Missing auth token.")
    try:
        signing_key = _jwks_client.get_signing_key_from_jwt(token).key
        claims = jwt.decode(token, signing_key, algorithms=["RS256"], audience=AUDIENCE)
    except jwt.PyJWTError as e:
        raise StopProcessing(f"Invalid auth: {e}")

    # Hydrate identity + permissions into context for tools, prompts, and conditional gates
    context["user_id"]     = claims["sub"]
    context["customer_id"] = claims.get("customer_id")
    context["permissions"] = claims.get("permissions", [])  # list[str]
    return content
```

On a `webhook` with `sync: true`, these stops answer HTTP 200 with the message as output. To answer 401 or 403, stop with a JSON message such as `json.dumps({"status": 401, "message": "Missing auth token."})` and set the connector's `http_status_field` to `status` (see [connectors.md](connectors.md)).

```yaml
# agents/support-assistant.yaml — gate tools by the permissions hydrated above
tools:
  - orders.find_orders                                    # always available
  - admin.delete_order: "'orders:delete' in context.permissions"
  - billing.refund:     "'billing:refund' in context.permissions"
```

Conditional-tool expressions use a restricted expression grammar and are evaluated for each run against `context.*` and `input.*`. If an expression cannot be evaluated, the tool is unavailable for that run. See the [tools-list patterns section](agent-yaml.md#tools-list--patterns) for the full syntax.

Notes:

- **Don't map end users to connic project membership or permission groups.** The Owner, Members, and their groups are for the humans who develop, deploy, and audit the project; there is no API to create a connic Member per end user.
- **Cache external auth lookups in module scope, not in `context`.** A Redis client or a JWKS client should be a module-level singleton — `context` is per-run.
- **Identity can be recorded.** A `user_id` stored in context is persisted with the run and can be used to search and attribute runs.
- **Forward identity to downstream MCP servers.** When a downstream MCP server gates on the end-user (compliance, per-tenant data, audit-trail), use `${context.<key>}` interpolation inside `mcp_servers[].headers` so each MCP call carries the right user. connic substitutes the value per run from the same `context` you populated in `before`; missing values fail the run rather than silently sending an unauthenticated request. See the [MCP header interpolation section](guardrails-schemas-mcp.md#header-interpolation-deploy-time-vs-per-run).
- **Hooks complement, don't replace, this.** Use `hooks/<agent>.py::before` for cross-cutting checks on tool arguments (e.g. "this customer_id matches `context.customer_id`") that are easier to write once than to encode as a conditional-tool expression.

## Tool hooks (`hooks/<agent-name>.py`)

Wraps *every* tool call for the agent. Use it to redact arguments, log, or block specific tools.

```python
from connic import AbortTool

async def before(tool_name: str, params: dict, context: dict) -> dict:
    """Runs before each tool call. Return modified params (or original)."""
    if tool_name == "delete_order" and not context.get("is_admin"):
        raise AbortTool({"error": "Permission denied"})   # tool skipped, LLM sees this dict
    if "order_id" in params:
        params["order_id"] = params["order_id"].upper()
    return params


async def after(tool_name: str, params: dict, result, context: dict):
    """Runs after each tool call. Return modified result."""
    if isinstance(result, dict) and "password" in result:
        result["password"] = "***"
    return result
```

Scope: hooks fire for local tools, predefined connic tools, API-spec tools, connector tools (`tool_name` is the `connector:<key>.<tool>` reference), and tools exposed via `mcp_servers`, whether loaded upfront or found through `discoverable_tools` or `discoverable: true`. For a tool the agent calls through `use_tool`, the hook gets that tool's own name and arguments, never `use_tool`, and `AbortTool`, `StopProcessing`, `guardrails.tools`, and tool conditions work as for tools loaded upfront. `search_tools` and `use_tool` fire no hooks. For an MCP tool, `tool_name` is the server's tool name, `AbortTool` skips the server call, and `after` receives the raw MCP result dict (`content`, `structuredContent`, `isError`), already validated against the tool's output schema. Returning a dict with a `content` list keeps the MCP format (text, files, `isError`); any other value replaces the result as with local tools.

Both hook phases may be synchronous or asynchronous and may omit `context`. `before` can return a dict whose keys are merged into the original tool parameters; returning `None` leaves the parameters unchanged. To remove or rename a parameter, return `ReplaceParams(params)` (`from connic import ReplaceParams`): its dict replaces all parameters. For `tools/` functions and API-spec tools, connic checks the parameters against the tool's schema after `before`, so a hook can rename a required parameter. `after` returns the value passed back to the LLM; returning `None` preserves the original result. `AbortTool` skips execution but marks that tool trace as an error. An ordinary hook exception fails the tool call and is returned to the LLM.

## Custom guardrails (`guardrails/<name>.py`)

Reference from an agent YAML — the **filename must match the `name:` value** (so `name: domain_check` → `guardrails/domain_check.py`):

```yaml
guardrails:
  input:
    - type: custom
      name: domain_check
      mode: block
```

Implementation — `check` may be sync or async and its signature is **exactly** `check(content, context)`. No `config` argument is passed; if you need parameterization, read from `os.environ` or hard-code per-file:

```python
from connic import GuardrailResult

ALLOWED_DOMAINS = ("acme.com", "example.com")

async def check(content: str, context: dict) -> GuardrailResult:
    if not any(d in content for d in ALLOWED_DOMAINS):
        return GuardrailResult(passed=False, message="Off-topic input.")
    return GuardrailResult(passed=True)
```

`GuardrailResult` has three fields: `passed: bool`, `message: Optional[str]`, `details: Optional[dict]`. There is no `redacted_content` field. Use the built-in `pii` or `pii_leakage` type to redact inputs and outputs. `print`, `sys.stderr`, and stdlib logging are captured under `guardrail.<name>`; an exception is auto-logged with its traceback and then handled as a violation according to the rule's mode.

## The `context` dict — full picture

Lives for one run, shared by middleware → tools → hooks → after.

System fields populated by connic and available from `before`, tools, hooks, and `after`:

- `run_id` (str)
- `agent_name` (str)
- `connector_id` (str, if triggered via a connector)
- `timestamp` (ISO 8601)
- `payload` (dict) — the **original connector payload** (webhook JSON body, GET query params, form fields, Kafka message, etc.). This is the raw input before connic shaped it into the LLM-facing `content`. Read it from anywhere — tools and `after` see the same `payload` middleware does.
- `request` (dict, webhook runs only) — the HTTP request that started the run: `method`, `headers`, `query`, `received_at` (when connic received it, UTC ISO 8601), and `body_base64` when available. With `body_omitted: true`, middleware cannot check a signature that requires the raw body. For details, see [verifying the sender](connectors.md#webhook).
- `app` identifies the app (`{"id", "key"}`). `end_user` describes the [app visitor](apps.md#calling-agents-through-connectors) (`{"id", "email", "name", "groups", "signed_in", "claims"}`), including in runs started with `trigger_agent`. connic sets these fields separately from the payload.
- `token_usage` (dict, available in middleware `after`)
- `duration_ms` (number, available in middleware `after`)

Anything else (`user_id`, `is_admin`, `permissions`, etc.) is whatever middleware/tools put there. Keep custom values JSON-serializable and do not overwrite system keys. The full final context is persisted with the run and can be viewed in run details or retrieved through the API; the environment's [sensitive-data redaction](platform.md#environments) paths apply to it. Document a project's expected context keys in a README so collaborators know what's available.

## Common mistakes

- **Forgetting type hints on a tool parameter** — the parameter is still exposed but defaults to `{"type": "string"}` in the LLM-facing schema, which gives the model the wrong guidance for numeric or boolean values. Type-hint parameters so the model can pass the right types.
- **Writing tools without docstrings** — the LLM gets `"No description provided."` and won't know when to call the tool. Docstring is the primary triggering signal.
- **`_`-prefixed files and functions are not exposed as tools** — this includes `tools/_helpers.py`, `tools/utils.py::_internal_fn`, and `__init__.py`. Use a leading underscore for module-private helpers; remove it from functions that should be available as tools.
- **Importing `connic` for tools that don't need it** — import only the SDK types, exceptions, or predefined tools the file uses.
- **Not returning from `before` / `after`.** Both functions must return their primary argument — `return content` from `before`, `return response` from `after`. Implicit `return None` makes the run fail. When the body delegates to a helper, `await authenticate(content, context)` on its own is incomplete; return the content on the next line.
- **Sharing mutable module-level state across runs** — use the per-run `context` dict for invocation state.
- **Naming an LLM-facing parameter `context`** — connic hides it from the LLM and supplies the run context instead. Pick another name.
