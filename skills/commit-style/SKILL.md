---
name: commit-style
description: Write commit messages in the user's plain style. Use when the user types /commit-style, or when another skill (incremental-commits, dispatch-handoffs) says to follow it.
argument-hint: "[revision to describe, defaults to the working copy]"
---

Write the commits in my style:

- No jargon, semicolons, em dashes, etc. Simple explanations of what was done
  and why.
- Include benchmarks if relevant, but don't run any. Only include what was
  already run as part of the work.
- Include references (issues, docs, PRs) if necessary.
- Make the commit message easily understandable and human friendly.
- Do not add a co-author trailer.
- Do not push.

In a jj repo use `jj describe` / `jj commit`, never raw git. Commit with the
identity that matches the remote's host (see the global CLAUDE.md).

Revision: $ARGUMENTS
