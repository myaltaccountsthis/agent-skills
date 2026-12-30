---
name: bundled-utilities
description: Keep context small during repository searches, symbol lookups, targeted edits and log review on Windows, macOS, Linux or WSL. Use for efficient CLI, context-mode and Serena workflows or for checking and setting up these tools with approval.
---

# Bundled Utilities

Follow the tool preferences below for repository reads. Skip setup when existing tools suffice. This skill contains instructions only.

## Keep context small

- Read targeted line ranges. Avoid chaining large reads. For `exec_command`, start with `max_output_tokens` around 800–1200 and narrow the query if output is truncated.
- Filter tool and skill catalogs by name before displaying results. Show only the relevant part of a tool description or skill. Never dump raw `ALL_TOOLS` entries or full catalogs.
- Count, filter or summarize data inside scripts before returning it. For example, return matching paths from a scene tree instead of printing every descendant.
- Prefer CLI or MCP tools for routine checks. When visual comparison matters, combine variants into one contact sheet before viewing.

## Prefer MCP tools for repository reads

Choose the tool directly. Startup calls and hooks alone do not route subsequent reads.

- For code navigation, prefer `mcp__serena__*` over `exec_command`. Call `initial_instructions` before coding and verify the active project. Use the symbol overview, definition and reference operations through `serena_repl` or the equivalent exposed tools. Read only the relevant bodies. If the backend is unavailable or results are incomplete, use context-mode for targeted text searches.
- For other file reads, searches, logs and read-only checks, prefer `mcp__context_mode__ctx_*` over `exec_command`. Use `ctx_execute` for one focused read and `ctx_batch` for related checks. Query indexed results with `ctx_search` before repeating a command. Refresh results after edits.
- Inside those calls, use `rtk` for verbose summaries such as `rtk git diff`. Use unfiltered output for parsing, exact review and diagnostics.
- Fall back to bounded `exec_command` reads when MCP tools are unavailable, cannot access the target, or omit necessary detail. Preserve approval requirements and never retry a state-changing command just to recover output.
- For repeated file searches, use an already connected FFF index after checking its root and freshness.

## Choose the smallest useful result

- Find paths with `rg --files -g '*.py' src` or `fd -t f -e py . src`. Both normally skip hidden and ignored files. Expand scope only when relevant.
- Find literal text with `rg -n -F -g '*.py' -- 'def main' src`. For broad searches start with `-l` for paths or `-c` for matching line counts. Exit 1 means no matches, 2 indicates an error. A match limit applies per file. Narrow paths or cap displayed output for a global budget.
- Without either utility, use the host search tool, `git grep -n -F -e 'def main' -- 'src/*.py'` for tracked files from the repository root, or `Get-ChildItem src -Recurse -File -Filter *.py | Select-String -SimpleMatch -CaseSensitive -Pattern 'def main'`. Native recursion may include ignored files. Match case, file filters and ignore rules before comparing results.
- Extract selected JSON fields with `jq -c '{name, version}' package.json` when that file exists. Compact output alone can still be large. Use ConvertFrom-Json in PowerShell if needed.
- Use ast-grep for structural matches in supported languages. Preview with a search such as `ast-grep run --lang js -p 'console.log($A)' src`. Check parser support before rewriting. Lua support alone does not cover typed Luau.
- Prefer targeted patches for edits. For repeated literal replacements preview with `sd -p -F 'old' 'new' path/to/file`. Removing -p edits files in place. Check scope, encoding, line endings and the final diff. Preserve existing user changes.

Examples assume PowerShell or a POSIX shell. Adapt quoting for other shells. When comparing methods, include tool arguments, returned output, retries, setup and elapsed time for the same correct result.

## Missing utilities

1. Check only the tools needed, once per environment. In PowerShell use `Get-Command rg -CommandType Application -ErrorAction SilentlyContinue`. In a POSIX shell use `command -v rg`. Check fd and fdfind. Verify identity before use, especially for sg, which can be unrelated to ast-grep. Check connected services separately.
2. Use a fallback when practical. For requested setup or when a missing tool would materially help, follow [package lookup](references/setup.md). Present the exact proposed changes and get explicit confirmation before installing. A request to review or use the skill grants no setup permission.
3. Ask before enabling global hooks or configuring integrations. After approval execute only the agreed changes, verify availability in the target shell or client and report what worked. If declined or unavailable, continue with the fallback and state any coverage limits.
