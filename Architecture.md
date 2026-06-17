# Architecture

FeedYourSpider is a small set of Bash scripts with no runtime dependencies
beyond Bash itself and whichever tool a module wraps. The design goal is that
**adding a tool is a localized, ~30-line change** and everything cross-cutting
(colors, logging, prompts, installs, output paths) lives in shared helpers.

## Layout

```
.
├── feedyourspider.sh            Entry point. Sources lib/ and runs the menu loop.
├── lib/
│   ├── core.sh                  Version, tool registry, TTY-aware colors,
│   │                            output-dir helpers, input validators.
│   ├── installer.sh             Logging, prompts, package-manager dispatcher.
│   ├── ui.sh                    ASCII banner, title screen, side-by-side menu.
│   └── modules/
│       ├── nmap.sh   netcat.sh   tcpdump.sh  tshark.sh  hping3.sh
│       └── arpscan.sh masscan.sh nikto.sh    dnsenum.sh whatweb.sh
├── docs/                        ARCHITECTURE, ADDING_A_TOOL, CONTRIBUTING,
│                                CODE_OF_CONDUCT, SECURITY, CHANGELOG.
└── .github/                     Issue templates, PR template, CI workflow.
```

## Boot sequence

1. `feedyourspider.sh` sets `set -uo pipefail`. **`set -e` is intentionally
   omitted**: the interactive loop relies on individual commands being allowed
   to fail and return to the prompt.
2. It checks `BASH_VERSINFO` and exits early with a helpful message if Bash is
   older than 4 (stock macOS Bash 3.2).
3. It resolves its own directory via `BASH_SOURCE[0]` so it works from any
   working directory.
4. It sources `lib/core.sh`, `lib/installer.sh`, `lib/ui.sh`, then every
   `lib/modules/*.sh`. Each file guards against double-sourcing with a
   `FEEDYOURSPIDER_*_LOADED` sentinel.
5. `display_title_middle_screen` paints a centered title for two seconds,
   then `main_loop` runs forever:
   - install a `SIGINT` trap so Ctrl+C is scoped to the running tool;
   - `clear`;
   - `display_banner_with_menu` (ASCII art + menu, side by side);
   - read one numeric choice;
   - `dispatch_choice` routes it;
   - `press_enter_to_continue` waits before the next iteration.

## The single tool registry

The heart of the modular design is one array in `lib/core.sh`:

```bash
FEEDYOURSPIDER_TOOLS=(
    "Nmap:nmap_run"
    "Netcat:netcat_run"
    ...
    "Whatweb:whatweb_run"
)
```

Each entry is `Label:function`. **Order defines the 1-based menu numbers.**
Two consumers derive from this single source of truth:

- `lib/ui.sh::generate_menu` builds the right-hand menu column by walking the
  registry, so labels and numbers always match the array.
- `feedyourspider.sh::dispatch_choice` validates the entered number against
  the array length, looks up the entry, and calls the function after the `:`.

Because both sides read the same list, adding a tool is editing one place plus
sourcing the new module. See [Extending FeedYourSpider](Extending-FeedYourSpider).

## Cross-cutting helpers

These live in `lib/core.sh` and `lib/installer.sh` and are used by every
module.

| Helper | Purpose |
|--------|---------|
| `log_step "msg"` | Bold magenta `==>` line announcing what is about to happen. |
| `log_info "msg"` | Dim text for ancillary detail (paths, hints). |
| `log_warn "msg"` | Bright red `!` line, to stderr. |
| `log_error "msg"` | Bright red `x` line, to stderr. |
| `log_success "msg"` | Bright green `ok` line. |
| `prompt_value "Label" "default"` | Read a free-form value; empty falls back to the default. |
| `prompt_valid "Label" validator [default]` | Read and validate; re-prompts on bad input, returns 1 on empty. |
| `prompt_choice "Title" a b c…` | Render a numbered list and read the chosen number. |
| `prompt_yesno "Question"` | Default-yes y/n prompt. |
| `run_custom_args [sudo] <cmd> "prompt"` | Read free-form args, split safely, run the command. |
| `detect_package_manager` | Echoes one of `brew apt dnf yum pacman zypper apk unknown`. |
| `install_package "<mapping>" <fallback>` | Runs the right `install` for the detected manager. |
| `ensure_command <bin> "<mapping>" <fallback>` | If `<bin>` is missing, calls `install_package`. |
| `fys_outdir <tool>` | Returns (and creates) the per-tool output directory. |
| `fys_timestamp` | `YYYYMMDD_HHMMSS`. |
| `fys_safe_name <str>` | Replaces every char not in `[A-Za-z0-9._-]` with `_`. |
| `fys_is_*` validators | Port, port-spec, IPv4, hostname, host, CIDR, host-or-CIDR. See [Input Validation](Input-Validation). |

## Color handling

`lib/core.sh` populates color variables with `tput` sequences **only when
stdout is a TTY and `NO_COLOR` is unset**. Otherwise every color variable is
the empty string, so piped or redirected output stays clean. The variables are
marked `readonly` after assignment.

## Output directories

Per-tool output is written under `$FEEDYOURSPIDER_OUTPUT_ROOT` (defaults to
`$HOME`). Each module computes its directory via `fys_outdir <tool>` and a
timestamped base via `fys_timestamp`. To sandbox everything in one place:

```bash
FEEDYOURSPIDER_OUTPUT_ROOT="/tmp/fys" ./feedyourspider.sh
```

More detail in [Output & Files](Output-and-Files).

## Module anatomy

Every module follows the same shape:

```bash
# 1. double-source guard
if [[ -n "${FEEDYOURSPIDER_MOD_NMAP_LOADED:-}" ]]; then return 0; fi
FEEDYOURSPIDER_MOD_NMAP_LOADED=1

# 2. the run function the registry points at
nmap_run() {
    ensure_command nmap "<pm mapping>" "nmap" || return 0   # availability
    # prompt for inputs (validated), pick a mode,
    # build args including an -o<...> path under fys_outdir,
    # print the command, run it (sudo only when required).
}
```

This uniformity is what keeps the dispatcher and the menu generic.
