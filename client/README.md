# Sushi Tickets — Dashboard (`client/`)

This Next.js 16 app serves the Sushi Tickets public site and administrative dashboard. The browser communicates directly with the `bot_v2` Go API, which handles Discord OAuth and sessions.

## Tech Stack

- Next.js 16 with App Router, React 19, and TypeScript 5.
- Tailwind CSS v4, Shadcn UI, and Radix UI.
- SWR for read caching and revalidation, plus a shared fetch client for writes.
- Lucide React for icons.

## Environment Variables

For local development, create `.env.local` in this directory. Use the API URL and Discord application ID from your [backend setup](../QUICKSTART.md#configure-the-backend).

```dotenv
NEXT_PUBLIC_API_BASE=http://localhost:8080
NEXT_PUBLIC_DISCORD_CLIENT_ID=your_discord_client_id
```

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_API_BASE` | Base URL used for browser requests to the Go API. `NEXT_PUBLIC_API_BASE_URL` is a fallback when this variable is unset. |
| `NEXT_PUBLIC_DISCORD_CLIENT_ID` | Discord application ID used to build the bot invite link. |
| `NEXT_PUBLIC_SITE_URL` | Base URL for site metadata and the sitemap. The code defaults to `https://sushitickets.app`. |
| `NEXT_PUBLIC_SUPPORT_DISCORD_URL` | Optional support invite shown in the footer and legal pages. |

## Development

Run these commands from `client/` with Node.js 20.9 or later.

```bash
npm ci
npm run dev
```

Open [the local dashboard](http://localhost:3000/).

## Production Build

The [production dashboard](https://sushi-tickets.vercel.app/) is deployed on Vercel from `client/`. Its API base is the Tailscale Funnel URL documented in the [production architecture](../ARCHITECTURE.md#production-deployment). Configure the public variables before building. The Go backend's `CLIENT_ORIGIN` must match the dashboard's browser origin.

To build and serve the dashboard locally, use the following commands.

```bash
npm run build
npm start
```

## Request Flow

- Browser API requests include session cookies using `credentials: "include"`.
- The root layout provides auth state from `/api/auth/me`. The shared fetch client uses the returned CSRF token and sends an idempotency key for writes.
- The home page introduces the product. Login opens the Go API's Discord OAuth flow, and `/servers` lists the guilds the signed-in user can access.

## Structure

```text
app/
├── page.tsx              # Public landing page
├── layout.tsx            # Root layout and auth provider
├── privacy/              # Privacy policy
├── terms/                # Terms of service
└── servers/
    ├── page.tsx          # Server chooser
    └── [serverId]/       # Server settings, panels, staff, and transcripts

components/               # Shared UI and forms
lib/                      # API helpers, auth state, and data hooks
```
