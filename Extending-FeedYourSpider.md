# Extending FeedYourSpider

1. **Install.** Add the Debian package to `packages=` in `box.conf`. A tool not in Debian main needs a pinned download, in RedZone `lib/binaries.sh` and in `binary_spec` of `install.sh`, same URL and SHA-256.
2. **Command.** In the matching `lib/cmd/<group>.sh`, add `modes_<tool>` (one `mode|label` line per mode, `custom` last) and `cmd_<tool>`. `cmd_dnsenum` is the shortest model.
3. **Registry.** Add `"<tool>|<Label>"` to `FYS_TOOLS` in `lib/cmd/common.sh`. The menu, `--help` and the dispatcher read it.
4. **Raw packets?** Run it through `priv`, or `custom <tool> priv`.
5. **Tests.** In `tests/<group>.bats`, `fake <tool>` records the arguments: check them, the output file, and a failure reported as a failure.
6. A new option needs a validator in `lib/base.sh` and a branch in `parse_opts`.

Run the suite: `bats tests/` (or `podman run --rm -v "$PWD:/code:Z" -w /code bats/bats:1.14.0 tests/`).
