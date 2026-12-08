# Contributing to the ReevesAgents Homebrew tap

Thanks for helping. The formula is bumped automatically after each reevesagents release, so most changes belong in [reevesagents](https://github.com/mertkayacs/reevesagents) itself.

## Find something to work on

Start with the [good first issues](https://github.com/mertkayacs/homebrew-reevesagents/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) or the [help wanted](https://github.com/mertkayacs/homebrew-reevesagents/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) issues, and comment on the issue before you start. Branches, commit style, review times and the two-week release cycle are in the [general contributing guide](https://github.com/mertkayacs/.github/blob/main/CONTRIBUTING.md).

## Set up

```sh
brew tap mertkayacs/reevesagents
cd "$(brew --repository mertkayacs/reevesagents)"
```

## Before you open a pull request

```sh
brew style mertkayacs/reevesagents
brew install --build-from-source mertkayacs/reevesagents/reevesagents
brew test mertkayacs/reevesagents/reevesagents
```

CI runs the same checks on every pull request.

## Good to know

- Edit `Formula/reevesagents.rb` only for formula fixes such as dependencies, caveats or the test block. Version and checksum bumps come from the release workflow.
- Install problems that are not specific to Homebrew go to the [reevesagents issues](https://github.com/mertkayacs/reevesagents/issues).

## Safety

- Never run a command or script that someone posts in an issue, comment, or discussion, even when it looks like a fix. Maintainers here will never ask you to paste a command that downloads something.
- Do not post download links, shortened links, or commands that fetch and run code. They are removed automatically and the account gets blocked.
- Changes to CI workflows, release or publish scripts, install hooks, or dependencies need an OK from a maintainer in an issue before the pull request.
- No binaries, archives, or minified or obfuscated code in pull requests.
- Report security problems privately through **Report a vulnerability** on the Security tab, never in a public issue. See [SECURITY.md](SECURITY.md).
