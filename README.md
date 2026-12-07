> Maintained in [chirag127/youtube-ai-companion-userscript](https://github.com/chirag127/youtube-ai-companion-userscript). [Install](https://raw.githubusercontent.com/chirag127/youtube-ai-companion-userscript/main/youtube-ai-companion.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# YouTube AI Companion

A ScriptCat userscript for transcript-based summaries, questions, and AI-suggested segments. **Development preview—not yet verified in an actual ScriptCat installation.**

## Preview capabilities

These describe the local implementation, not a verified installed release. See the [release checklist](RELEASE-CHECKLIST.md) for evidence and remaining gates.

- Import timestamped VTT, SRT, or JSON captions, or read cues from YouTube's open transcript panel.
- Request summaries, chapters, key takeaways, answers, and segment suggestions with clickable evidence timestamps. Chapters are navigation-only markers, not skip intervals.
- Ask follow-up questions in Chat; earlier questions and answers are kept per video and sent with each new question.
- Show colored timeline markers for suggested segments and, per category, choose disabled, show only, manual skip after review, or automatic local skip.
- Configure g4f (model `auto`) and OpenAI-compatible endpoints, models, optional keys, enabled status, and fallback order in Settings.
- Reject unknown evidence IDs, invalid segment bounds, empty responses, and truncated completions.
- Cancel pending requests and revoke sharing consent when the video, transcript, or provider destinations change.

## Install and configure

See the [shared userscript installation guide](https://github.com/chirag127/userscript-install-guide). The installable file is `youtube-ai-companion.user.js` in this directory. Users do not need Node.js or Python to run that file. Run the development commands below from `scripts/youtube-ai-companion/`.

For local development, run:

```sh
npm ci
npm run build
npm run check
npm test
npm run test:browser
```

Those commands build and test local fixtures; they do not install the script and need no pairing. To install, pair **ScriptCat External Access** with sctl separately from sctl Browser. After authorizing and pairing the intended ScriptCat instance, run `npm run install:scriptcat`. Installation requires approval under ScriptCat's configured policy. Read back the installed source with `sctl get <uuid> -o source` and compare it with the built artifact before testing on a real YouTube video.

Browser fixture tests use mocked GM APIs, YouTube pages, and model responses; they do not establish installation, live transcript extraction, or live-provider success. ScriptCat runs JavaScript `.user.js` files, not Python `.py` files.

### Providers

The default points to a separately running g4f server at `http://localhost:1337/v1`, using model `auto`. The userscript does not install or start that server. g4f provider availability, authentication requirements, limits, and costs vary; keyless access is not guaranteed.

In Settings, edit the ordered provider array. Earlier enabled entries are tried first; request or response-validation failures move to the next entry. For example:

```json
[
  {"id":"g4f","type":"g4f","endpoint":"http://localhost:1337/v1","model":"auto","enabled":true},
  {"id":"custom","type":"openai","endpoint":"https://api.example.com/v1","model":"your-model","enabled":false}
]
```

Replace the example endpoint and model before enabling it. Enter keys using the separate password controls, not the JSON. Endpoints must use HTTPS, except loopback HTTP. Custom hosts may require ScriptCat network approval. Keys are bound to the exact normalized endpoint and are never transferred to another fallback endpoint.

## Privacy and limitations

Nothing is sent to an AI provider until sharing consent is checked and an AI action is selected. Fallback may send the same transcript and question to multiple enabled providers, including after a response fails validation. Enable only destinations you trust; their retention policies apply. A localhost g4f server is a gateway, not a promise of local-only inference: its selected upstream may receive the transcript and question. Revoking consent or canceling cannot recall data already sent.

Keys are held in userscript-manager storage, not YouTube localStorage; manager backup or synchronization may include them. Optional means the script can omit a key, not that an upstream accepts unauthenticated requests. Obtain any required key from the endpoint operator and enter it only in the separate Settings password control, never in provider JSON, source files, or reports.

Transcript and results are treated as untrusted text. Evidence validation checks structure and timestamps, **not whether a claim is true or supported semantically**. Caption timing is not frame-accurate. The current extraction reads available DOM cues and cannot promise complete coverage. Requests over 180,000 serialized transcript characters are refused rather than silently truncated.

Suggestions are not SponsorBlock community annotations and are never submitted automatically. Visual intros, credits, overlays, music, and silence cannot reliably be identified from transcript text alone. Suggested segments appear as colored markers on the player timeline. Automatic skipping is opt-in per category and only runs when Settings sets the automatic playback owner to Companion (default: SponsorBlock / other extension); it skips AI suggestions without per-segment review, and AI can misclassify content. Manual mode requires checking the review box before Skip is enabled. Chat keeps prior turns for the current video and sends them with each new question.

## SponsorBlock and DeArrow boundaries

SponsorBlock-style settings and schema compatibility are design targets, not evidence of tested coexistence with the SponsorBlock extension. The official read API supports hash-prefix queries; that API capability alone does not mean this preview performs those queries. Local AI categories and suggestions must not be represented as community-reviewed SponsorBlock data. No submission or vote endpoints are implemented. SponsorBlock prohibits automated submissions without human review.

DeArrow access is not enabled or promised. Its documentation describes free access for non-browser-extensions, but whether that applies to a userscript and the applicable database/API license remain unverified. Do not interpret a documented response schema as permission to use the service, free access, or a tested integration.

Official references retrieved by the release coordinator on 2026-11-27:

- [SponsorBlock API documentation](https://wiki.sponsor.ajay.app/w/API_Docs): read API and hash-prefix queries.
- [SponsorBlock types](https://wiki.sponsor.ajay.app/w/Types): category and action schemas.
- [Automating submissions](https://wiki.sponsor.ajay.app/w/Automating_submissions): human-review requirement.
- [DeArrow API documentation](https://wiki.sponsor.ajay.app/w/API_Docs/DeArrow): access conditions to resolve before integration.
- [Database and API license](https://github.com/ajayyy/SponsorBlock/wiki/Database-and-API-License): correct license reference; applicable terms still require review.

## Architecture and sources

Plain JavaScript modules separate transport (`providers.js`), caption parsing and validation (`transcript.js`), and the interface (`app.js`). A dependency-free concatenation script produces the installable artifact. Playwright is a development-only dependency.

Reference links recorded in the preview documentation (not revalidated during this documentation pass):

- [g4f API documentation](https://g4f.dev/docs/interference-api): OpenAI-compatible server interface.
- [ScriptCat API](https://docs.scriptcat.org/en/docs/dev/api/): GM storage and network requests.
- [ScriptCat External Access](https://docs.scriptcat.org/en/docs/use/external-access/): separate pairing and approval policies.
- [YouTube captions download](https://developers.google.com/youtube/data/reference/rest/v3/captions/download): official download requires permission to edit the video, so it is not a general transcript API for arbitrary videos.
- [SponsorBlock guidelines](https://wiki.sponsor.ajay.app/w/Guidelines): preserve substantive content and review timing.

Shared workspace knowledge is maintained at `C:/ws/okf/`; it is not copied into every userscript repository.

## Project layout

- `providers.js`: provider normalization, endpoint checks, cancellable completion with fallback.
- `transcript.js`: VTT, SRT and JSON caption parsing, evidence and segment validation.
- `app.js`: YouTube page UI, settings, consent, actions, chat history, timeline markers and opt-in auto-skip.
- `build.cjs`: concatenates the three sources with the userscript header into `youtube-ai-companion.user.js`.
- `scripts/install.cjs`: installs the built file with `sctl` (`SCTL_BINARY` overrides the binary path).
- `tests/*.test.cjs`: Node unit tests. `tests/browser/*.spec.cjs`: Playwright fixture tests.
- `okf/`: durable knowledge bundle.

## Verification status

`npm test` passed on 2026-12-07: `tests 27`, `pass 27`, `fail 0`. Browser fixture tests were not rerun in that pass. An earlier installation attempt failed with `INTERNAL_ERROR: extension not connected`; the script has not been installed since.

Current-candidate tests, installed-source matching, live YouTube extraction, upstream AI availability, remote CI, publication of the complete candidate, and the umbrella submodule commit remain release gates. An existing GitHub repository is not proof that the local implementation has been published. Follow the [release checklist](RELEASE-CHECKLIST.md); this is not a completed release.

## Hire me

I am Chirag Singhal, a software engineer at TCS in India. I build free, open APIs, MCP servers and browser extensions at [oriz.in](https://oriz.in). I am available for hire.

- Email: <chirag@oriz.in>
- Resume: [me.oriz.in/resume](https://me.oriz.in/resume)
- Portfolio: [me.oriz.in](https://me.oriz.in)
- LinkedIn: [linkedin.com/in/chirag127](https://www.linkedin.com/in/chirag127/)
- GitHub: [github.com/chirag127](https://github.com/chirag127)

<details>
<summary>More links</summary>

- Open source work: [me.oriz.in/work/open-source](https://me.oriz.in/work/open-source)
- npm packages: [npmjs.com/~chirag127](https://www.npmjs.com/~chirag127)
- X: [x.com/singhal127](https://x.com/singhal127)
- YouTube: [youtube.com/@ChiragSinghal127](https://www.youtube.com/@ChiragSinghal127)
- Sponsor my work: [GitHub Sponsors](https://github.com/sponsors/chirag127) or [Buy me a coffee](https://buymeacoffee.com/chirag127)

</details>
