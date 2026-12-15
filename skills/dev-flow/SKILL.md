---
name: dev-flow
description: "Implement a requested code change that needs a design decision, a coordinated migration or repeated tuning to a target. For planning, explanation, diagnosis or review alone, use only on explicit invocation."
---

# Dev Flow

An explicit `dev-flow` request can start at any row. Treat names quoted in a draft as text. For automatic selection, distinguish implementation from a migration plan or optimization review. Keep direct local fixes with `steady-coding` when available.

Start at the first unresolved step, carrying forward any reproduction, decisions and verified checks. On resume use the [handoff](#handoff-and-resume). For mixed requests, combine only the relevant playbook sections. Specialist names refer to optional skills. When installed, use the host's invocation method or read the relevant `SKILL.md` directly. The bundled playbooks also work alone.

| Requested result | Method |
|---|---|
| Understand an existing feature, design choice or UI | [Explain](playbooks/explain.md), using `explain` when installed |
| Correct a local behavior or diagnose a fault | [Fix or diagnose](playbooks/fix.md). A known small correction goes straight to the edit and check. |
| Simplify or reorganize code while preserving behavior | [Refactor with the same behavior](playbooks/deliver.md#refactor-with-the-same-behavior) |
| Run an experiment to decide between designs | [Settle a design choice](playbooks/deliver.md#settle-a-design-choice) |
| Deliver a feature, migration or cross-module change | [Deliver](playbooks/deliver.md). Start at the first unresolved decision. |
| Create or update a manual, API reference or other maintained page | Only the [document maintenance steps](playbooks/deliver.md#maintain-a-document) |
| Improve a measurable property, such as latency, memory or database reads | [Optimize](playbooks/optimize.md). For a combined refactor and optimization, also check behavioral equivalence. |

For requirements, a spec, an architecture decision, an implementation plan or acceptance checks alone, use `agent-plan` or the [delivery playbook](playbooks/deliver.md) and stop at that artifact. For review alone use `agent-review` or the playbook and stop at findings.

If a step is blocked, including by a missing required skill, continue independent work and report what remains and why. Get user approval before substituting a different deliverable.

## Choose who does the work

Default to one agent for diagnosis, implementation, self-tests and repairs. When resuming or delegating, check live ownership and reuse active assignments and valid results.

For a discussion, propose assignments only. For authorized parallel work, split distinct deliverables, review one candidate by risk or compare requested alternatives. Give the coordinator (`team-orchestration` if available) the goal, owners, dependencies, evidence and stopping point. If dispatch is unavailable, do feasible work locally and identify pending team work.

When independent review is required, hand over one self-tested, fixed version of the component with its open questions. Combine related fixes before returning it for targeted review. Keep intermediate iterations with the implementer unless a blocker or agreed checkpoint needs an earlier decision. The lead uses the findings for acceptance and owns any remaining product decision.

## Handoff and resume

For small tasks, keep the plan and progress in chat. When a durable handoff is requested or needed, update the affected parts of the project's existing record. Preserve decisions, owner assignments and evidence that still hold. If there is no such record, use one `docs/dev-flow/<slug>.md` in the project's language. Use the same flow IDs across the requirement, plan, checks and findings when several outcomes could otherwise be confused.

Record the accepted outcome, actual consumer, candidate version, environment, evidence obtained and who owns the next action. Identify the integrator when work is delegated. For an outstanding check, name one operator and link the [verified procedure](playbooks/deliver.md#hand-off-a-repeatable-check). A newly designed check stays pending until run.

On resume, keep valid results tied to the version tested. Repeat only what a relevant change, a gap or contradiction, a required independent verification or a user request calls for. A new session or status message alone leaves prior results intact. If the next candidate is unknown, keep that check pending. See the [handoff examples](references/worked-handoffs.md).

At a requested pause or shift change, record any still-running job, its owner, handle and last observed status. Give the evidence for any rejected approach and the first concrete action on resume. The next owner checks live status before continuing or relaunching the work.
