# 🏗️ Architecture — Sushi Tickets

## System Overview

Sushi Tickets consists of the Next.js dashboard in `client/` and a single Go executable in `bot_v2/`. The executable runs the HTTP API, Discord Gateway session, ticket-opening queue, and auto-close worker. The API and bot share the PostgreSQL connection pool and filesystem transcript store.

```mermaid
flowchart LR
    Vercel["Vercel · Next.js dashboard"] --> Browser
    Browser -->|HTTPS API requests| Funnel["Tailscale Funnel"]
    Funnel --> Go
    Discord["Discord · OAuth, REST, Gateway"] <-->|Login and bot events| Go
    subgraph Home["Home server"]
        Go["Go process · API, bot, and workers"]
        DB[("PostgreSQL")]
        Files["Transcript JSON, event spools, and recovery markers"]
        Go --> DB
        Go --> Files
    end
```

## Components

| Component | Responsibility |
|---|---|
| [`client/`](./client/) | Public site, login entry, server chooser at `/servers`, and per-server settings, panels, multi-panels, staff access, and transcripts. Browser requests use cookies. SWR handles read caching and revalidation, while the shared fetch client submits changes. |
| [`next-app/`](./next-app/) | Legacy Finesse Tickets transition notice with an optional outbound link. |
| [`cmd/api`](./bot_v2/cmd/api/main.go) | Loads configuration, creates a pgx pool and a file store, wires routes, starts ticket workers and the bot, then starts the HTTP listener. |
| [`internal/api`](./bot_v2/internal/api/router.go) | Registers auth, server configuration, Discord metadata, staff, panel schedules, multi-panels, transcript, and health endpoints. |
| [`internal/bot`](./bot_v2/internal/bot/bot.go) | Connects to Discord, registers Gateway event handlers, routes interactions, and starts ticket tracking and recovery. APIs for guild metadata and panel publishing share this Discord session. |
| [`internal/db`](./bot_v2/internal/db/) | Uses pgx with sqlc-generated methods and hand-written queries. |

## Authentication and Authorization

1. The browser opens `/api/auth/login` on the Go API. Go sets an OAuth state cookie and redirects to Discord.
2. Discord returns the user to `/api/auth/callback`. Go checks the state, exchanges the authorization code, fetches the user, and saves an `auth_session` row. It encrypts the Discord access token with AES-GCM using `ACCESS_TOKEN_KEY`.
3. The API sets `fns_auth` as an HTTP-only cookie containing a random session ID and sets a separate CSRF cookie. It redirects the browser to `CLIENT_ORIGIN`. Server-side sessions expire after seven days.
4. The dashboard loads `/api/auth/me` with `credentials: "include"` and keeps the returned CSRF token in memory for writes. Go loads and validates the session on protected requests.

The bot must be in the target guild. The server-scoped wrapper admits guild owners, members with Administrator or Manage Guild, and configured staff members or roles. This policy covers reads and writes, including changes to staff access. Discord-side ticket permissions are set separately when creating a channel.

- `CLIENT_ORIGIN` sets both the post-login redirect and the single allowed origin for credentialed browser requests.
- `COOKIE_SECURE=true` sets `Secure` and `SameSite=None`. The HTTP development setting uses `SameSite=Lax`.
- The server-scoped wrapper checks `X-CSRF-Token` against the CSRF cookie for `POST`, `PUT`, and `DELETE`. Those methods also support a stored response replay using `Idempotency-Key` or a derived key. Responses are recorded after the handler runs.
- The API rate limits auth endpoints by client IP and protected guild routes by user. `TRUSTED_PROXIES` controls which immediate peer addresses can supply `X-Forwarded-For`.

## Ticket Lifecycle

### Open a Ticket

1. The dashboard saves a single panel or multi-panel and publishes it through the Go API to its configured Discord channel.
2. A button or select menu picks a panel. The bot evaluates its opening windows and can collect pre-flight answers in a Discord modal.
3. The bot enqueues an opening in memory. The queue holds up to 500 jobs and runs two workers. It suppresses duplicate pending openings for the same member and guild. Pending jobs are process-local.
4. A worker checks the user's open-ticket limit, revalidates the opening window, and creates a Discord channel with permission overrides. It saves an `active_ticket` row, starts tracking, and posts the welcome message and any answers.

An unscheduled panel is available at any time. A scheduled panel requires a window whose start time has passed, whose end time is in the future, and whose early-close flag is clear. The dashboard can change a panel's windows while openings are queued. The backend reconciles queued work and rechecks the window before creating a channel.

### Close a Ticket

- The opener, configured staff, and users with qualifying guild permissions can close a ticket manually. Configurable automatic triggers cover inactivity, no response, and opener departure.
- Transcript capture is enabled by setting a transcript log channel. While enabled, the bot writes observed Discord events to a JSON Lines spool and records gaps when capture continuity is uncertain.
- When closing a ticket with capture enabled, the bot replays the spool into transcript JSON and writes transcript metadata to PostgreSQL before deleting the Discord channel. Recovery markers let it finish processing a deletion, incorporate late events, and clean up the active-ticket row. The dashboard flags incomplete capture.
- Transcript files contain message data and references to Discord attachments. The transcript viewer gets JSON through the authenticated Go API.

## Database and File Storage

| PostgreSQL tables | Data |
|---|---|
| `server_config`, `auto_close_config` | Per-guild ticket settings and automatic-close rules |
| `panel_config`, `questions_config`, `welcome_msg_config`, `multi_panel_config` | Panel definitions, questions, welcome content, and select menus |
| `panel_schedule_window` | Opening windows and early-close state |
| `authorized_members`, `authorized_roles` | Configured dashboard and ticket staff access |
| `active_ticket` | Guild, opener, channel, and creation time for open tickets |
| `transcript` | Metadata and filesystem storage key for each saved transcript |
| `auth_session`, `idempotency_key` | Sessions and stored mutation responses |
| `schema_migrations` | Migration filenames that have been applied |

The [migration runner](./bot_v2/cmd/migrate/main.go) applies [versioned migrations](./bot_v2/sql/migrations/) in filename order and records each one in the same transaction. [`schema.sql`](./bot_v2/sql/schema.sql) and [`query.sql`](./bot_v2/sql/query.sql) are the inputs to sqlc.

Transcript JSON, spools, and recovery markers live under `TRANSCRIPT_DIR`, which defaults to `/var/lib/sushi-tickets-transcripts`. The API resolves transcript content using its database storage key. A complete data backup includes both PostgreSQL and that filesystem directory.

## Production Deployment

| Surface | Production location |
|---|---|
| Dashboard | [sushi-tickets.vercel.app](https://sushi-tickets.vercel.app/) on Vercel, built from `client/` |
| Public Go API | `https://wyse-server-sushi-zq-class.tail089f83.ts.net` through Tailscale Funnel |
| Discord OAuth callback | `https://wyse-server-sushi-zq-class.tail089f83.ts.net/api/auth/callback` |
| Go API and Discord bot | Home Linux server, managed by `sushi-tickets.service` |
| PostgreSQL and transcript storage | On the home server |

Tailscale Funnel handles public HTTPS ingress for the Go API. The Go listener defaults to port `8080`. The deploy script checks port `8080` locally. The active forwarding target can be inspected on the host with `tailscale funnel status`. [Tailscale Funnel reference](https://tailscale.com/docs/reference/tailscale-cli/funnel)

Set `NEXT_PUBLIC_API_BASE` to the Funnel URL when building the production frontend. The Go API allows credentialed browser requests from `https://sushi-tickets.vercel.app` via `CLIENT_ORIGIN`. `DISCORD_REDIRECT_URL` is the public API callback shown above and must match the registration in the Discord Developer Portal. The HTTPS deployment uses `COOKIE_SECURE=true`. The [quick start](./QUICKSTART.md#configure-the-backend) lists backend configuration variables.

### Backend deploy workflow

The [GitHub Actions workflow](./.github/workflows/deploy-bot.yml) runs on the self-hosted Linux runner for pushes to `master` that touch `bot_v2/**`. It can also be dispatched manually. The [deploy script](./bot_v2/scripts/deploy.sh) updates the checkout, saves the previous binary if present, runs migrations, builds the Go executable, restarts `sushi-tickets.service`, and polls `http://localhost:8080/health`. On a failed health gate it attempts to restore the previous binary. Applied database migrations remain in place.

The workflow currently rejects a revision when its diff against its immediate parent touches `bot_v2/sql/`. The same revision still fails that check after a manual migration. Plan SQL-changing deploys with this guard in mind. `/health` checks HTTP liveness only. PostgreSQL connectivity, Discord Gateway readiness, and public Funnel reachability are outside that deployment check.
