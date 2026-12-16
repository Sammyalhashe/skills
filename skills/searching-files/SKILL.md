---
name: searching-files
description: Use before running find, grep, rg, fd, ls -R or any other search for a file, symbol or text. Keeps the search inside the project and picks the right tool, so nothing walks the whole disk. Never search from / or ~.
---

# Searching files

A search that walks the whole disk can run for many minutes. On a Mac with
endpoint security (CyberArk and similar) every file it touches is inspected, so
one `find /` pushed the load average past 100 and slowed every app, including
the browser. If the target doesn't exist, the search never finishes.

## Rules

1. **Never search from `/` or `~`**, or from a whole tree like `/nix/store`,
   `/Library`, `/System` or `/Applications`. Start at the project root (the cwd
   or the repo root). Searching one specific directory you have already
   identified is fine, such as the include directory a header lives in.
2. **Pick the tool by the question:**

   | Looking for | Use |
   | --- | --- |
   | Text or a symbol in code | `rg -n 'pattern' <dir>` |
   | A file by name in a project | `rg --files <dir> \| rg -i name`, or `fd name <dir>` |
   | A file by name anywhere on the machine | `mdfind -name <name>` on macOS (Spotlight's index, instant), `plocate` on Linux |

   `rg` and `fd` skip `.git` and anything in `.gitignore`, so they stay in your
   source. Prefer the agent's own Grep and Glob tools when it has them.
3. **For C and C++ system headers, ask the compiler instead of searching.** It
   knows every include directory, and with a `compile_commands.json` so does
   clangd.

   ```sh
   # the include search paths
   clang++ -E -x c++ - -v < /dev/null 2>&1 | sed -n '/search starts here/,/End of search/p'
   # the exact file a header resolves to
   echo '#include <vector>' | clang++ -x c++ -std=c++20 -H -fsyntax-only - 2>&1 | grep -m1 'vector$'
   # macOS SDK root
   xcrun --show-sdk-path
   ```

   Then search inside the one directory it names, for example
   `rg -n 'pattern' <that include dir>`. Use `gcc` or `g++` the same way when
   that is the project's compiler.
4. **Narrow before you widen.** Project, then the sibling repos the user named,
   then ask. Don't widen to `~` or `/` on your own.
5. **Time-box shell searches** to about 30 seconds. If one times out, narrow it.
   Don't raise the timeout, and don't let it move to the background.
6. **Stop what you start.** A search that was moved to the background keeps
   running after the session looks idle. Kill it as soon as its result isn't
   needed.
7. `-not -path "*/proc/*"` only prunes on Linux. macOS has no `/proc`, so it
   doesn't help there.
