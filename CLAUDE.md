# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A [Turborepo](https://turborepo.dev/docs/guides/frameworks/nextjs) monorepo on pnpm workspaces:

- `apps/web` — Next.js 16, App Router, TypeScript. Dev on `:3000`.
- `apps/api` — NestJS 11, TypeScript. Dev on `:3001` (set in `apps/api/src/main.ts`, not the Nest default 3000, to avoid clashing with web).

There are no shared `packages/*` yet and web does not call api — each app is independent.

## Commands

Run from the repo root; the root `package.json` scripts delegate to `turbo run <task>`:

```sh
pnpm dev      # both apps in watch mode
pnpm build    # both apps (turbo-cached; outputs apps/web/.next, apps/api/dist)
pnpm lint     # both apps
pnpm start    # both built apps (build first)
```

Per-app, use pnpm's filter (bypasses turbo, runs the app's own script):

```sh
pnpm --filter=web dev
pnpm --filter=api test                              # jest (api only; web has no tests)
pnpm --filter=api test -- src/app.controller.spec.ts   # single test file
pnpm --filter=api test -- -t "should be defined"       # single test by name
pnpm --filter=api test:e2e                          # jest --config test/jest-e2e.json
PORT=4000 pnpm --filter=api dev                     # override a port
```

Turbo task wiring lives in `turbo.json`. Each app exposes matching `dev`/`build`/`lint`/`start` scripts so turbo can fan out by task name.

## Gotchas

- **Native build approval.** `sharp` and `unrs-resolver` need post-install build scripts; they're approved in `pnpm-workspace.yaml` under `allowBuilds`. If `pnpm install` errors with `ERR_PNPM_IGNORED_BUILDS`, run `pnpm approve-builds --all` (editing the yaml by hand is unreliable on pnpm 11). `.npmrc` sets `verify-deps-before-run=false` so turbo's per-task script run doesn't re-trigger this check.
- **Keep workspace/lock files at the root only.** `create-next-app`/`nest new` and stray nested `pnpm` runs can drop a `pnpm-workspace.yaml` or `pnpm-lock.yaml` inside `apps/*`; that makes Next warn about "multiple lockfiles" and mis-infer the workspace root. Delete any such nested files.
- **Next 16 is not the Next.js you may remember.** `apps/web/AGENTS.md` flags breaking API/convention changes — read the relevant guide under `apps/web/node_modules/next/dist/docs/` before writing Next code.
