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
- Segment suggestions are reviewed by the user, never applied or submitted to SponsorBlock.
- No paid service or required API key without user approval.
- Bump `@version` on behavior changes; follow `RELEASE-CHECKLIST.md`.
