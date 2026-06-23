# AGENTS.md — cashflow-ui

Frontend (Angular PWA) for a personal cash-flow tracking app. This repo currently contains only `PRD-cashflow.md`; no code, manifests, or config have been generated yet. The backend lives in a separate repo (`cashflow-api`) and is already built (Phases 0 + 0.5 complete).

## Stack (per PRD, not yet scaffolded)

- **Angular 22** — standalone components, Signals. No NgModules.
- **Package manager:** `bun` (not npm/yarn). `bun install`, `bun run`, `bun add`.
- **TailwindCSS** with a custom palette from Google Stitch — dark mode, emerald accent `#10B981`. Mobile-first, dark mode mandatory.
- **PWA** via `@angular/pwa` (Service Worker + manifest). Must be installable on Android and iOS.
- **Supabase JS SDK** (`@supabase/supabase-js`) for auth only; data comes from the NestJS backend, not Supabase's DB API.

## Backend contract (cashflow-api, already running)

- Dev URL: `http://localhost:3000`
- **Every protected route requires `Authorization: Bearer <JWT>`** — attach via an HTTP interceptor, not per-call.
- Endpoint surface: `POST /transactions`, `GET /transactions`, `GET /transactions/summary`, `GET /categories`.
- **`userId` is extracted from the JWT server-side. Never send `userId` in the URL or body.** This is an explicit IDOR protection — sending it is a bug, not a convenience.
- Render free-tier backend has 30–60s cold starts after inactivity; expect first request to be slow. Do not "fix" retries that mask this.

## Environment / config quirks

- Angular env vars go in `src/environments/environment.ts` (and `environment.development.ts`), **not** a root `.env`. Supabase keys (`SUPABASE_URL`, `SUPABASE_ANON_KEY`) are the same ones used by the backend; reuse them rather than re-issuing.
- There is no backend in this repo — do not add Prisma, NestJS, or DB drivers here. This is a pure UI client of the API + Supabase Auth.

## Money / domain rules (from PRD §6–7)

- `amount` is `Decimal` on the backend. Do **not** do arithmetic on raw floats in the UI. Either keep values as strings/Decimal-equivalent or defer math to the backend's `/transactions/summary`.
- Dashboard KPIs (Disponible hoy, Pendiente por cobrar, Proyectado, etc.) have explicit formulas in PRD §7 — implement them literally; do not invent new definitions.
- `TransactionType` = `INCOME | EXPENSE`; `TransactionStatus` = `RECEIVED | PENDING`. Status drives the "pendiente por cobrar" KPI.

## Target folder layout (PRD §8)

```
src/
  core/        guards, interceptors, global services (Supabase, API client)
  shared/      reusable presentational components
  features/    auth, dashboard, transactions, categories
  layouts/     shell components
```

Keep the auth guard + JWT interceptor in `core/`. Route guard redirects to `/login` when there is no Supabase session.

## Conventions to enforce

- Build order matters: Tailwind + Stitch palette → Supabase Auth (Login/Registro) → route guard + JWT interceptor → Dashboard with real data → transaction form + history. The PRD explicitly prioritizes financial flow depth over ancillary features; do not start with category CRUD or vouchers.
- `Category` is an editable entity (not an enum) on the backend — render it from `GET /categories`, do not hardcode a dropdown.
- Accessibility target: WCAG AA basic. Do not remove ARIA/focus handling when refactoring.

## Source of truth

`PRD-cashflow.md` is the authoritative spec. If anything in this file conflicts with the PRD, the PRD wins. Once `package.json`, `angular.json`, and Tailwind config exist, re-verify the commands above and update this file.