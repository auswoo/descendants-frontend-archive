# Descendants of the Great Great Grandma

Real sleep. Real wins.

A cream-editorial, family-tree front-end for the Descendants leaderboard —
recovery, sleep, steps and strain for Austin, Jordan, Ethan, Jadon, Jacob
and Ella (steps guest), ranked live across Daily / Weekly / Monthly /
Lifetime / Versus, with heart-rate, Body Battery ("Right Now") and
sleep-schedule charts.

## Architecture: front-end only, read-only data

This repo contains **no data pipeline**. There are no workflows, no
secrets, no updater scripts and no tokens here.

All data and imagery are loaded read-only from the original board:

- `https://auswoo.github.io/garmin-leaderboard/data.js`
- `https://auswoo.github.io/garmin-leaderboard/seasons.js`
- `https://auswoo.github.io/garmin-leaderboard/assets/…` (photos, sprites, icons)

The original repo, [auswoo/garmin-leaderboard](https://github.com/auswoo/garmin-leaderboard),
is the single source of truth: its updater keeps refreshing the data every
30 minutes exactly as before, and this site simply renders the same
`BOARD_DATA` / `SEASON_DATA` with a different design. Nothing here writes
to, triggers, or otherwise affects the original board — deliberately so,
because a second updater would rotate the Whoop refresh tokens the
original depends on.

The board logic in `index.html` is the original board's logic, unchanged
apart from the data/asset URLs, a handful of chart colour literals
adjusted for the cream background, and an added hero (family tree +
live hero stats read from `BOARD_DATA`).

## Files

- `index.html` — the whole site (markup, theme, board logic, hero)
- `manifest.webmanifest` — add-to-home-screen metadata (cream theme;
  icons served from the original board)
- `icon.png` — touch icon

## Running locally

Any static server works, e.g. `python3 -m http.server`. An internet
connection is required, since data and photos load from the original
board's GitHub Pages site.
