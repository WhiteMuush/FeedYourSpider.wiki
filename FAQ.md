# FAQ

**Do I need the tools installed first?**
Yes: `sudo ./install.sh` on Debian, Ubuntu or Kali, or the RedZone box anywhere. FeedYourSpider never installs a tool while running.

**Why no more automatic installs?**
They ran package managers mid-session with `sudo`, with names that differ per distribution, and nikto was not available at all. `box.conf` now lists everything once, pinned, for the native install and the box alike.

**Does it run on macOS?**
Not supported since 2.0.0: `install.sh` is apt-only. Use a Linux machine or VM.

**Can I script it?**
Yes: `feedyourspider <tool> <mode> --option value`. Exit codes are documented in [Usage](Usage).

**Why does a scan ask for my password?**
Raw-packet tools use `sudo` when you are not root and have no NET_RAW cap.

**Where are my results?**
See [Output & Files](Output-and-Files).
