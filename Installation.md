# Installation

`box.conf` is the single list of tools. Two ways to get them.

## Native (Debian, Ubuntu, Kali)

```bash
git clone https://github.com/WhiteMuush/FeedYourSpider.git
cd FeedYourSpider
./install.sh --dry-run     # shows what will be installed, changes nothing
sudo ./install.sh
```

- Debian packages from `packages=` through apt.
- nikto 2.5.0 (not in Debian main), downloaded and checked against its pinned SHA-256, unpacked to `/opt/nikto`, linked as `/usr/local/bin/nikto`.
- Any failure stops the install and names the step. A second run changes nothing.

## Any other distribution

`install.sh` stops and prints the package list: install them with your package manager, and nikto from <https://github.com/sullo/nikto>. Or use RedZone below.

## RedZone box

[RedZone](https://github.com/WhiteMuush/RedZone) runs FeedYourSpider in a hardened Debian box on any Linux distribution, from the same `box.conf`. The box grants NET_RAW and NET_ADMIN on the host network, so no `sudo` is needed. Rootless podman denies raw sockets on the host network: use docker for raw-packet tools.
