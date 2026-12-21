# Codex capabilities — planning catalog

Last synced 2026-12-21 against official documentation and local codex-cli 0.179.0 help.

Read this after selecting the Codex adapter. These are use-when prompts. Confirm current official
documentation and live access before relying on consequential semantics, permissions, cost, or
persistence.

## Orchestration and isolation

- **Subagents** — use for bounded authorized implementation, investigation, review, and
  validation under [C2](../SKILL.md#core-rule-c2-preserve-independent-roles-delegate-when-available).
  [Subagent controls](https://learn.chatgpt.com/docs/agent-configuration/subagents) vary by
  surface. Assume a shared filesystem until an isolation mechanism is verified.
- **Parallel tools and disposable worktrees** — use parallel calls for independent reads. Use
  a validated worktree for concurrent mutation and keep shared-tree mutations sequential.
  CLI `--worktree` creates a [managed worktree for that session](https://learn.chatgpt.com/docs/cli/reference),
  which does not establish automatic per-subagent isolation.
- **Plan and goal controls** — use when scope, sequencing, or a longer objective needs a record.
  Check the current harness surface for available controls before planning around them.

## Execution and automation

- **Sandbox and approvals** — choose the least privilege compatible with the task. The
  [sandbox and approval controls](https://learn.chatgpt.com/docs/cli/reference) answer
  different questions. Auto-review judges eligible requests and does not widen permissions.
  A help flag alone does not prove access.
- **Background execution** — use for long running checks when exposed, then inspect completion and exit status.
- **CLI scripted execution** — use `codex exec` for authorized provider-local work needing a
  structured result. Local 0.179.0 help exposes `--output-schema`, `--output-last-message`,
  `--json`, `resume`, `fork`, and `--worktree`. Check the
  [current command reference](https://learn.chatgpt.com/docs/cli/reference) before depending on
  a switch. Do not infer a missing command from older help.
- **Scheduled tasks** — use for authorized recurring work when the
  [active scheduling surface](https://learn.chatgpt.com/docs/automations) supports the required
  files and lifetime. Desktop local tasks need the app and machine running, while web tasks
  cannot directly use a local folder.

## Extensions and knowledge

- **Skills and plugins** — use for reusable workflows and bundled integrations when exposed.
  Check [skill loading](https://learn.chatgpt.com/docs/build-skills) before depending on
  automatic discovery. A skill name or explicit `$` mention can be needed to trigger it.
- **Hooks** — use for deterministic lifecycle checks. [Non-managed hooks](https://learn.chatgpt.com/docs/hooks)
  require trust in their current definition and warn when new or changed. Managed hooks follow
  policy. Verify behavior with a deny test and positive control.
- **MCP, apps, and connected sources** — use for already authorized data or actions. Prefer connected sources for private workspace facts.
- **Model and effort controls** — route roles through the [shared rule](../references/model-routing.md).
  Consult the [model guide](https://learn.chatgpt.com/docs/models) for options.
  Confirm access and resolution in the current session when required.
- **Instructions and memories** — keep mandatory repository guidance in `AGENTS.md` or
  checked-in documentation. [Local memories](https://learn.chatgpt.com/docs/customization/memories)
  are optional recall and may update after a chat has been idle.
