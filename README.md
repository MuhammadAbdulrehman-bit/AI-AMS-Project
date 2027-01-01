# AI-AMS Demo — National Savings Pakistan

A static, front-end-only demo of an AI-Enabled Appointment Management System (AI-AMS) for Central Directorate of National Savings (CDNS) branches. Five linked HTML pages walk through the citizen booking flow and the staff side (counter queue and branch-manager dashboard).

> **This is a UI demo, not a working system.** There is no backend, no database, and no AI model in this repo. All data (branches, slots, queue, KPIs, charts) is hardcoded in the pages, nothing is saved between pages or visits, and the "AI agents" described on the landing page are concept copy, not implemented features. It is built to show the intended experience.

![AI-AMS landing page (static mock UI)](docs/screenshot.svg)

## Pages

| File | What it shows |
|---|---|
| `index.html` | Public landing page: how-it-works steps, the proposed AI agents (Geo-Smart Assistant, Load Balancer, Conflict Resolver), and KPI section — all static marketing content |
| `booking.html` | 6-step citizen booking wizard (see below) |
| `staff-login.html` | Staff login with Counter / Manager role selector |
| `counter.html` | Counter staff queue dashboard |
| `manager.html` | Branch manager KPI dashboard |

## What actually works in the browser

- **Booking wizard** (`booking.html`): step navigation with progress indicator, CNIC input auto-formatting (`#####-#######-#`), OTP boxes that auto-advance as you type, selectable service cards (8 National Savings services with durations), selectable branch cards (4 Islamabad branches), and a generated time-slot grid (09:00–14:30, some slots pre-marked Booked). The final step builds a confirmation summary from your selections with a randomly generated reference number. The OTP is never sent or verified, selections are kept only in page memory, and the booking is not stored anywhere.
- **Staff login** (`staff-login.html`): choosing a role and clicking Sign In routes to `counter.html` or `manager.html`. The employee ID/password fields are prefilled demo values and are not checked — there is no authentication.
- **Counter dashboard** (`counter.html`): live clock, a hardcoded queue of 8 tokens, and working Call Next / Complete / No-Show actions that mutate the in-memory queue and re-render it, plus a serving elapsed timer. Reloading resets the queue.
- **Manager dashboard** (`manager.html`): live clock, bar and donut charts drawn from hardcoded arrays, static KPI cards, and an Emergency Closure button that shows confirm/alert dialogs only — no SMS is sent and no appointments are changed.

## Tech stack

- Plain **HTML, CSS, and vanilla JavaScript** — one self-contained file per page, no framework or build step
- Google Fonts (Playfair Display + DM Sans) loaded from CDN; pages still render offline with fallback fonts
- **Node.js `serve`** package only as a static file server for deployment (`package.json`); Railway/Nixpacks config included

## Run locally

No server needed — open `index.html` in any browser.

Or serve it the way the deployment does:

```bash
npm install
PORT=3000 npm start
```

(`npm start` runs `serve . --listen $PORT`, so `PORT` must be set; on Windows use `set PORT=3000` first, or just open the HTML file directly.)

## Deploy to Railway

1. Push this folder to a GitHub repository.
2. On [railway.app](https://railway.app), create a **New Project → Deploy from GitHub repo** and select the repository.
3. Railway detects `package.json` (via `railway.toml` / `nixpacks.toml`, Node 20), runs `npm install`, and starts with `npm start`. Railway provides `PORT` automatically.
4. Use the generated public URL to share the demo.

## Project structure

```
AI-AMS-Project/
├── index.html         # Landing page
├── booking.html       # 6-step citizen booking wizard
├── staff-login.html   # Role selector login (demo, no auth)
├── counter.html       # Counter queue dashboard (hardcoded queue)
├── manager.html       # Manager KPI dashboard (hardcoded data/charts)
├── package.json       # Static server (serve) for deployment
├── railway.toml       # Railway build/deploy config
└── nixpacks.toml      # Nixpacks Node 20 config
```

## Limitations / not implemented

- No backend, database, or persistence: bookings, queue changes, and logins vanish on reload and are not shared between pages (a booking made in `booking.html` never appears in the counter queue).
- No AI: branch recommendation, load balancing, and conflict resolution exist only as landing-page descriptions; branch/slot availability is fixed in code.
- No real identity verification (CNIC/OTP are format-only), no staff authentication, no SMS/email notifications, and the emergency-closure flow is dialogs only.
- Demo credentials are prefilled in `staff-login.html` for presentation convenience — they grant nothing, since there is no auth behind them, but they should not be mistaken for real accounts.

## Environment variables

| Name | Required | Purpose |
|---|---|---|
| `PORT` | For `npm start` only | Port for the `serve` static server (set automatically by Railway) |

## Author

Muhammad Abdul Rehman — [github.com/MuhammadAbdulrehman-bit](https://github.com/MuhammadAbdulrehman-bit)
