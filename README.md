# Deskboard
**A local-first board and planner that lives on your second monitor.** A desktop app for Windows and macOS that started as a tool for myself.

**Status:** In progress · v0.5.0

![Deskboard preview](https://brentbuilds.pages.dev/img/deskboard.png)

> 🔒 **Source code is private.** This repo is a showcase of the product, its features and its architecture.

![Deskboard board with calendar panel](img/screenshots/deskboard-board.webp)

## Who it's for
People with a two-monitor setup who want their notes, tasks and calendar always visible without living in browser tabs.

## Key features
- **Infinite board** for notes, checklists and links
- **Planner** view
- **Two-way Google Calendar sync**
- **Phone view over local Wi-Fi**
- **Local-first**: your data stays on your machine

![Deskboard Student board](img/screenshots/deskboard-student-board.webp)

## Architecture (high level)
```mermaid
flowchart LR
  U[User] --> APP[Tauri desktop app: React + Tailwind UI]
  APP --> DB[(Local storage)]
  APP <-->|two-way sync| GC[Google Calendar API]
  APP --> LS[Local Wi-Fi server]
  LS --> P[Phone browser view]
```

## Stack
Tauri · React · Tailwind · Google Calendar API · Built with Claude Code

## Contact
[brentbuilds.dev@gmail.com](mailto:brentbuilds.dev@gmail.com) · [LinkedIn](https://www.linkedin.com/in/patrick-brent-santiago)
