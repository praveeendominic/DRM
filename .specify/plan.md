# Technical Plan

## Architecture
- **API**: Node.js + Express (TypeScript), SQLite (better-sqlite3), JWT auth, Helmet/CORS.
- **Crypto**: AES-256-GCM for asset encryption; RSA/ECDH for key wrapping (client Web Crypto keypair).
- **Content**: Encrypted assets stored on disk under `/assets/{ebooks,audio}`; DB references keys/iv.
- **Client (Web)**: Vite + React + TS; `epub.js` for rendering; IndexedDB for private keys; Jotai for small state.
- **DevOps**: Single container per service locally; optional Azure Container Apps after demo.

## Data Model (SQLite)
- `users(id, email UNIQUE, pass_hash)`
- `devices(id, user_id, device_hash, created_at)`
- `content(id, slug UNIQUE, title, kind CHECK(kind IN ('ebook','audio')), file_path, size)`
- `content_keys(id, content_id, enc_key_b64, iv_b64, alg)`
- `licenses(id, user_id, device_id, content_id, issued_at, country_blocked BOOLEAN DEFAULT 0)`

## Endpoints
- `POST /api/login` { email, password, device_fingerprint } → { token, devices }
- `GET  /api/secure-asset` (JWT) → list ebooks
- `GET  /api/secure-audio` (JWT) → list audio
- `POST /api/license` (JWT) { book_id, client_pubkey_pem } → { wrapped_key, alg, iv }
- `GET  /api/secure-asset/:bookId` (JWT) → encrypted stream (403 if no active license)
- `GET  /api/secure-audio/:bookId` (JWT) → encrypted stream

## Client Flows
1. **Login** → saves JWT; device fingerprint persisted.
2. **Library** → fetch lists; show Read/Play actions.
3. **License** → generate ephemeral keypair; send public key; receive wrapped key.
4. **Decrypt + Render**:
   - EPUB: Stream → decrypt (GCM) → Blob/ArrayBuffer → `epub.js`.
   - Audio: Stream → decrypt → `MediaSource` buffer append.
5. **Watermark**: absolutely positioned overlay with email+timestamp; CSS disables selection/context menu.

## Testing
- **Postman** collection for API path.
- **Playwright** headless test that logs in, opens an ebook, and asserts watermark element.

## Stretch (if time permits)
- Minimal admin page for seeding content & keys.
- Rate limiting with `express-rate-limit`.
