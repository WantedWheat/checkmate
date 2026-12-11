# Pulse

Get student-athletes to show up for each other.

Pulse is a mobile web app that gets student-athletes to each other's games. It shows every event in one place, lets athletes check in at home games with a rotating QR code, and ranks teams on a leaderboard by points per rostered athlete.

**Owner:** built and maintained by Brandon.

**Pilot school:** Fairleigh Dickinson University. FDU's Student-Athlete Advisory Committee (SAAC) runs the program on campus through admin accounts in the app. At FDU, the program runs on Pulse as the Checkmate Challenge, a nod to SAAC's 2011 program of the same name.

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

Event data comes from each school's public athletics calendar feed. FDU's is `https://fduknights.com/calendar.ashx/calendar.ics`
