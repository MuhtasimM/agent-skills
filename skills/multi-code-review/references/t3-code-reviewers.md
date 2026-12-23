# Running reviewers through T3 Code

Read this when the review runs inside T3 Code. It covers checking which subscriptions are available, launching reviewers on pinned models, and waiting for them.

## Check subscriptions

Call `orchestrator_capabilities` once. Its `providers` list is the source of truth for subscriptions. A provider entry counts as usable when `canRunChildTask` is `true` and its `constraints` list is empty or does not mark it disabled.

| Subscription | Usable when a provider has | Reviewer target |
| --- | --- | --- |
| Claude | `driverKind: "claudeAgent"` and model `claude-opus-5-5` | `model: "claude-opus-5-5"`, `options: {effort: "high"}` |
| Codex | `driverKind: "codex"` and model `gpt-6.3-astra` | `model: "gpt-6.3-astra"`, `options: {reasoningEffort: "high", serviceTier: "default"}` |

The model list in each entry is short. If the model is not listed and `omittedModels` is above zero, call `orchestrator_capabilities` with `search` set to the model id before you decide the model is unavailable.

Only the `codex` driver counts as the Codex subscription. Another provider can list a GPT model under a different id (for example `openai/gpt-6.3-astra` on `pi`), but that provider bills a different account, so do not use it as a substitute.

Several Claude instances can qualify (for example `claudeAgent`, `claudeAgent_claude_2`). Use `inheritedProviderInstanceId` when it is one of them. Otherwise use the first qualifying instance in the list. Put the chosen id in `target.providerInstanceId`.

Select one instance per qualifying subscription. Run every reviewer that [SKILL.md](../SKILL.md) assigns on each selected model. If neither qualifies, report the gap. Use native reviewers only if the runtime permits that fallback.

## Launch reviewers

Start every reviewer with `delegate_task`, including reviewers on your own provider, so each one runs on the pinned model and effort:

- `task`: the full reviewer brief
- `title`: `<reviewer>-reviewer (<model>)`, for example `design-reviewer (gpt-6.3-astra)`
- `role`: `"review"`
- `mode`: `"async"`
- `isolation`: `"shared"`, so the reviewer reads the same checkout as you
- `target`: `providerInstanceId`, `model`, and `options` from the table above

Leave `runtimeMode` and `interactionMode` unset. Launch all reviewers in one message so they run in parallel.

Each child starts without parent history. Send the self-contained brief specified in [SKILL.md](../SKILL.md). Keep each `taskId`.

## Wait and collect

Each `delegate_task` result carries a `next` field. Follow it to wait for completion, and leave `task_status` loops, `sleep`, and Monitor out of it. Collect every reviewer's final report before synthesis.

When a launch is rejected or a reviewer fails (quota, auth, timeout), report the failed reviewer and model under Verification. Relaunch the reviewer once on the same target. If it fails again, leave that assignment unreviewed rather than moving it to another provider. When the other model covered the same sections, synthesis can still proceed.
