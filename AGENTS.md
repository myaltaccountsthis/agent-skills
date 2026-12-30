# Command-line tools

Use the `bundled-utilities` skill when available. Keep searches focused and output concise.

- Find files with `fd` and search text with `rg`.
- Extract only the JSON fields you need with `jq`.
- Use `ast-grep` for structural code searches in supported languages.
- Preview bulk replacements with `sd -p` before applying them. Review the diff afterward.
- Use `rtk` to summarize verbose output. Use raw output for parsing and exact diagnostics.

If a tool is missing, use a built-in alternative. Ask before installing software or enabling global hooks.

# Keep context small

- Default to focused CLI searches and targeted line ranges. Reuse earlier results until the files change.
- Aim for 1,500 characters per routine result. Filter or count before printing. Avoid combining three or more file excerpts in one response. Expand only when needed for correctness.
- Filter tool and skill catalogs by name. Never dump raw `ALL_TOOLS` entries or full catalogs.
- Prefer CLI checks over screenshots. Combine related visual comparisons into one contact sheet.

## Optional integrations

- Try Serena for cross-file refactors or symbol lookups in large modules (roughly 250+ lines). Verify the active project and use `get_symbols_overview`, `find_symbol` or `find_referencing_symbols`. Read only the bodies you need. Cross-check incomplete results with `rg` before editing.
- For Luau, check that the sourcemap is current when resolving Roblox imports. Use the project's `luau-lsp analyze` command for diagnostics when available.
- Leave context-mode off by default. If already enabled, use it selectively for large logs or repeated queries over indexed data.
