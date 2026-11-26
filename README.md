# The Indigo War

**Version 1.9.17 — Broken Bonds**

A browser-based Pokémon grand-strategy campaign combining overworld conquest, diplomacy, army recruitment and evolution with tactical turn-based battles.

## Play locally

Download this repository as a ZIP, extract it, and open `index.html` in a modern desktop browser. No installation, account, build tools or running server are required. All game code, artwork and fonts are embedded in the HTML.

Use the game’s export/save controls to download a campaign JSON. Keep that file and import it to resume. Existing compatible Indigo War campaign saves can be imported; this packaging makes no changes to the game or save format.

## Host on Render

This is a **Static Site**, not a server application. Once hosted, visitors play directly in their browser; the developer’s laptop can be switched off.

Connect this public GitHub repository using Render’s Blueprint flow with the included `render.yaml`, or create a Static Site with:

- Build command: `test -s index.html`
- Publish directory: `.`
- No environment variables, database or backend service.

Render serves the files over HTTPS. Campaign progress stays in the visitor’s browser/session until exported; hosting does not add cloud save synchronization. Export your save before closing or refreshing a game.

## Distribution

This repository contains the complete, self-contained **original Indigo War campaign release**, published as `index.html`. The game’s bundled JavaScript source, styles and assets are inside that file; this is the portable distribution rather than the modular development workspace. It does not include Indigo Arena, IW2 RTS, player saves or earlier releases.

`BUILD-INFO.json` and `SHA256SUMS` identify the exact release. This publication preserves the original HTML byte for byte.

## Credits

An unofficial fan project. Pokémon characters and game artwork belong to their respective rights holders. No ownership of third-party characters or artwork is claimed.
