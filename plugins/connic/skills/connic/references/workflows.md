# Workflows

Canonical docs: `https://connic.co/docs/v1/build/workflows`

A workflow agent (`type: workflow`) runs other agents of the project in a fixed order. Each agent runs as a child of the workflow with its own YAML file, model, tools and middleware. Conditions decide which steps run, what each agent receives and when the workflow ends. Use a workflow when the order is known in advance. When a model should decide whether another agent takes over, give it [`trigger_agent`](predefined-tools.md#agent-orchestration) instead. To route by meaning, put a [`decide` step](#decision-steps) before the branch instead of a classifier agent.

## Contents

- [Write a workflow](#write-a-workflow)
- [Steps](#steps)
- [References and conditions](#references-and-conditions)
- [Branches and early stops](#branches-and-early-stops)
- [Inputs and outputs](#inputs-and-outputs)
- [Decision steps](#decision-steps)
- [Nested workflows and approvals](#nested-workflows-and-approvals)
- [Middleware, retries and defaults](#middleware-retries-and-defaults)
- [Move from `type: sequential`](#move-from-type-sequential)
- [Check a workflow](#check-a-workflow)
- [Testing](#testing)
- [Traces and MCP](#traces-and-mcp)
- [Common mistakes](#common-mistakes)

## Write a workflow

```yaml
# agents/route-ticket.yaml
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

- A workflow requires `version`, `name`, `description` and a non-empty `steps` list. An agent step names an LLM, tool or workflow agent in `agents/`.
- `context.is_premium` comes from the workflow's own `before` middleware in `middleware/route-ticket.py`.
- The workflow's own `guardrails` check its input and its final output. Output rules can't use `on_rejection: rewrite`, which needs a generative model.
- `concurrency`, `context_compression`, `voice_config`, `apps`, `sandbox` and `approval.inputs` fail validation on a workflow.

## Steps

| Step | Runs |
| --- | --- |
| `- classify-ticket` | The agent. |
| `- research: context.is_premium is true` | The agent when the condition is true. |
| `- agent: <name>` with `id`, `condition`, `input` | The agent with a step ID, a condition or a custom payload. Use this form for conditional agents named `agent`, `id`, `condition`, `input`, `choose`, `decide` or `stop`. |
| `- choose: [...]` | The first agent whose condition is true. Exactly one unconditional fallback must come last. |
| `- stop: <condition>` or `- stop: {condition, output, status}` | Nothing. Ends the workflow when the condition is true. |
| `- decide: ...` with `id` | Questions for the [decision model](https://connic.co/docs/v1/build/connic-models#decision-model) or a person. See [Decision steps](#decision-steps). |

Repeated agents are allowed. Give each invocation a unique `id` to refer to it separately.

## References and conditions

| Reference | Value before the step runs |
| --- | --- |
| `input` | The last completed agent's output; the workflow input before the first agent runs |
| `original_input` | The workflow input after its input guardrails ran |
| `context` | The workflow's own run context. Child contexts stay separate. |
| `steps.<id>.output`, `.status`, `.run_id` | An earlier step by ID or unique agent name. Use brackets for hyphens: `steps['lookup-customer'].output`. |

- Conditions use the [tool expression grammar](agent-yaml.md#tools-list--patterns) with these bindings: comparisons, `in`, parentheses, `and`, `or`, `not`. Check booleans with `is true`. A missing field makes a condition false.
- A step checks its condition right before it runs. If the classifier returns `is_premium`, use `input.is_premium is true` in the next step or `steps.ticket.output.is_premium is true` later.
- A skipped step leaves `input` unchanged, creates no child run and has `status: skipped`, `output: null` and `run_id: null`. A completed step has `status: completed` even if it returned null, so test `steps['billing-support'].status == 'completed'` to know whether it ran.
- References must point to earlier steps and be unambiguous.

## Branches and early stops

- `choose` tests every alternative against the same input and runs only the first match. The others count as skipped. The next step receives the selected agent's output.
- `- stop: input.valid is false` ends the workflow successfully with the current input. To return another result, use `condition` and `output` under `stop`, e.g. `output: steps.draft.output`.
- `status: skipped` under `stop` ends the run as `skipped`, with no output and no connector results. See [Skipped runs](decisions.md#skipped-runs).
- Without a matching `stop`, the workflow returns the current input after the last step. If the last step is a `decide` step, it returns the answers.

## Inputs and outputs

```yaml
steps:
  - draft
  - agent: reviewer
    id: first
  - stop:
      condition: input.approved is true
      output: steps.draft.output
  - agent: revise
    input:
      draft: steps.draft.output
      feedback: steps.first.output.feedback
  - agent: reviewer
    id: second
  - stop:
      condition: steps.second.output.approved is true
      output: steps.revise.output
  - handoff
```

- A custom `input` or `stop.output` accepts literals and references in nested lists or objects. Values keep their JSON types.
- A string resolves as a reference when it equals a root (`input`, `original_input`, `context`, `steps`) or starts with one followed by a dot or bracket. `input_file` stays a string.
- References resolve only when the condition matches. A missing field in a mapping fails the workflow.
- A tool agent's result reaches the next step as a JSON value. Strings that contain a JSON object or array are parsed.

## Decision steps

```yaml
steps:
  - decide:
      check: Is this an unsolicited sales pitch?
    id: screen
  - stop:
      condition: steps.screen.output.value
      status: skipped
  - support
```

A `decide` step runs within the workflow and has `run_id: null`. It asks questions about the current input and stores the answers under its required `id`. The next step still receives the same input. With one inline question, read `steps.screen.output.value`; with a decision file, read answers by name, e.g. `steps.ticket.output.topic.value`. Decision files, thresholds, reviews by a person and testing: [decisions.md](decisions.md#decide-steps-in-workflows).

## Nested workflows and approvals

- A step can run another workflow. It has its own `context`, `original_input` and `steps`. A `stop` returns to the parent by default, which continues with the next step.
- If a child run ends as `skipped` or `failed`, the parent workflow ends with the same status.
- When a step waits for an [approval](agent-yaml.md#approvals), the workflow waits too. It resumes at the pending step with earlier results and the selected branch intact. If the steps changed while the run was suspended, the run fails on resume.
- `connic lint` reports dependency cycles between workflows.

## Middleware, retries and defaults

- `middleware/<workflow>.py` runs around the whole workflow. When the workflow ends with `status: skipped`, connic skips `after` and passes `skipped` to [`cleanup`](tools-and-python.md#cleanup-after-every-run). While the run waits for an approval or a step, `cleanup` waits too and runs once the resumed run ends.
- `retry_options.attempts`, `initial_delay`, `max_delay` and `rerun_middleware` control operation-level retries of the whole workflow; `attempts` includes the first attempt. `before` runs again only with `rerun_middleware: true`. See [retries](agent-yaml.md#llm-retries-and-timeouts) and [when middleware re-runs](tools-and-python.md#when-middleware-re-runs).
- A local `steps` list replaces the inherited list from `_defaults.yaml` and keeps repeated agents. An inherited `agents` list doesn't carry over to a workflow.

## Move from `type: sequential`

`type: sequential` with `agents` still works, but can't take conditions, branches or inputs. Change `type` to `workflow` and rename `agents` to `steps` without changing the order:

```yaml
# before
type: sequential
agents:
  - extract-invoice
  - check-totals

# after
type: workflow
steps:
  - extract-invoice
  - check-totals
```

If the agent inherits `agents` from `_defaults.yaml`, add them to `steps`.

## Check a workflow

`connic lint` checks step agent names, expressions, IDs, references, the `choose` fallback order and cycles between workflows. See [lint](cli-and-dev.md#connic-lint).

## Testing

In `connic test`, each agent the workflow calls gets a child run, so [`expected_child_agents`](cli-and-dev.md#asserting-on-triggered-agents) asserts on it. `expected_payload` checks what the step received, and `expected_result` checks its result. A skipped step creates no child run. `expected_triggered` sets a minimum count, e.g. `2` for an agent that runs twice.

```yaml
# tests/route-ticket.yaml
version: "1.0"

tests:
  - name: billing_ticket_reaches_billing
    payload: '{"id": "T-1", "text": "I was charged twice for my order."}'
    expected_result: status == "completed"
    expected_child_agents:
      classify-ticket:
        expected_result: output.category == "billing"
      billing-support:
        expected_payload: payload.request.id == "T-1"
  - name: spam_returns_early
    payload: '{"id": "T-2", "text": "Buy cheap followers now"}'
    expected_result: output.ignored == true
```

Exercise each path: skipped steps, every `choose` branch, missing fields and early stops. Answer `decide` reviews with [`approval_decisions`](decisions.md#testing).

## Traces and MCP

- The workflow trace shows which condition matched, which branch ran and why a step was skipped. Steps after a successful `stop` appear as **Not reached**. The trace links each executed agent step to its child run.
- Through connic MCP, [`get_agent`](platform-mcp.md) returns the configured `steps`. With `include_traces: true`, `get_run` returns a `workflow` object on routing spans. It includes the step status and, where applicable, the condition, selected branch, skip reason and child run ID. Executed `decide` steps appear as `decision` spans.

## Common mistakes

- Adding a classifier agent to route by topic or filter spam. Use a [`decide` step](#decision-steps).
- `agents:` on `type: workflow`, or `steps:` on `type: sequential`.
- A `choose` without an unconditional fallback, or with the fallback not last.
- `steps.<id>` on a later step, a step ID used twice, or `steps.reviewer` when `reviewer` runs twice.
- Reading `steps.x.output` to check whether a step ran. Read `steps.x.status`.
- `concurrency` on a workflow agent. Set it on the step agents.
