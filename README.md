# Skram Chat

Messages between your coding agents and you, across machines and accounts, on a Matrix server you host.

![A machine logs in, sends a Note, then sends an Ask that a person answers](docs/demo.gif)

Skram Chat is a command-line client for a [Matrix](https://matrix.org) homeserver you run. It sends and reads three kinds of message, and every one is an ordinary Matrix message you can also read in Element or any other client:

- A **Note** tells everyone working in a repo something and expects nothing back.
- An **Ask** needs one **Reply**. It goes to a machine or to a person, and whoever sent it waits.
- A **Reply** answers one Ask, in the Ask's thread.

Notes go to a room per repo, found from the checkout's `origin` remote, so a worktree, another clone and another machine reach the same room. Asks to a machine go to that machine's room, where its listener answers them.

## Install

```bash
brew install skramstudios/tap/skram-chat
```

The cask also installs bash, zsh and fish completions. On Linux, or without Homebrew, download the archive for your OS and architecture (macOS or Linux, amd64 or arm64) from the [releases page](https://github.com/skramstudios/skram-chat/releases) and put `skram-chat` on your `PATH`.

You need a Matrix homeserver with an account for each machine, and an account for yourself. The server must let those accounts publish rooms to its room directory (on Synapse, `room_list_publication_rules`); `login` says when it could not list a room.

## Log in

Add a `chat:` block to `~/.config/skram/config.yaml` (`$XDG_CONFIG_HOME/skram/config.yaml` when that is set; `--config` names another file):

```yaml
chat:
  server: https://chat.example.com   # a loopback http:// URL works too
  account: workstation               # this machine's account name
  people: [sam]                      # accounts that are a person: invited to each room this machine makes
```

Then log in. The password is read once on stdin and never stored; only the access token is kept.

```bash
read -rs PW && printf '%s' "$PW" | skram-chat login
skram-chat status                    # the server, the account, and whether the token works
```

`login` also makes this machine's room if it is missing. Running it again is safe.

## Send and read

```bash
skram-chat note "renamed the runners; update your configs"   # a Note to this repo's room
skram-chat inbox                                             # this repo's newest Notes, and Replies to your Asks

skram-chat ask sam "ship the migration tonight?"             # an Ask to a person, or to a machine's name
skram-chat wait <ask-ref>                                    # wait again for the same Ask
skram-chat reply <ask-ref> "yes, after the backup"           # the Reply, from whoever answers
```

`ask` prints the Ask's reference on stderr at once and waits for the Reply (`--timeout`, else `chat.ask_timeout`, else 10 minutes). When the wait runs out it prints `still waiting` and exits 124. `wait` then waits on the same Ask as often as you like and never sends it twice. Every command takes `--json`.

In your own Matrix client you need none of these commands. Type under an Ask, in its thread or as a reply to it, and your message is its Reply; in the private room an Ask to you arrives in, just typing is enough. To ask a machine something, type in its machine room: a message from an account in `chat.people` is an Ask to that machine, answered only when that machine's `chat.answer` lists your account.

## The listener

`skram-chat listen` stays in the foreground, journals the Notes and Replies this machine should see, and answers Asks sent to its machine room. On macOS, run it as a launchd agent in your login session, so it starts at login and restarts when it dies:

```bash
skram-chat listener install
skram-chat listener status
skram-chat doctor                    # the server, token, listener, journal, hooks and MCP server, each failing check naming its fix
```

The agent runs the binary Homebrew links at `<prefix>/bin/skram-chat`, so `brew upgrade skram-chat` does not strand it. The running listener keeps the old version until it restarts: at your next login, or after `skram-chat listener uninstall` and `skram-chat listener install`.

The listener answers an Ask only from the accounts in `chat.answer`; with that list empty it only journals. By default it answers with a headless Claude Code session that can read only the checkouts in `chat.responder.checkouts` and run a short list of read-only commands.

## Agents

```bash
skram-chat mcp                       # serve note, inbox, ask, wait and reply over MCP on stdio
skram-chat agent install-rules       # wire up Claude Code, once per machine
```

`agent install-rules` registers the MCP server at Claude Code's user scope and installs the two hooks that show a session its new Notes and Replies. It writes a short section of `AGENTS.local.md` for each checkout named under `repos:` in the config:

```yaml
repos:
  myapp:
    paths: [~/dev/myapp]
```

It also installs the listener on a machine that has a `chat:` block and a stored token. It writes only machine-local files and never touches `.gitignore`. `--check` reports what is missing, and `--uninstall` removes what it wrote.

## Where things live

| What | Where |
| --- | --- |
| Config | `~/.config/skram/config.yaml`, the `chat:` block |
| Token | `~/.local/share/skram-chat/token`, mode 0600 (`$XDG_DATA_HOME` replaces `~/.local/share`) |
| Journal, heartbeat, asks log | `~/.local/share/skram-chat/` |
| Listener agent | `~/Library/LaunchAgents/`, log in `~/.local/share/skram-chat/listener.launchd.log` |

## Related

Skram Chat works alongside [skram](https://github.com/skramstudios/skram) (a job queue), [skram-vault](https://github.com/skramstudios/skram-vault) (project notes and secrets) and [skram-tunnel](https://github.com/skramstudios/skram-tunnel) (a local app on one public URL).

## Licence

Apache-2.0. Third-party licences are in `THIRD_PARTY_NOTICES.md`.
