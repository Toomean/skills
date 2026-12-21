# Outcome-first model routing

## 1. What are we optimizing for?

Use this at [W1](../SKILL.md#per-task-workflow) when substantive work can use multiple models,
agents, expensive waves, or a shared provider pool. Choose each role by task fit, then select
a model and effort from the controls already exposed and authorized in the current provider.

User and project preferences are optional within those choices. If no model or effort control is
exposed and no choice is pinned, use the provider default. If an optional preference is
unavailable, use an authorized single-provider fallback under [C2](../SKILL.md#core-rule-c2-preserve-independent-roles-delegate-when-available)
and report the changed lens and cost, or that cost is unknown. Respect explicit requirements.

Distinguish an alias or requested setting from the resolved model ID and actual effort. Record
UNKNOWN when resolution is hidden. A different or unknown resolution does not satisfy a required
or pinned choice, especially in a study. Report the unsatisfied constraint instead of silently
substituting. A model guide describes options. It cannot confirm live access. Do not probe a
provider beyond exposed authorized controls or infer price from a name or tier.

Optimize in this order:

1. Prefer the route most likely to finish with required quality, independence, security, and
   evidence. Treat these as gates and reserve capacity to meet them.
2. Among credible routes, minimize expected total cost to acceptance.
3. Use wall time as the last tie-breaker unless the owner sets a deadline.

Count failed starts, repeated orientation, fixes, review, and controller cleanup. Keep separate
provider-native usage ledgers; do not add token counts as though tokens, caches, quotas, or prices
were interchangeable. Set one task-level cap on expensive waves. If usage is hidden, honor the cap
without guessing.

## 2. Who should do the work?

The open-session agent remains the sole accountable controller. Delegates and advisors do not take
over synthesis, fan-out, or completion authority, and routing does not create a second controller.
If another entry model would fit better, record it for the next slice.

First plan a complete route within the selected provider. [C2](../SKILL.md#core-rule-c2-preserve-independent-roles-delegate-when-available)
and [W3](../SKILL.md#per-task-workflow) define roles, reviewer count, risk lenses, independence,
authorization, and fallback. Follow their limits on optional different-family reviewers and
adding contexts; a role label alone is not a reason to add one.

Before routing, the controller checks:

- Task shape: bounded, mechanical/high-volume, runtime, architecture, or high-risk
  security/concurrency/measurement.
- Specification: exact acceptance gate or unresolved product/architecture ambiguity.
- Evidence: frozen diff, runtime claim, affected test selector, and review evidence mode.
- Resources: exposed and authorized models and effort settings, provider pool, completion
  reserve, and durable checkpoint.
- Previous outcome: delivered, product/test failure, model-quality failure, or infrastructure.

Give exact, bounded work to an efficient implementer. Send ambiguity and architecture to
stronger reasoning or advice before writing more code. Give frozen-diff review to a fresh,
independent context with enough capability for the risk. Reserve an empirical slot for runtime
and high-risk claims. Use efficient models for mechanical volume with explicit scope and
content-preservation gates. Cap each author at one implementation pass and one bounded quality
repair pass. A capacity, authorization, tool, or infrastructure failure does not consume that
repair pass. Cost pressure cannot close an open behavior question.

## 3. How do we protect capacity and independence?

Run at most one heavy context at a time in each genuinely shared provider pool. While a delegate
is in a heavy run, the controller handles lightweight coordination and checkpointing. Before
each expensive wave, refresh observable usage and write a durable, user-authorized checkpoint
linking raw evidence, not just conclusions.

Follow [Delegate context and independence](../SKILL.md#delegate-context-and-independence) for
shared context requirements. Give implementers exact acceptance criteria and test gates; reviewers
the frozen diff, contracts, and independent evidence entry points; advisors the decisions and
unresolved tensions. Resume only when retained orientation is cheaper and independence is
preserved.

## 4. What follows from each wave?

After each wave, classify the outcome before routing more work:

- `CAPACITY/AUTH/TOOL/INFRA` — preserve partial work and repair or change the execution route;
  do not spend the model-quality fix pass.
- `SPEC_AMBIGUITY` — stop implementation and split or deliberate. Ask the owner only if sources
  do not settle the decision.
- `QUALITY_FAILURE` — allow one bounded fix, then split the task or promote to a stronger route;
  do not retry on the same route.
- `PRODUCT/TEST_FAILURE` — use observed evidence for a bounded fix, then re-review.
- `DELIVERED` — continue to reserved independent review, empirical checks, and closure.

Use the controller's pre-route check directly. Add a cheap classifier only if consequential
routing ambiguity remains and the task is large enough to repay the added context cost. It may
suggest a routing note; the controller decides.

## 5. What do we record throughout the task?

For substantive tasks, record task class, controller, role→model/effort, actual resolution when
it matters, empirical mode, expensive-wave cap, completion reserve, fallback, and named
degradation. One sentence suffices for a tiny task, but [C1](../SKILL.md#core-rule-c1-empirical-verification-before-claim),
[C2](../SKILL.md#core-rule-c2-preserve-independent-roles-delegate-when-available), and mandatory
risk gates still apply.

For material multi-model comparisons only, record model or family, primary emphasis, findings
within and beyond it, validated overlap and unique findings, completed waves, and accepted
outcome. Reviewers may report any material defect; emphases guide search, not limit it. Do not ask
for novelty praise.

Revise owner mappings using representative completed tasks. Unique findings show added coverage,
not that model family caused it; context, prompt, tools, and sampling remain confounders.
