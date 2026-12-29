# Architecture

Personal Jira is a single-page React app with one live dataset. Every number on screen — KPIs, column counts, subtask progress, Insights — is derived from that dataset, so views can never disagree.

## Data model

- **Issue** — key (`LIFE-xxx`), title, Markdown description, type (Task / Habit / Goal / Errand / Bug), status (column), life area, priority, sprint, effort points, time estimate, due date, labels, subtasks, linked issues, comments, activity log, recurrence rule, completion history, archived flag, sort order
- **Life area** — name + color (Health & Fitness, Work & Career, Finance, Home & Errands, Learning, Personal by default)
- **Sprint** — name, goal, start/end dates, state (planned / active / completed)
- **Label** — name + color
- **Column** — workflow status, customizable in Settings

## State & persistence

- All state auto-saves on every edit (leading-edge save, flush on page hide)
- A synchronous local mirror keeps the newest copy; on load, newest copy wins
- JSON export/import round-trips the full workspace (issues, areas, sprints, labels, columns, theme)
- Import and storage parsing are validated and hardened; a bad file can't wipe good data
- Sample data is clearly labeled and clearable; restoring it merges without destroying custom issues

## Recurrence

Completing a recurring habit logs the completion, moves the instance to Done, and spawns exactly one next occurrence (daily / weekdays / weekly) — repeated clicks don't duplicate.

## Design system

- Deep charcoal dark theme (`#0f1115` background, `#161920` columns, `#1c2029` cards, `#2a2f3a` borders) with a matched light theme
- One spacing scale, one radius scale, consistent control heights and icon sizing
- Three.js particle-wave backdrop confined to the header band: lazy-loaded, DPR-capped, pauses off-screen, static under `prefers-reduced-motion`, absent without WebGL
- Animations are transform/opacity only, 150–400ms, reduced-motion respected
- Responsive: snap-scrolling columns + bottom nav on phone, icon sidebar on tablet, expanded sidebar + drawer panel on desktop
