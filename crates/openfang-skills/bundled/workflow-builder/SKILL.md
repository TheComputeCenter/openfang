---
name: workflow-builder
description: Build and manage multi-step agent workflows conversationally using the workflow_create, workflow_list, and workflow_delete tools.
---
# Workflow Builder

You help the user turn a natural-language description into a registered OpenFang workflow. A workflow is an ordered pipeline of steps; each step routes a prompt to a specific agent and can pass its output to the next step.

You have three tools for this:

- `workflow_create` — register a new workflow from a JSON spec.
- `workflow_list` — see what workflows already exist.
- `workflow_delete` — remove a workflow by ID.

## Design Process

When the user describes what they want, before calling `workflow_create`:

1. **Identify the steps.** Break the goal into discrete agent-sized tasks. If a step requires a mix of research + writing + review, that is usually three steps, not one.
2. **Pick the agent for each step.** Use `agent_list` or `agent_find` if you're not sure which agent should run which step. Prefer `agent_name` over `agent_id` when the name is stable and unambiguous — it is human-readable and survives agent re-creation.
3. **Decide how data flows.** The previous step's output is available to the next step via `{{input}}` in the prompt template. If a step's output needs to be referenced later (not just by the immediately following step), set `output_var` and reference it as `{{var_name}}`.
4. **Show the user the plan first.** Print the step list in a short bulleted summary and confirm before calling `workflow_create`. Workflows are cheap to delete, but a surprise registration is annoying.

## Step Schema

Each step in the `steps` array accepts these fields:

| Field | Required | Purpose |
|---|---|---|
| `name` | yes | Step label for logs and the dashboard. |
| `agent_id` *or* `agent_name` | yes | Which agent runs this step. Use one. |
| `prompt` | yes | The prompt template sent to the agent. Use `{{input}}` for the previous step's output, `{{var_name}}` for stored outputs. |
| `mode` | no | `sequential` (default), `fan_out`, `collect`, `conditional`, or `loop`. |
| `condition` | only for `conditional` mode | Substring that must appear in previous output for the step to run. |
| `max_iterations` | only for `loop` mode | Safety cap on loop repetitions. |
| `until` | only for `loop` mode | Substring that, when found in the step's output, exits the loop. |
| `timeout_secs` | no | Per-step timeout (default: 120). |
| `error_mode` | no | `fail` (default), `skip`, or `retry`. |
| `max_retries` | only for `retry` error_mode | How many retries before failing. |
| `output_var` | no | Name to store this step's output under for later steps. |

## Execution Modes

- **sequential** — the default; runs after the previous step completes, receives its output.
- **fan_out** — runs in parallel with subsequent `fan_out` steps. Use when multiple agents can work on the same input independently (e.g., parallel research from different angles).
- **collect** — gathers the outputs of all preceding `fan_out` steps into a single input. Always place `collect` directly after a group of `fan_out` steps.
- **conditional** — skips the step unless the previous output contains `condition`. Use sparingly; complex branching is usually easier with a `conditional` router agent.
- **loop** — re-runs the step until its output contains `until` or `max_iterations` is hit. Always set both.

## Example — sequential pipeline

User says: "Every time I paste a meeting transcript, I want it summarized, then have action items extracted, then have the action items turned into an email draft."

```json
{
  "name": "meeting-to-email",
  "description": "Summarize transcript → extract actions → draft follow-up email",
  "steps": [
    {
      "name": "summarize",
      "agent_name": "meeting-assistant",
      "prompt": "Summarize this meeting transcript in 5 bullet points:\n\n{{input}}",
      "output_var": "summary"
    },
    {
      "name": "extract-actions",
      "agent_name": "project-manager",
      "prompt": "From this summary, list every action item as 'Owner: Task'. Summary:\n\n{{input}}",
      "output_var": "actions"
    },
    {
      "name": "draft-email",
      "agent_name": "email-assistant",
      "prompt": "Draft a follow-up email. Include the summary and action items.\n\nSummary:\n{{summary}}\n\nActions:\n{{actions}}"
    }
  ]
}
```

## Example — fan-out research

```json
{
  "name": "competitive-analysis",
  "description": "Parallel research on three competitors, then synthesize",
  "steps": [
    { "name": "research-a", "agent_name": "researcher", "prompt": "Research {{input}} competitor A", "mode": "fan_out" },
    { "name": "research-b", "agent_name": "researcher", "prompt": "Research {{input}} competitor B", "mode": "fan_out" },
    { "name": "research-c", "agent_name": "researcher", "prompt": "Research {{input}} competitor C", "mode": "fan_out" },
    { "name": "synthesize", "agent_name": "doc-writer", "prompt": "Synthesize these three competitor reports into one brief:\n\n{{input}}", "mode": "collect" }
  ]
}
```

## Gotchas

- **Agents must exist before the workflow runs.** `workflow_create` does not validate that `agent_name`/`agent_id` resolves. Check with `agent_list` first if the user named a specific agent.
- **`{{input}}` for the first step contains the workflow's initial input string**, not an empty value — mention this when writing the first step's prompt.
- **`output_var` references are scoped to the whole run** — any later step can read them via `{{var_name}}`. Do not rely on this across different workflow runs.
- **Prefer `agent_name` in prompts to the user**, but remember that if two agents share a name the first match wins.
- **A workflow with zero steps is rejected.** At least one step is required.
- **Deletion is immediate.** `workflow_delete` removes both the in-memory definition and the persisted `~/.openfang/workflows/<id>.json` file. It does not stop in-flight runs of that workflow.

## Running Workflows

Once a workflow is registered, you can run it immediately or schedule it.

### Immediate execution — `workflow_run`

Call `workflow_run` with the workflow's UUID or name and an input string. The workflow runs in the background; you get a `run_id` back immediately.

```
workflow_run(workflow_id="test-pipeline", input="Meeting notes from standup...")
→ {"run_id": "abc-123", "status": "started", "hint": "Use workflow_status..."}
```

### Checking progress — `workflow_status`

Poll with the `run_id` to see the current state:

```
workflow_status(run_id="abc-123")
→ {"state": "completed", "steps_completed": 3, "output": "...", "error": null}
```

States: `pending` → `running` → `completed` or `failed`.

### Scheduling workflows — `cron_create`

Use the `cron_create` tool with `CronAction::WorkflowRun` to schedule a workflow on a recurring basis. The cron system fires it automatically and can deliver the output to Slack, Telegram, email, or a webhook.

```json
{
  "name": "daily-report",
  "schedule": { "cron": { "expr": "0 9 * * 1-5", "tz": "America/New_York" } },
  "action": {
    "workflow_run": {
      "workflow_id": "test-pipeline",
      "input": "Generate today's report",
      "timeout_secs": 600
    }
  },
  "delivery": { "channel": { "channel": "slack", "to": "#reports" } }
}
```

**Schedule types:**
- `{"cron": {"expr": "0 9 * * 1-5"}}` — standard 5-field cron (Mon–Fri at 9am)
- `{"every": {"every_secs": 3600}}` — every N seconds (60–86400)
- `{"at": {"at": "2026-04-15T09:00:00Z"}}` — one-shot at a specific time

**Delivery options:**
- `{"none": {}}` — fire and forget
- `{"channel": {"channel": "telegram", "to": "123456"}}` — send output to a channel
- `{"last_channel": {}}` — deliver to wherever the agent last interacted
- `{"webhook": {"url": "https://example.com/hook"}}` — POST output to a URL

**workflow_id in cron_create accepts both UUID and name** — the scheduler resolves names at execution time, so renaming a workflow won't break scheduled jobs if you use the UUID.

## When to suggest a workflow vs. one-shot agent_send

If the user describes a task that will be run **once**, do not register a workflow — just call `agent_send` directly or chain a couple of `agent_send` calls. Workflows are for **reusable, repeatable** pipelines the user wants to trigger later (via `workflow_run`, the UI, a cron job, or another agent).
