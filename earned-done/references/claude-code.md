# Claude Code adapter

Read this file only when the current provider is Claude Code.

## Invocation and task input

- Invoke as `/earned-done <project-path> <task…>` when the skill is installed under that name.
- Treat supplied `$ARGUMENTS` as task input. If none are supplied, use the user's next message for
  the path and task.

## Orchestration

### Agent choice and review context

Use the Agent tool for authorized roles under
[C2](../SKILL.md#core-rule-c2-preserve-independent-roles-delegate-when-available) and
[W3](../SKILL.md#per-task-workflow). Follow the
[delegate brief and independence rule](../SKILL.md#delegate-context-and-independence) for each
assignment. Select the simplest Agent type that can finish and deliver the role. Set its tools,
permissions, delegation authority, and expected output in the brief.
Use [CodeReview step 0](../CodeReview.md#order-of-operations) for an empirical reviewer's copy
and evidence gate.

Built-in [Explore and Plan](https://code.claude.com/docs/en/sub-agents#built-in-subagents) suit
bounded research after checking their tools and startup context. They start without `CLAUDE.md`
and the Git status snapshot. Path rules can load when matching files are used. Explore and Plan
can run Bash and MCP tools, so their type names do not enforce read-only behavior. They may finish
without a resume ID. Use a general-purpose or custom agent when follow-up may be needed, and
[resume by ID](https://code.claude.com/docs/en/sub-agents#resume-subagents) when available.

A skill with `context: fork` starts with its own prompt and no main dialogue. A
[conversation fork](https://code.claude.com/docs/en/sub-agents#fork-the-current-conversation)
inherits the parent conversation and its tool pool. Verify context before independent review.

### Editing isolation

For every delegate that edits files, choose C2's isolated option and enable explicit
[worktree isolation](https://code.claude.com/docs/en/worktrees#isolate-subagents-with-worktrees).
Before launch, verify the selected worktree base starts from the intended commit. The usual base
is the remote default branch. Setting `worktree.baseRef` to `"head"` chooses local `HEAD`, which
is also the fallback when the remote default cannot be resolved.

Before editing, have the delegate compare its actual starting `HEAD` with the expected base and
stop and report any mismatch. Arrange transfer and verification of any required uncommitted
inputs before editing. At integration, recheck the base and diffstat under C2.

### Delivery and background work

Check placement and tools before depending on background execution.
Regular [background agents](https://code.claude.com/docs/en/sub-agents#run-subagents-in-foreground-or-background)
lack AskUserQuestion and may retain Agent until the nesting limit.

- **Orchestrator** — Bound nesting and fan-out in the brief. Include only relevant precautions. Set
  a final report length limit. When supported and needed, ask the delegate to send labelled
  `SendMessage` parts before its final message. Inspect delivery for cuts. Do not rely on
  completion notices to wake idle delegates.
- **Delegate** — Wait for finite background dependencies and verify readiness for a persistent
  service. Deliver the required findings and evidence to the orchestrator. Mark any omitted parts.

Long reports can arrive truncated, and file writes may be unavailable. Treat partial delivery as
incomplete. If a delegate is idle without a delivered report, request delivery once through a
supported message or resume channel before replacing its lane. An empty mailbox is not a review
result.

## Model routing

Apply the [shared routing rule](model-routing.md). Check
[model configuration](https://code.claude.com/docs/en/model-config) when selection or resolution
matters.

## Capabilities to consider at plan time

Scan the [Claude capability catalog](../capabilities/claude-code.md) for useful controls and their
availability checks.

## Project knowledge and configuration

Keep required project instructions in `CLAUDE.md` or `.claude/rules/`. Project memory can
supplement those standing instructions when authorized. See
[memory and instruction loading](https://code.claude.com/docs/en/memory).
Hook configuration belongs in `.claude/settings*.json`. Verify enforcement with the
[hook contract](https://code.claude.com/docs/en/hooks), a deny test, and a positive control.
