# Task 003 — Login + device cap
**Goal:** Enforce ≤5 device registrations per user and issue JWT with uid+did.

## Steps
- `/api/login` accepts email, password, and device_fingerprint.
- Upsert device; count devices; reject if > 5 with 403.
- JWT claims: `{ uid, did }` exp 12h.
## Acceptance
- Sixth unique device returns 403 `{ error: "device limit reached" }`.
