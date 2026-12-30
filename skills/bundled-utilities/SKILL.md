---
name: bundled-utilities
description: Keep context small during repository searches, symbol lookups, targeted edits and log review on Windows, macOS, Linux or WSL. Use for efficient CLI, context-mode and Serena workflows or for checking and setting up these tools with approval.
---

# Bundled Utilities

Prefer an available tool that answers the question in one focused call. Skip setup when a built-in operation is sufficient. This skill contains instructions only.

## Keep context small

- Read targeted line ranges. Avoid chaining large reads. For `exec_command`, start with `max_output_tokens` around 800–1200 and narrow the query if output is truncated.
- Filter tool and skill catalogs by name before displaying results. Show only the relevant part of a tool description or skill. Never dump raw `ALL_TOOLS` entries or full catalogs.
- Count, filter or summarize data inside scripts before returning it. For example, return matching paths from a scene tree instead of printing every descendant.
- Prefer CLI or MCP tools for routine checks. When visual comparison matters, combine variants into one contact sheet before viewing.

## Use connected tools when available

- **context-mode** — For large logs or related checks, use `ctx_batch` with focused queries. Use `ctx_search` to retrieve relevant excerpts from indexed results without rerunning commands. If unavailable, filter at the source and cap displayed output.
- **Serena** — Before coding with Serena, call `initial_instructions` and verify the active project root. With a working language backend, look up definitions and references before reading whole files. Verify stale results against current files. If unsupported, use `rg` to find candidates and inspect the surrounding code.
- For repeated file searches, use an already connected FFF index after checking its root and freshness.

## Choose the smallest useful result

- Find paths with `rg --files -g '*.py' src` or `fd -t f -e py . src`. Both normally skip hidden and ignored files. Expand scope only when relevant.
- Find literal text with `rg -n -F -g '*.py' -- 'def main' src`. For broad searches start with `-l` for paths or `-c` for matching line counts. Exit 1 means no matches, 2 indicates an error. A match limit applies per file. Narrow paths or cap displayed output for a global budget.
- Without either utility, use the host search tool, `git grep -n -F -e 'def main' -- 'src/*.py'` for tracked files from the repository root, or `Get-ChildItem src -Recurse -File -Filter *.py | Select-String -SimpleMatch -CaseSensitive -Pattern 'def main'`. Native recursion may include ignored files. Match case, file filters and ignore rules before comparing results.
- Extract selected JSON fields with `jq -c '{name, version}' package.json` when that file exists. Compact output alone can still be large. Use ConvertFrom-Json in PowerShell if needed.
- Use ast-grep for structural matches in supported languages. Preview with a search such as `ast-grep run --lang js -p 'console.log($A)' src`. Check parser support before rewriting. Lua support alone does not cover typed Luau.
- Prefer targeted patches for edits. For repeated literal replacements preview with `sd -p -F 'old' 'new' path/to/file`. Removing -p edits files in place. Check scope, encoding, line endings and the final diff. Preserve existing user changes.
- Use an existing RTK installation for a first look at verbose human-readable output, e.g. `rtk git diff`. Use raw output for machine input, exact review and missing diagnostics. Preserve exit status and avoid rerunning side-effecting commands to recover logs.

Examples assume PowerShell or a POSIX shell. Adapt quoting for other shells. When comparing methods, include tool arguments, returned output, retries, setup and elapsed time for the same correct result.

## Missing utilities

1. Check only the tools needed, once per environment. In PowerShell use `Get-Command rg -CommandType Application -ErrorAction SilentlyContinue`. In a POSIX shell use `command -v rg`. Check fd and fdfind. Verify identity before use, especially for sg, which can be unrelated to ast-grep. Check connected services separately.
2. Use a fallback when practical. For requested setup or when a missing tool would materially help, follow [package lookup](references/setup.md). Present the exact proposed changes and get explicit confirmation before installing. A request to review or use the skill grants no setup permission.
3. Ask before enabling global hooks or configuring integrations. After approval execute only the agreed changes, verify availability in the target shell or client and report what worked. If declined or unavailable, continue with the fallback and state any coverage limits.
