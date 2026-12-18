# Destination App Frontend

React frontend for searching destination data across the country, tourism, earthquakes, and weather services.

## Setup

Install dependencies:

```bash
npm install
```

Start the local API server from the project root:

```bash
cd local-server
npm run dev
```

Start the frontend:

```bash
npm run dev
```

The Vite dev server proxies `/api` requests to `http://localhost:3001`.

## Cloudflare (Workers + static assets)

Cloudflare now treats static sites as **Workers with static assets** (`wrangler.toml`). You may only see **Workers** in the dashboard — that is normal; there is no separate Pages build UI on many accounts.

Live URL after deploy: **`https://ct-destination-app.<your-subdomain>.workers.dev`** (Workers → your worker → Triggers), or a custom domain you attach there.

### Option A — GitHub Actions (recommended)

Add secrets: `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`, `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`. Push to `main`; `.github/workflows/promote.yml` builds and runs `wrangler deploy` from `frontend/`.

Disable or ignore broken Cloudflare Git builds if you use Actions only.

### Option B — Cloudflare Workers Builds (dashboard)

**These values live only in Cloudflare**, not in GitHub. Open **Workers & Pages** → your Worker → **Settings** → **Builds** → edit build configuration.

| Setting | Set to | Your broken build had |
|---------|--------|------------------------|
| **Root directory** | `frontend` or `/` (repo has root `wrangler.toml` for `/`) | `/` with no root config before |
| **Build command** | `npm ci && npm run build` (if root is `frontend`), or **None** if root is `/` (then `wrangler deploy` runs `[build]` in root `wrangler.toml`) | **None** |
| **Deploy command** | `npx wrangler deploy` | **`npx wrangler preview`** ← wrong |
| **Preview command** | `npx wrangler deploy` (or disable preview builds) | defaults to `preview` |

The `name` in `wrangler.toml` must **exactly match** the Worker name in the dashboard (rename one if needed).

Environment variables: `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`.

After saving, click **Retry deployment** on the failed build (retry uses **new** settings).

Do **not** use `npx wrangler preview` as the deploy command. **~40 packages** means npm ran at repo root instead of building `frontend/`.

### Manual CLI

```bash
cp cloudflare.env.template .env.local   # fill in values
npm install
npm run deploy
```

Log in once with `npx wrangler login` if needed.

## Scripts

```bash
npm run dev
npm run build
npm run lint
npm run preview
npm run deploy
```

## Structure

- `src/pages`: Route-level pages
- `src/components`: Reusable UI components
- `src/routes`: TanStack Router route definitions
- `src/hooks`: Shared React hooks
- `src/lib`: External client setup

## Data Flow

The home page collects a country and month, fetches all destination data through `src/pages/api.ts`, then caches the combined result with React Query for the dashboard.