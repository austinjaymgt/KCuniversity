# KC University

A personal professional development platform built as a single-file web app. Tracks courses, CEU progress, career milestones, conferences, speaking opportunities, networking contacts, and study notes — all in one place.

---

## What's inside

| Tab | What it does |
|-----|-------------|
| **Dashboard** | Welcome header, live CEU progress, upcoming deadlines, budget overview, quick wins |
| **Courses** | Full course tracker with status, CEU credits, module checklists, and completion details |
| **Notes** | Google Docs launcher organized by topic, with free-form tagging |
| **Conferences** | Event tracker with registration links, urgency badges, budget, and speaking flags |
| **Milestones** | Career goal tracker with subtasks, linked resources, and notes per milestone |
| **Speaking** | Speaking opportunity pipeline from idea through acceptance |
| **Networking** | Contact directory with LinkedIn, social handles, CMM recommender flags, and notes |
| **AI Study** | Study mode launcher for quiz, summarize, explain, and CMP exam practice |

---

## How to use

This is a **standalone HTML file** — no build step, no dependencies, no server required.

1. Download `kc-university.html`
2. Open it in any modern browser
3. Everything runs locally in the browser session

> **Note:** Data is stored in memory during the session. Refreshing the page resets to the seeded data. For persistent storage, see the roadmap below.

---

## Tech stack

- Pure HTML, CSS, JavaScript — zero frameworks
- [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts
- All data lives in JS arrays in the file itself
- Mobile-responsive with a bottom nav bar on small screens

---

## Roadmap

- [ ] Connect Google Drive MCP for live Notes tab integration
- [ ] Persist data to `localStorage` so sessions survive page refreshes
- [ ] Export data as JSON backup
- [ ] Deploy to Vercel or Netlify for PWA / home screen install
- [ ] CMP recertification deadline countdown widget

---

## Built for

**Ostyn** — CMP, Event Master, CMM candidate (late 2026)

---

*Built with Claude — iteratively designed and coded in a single conversation.*
