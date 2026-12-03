# Contributing

The full guide is [docs/CONTRIBUTING.md](https://github.com/WhiteMuush/FeedYourSpider/blob/main/docs/CONTRIBUTING.md). In short:

1. One issue, one branch, one pull request with `Closes #N`.
2. Run `bats tests/` and `shellcheck -x --severity=warning -e SC1091 feedyourspider.sh install.sh lib/*.sh lib/cmd/*.sh`.
3. Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`).
4. English only in code, comments and messages.

Adding a tool: [Extending FeedYourSpider](Extending-FeedYourSpider).
