---
name: addressing-pr-comments
description: Process and address PR review comments from BBGitHub. Use when the user wants to handle, triage, or address review comments on their pull request. Detects the remote (upstream preferred over origin), finds the PR for the current branch, categorizes comments by complexity, and guides the user through resolving each one. In a Rex session with Hunk installed, preloads the comments into a Hunk tab so the user can reply to each one there.
allowed-tools: Bash(git remote:*) Bash(git branch:*) Bash(git fetch:*) Bash(git rev-parse:*) Bash(hunk:*) Bash(rex:*) Read Edit Task AskUserQuestion TodoWrite mcp__bbgithub__bbgithub-search-issues-and-pull-requests mcp__bbgithub__bbgithub-pulls-list-review-comments mcp__bbgithub__bbgithub-pulls-get mcp__bbgithub__bbgithub-pr-read mcp__bbgithub__bbgithub-pulls-create-review-comment-reply
version: 1.1.0
last_updated: 2026-12-09
license: MIT
---

# Addressing PR Comments

Process open review comments on the current branch's PR, categorize by complexity, and resolve systematically.

## Workflow

### Step 1: Detect Remote

Run `git remote -v` to list remotes. Select remote in this order:
1. `upstream` if present
2. `origin` otherwise

Extract owner/repo from the remote URL (e.g., `git@bbgithub.dev.bloomberg.com:owner/repo.git` or `https://bbgithub.dev.bloomberg.com/owner/repo`).

### Step 2: Get Current Branch

Run `git branch --show-current` to get the current branch name.

### Step 3: Find PR for Current Branch

Use `mcp__bbgithub__bbgithub-search-issues-and-pull-requests` with query:
```
is:pr is:open head:{branch-name} repo:{owner}/{repo}
```

**If no PR found:**
1. Search for other open PRs in the repo: `is:pr is:open repo:{owner}/{repo}`
2. List the found PRs to the user
3. Ask: "No PR found for branch `{branch}`. Did you mean to switch to one of these branches?"
4. Stop workflow

**If PR found:** Continue with the PR number.

### Step 4: Fetch Review Comments

Use `mcp__bbgithub__bbgithub-pulls-list-review-comments` with owner, repo, and pullNumber.

Filter to only **open/unresolved** comments (comments without a resolution or reply that resolves them).

If no open comments, inform user and stop.

**If `$REX_BLOCK` is set and `hunk` is on PATH, switch to Hunk review mode
(below) instead of Steps 5-8.** It collects the user's decisions inside Hunk
rather than through `AskUserQuestion`.

### Step 5: Categorize Comments

For each open comment, categorize based on scope and complexity:

**Small comments** - Localized changes, single file, clear scope:
- Typos, naming, formatting
- Simple logic fixes
- Adding/removing a line or two
- Documentation updates

**Big comments** - Broader changes, multiple files, or requires design decisions:
- Architectural changes
- New abstractions or refactoring
- Changes affecting multiple components
- Performance optimizations requiring analysis
- Security-related changes

### Step 6: Process Small Comments

For each small comment, sub-categorize:

**Obvious fixes** (single clear solution):
- State the planned change directly: "For comment about X, I will change Y to Z"
- No question needed

**Non-obvious fixes** (multiple valid approaches):
- Generate 2-3 solution options
- Use `AskUserQuestion` tool to present options
- Example question: "How should I address: '{comment}'?"
- Options like: "Option A: ...", "Option B: ...", etc.

### Step 7: Process Big Comments

For each big comment:

1. Use `Task` tool with `subagent_type: "Explore"` to:
   - Analyze the codebase context relevant to the comment
   - Understand current implementation
   - Generate 2-4 solution approaches with trade-offs

2. Present findings using `AskUserQuestion`:
   - Summarize the comment and context
   - List each approach with pros/cons
   - Let user choose direction

### Step 8: Confirm and Execute

After all comments are categorized and decisions collected:

1. Present a summary of all planned changes:
   ```
   Small (obvious): X changes
   Small (user-selected): Y changes
   Big (user-selected): Z changes
   ```

2. Use `AskUserQuestion` to ask: "Ready to apply these changes?"
   - Option: "Yes, apply all changes"
   - Option: "Review list again"
   - Option: "Cancel"

3. If confirmed, implement changes sequentially, marking progress.

## Hunk Review Mode

The user goes through the comments in Hunk and replies to each one there. You
turn those replies into fixes and GitHub replies. Load the `hunk` skill first
for `hunk session` details.

### H1: Load the PR diff into the project's Hunk tab

`hunk gh pr` only supports github.com and `*.ghe.com`, so build the PR diff
from the local checkout instead. Make sure the PR head branch is checked out.
Each project gets one Hunk tab: reuse it if there is one, otherwise open it in
the background and don't switch to it.

```sh
proj=$(git rev-parse --show-toplevel)
git fetch "$remote" "$base_branch"
range="$remote/$base_branch...HEAD"
if hunk session list | grep -q "repo: $proj\$"; then
  hunk session reload --repo "$proj" -- diff "$range"
else
  rex window new "Hunk: $(basename "$proj")" --focus=false -c "$proj" -- hunk diff "$range"
fi
```

### H2: Preload one note per open thread

Build a single `comment apply` batch. For each open thread, use the root comment:

- `filePath`: the comment's `path`
- `newLine`: the comment's `line` when `side` is `RIGHT`; `oldLine` when it is `LEFT`
- `summary`: `@reviewer: <comment body>` (fold in any follow-up replies, shortened)
- `author`: `gh#<comment id>`

```sh
hunk session comment apply --repo "$proj" --stdin --focus --json < batch.json
```

The `applied` entries come back in input order, each with `filePath`, `side`
and `line`. Save the map `{filePath, side, line} → GitHub comment id` (plus the
note id) to `/tmp/pr-<number>-hunk-notes.json`. If two threads share a line,
add `[gh#<id>]` to the start of each summary so the user can tell them apart.
Outdated comments (no current `line`) can't be anchored; list them in chat.

Then tell the user how to answer: open the `Hunk: <project>` tab, move to a
note, press `R`, and start the reply with one of:

| Prefix | Meaning |
|--------|---------|
| `fix: <reply>` | Make the change; post `<reply>` and acknowledge the fix |
| `wontfix: <reason>` | No change; post `<reason>` explaining why |
| `reply: <text>` | Post `<text>` as-is (answer or discussion) |
| `ask: <question>` | A question for you; answer it as a Hunk reply, never posted |

Ask the user to tell you when they're done.

### H3: Collect the replies

```sh
hunk session comment list --repo "$proj" --type user --json
```

Match each user note to a thread by its anchor. `comment list` returns
`replyTo: null` even for replies (checked against hunk 0.25), but a reply
inherits its parent's anchor. So match `filePath` plus `newRange[0]` (or
`oldRange[0]`) against the saved map, and use `replyTo` only when it's
non-null. If a note has no prefix, matches no thread, or matches more than
one, ask about it. Answer every `ask:` with
`hunk session comment add --repo "$proj" --reply-to <user note id> --summary ...`.

### H4: Make the fixes

Handle every `fix:` item with the Step 5-7 sizing: obvious fixes directly, and
a sub-agent investigation for big ones. Reload the Hunk tab after edits
(`hunk session reload --repo "$proj" -- diff "$range"`) so the user can see
the changes next to the threads. Commit following the repo's conventions.

### H5: Confirm, then post to GitHub

Posting is public, so show the user the full batch first and get explicit
approval with `AskUserQuestion`. List each thread, the reply text, and
whether a fix goes with it.

- Push fixes before replying, so an acknowledgement like `Fixed in <short sha>.`
  points at a commit the reviewer can see.
- Post each reply with `mcp__bbgithub__bbgithub-pulls-create-review-comment-reply`,
  using the mapped GitHub comment id.
- After each reply is posted, add a Hunk reply `Posted to GitHub` to the user's note.
- Don't resolve threads unless the user asks.

## Example Output Format

When presenting comments:

```
## PR #123: "Feature title"

### Small Comments (3)

1. **Obvious** - `src/foo.go:42` - @reviewer
   > "Typo in variable name"
   Action: Rename `recieve` to `receive`

2. **Needs input** - `src/bar.go:15` - @reviewer
   > "Consider error handling here"
   [Will ask user for preference]

### Big Comments (1)

1. `src/core/` - @reviewer
   > "This should use the new caching layer"
   [Will analyze and present options]
```
