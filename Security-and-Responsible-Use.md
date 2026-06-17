# Security & Responsible Use

FeedYourSpider launches active scanning, capture, and packet-crafting tools.
Used carelessly or without permission, these can disrupt services, trigger
security alerts, and break the law. Read this before pointing it at anything.

## Authorized use only

> Use FeedYourSpider **only** on systems and networks you are explicitly
> authorized to test. Unauthorized scanning, capture, or probing may violate
> the laws of your jurisdiction.

Several wrapped tools are intrusive by nature: Masscan and Nmap generate large
volumes of traffic, hping3 crafts raw packets, tcpdump/tshark capture traffic
that may contain sensitive data, and arp-scan touches every host on the local
segment. Treat each run as a real action with real consequences.

## Privilege and `sudo`

Some operations need elevated privileges and run under `sudo`:

- **Always elevated:** tcpdump, hping3, arp-scan, Masscan, and TShark live
  capture.
- **Conditionally elevated:** Nmap, when the chosen mode includes `-sS`, `-A`,
  or `-p-` (raw-socket scans).

The launcher prints the exact command before each run and tells you when it is
elevating. Review the command, especially in any "Custom args" mode, before
confirming. On Linux you will be prompted for your password; on macOS,
Homebrew installs run without `sudo`.

## Custom args are an escape hatch

Every tool offers a "Custom args" mode that splits your input on whitespace
and passes it straight to the underlying binary (with `sudo` where the module
specifies it). These inputs are **not** shape-validated. Treat them exactly as
you would a raw shell command line.

## Reporting a vulnerability

This policy covers vulnerabilities in **the wrapper itself**, for example:

- Command injection through unsanitized prompts.
- Path traversal in output-file handling.
- Privilege-escalation paths introduced by the launcher's `sudo` use.
- Tampered automatic-installation flows.

Vulnerabilities in the **wrapped tools themselves** are out of scope; report
those to their upstream maintainers.

**Do not open a public issue for security reports.** Use a private channel:

1. GitHub Security Advisories:
   <https://github.com/WhiteMuush/FeedYourSpider/security/advisories/new>
2. The maintainer's contact email on their GitHub profile.

Include a description and impact, reproduction steps (menu choices, prompt
inputs, environment), the commit SHA or release tag, and whether you intend to
publish a write-up.

### What to expect

- Acknowledgement within 7 days.
- A coordinated fix in a dedicated branch.
- Credit in the fix's release notes if you wish.

### Supported versions

Only the latest release on `main` is supported. There is no LTS line.

## Disclaimer

FeedYourSpider is provided as-is. The author is not responsible for misuse.
Use it responsibly and legally.
