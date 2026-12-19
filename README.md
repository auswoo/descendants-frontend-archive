# Descendants of the Great Great Grandma

Leaderboard

A plain, editorial family-tree front-end for the Descendants leaderboard —
steps, sleep, recovery and strain for Austin, Jacob and Ella (siblings;
Ella is the steps guest), their cousin Ethan, and their uncles Jadon and
Jordan, ranked across Daily / Weekly / Monthly /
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
apart from the data/asset URLs, chart colour literals adjusted for
the light/dark backgrounds, and an added hero (family tree with a
Steps / Sleep / Recovery / Strain toggle, tree numbers, leader
highlight and a big stat that all follow both the metric toggle
and the Daily / Weekly / Monthly / Lifetime / Versus period
control, which sits above the tree (with Yesterday/Today under it
in Daily) because it changes what the tree shows —
daily values, weekly/monthly aggregates, lifetime category weeks
won, or the Versus head-to-head with the other four dimmed — and
a short standings summary sentence
read from `BOARD_DATA`, set as the page's main headline under the
eyebrow. The accent leader highlight appears only in the tree,
marking the selected metric's leader; points-list photos all have
the same neutral border). Tapping a person's photo (family
tree, points list or Versus) opens a full-screen detail sheet with
their today / points breakdown / this week / last 30 days / steps
trend / lifetime stats, all computed in the browser from the same
data.
The theme defaults to the phone's system setting
(`prefers-color-scheme`) on a first visit — off-white in light mode,
near-black in dark mode, same layout and typography either way —
with a manual sun/moon toggle button in the header. A manual choice is
saved in `localStorage` (`descendants-theme`) and wins over the
system setting on return visits; it is applied before first paint,
so there is no flash of the wrong theme.

## Files

- `index.html` — the whole site (markup, theme, board logic, hero)
- `manifest.webmanifest` — add-to-home-screen metadata (light colours;
  a manifest cannot switch themes, so the page's `theme-color` meta
  tag is updated by script to match the selected theme. Icons are
  served from the original board)
- `icon.png` — touch icon

## Running locally

Any static server works, e.g. `python3 -m http.server`. An internet
connection is required, since data and photos load from the original
board's GitHub Pages site.
