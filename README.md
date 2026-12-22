# Lumen: AI workspace (interface preview)

Single-file build: `index.html` (HTML + CSS + JS, no build step).

Run: open `index.html` in a browser, or serve the folder (e.g. `npx serve .`).

Routes (hash-based): `#/`, `#/app`, `#/projects`, `#/settings`.

Backend swap point: the `aiService` object in the script block.
Replace the body of `sendMessage()` with a streaming `fetch('/api/chat', ...)`
that yields text chunks; the UI needs no other changes.

Model names (Nova Fast / Pro / Reasoning), tools, voice and file
processing are UI placeholders.
