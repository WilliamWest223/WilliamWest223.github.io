<!-- project-scaffold:begin -->
# WilliamWest223.github.io
William West's personal portfolio site: React 19 + Vite app in `my-portfolio/`, deployed to GitHub Pages on push to `main` (`.github/workflows/deploy.yml`). `vercel.json` only redirects to the Pages URL.

## Commands
There is no root `package.json`; run everything from `my-portfolio/`.
- Install: `cd my-portfolio && npm ci`
- Dev: `cd my-portfolio && npm run dev`
- Lint: `cd my-portfolio && npm run lint`
- Build: `cd my-portfolio && npm run build` (output `my-portfolio/dist`, gitignored)
- No tests.
- Done means lint and build pass.

## Conventions
- Page content lives in `my-portfolio/src/data.js`; the UI is `src/App.jsx` (single file).
- Pushing to `main` deploys the live site. Work on a branch and open a PR.
- Don't reorganize folders unless asked.
<!-- project-scaffold:end -->
