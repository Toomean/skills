# Claude Code capabilities — planning catalog

Last synced 2026-12-21 against official documentation and local Claude Code 2.1.352 help.

Read this after selecting the Claude Code adapter. These are use-when prompts. Confirm current
official documentation and live access before relying on consequential semantics, permissions,
cost, or persistence.

## Orchestration and isolation

- **Agent tool** — use for bounded investigation, implementation, review, and validation under
  [C2](../SKILL.md#core-rule-c2-preserve-independent-roles-delegate-when-available). Give each
  agent an explicit tool limit, role, output, and delegation boundary.
- **Explore and Plan** — use for bounded search or planning. These [built-in types](https://code.claude.com/docs/en/sub-agents#built-in-subagents)
  start without `CLAUDE.md` and the Git status snapshot, while path rules may still load later.
  They can run Bash and MCP tools, so verify permissions before treating a task as read-only.
  They may lack resume IDs. Use a follow-up capable type when delivery may need chasing.
- **Background agents** — use for independent work when the live placement supports it.
  [Background tool limits](https://code.claude.com/docs/en/sub-agents#run-subagents-in-foreground-or-background)
  remove AskUserQuestion and can leave Agent available within the nesting limit. Restrict fan-out.
- **Agent teams** — use for directly addressable peers on genuinely parallel work only when
  [experimental teams](https://code.claude.com/docs/en/agent-teams) are already available and
  authorized.
- **[Dynamic workflows](https://code.claude.com/docs/en/workflows)** — consider for repeated work
  across many items when orchestration needs a script. Check access and bound concurrency first.
- **Worktree isolation** — use for parallel mutation after verifying the base and scope.
  [Subagent worktrees](https://code.claude.com/docs/en/worktrees#isolate-subagents-with-worktrees)
  are explicit, and the usual base can differ from session `HEAD`. Separate context is not
  separate filesystem.
- **Skill `context: fork`** — use to run an explicit skill task in a new subagent without the
  conversation history. A [conversation fork](https://code.claude.com/docs/en/sub-agents#fork-the-current-conversation)
  inherits the discussion. Check which context an independence claim actually needs.
- **Advisor** — use only for advice on a hard decision when the live pairing supports this
  [deprecated feature](https://code.claude.com/docs/en/advisor). It receives the full
  conversation and cannot independently review a frozen artifact.

## Automation and extensions

- **[Background commands](https://code.claude.com/docs/en/tools-reference#when-a-background-command-stops)** —
  use for long running checks while keeping progress visible. Check whether the command survives its
  agent and session. Verify exit status for completed work.
- **Session loops and scheduled tasks** — use for polling or recurring work only when authorized.
  [`/loop` and session tasks](https://code.claude.com/docs/en/scheduled-tasks) depend on the
  session, while cloud and desktop schedules have different lifetimes and file access.
- **Skills and plugins** — use for reusable instructions or bundled extensions. Check
  [skill invocation](https://code.claude.com/docs/en/skills) when manual triggering matters.
  `disable-model-invocation` also affects preload and scheduled triggers.
- **Hooks** — use for deterministic lifecycle checks. Verify the
  [event and decision contract](https://code.claude.com/docs/en/hooks) with a deny test and
  positive control.
- **MCP tools** — use authorized external data and actions when already exposed.

## Interaction and knowledge

- **Plan mode and AskUserQuestion** — use when a real owner choice affects work. Background agents may have different interaction tools.
- **Model and effort controls** — route roles through the [shared rule](../references/model-routing.md).
  Consult the [model guide](https://code.claude.com/docs/en/model-config) for options.
  Confirm access and resolution in the current session when required.
- **Project instructions and memory** — use [CLAUDE.md, path rules, and project memory](https://code.claude.com/docs/en/memory)
  according to their loading behavior and project authority. `MEMORY.md` loads only its first
  200 lines or 25 KB when auto memory is on. Keep required rules in standing instructions.
