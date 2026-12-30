# Install Bundled Utilities

“Install bundled utilities” means all six core tools below. For a narrower request, keep only the requested tools in the plan. For verification only, skip every install block. This guide works without a repository checkout or AGENTS.md.

## 1. Inspect the target

Run checks where the tools will be used. Treat WSL, containers and remote machines separately. Use PowerShell on Windows and Bash on macOS or Linux. Check `uname -s` and Linux `/etc/os-release`. In WSL, exclude inherited Windows paths from detection. Use an existing package manager and its configured sources.

| Tool | Command | WinGet ID | Homebrew | APT | DNF | Pacman |
| --- | --- | --- | --- | --- | --- | --- |
| [ripgrep](https://github.com/BurntSushi/ripgrep) | rg | BurntSushi.ripgrep.MSVC | ripgrep | ripgrep | ripgrep | ripgrep |
| [fd](https://github.com/sharkdp/fd) | fd or fdfind | sharkdp.fd | fd | fd-find | fd-find | fd |
| [jq](https://jqlang.org/download/) | jq | jqlang.jq | jq | jq | jq | jq |
| [ast-grep](https://ast-grep.github.io/guide/quick-start.html) | ast-grep | ast-grep.ast-grep | ast-grep | Cargo | Cargo | Cargo |
| [sd](https://github.com/chmln/sd) | sd | chmln.sd | sd | sd* | sd* | sd* |
| [RTK](https://github.com/rtk-ai/rtk) | rtk | rtk-ai.rtk | rtk | Cargo from upstream | Cargo from upstream | Cargo from upstream |

*Check sd availability on the target release. Use the Cargo fallback below if unavailable. Verify the project and version for short names, especially sd and rtk. Never assume sg is ast-grep.*

## 2. Build a plan without installing

Run one detection block. Keep its variables for the matching installation block, or repeat detection in the same shell immediately before installing and compare with the approved plan. If the plan changes, pause for any new approvals.

### Windows with WinGet

```powershell
$packages = [ordered]@{
  rg = 'BurntSushi.ripgrep.MSVC'
  fd = 'sharkdp.fd'
  jq = 'jqlang.jq'
  'ast-grep' = 'ast-grep.ast-grep'
  sd = 'chmln.sd'
  rtk = 'rtk-ai.rtk'
}
$missing = @()
foreach ($name in $packages.Keys) {
  $app = Get-Command $name -CommandType Application -ErrorAction SilentlyContinue |
    Select-Object -First 1
  if (!$app) { $missing += $packages[$name]; continue }
  $app.Source
  & $app.Source --version
  if ($LASTEXITCODE -ne 0) { Write-Warning "Inspect $name before repair" }
}
"Missing ($($missing.Count)): $($missing -join ', ')"
```

For each missing ID check `winget show --id $id --exact --source winget` and `winget list --id $id --exact`. If already installed, check PATH first.

### macOS or Linux, including WSL

Use `brew` on macOS or Linux with Homebrew, or select the native Linux manager below. Use Bash 3.2 or newer.

```bash
manager=brew  # set to apt, dnf or pacman for native Linux packages
native=()
crates=()
for tool in rg fd jq ast-grep sd rtk; do
  exe=$tool
  if [[ $tool == fd ]] && ! type -P fd >/dev/null; then exe=fdfind; fi
  if path=$(type -P "$exe"); then
    printf '%s\n' "$path"
    "$path" --version || echo "Inspect $exe before repair"
    continue
  fi
  case "$manager:$tool" in
    *:rg) native+=(ripgrep) ;;
    apt:fd|dnf:fd) native+=(fd-find) ;;
    brew:*) native+=("$tool") ;;
    *:ast-grep|*:rtk) crates+=("$tool") ;;
    *) native+=("$tool") ;;
  esac
done
echo "$manager packages: ${native[*]}"
echo "Cargo builds: ${crates[*]}"
```

Inspect each native candidate with `brew info --formula`, `apt-cache show`, `dnf info` or `pacman -Si` followed by its package name. If sd is missing from the repository, move it from native to crates before approval. For Cargo builds check `cargo --version`, a working Rust toolchain and build prerequisites. RTK also needs Git. If prerequisites are missing, include them in the plan only after verifying their installation method. Otherwise report the affected tools as blocked.

## 3. Confirm and install

If nothing is missing, skip installation. Present one plan covering missing tools, source, scope, privileges and any requested extras. Get confirmation before installing unless those exact changes are already approved. Remove declined entries from the arrays. Do not upgrade existing tools, add repositories, change shell profiles or initialize hooks as part of core setup.

### Windows

```powershell
foreach ($id in $missing) {
  winget install --id $id --exact --source winget --scope user --disable-interactivity
  if ($LASTEXITCODE -ne 0) { Write-Warning "$id failed with $LASTEXITCODE" }
}
```

If no user-scope installer is available, report the alternative scope and obtain approval before changing it. Review agreement prompts separately.

### macOS and Linux

Use sudo only when required and approved. Run the native and Cargo sections independently if one is blocked.

```bash
if (( ${#native[@]} )); then
  case "$manager" in
    brew) brew install --formula "${native[@]}" ;;
    apt) sudo apt-get install "${native[@]}" ;;
    dnf) sudo dnf install "${native[@]}" ;;
    pacman) sudo pacman -S --needed "${native[@]}" ;;
    *) echo "Unsupported manager: $manager" >&2 ;;
  esac
fi
for crate in "${crates[@]}"; do
  case "$crate" in
    ast-grep|sd) cargo install --locked "$crate" ;;
    rtk) cargo install --locked --git https://github.com/rtk-ai/rtk.git rtk ;;
  esac
done
```

## 4. Optional integrations

Only include explicitly requested extras. Check the client's existing tools and configuration first. Skip existing connections. Describe the access, data storage, background processes and configuration changes before approval. Installing a binary and connecting an MCP server are separate steps.

- [Serena](https://github.com/oraios/serena) with uv: `uv tool install -p 3.13 serena-agent`. Verify with `serena --help`. For Codex use `serena start-mcp-server --context=codex --project-from-cwd` as the server command. Prefer direct tools and verify a known symbol and caller in the intended project.
- [context-mode](https://github.com/mksglu/context-mode) stays off by default. If requested, use `npm install -g context-mode` and inspect `context-mode setup --dry-run`. Review existing plugin and standalone registrations to avoid duplicate hooks. Only run `context-mode setup --agents codex` for approved Codex setup including hooks. Verify with a small query in a fresh session.
- [FFF](https://github.com/dmtrKovalenko/fff) with Homebrew: `brew install dmtrKovalenko/fff/fff-mcp` requires approval for the third-party tap. Verify `fff-mcp --help` and a known path in the intended index. For other hosts consult upstream installation instructions.

Never run RTK initialization or enable global hooks without specific approval.

## 5. Verify and report

Repeat detection in a fresh target shell. Confirm the expected executable paths and successful version checks for all requested tools. Check PATH collisions, WinGet links, Homebrew's bin directory or `~/.cargo/bin` before retrying. On Debian and Ubuntu, use fdfind directly if provided. For broken commands, inspect package ownership and propose a targeted repair before reinstalling.

Report installed versions, already working tools, skipped items and failures with the next specific action. A failed verification is unresolved even if the installer succeeded.
