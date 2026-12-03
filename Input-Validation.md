# Input Validation

Every option is checked in `parse_opts` before any tool runs; an asked value is checked the same way. Values reach the tools as separate arguments, never through a shell.

| Value | Accepted | Validator |
|---|---|---|
| target | IPv4 (octets 0 to 255), RFC 1123 hostname, IPv4 CIDR (/0 to /32) | `valid_target` |
| port | 1 to 65535 | `valid_port` |
| ports | `80`, `1-1000`, `22,80,443`, mixed | `valid_ports` |
| url | `http` or `https`, a host, optional port and path; no spaces, quotes, `$`, backticks or parentheses | `valid_url` |
| interface | `any` or up to 15 characters of letters, digits, `.`, `_`, `-` | `valid_iface` |
| protocol | `tcp` or `udp` | `valid_proto` |
| domain | RFC 1123 name | `valid_hostname` |
| name | letters, digits, `.`, `_`, `-`; not `.` or `..` | `valid_name` |
| filter | not empty, does not start with `-` | `valid_filter` |
| file | must exist | `require_file` |

A bad option value is a usage error (exit 2). A bad asked value stops the action (exit 1); in the menu you are back at the tool list.

The `custom` modes pass your words to the tool, split on spaces only: no quotes, globs or expansions are applied.
