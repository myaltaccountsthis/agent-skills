# Command-line tools

Use the `bundled-utilities` skill when available. Keep searches focused and output concise.

- Find files with `fd` and search text with `rg`.
- Extract only the JSON fields you need with `jq`.
- Use `ast-grep` for structural code searches in supported languages.
- Preview bulk replacements with `sd -p` before applying them. Review the diff afterward.
- Use `rtk` to summarize verbose output. Use raw output for parsing and exact diagnostics.

If a tool is missing, use a built-in alternative. Ask before installing software or enabling global hooks.

# Context and token discipline

Prevent multi-thousand-token output spikes that bloat cached context across turns.

- **Bound file and shell reads:** Read targeted line ranges instead of whole files, avoid chaining multiple large reads in one command, and pass a tight `max_output_tokens` (around `800–1200`) on `exec_command`.
- **Filter tool and skill discovery:** Never print raw `ALL_TOOLS` entries or full MCP skill catalogs (such as `list_roblox_skills` or `get_best_practices`). Project to names only (e.g. `.map(t => t.name)`) and slice or grep only the needed section before calling `text(...)`.
- **Summarize inside scripts:** Aggregate, count, or filter inside `execute_luau`, Python, or JS instead of printing raw `:GetDescendants()` trees, full UI hierarchies, or large JSON blobs.
- **Avoid Computer Use for routine checks:** Prefer CLI or MCP tools over `cua.getState()` and `cua.getBrowser()`, which dump large accessibility trees into context.
- **Consolidate visual checks:** Avoid loading multiple images in a single turn (`view_image`, `screen_capture`, or `image_gen` batches). Stitch multi-variant renders or screenshots into one contact sheet (e.g. `ffmpeg` `tile=...`) before viewing.

## Prefer MCP tools for repository reads

Choose the tool directly. Startup calls and hooks alone do not route subsequent reads.

- For code navigation, prefer `mcp__serena__*` over `exec_command`. Call `initial_instructions` before coding and verify the active project. Use the symbol overview, definition and reference operations through `serena_repl` or the equivalent exposed tools. Read only the relevant bodies. If the backend is unavailable or results are incomplete, use context-mode for targeted text searches.
- For other file reads, searches, logs and read-only checks, prefer `mcp__context_mode__ctx_*` over `exec_command`. Use `ctx_execute` for one focused read and `ctx_batch` for related checks. Query indexed results with `ctx_search` before repeating a command. Refresh results after edits.
- Inside those calls, use `rtk` for verbose summaries such as `rtk git diff`. Use unfiltered output for parsing, exact review and diagnostics.
- Fall back to bounded `exec_command` reads when MCP tools are unavailable, cannot access the target, or omit necessary detail. Preserve approval requirements and never retry a state-changing command just to recover output.
