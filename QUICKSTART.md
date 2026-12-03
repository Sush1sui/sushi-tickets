# ⚡ Quick Start Guide — Sushi Tickets

This guide starts the Go API, Discord bot, and Next.js dashboard on your development machine. See the [architecture guide](./ARCHITECTURE.md#production-deployment) for the live deployment.

## Prerequisites

- Git, Go 1.25.5 or later, and Node.js 20.9 or later.
- A running PostgreSQL instance, a database, and a role that can create and modify the application's tables in that database.
- A Discord application with a bot, plus a Discord server you can use for testing.

```bash
git clone https://github.com/Sush1sui/sushi-tickets.git
cd sushi-tickets
```

## Configure the Discord Application

1. Open the [Discord Developer Portal](https://discord.com/developers/applications), create an application, and copy its client ID and client secret.
2. In the application's **Bot** settings, copy the bot token and enable **Presence**, **Server Members**, and **Message Content** privileged gateway intents.
3. In the application's OAuth2 settings, register `http://localhost:8080/api/auth/callback` as a redirect URL.
4. Invite the bot to your test server with the `bot` and `applications.commands` scopes. Give it access to the panel and transcript log channels and the ticket category. It needs permissions for the operations you enable, such as viewing channels, sending messages, embedding links, reading message history, and creating and deleting ticket channels.

## Prepare PostgreSQL

If you already have a development database and role, use their connection details. For a fresh local database, connect to PostgreSQL as an administrator and run the following SQL. Replace the example password with your own.

```sql
CREATE ROLE sushi_user LOGIN PASSWORD 'your_password';
CREATE DATABASE sushi_tickets OWNER sushi_user;
```

## Configure the Backend

Create `bot_v2/.env` with these local development settings. Replace the example credentials and transcript path with your own. Use the same hostname throughout the local OAuth and frontend setup.

```dotenv
PORT=8080
DATABASE_URL=postgresql://sushi_user:your_password@localhost:5432/sushi_tickets?sslmode=disable
BOT_TOKEN=your_discord_bot_token
DISCORD_CLIENT_ID=your_discord_client_id
DISCORD_CLIENT_SECRET=your_discord_client_secret
DISCORD_REDIRECT_URL=http://localhost:8080/api/auth/callback
CLIENT_ORIGIN=http://localhost:3000
COOKIE_SECURE=false
ACCESS_TOKEN_KEY=your_base64_key
TRANSCRIPT_DIR=/absolute/path/to/sushi-transcripts
```

The sample connection uses loopback PostgreSQL without TLS. Use the connection settings appropriate for your database. `ACCESS_TOKEN_KEY` must be a base64-encoded 32-byte value. One way to generate it is `openssl rand -base64 32`. Keep backend credentials out of Git.

`TRANSCRIPT_DIR` must be writable by the process. Choose a directory outside the repository for ticket data. On Windows, an absolute path can use forward slashes, such as `C:/sushi-data/transcripts`. If omitted, the backend uses `/var/lib/sushi-tickets-transcripts`.

| Optional setting | Default and behavior |
|---|---|
| `PORT` | `8080` |
| `TRANSCRIPT_DIR` | `/var/lib/sushi-tickets-transcripts` |
| `COOKIE_SECURE` | `false` for HTTP development. Use `true` for the cross-site HTTPS deployment. |
| `TRUSTED_PROXIES` | `127.0.0.1,::1`. Accepts comma-separated immediate peer IP addresses. |
| `PG_MAX_CONNS` | `4` |
| `PG_MIN_CONNS` | `0` |
| `PG_MAX_CONN_IDLE` | `5m` |
| `PG_MAX_CONN_LIFETIME` | `30m` |
| `PG_HEALTHCHECK_PERIOD` | `1m` |

## Configure the Dashboard

Create `client/.env.local` with the local API URL and the same Discord application ID. See the [dashboard README](./client/README.md#environment-variables) for optional settings.

```dotenv
NEXT_PUBLIC_API_BASE=http://localhost:8080
NEXT_PUBLIC_DISCORD_CLIENT_ID=your_discord_client_id
```

## Start the Application

From the repository root, open a terminal for the API and bot. The migration command also reads `bot_v2/.env`, so configure it first.

```bash
cd bot_v2
go run ./cmd/migrate
go run ./cmd/api
```

In another terminal at the repository root, install and start the dashboard.

```bash
cd client
npm ci
npm run dev
```

Open [the local dashboard](http://localhost:3000/) and log in with Discord. Open the server chooser, select your test server, and create a panel. Use **Send Panel** to publish it to Discord, then try opening a ticket using its button.

## Troubleshooting

- **Backend fails to start** — Check that the required environment variables are set, the transcript directory is writable, the bot token is valid, and the application's privileged intents are enabled.
- **Database operations fail** — Check the PostgreSQL connection and permissions, then run `go run ./cmd/migrate` from `bot_v2/` to apply pending migrations.
- **Login or session requests fail** — Match `DISCORD_REDIRECT_URL` to the Discord registration and `CLIENT_ORIGIN` to the frontend origin, including scheme and port. Use the same development hostname on both sides.
- **A server is missing from the dashboard** — Confirm the bot has joined it and that your account has guild management permissions or access through configured staff membership or roles.
- **A panel or ticket fails in Discord** — Check that the destination channel or category exists and that the bot has the relevant permissions there.
- **A transcript is missing** — Set a transcript log channel in the server settings, verify write access to `TRANSCRIPT_DIR`, and check backend logs for capture or finalization errors.
- **The health route responds but a feature fails** — `/health` reports HTTP liveness. Check PostgreSQL and the Discord session independently.
