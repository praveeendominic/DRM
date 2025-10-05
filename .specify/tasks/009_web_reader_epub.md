# Task 009 — Web: EPUB reader + decrypt
**Goal:** Stream, decrypt chunk-by-chunk, and render via epub.js with watermark.

## Steps
- Fetch `/secure-asset/:id` as stream; decrypt via AES-GCM; feed to epub.js.
- Add watermark overlay; disable selection/context menu.
## Acceptance
- Sample book renders; watermark contains user email + current timestamp.
