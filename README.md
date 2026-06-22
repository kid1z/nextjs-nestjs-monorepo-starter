# nextjs-nestjs-monorepo-starter

[Turborepo](https://turborepo.dev/docs/guides/frameworks/nextjs) monorepo with a Next.js
frontend and a NestJS backend, managed by pnpm workspaces.

## Layout

| App        | Stack            | Dev URL                 |
| ---------- | ---------------- | ----------------------- |
| `apps/web` | Next.js 16 (App) | http://localhost:3000   |
| `apps/api` | NestJS 11        | http://localhost:3001   |

## Commands (run from repo root)

```sh
pnpm install        # install all workspaces
pnpm dev            # turbo: run both apps in watch mode
pnpm build          # turbo: build both apps (cached)
pnpm lint           # turbo: lint both apps
pnpm start          # turbo: run both built apps
```

Target one app with pnpm's filter: `pnpm --filter=web dev` / `pnpm --filter=api dev`.
Override a port: `PORT=4000 pnpm --filter=api dev`.

## Deploy

Turborepo orchestrates the build; each app deploys independently:

- **web** — any Next.js host (e.g. Vercel), root `apps/web`, build `turbo build --filter=web`.
- **api** — any Node host, `pnpm --filter=api build` then `node apps/api/dist/main.js`.
