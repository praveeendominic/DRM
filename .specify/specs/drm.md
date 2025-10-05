# DRM Platform — Spec (Hackathon Build)
_Last updated: 2025-10-05_

## Problem
Protect licensed ebooks/audiobooks with per-user and per-device access, prevent casual sharing, and enable encrypted streaming with a quick demo-ready web client.

## Goals (Tonight)
- Working end-to-end demo: login → license issuance → encrypted streaming → client-side decrypt.
- Enforce device cap (≤ 5 devices per account).
- Watermarked reader and secure(ish) audio playback for demo purposes.
- Minimal ops: single container API + Vite React web client.

## Users & Stories
- **End user:** I can sign in, register my current device implicitly, and view my purchased library.
- **End user:** When I click **Read/Play**, the app requests a license for this device and immediately starts playback/reading.
- **End user:** If I exceed the device limit, I’m blocked with a clear message.
- **Admin:** I can seed encrypted EPUB/MP3 assets and their wrapped keys.

## Functional Requirements
- **Auth:** Email+password. JWT includes `uid` and `did` (device id). Device cap: `MAX_DEVICES ≤ 5`.
- **Device Registration:** On login, server ensures a record for the device fingerprint; rejects if over the cap.
- **License Service:** `POST /api/license` with `book_id` and `client_pubkey`. Performs geo check (stub or denylist) and returns the `content_key` encrypted to `client_pubkey`.
- **Secure Streaming:**
  - `GET /api/secure-asset/:bookId` → validates license and streams encrypted EPUB bytes.
  - `GET /api/secure-audio/:bookId` → validates license and streams encrypted MP3 bytes.
- **Crypto:**
  - Asset-level symmetric keys (AES‑256‑GCM) generated per item and stored encrypted at rest.
  - License response returns the asset key wrapped to client public key (Web Crypto).
- **Web Client:**
  - Generates per-book ephemeral keypair; keeps private key in IndexedDB.
  - Decrypts EPUB stream chunk-by-chunk and renders with `epub.js` (in-memory only).
  - Decrypts audio into a `ReadableStream` → `MediaSource` for playback.
  - Watermark overlay (email + timestamp) on top of reader canvas; disable selection/context menu.
  - Device fingerprint persisted locally and sent on login.
- **Content Seeding:** Script that encrypts 2 EPUB + 2 MP3 (demo content you own) → writes `*.enc` files + DB rows.

## Non-Goals (Hackathon)
- Offline downloads, multi-tenant admin, native mobile apps, advanced watermark/forensics, production-grade DRM bypass prevention.

## Constraints
- Time-box: single evening.
- Use lightweight stack: Node/Express + SQLite; React (Vite + TS) on web.

## Acceptance Criteria
1. Sixth unique device is denied with 403 and a helpful message.
2. Successful license round-trip results in client-side decrypt; EPUB renders; audio plays.
3. Watermark is visible on the reader; right-click/selection disabled.
4. Postman collection runs: login → list → license → stream for both ebook and audio.
5. Playwright smoke test opens one book and asserts watermark presence.

## Risks & Mitigations
- **Key leakage in browser memory:** Acceptable for demo; never store decrypted bytes on disk; use streams and ephemeral keys.
- **Geo check stub:** Implement a denylist flag and document real integration later.
- **Performance:** Keep assets small; use 128–256 KB chunk sizes.
