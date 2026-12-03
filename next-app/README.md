# Finesse Tickets Transition Notice (`next-app/`)

This standalone Next.js app shows the old Finesse Tickets migration notice. The page displays a link to Sushi Tickets when `NEXT_PUBLIC_REDIRECT_URL` is set. Visitors follow the link manually.

The active Sushi Tickets dashboard lives in [`client/`](../client/) and is deployed at [sushi-tickets.vercel.app](https://sushi-tickets.vercel.app/).

## Run the Notice Locally

Create `next-app/.env.local` with the destination URL.

```dotenv
NEXT_PUBLIC_REDIRECT_URL=https://sushi-tickets.vercel.app/
```

From `next-app/`, install dependencies and start the development server.

```bash
npm ci
npm run dev
```

Open [the local page](http://localhost:3000/). This notice uses no API or database.
