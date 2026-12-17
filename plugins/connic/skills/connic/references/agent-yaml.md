# Agent YAML reference

Each YAML file in `agents/` defines an `llm` (default), `workflow` or `tool` agent.

## Text LLM agent — full schema

Every agent requires `version`, `name` and `description`. LLM agents also require `model` and `system_prompt`. Workflow agents require `steps`, and tool agents require `tool_name`. Everything else is optional with defaults noted inline.

This YAML configures a connic agent, separate from the plugin's bundled connic MCP connection.

```yaml
version: "1.0"
name: support-assistant            # kebab-case; filename should match but isn't required to
type: llm                          # default; can be omitted
model: connic/glm-5.2-fast         # exact connic catalog ID; no provider key
fallback_model: anthropic/claude-sonnet-4-6   # BYOK fallback; uses Project credentials
description: "Customer support agent with billing access"   # REQUIRED

system_prompt: |
  You are a concise support agent.
  User: {user_id} on {tier} tier.   # interpolated from context; unmatched placeholders stay literal
  Use tools when helpful.

temperature: 0.1                   # default 1.0; range 0.0–2.0
timeout: 45                        # seconds for one run; minimum 5; no default; capped by the plan's run timeout (connic.co/pricing)
max_iterations: 8                  # default 100; minimum 1
max_concurrent_runs: 20            # default 1; minimum 1
reasoning_effort: high             # auto is the default; supported overrides are model-specific
reasoning_budget: 4096             # optional; only for models that accept a raw token budget

tools:                              # max 200 combined with generated approval.inputs tools; MCP server tools and discoverable_tools don't count
  - billing.lookup_invoice          # tools/billing.py::lookup_invoice
  - math.calculator.*               # all public funcs in tools/math/calculator.py
  - search.web_*                    # prefix wildcard (fnmatch)
  - retrieval_query                # predefined connic tool
  - trigger_agent                   # predefined: call another agent
  - premium.refund: context.tier == 'pro'   # conditional tool — context.* or input.*
  - connector:acme-jira.get_issue   # tool of the connector with key acme-jira; the model sees acme-jira__get_issue

discoverable_tools:                 # indexed for on-demand search, not loaded upfront
  - rare_tools.*                    # auto-injects `search_tools` + `use_tool` into the agent
tool_search:
  rerank_model: connic/decision-1   # optional; ranks discoverable tools by relevance, not only keywords

output_schema: invoice              # schemas/invoice.json

retry_options:
  attempts: 3                       # attempts for the model being retried/operation; max 10
  attempt_timeout: 120              # positive seconds per full LLM request/stream; capped by remaining run time
  initial_delay: 10                 # initial delay; range 0–300 seconds
  max_delay: 30                     # generated backoff cap; range 1–300 seconds
  rerun_middleware: false           # only for operation retries on tool and workflow agents

guardrails:
  run_after_on_block: true          # default; set false to skip the `after` middleware when an input guardrail blocks
  input:
    - type: prompt_injection
      mode: block                   # block | warn | review (redact only valid for pii / pii_leakage)
    - type: pii
      mode: redact
      entities: [email, phone, ssn]
    - check: Does the message ask for another customer's data?   # a decision question (decisions.md)
      mode: block
  tools:
    premium.refund:
      - condition: param.amount > 50
        mode: review
    connector:acme-jira.get_issue:
      - mode: review
  output:
    - type: system_prompt_leakage
      mode: block

mcp_servers:                        # max 50 servers per agent
  - name: docs
    url: https://mcp.context7.com/mcp
    headers:
      X-Tenant-Id: "${TENANT_ID}"               # ${VAR} = Project variable (resolved at deploy time)
      X-User-Id: "${context.user_id}"           # ${context.*} = per-run value from middleware
    tools: [read_file]              # optional filter; omit for all of the server's tools
    discoverable: false
    bridge: ${INTERNAL_BRIDGE_ID}   # optional connic bridge id for private MCP endpoints
    condition: context.user_id != null  # optional; connect only when true (conditional-tool grammar)
    optional: false                 # true = run continues without this server if connecting fails
    credential:                     # optional per-user OAuth sign-in or API token; no Authorization header allowed with it
      name: docs                    # user credential name in the environment (Settings → User Credentials & Passkeys)
      user: context.user_id         # context.* path holding the end user's ID
      connect_tool: false           # true = connect_<server> tool returns a connect link when not connected

browser:
  passkeys: [insurer]               # max 10 passkey names from Settings → User Credentials & Passkeys; deploy fails if one is missing

apps:                               # LLM agents only; adds app_publish and app_preview when an entry applies (see apps.md)
  - app: reports                    # key of apps/reports.yaml, deployed to this environment; each app once
    condition: context.user != null # optional; offer the app only when true (conditional-tool grammar)
    max_age_days: 90                # optional; delete published instances N days after first publish
    user: context.user              # optional; ID or {id, email?, name?, groups?}; app_publish adds embed_url

session:                           # true = one shared session; false/null/omitted = off
  key: context.chat_id              # optional context.* or input.* path; omitted/null = shared
  ttl: 86400                        # inactivity seconds, min 60; expired sessions are deleted; omitted/null = no expiry
  history: true                     # retain conversation history across runs
  files: true                       # false = files from earlier runs become short notes in the history
  browser: true                     # retain browser cookies and local storage across runs

context_compression:                # LLM agents only; omitted = compression off
  enabled: true                     # default true when block is present
  model: connic/qwen3.6-35b-a3b     # optional; compression summaries only; default = agent model
  keep_recent_messages: 12          # default 8, recent messages kept out of the summary
  session_history:                  # optional; off unless set
    interval: 4                     # compact stored session history every N runs
    keep_recent_runs: 1             # default 1; recent runs kept unsummarized
  max_prompt_tokens: 100000         # optional; early compression from model-reported prompt usage

sandbox:                            # LLM agents only; adds the run_code tool (sandboxed Python)
  enabled: true                     # default true when block is present
  tool_code_mode: true              # default false; exposes compatible tools in run_code; unavailable for voice agents

concurrency:
  key: process_id                   # dot-path into the raw trigger payload
  on_conflict: queue                # queue | drop | coalesce

approval:
  inputs:                                      # LLM agents only; generated human-input tools
    - get_mfa:
        prompt: Use this tool when authentication requires an MFA code.
        label: MFA code
        sensitive: true
        params:
          - reason: str
          - account_email: str
  timeout: 3600                     # min 30s, max 604800s (7 days); default for reviews without their own timeout
  message: "Confirm this action"    # default for reviews without their own message
  on_rejection: fail                # approval.inputs only: fail (default) | continue (the agent gets the rejection)

# Access rules for the built-in db_*, retrieval_* and file_* tools, the same format as apps/<key>.yaml.
# Omit access for unrestricted access. Once set, anything without a rule is denied.
lookups:                            # optional, needs access
  member:
    collection: members
    where: doc.email == user.email  # where may use doc, user, context, session
  teams:
    collection: memberships
    where: doc.user_id == user.id
    values: team_id                 # list of values from every match, max 1000 documents
access:
  database:                         # read, insert, update, delete, set, fields
    "*":                            # every collection without its own entry (quote the key)
      read: true
    orders:                         # a named entry wins over "*", even an empty one
      read: user == null or doc.customer_id == member.customer_id
      insert: true
      update: user == null or doc.customer_id == member.customer_id
      set:
        source: '"support-agent"'          # written on insert, overriding the supplied value
        updated_by:
          value: '"support-agent"'
          writes: [insert, update]
      fields:
        internal_notes: user == null       # field hidden from visitor-driven runs
  files:                            # read, write, update, delete, set; also covers file_share_link,
    uploads:                        # retrieval_store(file_path=...), retrieval_query share links, browser up/downloads
      read: file.session_id == session.id  # replaces session_only; requires session
      write: true
      update: file.session_id == session.id
    templates:
      read: true
  retrieval:                        # search, store, delete; a search covers the namespaces below it
    policies:
      search: true
    "*":
      search: true                  # needed for retrieval_query without a namespace
```

Agent rules see `user` (the app visitor the run acts for: `id`, `email`, `name`, `groups`, `claims`, `signed_in`; also in agents started with `trigger_agent`; `null` when the run has no app visitor), `context` (the run context), `session` (`session.id`, `null` without a session), the lookups, and the record (`doc`, `new`, `file`). Rules on `user` deny runs without a visitor; write `user == null or ...` to let them through. `new` in a database `update` rule is the document after the change: sent fields plus stored values for the rest, used only through its fields (`new.status`), and two fields of `new` can't be compared. Rules apply to every call of the built-in tools, also from custom tools through `connic.tools`. `connic lint` fails when an agent with `access` lists a built-in tool whose resource has no entries. Up to 100 entries per resource. Full rule reference: `https://connic.co/docs/v1/build/access-rules`

The older `database`, `retrieval` and `files` blocks (`collections`/`namespaces`/`folders`, `prevent_write`, `prevent_delete`, `session_only`) are deprecated. They still work, can't be combined with `access`, and `connic lint` prints the `access` block that replaces them. Write new agents with `access`.

## LLM retries and timeouts

For `type: llm`, every failed model request can use the configured retry or fallback path while time and attempts remain. connic skips same-model retries after `unsupported_file_type`, `unsupported_modality`, or `output_limit_without_text`. The last error means the model reached its output limit without text or a tool call. A fallback can still handle the request. `attempts` includes the first ordinary request and defaults to three: without `fallback_model`, the primary gets that budget; with a fallback, the primary is tried once and the fallback gets up to `attempts` requests. The single context-compression repair described below is separate from these counts. connic never restarts the whole LLM agent.

`attempt_timeout` defaults to 120 seconds and accepts positive, finite seconds, including fractions. It caps each complete request or entire stream at the remaining run time, whichever is shorter. Receiving stream chunks does not restart the timer. Retries do not divide the remaining time into smaller budgets. Run expiry or cancellation stops all attempts; once text, reasoning, or tool-call output has been streamed, connic never retries, switches models, or repairs context for that request.

Fallback switches and retries after `attempt_timeout` start immediately. Other same-model retries honor `Retry-After` when supplied or use the configured backoff. These waits count against the run deadline; connic stops if a wait leaves no time for another attempt. Request retries preserve tool results already produced in the run, and tool failures are returned to the LLM instead of blindly re-invoked. `attempts` also controls the tool-failure reflection budget. Runs that switch models expose `context.fallback_model_used` and show the switch in the trace.

For `type: tool` and `type: workflow`, `attempts`, `initial_delay`, `max_delay` and `rerun_middleware` control operation-level retries. `attempts` includes the first attempt. connic ignores `attempt_timeout` for these agents.

## Model per run

`model` also takes a list. Before every model call the agent uses the first `{model: condition}` entry whose condition is true, else the last entry, which must be a plain model name without a condition. Conditions use the conditional-tool grammar (`context.*`, `input.*`).

```yaml
model:
  - connic/claude-opus-5.5: context.is_premium
  - connic/claude-sonnet-5.5
```

Set the context value in `before` middleware. A tool that changes it (`context["is_premium"] = True`) switches the model from the next call on. Each call is billed and traced with the model it used. After a switch, the selected model receives the conversation history. `fallback_model` applies to whichever model is picked. Voice agents reject a list. In agent filters, `agent.model` is the default and `agent.models` lists the models in `model`.

## Voice LLM agent

connic voice is in beta. Add `voice_config` to an LLM agent that uses a native realtime audio model. An empty `voice_config: {}` enables voice with default settings.

```yaml
version: "1.0"
name: phone-assistant
type: llm
model: openai/gpt-realtime-2.1
description: "Phone support agent"
system_prompt: |
  Keep replies short and natural.
  Say what you are checking before calling a tool.
voice_config:
  voice: alloy
  language: en
  transcription_model: gpt-realtime-whisper
  greeting: "Hi! How can I help?"
  thinking_sound: true
  hang_up_allowed: true
  press_keys_allowed: true
  wait_on_hold_allowed: false
  turn_detection:
    silence_ms: 500
  interruptions:
    enabled: true
    min_speech_ms: 500
  idle_timeout_seconds: 60
tools:
  - support.lookup_account
```

All `voice_config` fields are optional except `interruptions.enabled` when the `interruptions` object is present. `thinking_sound`, `hang_up_allowed`, and `press_keys_allowed` default to `true`, `wait_on_hold_allowed` to `false`; omitting `interruptions` leaves interruptions enabled, and omitting `greeting` makes the agent wait for the other side to speak first, on incoming and outgoing calls. The caller can't interrupt the greeting. `silence_ms` defaults to 500 milliseconds and must be greater than zero. `interruptions.min_speech_ms` is how long the caller must speak while the agent talks before the agent stops; it defaults to 500 milliseconds and accepts 0 to 5000. `idle_timeout_seconds` must be greater than zero and counts only speech (the agent's while it plays on the call, and the other side's); running tools and waiting on hold keep the call open. `language` takes a code such as `de-DE`: it goes into the instructions, which set the spoken language, and to the provider's transcription.

For OpenAI, `transcription_model` selects the model that transcribes caller speech. For Azure, it names an existing transcription deployment in the same resource. Omit it to disable caller transcription for those providers. Gemini, Vertex AI, and `connic/gemini-3.8-live` provide native transcription without this setting.

Voice agents require `type: llm` and a voice model. `connic/gemini-3.8-live` needs no provider credentials and bills its audio and text tokens from Project credit; it takes Gemini voice names such as `Kore`. With provider credentials, use a model prefixed with `openai/`, `azure/`, `gemini/`, or `vertex_ai/`; the selected provider determines which realtime model and voice IDs are available. Other `connic/*` models don't support voice.

Set `reasoning_effort` to request a reasoning level. connic passes the setting to the provider, which rejects unsupported settings or values. Omit it or use `auto` for the model default.

Python tools, retrieval, MCP servers, conditional and discoverable tools, tool hooks, delegation, and middleware remain available. connic rejects input and output guardrails, `approval`, `output_schema`, `output_schema_dict`, and `fallback_model` because it streams voice audio immediately. Automated test suites do not run voice sessions; use `connic lint`, deploy the agent, and test it in a live conversation.

Calls longer than about 15 minutes on Gemini, Vertex AI, and `connic/gemini-3.8-live` need `context_compression`; without it, the provider ends the call. With it, the provider drops or summarizes the oldest part of the call and keeps the instructions. On voice agents `context_compression` takes only `enabled` and `max_prompt_tokens` (compress once the call reaches that many tokens); `model`, `keep_recent_messages`, and `session_history` fail validation. OpenAI and Azure drop the oldest turns once a call fills the context window; `max_prompt_tokens` sets how many tokens they keep.

Billing: a call is one run, billed as the run start plus runtime per second from the start of the run to the end of the call, including an outgoing call's ringing and time on hold. There is no voice fee. The model provider bills tokens when using customer-provided model credentials; the phone provider bills the call. connic stores no call audio; the transcript is the run output and appears in traces. Data location: Vertex AI runs in the project's saved location (`eu` = EU multi-region); Azure runs in the resource's region (EU region plus Data Zone deployment); OpenAI's endpoint and Gemini API keys have no region setting. Phone-side settings are in [connectors.md](connectors.md).

Use connic connectors to answer or place phone calls with a deployed voice agent. Configure the connector in the Dashboard or in `connectors/*.yaml`, not in agent YAML. Twilio Voice and Telnyx Voice use a saved Connection. See [connectors.md](connectors.md) for setup instructions.

An incoming call starts the run with `call_id` (the provider's call identifier), `from`, `to`, `provider` (the voice connector that received the call), and `caller_name` and `forwarded_from` when the provider sends them. Twilio and Telnyx also include `raw`, the provider's complete incoming-call request. What each provider sends is in [connectors.md](connectors.md). Middleware reads it from `context["payload"]` and tools through their `context` parameter, and the model receives it as the first message unless `before` middleware replaces it. To give callers different tools by identity, look the caller up in `before` middleware, store the result in `context`, and gate tools with conditional tools. An outgoing call keeps its run's own input: context has no call ID or phone numbers, and `context["connector_id"]` is the connector that started the run, not the voice connector, so put what the agent needs in the run input. One call is one run, so the agent's `timeout`, capped by the plan's run timeout (60 minutes on Pro), is the maximum call length. Each agent reply counts toward `max_iterations`; replies that only go back on hold don't.

To transfer a caller, raise `TransferCall("+4930123456789")` (from `connic`) in a tool or tool hook. Speech already playing finishes first; the number must be one of the voice connector's transfer numbers, otherwise the tool call returns an error. Keep any conditions for the transfer in the tool. The Playground shows the number instead of dialing it. If the transfer number doesn't answer, the call ends; the fallback number of the voice connector's trigger covers only incoming calls, never transfers or outgoing calls. The transfer ends the run normally, so `after` middleware still runs; the tool's trace step shows the number, but `context` does not record it. If `after` needs to know, set a key such as `context["transferred_to"]` in the tool before raising.

`voice_config.keypad` maps keys (`0`-`9`, `*`, `#`) to tool refs that are also listed in `tools`; quote the keys in YAML. A key press runs the tool without a model turn, at any point in the call, so the tool cannot have required parameters. A keypad tool that raises `TransferCall` stops current speech and transfers immediately.

```yaml
tools:
  - phone.transfer_to_operator
voice_config:
  greeting: "To reach an operator, press 0 at any time."
  keypad:
    "0": phone.transfer_to_operator
```

The built-in `press_keys` tool lets the agent press phone keys itself, such as in a phone menu: `keys` takes `0`-`9`, `*`, `#`, and `w` for a half-second pause, up to 64 (`1w2#`). The keys play on the call in order and the agent then waits for the menu; each press is recorded in the run and shown on the tool's trace step. It works the same on every voice connector; the Playground shows the keys instead of sending them. `press_keys_allowed: false` removes the tool.

With `wait_on_hold_allowed: true`, the agent gets the built-in `wait_on_hold` tool and calls it once the call is in a queue or on hold. While it waits, the model gets no audio (no tokens) and makes no replies, and waiting doesn't count toward `max_iterations` or `idle_timeout_seconds`. connic wakes the agent with the speech once speech is followed by a quiet line (a person greets and pauses; music and announcements keep playing) and doesn't wake it again for a recording it went back on hold after without speaking. An announcement followed by silence wakes it once, so tell the agent to call `wait_on_hold` again when music or a recording woke it. `max_hold_seconds` (1-3600, needs `wait_on_hold_allowed`) ends the call and fails the run once a wait lasts that long; a wait lasts until the agent speaks after waking.

```yaml
system_prompt: |
  You call suppliers to ask when an open order ships.
  In a phone menu, choose the option for order status with press_keys.
  When you are put on hold, call wait_on_hold. When a person answers,
  say who you are and which order you are calling about.
voice_config:
  language: de-DE
  wait_on_hold_allowed: true
  max_hold_seconds: 2400
```

## Workflow agent

Use `type: workflow` and `steps` to run agents in order. Each agent has its own YAML file. Existing `type: sequential` files with `agents` still work. To add conditions, change the type to `workflow` and rename `agents` to `steps` without changing the order.

```yaml
version: "1.0"
name: route-ticket
type: workflow
description: "Check premium tickets and route by topic"
steps:
  - agent: classify-ticket
    id: ticket
  - stop:
      condition: input.is_spam is true
      output:
        ignored: true
        ticket_id: original_input.id
  - research: context.is_premium is true
  - choose:
      - agent: billing-support
        condition: steps.ticket.output.category == 'billing'
        input:
          request: original_input
          research: steps.research.output
      - technical-support: steps.ticket.output.category == 'technical'
      - general-support
  - draft-reply
```

- A name runs unconditionally. Use `- agent-name: expression` for a conditional step. For a custom payload or step ID, use `agent` with optional `id`, `condition` and `input`. Use this extended form for conditional agents named `agent`, `id`, `condition`, `input`, `choose`, `decide` or `stop`.
- `original_input` holds the workflow input after input guardrails run. `input` starts with that value and changes to the last completed agent's output. `context` belongs to this workflow and can be set in its own before middleware. Child contexts stay separate. If the classifier determines premium status, use `input.is_premium is true` immediately after it or `steps.ticket.output.is_premium is true` later.
- Conditions use the tool expression grammar with workflow bindings. Check booleans with `is true`. Missing fields make a condition false. A skipped step leaves `input` unchanged, creates no child run and has `status: skipped`, `output: null` and `run_id: null`. A completed step has `status: completed` even if it returned null.
- `choose` selects the first matching agent. Test all alternatives against the same input. Exactly one unconditional fallback must come last. Other branches count as skipped.
- `steps.ticket.output`, `steps.ticket.status` and `steps.ticket.run_id` refer to an earlier step by ID or unique agent name. Use brackets for hyphens, e.g. `steps['lookup-customer'].output`. Repeated agents are allowed. Give each invocation a unique ID to refer to it separately.
- A custom `input` or `stop.output` accepts literals and references in nested lists or objects. Strings equal to a reference root or starting with that root followed by a dot or bracket resolve as references. Values retain their JSON types. A missing field in a mapping fails the workflow. Skipped steps never resolve their inputs.
- `- stop: input.valid is false` ends the workflow successfully with the current input if the condition matches. To return another result, use `condition` and `output` under `stop`, e.g. `output: steps.draft.output`. `status: skipped` under `stop` ends the run as skipped instead, with no output and no connector results; see [Skipped runs](decisions.md#skipped-runs). Without a stop, the workflow returns the current input. If the last step runs a decision, the workflow returns its answers.
- A `decide` step asks questions about the current input. `connic/decision-1` or a person supplies the answers. The step stores them under its required `id`, e.g. `steps.ticket.output.topic.value`, and leaves `input` unchanged. See [decisions.md](decisions.md#decide-steps-in-workflows).
- A nested workflow has its own `context`, `original_input` and `steps`. A `stop` returns to the parent by default. If a child run ends as `skipped` or `failed`, the parent workflow ends with the same status. Resuming after approval preserves earlier results and the selected branch.

Run `connic lint` to check IDs, references, fallback order, agent names and cycles. Exercise each path in tests, especially skipped steps, missing fields and early returns.

## Tool agent

Wraps a single custom Python tool under `tools/` with no LLM. Predefined tools, `api:` tools, and wildcard references cannot be a tool agent's body. The tool function **must declare a `payload` parameter and may declare `context`**. No other parameters are permitted, including defaulted parameters. connic calls it with the normalized payload dict and injects `context` when declared. It never expands payload keys into separate arguments. JSON objects arrive as-is, while decoded non-object values are wrapped as `{"input": <value>}`. A workflow passes the tool's result to the next step as a JSON value. It parses strings that contain a JSON object or array. The run appears in the dashboard with its input, output, and timing, but no model is invoked.

```yaml
version: "1.0"
name: tax-calculator
type: tool
description: "Compute tax for an order"
tool_name: calculator.calculate_tax
```

Use a tool agent when a connector or workflow should run deterministic Python without a reasoning step.

- **Non-LLM Kafka / SQS / webhook consumers.** Add a `tool`-type agent as a connector's trigger and its normalized payload is passed to the Python function. Runs retain logs, configured retries, and judges.
- **Deterministic transforms and routing.** Parsers, validators, fan-out logic, ETL steps — anything where you know exactly what code should run.
- **Workflow steps.** Use a tool agent to validate input before an LLM step or check the result after it.

When you need *some* deterministic logic alongside an LLM, you don't have to drop to a tool agent — you can also keep the LLM agent and put the deterministic work in `middleware/<agent>.py::before` (or `after`). Pick the tool-agent shape when there's *no* LLM step at all; pick the LLM-agent-with-middleware shape when the LLM still has something to do.

## Models

Format: `provider/model-name`. Models can be connic-managed or BYOK:

- `connic/glm-5.2-fast` (connic-managed, EU-hosted, billed against project credit, no provider key)
- `openai/gpt-4o`, `openai/gpt-5.2`
- `gemini/gemini-2.5-pro`, `gemini/gemini-2.5-flash`
- `anthropic/claude-opus-4-7`, `anthropic/claude-sonnet-4-6`
- `azure/<deployment-name>` (requires Base URL + API version in dashboard)
- `bedrock/us.anthropic.claude-opus-4-7-v1:0`
- `vertex_ai/gemini-2.5-pro`
- `openrouter/anthropic/claude-sonnet-4.5`
- Custom OpenAI-compatible prefix configured in **Project Settings**: `<prefix>/<model-name>`

Use exact `connic/*` IDs from the live [connic model catalog](https://connic.co/docs/v1/build/connic-models). For BYOK or custom providers, use an ID supported by the configured provider. Don't invent aliases or substitute another model.

For a custom OpenAI-compatible provider, configure a unique lowercase prefix, the API base URL, and an optional API key. The `connic` prefix is reserved for managed models.

An available catalog ID ending in `-fast` selects a latency-optimized catalog profile. Some models only have a Fast ID; where both exist, the profiles can differ in output quality, accepted `reasoning_effort` values, context size, or input modalities. Treat each exact ID as distinct and use the limits shown in the model catalog.

Managed and BYOK models can be paired as primary and fallback in either direction.

## `tools:` list — patterns

```yaml
tools:
  - billing.lookup_invoice         # exact: tools/billing.py::lookup_invoice
  - billing.*                      # all public funcs in billing.py
  - support.search_*               # fnmatch wildcard
  - math.calculator.add            # nested: tools/math/calculator.py::add
  - api:stripe.charge_create       # API-spec tool (see guardrails-schemas-mcp.md)
  - api:stripe.*                   # all tools from an API spec
  - retrieval_query               # predefined tool (no module prefix)
  - db_*                          # all predefined database tools
  - admin.nuke: context.role == 'admin'      # conditional — only available when expr is true
  - web_search: input.internet_enabled       # conditional on payload field
  - alerts.page: context.urgent              # truthy check on a context value
  - connector:support-bot.get_chat           # a tool of the connector with key support-bot
  - connector:acme-jira.*                    # every tool of that connector
  - connector:support-bot.delete_message: context.user.role == 'admin'
```

**Tool conditions** use connic's restricted expression language with `context.*` and `input.*` accessors. Comparisons are `==`, `!=`, `<`, `<=`, `>`, `>=`, `in`, `not in`, `is`, and `is not`; combine or group them with `and`, `or`, `not`, and parentheses. Dot access, subscripts, and string/number/boolean/null and list/tuple/set/object literals are allowed. A bare accessor is a truthy check. Syntax errors fail validation. During a run, a missing field, unsupported operation, or other evaluation error makes the condition false rather than exposing the tool. Expressions are limited to 2,000 characters; calls, imports, arithmetic, assignments, private attributes, and roots other than `context` and `input` are not allowed.

**Approval conditions** are a different scope: they use `param.*` (the *tool arguments* about to be passed) and `context.*`. They do **not** support `input.*`. Don't confuse the two.

A tool cannot appear in both the unconditional list and a conditional entry — no duplicates.

Every exact tool reference must resolve. A wildcard without a dot matches predefined tool names, so `db_*` expands to every predefined database tool. Every wildcard must match at least one eligible tool; a zero-match wildcard fails deployment rather than silently producing an empty set.

The tool limit in agent configuration is 200 per agent. Each function a `tools` entry resolves to counts once: `billing.*` counts every sync or async function defined in `tools/billing.py` whose name does not start with `_`, but not functions imported into that file, and a predefined or `api:` wildcard counts every tool it matches (`web_browser_*` is 15). A `connector:` reference counts each connector tool it matches. Generated `approval.inputs` tools count, and so do `search_tools` and `use_tool` once any tool is discoverable. `discoverable_tools`, MCP server tools, and the sandbox tool `run_code` don't count. `connic lint` reports an agent over the limit, and `connic test`, `connic dev`, and deploys reject it. For larger sets, move rarely used tools to `discoverable_tools`.

Use `discoverable_tools` for tools the agent should find by natural-language search instead of loading upfront. It accepts the same exact references, wildcards, and conditions as `tools`. When any local or MCP tools are discoverable, connic provides `search_tools` and `use_tool` automatically; do not list them yourself. A function cannot appear in both `tools` and `discoverable_tools`, and exposed function names must be unique across both lists. A tool whose condition is false for the run doesn't show up in `search_tools` and can't be called. Tool hooks and `guardrails.tools` treat a discovered tool like one in `tools`; hooks see the tool's own name, not `use_tool`. `search_tools` matches the words of the query against tool names and descriptions, so descriptions must use the language the agent works in. With `tool_search.rerank_model: connic/decision-1`, it ranks available tools by relevance, including tools without matching keywords; if the model is unavailable, keyword matching applies. If the model knows the name of a discoverable tool available to the run, it can call that tool directly. Searching takes an extra model step. Keep frequently used tools in `tools` and reserve discovery for large, rarely used sets.

### Connector tools

`connector:<key>.<tool>` references a tool of the connector with that key in the agent's environment, such as `connector:acme-jira.transition_issue`; the tool names are in each type's section of [connectors.md](connectors.md#agent-tools). `connector:<key>.*` takes every tool of the connector and `connector:<key>.get_*` the matching ones. They work in `tools` and `discoverable_tools`, with conditions like any tool, and need no trigger or result on the connector. The model sees `<key>__<tool>` (at most 64 characters, so long keys fail). Every key must belong to a connector of the environment: `connic lint` checks the files in `connectors/` and their tool names and warns about other keys, and the deploy checks every key against the target environment. Guard them in `guardrails.tools` and tool hooks by the `connector:<key>.<tool>` reference.

### Full predefined-tool list

Reference by bare name in `tools:`:

`trigger_agent`, `trigger_agent_at`, `retrieval_query`, `retrieval_store`, `retrieval_delete`, `retrieval_list_namespaces`, `web_search`, `web_read_page`, `web_browser_open`, `web_browser_observe`, `web_browser_read`, `web_browser_act`, `web_browser_close`, `web_browser_screenshot`, `web_browser_mouse`, `web_browser_tabs`, `web_browser_dialog`, `web_browser_eval`, `web_browser_console`, `web_browser_network`, `web_browser_upload`, `web_browser_download`, `web_browser_pdf`, `db_find`, `db_insert`, `db_update`, `db_upsert`, `db_delete`, `db_count`, `db_list_collections`, `file_list`, `file_read`, `file_write`, `file_update`, `file_delete`, `file_share_link`.

`app_publish` and `app_preview` are not in this list: they come from the agent's `apps:` entries, never from `tools:` (see [apps.md](apps.md#instances-published-by-agents)).

See [predefined-tools.md](predefined-tools.md) for full signatures. Per [SKILL.md](../SKILL.md#best-practices-apply-these-by-default) best practice 1, prefer wrapping these in purpose-driven custom tools rather than handing them to the LLM raw.

### A/B test variants

Agent files named `{base-agent}-test-{variant}.yaml` (e.g. `support-assistant-test-shorter-prompt.yaml`) are A/B test variants of the base agent. See the dashboard's A/B Testing page for traffic split configuration.

## `system_prompt` variable interpolation

`{var_name}` is replaced with `context[var_name]` (set by middleware) before the prompt is sent. Unmatched placeholders pass through literally as `{var_name}`.

```yaml
system_prompt: |
  Assisting user {user_id} on the {tier} plan.
```

```python
# middleware/<agent>.py
async def before(content, context):
    context["user_id"] = "u_123"
    context["tier"] = "pro"
    return content
```

## Sessions

`session: true` uses one shared session across the agent’s runs. An object with no `key` or `key: null` uses the same shared session. `false`, `null`, or omitting `session` disables persistence.

`history` and `browser` default to `true`. This example keeps cookies and local storage per chat while starting every run with fresh conversation history:

```yaml
session:
  key: context.chat_id
  ttl: 86400
  history: false
  browser: true
```

The optional `key` is a `context.*` or `input.*` dot path that can reach nested fields (`input.user.id`); each resolved value gets a separate session. `ttl` is an inactivity timeout in seconds, at least 60; omitted or `null` means no expiry. `browser: false` disables profile persistence while browser tools remain available with fresh state. `files: false` keeps files from earlier runs out of the reused history, so the model does not receive them again with every new message; each one becomes a short note with its file type, and files sent in the current run still reach the model.

Runs sharing a session are not serialized: if two overlap, the run that writes second fails. When runs for the same session can overlap, add `concurrency.key` on the same payload field (e.g. `concurrency.key: conversation_id` with `session.key: input.conversation_id`).

For long-running LLM sessions, add `context_compression` to keep prompts within the model context window:

```yaml
context_compression:
  enabled: true
  model: connic/qwen3.6-35b-a3b
  keep_recent_messages: 12
  max_prompt_tokens: 100000
```

Compression is off unless the block is configured. When enabled, a context-window error permits one reactive compression recovery per logical model call, shared across primary and fallback. If compression changes the request, connic makes one extra request to the same active model before considering fallback. That repair request is outside the ordinary `attempts` budget and uses the same per-request timeout and remaining run deadline. It does not reset counters or return from fallback to primary. Failed or unchanged compression uses up the recovery allowance, then ordinary retry or fallback continues with the last usable request. A second context overflow does not trigger another repair. No recovery occurs after streaming output begins.

`model` is optional and selects only the context and stored-history summary model; when omitted, summaries use the agent model. Summary requests have their own bounded attempt sequence and share the run deadline and `attempt_timeout`. The repaired agent request stays on whichever primary or fallback model overflowed. `max_prompt_tokens` is optional and compresses earlier using prompt usage reported by prior model calls. `keep_recent_messages` controls how many recent messages stay out of the summary. On context overflow, compression replaces files in tool results with notes about those files. At the `max_prompt_tokens` threshold, it replaces only files from results the model has already replied to. The agent can read a file again if it needs it. `session_history.interval` is optional and only needed if stored session history should be compacted between runs on a fixed cadence. Lower values compact older history more often. Every `interval`-th run ends by summarizing older stored history, keeping the last `keep_recent_runs` runs verbatim. Without it, each run loads the full stored history and compression only shortens requests. Stored history has no total size or run-count limit; each stored message can be up to 5 MB. `context_compression` is only valid on `type: llm` agents.

Active sessions can be viewed and deleted in the dashboard under **Storage > Sessions**. Sessions are scoped per environment.

## Code execution (`sandbox`)

`sandbox` gives an LLM agent the `run_code` tool. The model writes Python 3.14 code; the result is the value of the last expression plus printed output. The sandbox has the standard library modules asyncio, base64, bisect, collections, copy, csv, dataclasses, datetime, decimal, functools, hashlib, itertools, json, math, random, re, statistics, time, typing and unicodedata, and no io module (csv reads `text.splitlines()`). It has no network, file system, environment variables or other packages. Variables persist across `run_code` calls within one run. The sandbox starts empty when a run resumes after an approval. Each call allows 30 seconds of execution (excluding tool waits), 256 MiB of memory, 100,000 bytes of printed output and 100 tool calls. The result and printed output together can use up to 100,000 characters as JSON.

File tools listed under `tools` remain directly callable. They are also async functions in `run_code` unless listed under `guardrails.tools`. Call them with keyword arguments. `file_read` returns `{"file": metadata, "content": bytes}`. `file_write` accepts text, bytes, or a run attachment via `input_file`. Access rules apply to both sandbox and direct calls.

`tool_code_mode: true` moves the agent's other tools into `run_code` as async functions with Python signatures built from their parameter schemas and return annotations, so the model fetches, filters and aggregates in one step and only the answer reaches the model. Use it for agents whose tasks chain several tool calls or handle large tool results; for agents that make one call per task it adds nothing. Calls from code run tool hooks, access rules and test mocks, and show in the trace under the `run_code` span. Tools in `guardrails.tools` or `approval.inputs`, MCP tools with an app UI, `app_publish`/`app_preview`, MCP connect-link tools and `web_browser_*` stay direct tools. To call a discoverable tool inside `run_code`, find it with `search_tools` and use the returned signature. Call other matches with `use_tool`. A tool named `run_code` collides with the sandbox and fails validation.

A configured key path has to resolve to a non-empty value before the run starts, so `context.chat_id` needs to be populated in middleware (or come from `input.*` directly). Pull it from the raw connector payload — don't try to parse it out of the user's text message:

```python
# middleware/<agent>.py
async def before(content, context):
    payload = context.get("payload", {})
    context["chat_id"] = payload.get("chat_id")   # from the webhook body / query string
    return content
```

## Concurrency

Limit how many runs of this agent execute simultaneously for a given key.

```yaml
concurrency:
  key: data.tenant_id
  on_conflict: queue      # queue = wait; drop = discard the new run; coalesce = at most one waiting run, newest event wins
```

`concurrency.key` is a dot-path into the **raw trigger payload**. Unlike `session.key`, it does not use an `input.` prefix. If the path does not exist, per-key enforcement is skipped for that run. `max_concurrent_runs` caps simultaneous live runs. Deploy-gate tests use no live run slots. Further runs wait in arrival order with no length cap or wait timeout, are not dropped, and their wait does not count against `timeout`. Incoming phone calls use the wait limit in [Voice call settings](connectors.md#voice-call-settings). `concurrency.key` adds per-key serialization on top, and runs waiting for their key don't take a slot. Only LLM and tool agents support concurrency rules.

Use `coalesce` when every event means "re-check the current state" (status updates, webhook bursts): events that arrive during a run collapse into one follow-up run with the latest payload, and replaced runs end as cancelled with `superseded_by` in their context. Prefer it over a dedup step in middleware. Waiting runs are persisted and survive deploys; a run paused for approval keeps its key and resumes before waiting runs; `queue` starts waiting runs in arrival order with no length cap or wait timeout.

## Approvals

Set `mode: review` under `guardrails.tools` to require approval before a tool runs.

```yaml
guardrails:
  tools:
    charge_customer:
      - mode: review
    admin.delete:
      - condition: context.role == 'admin'
        mode: review
    refund:
      - condition: param.amount > 50
        mode: review
        message: Approve this refund over 50?
        timeout: 3600            # 30 to 604800 seconds
        on_rejection: fail       # fail ends the run (default), continue skips the tool
approval:
  inputs:
    - get_mfa:
        prompt: Use this tool when authentication requires an MFA code.
        label: MFA code
        sensitive: true
        params:
          - reason: str
          - account_email: str
```

A reviewer approves or rejects the call in **Dashboard → Approvals**. The run pauses until the reviewer responds or the request times out. A tool rule can check the arguments (`param.*`), the run input (`input.*`) and `context.*`. If a missing parameter or context value prevents evaluation, the review still applies. `approval.timeout` and `approval.message` are the defaults for reviews that don't set their own.

Older agents list reviewed tools under `approval.tools`. It still works but is deprecated: `connic lint` warns, and `connic lint --fix` moves the entries to `guardrails.tools`. Write new reviews under `guardrails.tools`.

Connector tools are gated by their reference, such as `connector:acme-jira.transition_issue`, one entry per tool (no wildcards); `param.*` reads the call's arguments. Gate every connector tool whose kind is `write`. Tool hooks also run around connector tools, with that reference as `tool_name`. Calls from code through `connector(key)` skip approvals and hooks.

`approval.inputs` is available only on LLM agents. Each entry creates a tool that pauses for required human text and returns that text to the agent; no Python function or top-level `tools` entry is needed. Input-tool names must be unique ASCII identifiers of at most 64 characters, cannot be `search_tools` or `use_tool`, and cannot collide with `tools`, `discoverable_tools`, or `guardrails.tools`. Generated input tools count toward the 200-tool limit. `params` names must be unique ASCII identifiers, cannot be Python keywords or `context`, and use `str`, `int`, `float`, or `bool`; every declared parameter is required. `sensitive: true` masks the field and protects the response in storage and logs while still returning it to the model.

## Cascading defaults with `_defaults.yaml`

Drop a `_defaults.yaml` into any directory under `agents/` to share configuration with every agent at that directory level and below. Use it for shared models, guardrails, tools, and access rules across families of agents.

```
agents/
├── _defaults.yaml              # applies to every agent in the project
├── process/
│   ├── _defaults.yaml          # adds/overrides for everything under process/
│   ├── ingest/
│   │   └── foo.yaml
│   └── enrich/
│       └── bar.yaml
└── support-assistant.yaml
```

connic combines `_defaults.yaml` files from `agents/` down to the agent's directory, shallowest first. The agent's own YAML is applied last and wins on conflict.

### What can live in `_defaults.yaml`

The same fields as a normal agent YAML, but partial — only set what you want to share. Two exceptions:

- `name` and `description` are **forbidden** in defaults (they're per-agent identity; sharing them would either be useless or collide).
- `version` is allowed in defaults, but every agent file must also set it along with `name` and `description`.

The linter rejects defaults files that contain `name` or `description`, pointing at the offending file.

### Merge rules

Applied recursively as the chain is folded together:

- **Scalars** (`model`, `temperature`, `system_prompt`, `timeout`, `reasoning_effort`, …) — deeper layer replaces shallower; the agent file replaces all.
- **Dicts** (`access`, `lookups`, `retry_options`, `approval`, `session`, `concurrency`, `guardrails`, `access.database`, `access.files`, …) — recursive deep merge, per-key. Defaults can supply rules for some collections; an agent can add more without losing the inherited ones.
- **Lists** — concat with dedup, so children **add to** rather than replace inherited lists:
  - `tools` and `discoverable_tools` merge by tool reference. An agent can override an inherited tool condition by declaring the tool again.
  - `approval.inputs` — dedup by input-tool name. A deeper declaration replaces the inherited configuration for that name.
  - `mcp_servers` — dedup by server `name`. An agent's full server config replaces the inherited one on collision.
  - `guardrails.input`, `guardrails.output` and each tool’s rules under `guardrails.tools` merge by rule `name`. Unnamed rules accumulate.
  - For `type: sequential`, merging `agents` removes duplicate names.

Order in the final list: inherited entries first (root → deepest), then the agent's own, minus anything the agent re-declared.

For `type: workflow`, a local `steps` list replaces the inherited list and keeps repeated agents.

### Example

`agents/_defaults.yaml`:

```yaml
version: "1.0"
type: llm
model: connic/gpt-5.6-terra
temperature: 0
guardrails:
  input:
    - type: prompt_injection
      mode: block
  output:
    - type: system_prompt_leakage
      mode: block
tools:
  - audit.log_event
```

`agents/billing/refund-agent.yaml`:

```yaml
version: "1.0"
name: refund-agent
description: "Issues refunds against the billing system."
system_prompt: "Refund only valid charges. Use the tools."
tools:
  - billing.lookup_charge
  - billing.issue_refund
guardrails:
  tools:
    billing.issue_refund:
      - condition: param.amount > 50
        mode: review
        timeout: 3600
```

Effective config for `refund-agent`: `model: connic/gpt-5.6-terra`, `temperature: 0`, the two inherited guardrails, and `tools: [audit.log_event, billing.lookup_charge, billing.issue_refund]`. The agent didn't redeclare `audit.log_event`, so it's inherited as-is.

### Tips

- Use `connic lint` to see the final shape if you're unsure what got merged — load errors point at the file whose values caused the rejection.
- Test variants (`<base>-test-<name>.yaml`) inherit the same defaults as their base, since they live in the same directory.

## Common mistakes

- Writing `tools/billing.py` and referencing `billing.lookup_invoice` but the function is named `lookupInvoice` — case and snake_case matter.
- Using `tools: lookup_invoice` (string) instead of `tools: [lookup_invoice]` (list).
- Omitting `version`, `name`, or `description`, or omitting `model` / `system_prompt` from an LLM agent — the linter rejects the file. `description` is required and often forgotten. None of `name`, `description`, or `version` can be supplied by a `_defaults.yaml`; `name` and `description` are forbidden there entirely.
- Setting `session.key` to a literal string instead of a `context.*` / `input.*` path.
- Listing the same tool both unconditionally and conditionally — not allowed.
- Using `param.*` in a `tools` condition. Check call arguments in a `guardrails.tools` rule.
