# AFTERDARK — The Mystery Universe

An independent, English-language interactive mystery website.

## Live website

https://echoairgroup.github.io/AFTERDARK/

The site is published directly from the repository root with GitHub Pages. Every push to `main` triggers the Pages build and deployment.

## Current experience

- Responsive AFTERDARK homepage and navigation.
- Case Files library with one playable investigation: **The Last Broadcast**.
- Seven original evidence records and document views.
- Evidence collection and a personal archive.
- Investigation timeline.
- Connection board for linking collected records with personal reasoning.
- Private investigation notes saved automatically.
- Final report with evidence-count gate and deterministic answer validation.
- The Dispatch weekly-style observation challenge.
- Investigator desk with local progress statistics.
- Local browser progress for guest investigators; no account required in this first release.

## Local progress and current scope

Progress is stored in the browser's local storage on the current device. It does not synchronise between devices. Accounts, a remote database, multiplayer, public community, payments and the Case Creator are planned future phases. Cases marked as in development are not playable yet.

All people, organisations, locations and events in the case are fictional.

## Development

The current release is a self-contained static website in `index.html`. It has no build step or runtime package dependencies. It can be previewed with any static HTTP server, for example:

```bash
python -m http.server 4173
```

Open http://localhost:4173.
