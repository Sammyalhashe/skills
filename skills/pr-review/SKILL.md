---
name: pr-review
description: Adversarially review a pull request or diff and produce a report. Run only when the user types /pr-review.
disable-model-invocation: true
argument-hint: "[PR number, URL, branch, or revision range]"
---

Adversarially review this PR. Check it for:

- correctness, including edge cases and failure paths
- performance claims: are they measured, and do the numbers support them
- any missing improvements that would make it better

Produce a report. Use dynamic depth: spin up parallel subagents for independent
areas when the PR is large, and verify every finding against the code before
reporting it. Rank findings by severity, each with file:line, the concrete
failure scenario, and a suggested fix. Say plainly if nothing survives
verification.

Do not change code, push, or post comments unless I ask.

PR: $ARGUMENTS
