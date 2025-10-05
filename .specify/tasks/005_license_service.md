# Task 005 — License service
**Goal:** Implement `POST /api/license` to wrap content key to client public key.

## Steps
- Input: `{ book_id, client_pubkey_pem }` (JWT required).
- Geo check stub: deny if `process.env.DEMO_DENY_COUNTRY` is set in request header `x-geo-country`.
- Output: `{ wrapped_key_b64, alg: "AES-256-GCM", iv_b64 }`.
## Acceptance
- Valid request returns wrapped key; denied country returns 451.
