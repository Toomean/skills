# Codex adapter

Read this file only when the current provider is Codex.

## Invocation and task input

- Mention `$earned-done` and give the project path and task in ordinary prompt text.
- [Local skills](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) can
  load from `.agents/skills` along the working directory to repository root, `~/.agents/skills`, or
  `/etc/codex/skills`. Do not assume positional skill arguments.

## Orchestration

- Use subagents for authorized roles under
  [C2](../SKILL.md#core-rule-c2-preserve-independent-roles-delegate-when-available) and
  [W3](../SKILL.md#per-task-workflow). Give independent reviewers a fresh context and the frozen
  artifact.
- Use only the selection, messaging, continuation, and concurrency controls the current harness
  exposes. Assume [subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) share
  the filesystem until isolation is verified. Keep shared-tree mutations sequential and use a
  validated disposable worktree for parallel mutation.
- An empirical reviewer needs [CodeReview step 0](../CodeReview.md#order-of-operations)'s disposable
  copy and evidence gate. A read-only reviewer returns candidates for a capable verifier when
  execution is required.
- Reviewers are read-only by default. After any write- or exec-capable delegate returns, inspect the
  live tree and Git state as
  [C2](../SKILL.md#core-rule-c2-preserve-independent-roles-delegate-when-available) requires before
  accepting its work.
- If delegation is unavailable or prohibited, apply
  [C2](../SKILL.md#core-rule-c2-preserve-independent-roles-delegate-when-available)'s degraded route
  with separate review and verification passes.
- Frame defensive reviews as hardening questions. A refusal or classifier rejection is a tool
  failure, not a clean review. Use [T5](../SKILL.md#reasoning-traps) to classify ambiguous failures.

## Model routing

Apply the [shared routing rule](model-routing.md). Check the [model
guide](https://learn.chatgpt.com/docs/models) when selection or resolution matters.

If the harness exposes `/status`, capture observable usage before an expensive plan and refresh
it before each expensive wave. Treat hidden usage as unknown and honor the planned cap.
Coordinate heavy work and preserve a checkpoint before each expensive wave under the
[shared capacity rule](model-routing.md#3-how-do-we-protect-capacity-and-independence).

## Capabilities to consider at plan time

Read the [Codex capability catalog](../capabilities/codex.md) for use-when prompts.

## Project knowledge and configuration

- Keep standing repository guidance in `AGENTS.md` or checked-in documentation. [Local
  memories](https://learn.chatgpt.com/docs/customization/memories) are optional recall and must not
  be the only copy of required rules.
- Respect the active [configuration layers](https://learn.chatgpt.com/docs/config-file/config-basic)
  and trust boundary before relying on project settings or hooks.
- User profiles are optional and selected only when authorized. Project `.codex/` settings and hooks
  require a trusted project layer. Do not make a profile or local configuration a prerequisite for
  this protocol.
