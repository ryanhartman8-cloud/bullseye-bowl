# Bullseye Bowl

Arcade football played one throw at a time on a backyard target net. Static web app, no build step, installable to a phone's home screen and playable offline after the first visit.

## Files
- `index.html`: the whole game (HTML, CSS, JS)
- `manifest.webmanifest`, `icons/`: home-screen install
- `sw.js`: offline support (network-first for the page, so updates show up on the next load)
- `netlify.toml`: publish directory and cache headers

## Deploy
Netlify project: **bullseye-bowl** (https://bullseye-bowl.netlify.app)

- **From GitHub (recommended):** push this folder to a repo, then in Netlify go to the bullseye-bowl project, choose Project configuration → Build & deploy → Link repository, and pick the repo. Leave the build command empty; the publish directory is `.` from `netlify.toml`. Every push redeploys.
- **By hand:** open the project's Deploys tab on a computer and drag this folder onto the drop area.

## Install on a phone
Open the site in Safari (iPhone) or Chrome (Android), then Share → Add to Home Screen. Saved games, seasons, tournaments, stats and badges are kept on that device.
