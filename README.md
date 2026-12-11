# Smart Study Planner

Local-first browser workspace for tasks, goals, notes, flash notes, themes, and a focus timer.

## Overview
Smart Study Planner is a single-page study dashboard. It keeps study data in browser localStorage, so it works without a backend or account.

## Key features
- Task and goal planning
- Sticky notes and flash notes
- Pomodoro-style focus and break timer
- Themes, sound controls, affirmations, and quotes
- Local browser persistence

## Architecture and workflow
```text
┌────────┐ → ┌────────────┐ → ┌────────────┐ → ┌───────────┐
│ Student│   │ JavaScript │   │ localStorage│   │ Dashboard │
└────────┘   └────────────┘   └────────────┘   └───────────┘
```

No ML model or server API is included.

## Tech stack
HTML, CSS, JavaScript, Font Awesome, localStorage, and Vercel static hosting.

## Repository structure
index.html contains the complete interface, styling, and browser logic. vercel.json configures static deployment.

## Installation and setup
Open index.html in a browser, or serve the repository with any static file server.

## API reference
No network API. Browser localStorage stores tasks, goals, notes, preferences, and timer-related state.

## Docker deployment
docker run --rm -p 8080:80 -v %cd%:/usr/share/nginx/html:ro nginx:alpine

Open http://localhost:8080.

## License
MIT. See LICENSE.
