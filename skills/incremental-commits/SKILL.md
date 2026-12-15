---
name: incremental-commits
description: Split the current work into a stack of incremental, reviewable commits. Run only when the user types /incremental-commits.
disable-model-invocation: true
argument-hint: "[revision range, defaults to the current work]"
---

Break this work down into incremental commits on top of each other.

- Nothing too small, but not one mega commit either.
- Each commit ships incremental work that is reviewable on its own.
- Each commit should build and pass the tests that existed at that point, so the
  stack can be reviewed and bisected one commit at a time.
- Order them so that foundations (types, helpers, refactors) come before the
  changes that use them.

In a jj repo, use `jj split` or `jj new` plus `jj squash`, never raw git. Write
each message as described in the commit-style skill. Do not push.

Before splitting, list the proposed commits (one line each) and wait for my OK.

Scope: $ARGUMENTS
