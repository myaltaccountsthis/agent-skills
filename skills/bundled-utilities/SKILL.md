---
name: bundled-utilities
description: Search code, locate symbols, make targeted edits and filter logs with concise CLI output. Use for everyday repository work or to install, verify or repair Bundled Utilities on Windows, macOS, Linux or WSL.
---

# Bundled Utilities

Follow the tool preferences below for repository reads. Skip setup when existing tools suffice. This skill contains instructions only.

## Keep context small

- Default to focused CLI searches and targeted line ranges. Reuse earlier results until the files change.
- Aim for 1,500 characters per routine result. Filter or count before printing. Avoid combining three or more file excerpts in one response. Expand only when needed for correctness.
- Filter tool and skill catalogs by name. Never dump raw `ALL_TOOLS` entries or full catalogs.
- Prefer CLI checks over screenshots. Combine related visual comparisons into one contact sheet.

## Optional integrations

- Try Serena for cross-file refactors or symbol lookups in large modules (roughly 250+ lines). Verify the active project and use `get_symbols_overview`, `find_symbol` or `find_referencing_symbols`. Read only the bodies you need. Cross-check incomplete results with `rg` before editing.
- For Luau, check that the sourcemap is current when resolving Roblox imports. Use the project's `luau-lsp analyze` command for diagnostics when available.
- Leave context-mode off by default. If already enabled, use it selectively for large logs or repeated queries over indexed data.
- Use `rtk` for verbose summaries such as `rtk git diff`. Use raw output for parsing and exact diagnostics. Never repeat a state-changing command to recover output.
- For repeated file searches, use an already connected FFF index after checking its root and freshness.

## Choose the smallest useful result

- Find paths with `rg --files -g '*.py' src` or `fd -t f -e py . src`. Both normally skip hidden and ignored files. Expand scope only when relevant.
- Find literal text with `rg -n -F -g '*.py' -- 'def main' src`. For broad searches start with `-l` for paths or `-c` for matching line counts. Exit 1 means no matches, 2 indicates an error. A match limit applies per file. Narrow paths or cap displayed output for a global budget.
- Without either utility, use the host search tool, `git grep -n -F -e 'def main' -- 'src/*.py'` for tracked files from the repository root, or `Get-ChildItem src -Recurse -File -Filter *.py | Select-String -SimpleMatch -CaseSensitive -Pattern 'def main'`. Native recursion may include ignored files. Match case, file filters and ignore rules before comparing results.
- Extract selected JSON fields with `jq -c '{name, version}' package.json` when that file exists. Compact output alone can still be large. Use ConvertFrom-Json in PowerShell if needed.
- Use ast-grep for structural matches in supported languages. Preview with a search such as `ast-grep run --lang js -p 'console.log($A)' src`. Check parser support before rewriting. Lua support alone does not cover typed Luau.
- Prefer targeted patches for edits. For repeated literal replacements preview with `sd -p -F 'old' 'new' path/to/file`. Removing -p edits files in place. Check scope, encoding, line endings and the final diff. Preserve existing user changes.

Examples assume PowerShell or a POSIX shell. Adapt quoting for other shells. When comparing methods, include tool arguments, returned output, retries, setup and elapsed time for the same correct result.

## Installation

For normal use, skip setup. Use available tools or built-in alternatives. Check for `fdfind` if `fd` is missing.

For installation, setup, verification or repair, read the [installation guide](references/install.md). Detect the environment, propose missing packages together, install only approved changes and verify each tool. Enable integrations or global hooks only with explicit approval.
