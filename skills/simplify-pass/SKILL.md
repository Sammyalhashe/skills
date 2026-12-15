---
name: simplify-pass
description: Do a simplification pass over the current diff that should end in net less code. Run only when the user types /simplify-pass.
disable-model-invocation: true
argument-hint: "[revision or path, defaults to the current diff]"
---

Now do a pass through this diff and look for any simplification opportunities
that result in net less code.

- Avoid overdefensive validations that are already asserted ahead of time or
  that result in acceptable errors downstream.
- Avoid overly generalized functions and small one-time-use helpers.
- Avoid tests that are redundant or not valuable enough.

There may be none. If so, just say so.

Scope: $ARGUMENTS
