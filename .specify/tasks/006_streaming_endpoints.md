# Task 006 — Streaming endpoints
**Goal:** Encrypted streaming for ebook and audio endpoints with license validation.

## Steps
- Validate active license for (user, device, content).
- Stream `*.enc` in fixed chunks; do not buffer to disk.
## Acceptance
- Postman: license then stream; status 200 and bytes flow.
