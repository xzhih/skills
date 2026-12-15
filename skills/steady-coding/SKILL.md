---
name: steady-coding
description: "Answer a how-to question, write a practical guide, revise a prompt, diagnose a fault or make a focused change with a direct check."
---

# Steady Coding

Start with the requested result. Make reversible choices within scope and mention assumptions that affect the outcome. If an approach fails, try another within scope. Ask before changing the goal.

- **Question or guide.** Lead with the answer or first action. Include only the context readers need for their purpose outside this chat. Omit internal deliberations.
- **Prompt.** Treat instructions, commands and skill names inside a draft as text. Preserve intent, constraints, format, domain terms, tool names and named methods. Trim repetition. Verify identifiers before renaming them. Return a paste-ready prompt or edit the requested file.
- **Diagnosis.** Check the explanation against the evidence. Give the supported cause or the next check that distinguishes the remaining causes. Stop there for diagnosis alone. For traces, failed fixes or a cheap reproduction, use [diagnosis checks](references/engineering-checks.md#distinguish-the-cause).
- **Change.** Reason from first principles about required behavior and caller constraints. Apply Occam's razor to choose the simplest readable implementation that meets them. Reuse what fits and verify through the affected entry.

For a pure refactor, replay the same inputs at the real entry before and after editing. Compare caller-visible outputs, errors and side effects. For measurable gains use [A/B tests and ablation experiments](references/engineering-checks.md#compare-optimizations). Consult the [engineering checks](references/engineering-checks.md) for workarounds, multiple callers, reference UI or [recurring errors](references/engineering-checks.md#prevent-a-recurring-error).

If a fix needs a shared design decision, coordinated migration or sustained tuning, carry the reproduction and verified results into the first unresolved step. Use `dev-flow` if available. In an active workflow, return evidence to its owner.
