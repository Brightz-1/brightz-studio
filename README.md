# Brightz App

Brightz App is a Cloudflare-based AI video studio starter for web and Android packaging.

## What is included

- Responsive dark creator-studio frontend (React + TypeScript + Vite)
- Cloudflare Worker API foundation
- Cloudflare D1 initial database schema
- Cloudflare R2 binding for generated video storage
- Model catalogue placeholder and health endpoint
- Cloudflare deployment configuration

## Important: current build status

This is the **first deployable foundation**, not a finished commercial AI-video service. The interface is in preview mode. Real authentication, admin authorization, video-provider APIs, rewarded-ad verification, subscription billing, and Android packaging must be integrated and tested before accepting users or payments. The demo credit number is not a real wallet. Do not advertise generation, ads, or payments as active yet.

## Requirements

- Node.js 20 or newer
- A Cloudflare account
- A Cloudflare D1 database named `brightz-app-db`
- A Cloudflare R2 bucket named `brightz-app-videos`

## Run locally

```bash
npm install
npm run dev
```

## Prepare Cloudflare

1. In Cloudflare, create a D1 database named `brightz-app-db`.
2. Create an R2 bucket named `brightz-app-videos`.
3. Copy the D1 database ID into `wrangler.jsonc`, replacing `REPLACE_WITH_YOUR_D1_DATABASE_ID`.
4. Install dependencies and authenticate Wrangler:

```bash
npm install
npx wrangler login
```

5. Apply the database schema:

```bash
npx wrangler d1 migrations apply brightz-app-db --remote
```

6. Build and deploy:

```bash
npm run deploy
```

## Connect brightzstudio.pro

After the Worker is deployed, open Cloudflare > Workers & Pages > brightz-app > Settings > Domains & Routes and add `brightzstudio.pro` (and optionally `www.brightzstudio.pro`). Follow Cloudflare's domain verification/DNS prompts. Avoid deleting existing DNS records until you know what they do.

## GitHub Codespaces on Android

Upload/extract this project into your GitHub repository, or upload the ZIP contents through GitHub's web interface. In Codespaces, open a terminal in the project directory and run the commands above.

## Security requirements before launch

- Implement real authentication and secure sessions.
- Provision the first owner/admin through a one-time server-side bootstrap; never expose public admin registration.
- Enforce role checks on every admin API route.
- Keep all provider and payment secrets in Cloudflare Worker secrets, never in frontend code or GitHub.
- Verify payment webhooks and rewarded-ad server-side callbacks.
- Make credit changes transactional and idempotent; refund failed generations.
- Add rate limits, upload validation, moderation, cost limits, and audit logs.
- Confirm each AI provider's API availability, pricing, and commercial-use rights.
- For Android digital subscriptions/credits, review Google Play billing requirements.

## API smoke test

After deployment, visit `/api/health` on your Worker domain. It should return JSON confirming the Worker is running.
