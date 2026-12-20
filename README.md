# AFTERDARK — The Mystery Universe

An independent, English-language point-and-click mystery game.

## Website

https://echoairgroup.github.io/AFTERDARK/

The site is published with GitHub Pages from the repository root. Pushes to `main` trigger the Pages build and deployment.

## Playable experience: The Last Broadcast

The site opens directly inside WREN Radio on the night of 14 October 1998. It is designed as a point-and-click game rather than a marketing landing page.

- Four explorable spaces: Control Room, Broadcast Studio, Station Corridor and Transmitter Room.
- Clickable scene objects with contextual inspections and transitions between rooms.
- Seven original evidence documents that can be collected and reopened.
- A manual radio tuner puzzle.
- Evidence journal, personal notes and player-created evidence connections.
- An in-game event timeline, floor map and contextual hint system.
- Investigation objectives, progress indicators and a final report.
- Local browser saving for guest players.

All people, organisations, locations and events in the case are fictional.

## Current scope

Progress is saved in local browser storage on the current device; it does not sync across devices. User accounts, a remote database, multiplayer, public community, creator tools, payments and the additional story cases remain future development phases.

## Local preview

The site is a self-contained static application with no runtime package dependencies. Serve the repository root with any static HTTP server, for example:

```bash
python -m http.server 4173
```

Open http://localhost:4173.
