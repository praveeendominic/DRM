# Task 002 — DB schema & seed
**Goal:** Create tables and a seed script with demo user and two ebooks/two audio items.

## Steps
- Implement `db.ts` with schema creation on boot.
- Seed: demo user (email: demo@drm.test / password: Demo#123), 2 ebooks, 2 audio rows.
## Acceptance
- Running `npm run seed` creates rows visible via sqlite CLI or a quick `GET /api/secure-asset` (after auth).
