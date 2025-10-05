# Task 004 — Content encryptor
**Goal:** Node script to encrypt raw assets and store enc_key & iv in DB.

## Steps
- CLI: `node scripts/encrypt.js --in assets_src/ebooks/foo.epub --out assets/ebooks/foo.epub.enc`.
- AES-256-GCM; random key+iv; store base64 key wrapped with server key (or plaintext for demo) in `content_keys`.
## Acceptance
- Two EPUB and two MP3 are encrypted; DB has corresponding key/iv rows.
