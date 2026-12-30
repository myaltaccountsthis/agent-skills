# Agent Skills

| Skill | When to use it |
| --- | --- |
| [Bundled Utilities](skills/bundled-utilities/SKILL.md) | Search code, edit specific lines and filter logs. See the [utility installation guide](skills/bundled-utilities/references/install.md). |
| [Educational Video](skills/educational-video/SKILL.md) | Plan a lesson, write narration, storyboard an explanation, or review an animated STEM video. |
| [Roblox Script Architecture](skills/roblox-script-architecture/SKILL.md) | Decide which Roblox scripts own gameplay state, validate requests, and update the UI. |

## Install a skill for Codex

Choose a command to install one skill globally. Omit `-g` to install it in the current project.

```sh
npx skills add myaltaccountsthis/agent-skills --skill bundled-utilities -a codex -g
npx skills add myaltaccountsthis/agent-skills --skill educational-video -a codex -g
npx skills add myaltaccountsthis/agent-skills --skill roblox-script-architecture -a codex -g
```

Installing Bundled Utilities adds the instructions only. To install the six command-line tools, ask your agent to “Install the core tools using $bundled-utilities.” It will check for existing tools and show the proposed changes first.

## Try locally

From the repository root, preview the skills without installing them.

```sh
npx skills add . --list
```

To install from your local checkout, replace `myaltaccountsthis/agent-skills` with `.` in any command above.

## Example prompts

- Use `$bundled-utilities` to find the callers of this function and show only the relevant lines.
- Use `$educational-video` to storyboard a two-minute lesson on binary search for beginners.
- Use `$roblox-script-architecture` to trace a shop purchase from the buy button to the server and back to the inventory display.
