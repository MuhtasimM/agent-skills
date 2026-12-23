---
name: multi-code-review
description: Run a read-only review of a diff, branch, PR or completed change with a behavior reviewer and a design reviewer per model. Skip implementation-only requests and casual code explanations.
---

# Multi-code review

Review the change against its goal and repository conventions. Do not edit, post comments, merge or take other external actions without a separate request.

## Prepare one review packet

Use the requested target and base, defaulting to staged and unstaged changes. Include the absolute repository path, exact commands to reproduce the diff, the head commit for a PR or branch, changed files, intended behavior, repository instructions, relevant context, tests and known check results. Share paths instead of copying large diffs. If several reviewers need the same test, assign it once and share the output. Each reviewer judges the evidence independently.

Read [review axes](references/review-axes.md), [security checklist](references/security-checklist.md) and [performance checklist](references/performance-checklist.md) in full.

## Launch reviewers

Look up `orchestrator_capabilities` once, including deferred tools. In T3 Code, follow [T3 reviewer selection and launch](references/t3-code-reviewers.md). Elsewhere use native subagents with high effort where supported.

Launch these reviewers independently on each model:

| Reviewer | Sections of the review axes |
| --- | --- |
| Behavior | Correctness, security, performance |
| Design | Architecture, readability and simplicity |

When the diff touches authentication, permissions, tenancy or row-level security, add a Security reviewer per model and leave that section out of Behavior.

Queue excess reviewers if slots are limited. Launch every assignment, each as its own reviewer.

Give each reviewer a self-contained brief with the packet, the shared opening and report rules from the review axes, and every assigned section in full. With the security or performance section, include the absolute path to the matching checklist and require a full read. Require a pass over each assigned section in turn, read-only work, no subagents and the reviewer report as the final message.

Check regression coverage for changed behavior. For PRs touching UI elements or affecting UX, check the body for current screenshots of the affected states. Report missing, broken or stale images under Verification. For dependency changes inspect the manifest, lockfile, available migration or release notes, tests, license compatibility and known security risks. Only research online when permitted by the review scope.

## Verify and report

Wait for all reviewers. Verify each claim against code, tests, specifications and local conventions regardless of reviewer count. Drop speculation and personal preferences. Merge duplicates using the strongest evidence and clearest location. Correct severity based on impact. Treat pre-existing issues as non-blocking context unless the change worsens them.

Lead with **Findings** using the shared report format. Put correctness and security first, then architecture, performance, readability and finally nits. Sort each group by severity.

Give a **Verdict** with one reason.

- **Request changes** for any verified CRITICAL or REQUIRED finding.
- **Unable to verify** when evidence gaps prevent a defensible decision.
- **Approve** otherwise, including when only optional improvements or nits remain.

Finish with an **Axis summary** covering all five areas and **Verification** listing providers, models, effort, failed or skipped assignments, checks and results, and what remains unverified and why.

Adapted from [Addy Osmani's code-review-and-quality skill](https://github.com/addyosmani/agent-skills/blob/main/skills/code-review-and-quality/SKILL.md).
