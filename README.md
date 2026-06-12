# x-template-html015

**Suanpan Abacus Learning Simulator**

This template is an offline interactive learning page for the Chinese abacus (Suanpan). It includes a simulator view, guided lesson playback, and an animated abacus model built with local assets.

## What is included

- `index.html` — the main simulator page with tabbed interface for the simulator and guide.
- `assets/tailwind.min.css` — local Tailwind CSS compiled asset used for styling.
- `css/styles.css` — custom page styles for the abacus visuals and icon rendering.

## Offline behavior

- No CDN dependencies remain in `index.html`.
- The remote Tailwind, Lucide icons, and Google Fonts have been removed.
- The page uses local CSS and inline SVG icons for offline usage.

## Features

- Interactive abacus value setting via preset buttons or numeric input.
- Animated abacus bead movement and value calculations.
- Step-by-step lesson player with next/previous controls.
- Autoplay lessons with pause/resume.
- Guide section with explanations of Suanpan structure and operation.

## Run locally

Open `index.html` directly in a browser, or serve the folder with a local web server for best results:

```bash
cd x-template-html015
python -m http.server 8775
```

Then visit `http://localhost:8775`.
