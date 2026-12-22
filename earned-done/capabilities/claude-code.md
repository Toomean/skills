# Claude Code capabilities — planning catalog

Last synced 2026-12-21 against official documentation and local Claude Code 2.1.352 help.

Use this menu at plan time. Check current official documentation and live availability before
relying on consequential semantics, permissions, cost, or persistence.

## Orchestration and isolation

- **[Agent tool](../references/claude-code.md#agent-choice-and-review-context)** — assign bounded
  investigation, implementation, review, or validation when the available type can deliver.
- **[Explore and Plan](../references/claude-code.md#agent-choice-and-review-context)** — choose
  bounded search or planning after checking tool permissions and follow-up needs.
- **[Background agents](../references/claude-code.md#delivery-and-background-work)** — schedule
  independent work after checking placement, nesting, and delivery channels.
- **Agent teams** — coordinate directly addressable peers on genuinely parallel work when
  [experimental teams](https://code.claude.com/docs/en/agent-teams) are available and authorized.
- **[Dynamic workflows](https://code.claude.com/docs/en/workflows)** — script repeated work across
  many items when the capability exists. Bound concurrency.
- **[Worktree isolation](../references/claude-code.md#editing-isolation)** — budget setup and
  diff integration for editing delegates.
- **[Skill `context: fork`](../references/claude-code.md#agent-choice-and-review-context)** —
  run a self-contained task such as a repository inventory from explicit inputs.
- **Advisor** — seek advice on a hard decision when the live pairing supports this
  [deprecated feature](https://code.claude.com/docs/en/advisor). It receives the full
  conversation and cannot independently review a frozen artifact.

## Automation and extensions

- **[Background commands](https://code.claude.com/docs/en/tools-reference#when-a-background-command-stops)** —
  run long checks while progress stays visible. Check whether a command survives its agent and session.
  Verify exit status for completed work.
- **Session loops and scheduled tasks** — plan authorized polling or recurring work.
  [`/loop` and session tasks](https://code.claude.com/docs/en/scheduled-tasks) depend on the
  session. Cloud and desktop schedules have different lifetimes and file access.
- **Skills and plugins** — load reusable instructions or bundled extensions. Check
  [skill invocation](https://code.claude.com/docs/en/skills) when manual triggering matters.
  `disable-model-invocation` also affects preload and scheduled triggers.
- **[Hooks](../references/claude-code.md#project-knowledge-and-configuration)** — enforce a
  deterministic lifecycle decision after checking its event and controls.
- **MCP tools** — use exposed, authorized external data and actions.

## Interaction and knowledge

- **Plan mode** — present a proposed sequence for review before executing consequential work.
- **[AskUserQuestion](../references/claude-code.md#delivery-and-background-work)** — resolve
  a genuine owner choice during an interactive session.
- **[Model and effort controls](../references/claude-code.md#model-routing)** — check available
  choices and resolution before assigning roles.
- **[Project instructions and memory](../references/claude-code.md#project-knowledge-and-configuration)** —
  check loading behavior and authority before relying on project context.
  `MEMORY.md` loads only its first 200 lines or 25 KB when auto memory is on.
