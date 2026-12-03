# Tools Reference

Run `feedyourspider <tool> <mode> [options]`, or pick the same tool and mode in the menu. A missing value is asked for. `feedyourspider <tool>` lists the modes.

Raw packets: these run as root, with the NET_RAW cap of the RedZone box, or through `sudo`.

## Nmap (`nmap`)

Raw packets: syn and aggressive modes.

| Mode | What it does |
|---|---|
| `quick` | Quick (top 100 ports) |
| `service` | Service and version (-sV -sC) |
| `aggressive` | Aggressive (-A) |
| `allports` | All ports (-p-) |
| `syn` | SYN stealth (-sS) |
| `custom` | Custom arguments |

## Netcat (`netcat`)

Raw packets: no.

| Mode | What it does |
|---|---|
| `connect` | Connect to a host (client) |
| `listen` | Listen on a port (server) |
| `send` | Send a file |
| `receive` | Receive a file |
| `banner` | Grab a banner |
| `custom` | Custom arguments |

## Tcpdump (`tcpdump`)

Raw packets: yes.

| Mode | What it does |
|---|---|
| `iface` | Capture on an interface |
| `port` | Capture one port |
| `host` | Capture one host |
| `filter` | Capture with a filter expression |
| `custom` | Custom arguments |

## Wireshark (tshark) (`tshark`)

Raw packets: capture and custom modes.

| Mode | What it does |
|---|---|
| `capture` | Live capture on an interface |
| `read` | Read a pcap (first 50 packets) |
| `stats` | Protocol statistics of a pcap |
| `custom` | Custom arguments |

## Hping3 (`hping3`)

Raw packets: yes.

| Mode | What it does |
|---|---|
| `syn` | TCP SYN probe |
| `udp` | UDP ping |
| `icmp` | ICMP echo |
| `custom` | Custom arguments |

## Arp-scan (`arpscan`)

Raw packets: yes.

| Mode | What it does |
|---|---|
| `local` | Scan the local network |
| `range` | Scan a range (CIDR) |
| `custom` | Custom arguments |

## Masscan (`masscan`)

Raw packets: yes.

| Mode | What it does |
|---|---|
| `scan` | Scan ports on a host or range |
| `custom` | Custom arguments |

## Nikto (`nikto`)

Raw packets: no.

| Mode | What it does |
|---|---|
| `url` | Scan a URL |
| `host` | Scan a host and port |
| `custom` | Custom arguments |

## Dnsenum (`dnsenum`)

Raw packets: no.

| Mode | What it does |
|---|---|
| `domain` | Enumerate a domain |
| `custom` | Custom arguments |

## Whatweb (`whatweb`)

Raw packets: no.

| Mode | What it does |
|---|---|
| `verbose` | Identify a URL (verbose) |
| `quiet` | Identify a URL (quiet) |
| `aggressive` | Identify a URL (aggressive, more requests) |
| `custom` | Custom arguments |

## Options

| Option | Value | Used by |
|---|---|---|
| `--target` | IPv4, hostname or IPv4 CIDR | nmap, masscan, arpscan range, hping3, tcpdump host, netcat, nikto host |
| `--port` | 1 to 65535 | hping3 syn, tcpdump port, netcat, nikto host (default 80) |
| `--ports` | `80`, `1-1000`, `22,80,443` | masscan |
| `--iface` | `any` or an interface name | tcpdump, tshark capture (default `any`) |
| `--url` | `http(s)://host[:port][/path]` | nikto url, whatweb |
| `--domain` | a DNS name | dnsenum |
| `--proto` | `tcp` or `udp` | netcat (default tcp) |
| `--file` | an existing file | tshark read and stats, netcat send |
| `--name` | a file name, no slash | netcat receive |
| `--filter` | a capture filter expression | tcpdump filter |
| `-- words` | passed to the tool as is, split on spaces | every `custom` mode |
