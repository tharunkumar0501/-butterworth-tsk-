# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Artifacts

- **butterworth-filter** (web, `/`) — Butterworth filter visualizer for DSP coursework. React + Vite frontend backed by the api-server. Features: live magnitude (dB) / phase (deg) / group delay Bode plots, time-domain step & impulse response (RK4 state-space simulation), s-plane pole-zero plot, sample-rate / Nyquist marker, compare-orders overlay, CSV export, save & load designs (POST/GET/DELETE /api/filters with PG via Drizzle), built-in DSP presets (GET /api/presets). Team header (THARUNKUMAR.B, VISHAL.R, SRIRAM.S, SURYA.C). Math in `src/lib/butterworth.ts`.
- **api-server** (api, `/api`) — Express 5 server. Routes: `/healthz`, `/filters` (CRUD for saved Butterworth designs in `saved_filters` table), `/presets` (static built-in DSP presets).

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
