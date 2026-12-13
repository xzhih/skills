---
name: agent-review
description: "Review a plan, spec, diff, implementation or result for defects and omissions, or audit a repository or branch and rank improvements. A review alone ends with findings."
---

# Agent Review

Lead with the decision or finding that matters most. Make the report understandable without the chat. For review alone, stop at findings. If the user also requests fixes, keep the findings tied to the version reviewed and verify each repair on the new version.

For code reviews and audits, reason from first principles about caller needs and constraints. Apply Occam's razor by asking what would break if a branch, abstraction or dependency were removed.

## Review a specified artifact

Identify the revision or base and candidate. Check the original request, accepted outcomes and reference, including requirements lost in an intermediate plan.

- **Spec or plan.** Check observable behavior, dependencies, actual consumers and integration ownership. Check whether a plausible wrong implementation could pass the proposed checks.
- **Code.** Trace the relevant diff from the production entry through its callers. Prefer the simplest readable implementation that preserves required behavior.
- **Shared contracts.** Trace changes to fields, defaults, protocols or cleanup through stored data, configuration, background jobs and external readers. Test compatibility through a real indirect consumer, such as importing a previous release’s file with the current reader. Report the expected and actual results.
- **Results.** Match each claim to its evidence. For UI fidelity inspect the production view, parents, assets and platform rules. State what was actually rendered. Keep untested consumers or missing observations visible and continue the rest.

## Rank improvements

For a repository, branch or area, inspect relevant source, consumers and tests. For a branch, distinguish new issues from existing ones against its base. Group shared causes, account for deliberate tradeoffs and rank by impact, effort, uncertainty and change risk. Give the location, concrete benefit and evidence that could change the ranking.

## Specialized checks

- **Optimization.** Compare output correctness, completed work, errors and the target metric under matched conditions. For end-to-end speedups, check the timing boundary through asynchronous completion and identify the limiting stage. A stage measurement covers that stage only. Check ablation experiments that remove one change at a time. For a single change the baseline is its ablation. If evidence is missing or within run-to-run noise, name the smallest decisive check.
- **Recurring mistake.** Find the common cause. Check that the normal build or test rejects the past mistake for the intended reason and accepts a valid counterpart. For a reminder alone, identify a practical automated safeguard or the judgment a human must make.

## Report

One reviewer normally suffices. For an authorized team review, give distinct risk questions on the same candidate and intent to the coordinator (`team-orchestration` if available). Consolidate evidence, affected consumers and gaps in one report.

For each material finding include location, evidence, trigger, expected and observed behavior, severity, impact and a focused correction. Distinguish confirmed defects, conditional risks, coverage gaps and optional improvements. A review may find no issues. Identify self-review and omit secrets. On re-review, close a finding with evidence from the repaired path or evidence it does not apply. Otherwise name the outstanding check.
