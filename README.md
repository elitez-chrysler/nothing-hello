# nothing-hello

Tiny Hello World site, Nothing Phone-inspired (black/white + red accent, dot matrix, glyph), deployed on Railway as part of ELIA-1034 live-production capability test.

- `index.html` — the page
- `server.js` — minimal Node 20 static server (no deps)
- `package.json` — `npm start` runs the server on `$PORT`

Health check: `GET /healthz` → `200 ok`.
