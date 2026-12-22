# Review legibility

> "Could a reader without the author's context understand why this change exists and verify it?"

[ReviewTaste](ReviewTaste.md) asks whether code should exist and whether it can be simpler.
This file lists defects that leave a correct change hard to understand or check for someone who was
not in the author's session. A change can pass every test and still be unreviewable when its
rationale stays in the author's context.

## How to use these items

- **Prompts, not gates.** Look through the items; do not fill them in as a form or produce a
  per-item verdict table. Report a finding only when a defect below is present, with evidence: a
  quote with file:line, or a command and its output. Apart from the search note below, silence on
  an item means "no finding", not "pass".
- **Threshold.** Comprehension items (L1, L3, L4, L5, L10) are findings only if the defect would make
  a cold reader misunderstand the change or be unable to verify it. Evidence and rule items (L2, L6,
  L7, L8, L9) are findings only when the unreachable source, conflicting record, undone agreement,
  missing caller, or violated rule is shown. A stylistic imperfection is at most a nit, and only
  when it is worth the owner's time.
- **Show the search.** Apply [T6](SKILL.md#reasoning-traps) to an absence claim ("no caller"). L7
  and L8 rest on a search: for each that applies to the change, say in one line what was searched
  (which earlier changes, which branches), finding or not, or that it was not searched. For the
  other items silence is enough.
- **Blocking.** A finding from these items is ranked and reported like any other review finding
  and blocks only on its own merits. An item that is not triggered or not examined never blocks.
- **Scope.** "Description" means the text that presents the change to its reviewer: the
  pull-request description, or the commit message when there is none. When a change is reviewed
  before either exists, skip L1 and L10; L2 still covers links in code, comments and docs.

## Items

| # | Item | Defect to look for |
|---|------|--------------------|
| L1 | Rationale in the description | The description lists what changed but not the problem or why this approach was chosen; a list of new APIs stands in for a WHY. A WHY often names the alternatives and why this approach beat them, what supports the choice (numbers with the method behind them), and why this is a separate change; these are examples, not required parts. A missing part is a finding only when its absence leaves a reader unable to tell why the approach was chosen or to check a claim the description makes, such as a non-obvious choice with no alternatives named, or a speed-up claimed without numbers or method. |
| L2 | Reachable rationale | Rationale links point to ignored local notes, chat, or a future change instead of the repository, a decision record, or an existing change. |
| L3 | New concepts | A new entity or non-obvious representation choice cannot be understood from code, comments, and docs without the author's context, even though the code is correct. |
| L4 | Comments | A comment uses jargon or notes-to-self that only the author understands, or is false for the current code (for example, it names a variable this change deleted); an unexplained new concept is L3, not also L4. For the rest of comment quality, apply [Comment quality](ReviewTaste.md#comment-quality). |
| L5 | Doc entries | A doc entry lists what but not why. |
| L6 | Recorded decisions | The change, its comments, or its docs conflict with a currently applicable decision record, module docs, or recorded deferral. |
| L7 | Earlier agreements | The change breaks a still-applicable agreement accepted during review of a previous change to the same files or pattern. In a pull-request review, check those earlier changes and decision records during the [step 3 evidence census](CodeReview.md#order-of-operations). Leave the current change's threads unread until step 10. |
| L8 | Callers | Apply the [Existence Layer](ReviewTaste.md#1-existence-layer) when a new public entry point has no caller in the existing system, this change, or an open change. Include dynamic and external consumers. A plan for future use alone is insufficient. Report gaps in the search as limits. |
| L9 | Target rules | The diff itself violates a rule enforced on the merge target (linter, size limit, architecture rule). Generic rebase or CI advice is not a finding; see [CodeReview step 10](CodeReview.md#order-of-operations). |
| L10 | Stale description | The title or description carries outdated wording or a wrong claim about the mechanism. |

Not a finding:

```text
The description has no benchmark numbers, but no claim depends on them.      → not a finding (L1)
The description names no alternatives, but the choice is obvious from the diff. → not a finding (L1)
A comment uses a domain term that the codebase already defines.               → not a finding (L4)
A new public method's only consumer is an open change linked from the change. → not a finding (L8)
```

Labels L1–L10 name the items in discussion and may tag a finding; they are not protocol rule IDs,
and apart from the search line a report never walks through them one by one.
