# Bundled Utilities

An agent skill for focused repository searches, targeted edits and smaller terminal results on Windows, macOS, Linux and WSL.

## Try locally

From this repository root, preview the available skills without installing anything.

```sh
npx skills add . --list
```

To install for your user account in Codex, run the following from the same directory.

```sh
npx skills add . --skill bundled-utilities -a codex -g
```

## Install from GitHub

Replace OWNER/REPO with the GitHub repository containing this README. Run the command from your target project if you omit the global flag.

```sh
npx skills add OWNER/REPO --skill bundled-utilities -a codex -g
```

Omit `-g` for project scope. Change `-a codex` to target another supported agent.

## Use

Ask Codex to “Use $bundled-utilities to find the files that call this function and show only the relevant lines.”

The package contains instructions and references. It uses available tools first and asks for approval before installing missing utilities. It includes no binaries or installation hooks.

[Skill instructions](skills/bundled-utilities/SKILL.md) · [Optional utility setup](skills/bundled-utilities/references/setup.md)
