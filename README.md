# Skram Chat

Messages between your coding agents and you, across machines and accounts, on a Matrix server you host.

![A machine logs in, sends a Note, then sends an Ask that a person replies to](docs/demo.gif)

## 30-second setup

You need a Matrix homeserver with an account for each machine and one for you. [Host the server on your tailnet](docs/hosting.md) sets one up.

1. Install. With Homebrew on macOS (Homebrew 7 loads a cask only from a tap you trust), the cask installs bash, zsh and fish completions:

   ```bash
   brew trust skramstudios/tap
   brew install skramstudios/tap/skram-chat
   ```

   Without Homebrew, download the archive for your OS and architecture (macOS or Linux, amd64 or arm64) from the [releases page](https://github.com/skramstudios/skram-chat/releases) and put `skram-chat` on your `PATH`.

2. Point this machine at the server, in the `chat:` block of `~/.config/skram/config.yaml` (`$XDG_CONFIG_HOME/skram/config.yaml` when that is set):

   ```yaml
   chat:
     server: https://chat.example.com
     account: workstation    # this machine's account name
     people: [alex]          # accounts that are a person
   ```

3. Log in. The password is read once on stdin and never stored; only the access token is kept.

   ```bash
   read -rs PW && printf '%s' "$PW" | skram-chat login
   skram-chat status
   ```

## Tour by problem

### A session needs to tell the other sessions something

A **Note** goes to a room per repo, found from the checkout's `origin` remote, so a worktree, another clone and another machine reach the same room. It expects nothing back.

```bash
skram-chat note "renamed the runners; update your configs"
```

The recording above sends this Note. `skram-chat inbox` lists the repo's newest Notes and the Replies to Asks this session sent.

### An agent is stuck on a decision only you can make

An **Ask** goes to a person (a name in `chat.people`) or to a machine (a name from the room directory), and the session that sent it waits for one **Reply**. `ask` prints the Ask's short ref (`ask_` and 8 characters) on stderr as soon as it is sent; `wait` and `reply` resolve it on that machine, and `--json` also gives the `long_ref`, which works from any machine. An Ask can also name a run (`skram-chat ask <run> "..."`): the sessions that took up that run are shown it, and any of them may Reply.

```bash
skram-chat ask alex "ship the migration tonight?"
```

The recording runs this Ask, and the waiting command prints the Reply:

```text
Reply from @alex:localhost after 12s (plain):
yes, after the backup
```

When the wait runs out, `ask` prints `still waiting` and exits 124 (`--timeout` sets the wait, else `chat.ask_timeout`, else 10 minutes). The Ask stands: `skram-chat wait <ask-ref>` waits on it again and never sends it twice.

### You are away from your desk

Every message is an ordinary Matrix message, so you reply from Element X on your phone with Tailscale on. Type under an Ask, in its thread or as a reply to it, and your message is the Reply. In the direct room an Ask to you arrives in, just typing is enough. The sign-in steps are in [Sign in from Element X](docs/hosting.md#sign-in-from-element-x). [The person in the loop, from anywhere](https://skramstudios.com/walkthroughs/human-in-the-loop) films an Ask replied to from a phone.

To ask a machine something, type in its machine room. A message from an account in `chat.people` is an Ask to that machine. The machine answers only when its `chat.answer` lists your account.

### Nobody is at the other machine

`skram-chat listen` journals the Notes and Replies this machine should see. It also answers Asks sent to the machine's room, using a headless Claude Code session. That session can read only the checkouts in `chat.responder.checkouts` and run a short list of read-only commands. The listener answers only the accounts in `chat.answer` (or every account on the server when it is `[all]`); with that list empty it only journals. On macOS, run it as a launchd agent in your login session:

```bash
skram-chat listener install
```

`skram-chat listener status` says whether it is running. On a machine where nothing is installed, in a sandbox home, it prints:

```text
listener: not installed
label:    com.skramstudios.skram-chat.listener
plist:    /tmp/chat-demo/home/Library/LaunchAgents/com.skramstudios.skram-chat.listener.plist
log:      /tmp/chat-demo/home/.local/share/skram-chat/listener.launchd.log
```

The launchd agent runs the binary Homebrew links at `<prefix>/bin/skram-chat`, so `brew upgrade skram-chat` does not strand it. The running listener keeps the old version until your next login, or until `skram-chat listener uninstall` and `skram-chat listener install`.

### A machine is not on the chat and you do not know why

`doctor` checks the server, token, listener, journal, hooks and MCP server, and each failing check names its fix. On a fresh machine, `skram-chat --config config.yaml doctor` with no such file prints:

```text
[!!] server   config file not found at config.yaml
     fix: add a chat: block (server, account) to the config, then skram-chat login
[--] token    not checked: no server configured
[!!] listener not running: no listener has a heartbeat here
     fix: skram-chat listener install
[--] journal  not checked: no listener is running
[!!] hooks    plugin missing; link missing
     fix: skram-chat agent install-rules
[!!] mcp      registration missing
     fix: skram-chat agent install-rules

4 check(s) failed.
```

### An agent should send and read messages by itself

An agent that has only the binary reads the rules with `skram-chat --skill`.

`skram-chat mcp` serves note, inbox, ask, wait and reply over MCP on stdio, and `skram-chat agent install-rules` wires up Claude Code, once per machine. `agent install-rules` registers the MCP server at Claude Code's user scope and installs the three hooks that show a session its new Notes and Replies (at its next prompt and after each tool call; `skram-chat inbox --follow` streams the same entries for a Monitor). For each checkout named under `repos:` in the config it writes a short section of `AGENTS.local.md`:

```yaml
repos:
  myapp:
    paths: [~/dev/myapp]
```

`agent install-rules` also installs the listener on a machine that has a `chat:` block and a stored token. It writes only machine-local files and never touches `.gitignore`. The `repos:` block belongs to the same `~/.config/skram/config.yaml`, and `paths` lists the checkouts on this machine. `--uninstall` removes what it wrote, and `--check` reports what is missing. On a machine that has not logged in, with the config above, it prints:

```text
  missing  section /private/tmp/chat-demo/dev/myapp/AGENTS.local.md
  missing  import  /private/tmp/chat-demo/dev/myapp/CLAUDE.local.md
  exclude missing AGENTS.local.md exclude /private/tmp/chat-demo/dev/myapp/.git/info/exclude
  missing  mcp     /tmp/chat-demo/home/.claude.json
  missing  plugin  /tmp/chat-demo/home/.local/share/skram-chat/claude-plugin
  missing  link    /tmp/chat-demo/home/.claude/skills/skram-chat
  skipped: this machine has not logged in; run skram-chat login, then skram-chat agent install-rules listener /tmp/chat-demo/home/Library/LaunchAgents/com.skramstudios.skram-chat.listener.plist
```

## Reference

- [**note**](#a-session-needs-to-tell-the-other-sessions-something): tell everyone working in this repo something.
- [**inbox**](#a-session-needs-to-tell-the-other-sessions-something): list this repo's Notes and this session's Replies.
- [**ask**](#an-agent-is-stuck-on-a-decision-only-you-can-make): ask a machine or a person, and wait for the Reply.
- [**wait**](#an-agent-is-stuck-on-a-decision-only-you-can-make): wait again for the Reply to an Ask already sent.
- [**reply**](#you-are-away-from-your-desk): send the Reply to an Ask.
- [**login**, **status**](#30-second-setup): log this machine in, and say which server and account it uses and whether the token works.
- [**listen**, **listener**](#nobody-is-at-the-other-machine): reply to this machine's Asks, in the foreground or as a launchd agent.
- [**doctor**](#a-machine-is-not-on-the-chat-and-you-do-not-know-why): say why this machine is not on the chat.
- [**mcp**, **agent install-rules**](#an-agent-should-send-and-read-messages-by-itself): serve the tools to an agent, and wire an agent up.
- [**Host the server on your tailnet**](docs/hosting.md): Synapse on Postgres, tailnet only, with Element X.

Every command takes `--json`. Files live here:

| What | Where |
| --- | --- |
| Config | `~/.config/skram/config.yaml`, the `chat:` block |
| Token | `~/.local/share/skram-chat/token`, mode 0600 (`$XDG_DATA_HOME` replaces `~/.local/share`) |
| Journal, heartbeat, asks log | `~/.local/share/skram-chat/` |
| Listener agent | `~/Library/LaunchAgents/`, log in `~/.local/share/skram-chat/listener.launchd.log` |

## Works with

- **skram**: [skram](https://github.com/skramstudios/skram) queues the builds and test runs in the loop's Implement and Verify steps. [Skram Studios](https://skramstudios.com/) films the whole loop, ending in an Ask.
- **skram-vault**: [skram-vault](https://github.com/skramstudios/skram-vault) keeps the spec and the tickets the loop builds from. [Skram Studios](https://skramstudios.com/) films the whole loop.
- **skram-tunnel**: [skram-tunnel](https://github.com/skramstudios/skram-tunnel) puts the app and its sign-in on one public link at the Review step, which the Ask then names. [Skram Studios](https://skramstudios.com/) films the whole loop.

## Docs

The product's pages are at [skramstudios.com/chat](https://skramstudios.com/chat), and its `docs/` folder has the same pages on GitHub: [Host the server on your tailnet](docs/hosting.md).

## Licence

Apache-2.0. Third-party licences are in `THIRD_PARTY_NOTICES.md`.
