---
name: jj-pr-review
description: Set up, chunk, track and refresh a local review of someone else's pull request in a jj repo. The PR sits on its merge base as two commits, REVIEWED #N and UNREVIEWED #N (the working copy), so `jj diff` is what is left to review; hunks move into REVIEWED as they are reviewed, and a refresh after new PR commits leaves only new or unreviewed changes. Use when the user asks to review, set up, chunk, refresh, resume or finish a PR review, or mentions REVIEWED/UNREVIEWED commits. Not for adversarial one-shot reports (that is /pr-review) or for comments on the user's own PR (addressing-pr-comments).
version: 1.0.0
last_updated: 2026-12-21
license: MIT
---

# jj PR review

Adapted from pgrzech1's git `pr-review` skill. A review of PR N lives as two
commits on the PR's merge base:

```
base ── REVIEWED #N ── UNREVIEWED #N (@)
```

- `UNREVIEWED #N`'s tree is always the PR head, so the working copy is exactly
  the PR's files and `path:line` in the editor is the PR's line number.
- `jj diff` (the diff of `@`) is what is left; `jj diff -r <REVIEWED>` is what
  has been reviewed. Reviewing a hunk moves it from UNREVIEWED into REVIEWED.
- Both are ordinary commits, so there is no pausing: the user can `jj new`
  elsewhere and come back with `jj edit <UNREVIEWED>`.
- `UNREVIEWED`'s description carries trailers (`pr-head-remote`,
  `pr-head-branch`, `pr-base-remote`, `pr-base-branch`, `pr-head-commit`), so
  refresh needs only the PR number.

All state changes go through `scripts/jj-pr-review` (relative to this skill's
base directory). Run `scripts/jj-pr-review` with no arguments for usage.

## Rules

- **Read-only on BBGitHub** unless asked: don't comment, review or approve.
  Saving a draft (pending) review and submitting it each need the user's OK.
- Don't push anything. Never `jj git push` in a review repo while review commits
  exist.
- Pass PR values to the script as quoted arguments; never interpolate PR text
  into shell code.
- Refresh overwrites UNREVIEWED's tree with the PR head. If the user has edited
  files in `@` (experiments, notes), say so before refreshing; the edits are
  only recoverable through `jj op log`.

## Set up

0. **No PR given?** List the open PRs of the current project with `gh` and
   ask which one to review. Resolve the repo from the remotes
   (`jj git remote list`), preferring `upstream` over `origin`, and set
   `GH_HOST` to the remote's host (`bbgithub.dev.bloomberg.com` or
   `github.com`):

   ```
   GH_HOST=<host> gh pr list --repo <owner/repo> --state open \
     --json number,title,author,headRefName,isDraft,updatedAt
   ```

   Show number, title, author and branch, then continue with the chosen
   number. If `gh pr list` returns nothing, say so and ask for a PR.
1. **Read the PR.** Accept a URL, `owner/repo#N`, or "PR N" plus a repo name
   (ask if unclear). Use `bbgithub-pr-read` with `actions: ["view"]` (load it
   with ToolSearch). For github.com repos use `GH_HOST=github.com gh pr view`.
   Note `base.ref`, `base.repo.fullName`, `head.ref`, `head.sha`,
   `head.repo.fullName`, `user.login` and `state`. Say so if the PR is closed or
   merged. If `head.repo` is null (the fork was deleted), stop: jj cannot fetch
   `pull/N/head` refs.
2. **Pick the repo.** Use the current directory if one of its remotes
   (`jj git remote list`) matches `base.repo.fullName`, case-insensitively.
   Otherwise ask which clone to use. It must be a jj repo; if it is plain git,
   ask before running `jj git init --colocate`.
3. **Pick the remotes.**
   - Base remote: the one matching `base.repo.fullName` (prefer `upstream`
     over `origin` when both exist and `origin` is the user's fork).
   - Head remote: the one matching `head.repo.fullName`; prefer short
     person names (`tony`) over generated ones. If the head repo is the base
     repo, it is the base remote. If none matches, propose `user.login` as the
     name and, once the user agrees, pass the fork's URL (same scheme as the
     existing remotes) as the last argument; the script adds the remote.
4. **Run setup:**

   ```
   scripts/jj-pr-review setup <N> <head-remote> <head.ref> <head.sha> <base-remote> <base.ref> [head-remote-url]
   ```

   It fetches both branches, refuses if the fetched head isn't `head.sha` (the
   PR moved since it was read, or the remote is wrong: re-read the PR), creates
   the two commits at the merge base and restores the PR head into `@`. The
   previous working copy is left untouched; report its change id.
5. **Report** the repo, the previous working copy, the merge base and the
   status output, then chunk (below).

## Chunk the PR

Break the unreviewed diff (`jj diff --git`, or `--stat` first for big PRs)
into self-contained chunks: sets of hunks that belong together (a new
component and its tests, a signature change and its callers, build and
dependency lines, docs and release notes). Read the changes before you chunk
them; don't go by file names alone. A file can be split across chunks.

Code that is moved or refactored into another place is one change: put the
removal from the old location in the same chunk as the addition in the new
one, even across files, so the user can compare the two. When presenting it,
show the old and new code side by side and say what differs (renames,
restructuring, behaviour).

For each chunk, give:

- what it does, in a sentence or two;
- the files it touches with rough line counts, marking which hunks of a split
  file belong to it;
- how complicated it is: **simple** (mechanical: removing a parameter, deps,
  docs, straightforward tests), **moderate** (new logic that is easy to
  follow), or **complex** (threading, locking, lifetimes, protocol or
  behaviour changes, subtle fallbacks), and why;
- which other chunks it depends on.

Order chunks so simple chunks covering many lines come first; the user clears
those quickly and spends their time on the complex ones. Note anything spotted
while reading, but keep the full review of a chunk for when the user takes it
up. Don't mark anything reviewed unless asked.

To focus on one chunk, show `jj diff <paths>` for its files, or the specific
hunks.

## Review notes

Each review has a notes file, `~/pr-review-notes/<repo>-<N>.md`, holding the
chunk table with statuses, the chunk in progress, points already raised, draft
comments (below) and notes the user asked to keep for later, filed under their
chunk. Update it as the review moves; raise filed notes when their chunk comes
up. On resume, read it first, run `scripts/jj-pr-review status <N>`, and pick up
at the chunk in progress (`jj edit` the UNREVIEWED commit if `@` is elsewhere).

## Marking hunks reviewed

- By file: `scripts/jj-pr-review mark <N> <paths...>` (the agent can run this).
- By hunk: `scripts/jj-pr-review mark <N>` with no paths opens the diff editor
  (`hunk.nvim` here) to pick hunks. It needs a terminal, so the user runs it,
  e.g. `! ~/.claude/skills/jj-pr-review/scripts/jj-pr-review mark <N>`.
- Equivalent raw command:
  `jj squash -i --from <UNREVIEWED> --into <REVIEWED> --keep-emptied --use-destination-message`.
  `--keep-emptied` matters: without it jj abandons UNREVIEWED once it is empty.

## Viewing

- In a colocated repo, git's `HEAD` is `@-`, which is REVIEWED. So gitsigns in
  Neovim marks exactly the unreviewed hunks in every file, `:DiffviewOpen`
  lists them, and `hunk diff --watch` gives a live overview that shrinks as
  hunks are marked.
- `jj diff` pages through Hunk (`ui.pager`); `jj diff -r <REVIEWED>` shows what
  is done.

## Comments

Comments don't go in the code. Record each as a draft in the notes file:
`path:line` (the working-copy line, which equals the PR head's line), the
chunk, and the text. The line must be inside one of the PR's diff hunks
(`jj diff --from <base> --to @ <path>`); otherwise make it a file-level
comment.

When the user asks to post:

1. Run `bbgithub-pr-read` `view` and compare `head.sha` with
   `scripts/jj-pr-review status <N>`'s PR head. If they differ, refresh first and
   re-check each draft's line.
2. Show the drafts and get the OK. Then `bbgithub-pulls-create-review` with
   `action: "save_pending"`, `sha: <PR head>` and the comments: a draft only the
   user sees. Add later comments to it with `reviewId` (no `sha`).
3. Submit (`action: "submit"`, optional summary `body`) only when the user says
   so.

The user may also comment directly from Neovim with octo.nvim.

## Refresh when the PR changes

```
scripts/jj-pr-review refresh <N> [head.sha]
```

Pass `head.sha` from a fresh `bbgithub-pr-read` to catch a wrong remote. The
script fetches, and if the head moved:

- If the merge base moved (the author rebased or merged the base branch), it
  rebases REVIEWED onto the new base and warns if reviewed hunks now conflict.
  Undo with `jj op log` and `jj op restore <id>`.
- It restores the new head into UNREVIEWED, so `jj diff` becomes what is new
  or still unreviewed. A reviewed hunk the author changed again shows up as
  the delta from what was reviewed.
- It prints `jj diff --from <old-head> --to <new-head>` for the author's
  changes alone.

Then re-chunk only the remaining diff, update the notes file, and re-check
draft comment lines against the new head.

## Finish

After comments are posted (or the user drops the review):
`scripts/jj-pr-review finish <N>` abandons both commits (`jj undo` restores
them). Leave the head remote in place for future reviews.
