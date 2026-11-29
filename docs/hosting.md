# Host the server on your tailnet

Skram Chat needs a Matrix homeserver that only you can reach. This page runs [Synapse](https://element-hq.github.io/synapse/) on Postgres with Docker Compose on one machine, publishes it to your tailnet (see [What is a tailnet?](https://tailscale.com/kb/1136/tailnet)) with `tailscale serve`, and makes an account for each machine and one for you. Then you sign in from Element X on your phone. Nothing is published to the internet, and the server does not federate.

You need:

- Docker with Compose, and Tailscale signed in, on the machine that hosts the server (`studio` below).
- [Enabling HTTPS](https://tailscale.com/kb/1153/enabling-https) done for your tailnet, which `tailscale serve --https` requires.
- `skram-chat` installed on each machine that will send messages ([Set up in 30 seconds](../README.md#set-up-in-30-seconds)).

Every machine and the phone must be on the same tailnet. The names below are placeholders: `studio` hosts the server, `laptop` is a second machine, and `sam` is you.

## Set up the server directory

Pick a directory on `studio` that holds the server's files and keep it private. The server name is the machine's MagicDNS name (`tailscale status --json` shows it as `Self.DNSName`, without the trailing dot), and the port is any free port on the tailnet side. Wherever `<port>` appears below, write the value you give `PORT`.

```bash
mkdir -p ~/skram-chat-server/data ~/skram-chat-server/config && cd ~/skram-chat-server
export SERVER_NAME=<magicdns-name>   # for example studio.<tailnet>.ts.net
export PORT=8448
```

The database password and the user the containers run as go in `.env`, which Compose reads:

```bash
umask 077
cat > .env <<EOF
DB_PASSWORD=$(openssl rand -base64 24 | tr -d '/+=' | cut -c1-24)
SYNAPSE_UID=$(id -u)
SYNAPSE_GID=$(id -g)
EOF
```

Write `compose.yaml`. Synapse listens on the loopback address only; `tailscale serve` is the one way in. Postgres sits on a network with no route out.

```bash
cat > compose.yaml <<'EOF'
name: skram-chat-server

services:
  postgres:
    image: postgres:16.11
    restart: unless-stopped
    environment:
      POSTGRES_USER: synapse
      POSTGRES_DB: synapse
      POSTGRES_PASSWORD: ${DB_PASSWORD:?}
      # Synapse refuses a database that is not UTF8 with the C collation.
      POSTGRES_INITDB_ARGS: --encoding=UTF8 --lc-collate=C --lc-ctype=C
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U synapse -d synapse"]
      interval: 5s
      timeout: 5s
      retries: 12
      start_period: 10s

  synapse:
    image: matrixdotorg/synapse:v1.165.0
    restart: unless-stopped
    user: "${SYNAPSE_UID:?}:${SYNAPSE_GID:?}"
    depends_on:
      postgres:
        condition: service_healthy
    # Synapse merges several config files, a later file winning per top-level key.
    entrypoint:
      - python
      - -m
      - synapse.app.homeserver
      - --config-path=/data/homeserver.yaml
      - --config-path=/config/overrides.yaml
    ports:
      - "127.0.0.1:8008:8008"
    volumes:
      - ./data:/data
      - ./config:/config:ro
    networks:
      - default
      - backend
    healthcheck:
      test: ["CMD", "curl", "-fsS", "http://localhost:8008/health"]
      interval: 10s
      timeout: 5s
      retries: 6
      start_period: 20s

networks:
  backend:
    internal: true

volumes:
  postgres-data:
EOF
```

## Configure Synapse

Have Synapse write its own `homeserver.yaml` and signing key into `data/`, then write the settings that make it a private chat server in `config/overrides.yaml`:

```bash
docker compose run --rm --no-deps --entrypoint /start.py \
  -e SYNAPSE_SERVER_NAME="$SERVER_NAME" -e SYNAPSE_REPORT_STATS=no synapse generate

set -a; . ./.env; set +a
cat > config/overrides.yaml <<EOF
public_baseurl: "https://$SERVER_NAME:$PORT/"

# Accounts are made below by you, never by sign-up, and there is no federation.
enable_registration: false
federation_domain_whitelist: []
report_stats: false

database:
  name: psycopg2
  args:
    user: synapse
    password: "$DB_PASSWORD"
    database: synapse
    host: postgres
    cp_min: 5
    cp_max: 10

# Replaces the generated listener: clients only, behind tailscale serve.
listeners:
  - port: 8008
    tls: false
    type: http
    x_forwarded: true
    bind_addresses: ['::']
    resources:
      - names: [client]
        compress: false

# Machine rooms must be in the room directory, and since Synapse 1.126 a room
# made by an ordinary account stays unlisted unless a rule allows it.
room_list_publication_rules:
  - action: allow
EOF
```

`room_list_publication_rules` is what lets `skram-chat login` list a machine's room. Without it `login` says it could not.

## Start it and publish it to the tailnet

```bash
docker compose up -d --wait                     # returns once both containers are healthy
curl -fsS http://127.0.0.1:8008/health          # OK once Synapse is up
tailscale serve --bg --https="$PORT" http://127.0.0.1:8008
curl -fsS "https://$SERVER_NAME:$PORT/_matrix/client/versions"
```

The last request, run from any machine on the tailnet, should list the server's Matrix versions. To take the server off the tailnet, run `tailscale serve --https="$PORT" off`; `docker compose down` stops the containers and keeps the accounts and rooms in `data/` and the `postgres-data` volume.

## Make the accounts

Make one account for each machine that sends messages, and one for you. Each command reads the password from the terminal and passes it on stdin, so it is on no command line. Use the same passwords when you log in below.

```bash
for name in studio laptop; do
  read -rs -p "password for $name: " PW; echo
  printf '%s' "$PW" | docker compose exec -T synapse register_new_matrix_user \
    -c /data/homeserver.yaml -u "$name" --password-file /dev/stdin --no-admin http://localhost:8008
done
read -rs -p "password for sam: " PW; echo
printf '%s' "$PW" | docker compose exec -T synapse register_new_matrix_user \
  -c /data/homeserver.yaml -u sam --password-file /dev/stdin --no-admin http://localhost:8008
```

An account is `@name:<magicdns-name>`. The machine accounts are what agents on `studio` and `laptop` send as; `sam` is you, in Element X.

## Point each machine at it

On each machine, add a `chat:` block to `~/.config/skram/config.yaml`, with that machine's own account name. This is `laptop`:

```yaml
chat:
  server: https://<magicdns-name>:<port>
  account: laptop
  people: [sam]
```

`people` lists the accounts that are a person: each is invited to the room the machine makes. Log in, then install the listener and the agent wiring and check the result:

```bash
read -rs PW && printf '%s' "$PW" | skram-chat login
skram-chat status
skram-chat listener install      # macOS; on another OS run `skram-chat listen` in a terminal that stays open
skram-chat agent install-rules
skram-chat doctor
```

`doctor` exits 0 when the server answers, the token is good, the listener is running and the journal is fresh, and the hooks and the MCP server are installed; each failing check names its fix. The listener check passes while `skram-chat listen` is running. `agent install-rules` needs Claude Code installed. Repeat on `studio` with `account: studio`.

## Sign in from Element X

1. Install the Tailscale app on the phone and sign in to the same tailnet. The phone reaches the server only while Tailscale is on.
2. Install Element X, choose to sign in with another server, and enter `https://<magicdns-name>:<port>`.
3. Sign in as `sam` with the password you chose.

Element X needs no other setup: Synapse answers sliding sync natively. The machine rooms (`laptop`, `studio`) are in the room directory, and `sam` was invited to each one `login` made. An Ask to you arrives in your direct room with the machine; type under it, in its thread or as a reply, and your message is the Reply. Push notifications work with the server on the tailnet only, because the phone fetches each message from the server itself; the message text shows only while Tailscale is on.
