# Architecture

```
feedyourspider.sh    entry point: no argument opens the menu, else one command
install.sh           native install from box.conf
box.conf             Debian packages and pinned binaries
lib/base.sh          colors, log_*, die, ask, need, valid_*, out_*, priv
lib/cmd/common.sh    FYS_TOOLS registry, parse_opts, require, tee_to, report, custom
lib/cmd/scan.sh      nmap masscan arpscan hping3
lib/cmd/capture.sh   tcpdump tshark netcat
lib/cmd/web.sh       nikto whatweb dnsenum
lib/menu.sh          spider art, menu_loop, menu_tool
tests/               bats, one file per lib file
```

## Flow

1. The entry point sources `lib/base.sh`, `lib/cmd/*.sh` and `lib/menu.sh`.
2. The menu lists `FYS_TOOLS`; a tool lists its `modes_<tool>`; the pick runs `cmd_<tool> <mode>` in a subshell, so a failure or `Ctrl+C` returns to the menu.
3. A command calls the same `cmd_<tool>` directly.
4. `cmd_<tool>`: `parse_opts` (validation), `require` (ask what is missing), `need` (tool present), run, `report` (passes the exit code through).

## Rules

- No install at run time.
- stdout carries data, logs go to stderr.
- Raw-packet tools go through `priv`: root or NET_RAW directly, else `sudo`, else a clear error.
- Exit codes: 0, the tool's code, 1 invalid input or missing tool, 2 bad usage.
