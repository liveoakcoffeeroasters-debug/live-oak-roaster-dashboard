# Live Oak — Roaster Manager Dashboard

A clean, minimalist dashboard that walks the roaster manager through the
Monday / Thursday tasks, one task at a time: just the task title and any
necessary links, with a **Help** button that opens a step-by-step flowchart,
a **Full list** button showing a progress bar and all
outstanding / completed / skipped tasks, and a **Day Flow** button showing a
color-coded flowchart of the day's tasks in order (colored by category, with
a legend; tap a task to jump to it).

- **Mondays** show all 22 tasks, including the Monday-only tea and green
  coffee inventories (after the shop orders), bag inventory, timecards,
  and Deputy scheduling tasks. Ordering is built into the stickers, tea,
  green coffee, and bags SOPs.
- **Thursdays** show the 17 Monday/Thursday roaster tasks, including the
  roasted coffee and stickers cycle counts at the end of the calculator
  flow and ordering any stickers highlighted red.
- **Tuesdays and Fridays** (cold brew bottling days — batches started
  Monday / Thursday brew overnight, 18–24 hours) open with a big
  "Bottle Coldbrew?" Yes / No screen. Yes shows the bottling flowchart;
  No shows "Have a nice day!". Either way there is a small
  "Continue to dashboard" link to the next roaster day, the answer is
  remembered for that date on that device so it does not nag on every
  open, and a small "Bottle Coldbrew?" link on the dashboard reopens the
  question if the answer needs changing that day.
- On other days it opens on the next roaster day and labels it. Monday /
  Thursday can also be switched manually with the small day switch under
  the date. The main screen is intentionally minimalist — date, Day Flow /
  Full list pills, task title, links, Help, and a big Done button — matching
  the in-app dashboard.

## Running it

`index.html` is a single self-contained file (inline CSS/JS, no external
dependencies), suitable for GitHub Pages: publish this folder and open
`index.html`. It also works opened directly from disk.

## Name and progress storage

Everything is stored **locally in the browser only** (`localStorage`) —
there is no server, no analytics, and no external calls except the task
links themselves, which open in a new tab.

- On first opening, the app asks "What's your name?" and greets the manager
  by name after that. Skipping is fine; the name can be changed any time
  with the "Change name" link at the bottom.
- The Tuesday / Friday "Bottle Coldbrew?" answer is saved per date too.
- Done / skipped marks are saved per date on that device/browser, so
  progress survives closing the page but is not shared between devices or
  people. "Reset this day" (in Full list) clears a day's marks.

## Updating tasks

Tasks live in the `TASKS` array near the top of the `<script>` in
`index.html`. Each task has:

- `id` — stable number (progress is keyed by it; don't reuse ids)
- `title`, `category`
- `schedule` — `"mon_thu"` (Monday and Thursday) or `"monday"` (Monday only)
- `links` — necessary links shown on the task screen, e.g.
  `[{label:"Quick order form", url:"https://…"}]` (use `[]` for none)
- `helpSteps` — one step per line (`\n`-separated); shown as the numbered
  flowchart behind the Help button

Keep tasks in walkthrough order in the array — that is the order the
manager is walked through them.
