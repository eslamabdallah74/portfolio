# Eslam Abass, Portfolio (The Grimoire)

A single-page interactive portfolio with a dark-fantasy grimoire theme: an animated
Three.js opening scene (ember core, rune rings, drifting embers), then chapters for
about, projects (quest log), skills (abilities), experience (journey) and contact.

## Run it

It is a fully static site. No build step, no dependencies to install.

- Open `index.html` directly in a browser, or
- serve the folder with any static server, e.g. `npx serve .` or `python3 -m http.server`.

Everything (including Three.js r160 in `lib/`) is bundled locally. The only network
request is the Cinzel webfont from Google Fonts, with a serif fallback if offline.

## Deploy on Vercel

1. Import this repository in Vercel.
2. Framework preset: **Other**. Build command: empty. Output directory: empty (root).
3. Deploy. No environment variables or settings needed.

## Performance

The opening scene adapts to the device:

- Three quality tiers (high / medium / low) picked from device type, CPU cores and memory.
- Automatic downgrade if the measured frame time stays slow.
- Rendering pauses when the tab is hidden.
- The 3D scene is disposed visually once you scroll past the opening; the rest of the
  page is plain HTML/CSS.

## Query parameters (debug / testing)

- `?snap=1` freeze animations in their final state (screenshots, reduced motion).
- `?t=4.5` fixed animation time, `?p=1` fixed entry progress.
- `?sec=about` jump straight to a section (`about`, `quests`, `abilities`, `journey`, `contact`).
- `?tier=low` force a quality tier, `?bench=8` run a timed render benchmark.
