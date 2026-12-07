---
type: Architecture
description: Module layout, build and data flow of the YouTube AI Companion userscript.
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

## Data flow

1. Transcript: cues come from YouTube's open transcript panel or an imported VTT, SRT or JSON paste (`transcript.js` parses).
2. Gate: a request needs loaded cues and the sharing-consent checkbox. Serialized cues over 180,000 characters are refused before sending.
3. Request: `providers.js` tries enabled providers in order with an AbortController. Chat requests also send prior turns (question and claims) for this video.
4. Validate: unknown evidence IDs, invalid segment bounds, empty or truncated responses are rejected; a failure moves to the next provider.
5. Render: stale results (video or generation changed) are dropped. Claims show evidence timestamps; Chat appends the turn to per-video history.
6. Segments: colored markers are drawn on the player progress bar for non-disabled categories. Manual skip needs a review checkbox. Auto-skip runs on `timeupdate` only for categories set to `auto` and when the playback owner is `companion`, not during ads.
