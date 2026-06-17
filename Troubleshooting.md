# Troubleshooting

Common problems and what to do about them.

## "Bash 4 or newer is required"

The launcher refuses to start on Bash older than 4 (stock macOS ships 3.2).
Install a current Bash and run the script with it:

```bash
brew install bash
/opt/homebrew/bin/bash ./feedyourspider.sh   # Apple Silicon
/usr/local/bin/bash ./feedyourspider.sh       # Intel
```

## A tool won't install automatically

The installer reported `No supported package manager detected` or the install
failed:

- `detect_package_manager` only knows `brew`, `apt`, `dnf`, `yum`, `pacman`,
  `zypper`, `apk`. If yours is not listed, install the tool manually; the rest
  of the launcher still works.
- On macOS, make sure `brew` is on your `PATH`; Homebrew installs run without
  `sudo`.
- On Linux, the install needs `sudo`. If you cannot elevate, install the
  package yourself, then re-run.
- Package names differ by distro. If a name is wrong for your system, install
  manually and consider opening a PR to fix the mapping in the module (see
  [Automatic Installation](Automatic-Installation)).

## "Invalid value" keeps repeating

A validated prompt re-asks until the value is well-formed. Check the expected
shape in [Input Validation](Input-Validation), for example a port must be
1–65535 and a CIDR must look like `192.168.1.0/24`. To **abort** a validated
prompt, submit an empty answer (press Enter) — you will return to the menu.

## Ctrl+C exits the whole launcher

It should not: a scoped `SIGINT` trap makes Ctrl+C interrupt the *running
tool* and return you to the menu. If you pressed Ctrl+C at the menu prompt
itself (not during a tool), behavior may differ. Use menu option `0` to exit
cleanly.

## No colors / colors look wrong

Color is emitted only when stdout is an interactive terminal and `NO_COLOR`
is unset. So:

- Piping or redirecting the launcher strips color by design (clean logs).
- If you set `NO_COLOR`, unset it to restore color.
- If your terminal lacks `tput`, colors are disabled.

See [Output & Files](Output-and-Files).

## Output files aren't where I expect

They are under `$FEEDYOURSPIDER_OUTPUT_ROOT/feedyourspider_<tool>/`, which
defaults to `$HOME`. If you exported `FEEDYOURSPIDER_OUTPUT_ROOT`, look there
instead. The exact path is printed before each run. hping3 prints to screen
and does not save a file.

## "Permission denied" running the script

Make it executable, or invoke it with bash:

```bash
chmod +x feedyourspider.sh && ./feedyourspider.sh
# or
bash feedyourspider.sh
```

## A capture file is huge

Packet captures (tcpdump, tshark) grow fast. Stop with Ctrl+C, narrow the
filter (capture a specific port or host), and consider pointing
`FEEDYOURSPIDER_OUTPUT_ROOT` at a disposable directory you can wipe.

## Still stuck?

Open an issue with the bug-report template:
<https://github.com/WhiteMuush/FeedYourSpider/issues>. Include your OS, Bash
version (`bash --version`), the tool and mode, and the exact command the
launcher printed.
