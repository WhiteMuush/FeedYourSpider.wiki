# Output & Files

FeedYourSpider saves the result of (almost) every run so you have an artifact
to review later. This page explains where files go, how they are named, and
how to redirect them.

## Where results are written

Each tool writes into its own directory:

```
$FEEDYOURSPIDER_OUTPUT_ROOT/feedyourspider_<tool>/
```

`FEEDYOURSPIDER_OUTPUT_ROOT` defaults to `$REDZONE_DATA` in a RedZone box (the kept data folder), else `$HOME`. So out of the box you get:

```
$HOME/feedyourspider_nmap/
$HOME/feedyourspider_netcat/
$HOME/feedyourspider_tcpdump/
$HOME/feedyourspider_tshark/
$HOME/feedyourspider_arpscan/
$HOME/feedyourspider_masscan/
$HOME/feedyourspider_nikto/
$HOME/feedyourspider_dnsenum/
$HOME/feedyourspider_whatweb/
```

The directory is created on demand by the `out_dir <tool>` helper the first
time you run that tool. (hping3 prints to screen and does not create a folder.)

## Redirecting all output

Set `FEEDYOURSPIDER_OUTPUT_ROOT` before launching to put every tool's folder
under one base directory, for example a per-engagement scratch space:

```bash
FEEDYOURSPIDER_OUTPUT_ROOT="/tmp/fys" ./feedyourspider.sh
# → /tmp/fys/feedyourspider_nmap/, /tmp/fys/feedyourspider_masscan/, …
```

This is the recommended way to keep a job's artifacts together and out of your
home directory.

## File naming

File names are built by `out_file`: a timestamp (`YYYYMMDD_HHMMSS`) is
appended, and every user-supplied part is sanitized: it replaces every character outside `[A-Za-z0-9._-]` with
`_`. That keeps targets like `192.168.1.0/24` or `http://host/path` from
breaking the path.

Representative names per tool:

| Tool | Example file |
|------|--------------|
| Nmap | `scan_<target>_<ts>.{nmap,gnmap,xml}` |
| Netcat (connect) | `connect_<target>_<port>_<ts>.log` |
| Netcat (listen) | `listen_<port>_<ts>.log` |
| Netcat (receive) | `--name`, else `received_<ts>` |
| Tcpdump | `capture_<ts>.pcap` |
| TShark (live) | `capture_<ts>.pcap` |
| arp-scan | `localnet_<ts>.txt` / `scan_<cidr>_<ts>.txt` |
| Masscan | `masscan_<target>_<ts>.gnmap` |
| Nikto | `scan_<urlhost>_<ts>.txt` / `scan_<host>_<port>_<ts>.txt` |
| dnsenum | `enum_<domain>_<ts>.txt` |
| WhatWeb | `identify_<urlhost>_<ts>.txt` |

The path is printed when the run ends, with the result: `[+] <tool> done: <path>`.

## Color and machine-readable logs

Color is emitted only when stdout is an interactive terminal and `NO_COLOR` is
not set. When you pipe or redirect the launcher, color variables become empty
strings, so captured logs contain no ANSI escape codes. You can also force
this with `NO_COLOR=1`.

## Cleaning up

Output folders are plain files under your chosen root. Remove them as you
would any directory, e.g.:

```bash
rm -rf "$HOME"/feedyourspider_*        # default location
rm -rf /tmp/fys                        # if you set FEEDYOURSPIDER_OUTPUT_ROOT
```

Captures can grow large quickly (pcap files in particular), so prefer a
dedicated `FEEDYOURSPIDER_OUTPUT_ROOT` you can wipe in one command.
