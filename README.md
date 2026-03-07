# DeployWise — Bun + Hono Template

A lightweight API starter using Bun and Hono, pre-configured for one-click deployment to your VPS with [DeployWise](https://deploywise.dev).

## What's Included

- Bun runtime for fast execution
- Hono web framework (ultrafast, lightweight)
- TypeScript configured
- Optimized for PM2 deployment

## Quick Start

```bash
bun install
bun run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Deploy with DeployWise

1. Push this repo to GitHub
2. Open [deploywise.dev/dashboard](https://deploywise.dev/dashboard)
3. Add your VPS → Create a project → Select this repo
4. Set start command to `bun src/index.ts`
5. Click **Deploy**

DeployWise starts your app with PM2, configures Nginx reverse proxy, and issues a free SSL certificate.

## Project Structure

```
├── src/
│   └── index.ts      # Hono app entry point
├── tsconfig.json      # TypeScript config
└── package.json
```

## Learn More

- [DeployWise Docs](https://deploywise.dev/docs)
- [Hono Documentation](https://hono.dev)
- [Bun Documentation](https://bun.sh/docs)

---

Deployed with [DeployWise](https://deploywise.dev) — free, open source.
