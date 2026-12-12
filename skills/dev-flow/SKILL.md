---
name: dev-flow
description: "Implement a requested code change that needs a design decision, a coordinated migration or repeated tuning to a target. For planning, explanation, diagnosis or review alone, use only on explicit invocation."
---

# Dev Flow

An explicit `$dev-flow` request can start at any row below. A skill name inside a draft being edited belongs to the draft. For automatic selection, first identify what the user wants delivered. A migration plan or an optimization review stays with planning or review. Start this workflow when the user asks to carry out the change and a design choice, a coordinated migration or sustained tuning determines the next step. A straightforward fix stays with `$steady-coding` when installed.

When a local fix reveals such a dependency, carry its reproduction, decisions and verified checks forward. Start with the first unresolved step. On resume, use the [handoff](#handoff-and-resume). Read the playbook or installed specialist for the requested result. On a mixed request, combine the relevant parts.

| Requested result | Method |
|---|---|
| Understand an existing feature, design choice or UI | [Explain](playbooks/explain.md), using `$explain` when installed |
| Correct a local behavior or diagnose a fault | [Fix or diagnose](playbooks/fix.md). A known small correction goes straight to the edit and check. |
| Simplify or reorganize code while preserving behavior | [Refactor with the same behavior](playbooks/deliver.md#refactor-with-the-same-behavior) |
| Run an experiment to decide between designs | [Settle a design choice](playbooks/deliver.md#settle-a-design-choice) |
| Deliver a feature, migration or cross-module change | [Deliver](playbooks/deliver.md). Start at the first unresolved decision. |
| Create or update a manual, API reference or other maintained page | Only the [document maintenance steps](playbooks/deliver.md#maintain-a-document) |
| Improve a measurable property, such as latency, memory or database reads | [Optimize](playbooks/optimize.md). For a combined refactor and optimization, also check behavioral equivalence. |

Within an active workflow, if the user asks only for requirements, a specification, an architecture choice, a plan or acceptance checks, read the relevant part of the installed `$agent-plan` and stop at that artifact. For review alone, use `$agent-review` and stop with findings. If a multi-reviewer pass is authorized, use `$team-orchestration` to assign its risk questions on the same candidate. The [delivery playbook](playbooks/deliver.md) covers local planning and review when this skill is installed alone. If the user required an unavailable specialist, identify it and continue the independent work.

## Choose who does the work

Use one agent by default. Before starting or delegating, check who already owns the outcome, what is running and which results still apply. Continue an active assignment with its owner. Keep diagnosis, implementation, self-tests and related repairs together unless a specific unanswered question needs separate expertise.

For authorized parallel work, use the installed `$team-orchestration` to assign distinct deliverables, compare requested alternatives or divide a review by risk. Pass the goal, active owners, dependencies, existing evidence and stopping point. Discussion ends with proposed assignments. Without the team skill or a required dispatch tool, keep feasible work local and identify any requested team activity still pending.

When independent review is required, hand over one self-tested, fixed version of the component with its open questions. Combine related fixes before returning it for targeted review. Keep intermediate iterations with the implementer unless a blocker or agreed checkpoint needs an earlier decision. The lead uses the findings for acceptance and owns any remaining product decision.

## Handoff and resume

Keep a small task in chat. When a durable handoff is requested or needed, update the affected parts of the project's existing record. Preserve decisions, owner assignments and evidence that still hold. If there is no such record, use one `docs/dev-flow/<slug>.md` in the project's language. Use the same flow IDs across the requirement, plan, checks and findings when several outcomes could otherwise be confused.

Record the accepted outcome, actual consumer, candidate version, environment, evidence obtained and who owns the next action. Identify the integrator when work is delegated. For an outstanding check, name one operator and link the [verified procedure](playbooks/deliver.md#hand-off-a-repeatable-check). A newly designed check stays pending until run.

On resume, keep valid results tied to the version tested. Repeat only what a relevant change, a gap or contradiction, a required independent verification or a user request calls for. A new session or status message alone leaves prior results intact. If the next candidate is unknown, keep that check pending and continue independent work. See the [handoff examples](references/worked-handoffs.md).

At a requested pause or shift change, record any still-running job, its owner, handle and last observed status. Give the evidence for any rejected approach and the first concrete action on resume. The next owner checks live status before continuing or relaunching the work.
