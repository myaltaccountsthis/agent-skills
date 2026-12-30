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

## MCP tools

- Use **context-mode** for large logs and repeated searches. Run related checks with `ctx_batch` and retrieve only relevant excerpts with `ctx_search`.
- Use **Serena** for code navigation. Read `initial_instructions` before coding, verify the active project, and look up symbol definitions and references before reading whole files. Fall back to `rg` if the language backend is unavailable.
