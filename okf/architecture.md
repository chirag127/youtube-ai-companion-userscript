---
type: Architecture
description: Module layout and build flow of the YouTube AI Companion userscript.
tags: [userscript, architecture, scriptcat]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

- Three plain JavaScript sources: `providers.js` (transport), `transcript.js` (caption parsing and validation), `app.js` (UI).
- `build.cjs` wraps them, in that order, in one IIFE under the userscript header and writes `youtube-ai-companion.user.js`.
- The header grants `GM_getValue`, `GM_setValue`, `GM_xmlhttpRequest`, `GM_registerMenuCommand` and matches `https://www.youtube.com/*`.
- `@connect` lists only `localhost` and `127.0.0.1`; other hosts may need ScriptCat network approval.
- Providers are an ordered list; enabled entries are tried in order. Cancellation does not fall through to another provider (unit test).
- Default provider: g4f at `http://localhost:1337/v1`, model `auto`.
- Playwright is the only dev dependency. No runtime dependencies.
