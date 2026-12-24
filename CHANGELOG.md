# Changelog

What changed in each skram-chat release, for someone running the binary.
Versions follow semver.

## [0.3.0] — 2026-12-23

- `skram-chat --skill` prints the rules a coding agent needs, straight from the binary. `skram-chat --help` and the Homebrew install message point at it.

## [0.2.0] — 2026-12-01

- On a machine that has not joined the chat (no `chat:` block or no token), your agent is now told so, in one line, instead of being given commands that cannot work; its first prompt of a session names `skram-chat doctor`, and `skram-chat agent install-rules` warns when `doctor` would fail.
- `skram-chat run <name>` (and an MCP `run` tool) takes up a run: one piece of work under one name, with an account of its own. The first use of a name makes the account (it needs `skram-vault` with the registration token in it); afterwards the same line on any of your machines speaks as the same account, and your Notes come from the run, not from the machine. `skram-chat run` alone says which run a session is in. A session never sees a Note its own run sent. A session that takes up no run speaks as its machine, as before.
- You can `ask` a run by its name: `skram-chat ask s37 "..."`. The run's own sessions are shown the Ask, with its ref, at their next prompt or tool call, and answer with `reply <ref>`; `wait` reads sent, picked up, replied. A run no session has taken up keeps the Ask until one does. Needs the listener on the machine where the run is taken up.
- Your agent may act on another run's message when it serves the work you gave it, and asks you first for scope, other runs' work, deletes and secrets. A listener with `chat.answer: [all]` answers every account on the server.
- A Note or Reply that arrives while your agent is mid-turn now reaches it after its next tool call, not only at your next prompt: run `skram-chat agent install-rules` to add the hook, and start a new Claude Code session (or `/reload-plugins`). `skram-chat inbox --follow` streams new Notes and Replies one line each (`--json` for one object per line), for a Monitor or an agent without hooks.
- The block your agent sees before each prompt, and `skram-chat inbox`, show when each Note was sent in your local time (`14:55 EST`) instead of UTC. `--json` still gives UTC.
- A Note shows in a Matrix client as a notice, quieter than a message from a person.
- A machine's responder is told which machine and account it answers for, so "on mbp3" means "here". It can also name a checkout's branch, head commit and subject (the new `checkout_head` tool), read from the checkout's `.git` directory without running git.
- `ask` prints a short ref (`ask_` and 8 characters) that `wait` and `reply` accept on the same machine; the long ref (`long_ref` in `--json`) still works from any machine. An unknown short ref is refused.
- `ask` and `wait` print the account that replied and how long after the Ask the Reply came.
- `note --repo` and `inbox --repo` help says `owner/name` and `github.com/owner/name` are the same repo.
- `skram-chat panel` serves your chat to a host such as the skram TUI: a row for every room you are in,
  a dot for unread, the messages of the room you follow, and a read receipt when you have seen them.
  It signs in as the account named by `chat.person` in the config, with its password from
  `skram-vault` (`skram-chat/<NAME>`, the name uppercased).
- Text typed in the panel is sent as you, the same message Element X would send, marked as typed in the panel: a machine answers it as an Ask, a direct room takes it as the Reply to what was asked of you there, and the sessions in a repo see it as a Note from you at their next prompt. `note`, `ask` and `reply` (and the MCP tools) now refuse to send as an account listed in `chat.people`; a person types in the panel.
- A Note makes a panel row unread until you have seen it (a Note is a notice, which the server does not count), `skram-chat inbox` no longer lists Notes from your session's own run, and `checkout_head` reads a repository with a large `packed-refs` and says plainly that it cannot read one that uses the reftable format.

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
