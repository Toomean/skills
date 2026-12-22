# Codex capabilities — planning catalog

Last synced 2026-12-21 against official documentation and local codex-cli 0.179.0 help.

Use this menu at plan time. Check current official documentation and live availability before
relying on consequential semantics, permissions, cost, or persistence.

## Orchestration and isolation

- **[Subagents](../references/codex.md#orchestration)** — assign bounded implementation,
  investigation, review, or validation when the harness exposes the needed controls.
- **Parallel tools and worktrees** — parallelize independent reads. CLI `--worktree` creates a
  managed worktree for that session and gives no automatic per-subagent isolation. Check the
  [CLI reference](https://learn.chatgpt.com/docs/cli/reference) for current controls.
- **Plan and goal controls** — record scope, sequence, or a longer objective when the harness
  exposes them.

## Execution and automation

- **Sandbox and approvals** — select the least privilege compatible with the task. Sandbox bounds
  and approval decisions answer different questions. Auto-review judges eligible requests and
  never widens permissions. A help flag does not prove access.
- **Background execution** — run long checks when exposed, then inspect completion and exit status.
- **CLI scripted execution** — request a structured result for authorized provider-local work.
  Local 0.179.0 help exposed `codex exec` with `--output-schema`, `--output-last-message`,
  `--json`, `resume`, `fork`, and `--worktree`. Check current help before using a switch.
  Older help can omit commands.
- **Scheduled tasks** — plan authorized recurring work when the
  [active scheduling surface](https://learn.chatgpt.com/docs/automations) supports the files and
  lifetime. Desktop local tasks need the app and machine running. Web tasks cannot directly use a
  local folder.

## Extensions and knowledge

- **[Skills and plugins](../references/codex.md#invocation-and-task-input)** — load a reusable
  workflow or integration when exposed. Check automatic discovery. A skill name or explicit `$`
  mention can be needed to trigger it.
- **Hooks** — enforce deterministic lifecycle checks. [Non-managed hooks](https://learn.chatgpt.com/docs/hooks)
  require trust in their current definition and warn when new or changed. Managed hooks follow
  policy. Verify with a deny test and positive control. The adapter explains the
  [project trust boundary](../references/codex.md#project-knowledge-and-configuration).
- **MCP, apps, and connected sources** — use exposed, authorized sources for private workspace
  facts or requested actions.
- **[Model and effort controls](../references/codex.md#model-routing)** — inspect available
  choices and resolution when assigning roles.
- **[Instructions and memories](../references/codex.md#project-knowledge-and-configuration)** —
  place standing repository guidance in the project instruction layer.
