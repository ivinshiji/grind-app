# Grind — life dashboard

A personal dashboard for tracking six areas of daily life together: fitness planning,
food/macro logging, daily and one-time tasks, business idea tracking, ethics habits,
and placement/interview-prep habits.

## What it does

- **Fitness** — set a weekly workout plan per weekday, check off today, track a streak.
- **Food** — log meals per day with calories/protein/carbs/fat, see daily totals.
- **Tasks** — recurring daily tasks plus one-off to-dos.
- **Business** — track ideas, their sub-tasks, and a dated progress log per idea.
- **Ethics / Placement** — habit trackers with streak-based tiers (Bronze → Silver →
  Gold → Automatic) and a few starter suggestions.

Everything is editable at any time, and all data is saved locally in the browser
(`localStorage`) — nothing is sent to a server.

## Stack

Plain HTML, CSS, and JavaScript — no framework, no build step, no dependencies.
It's also an installable PWA (`manifest.json` + `service-worker.js` for offline caching).

## How to run

Just open `index.html` in a browser, or serve the folder with any static file server,
e.g.:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`. On a phone/desktop browser that supports PWAs,
you can "install" it from the browser menu for an app-like experience.
