---
type: Reference
description: Design decisions evident in the code, AGENTS.md and README.
tags: [decisions, privacy, userscript]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- The built `.user.js` is generated; never edit it by hand.
- Nothing goes to a provider before sharing consent and an explicit AI action.
- Keys live in manager storage, bound to the exact normalized endpoint; never sent to a fallback endpoint.
- Endpoints must be HTTPS, except loopback HTTP.
- Transcripts over 180,000 serialized characters are refused, not truncated.
- Segment suggestions are never submitted to SponsorBlock. In `manual` mode, Skip is enabled only after the user checks the review box. `auto` mode is an explicit per-category opt-in that skips without per-segment review, and only when the playback-owner setting (`yac.playbackOwner`, default `sponsorblock`) is `companion`. Chapters, highlights and full-video labels are never skip intervals.
- No paid service or required API key without user approval.
- Bump `@version` on behavior changes; follow `RELEASE-CHECKLIST.md`.
