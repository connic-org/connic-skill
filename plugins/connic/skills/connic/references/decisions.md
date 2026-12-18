# Decisions

Canonical docs: `https://connic.co/docs/v1/build/decisions`

A decision asks `connic/decision-1` yes/no, category and score questions about text or JSON. Each answer comes with a confidence from 0 to 1; the model writes no text. Use decisions to choose workflow steps, an agent's model or tools, to skip unwanted runs, to check guardrails and to hand unclear cases to a person. Before building a classifier agent or keyword rules for routing, spam filtering or escalation, use a decision. decision-1 bills input tokens only, as Project credit at the [catalog](https://connic.co/docs/v1/build/connic-models) rate.

## Contents

- [Decision files](#decision-files)
- [Answers](#answers)
- [`decide` steps in workflows](#decide-steps-in-workflows)
- [Skipped runs](#skipped-runs)
- [Answers from a person](#answers-from-a-person)
- [Questions in guardrails](#questions-in-guardrails)
- [`decide` in code](#decide-in-code)
- [Testing](#testing)
- [Playground and traces](#playground-and-traces)
- [Common mistakes](#common-mistakes)

## Decision files

`decisions/<name>.yaml` defines one decision, named after the file. Place files directly in `decisions/`. `connic lint`, `connic test`, `connic dev` and deployments validate the files and references in workflow steps and guardrails.

```yaml
# decisions/support-triage.yaml
questions:
  topic:
    classify: Which team handles this request?
    options:                     # a list of labels, or labels mapped to descriptions
      billing: Payments, invoices, refunds and charges
      support: Product questions and technical problems
  urgency:
    score: How quickly does this need attention?
    levels: [Routine question, Work is delayed, Service is down]   # lowest first
min_confidence:
  topic: 0.8                     # answers below it are uncertain
on_uncertain:
  topic: review                  # a person answers when uncertain
```

- File and question names use letters, digits, `-` and `_`, up to 64 characters. A file has 1 to 1,000 questions.
- Each question has exactly one of `check` (yes/no), `classify` with `options` (2 to 255 unique labels of up to 128 characters) or `score` with `levels` (2 to 255).
- `min_confidence` and `on_uncertain` are set per question. `on_uncertain` takes only `review` and needs a `min_confidence` for the same question.
- `by: human` asks a person every time without calling a model. It takes no `model`, `min_confidence` or `on_uncertain` and works only in workflow `decide` steps.
- Omit `model`. Decisions run on `connic/decision-1`; any other model fails at run time.

## Answers

| Question | `value` | Also returned |
| --- | --- | --- |
| `check` | `true` or `false` | `probability` of yes |
| `classify` | one of the option labels | `probabilities` per label |
| `score` | the expected level from 1, often fractional (`2.94`) | `probabilities` per level number (`"1"`, `"2"`, …) |

Every model answer also has `confidence` and `uncertain`, which is true when the confidence is below the question's `min_confidence`. A minimum alone only marks the answer and the run continues with it. With `on_uncertain: review` a person answers instead. Within one run, the same question about the same input is answered once and reused.

## `decide` steps in workflows

A `decide` step in a [workflow agent](workflows.md) asks its questions about the current input and stores the answers under its `id`. The next step still receives the same input, unless the `decide` step is the last step: then its answers are the workflow's output.

```yaml
# agents/route.yaml
version: "1.0"
name: route
type: workflow
description: Skip sales pitches and route customer requests.
steps:
  - decide:
      check: Is this an unsolicited sales pitch?
    id: screen
  - stop:
      condition: steps.screen.output.value
      status: skipped
  - decide: support-triage       # decisions/support-triage.yaml
    id: ticket
  - agent: support
    input:
      request: original_input
      topic: steps.ticket.output.topic.value
      urgency: steps.ticket.output.urgency.value
```

- Fields: `decide` and `id` (both required), `condition`, `input` (what to ask about; defaults to the current input), `min_confidence` and `on_uncertain`. The last two override the file per question.
- `decide` takes a file name, one inline question (`check`, `classify` + `options` or `score` + `levels`) or inline `questions:` in the file format, including `by: human`.
- With one inline question, the step output is the answer itself: `steps.screen.output.value`. With a file or `questions:`, read answers by name: `steps.ticket.output.topic.value`. Use brackets for hyphenated names.
- A step whose `condition` is false is skipped and its output is `null`.

The agent that receives the answers can pick its [model per run](agent-yaml.md#model-per-run) and [conditional tools](agent-yaml.md#tools-list--patterns) from them:

```yaml
# agents/support.yaml
model:
  - connic/glm-5.3: input.urgency >= 2.5
  - connic/glm-5.3-flash
tools:
  - orders.get_order
  - billing.refund: input.topic == 'billing'
```

## Skipped runs

`stop` with `status: skipped` ends the run as `skipped` (the default `status` is `completed`). The run returns an empty output and delivers no connector results. Only decision tokens are billed if the workflow stops before running a child agent and has neither `before` nor `cleanup` middleware. A skipped child run also skips the workflow that started it.

In the dashboard, filter Agent Runs by the Skipped status. **Run anyway** on a skipped run runs it again with the same input and continues past the stop that skipped it. It needs the run's stored input and runs in the same environment.

## Answers from a person

An uncertain answer to a question with `on_uncertain: review`, and every `by: human` question, pauses the run. In **Project → Approvals**, the reviewer sees each open question and any model answer with its confidence. A human answer contains `value`, `by: human` and `uncertain: false`. Rejecting the request fails the run. The wait follows the workflow agent's `approval.timeout` (default 3600 seconds).

```yaml
steps:
  - decide:
      by: human
      questions:
        received:
          check: Has the returned item arrived at the warehouse?
    id: delivery
```

The approval's tool name is `__decision__`. Its params are `step` (the step `id`), `questions` (the open ones), `answers` (the model's), `min_confidence` and `subject` (the input asked about). Through the REST API or connic MCP, approve with `response` set to a JSON object string with one answer per open question: `true`/`false` for a check, an option label for a classification, a level number from 1 for a score, such as `{"topic": "billing"}`.

## Questions in guardrails

A [guardrail](guardrails-schemas-mcp.md#guardrails) rule can ask a question instead of running a built-in check. Input rules ask about the request, output rules about the reply, and rules under `guardrails.tools.<tool-ref>` about the tool call's parameters before it runs.

```yaml
guardrails:
  input:
    - check: Does the message ask for another customer's data?
      mode: block
      message: I can only help with your own account.
      min_confidence: 0.7
      on_uncertain: review
    - use: support-triage.urgency
      when: value >= 2.5
      mode: warn
  tools:
    billing.refund:
      - check: Is the refund reason vague or missing?
        mode: review
  output:
    - check: Does the reply promise a refund?
      mode: review
      on_rejection: rewrite
```

- A `check` triggers the rule when the answer is yes. `classify` (with `options`) and `score` (with `levels`) need `when`, an expression over `value`, `confidence`, `uncertain` and the usual `input`, `output`, `param` and `context` roots. Only `check` has `probability`.
- `use: <decision>.<question>` asks one question from `decisions/` with its `min_confidence` and `on_uncertain`. Rule settings override them. `by: human` decisions can't be used.
- `mode` is `block`, `warn` or `review`. `on_uncertain` replaces the mode for an uncertain answer: `allow`, `warn`, `block` or `review`. It needs `min_confidence`.
- `message` sets the review note and the reply when the rule blocks an input or output. Without it, the reviewer sees the question.
- `on_rejection` sets what a rejected review does: `block` for input; `block` or `rewrite` for output; `fail` (default) or `continue` for tool calls. `rewrite` has the agent revise the reply with the reviewer's feedback and checks the new draft again, up to `max_rewrites` (default 1); it needs a generative agent model. `timeout` sets the review wait, from 30 to 604800 seconds.
- `condition` skips the rule, and its model call, when false.

Built-in `topic_restriction` and `relevance` rules can run on decision-1 with `model: connic/decision-1`. They then accept `min_confidence` and `on_uncertain`; `topic_restriction` needs `allowed_topics` or `blocked_topics`.

## `decide` in code

Call `decide` from a tool or middleware to ask the questions of a decision file. It returns the answers by question name.

```python
from connic import decide

async def route_ticket(text: str) -> dict:
    """Classify a support ticket and flag an unclear topic for review."""
    answers = await decide("support-triage", input=text, min_confidence={"topic": 0.8})
    return {
        "topic": answers.topic.value,
        "needs_review": answers.topic.uncertain,
        "urgency": answers.urgency.value,
    }
```

- `decide(name, *, input, model=None, min_confidence=None)` asks a file's questions. `min_confidence` overrides the file per question.
- `decide.check(question, *, input)`, `decide.classify(question, *, options, input)` and `decide.score(question, *, levels, input)` ask one question and return one answer; each also takes `min_confidence` as a number. `decide.batch(*, questions, input)` takes questions in the file format.
- `input` accepts JSON values. A string must contain at least one non-whitespace character. Answers support attribute access (`answers.topic`) or brackets (`answers["needs-review"]`).
- Read `.value` or `.uncertain` explicitly. `if answer:` raises `TypeError`, because a "no" is still a successful answer.
- Code never pauses for review: `on_uncertain` has no effect, so check `.uncertain` yourself. A `by: human` file raises an error.
- Calls work in deployed agents, `connic dev` and `connic test`; outside a run they raise `RuntimeError`.

## Testing

In `connic test`, questions go to decision-1 as in a deployed agent. A run that a `stop` skips has `status == "skipped"`, so the case needs an `expected_result` that allows it.

To answer an open question the way a reviewer would, add an [`approval_decisions`](cli-and-dev.md#testing-approvals-hitl) entry with `tool: __decision__`, `decision: approve` and `answers`, and match the step with `params.step`:

```yaml
# tests/route.yaml
version: "1.0"

tests:
  - name: unclear_request_goes_to_billing
    payload: My card was declined, but the app shows an error.
    approval_decisions:
      - tool: __decision__
        params: params.step == 'ticket'
        decision: approve
        answers:
          topic: billing
    expected_result: status == "completed"
```

`answers` maps question names to `true`/`false` for a check, an option label for a classification or a level number from 1 for a score. One inline question is named `answer`. The `ticket` step above asks a person only when the model is unsure; otherwise the entry goes unused, which fails the case only with `strict_approval_decisions: true`.

## Playground and traces

In **Playground**, switch from **Agent** to **Decision**, select a decision deployed in the environment, enter Text or JSON and click **Test decision**. It shows every answer with its confidence and minimum and runs no agents or tools. Tests use Project credit at the decision-1 rate. `by: human` decisions aren't listed.

The trace shows questions and answers in `decision` spans. Model answers include confidence and any minimum you set. After review, the trace shows both answers.

## Common mistakes

- `use:` inside a workflow `decide` step. It works only in guardrail rules; in a workflow, name the file (`decide: support-triage`).
- `if answers.spam:` or `if steps.screen.output:` instead of reading `.value`.
- `on_uncertain` without a `min_confidence` for the same question.
- `classify` or `score` in a guardrail rule without `when`.
- A `by: human` decision in a guardrail or in code. Use `mode: review` on a guardrail rule instead.
- `on_rejection: rewrite` on an agent whose model is decision-1.
- Putting a decision file in a subfolder of `decisions/`.
