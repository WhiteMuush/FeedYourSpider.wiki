# Troubleshooting

**`<tool> is missing: install it with ./install.sh, or add it to box.conf`**
The tool is not on `PATH`. Run `sudo ./install.sh`, or use the RedZone box.

**`apt-get not found`** (from `install.sh`)
Not a Debian-family system. Install the listed packages with your package manager, or use the RedZone box.

**`<tool> needs raw packet rights: run as root, or in the RedZone box`**
No root, no NET_RAW and no `sudo`. Run as root, install sudo, or use the RedZone box (with docker: rootless podman denies raw sockets on the host network).

**nmap prints `Couldn't open a raw socket`**
A `syn` or `aggressive` scan as root without NET_RAW (a rootless container). Use `quick`, `service` or `allports`, which fall back to a connect scan, or grant NET_RAW.

**`invalid <value>: ...`**
The value failed validation. See [Input Validation](Input-Validation).

**`unknown <tool> mode`**
Run `./feedyourspider.sh <tool>` to list the modes.

**`checksum mismatch for nikto`**
The download is not the pinned archive. Nothing was installed. Retry; if it persists, report it.

**tcpdump cannot write the pcap**
FeedYourSpider passes `-Z <you>` so tcpdump writes as you. Check that `$FEEDYOURSPIDER_OUTPUT_ROOT` (or `$HOME`) is writable.
