# GT 645

An interactive, awwwards-style showcase site for a fictional hypercar concept — built with React, TypeScript, Vite, GSAP and React Three Fiber. Includes a playable canvas-based racing mini-game.

## Run locally

Requires Node.js 18+.

```bash
npm install
npm run dev
```

Then open the URL it prints (usually http://localhost:5173).

## Other commands

```bash
npm run build    # type-check + production build to dist/
npm run preview  # preview the production build locally
npm run lint      # oxlint
```

## What's inside

- **Hero** — animated intro loader, headline reveal, live speed readout
- **Configure** — drag-to-orbit 3D car viewer (react-three-fiber) with live paint-color swapping
- **Design** — GSAP ScrollTrigger pinned horizontal feature panels
- **Play** — a lane-dodge endless racing mini-game (arrow keys / A-D / tap to steer)
- **Performance** — animated SVG radial gauges
- **Gallery** — parallax abstract "photography" panels
- **Reserve** — closing CTA with a demo email capture

This is a concept/demo project — GT 645 is not a real vehicle.
