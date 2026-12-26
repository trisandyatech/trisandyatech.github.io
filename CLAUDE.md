# CLAUDE.md: trisandyatech.github.io

Company site for Trisandya Technology Solutions Private Limited (makers of Fitgoal), served by GitHub Pages at `www.trisandya.com`. It is a plain static site with no build step.

## Files

- `index.html` is the whole page. Styles are inline.
- `CNAME` must stay `www.trisandya.com`.
- `favicon.png`, `apple-touch-icon.png`, `fitgoal-logo.svg` are the assets.

## Rules and gotchas

- **Work on the `aia` branch and keep it.** Commit and push to `origin/aia`. Do not merge `aia` into `main` or switch the repo to `main` unless asked; `main` is a separate, older state.
- Open `index.html` in a browser to check changes before pushing.
- Keep the Fitgoal description consistent with `../fitgoal/fitgoal-web` (the product site at fitgoal.app).
- Cloudflare may cache a 404 for a new path. If a new file 404s after deploy, purge that URL.
- Don't add trackers or third-party scripts without being asked.

## Development and deployment

There is no build. Open `index.html` in a browser to check changes. The custom domain comes from `CNAME`. Which branch GitHub Pages serves is set in the repo's Pages settings, so check there before assuming a push goes live. DNS for `www.trisandya.com` is on Cloudflare.

## Workflow

When a piece of work is finished and verified, commit and push to `aia`.
