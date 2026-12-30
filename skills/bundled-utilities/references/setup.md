# Package lookup

Identify the execution host and package manager where the command will run. In PowerShell check the OS independently of the shell, e.g. with `[System.Environment]::OSVersion.Platform` and `uname -s` on Unix. For Linux check /etc/os-release. WSL_DISTRO_NAME or a Microsoft kernel release can indicate WSL. Treat WSL, containers and remote hosts as separate environments. Check for Windows executables inherited via PATH in WSL.

Use existing configured sources. Substitute verified values for NAME and ID. The last column requires approval.

| Manager | Inspect candidate | Install after confirmation |
| --- | --- | --- |
| WinGet | `winget search NAME` then `winget show --id ID --exact --source winget` | `winget install --id ID --exact --source winget` |
| Homebrew | `brew info --formula NAME` | `brew install --formula NAME` |
| APT | `apt-cache policy NAME` and `apt-cache show NAME` | `apt-get install NAME` |
| DNF | `dnf info NAME` | `dnf install NAME` |
| Pacman | `pacman -Si NAME` | `pacman -S NAME` |

Search by upstream project. Package names vary by source and release.

- [ripgrep](https://github.com/BurntSushi/ripgrep) provides rg. [fd](https://github.com/sharkdp/fd) may be packaged as fd-find with executable fdfind.
- [jq](https://jqlang.org/), [sd](https://github.com/chmln/sd) and [ast-grep](https://ast-grep.github.io/) have distinct purposes. Verify the publisher and project URL for short names.
- Confirm [RTK](https://github.com/rtk-ai/rtk) is the command output proxy. Leave hooks and global initialization alone unless specifically approved.
- context-mode, [FFF](https://github.com/dmtrKovalenko/fff) and [Serena](https://github.com/oraios/serena) are optional integrations. Check the client's connected tools first. Installing this skill does not connect services or enable hooks.

For requested integration setup, verify upstream instructions and describe the client configuration, project access, indexing scope, data storage and background services before seeking approval. Include any global hooks explicitly. After setup, verify context-mode with a small sample query or Serena with a known symbol in the intended project.

If no trusted match exists, stop that installation. Avoid guessed packages, new repositories, remote bootstrap scripts or switching managers silently.

Group proposed changes in one prompt. For example, “Install fd-find from the configured Ubuntu repositories in this WSL distribution with sudo apt-get install fd-find? This requires administrator access and may add dependencies. I can continue with rg --files instead.”

Include any license prompts, elevation or configuration changes in the plan. Keep normal package manager safeguards. If scope changes, resolve it before proceeding. Verify the resolved executable and version or help, then run a small read-only example. If PATH is stale, check the installed location before retrying. Report unresolved steps without claiming success.
