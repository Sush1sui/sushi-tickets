# 🍣 Sushi Tickets — Discord Ticket System

<div align="center">

![Personal Project](https://img.shields.io/badge/Personal-Portfolio%20Project-blueviolet?style=for-the-badge)
![Discord Bot](https://img.shields.io/badge/Discord-Bot-5865F2?style=for-the-badge&logo=discord&logoColor=white)
![Go](https://img.shields.io/badge/Go-1.25-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=next.js&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)

_A Discord ticket management system with customizable panels, scheduled openings, and a web dashboard._

**Personal portfolio project showcasing full-stack development.**

[Live Dashboard](https://sushi-tickets.vercel.app) • [Features](#-features) • [Architecture](#-architecture) • [Quick Start](./QUICKSTART.md) • [API](#-api-reference)

</div>

## 🌟 Overview

Sushi Tickets combines a self-hosted Go API and Discord bot with a Next.js dashboard. The Go backend handles Discord OAuth, ticket events, and transcript storage. The browser uses the Go API to manage server settings and read saved transcripts.

## ✨ Features

- Open Discord tickets with panel buttons or multi-panel select menus.
- Configure panel embeds, button styles, welcome messages, role mentions, and pre-flight questions.
- Set ticket limits per member, channel naming styles, and opening windows per panel.
- Close tickets manually or automatically after inactivity, no response, or the opener leaving.
- Capture ticket messages when transcript logging is enabled, then browse saved transcripts in the dashboard.
- Manage server settings, panels, and staff access with Discord OAuth.

## 🛠 Tech Stack

| Component | Stack |
|---|---|
| Backend | Go 1.25.5, DiscordGo, and `net/http` |
| Data | PostgreSQL with pgx and sqlc, plus filesystem storage for transcript content |
| Dashboard | Next.js 16, React 19, TypeScript, Tailwind CSS v4, Radix UI, and SWR |
| Production | Vercel for `client/`, Tailscale Funnel for public API traffic, and systemd for the Go service on the home server |

## 🏗 Architecture

Vercel serves the dashboard. The browser calls the Go API over Tailscale Funnel. The Go API and Discord bot run in one process on the home server, alongside PostgreSQL and filesystem-backed transcript storage. The [architecture guide](./ARCHITECTURE.md) covers production routing, auth, persistence, and deployment.

| Path | Purpose |
|---|---|
| [`bot_v2/cmd/api/`](./bot_v2/cmd/api/) | Go API and Discord bot entry point |
| [`bot_v2/cmd/migrate/`](./bot_v2/cmd/migrate/) | PostgreSQL migration runner |
| [`bot_v2/internal/`](./bot_v2/internal/) | API handlers, bot event handlers, PostgreSQL queries, and transcript storage |
| [`bot_v2/sql/`](./bot_v2/sql/) | sqlc schema and queries, plus versioned migrations |
| [`client/`](./client/) | Active Next.js frontend and server dashboard |
| [`next-app/`](./next-app/) | Legacy Finesse Tickets transition notice |
| [`docs/screenshots/`](./docs/screenshots/) | Project screenshots |

## 🚀 Run Locally

Use Go 1.25.5 or later, Node.js 20.9 or later, a PostgreSQL database, and a Discord application. The [quick start](./QUICKSTART.md) covers the OAuth callback, environment settings, migrations, and starting both apps.

## 📡 API Reference

The local API defaults to `http://localhost:8080`. The [production configuration](./ARCHITECTURE.md#production-deployment) lists the public API base. All `/api/servers/*` and `/api/config/*` routes require a valid session and access to the target server. For `POST`, `PUT`, and `DELETE` on those routes, send the `X-CSRF-Token` returned by `/api/auth/me`. The API also accepts an `Idempotency-Key` on these mutations.

### Auth

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/auth/login` | Start Discord OAuth |
| `GET` | `/api/auth/callback` | Complete OAuth and set session cookies |
| `GET` | `/api/auth/me` | Get the current user and CSRF token |
| `GET` | `/api/auth/servers` | List the user's servers where the bot is installed and the user has dashboard access |
| `POST` | `/api/auth/logout` | Delete the current session and clear its cookies |

### Server Config

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/config/{server_id}` | Get server ticket settings and auto-close configuration |
| `PUT` | `/api/config/{server_id}` | Update server ticket settings and auto-close configuration |
| `GET` | `/api/servers/{server_id}/meta` | Get roles, channels, and categories |
| `GET` | `/api/servers/{server_id}/meta/roles` | List server roles |
| `GET` | `/api/servers/{server_id}/meta/channels` | List server channels |
| `GET` | `/api/servers/{server_id}/meta/categories` | List channel categories |
| `GET` | `/api/servers/{server_id}/meta/emojis` | List custom emojis |
| `GET` | `/api/servers/{server_id}/staff` | Get configured staff members and roles |
| `PUT` | `/api/servers/{server_id}/staff` | Replace configured staff members and roles |

### Panels

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/servers/{server_id}/panels` | List panels |
| `POST` | `/api/servers/{server_id}/panels` | Create a panel |
| `GET` | `/api/servers/{server_id}/panels/{panel_id}` | Get panel details |
| `PUT` | `/api/servers/{server_id}/panels/{panel_id}` | Update a panel |
| `DELETE` | `/api/servers/{server_id}/panels/{panel_id}` | Delete a panel |
| `POST` | `/api/servers/{server_id}/panels/{panel_id}/send` | Send a panel to its configured Discord channel |

### Schedule Windows

Times are Unix seconds. A panel without schedule windows accepts openings at any time. With windows configured, an opening must fall inside a window that has started, has yet to end, and remains open.

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/servers/{server_id}/panels/{panel_id}/schedule` | List a panel's schedule windows |
| `POST` | `/api/servers/{server_id}/panels/{panel_id}/schedule` | Create a schedule window |
| `PUT` | `/api/servers/{server_id}/panels/{panel_id}/schedule/{window_id}` | Update a schedule window |
| `DELETE` | `/api/servers/{server_id}/panels/{panel_id}/schedule/{window_id}` | Delete a schedule window |
| `POST` | `/api/servers/{server_id}/panels/{panel_id}/schedule/{window_id}/close` | Close a window early |
| `POST` | `/api/servers/{server_id}/panels/{panel_id}/schedule/{window_id}/open` | Clear the early-close flag |

### Multi-Panels

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/servers/{server_id}/multi-panels` | List multi-panels |
| `POST` | `/api/servers/{server_id}/multi-panels` | Create a multi-panel |
| `GET` | `/api/servers/{server_id}/multi-panels/{multi_panel_id}` | Get multi-panel details |
| `PUT` | `/api/servers/{server_id}/multi-panels/{multi_panel_id}` | Update a multi-panel |
| `DELETE` | `/api/servers/{server_id}/multi-panels/{multi_panel_id}` | Delete a multi-panel |
| `POST` | `/api/servers/{server_id}/multi-panels/{multi_panel_id}/send` | Send a multi-panel to its configured Discord channel |

### Transcripts

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/servers/{server_id}/transcripts` | List transcripts with `page` and `limit` pagination |
| `GET` | `/api/servers/{server_id}/transcripts/{transcript_id}` | Get transcript metadata |
| `GET` | `/api/servers/{server_id}/transcripts/{transcript_id}/content` | Read transcript JSON from the backend filesystem |

### Health

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Check that the HTTP API responds |

## 📝 License

MIT License. See [LICENSE](./LICENSE).

## 📞 Contact

Built by [Sush1sui](https://github.com/Sush1sui). See the [project repository](https://github.com/Sush1sui/sushi-tickets).
