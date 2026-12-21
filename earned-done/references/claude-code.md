# Claude Code adapter

Read this file only when the current provider is Claude Code.

## Invocation and task input

- Invoke as `/earned-done <project-path> <task…>` when the skill is installed under that name.
- Treat supplied `$ARGUMENTS` as task input. If none are supplied, use the user's next message for
  the path and task.

## Orchestration

- Use the Agent tool for authorized roles under
  [C2](../SKILL.md#core-rule-c2-preserve-independent-roles-delegate-when-available) and
  [W3](../SKILL.md#per-task-workflow). Give independent reviewers a fresh context and the frozen
  artifact.
- Use built-in Explore or Plan for bounded research when their [tools and startup
  context](https://code.claude.com/docs/en/sub-agents#built-in-subagents) fit. They start without
  `CLAUDE.md` and the Git status snapshot. Path rules can still load when matching files are used.
  Their type names alone do not enforce read-only behavior because they can run tools. Restrict
  tools and permissions where needed.
- Explore and Plan may finish without a resume ID. Use general-purpose or a custom agent when a
  follow-up may be needed. [Resume by
  ID](https://code.claude.com/docs/en/sub-agents#resume-subagents) when the channel is available.
- Use explicit [worktree
  isolation](https://code.claude.com/docs/en/worktrees#isolate-subagents-with-worktrees) before any
  delegate mutates files. The usual base is the remote default branch, while `worktree.baseRef` can
  select local `HEAD` and some cases fall back. Verify the actual base and diff before relying on
  it.
- Check the current placement and tool set before depending on background execution. [Background
  agents](https://code.claude.com/docs/en/sub-agents#run-subagents-in-foreground-or-background) lack
  AskUserQuestion and may retain Agent until the nesting limit.
  Bound nesting and fan-out in the brief.
- Require each delegate to return its final report to the orchestrator.
- **Include the relevant precautions in each delegate brief.**
  - Set a length limit for the final report. Long reports can arrive truncated, and file writes may
    be unavailable. If needed and available, use `SendMessage` for labelled parts before the final
    message. Identify any cuts. Treat delivery as incomplete until all required findings and
    evidence arrive.
  - Wait for finite background work the result depends on. For a persistent service, check
    readiness. Do not rely on a completion notice to wake an idle delegate.
- If a delegate is idle without a delivered report, request delivery once through a supported
  message or resume channel before replacing its lane. An empty mailbox is not a review result.
- Set delegation authority explicitly in each brief. Apply the finite role and delivery rules in
  [C2](../SKILL.md#core-rule-c2-preserve-independent-roles-delegate-when-available).
- Choose the simplest available Agent type that can finish and deliver the assigned role.
  A named lens sets search emphasis and does not limit material findings. A separate agent
  context supports independent judgment. A skill with `context: fork` gets the skill task
  without the main dialogue, while a [conversation
  fork](https://code.claude.com/docs/en/sub-agents#fork-the-current-conversation)
  inherits it. Confirm the context before using either for review.
- Use AskUserQuestion for a genuine owner decision.

## Model routing

Apply the [shared routing rule](model-routing.md). Check [model
configuration](https://code.claude.com/docs/en/model-config) when selection or resolution matters.

## Capabilities to consider at plan time

Read the [Claude capability catalog](../capabilities/claude-code.md) for use-when prompts.

## Project knowledge and configuration

- Keep standing project instructions in `CLAUDE.md` or `.claude/rules/` and use project memory only
  when authorized. See [memory and instruction loading](https://code.claude.com/docs/en/memory).
- Hook configuration belongs in `.claude/settings*.json`. Verify enforcement with the [hook
  contract](https://code.claude.com/docs/en/hooks) and a positive control.
