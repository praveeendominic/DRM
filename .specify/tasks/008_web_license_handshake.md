# Task 008 — Web: license handshake
**Goal:** Generate ephemeral keypair, call license API, and store wrapped key.

## Steps
- Use Web Crypto subtle.generateKey; export public key (PEM) for API; store private key in IndexedDB.
- Keep per-book session key in memory only.
## Acceptance
- Clicking Read/Play triggers license; response stored and used for decrypt.
