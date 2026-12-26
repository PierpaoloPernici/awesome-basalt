# Contributing

Thanks for your interest in improving the awesome Basalt list! Whether you want to suggest a tool, share a client setup, or fix a broken link, this document explains how.

Please note that this project is released with a [Contributor Code of Conduct](CODE_OF_CONDUCT.md). By participating, you agree to abide by its terms.

## Ways to contribute

- **Open an issue** if you spot a problem first: a broken or outdated link, a wrong description, or a tool that is missing from the list. Use the [“Suggest a Basalt tool” issue template](https://github.com/jdot-dev/awesome-basalt/issues/new?template=tool.yml).
- **Open a pull request** when you already know exactly what to add or change. Issues and pull requests are both welcome; you do not need an issue before a small fix.

## Pull request guidelines

### One entry per pull request

Keep each pull request focused on a single tool or listing. A PR that adds several unrelated entries at once is harder to review and may be asked to be split.

### Use the canonical project link

Link to the project’s canonical repository or documentation URL — not a fork, mirror, package-registry page, or download page. If the project has moved, link to its current home.

### Mention supported platforms

State which platforms the tool supports (for example macOS, Windows, or Linux) and any runtime requirements a user should know about.

### Show a public example of Basalt support

Include, or link to, a public example that demonstrates the project working with Basalt: a screenshot, a sample configuration in the repository, a published guide, or a reproducible command. Private or unpublished material does not count.

### Mention your affiliation

If you maintain, contribute to, or are otherwise affiliated with the project, say so in the issue or PR. Transparency helps readers judge the source.

### For client recipes, include reproduction details

If your contribution is a recipe for connecting a client (an editor, agent, app, or script) to Basalt, include:

- the versions you tested (client version, Basalt version, and model or pack where relevant),
- the discovery steps you followed (how the server, endpoint, or model was found and configured), and
- what worked — including anything that failed on the way, so others can avoid it.

### Never include secrets

Do not include API keys, tokens, credentials, private or local URLs, or raw logs. Redact anything that could identify your machine, network, or accounts before posting.

## Entry format

Use this exact format for every listing entry:

    - [Name](https://url) - Description ending with a period.

For example:

- [Basalt Desktop](https://github.com/jesdga95/basalt-desktop) - Install and configure Basalt, then chat with a local or remote engine from a desktop app.

## Grammar and spelling

Write descriptions in clear, correct English. Check grammar and spelling before opening a PR — a description that is hard to read is often the reason a listing is rejected.

## License

By contributing to this repository, you agree that your contributions are released under the [CC0 1.0 Universal](LICENSE) public domain dedication.
