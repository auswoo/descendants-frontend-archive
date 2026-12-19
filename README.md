# Descendants of the Great Great Grandma

Leaderboard

A plain, editorial family-tree front-end for the Descendants leaderboard —
steps, sleep, recovery and strain for Austin, Jacob and Ella (siblings;
Ella is the guest, Apple Health (iPhone), steps/distance only),
their cousin Ethan, and their uncles Jadon and Jordan. One period dropdown chip (Today / Yesterday / Week / Month /
All time, divider, Versus — Versus is omitted in Charts, where it
falls back to Today) and three views in a fixed bottom tab bar: Tree (family tree with its Steps / Sleep / Recovery /
Strain switcher, and the big period-aware number), Rankings (points
at the top, then the full Steps / Sleep / Recovery / Strain boards
with anyone who has no data in a board collapsed into one line;
All-time tally; Versus selectors and comparison boards) and Charts
(heart rate, Body Battery, "Right Now", sleep schedule, and period
trends). The headline and period chip stay at the top of every view; the
Tree / Rankings / Charts tab bar is fixed at the bottom.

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
and the Today / Yesterday / Week / Month / All time / Versus period
row, which stays visible in every view because it changes what
the tree shows —
daily values, weekly/monthly aggregates, lifetime category weeks
won, or the Versus head-to-head with the other four dimmed — and
a short standings summary sentence
generated from the selected period's overall points (Versus gets a
head-to-head sentence; Charts gets a short period title), drawn
from template pools per case (leader, tied first, last-place gap
tiers, all-tied/all-zero, Versus outcomes) and picked
deterministically by hashing the data date, period and names, so
the same day always shows the same sentence while different days
rotate through the variants, set as
the page's main headline under the eyebrow, with the period named
in the Updated line. The accent leader highlight appears only in the tree,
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
