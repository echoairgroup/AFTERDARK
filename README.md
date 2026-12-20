# AFTERDARK — The Mystery Universe

An independent, English-language point-and-click mystery game.

## Website

https://echoairgroup.github.io/AFTERDARK/

Published with GitHub Pages from the repository root.

## Case 001 — The Last Broadcast

The game opens with a cinematic title screen before the player enters WREN Radio on the night of 14 October 1998.

### Game experience

- Cinematic start screen with continue/new investigation and How to Play.
- First-run guided tutorial that teaches the real game interactions, can be skipped, and can be replayed from the case file.
- Evidence-linked personnel dossiers for Mara Vale, Elias Ward and Niko Bell, accessible from the investigation rail and case file.
- Cinematic focus mode that expands the investigation scene and can be toggled with F.
- Four explorable spaces: Control Room, Broadcast Studio, Station Corridor and Transmitter Room.
- Optional real-time Three.js 3D environments with lit geometry, generated surface textures, shadows, rain, floating dust, animated tape reels and responsive object picking. The CSS scene remains a fallback when WebGL or the CDN library is unavailable.
- Drag-to-look and scroll-to-zoom camera controls, plus close inspection views that return to the previous room view when the panel closes. Investigation markers are projected from the real 3D object positions and follow the camera.
- The analogue receiver's in-world display and signal lamp react to the saved tuning frequency and successful 91.4 MHz lock.
- Clickable scene objects with contextual inspections and transitions between rooms.
- Seven original evidence documents that can be collected and reopened.
- Persistent field observations retained in the journal instead of disappearing after five entries.
- A rebuilt investigator's journal with evidence, observations, personal theory notes and saved evidence connections.
- A two-thread deduction system: the access register must be connected to the maintenance request, and the engineering log must be connected to the recovered audio before the final report can be accepted.
- A restrained editorial UI system and additional authored 3D props (CRT workstation, office chair, desk mug and acoustic treatment).
- Manual radio-frequency puzzle.
- Evidence journal, personal notes and player-created evidence connections.
- In-game timeline, floor map and contextual hints.
- Investigation objectives, progress indicators and final report.
- Subtle procedural radio/rain ambience and interaction sounds, started only after a user action, with a sound toggle.
- Ambient light, dust/rain layers, object animation, parallax and room transitions. Shared atmosphere layers are restored on every room change.
- Refined interface styling, an analogue signal monitor on the title screen, and improved room material lighting and texture.
- Local browser saving for guest players.

All people, organisations, locations and events in the case are fictional.

## Saving and current scope

Progress, audio preferences and tutorial completion are saved in local browser storage on the current device. They do not sync between devices.

User accounts, a remote database, multiplayer, public community, creator tools, payments and additional story cases remain future development phases.

## Local preview

The site is a static application. The optional 3D renderer loads Three.js r160 from jsDelivr at runtime; if the library or WebGL is unavailable, the original CSS environment remains available. Serve the repository root with any static HTTP server, for example:

```bash
python -m http.server 4173
```

Open http://localhost:4173.
