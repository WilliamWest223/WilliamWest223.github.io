# William West — Portfolio

Personal portfolio site for William West, computer science student at the
University of South Carolina.

**Live site:** https://williamwest223.github.io

## Built with

React 19, Vite and Motion. Deployed to GitHub Pages by
`.github/workflows/deploy.yml` on every push to `main`. The root `vercel.json`
only redirects the old Vercel URL to the Pages site.

## Run locally

```bash
npm ci
npm run dev
```

## Build and lint

```bash
npm run build
npm run lint
```

## Structure

A single-page app in `src/`:

- `data.js`: all site content (projects, numbers, timeline). Edit this file to
  change what the page says.
- `App.jsx`: the page layout and components.
- `index.css`: all styling.
- `main.jsx`: entry point.
- `assets/`: project screenshots; `public/`: favicon and resume PDF.

Project figures in `data.js` should be re-measured against the linked repos
before they are changed.
