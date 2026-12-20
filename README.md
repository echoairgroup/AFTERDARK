# AFTERDARK — The Mystery Universe

An independent, English-language interactive mystery website.

## Publishing

The production website is packaged in `release/afterdark-web.zip.part-01` and `release/afterdark-web.zip.part-02`. The GitHub Actions workflow joins the two binary parts, extracts the static files and deploys them to GitHub Pages on every push to `main`.

**One-time setup:** open [Settings → Pages](https://github.com/echoairgroup/AFTERDARK/settings/pages), set **Build and deployment → Source** to **GitHub Actions**, and save. The first deployment then runs automatically after this commit.

Expected website address: https://echoairgroup.github.io/AFTERDARK/

## Website contents

- Responsive AFTERDARK homepage and navigation.
- Case Files library with one complete playable investigation: **The Last Broadcast**.
- Seven authored evidence records and document views.
- Evidence collection, investigation board and saved connections.
- Investigation timeline and personal notes.
- Progressive hints and a validated final report.
- The Archive, The Dispatch and investigator profile.
- Local browser progress for guest investigators.

## Reconstructing the website bundle locally

From the repository root, join the two parts and extract the website:

```bash
cat release/afterdark-web.zip.part-* > afterdark-web.zip
unzip afterdark-web.zip -d website
```

Then serve the extracted folder with a static HTTP server. For example:

```bash
cd website
python -m http.server 4173
```

Open http://localhost:4173. The app has no third-party runtime dependencies.

## Current scope

Progress is stored in the current browser and does not sync between devices. Accounts, a remote database, multiplayer, public community, payments and the Case Creator are future development phases. Other mystery concepts are marked as in development and are not playable yet.

All people, organisations, locations and events in the case are fictional.
