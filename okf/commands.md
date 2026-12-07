---
type: Playbook
description: npm scripts for building, checking, testing and installing the userscript.
tags: [commands, npm, tests]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

Run from `scripts/youtube-ai-companion/`.

- `npm ci`: installs Playwright.
- `npm run build`: regenerates the artifact. Healthy output (verified 2026-12-07): `Built youtube-ai-companion.user.js`. A rebuild from unchanged sources leaves `git status` clean for the artifact.
- `npm run check`: `node --check` on all sources. Healthy: exits 0 with no errors (verified 2026-12-07).
- `npm test`: Node unit tests. Healthy (verified 2026-12-07): `tests 27`, `pass 27`, `fail 0`.
- `npm run test:browser`: Playwright fixture tests with local Chrome (bundled browser when `CI` is set). Not run in this pass; UNTESTED.
- `npm run install:scriptcat`: builds, then runs `sctl install` on the artifact. Needs a paired ScriptCat instance; not run.
