# Task 001 — Server bootstrap
**Goal:** Express + TS project with auth skeleton, SQLite connection, and healthcheck.

## Steps
- Init TS project, add dependencies: express, helmet, cors, jsonwebtoken, bcryptjs, better-sqlite3, dotenv.
- Create `src/index.ts`, `src/routes/{auth,assets,licenses}.ts` stubs.
- Implement `/health` and config loader.
## Acceptance
- `GET /health` → `{ ok: true }`
- Project builds and runs with `npm run dev`.
