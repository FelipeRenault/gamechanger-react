# Game Changer — React + Vite version

This is a static frontend conversion of the Streamlit Game Changer app.
It runs fully in the browser, so slide navigation, score changes, keyboard shortcuts, and sounds do not need a Python server rerun.

## Requirements

- Node.js LTS
- npm

## Run locally

```bash
npm install
npm run dev
```

Open the local URL shown by Vite, usually `http://localhost:5173/`.

## Build

```bash
npm run build
```

The static site is generated in `dist/` and can be deployed to GitHub Pages, Cloudflare Pages, Netlify, or Vercel.

## Config

The app uses hardcoded defaults first. It also supports:

1. A root/static config file at `public/config.json`.
2. Browser localStorage, updated when users apply settings.
3. Manual import/export from the settings editor.

`localStorage` has priority over `public/config.json`, so each user keeps their own custom settings in their browser.

Use `config.example.json` as a starting point if you want to publish a default `public/config.json`.

## Notes from the migration

The config structure was adapted to match the current settings organization:

- slide content, slide buttons, slide shortcuts, and slide sound live under `slides`
- scoreboard visibility, point buttons, point shortcuts, and point sounds live under `scoreboard`
- players and winner screen remain top-level sections

The app intentionally does not include the old Python/Streamlit legacy config compatibility layer.
