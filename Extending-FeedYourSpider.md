# Extending FeedYourSpider

Adding a tool is a localized change. A typical module is 20–50 lines and there
is no installer or output boilerplate to copy, because the shared helpers do
that work. The example below adds `gobuster`.

## 1. Create the module

`lib/modules/gobuster.sh`:

```bash
#!/usr/bin/env bash
# lib/modules/gobuster.sh — Gobuster module.

if [[ -n "${FEEDYOURSPIDER_MOD_GOBUSTER_LOADED:-}" ]]; then
    return 0
fi
FEEDYOURSPIDER_MOD_GOBUSTER_LOADED=1

gobuster_run() {
    ensure_command gobuster \
        "apt=gobuster dnf=gobuster pacman=gobuster brew=gobuster" \
        "gobuster" || return 0

    log_step "Launching Gobuster"
    local outdir
    outdir=$(fys_outdir gobuster)

    local url wordlist outbase
    url=$(prompt_value "Target URL (e.g. http://example.com)")
    wordlist=$(prompt_value "Wordlist" "/usr/share/wordlists/dirb/common.txt")
    outbase="${outdir}/dir_$(fys_timestamp).txt"

    log_step "Running gobuster dir on ${url}"
    log_info "Saving to ${outbase}"
    gobuster dir -u "$url" -w "$wordlist" -o "$outbase"
}
```

The double-source guard and the `*_run` function are the only structural
requirements. Everything else (colors, logging, prompts, installs, output
paths) comes from the shared helpers in `lib/core.sh` and `lib/installer.sh`.

## 2. Source the module

In `feedyourspider.sh`, add it to the source block at the top:

```bash
# shellcheck source=lib/modules/gobuster.sh
source "${MOD_DIR}/gobuster.sh"
```

## 3. Register it in the tool list

In `lib/core.sh`, add one line to `FEEDYOURSPIDER_TOOLS`:

```bash
FEEDYOURSPIDER_TOOLS=(
    "Nmap:nmap_run"
    ...
    "Whatweb:whatweb_run"
    "Gobuster:gobuster_run"    # new
)
```

The entry is `Label:function`. Its position is its menu number. **This single
edit wires both the menu and the dispatcher** — `lib/ui.sh::generate_menu`
and `feedyourspider.sh::dispatch_choice` both derive from this array, so you
do not edit a `case` statement or the menu text separately.

> **Note:** older copies of `docs/ADDING_A_TOOL.md` describe editing a `case`
> in `dispatch_choice` and a hard-coded menu line in `generate_menu`. Since
> the v1.2.0 registry refactor, both are generated from `FEEDYOURSPIDER_TOOLS`;
> editing that array is all you need. See [Architecture](Architecture).

## Conventions: Don't / Do

| Don't | Do |
|-------|-----|
| `echo -e "${RED}error${RESET}"` | `log_error "error"` |
| `read -p "Target: " target` | `target=$(prompt_value "Target")` |
| Copy the `command -v / apt-get / dnf / brew` block | `ensure_command <bin> "<mapping>" <fallback>` |
| `mkdir -p "$HOME/feedyourspider_foo"` then hand-build paths | `outdir=$(fys_outdir foo); outbase="${outdir}/x_$(fys_timestamp).log"` |
| Hand-roll a target/port regex | Reuse `fys_is_host`, `fys_is_port`, … with `prompt_valid` |
| `arr=($(some_cmd))` | `mapfile -t arr < <(some_cmd)` |
| `tput setaf 1` outside `lib/core.sh` | Use the pre-defined `RED`, `BRIGHT_RED`, … (TTY-guarded) |
| Hard-coded French strings | English in code, comments, prompts, logs, docs |
| `set -e` inside a module | Let the menu loop handle non-zero exits |

Validate inputs that have a defined shape, and pair `prompt_valid` with
`|| return 0` so an empty answer returns to the menu. See
[Input Validation](Input-Validation).

## Validation before a PR

```bash
bash -n lib/modules/gobuster.sh

bash -c '
  source lib/core.sh
  source lib/installer.sh
  source lib/ui.sh
  source lib/modules/gobuster.sh
  declare -F gobuster_run
'

shellcheck --severity=warning -e SC1091 -e SC2034 lib/modules/gobuster.sh
```

These mirror what CI runs. See [Contributing](Contributing) for the full
checklist and the CI pipeline.
