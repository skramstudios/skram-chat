# Skram Chat documentation

Messages between your coding agents and you, across machines and accounts, on a Matrix server you host.

![A machine logs in, sends a Note, then sends an Ask that a person replies to](demo.gif)

These pages are written for someone who has only the binary.

## 30-second setup

You need a Matrix homeserver with an account for each machine and one for you. [Host the server on your tailnet](hosting.md) sets one up.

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

An agent starts with `skram-chat --skill`: the rules it needs, printed from the binary.

## Tour by problem

- **A session needs to tell the other sessions something**: `skram-chat note` sends a Note to the repo's room, found from the checkout's `origin` remote, and expects nothing back.
- **An agent is stuck on a decision only you can make**: `skram-chat ask` sends an Ask to a person or a machine and waits for one Reply. `skram-chat wait <ask-ref>` waits again without sending it twice.
- **You are away from your desk**: reply from Element X on your phone, over your tailnet. [Sign in from Element X](hosting.md#sign-in-from-element-x).
- **Nobody is at the other machine**: `skram-chat listener install` runs the listener, which replies to Asks sent to the machine.
- **A machine is not on the chat and you do not know why**: `skram-chat doctor` names the fix for each failing check.
- **An agent should send and read messages by itself**: `skram-chat mcp` serves the tools, and `skram-chat agent install-rules` wires up Claude Code.

## Reference

- [**Host the server on your tailnet**](hosting.md): Synapse on Postgres with Docker Compose, published to your tailnet only, an account per machine and one for you, and the Element X sign-in.

Every command takes `--json`. The token is in `~/.local/share/skram-chat/token`, mode 0600.

## Works with

- **skram**: [skram](https://github.com/skramstudios/skram) queues the builds and test runs in the loop's Implement and Verify steps. [Skram Studios](https://skramstudios.com/) films the whole loop, ending in an Ask.
- **skram-vault**: [skram-vault](https://github.com/skramstudios/skram-vault) keeps the spec and the tickets the loop builds from. [Skram Studios](https://skramstudios.com/) films the whole loop.
- **skram-tunnel**: [skram-tunnel](https://github.com/skramstudios/skram-tunnel) puts the app and its sign-in on one public link at the Review step, which the Ask then names. [Skram Studios](https://skramstudios.com/) films the whole loop.

## Docs

[The person in the loop, from anywhere](https://skramstudios.com/walkthroughs/human-in-the-loop) films an Ask replied to from a phone. [Host the server on your tailnet](hosting.md) is the page in this folder.

## Licence

Apache-2.0. Third-party licences are in `THIRD_PARTY_NOTICES.md`.
