---
name: dispatch-handoffs
description: Dispatch the agreed handoffs as parallel Claude sessions in Rex tabs with a Hunk diff beside each, then land the ones the user approves. Run only when the user types /dispatch-handoffs.
disable-model-invocation: true
argument-hint: "[which handoffs, defaults to every one that can start now]"
---

This looks good. Let's dispatch the handoffs that can start in parallel using
Rex. The setup is as follows:

- Find the Rex session that applies to this set of work (confirm with me if
  uncertain).
- Create a new tab per handoff.
- Within each tab, start the handoff with claude using opus 5.5 medium, in its
  own worktree (a `jj workspace` in jj repos).
- Create a split to the right in each tab which has a hunk diff running in the
  worktree directory it creates (wait for it to exist).
- Make sure no handoff commits. Leave everything uncommitted so we can review.

As these get done, I will tell you I approve them (or not). For approved
handoffs:

1. Get the proper handoff from it. Asking it to write it to a file is a good
   way to do this.
2. Commit the changes into the proper place as noted in the handoff, or
   wherever I specify.
3. Close the Rex tab for it.

For commits, follow the commit-style skill.

As you read their reports, if there are follow-ups, improvements or anything,
you have my permission to write future handoffs and dispatches as needed.

Handoffs to dispatch: $ARGUMENTS
