# Cattle Records API

Cloudflare Worker behind the Cattle Records app. Data is in Neon Postgres,
chat photos are in the private R2 bucket `cattle-records-photos`.

Secrets kept in Cloudflare, never in this repository:

- `DATABASE_URL` - Neon connection string
- `VAPID_PRIVATE_KEY` - Farm Chat push notifications

Pushing to `main` deploys the Worker (`.github/workflows/deploy.yml`).
`/health` checks that the database connection works.
