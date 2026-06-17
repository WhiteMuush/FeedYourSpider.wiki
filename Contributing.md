# Contributing

Contributions are welcome: new tools, new modes, fixes, and docs. This page
summarizes the conventions and the checks CI enforces. The canonical files in
the repo are `docs/CONTRIBUTING.md` and `docs/CODE_OF_CONDUCT.md`.

## Conventions

- **Bash 4+.** Use `mapfile`, `|&`, and associative arrays freely; do not
  write for Bash 3.2.
- **English only** in code, comments, prompts, log messages, and docs.
- **Use the shared helpers.** Logging (`log_*`), prompts (`prompt_*`),
  installs (`ensure_command`), output paths (`fys_outdir`, `fys_timestamp`,
  `fys_safe_name`), and validators (`fys_is_*`). Do not reimplement these.
- **No `set -e` inside modules.** The interactive loop relies on commands
  being allowed to fail and return to the prompt.
- **Keep modules small.** One file per tool, one `*_run` function, a
  double-source guard. Around 30 lines is typical.
- **Validate shaped inputs** with `prompt_valid` + a `fys_is_*` validator, and
  pair it with `|| return 0`.

The full Don't/Do table is in
[Extending FeedYourSpider](Extending-FeedYourSpider).

## Adding a tool

The four steps (module file, source it, register it in `FEEDYOURSPIDER_TOOLS`,
validate) are documented in
[Extending FeedYourSpider](Extending-FeedYourSpider).

## Local checks

Run these before opening a PR; they are exactly what CI runs:

```bash
# 1. Syntax-check every shell script
find . -name '*.sh' -not -path './.git/*' -print0 | xargs -0 -n1 bash -n

# 2. ShellCheck (warnings; SC1091 and SC2034 ignored)
shellcheck --severity=warning -e SC1091 -e SC2034 lib/**/*.sh feedyourspider.sh

# 3. Smoke test: source chain loads and functions exist
bash -c '
  source lib/core.sh
  source lib/installer.sh
  source lib/ui.sh
  for m in lib/modules/*.sh; do source "$m"; done
  declare -F nmap_run ensure_command generate_menu
'
```

## Continuous Integration

`.github/workflows/ci.yml` runs on every push and PR to `main` with three
jobs:

| Job | What it does |
|-----|--------------|
| **ShellCheck** | `ludeeus/action-shellcheck@2.0.0`, severity `warning`, ignoring `SC1091` and `SC2034`. |
| **bash -n syntax check** | `bash -n` on every `*.sh` outside `.git`, failing if any has a syntax error. |
| **Smoke test** | Sources the full library chain and asserts the expected functions are defined (all `*_run`, the installer/logging/prompt helpers, the `fys_*` helpers, and the UI renderers). |

A green CI run means: no syntax errors, no ShellCheck warnings, and every
public function still exists after your change.

## Pull requests

- Follow the repository's `PULL_REQUEST_TEMPLATE.md`.
- Keep changes focused; a new tool is usually a single small module plus one
  registry line.
- Update [docs](https://github.com/WhiteMuush/FeedYourSpider/tree/main/docs)
  and the [Changelog](Changelog) when behavior changes.

## Reporting issues

Use the issue templates in the repository:

- **Bug report** for defects.
- **Tool request** to propose a new wrapped tool.

For anything security-sensitive, do **not** open a public issue — see
[Security & Responsible Use](Security-and-Responsible-Use).

## Code of Conduct

Participation is governed by `docs/CODE_OF_CONDUCT.md`. Be respectful and
constructive.
