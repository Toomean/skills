# Codex adapter

Read this file only when the current provider is Codex.

## Invocation and task input

- Mention `$earned-done` and give the project path and task in ordinary prompt text.
- [Local skills](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) can
  load from `.agents/skills` along the working directory to repository root, `~/.agents/skills`, or
  `/etc/codex/skills`. Do not assume positional skill arguments.

## Orchestration

For delegated execution, use the harness's exposed selection, messaging, continuation, and
concurrency controls for authorized roles under
[C2](../SKILL.md#core-rule-c2-preserve-independent-roles-delegate-when-available) and
[W3](../SKILL.md#per-task-workflow). The
[delegate brief and independence rule](../SKILL.md#delegate-context-and-independence) applies to
each assignment. Treat the filesystem as shared unless isolation is verified. The
[subagent controls](https://learn.chatgpt.com/docs/agent-configuration/subagents) do not themselves
establish isolation.

For review, select a fresh context with conversation inheritance off when the harness exposes
that choice. Use [CodeReview step 0](../CodeReview.md#order-of-operations) to provision an
empirical reviewer and classify its evidence mode.

Frame defensive reviews as hardening questions. A refusal or classifier rejection leaves the
review incomplete. Treat it as a tool failure and use [T5](../SKILL.md#reasoning-traps) when its
cause is ambiguous.

## Model routing

Apply the [shared routing rule](model-routing.md). Check the
[model guide](https://learn.chatgpt.com/docs/models) when selection or resolution matters. If the
harness exposes `/status`, capture observable usage before an expensive plan and refresh it before
each expensive wave. Treat hidden usage as unknown and honor the planned cap under the
[shared capacity rule](model-routing.md#3-how-do-we-protect-capacity-and-independence).

## Capabilities to consider at plan time

Scan the [Codex capability catalog](../capabilities/codex.md) for useful controls and their
availability checks.

## Project knowledge and configuration

Keep standing repository guidance in `AGENTS.md` or checked-in documentation.
[Local memories](https://learn.chatgpt.com/docs/customization/memories) are optional recall and
may update after a chat has been idle. They must not be the only copy of required rules. Respect
the active [configuration layers](https://learn.chatgpt.com/docs/config-file/config-basic) and
trust boundary before relying on project settings or hooks. Use a user profile only when
authorized. Project `.codex/` settings and hooks require a trusted project layer. This protocol
requires neither a profile nor local configuration.
