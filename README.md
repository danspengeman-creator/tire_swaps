# WRX Tire Tracker

A tracker for logging tire swaps/rotations on Dan's WRX.

## How it's built

- `index.html` — the whole app
- Data syncs to a Google Sheet via a Google Apps Script web app
- Hosted on GitHub Pages at `https://danspengeman-creator.github.io/tire_swaps/`

## Making changes

Edit `index.html` and push to `main` for frontend changes. Changes to data syncing require updating the Apps Script project and then updating the `SCRIPT_URL` constant near the top of `index.html` to match the new deployment.
