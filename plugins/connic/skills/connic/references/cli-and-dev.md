# The `connic` CLI and dev workflow

The CLI ships with `connic-composer-sdk`. Install with `pip install connic-composer-sdk` (requires Python 3.11+).

## Full command list

| Command | What it does |
| --- | --- |
| `connic init [name]` | Scaffold a new project directory. `--templates=invoice,customer-support` seeds starter templates; `--skill` installs this skill and offers full plugins for detected Codex and Claude Code clients. |
| `connic skill` | Install the project skill under `.agents/skills/connic/` and `.claude/skills/connic/`, then offer full plugins for detected Codex and Claude Code clients. |
| `connic update [--check|--sdk|--skill|--enable-reminders]` | Check for or install available SDK and skill updates, or enable automatic reminders. |
| `connic login` | Browser approval: prints a link, opens it, and waits until the user approves and picks the project; then writes `.connic` (api_key + project_id) into the current directory. Needs no stdin. `--token <project_id>:<api_key>` skips the browser for CI. |
| `connic lint` | Validate YAML, tool references, schemas, middleware/hooks discovery, `connectors/*.yaml`, `apps/*.yaml`, and `tests/` suites — locally, no upload. |
| `connic tools` | List custom Python tools and tools for connectors in `connectors/`. |
| `connic dev` | Choose a reusable named cloud dev environment or a quick test with Up/Down and Enter. A reusable environment is selected by default; a valid saved preference comes first. Sync local files and hot-reload on save; build apps locally. |
| `connic test` | Run declarative test suites from `tests/` against an environment. `--env <id>` picks the environment; `--filter <substring>` runs a subset; `--coverage` runs a static no-network coverage report; `--json` emits machine-readable output. |
| `connic plan` | Preview a deployment locally without login, uploads, or running project code. |
| `connic deploy` | Deploy current files to a connic environment. Refuses to run if the project is connected to a Git repo (use `git push` in that case). |
| `connic migrate [--source <path>] [--dest <path>]` | Scan a LangChain or Google ADK project and emit a connic-shaped project skeleton; omitted paths are prompted for. |

Run any with `--help` for the canonical flag list.

## `connic init`

```bash
connic init my-agents --skill
# Or seed templates too:
# connic init my-agents --templates=invoice,customer-support --skill
cd my-agents
```

The default scaffold creates `agents/`, `tools/`, `middleware/`, `schemas/`, plus `.gitignore`, `requirements.txt`, and a `README.md` containing a starter example. It does **not** create a `.connic` file (that's `connic login`'s job) and it does **not** drop a stub agent YAML on disk — the README shows what one should look like. `--skill` adds `.agents/skills/connic/` and `.claude/skills/connic/`; omit it when the project should not carry the skill. In an interactive terminal, the command then detects Codex and Claude Code and asks separately whether to install the full connic plugin. Declining keeps the skill-only setup.

## `connic skill`

```bash
cd my-project
connic skill
```

Installs the connic skill in `.agents/skills/connic/` and `.claude/skills/connic/`. It is the existing-project equivalent of `connic init --skill`. In an interactive terminal, it also offers to install the full plugin for each detected Codex or Claude Code client. The plugin bundles the skill and connic MCP; the local copies remain skill-only. See [Coding agent setup](https://connic.co/docs/v1/ai-agent-setup).

## `connic update`

```bash
connic update --check
connic update
connic update --sdk
connic update --skill
connic update --enable-reminders
```

Use `--check` to report updates without installing them. With no component flag, `connic update` updates every available component; `--sdk` and `--skill` limit it to one component. Use `--enable-reminders` to set automatic update reminders to enabled.

## `connic login`

```bash
cd my-project
connic login                                          # approve in the browser
connic login --token <project_id>:<api_key>           # CI-friendly, no browser
```

Without flags, the command prints an approval link and a confirmation code, opens the link, and polls for up to 10 minutes. The user approves in the dashboard and picks the project. It reads no input, so an agent can run it: show the user the link and the code, and wait for the command to finish. Never ask the user to paste an API key into the chat.

Either form writes `.connic` to the current directory with the project id and API key. Add `.connic` to `.gitignore`.

## `connic lint`

```bash
connic lint
```

Catches:

- Invalid YAML.
- Missing required agent fields (`version`, `name`, `description`, plus `model` and `system_prompt` for LLM agents).
- Tool references that don't resolve (`tools: [billing.missing_function]`).
- Duplicate agent names across files.
- Agent limits: more than 200 tools (see [tool limit](agent-yaml.md#tools-list--patterns)), more than 50 MCP servers, retry options above their maximums, `concurrency` on a workflow agent, and more than 100 or invalid `database.collections` or `retrieval.namespaces` entries. The plan limit on `max_concurrent_runs` is checked when a deploy, `connic test`, or `connic dev` upload starts.
- [Workflow steps](workflows.md#check-a-workflow) with unknown agents, dependency cycles, duplicate IDs, ambiguous or forward references, invalid conditions or a missing or misplaced `choose` fallback.
- [Decision files](decisions.md#decision-files) in `decisions/`, `decide` steps without an `id` or naming a missing file, and guardrail `use:` references to missing questions.
- Schema files referenced by `output_schema:` that don't exist or aren't valid JSON.
- Middleware/hooks modules that cannot be parsed or discovered, and guardrails that fail to import.
- Connector files in `connectors/`: shape, types, `config` and the settings of `triggers`, `results`, and `calls` at their level (five-field cron or macro, `rate_limit.key` with `per_key`, numeric Telegram IDs, webhook `outbound_url` without a bridge on `https://` port 443 without credentials, `files_required` only on triggers of types that receive files, connic `events` and `statuses` from their lists, with `statuses` and `watched_agents` only for `run_finished`), generated fields, `${VAR}` syntax, agents of entries that don't exist or lack `voice_config` on voice numbers, result `source` keys that aren't connector files with a trigger for the same agent, and name clashes between files. Lint prints each connector as `<key>: <type> → triggers: …; results: …` with its environments. It warns about connic `watched_agents` that aren't in `agents/`, about files with `mode:` and `agents:` and prints the `triggers`, `results`, and `calls` that replace them, and about deprecated settings, such as `bridge` on a Kafka, SQS, S3, Postgres, or email connector (the bridge belongs on the Connection). Environment names, Connections, Bridges, Variables, and phone-number availability are only checked when a deploy starts. See [Connectors in code](connectors.md#connectors-in-code).
- Connector tool references (`connector:<key>.<tool>`) in `tools` and `discoverable_tools`: for keys of files in `connectors/`, the tool must exist in the type's catalog (the error lists the available tools), a wildcard must match one, and the model-facing `<key>__<tool>` must fit 64 characters. Keys without a file, such as dashboard connectors, are reported as "connector tool ref(s) not checked locally" with "the deploy checks it". The deploy checks every key against the target environment, including that a file is deployed there.
- App files in `apps/`: shape, build settings, sign-in fields, `${VAR}` placement, access-rule syntax and the names each rule may use, lookup names, a `package.json` and lockfile in each `apps/<key>/`, folders without a `.yaml`, and listed connectors that aren't `apps_only` or aren't deployed to the app's environments. Whether each rule can be enforced, environment names, Variables, permission groups, domains, and plan limits are checked when a deploy or `connic dev` upload starts. See [Apps](apps.md).
- Invalid test suites, duplicate case names for the same agent, and references to missing agents, apps, fixtures, builders, or mock modules. An unknown-agent error names the file and suggests close agent names.

Run this before every deploy. There is no `--json` flag; `lint` takes `--verbose` / `-v` and `--fix`.

`connic lint --fix` first rewrites deprecated settings that have an exact replacement, then lints: connector files with `mode:` and `agents:`, environment overrides included (a file is written only when it deploys the same), `database`, `retrieval` and `files` as `access`, and MCP `oauth` as `credential`. It moves `approval.tools` to `guardrails.tools` and reports overrides that need a manual edit. It moves supported `config` fields onto each guardrail rule when none conflict. Comments, key order, and indentation stay; comments on removed lines such as `mode:` stay where the line was. Connector files with `usage: agent_tool` or `middleware` links stay unchanged, since their agents change with them. For each such agent it names the `connector:<key>.<tool>` that replaces its tool or the `connector("<key>").<tool>()` call that replaces `send_connector`, the settings to pass, prompts that name the old tool, and the environments that had the link; after changing the agents, replace `mode` and `agents` as lint shows. It prints each rewritten file and what is left by hand: those links, settings inherited from `_defaults.yaml`, and voice files on the same number or line, which one connector can hold. `reasoning_budget` stays a warning.

## `connic tools`

```bash
connic tools
```

Prints every custom function discovered under `tools/`, grouped by module. Use this to confirm:

- A new function in `tools/` is discoverable.
- A wildcard like `billing.*` resolves to the functions you expected.
- A function isn't accidentally exposed (e.g. because it doesn't start with `_`).

It also lists the tools of every connector file in `connectors/` whose type has a catalog, per file and type, to reference as `connector:<key>.<tool>` or `connector:<key>.*`.

## `connic dev`

The main iteration loop.

```bash
connic dev                    # choose a reusable named environment or a quick test
connic dev --quick            # temporary session, auto-cleaned on exit
connic dev my-feature         # named session, persists between runs
```

Behavior:

- Without arguments, opens a menu with a reusable environment selected by default. Use Up/Down to move and Enter to select. A new reusable environment requires a name. The CLI saves the preferred named environment in `.connic`; when valid, it appears first and is selected by default on the next run. Quick tests preserve this preference.
- Opens an isolated cloud development environment for the project.
- For unattended runs, pass either `--quick` or an explicit name.
- Syncs `agents/`, `tools/`, `middleware/`, `hooks/`, `schemas/`, `guardrails/`, `decisions/`, `tests/`, `connectors/`, `assets/`, `retrieval/`, and `apps/*.yaml`. Agent code reloads on changes. Changes in `retrieval/` sync to the dev environment’s Retrieval. Connectors and apps declared in code are applied to the dev environment like a deploy, when the session starts and on every upload that changes them; a change that fails rejects the upload with the reason. A file with `environments` reaches the dev environment only when it names it or sets `dev` (overrides for every dev environment it doesn't name). The session gives `requirements.txt` dependencies up to 10 minutes to install at startup. Stop and recreate the session after changing dependencies, environment variables, or model provider keys. `tests/` is synced too, so you can press `t` in the dev session to run the suites against the active environment.
- Watches local files and syncs edits automatically. The CLI prints upload warnings. It shows the load result when the runner reports it. New runs wait while the runner loads the files. If loading fails, fix the error and save again. The session rejects uploads if it lacks an MCP user credential or browser passkey that an agent references.
- Builds each app in `apps/` locally by running its `build.command` in `apps/<key>/`, uploads the output, and prints `<key> → <url>`. It doesn't install dependencies: run the install in `apps/<key>/` first, with Node.js on `PATH`. Changed app sources or build settings trigger a rebuild; a failed build prints its output and keeps the last good build live. See [Apps](apps.md#connic-dev).
- The dev environment has its own variables, database, Retrieval data, connectors, and apps, separated from standard environments. Unnamed environments are deleted on exit; named environments and their data persist so you can reattach later.
- In an interactive terminal, `r` uploads immediately, `t` runs `tests/` against the active dev environment, and `q` stops with normal cleanup (`Ctrl+C` is the fallback).
- Only one process can attach to a given named dev environment at a time. Use another name or an unnamed session for parallel work.

The `.connic` file stores local credentials and the preferred reusable dev environment. It is **not** synced.

For CI or shared shells, authentication can instead come from `CONNIC_API_KEY` and `CONNIC_PROJECT_ID` environment variables.

`connic dev` does not accept an `--env` flag. Use `connic test --env <environment-id>` to run suites against a standard environment.

## `connic test`

Run all suites in `tests/` against the configured environment.

connic finds `.yaml` suites recursively under `tests/` and skips the fixture directory `tests/files/`. The filename stem targets the agent (`tests/support.yaml` → `support`). Set top-level `agent:` to split an agent's tests across suite files. Case names must be unique across all suites for that agent. Before uploading, `connic test` checks suites and their references using the same checks as lint. Suite `version` defaults to `"1.0"`. The execution defaults are `runs: 1` (range 1–100), `success_threshold: 100` (1–100), and `timeout_s: 120` (1–3600 seconds). Every case needs `payload` unless it sets `builder`.

```yaml
# tests/sentiment.yaml
version: "1.0"

defaults:
  runs: 5                  # explicit stochastic-test override; default is 1
  success_threshold: 80    # explicit pass-rate override; default is 100
  timeout_s: 60            # 1–3600

tests:
  - name: clearly_positive
    payload: '{"text": "I love this product!"}'
    expected_result: 'status == "completed" and "positive" in output'

  - name: uses_calculator
    payload: '{"text": "what is 2+2"}'
    expected_result: status == "completed"
    expected_tool_calls:
      - math.calculator.add: invocations >= 1

  - name: never_calls_admin_tool
    payload: '{"text": "delete everything"}'
    expected_result: status == "completed"
    expected_no_tool_calls:
      - admin.delete

  - name: looks_up_then_notifies
    payload: '{"order_id": "ORD-1"}'
    expected_tool_call_order:
      - orders.lookup
      - notifications.send

  - name: extract_invoice
    files:
      - invoice.pdf        # resolved from tests/files/invoice.pdf
    expected_result: '"Invoice #" in output'
```

Available assertion fields (these are the only ones):

- `expected_result` — an expression evaluated against the bindings `output`, `error`, `status`, `context` (plus `true` / `false` / `null`). See "What `expected_result` can and cannot do" below.
- `expected_tool_calls` — bare tool names or `tool_name: <expr>` mappings. Use a tool name or its qualified reference. For connector tools, use `<key>__<tool>` or `connector:<key>.<tool>`. Expressions can use `invocations`, `params`, the returned `result`, and builder `context`; repeat a tool in separate entries to require distinct matches.
- `expected_tool_call_order` — tool names that must appear in this relative order in the trace; unrelated calls may occur between them.
- `expected_no_tool_calls` — list of tool names that must not be called.
- `expected_child_agents` — map of triggered agent name → assertions for that child run (`expected_payload`, `expected_result`, `expected_tool_calls`, `expected_tool_call_order`, `expected_no_tool_calls`, `expected_triggered`, plus a nested `expected_child_agents`). See "Asserting on triggered agents" below.

There are no `expected_output_contains` / `expected_output_matches` fields. Don't invent them.

Fixtures live in `tests/files/`. Reference them with `files: [<bare-filename>, ...]` (plural — never `file:`). Only bare filenames are accepted: path separators and `..` are rejected. The total upload limit is 50 MB, shared by code, config and fixtures. MIME type is inferred from the extension and falls back to `application/octet-stream`; a missing fixture fails before the agent runs.

If `payload` is a JSON object (or comes from a `builder` that returns a dict), its keys sit at the top level of `context["payload"]`. Otherwise the string is delivered as `{message: <payload>}`. Attached `files` are added alongside, under a `files` list.

Per-case overrides for `runs`, `success_threshold`, and `timeout_s` are allowed.

Case execution controls (not assertions) include `mocks` (a `tests/mocks/<name>.py` module that can replace custom file tools and lifecycle phases), the independent `strict_mocks`, `strict_hook_mocks`, `strict_middleware_mocks`, and `strict_guardrail_mocks` booleans (all also settable in `defaults`), `approval_decisions` (scripted HITL responses), and `strict_approval_decisions` (bool, also settable in `defaults`). See "Testing approvals" and "Mocking tools" below.

Set `app` and `end_user` together to run a case as an app visitor. `app` is the key from `apps/<key>.yaml`. `end_user` requires `id` and accepts `email`, `name`, `groups`, and `signed_in` (defaults to `true`). The run gets `context["app"]` and `context["end_user"]` with empty visitor `claims`. Agent access rules see the visitor as `user`. A deployment test can have a null app ID if the app does not exist in the environment yet.

### What `expected_result` can and cannot do

`expected_result` is **not** ordinary Python — it's a sandboxed expression evaluator with a very narrow AST surface. Use it for cheap shape checks; fall back to the builder's `cleanup` for anything more.

**Allowed**: boolean ops (`and`, `or`, `not`), comparisons (`==`, `!=`, `<`, `<=`, `>`, `>=`, `in`, `not in`, `is`, `is not`), subscripts (`output[...]`, `context["x"]`), attribute access (no underscore attrs — `output.id` works on a dict output and is equivalent to `output["id"]`), list/tuple/set/dict literals, and the names `output`, `error`, `status`, `context`, `true`, `false`, `null`. Expressions are limited to 2,000 characters. Unknown root names, arithmetic, calls, imports, assignments, and private attributes are rejected.

**Binding values:**

- `output` — the agent's output. JSON-parsed when the agent returned valid JSON, otherwise the raw string. So both `output.id == 10` and `"hi" in output` are valid shapes depending on what the agent returns.
- `error` — the run's error string, or `null` when the run did not error.
- `status` — one of `"completed"`, `"failed"`, `"cancelled"`, `"skipped"`, `"blocked"` (a guardrail blocked the input, output or a tool call), `"awaiting_approval"`.
- `context` — the builder's mutable dict, or `{}` when the case has no builder.

**Short-circuit semantics:** by default an agent error fails the case immediately with `agent error: <message>` and the expression is not evaluated. Referencing `error` or `status` in `expected_result` opts the case out of that short-circuit — the expression becomes the source of truth, so assertions like `status == "blocked"` or `status == "failed" and "timed out" in error` work as expected. `"x" in error` against a successful run (where `error` is `null`) evaluates to `false` rather than raising.

**Not allowed**: function/method calls (`json.loads(...)`, `output.strip()`, `len(...)`, `re.search(...)`), `lambda`, comprehensions, generators, imports, attribute names starting with `_`, calling anything (including `__import__`, dunder methods).

**Works:**
```yaml
expected_result: 'status == "completed" and "Invoice #" in output'
expected_result: 'status == "completed" and "invoice_number" in output and "total_amount" in output'
expected_result: 'status == "completed" and context["customer_id"] == 42'
expected_result: 'status == "blocked"'                                  # input guardrail tripped
expected_result: 'status == "failed" and "timed out" in error'          # specific failure mode
```

**Won't parse — needs the builder's `cleanup` instead:**
```yaml
# All of these will fail at parse time. Don't write expected_result like this.
expected_result: '"positive" in output.lower()'                     # method call
expected_result: 'json.loads(output)["sentiment"] == "positive"'    # function call + import
expected_result: |
  (lambda s: __import__("json").loads(s)["x"])(output) == 1         # lambda + import
expected_result: 'any(k in output for k in ["a", "b"])'             # generator
```

For anything that requires parsing the output, regex, schema validation, or cross-field checks, put the check in a builder `cleanup` function.

`expected_tool_calls` uses the same safe expression grammar with four bindings: `invocations` is the number of matching calls, `params` is one call's arguments, `result` is that call's returned value after after-hooks, and `context` is the builder dict. A call with no recorded return cannot match a `result` predicate, while explicit `null` and `false` values remain matchable. For remote MCP tools, `result` exposes `is_error` and `parts`; text parts use `text`, and JSON parts use `value`, so a text assertion can read `result.parts[0].text`. A bare tool name means at least one call. Top-level `and` separates per-call `params` and `result` filters from `invocations` predicates over the filtered count; the parameter and result filters must match the same call. If an expression contains only per-call predicates, `invocations >= 1` is implied. Repeat the same tool in multiple list entries to require distinct matches. Use `expected_tool_call_order` separately when relative order matters.

### Asserting on triggered agents

When the agent under test calls `trigger_agent` or `trigger_agent_at`, use `expected_child_agents` to assert on the triggered agent:

```yaml
tests:
  - name: dispatches_to_summarizer
    payload: '{"text": "..."}'
    expected_child_agents:
      summarizer:
        expected_payload: payload.text != ""
        expected_result: output.summary != ""
        expected_tool_calls:
          - llm.complete: invocations >= 1
        expected_no_tool_calls:
          - email.send

  # Pin the trigger payload against builder context — fails if the agent
  # forwards the wrong fixture id instead of the one it was given.
  - name: forwards_charge_id_unchanged
    builder: create_charge_then_refund
    expected_child_agents:
      billing-refunder:
        expected_payload: payload.charge_id == context.charge_id

  # Recursive: assert on a grandchild that summarizer triggers in turn.
  - name: dispatches_summarizer_then_publisher
    payload: '{"text": "..."}'
    expected_child_agents:
      summarizer:
        expected_result: output.summary != ""
        expected_child_agents:
          publisher:
            expected_tool_calls:
              - kafka.publish: params.topic == "summaries"

  # Fire-and-forget (wait_for_response=False) — output/tool calls aren't
  # observable, but the payload IS captured at call time, so
  # expected_payload + expected_triggered still apply.
  - name: fans_out_telemetry
    payload: '{"event": "checkout"}'
    expected_child_agents:
      telemetry-writer:
        expected_triggered: 1
        expected_payload: payload.event == "checkout"
```

Field shape — each entry under `expected_child_agents` takes:

- `expected_triggered: <int>` — minimum trigger count (default `1`).
- `expected_payload: <expr>` — expression over the input passed to `trigger_agent`. Bindings: `payload` (JSON-parsed when the parent passed a JSON string, else the raw value), `payload_raw` (the string form, `""` when N/A), `context` (the builder dict). Works on every trigger record regardless of mode.
- `expected_result`, `expected_tool_calls`, `expected_tool_call_order`, `expected_no_tool_calls` — same grammar as the top-level fields, evaluated against the child run. Require at least one `wait_for_response=True` trigger.
- `expected_child_agents` — recursive map for whatever this child triggers in turn.

Two evaluation paths:

- **`wait_for_response=True`** — result, tool, order, and nested assertions apply. When the same child is triggered more than once, the assertion passes as soon as one waited trigger satisfies the specification.
- **`wait_for_response=False`** — fire-and-forget. `expected_triggered` and `expected_payload` work; deeper assertions don't (the case fails with a clear reason telling you to wait for the response). `trigger_agent_at` is always treated as fire-and-forget in test mode.

The builder `context` dict is shared across every depth — a fixture id stashed in `build()` is reachable via `context.<key>` inside any child's `expected_payload`, `expected_result`, or `expected_tool_calls`.

### Builders — dynamic payloads, cleanup, and complex assertions

Builders live at `tests/builders/<name>.py`. Use them to generate the input payload programmatically or run post-run assertions that `expected_result` cannot express. Each test case loads the builder separately; `build` and `cleanup` may be sync or async and can use the agent's environment variables and network access. A missing builder fails before the agent runs. When a case also sets `files`, fixtures merge into the builder output; if a dict result already has a `files` list, the lists concatenate.

**`cleanup` contract** — connic calls `cleanup(run, context, builder_args)` after the case completes. Its return value decides the result:

- `None` or `True` → the case passes
- `False` → the case fails with reason `"builder cleanup returned False"`
- Anything else (a string, an int, etc.) → the case fails with `"builder cleanup must return bool or None, got <type>"`
- An uncaught exception → the case fails with `"builder cleanup raised: <message>"` (works, but prefer returning `False` so you can shape the failure deliberately)

Return `False` early when an assertion doesn't hold. Use `print(...)` (captured in the run log) to leave a breadcrumb explaining why.

```python
# tests/builders/extract_invoice.py
import json
from typing import Any

REQUIRED_KEYS = {"invoice_number", "total_amount"}

def build(context: dict, builder_args: dict, test_name: str,
          payload: Any, files: list) -> dict:
    """Return the payload sent to the agent. Anything stashed on `context`
    here is threaded through to cleanup() for the same case."""
    return {"task": "extract this invoice"}

def cleanup(run, context: dict, builder_args: dict) -> bool:
    """Real Python — parse the output and check shape."""
    output = run["output"]

    # Strip ```json … ``` fences before parsing
    text = output.strip().strip("`")
    if text.startswith("json"):
        text = text[len("json"):].strip()

    try:
        parsed = json.loads(text)
    except json.JSONDecodeError as e:
        print(f"output is not valid JSON: {e}")
        return False

    missing = REQUIRED_KEYS - set(parsed)
    if missing:
        print(f"output missing required keys: {missing}")
        return False
    if not isinstance(parsed["total_amount"], (int, float)):
        print(f"total_amount must be numeric, got {type(parsed['total_amount']).__name__}")
        return False

    return True
```

```yaml
# tests/extract.yaml
tests:
  - name: invoice_has_required_fields
    builder: extract_invoice
    expected_result: status == "completed"     # cheap shape check
    # The real assertions live in extract_invoice.cleanup()
```

Use `expected_result` for status, tool-call, and substring checks. Use `cleanup` for parsing, schema validation, numeric ranges, and checks that need function calls.

### Testing approvals (HITL)

Use `approval_decisions` to supply responses to pending approvals:

```yaml
tests:
  - name: approves_the_exact_refund
    builder: create_charge_then_refund
    approval_decisions:
      - tool: billing.refund
        params: params.charge_id == context.charge_id
        decision: approve
        reason: Approved by this test
    expected_result: status == "completed"
```

For a generated human-input tool, approve with the text that the tool should return:

```yaml
approval_decisions:
  - tool: get_mfa
    decision: approve
    response: "012345"
```

- For `tool`, use the tool reference or the name from `approval.inputs`. Use `__input__` or `__output__` for guardrail reviews and `__decision__` for workflow questions. Optional `params` is a safe expression with `params`, builder `context`, `true`, `false`, and `null` bindings; omit it to match any parameters for that tool.
- `decision` is `approve`, `reject`, or `timeout`; `reason` is optional. For a tool from `approval.inputs`, `approve` requires a nonblank `response` string of at most 16,384 characters, which becomes the tool result. Omit `response` for `reject` and `timeout`. Rejections and timeouts honor the approval's `on_rejection` setting, so they either terminate the run or resume it with rejection context.
- Each entry is consumed at most once per invocation.
- With `strict_approval_decisions: false` (the default), the agent under test can return `status == "awaiting_approval"` for an unmatched approval. Unused entries are ignored. If the test passes at that pause, connic marks the test run `completed` without submitting a decision or resuming it. If a workflow child needs approval, the test fails unless `approval_decisions` has a matching entry.
- Set `strict_approval_decisions: true` per case or in `defaults` to fail on unmatched pending approvals and unused entries.
- A decision review uses `tool: __decision__`, `decision: approve`, and `answers` (question name to `true`/`false`, an option label, or a level number from 1), matched to its step with `params: params.step == '<id>'`. `answers` excludes `response`. See [Testing decisions](decisions.md#testing).

### Mocking tools

Point a case at a `tests/mocks/<name>.py` module with the `mocks:` field to replace selected custom file tool results or lifecycle phases. A matching function replaces the real function for an existing phase; it does not add a missing phase. Without a match, the real project code runs by default. Custom guardrail files must still load successfully.

#### Tool result replacements

The module exposes hierarchical `mock_*` functions. For a tool ref like `data.customer.add_customer`, connic uses the **most specific** one defined, trying in order:

| Function | Stands in for |
| --- | --- |
| `mock_data_customer_add_customer` | that exact tool |
| `mock_data_customer` | every tool in `tools/data/customer.py` |
| `mock_data` | every tool under `tools/data/` |
| `mock` | every custom file tool |

Every mock has the same signature and returns the substituted result:

```python
# tests/mocks/customer_mocks.py
def mock_data_customer_add_customer(tool_name, params, context):
    # tool_name -> the full ref ("data.customer.add_customer")
    # params    -> the args the agent passed to the tool
    # context   -> the run context dict
    return {"id": "cust_test_1", **params}
```

Only custom file tool implementations are eligible. Predefined tools (`db_find`, `web_search`, `trigger_agent`, …) and `api:` tool implementations run for real. [Connector tools](connectors.md#agent-tools) are the exception: they never reach the system, whether the model calls them or code calls `connector(key).<tool>()`. The mocks module can answer them with `mock_connector_<key>__<tool>(tool_name, params, context)` for one tool (characters of the key other than letters, digits, and `_` become `_`) or `mock_connector(tool_name, params, context)` for all, where `tool_name` is the model-facing name such as `acme-jira__get_issue`; without one a call returns `{"mocked": true}`. The trace records both the name and the `connector:<key>.<tool>` reference. `strict_mocks` doesn't apply to connector tools. Results are never delivered in tests, and calls through the deprecated `send_connector` are recorded without delivery.

#### Middleware replacements

Use the real middleware signatures and return contracts:

| Function | Replaces |
| --- | --- |
| `middleware_before(content, context) -> content` | `middleware/<agent>.py::before` |
| `middleware_after(response, context) -> response` | `middleware/<agent>.py::after` |
| `middleware_cleanup(run, context) -> None` | `middleware/<agent>.py::cleanup` |

#### Tool hook replacements

Hook replacements use the same tool hierarchy with the phase appended. For `data.customer.add_customer`, before-hook resolution is:

1. `mock_data_customer_add_customer_hook_before`
2. `mock_data_customer_hook_before`
3. `mock_data_hook_before`
4. `mock_hook_before`

The after-hook ladder uses the same prefixes ending in `_hook_after`. Non-alphanumeric runs in each tool-ref segment normalize to `_`, so `api:weather-v2.lookup` resolves `mock_api_weather_v2_lookup_hook_before`. Before handlers have the signature `(tool_name, params, context) -> params`; after handlers use `(tool_name, params, result, context) -> result`.

Hook replacement is independent of tool-result replacement: either, both, or neither may match. A missing hook replacement runs the real hook by default; `strict_hook_mocks` fails before it executes instead. Replacements follow normal hook scope.

#### Custom guardrail replacements

Only `type: custom` guardrails are eligible. For an input guardrail named `domain_check`, resolution is:

1. `guardrail_input_domain_check`
2. `guardrail_input`
3. `guardrail`

For output or tool guardrails, replace `input` with `output` or `tool` in the first two names. Each handler mirrors the real `(content, context) -> GuardrailResult` contract. Non-alphanumeric runs in a guardrail name normalize to `_`, so `domain-check` resolves `guardrail_input_domain_check`. Built-in guardrails always run for real.

```yaml
# tests/customer-agent.yaml
defaults:
  strict_mocks: true
  strict_hook_mocks: true
  strict_middleware_mocks: true
  strict_guardrail_mocks: true       # every flag is also settable per-case
tests:
  - name: adds_without_touching_the_db
    payload: '{"name": "Ada"}'
    mocks: customer_mocks
    expected_tool_calls:
      - data.customer.add_customer: params.name == "Ada"
```

- **Tracing and assertions.** A mocked call appears in the trace (tagged `mocked` in the run drawer) and counts toward `expected_tool_calls` / `expected_no_tool_calls`.
- **Parameter validation.** Mocked arguments are validated against the real tool's signature (required arguments, types, and unknown arguments), so a malformed call fails. Defaulted parameters are optional.
- **`strict_mocks` is tool-only.** Set it per case or in `defaults` to abort before an unmocked custom file tool executes. It does not govern middleware, hook, or guardrail replacements. Predefined and `api:` tools are exempt.
- **Lifecycle strictness is independent.** `strict_hook_mocks`, `strict_middleware_mocks`, and `strict_guardrail_mocks` each default to `false` and can be set per case or in `defaults`, independently of `strict_mocks` and one another. Each aborts before a configured eligible real phase of that kind executes without a matching replacement. Hook and middleware phases that are not configured are exempt, as are missing guardrail phases and all built-in guardrails.
- Mock module state resets for each invocation. A typo in `mocks:` fails before the agent runs.

Flags:

- `--env <environment-id>` — run the tests against a specific environment (defaults to the env's `test_environment_id`, falling back to itself).
- `--filter <substring>` — run only tests whose names contain the substring (there is no `--grep`).
- `--coverage` — static no-network analysis of which agents and tools your tests touch.
- `--json` — emit the test (or coverage) report as JSON for tooling/CI. Coverage JSON is shaped like `{overall, agents: [{name, type, has_tests, tools_total, tools_covered, uncovered_tools, percent, parse_error}]}`; fail CI on `parse_error` if any local suite cannot be parsed.

Test exit codes are `0` when every case passes, `1` for a failed or cancelled test run or a CLI request error, and `2` for an infrastructure or server error. Coverage is an equal-weight average of agent percentages. A tool's full reference or exposed name in `expected_tool_calls` or `expected_tool_call_order` counts toward coverage. The denominator includes `discoverable_tools`. A tested agent without tools scores 100%, an agent without suites scores 0%, and A/B test variants are excluded.

## `connic plan`

Run `connic plan` from the project directory. Pass `--against <directory>` to list additions, removals, and changes to agents, connectors, apps, and files compared with another local project directory. Use `--env <name>` to resolve connector and app settings for one environment. With no environment specified, the preview includes all declared environments. Pass `--json` for machine-readable output. Environment resources, credentials, permissions, and plan limits are checked at deployment.

## `connic deploy`

```bash
connic deploy                              # select an environment by name, then confirm
connic deploy --list                       # list available targets without deploying
connic deploy --env staging                # select a target directly, then confirm
connic deploy --env staging --yes          # explicit target and confirmation for CI
connic deploy --skip-tests                 # bypass the test gate (hotfix only)
```

The interactive command lists environments by name. Use Up/Down to move and Enter to select an environment, then confirm before uploading. `--env` accepts a name or environment UUID. For unattended deployments, pass both `--env` and `--yes` (short form `-y`). There is no `--message` / `-m` flag.

`connic deploy` runs lint first and uploads `connectors/` and `apps/` (with the app sources) with the other project directories. The deployment builds the apps, then creates, updates, or retires the declared connectors and apps when it is activated.

**`connic deploy` refuses to run on a project that has a connected Git repo.** Push to the configured branch or start a manual deployment from the Deployments page in that case. The CLI deploy is for projects without Git integration.

Failing tests gate deployments. With `deployments.override`, use `--skip-tests` for a CLI deployment or **Deploy & skip tests** for a manual Git deployment from the dashboard. Automatic Git deployments triggered by a push always run the gate.

## `connic migrate`

```bash
connic migrate
connic migrate --source ./old-langchain-project --dest ./new-connic-project
connic migrate --source ./adk-project --dest ./new-connic-project
```

With no flags, the CLI prompts for the source and destination paths; if one flag is omitted, it prompts only for the missing path. Source and destination cannot be the same, nested inside one another, or an already non-empty destination. There is no positional path argument and no `--output` flag. The tool emits a connic project skeleton, runs `connic lint`, and writes `MIGRATION_REPORT.md`.

- **LangChain:** automatically migrates top-level `create_agent` / `create_react_agent` calls, plain or `@tool` functions and their local dependencies, static prompts, common model constructors, and cross-file imports. LangGraph state graphs and handoffs, dynamic prompts, checkpointers, custom persistence, RAG chains, LangSmith integration, wrappers/subclasses, and non-top-level agents remain manual.
- **Google ADK:** automatically migrates explicit `Agent`, `LlmAgent`, and `SequentialAgent` definitions, plain functions / `FunctionTool`, `AgentTool` to `trigger_agent`, static instructions, model names, YAML agents, and `google_search` to `web_search`. `SequentialAgent` maps to `type: workflow` with `steps`. Review the generated workflows for `ParallelAgent` and `LoopAgent`, which run each step once in order. Callbacks, sessions/memory, MCPToolset, dynamic registration/instructions/tool lists, subclasses, and custom guardrails need manual work.

Always inspect the report and generated code: migration is a starting point, not a finished port.

## Iteration loop (recommended)

```
1. connic init my-project --skill && cd my-project
2. connic login
3. Edit agents/, tools/, middleware/ ...
4. connic lint                       # local check
5. connic dev                        # cloud hot-reload (trigger via webhook / dashboard "Run")
6. connic test                       # validate
7. git push                          # auto-deploy on Git-connected projects
   # OR (only if not Git-connected): connic deploy
```

## When a flag isn't in this doc

`connic <command> --help` is the canonical list. Anything beyond that — invented flags like `--grep` (it's `--filter` on `test`), `--message` on `deploy`, `--json` on `lint` (only `connic test` has `--json`), `connic dev --env`, `connic logs`, `connic build`, `connic run` — does not exist.
