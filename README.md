# Checkmate

Get FDU student-athletes to show up for each other.

Checkmate is a mobile web app run by FDU SAAC. It shows every Knights event in one place, lets athletes check in at home games with a rotating QR code, and ranks teams on a leaderboard by points per rostered athlete. The name revives SAAC's 2011 Checkmate Challenge.

**Status:** building the MVP over winter break 2026-27; target launch is the first week of spring classes.

## Docs

- [`docs/PRD.md`](docs/PRD.md): what we're building and why (the spec)
- [`docs/ROADMAP.md`](docs/ROADMAP.md): milestones, dates, launch plan
- [`CLAUDE.md`](CLAUDE.md): instructions Claude Code reads at the start of every session

## Stack

Next.js + TypeScript, Tailwind CSS, Supabase (Postgres + Auth), Vercel, GitHub Actions.

## Run it locally

```bash
npm install
cp .env.example .env.local   # then fill in your Supabase keys
npm run dev
```

## Data

Event data comes from the public FDU athletics calendar feed: `https://fduknights.com/calendar.ashx/calendar.ics`
