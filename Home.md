# FeedYourSpider Wiki

**FeedYourSpider** is a launcher for ten network and recon tools: Nmap, Netcat, Tcpdump, TShark, hping3, arp-scan, Masscan, Nikto, dnsenum and WhatWeb. Use the menu, or run one command. Every value is validated, every run is saved to a timestamped file.

> **Authorized use only.** Run it only against systems and networks you are explicitly permitted to test. See [Security & Responsible Use](Security-and-Responsible-Use).

| If you want to | Read |
|---|---|
| Install it and run a first scan | [Installation](Installation), then [Usage](Usage) |
| Know every tool, mode and option | [Tools Reference](Tools-Reference) |
| Find your results | [Output & Files](Output-and-Files) |
| Understand the code | [Architecture](Architecture) |
| Add a tool | [Extending FeedYourSpider](Extending-FeedYourSpider) |
| Fix a problem | [Troubleshooting](Troubleshooting) |

## At a glance

- Bash 4+. The tools come from `box.conf`, installed by `install.sh` or by the RedZone box.
- No install at run time: a missing tool is reported, never installed behind your back.
- Version 2.0.0, GPL-3.0-or-later. See [Changelog](Changelog).
