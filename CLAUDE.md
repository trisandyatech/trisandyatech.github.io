# CLAUDE.md: trisandyatech.github.io

Company site for Trisandya Technology Solutions Private Limited (makers of Fitgoal), served by GitHub Pages at `www.trisandya.com`. It is a plain static site with no build step.

## Files

- `index.html` is the whole page. Styles are inline.
- `CNAME` must stay `www.trisandya.com`.
- `favicon.png`, `apple-touch-icon.png`, `fitgoal-logo.svg` are the assets.

## Rules and gotchas

- **Work on the `aia` branch and keep it.** Commit and push to `origin/aia`. Do not merge `aia` into `main` or switch the repo to `main` unless asked; `main` is a separate, older state.
- **Pushing to `aia` publishes immediately.** GitHub Pages is set to serve the `aia` branch (root), and each push triggers a "pages build and deployment" run.
- Open `index.html` in a browser to check changes before pushing.
- Keep the Fitgoal description consistent with `../fitgoal/fitgoal-web` (the product site at fitgoal.app).
- Cloudflare may cache a 404 for a new path. If a new file 404s after deploy, purge that URL.
- Don't add trackers or third-party scripts without being asked.

## Development and deployment

There is no build. Open `index.html` in a browser to check changes. The custom domain comes from `CNAME`. GitHub Pages serves the `aia` branch (legacy branch publishing, no custom workflow needed). Check a push's progress with `gh run list -R trisandyatech/trisandyatech.github.io`. DNS for `www.trisandya.com` is on Cloudflare.

## Workflow

When a piece of work is finished and verified, commit and push to `aia`.
