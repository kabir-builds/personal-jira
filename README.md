<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f1115,50:1c2029,100:2563eb&height=200&section=header&text=Personal%20Jira&fontSize=56&fontColor=ffffff&fontAlignY=38&desc=Jira%20for%20daily%20life%20%E2%80%94%20habits%2C%20goals%2C%20sprints%2C%20tasks&descAlignY=60&descSize=16&animation=fadeIn" width="100%" alt="Personal Jira" />

<img src="https://img.shields.io/badge/React-0f1115?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
<img src="https://img.shields.io/badge/Tailwind_CSS-0f1115?style=flat-square&logo=tailwindcss&logoColor=38BDF8" alt="Tailwind CSS" />
<img src="https://img.shields.io/badge/Three.js-0f1115?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js" />
<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat-square" alt="MIT License" />

</div>

---

A personal, Jira-style board for daily life. Track habits, goals, errands and tasks across life areas, run weekly life sprints, and see your velocity — in a dark, Linear-style UI that works on phone, tablet and desktop.

## Features

- **Board** — Kanban columns (To Do → In Progress → Waiting → Done, customizable), drag-and-drop plus a touch-friendly move menu, column quick-add
- **Life areas** — Health & Fitness, Work & Career, Finance, Home & Errands, Learning, Personal — color-coded, fully editable
- **Issue types** — Task, Habit, Goal (epic), Errand, Bug/Fix, each with its own icon and `LIFE-xxx` key
- **Issue drawer** — Markdown description with checklist, status, priority, sprint, effort points, time estimate, due date, labels, subtasks with progress, linked issues, comments and an automatic activity log
- **Recurring habits** — daily / weekdays / weekly; completing one logs it and schedules the next occurrence exactly once
- **Weekly life sprints** — start, track and complete a sprint; unfinished work rolls to the next sprint or back to the backlog
- **List, Calendar, Insights** — sortable table (stacked cards on phone), due-date calendar with overdue/today/upcoming, velocity, streaks and area breakdown
- **Live KPIs** — Open, Due this week, Overdue, Done this week, all derived from the same data as the board
- **Search & filters** — global search (⌘K), area/type/priority/today filters, `N` for a new issue
- **Your data** — auto-saved locally, JSON export/import backup, clear-sample-data empty state
- **Design** — deep charcoal dark mode with a light theme, a subtle Three.js header backdrop, and calm micro-animations that respect reduced-motion

## Responsive

| Phone | Tablet | Desktop |
|---|---|---|
| Snap-scrolling columns, bottom nav, 2×2 KPIs, full-screen drawer | Icon sidebar, wrapping filters | Expanded sidebar, right-side drawer |

## Docs

- [Architecture](docs/ARCHITECTURE.md) — data model, state and persistence
- [Roadmap](docs/ROADMAP.md) — what's next

## Built by

[Kabir](https://github.com/kabir-builds) — software engineer, illustrator and motion designer in Hyderabad, India.

*First principles. Then build up.*
