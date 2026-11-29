# Changelog

What changed in each skram-chat release, for someone running the binary.
Versions follow semver.

## [0.1.2] — 2026-11-29

- The README is rewritten around the problems it solves, with a section on replying from a phone, and `docs/README.md` is a landing page for the docs.
- A page on hosting the server: `docs/hosting.md` runs Synapse on Postgres with Docker Compose,
  publishes it to your tailnet only, makes an account for each machine and one for you, and
  signs in from Element X on a phone.

## [0.1.1] — 2026-11-28

- The README shows a recording: login, a Note, and an Ask a person answers.

## [0.1.0] — 2026-11-27

- First release. `skram-chat` sends and reads Notes, Asks and Replies on a Matrix
  homeserver you run: `login`, `status`, `note`, `inbox`, `ask`, `wait`, `reply`,
  each with `--json`.
- `listen` journals this machine's Notes and Replies and answers Asks sent to its
  machine room. `listener install|uninstall|status` runs it as a launchd agent in
  the login session on macOS. The agent names the binary Homebrew links at
  `<prefix>/bin/skram-chat`, so `brew upgrade` does not strand it.
- `mcp` serves note, inbox, ask, wait and reply to editors and agents over stdio.
  `agent install-rules` registers it with Claude Code, installs the session hooks
  and writes the machine-local rules for each checkout.
- `doctor` checks the server, the token, the listener, the journal, the hooks and
  the MCP registration, each failing check naming its fix.
- Install with `brew install skramstudios/tap/skram-chat` (macOS, with bash, zsh and
  fish completions) or from the release archives (macOS and Linux, amd64 and arm64).
