# Usage

## Menu

```bash
./feedyourspider.sh
```

Pick a tool, then a mode. Missing values are asked for. `Ctrl+C` stops the running tool and returns to the menu. `0` goes back or exits.

## Commands

```bash
./feedyourspider.sh <tool> <mode> [options] [-- words]
./feedyourspider.sh nmap quick --target 10.0.0.0/24
./feedyourspider.sh masscan scan --target 10.0.0.0/16 --ports 80,443
./feedyourspider.sh tcpdump filter --iface eth0 --filter "tcp port 22"
./feedyourspider.sh netcat receive --port 4444 --name loot.bin
./feedyourspider.sh nmap custom -- -sU -p 53 10.0.0.1
./feedyourspider.sh nmap           # lists the nmap modes
./feedyourspider.sh --help
```

Every mode and option: [Tools Reference](Tools-Reference).

## Exit codes

| Code | Meaning |
|---|---|
| 0 | the tool succeeded |
| 1 | invalid input, missing tool, or no rights for raw packets |
| 2 | bad usage: unknown tool, mode or option |
| other | the tool's own exit code |

## Privileges

Raw-packet tools run directly as root or with the NET_RAW cap (RedZone box), otherwise through `sudo`. Without raw sockets, the nmap modes `quick`, `service` and `allports` fall back to a TCP connect scan.
