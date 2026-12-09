---
name: rex-edit-workflow
description: Sets up and drives a visible editing workspace inside a Rex session for any language - a Neovim pane controlled over its --listen socket to show edits, a background Hunk tab for diff review and comments, and builds/tests in a rex pane (or Neovim's :Cargo for Rust). Use when editing code in a Rex session, when the user wants to watch edits happen, review diffs in Hunk, or run compiles/tests in panes.
effort: low
context: inline
---

# Rex Edit Workflow

Make code changes where the user can watch them: edits show up in a Neovim
pane, diffs and review notes in a background Hunk tab, and builds/tests in panes that
close themselves on success.

This applies to every project, whatever the language. Only the build/test
runner in step 3 changes: `:Cargo` for Rust, a rex pane for everything else.

Load the `rex` skill first for pane commands, and the `hunk` skill before
driving Hunk.

## 1. Set up the workspace

The session gets one editor pane. Every project (directory/repo) you edit in the
session gets its own Hunk tab. Reuse whatever already exists: skip the editor
block if `$sock` already responds, and skip the Hunk block if that project
already has a session. Run this from your own shell, which already has the project's
dev environment (devenv/direnv).

```sh
proj=$PWD
sock=/tmp/$(basename "$proj")-nvim.sock
envfile=/tmp/$(basename "$proj")-env.sh

# Panes spawned by rex don't inherit your dev env; snapshot it for them.
export -p | grep -vE ' (PWD|OLDPWD|SHLVL|REX_[A-Z_]*|TERM[A-Z_]*|_)=' > "$envfile"

rm -f "$sock"
editor=$(rex split -b "$REX_BLOCK" --split=right --ratio 55 --label Editor \
  --focus=false -c "$proj" --json -- \
  bash -c "source $envfile; cd $proj; exec nvim --listen $sock" | jq -r '.block_ids[0]')

# One background Hunk tab per project, named after it; never switch to it.
# Review runs through `hunk session *` from here.
hunk session list | grep -q "repo: $proj\$" ||
  review=$(rex window new "Hunk: $(basename "$proj")" --focus=false -c "$proj" \
    --json -- hunk diff | jq -r '.block_ids[0]')
```

Then confirm both panes respond:

```sh
timeout 5 nvim --server "$sock" --remote-expr 'getcwd()'
hunk session list
```

If the `nvim --remote-expr` call times out, Neovim is stuck at a
"Press ENTER" prompt (for example a startup warning). Run
`rex capture -b "$editor"` to read it, then `rex send-key -b "$editor" enter`.

## 2. Edit and show the change

Write files with the normal Edit/Write tools, then show each one in the
editor pane:

```sh
nvim --server "$sock" --remote-expr 'execute("edit! +LINE path/to/file")'
```

After each batch of edits, refresh Hunk. Leave notes only on changes the
user would not spot themselves; pass `--focus` on the first note so agent
notes become visible:

```sh
hunk session reload --repo . -- diff
printf '%s\n' '{"comments":[{"filePath":"src/lib.rs","newLine":42,"summary":"..."}]}' \
  | hunk session comment apply --repo . --stdin --focus
```

Read the user's own notes with `hunk session comment list --repo . --type user`
and handle them.

## 3. Build and test

**Default (any language): use a rex pane.**

```sh
rex split -b "$editor" --split=below --ratio 40 --label Build --focus=false \
  --keep-open --json -c "$proj" -- bash -c "source $envfile; make test"
```

Swap in the project's own command (`npm test`, `pytest`, `cmake --build`, ...).
Check the result with `rex capture -b <block>`.

**Rust: use `:Cargo` in the editor instead.** The command is buffer-local and only
exists while a Rust buffer is current, so open a `.rs` file first. Cargo runs
in Neovim's cwd, so when the session spans several projects, run
`execute("tcd <project>")` first.

```sh
nvim --server "$sock" --remote-expr 'execute("edit src/main.rs")'
```

`:Cargo` opens a `term://...cargo` split. Register a `TermClose` hook in the
same call so the exit code gets recorded. The pattern needs the trailing `*`
because the buffer is named `...:cargo test`:

```sh
hook='autocmd TermClose term://*cargo* ++once let g:cargo_status = v:event.status'
nvim --server "$sock" --remote-expr "execute(['unlet! g:cargo_status', '$hook', 'Cargo test'])"
nvim --server "$sock" --remote-expr 'get(g:, "cargo_status", -1)'   # poll: -1 = running
```

Read the output from the buffer. `rex capture` only shows the visible part,
which doesn't scroll with the output:

```sh
nvim --server "$sock" --remote-expr \
  'join(getbufline(bufnr("term://*cargo"), 1, "$"), "\n")'
```

**Close on pass, keep on failure.** When the run passes, close it:
`execute("bdelete! " . bufnr("term://*cargo"))` for `:Cargo`, or
`rex block close <block>` for a rex pane. When it fails, leave it open so
the user can read it.

## 4. Learning mode

Turn this on when the user says they are learning something (a language, a
protocol, a library, the codebase), and keep it on for the rest of the session.
Besides review notes, leave a few **learning notes** in the Hunk tab. Each one
explains something about the implementation or the technology around it that
is worth knowing.

The goal is a small number of notes the user will actually remember. If most
notes are filler, the good ones get skimmed past too, so err toward fewer.

**Bar for a learning note.** Keep a note only if all of these hold:

- It's non-obvious. A careful reader new to the topic would not get it from the
  code or the first page of the docs.
- It's anchored. It explains the exact line it sits on, not the topic in general.
- It transfers. The lesson still applies outside this file (how TLS, async I/O,
  the type system, or the protocol actually behave).
- It hasn't been covered yet this session.

Never write a note that restates the code, explains syntax, gives generic best
practice ("handle errors"), or defines a term the user can look up in one search.

**Budget.** At most 3 learning notes per batch of edits, and roughly 1 per 3
changed hunks overall. Zero is a fine answer. To choose, draft every candidate,
rank them by "would the user say *huh, I didn't know that*", and keep only the
top ones. If you hesitate over a note, drop it.

**Format.** These go alongside review notes, so keep the two apart:

- `author`: `learn`
- `summary`: `Learn: <one-sentence takeaway>`
- `rationale`: 2-3 sentences on why it works that way. Optionally end with one
  doc link.

Record each topic you cover in `/tmp/<project>-learn-topics.txt`, and check that
file before writing a note so you don't repeat one.

**Calibration** (from an mTLS proxy built in Rust):

| Keep | Drop |
|------|------|
| With TLS 1.3 the client finishes its handshake before the server has verified the client cert, so a rejection shows up on the client's first read, not at connect. | `Arc` is a reference-counted pointer. |
| `copy_bidirectional` forwards one side's EOF as a half-close and keeps the other direction open, which is why the proxy doesn't cut off the router's last response. | Use `?` to propagate errors. |
| The server's handshake completes only after the client cert is verified, so dialing the router after `accept` means rejected clients never reach it. | rustls is a TLS library written in Rust. |

## Rules for agents

- Never send input to your own pane (`$REX_BLOCK`).
- Don't run builds in a custom Neovim floating terminal. Use `:Cargo` or a rex pane.
- Drive Neovim with `--remote-expr 'execute(...)'`, not `--remote-send`
  keystrokes. Command-line completion plugins (e.g. blink.cmp) can swallow the
  `<CR>`, and the command silently never runs.
- Wrap `--remote-expr` calls in `timeout`; they block while Neovim shows a prompt.
- Neovim's `&shell` may not be bash (e.g. nushell). Pass bash explicitly when a
  command needs bash syntax.
- If a build in the editor fails to link (e.g. `library not found for -liconv`)
  but works in your shell, Neovim was started without the dev env. Check
  `--remote-expr '$SDKROOT'`. If it's empty, check for unsaved buffers, then
  restart the editor pane as in step 1.
- Before restarting Neovim, confirm there are no unsaved buffers:
  `len(filter(getbufinfo({"bufmodified":1}), {_,b -> b.name !~ "^term://"}))`
  should be `0`.
- Don't run `hunk diff` in your own shell; it's a TUI for the user's pane.
- Learning notes are opt-in (the user says they're learning) and capped. When
  in doubt, leave the note out.
- Keep one Hunk tab per project, named `Hunk: <project>`. When several
  projects are in play, select the session with `--repo <project-root>`.
- Keep Hunk in its background tab and never focus it. Closing that tab drops
  your agent notes, so reload the session instead of reopening it.
