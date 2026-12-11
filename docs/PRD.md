# Pulse: Product Requirements (MVP)

*Working name, which may change. At FDU, the program runs on Pulse as the Checkmate Challenge, reviving SAAC's 2011 program of the same name, which gave teams points for supporting each other.*

Status: draft, December 2026. Owner: Brandon, who created and maintains the app. Pilot school: FDU, where SAAC runs the program on campus.

---

## 1. Problem

FDU SAAC has a hard time getting student-athletes to show up for other teams' games.

- Athletes don't know what's happening. The schedule is spread across 20+ sport pages.
- Beyond goodwill, there's no reason to go and no way to see who else is going.
- SAAC has no simple way to reach athletes about events or to measure whether anything it tries is working.

## 2. Who it's for

| Group | Role in the MVP |
|---|---|
| **FDU student-athletes** | Primary users. Check in, earn points for their team. |
| **SAAC reps** (about 40, 1 to 2 per team) | Sign their teammates up. Can act as hosts at games. |
| **Admins** (SAAC exec board, athletics marketing staff) | Manage points, spotlight games, announcements, hosts, rosters. |
| **Hosts** | Whoever is at a game showing the check-in code. |
| Later: all FDU students, clubs, other schools | Not in the MVP. The data model is ready for them. |

**Ownership.** Brandon owns the app: the code, the GitHub repo, and the hosting and database accounts. FDU is the first school using it. At FDU, SAAC runs the program day to day through admin accounts, and athletics marketing supplies prizes. Each school that joins later runs its own program on the same app.

## 3. Goals for spring 2027

1. **100+ athletes signed up** by mid-March.
2. **At least half of sign-ups check in** to one or more games. (A sign-up who never checks in isn't really a user.)
3. **More athletes at spotlight games** than before. Get a rough baseline from SAAC reps in January.
4. **SAAC and athletics can run it without Brandon touching code.**

## 4. MVP features

### Calendar
- Anyone (signed in or not) can see every FDU event in one list, filter by sport and Home/Away, and see "This week's home games" at the top.
- Events sync automatically once a day from the FDU athletics ICS feed (see section 6).
- Each event links to its page on fduknights.com.

### Accounts
- Sign in with an `@student.fdu.edu` email and a 6-digit code (no password). Use a typed code rather than a magic link: a link can open in a different browser than the installed app and lose the sign-in.
- On first sign-in, pick your team and display name.
- Before launch, set up a real email sender (custom SMTP, for example Resend) in Supabase. The built-in sender is for testing only: it sends about 2 emails an hour, and only to your own team's addresses.
- Even with custom SMTP, Supabase defaults to about 30 sign-up emails an hour. **Raise that limit before the SAAC meeting where 40 reps sign up at once.**

### Check-in
- A host opens **Host Mode** for a home game and shows a QR code that changes every 30 seconds.
- An athlete scans it with the phone's normal camera, which opens the check-in link. If they're signed in, they're checked in. If not, they sign in and then land back on the check-in.
- One check-in per person per event.
- You can't earn points at your own team's game (you're playing in it).

### Points and leaderboards
- Each home game is worth **10 points**. **Spotlight games** (picked by admins, usually teams that rarely draw a crowd) are worth **double**.
- **Team leaderboard** ranks teams by *points per rostered athlete* (team points divided by roster size), so a big team like track doesn't automatically beat a small team like tennis.
- **Individual leaderboard** shows the top 10, with first name, last initial and team.
- Each athlete can see their own points and check-in history.

### Admin
- Set roster size per team.
- Mark spotlight games, change point values, hide events.
- Give or remove the host role.
- Post announcements that show at the top of the home screen.
- Export check-ins as CSV, for prizes and reports to athletics.

## 5. Check-in design

The goal is to make checking in hard when you're not there and easy when you are.

1. The host opens `/host/[eventId]`. The page shows a QR code for
   `https://<app>/checkin?e=<eventId>&t=<token>`.
2. **Token** = HMAC-SHA256(server secret, eventId + current 30-second time slot), shortened to about 10 characters.
   *HMAC is a signature that only the server can produce, because only the server knows the secret. Nobody can make a valid code, and since it changes every 30 seconds, a screenshot posted in a group chat stops working almost right away.*
3. The server accepts a check-in only if **all** of these are true:
   - the token matches the current or the previous time slot (a little grace for slow phones)
   - the current time is between 60 minutes before the start and 60 minutes after the end (for all-day events, any time that day)
   - the user is signed in and isn't on the team that's playing
   - the user hasn't already checked in to this event
4. **Optional location check:** the browser asks for location. If the phone is within about 400 m of the venue, set `location_verified = true`. Never block a check-in on this, because indoor GPS is unreliable. Never store the coordinates.
5. Fallback if hosts are a problem: one printed QR per event that only works during the event window. It's weaker but simpler. Decide after the beta.

## 6. Data source: FDU athletics ICS feed

An ICS (iCalendar) file is the standard calendar format that Google and Apple Calendar subscribe to. FDU's athletics site runs on SIDEARM and publishes one for the whole department, so there's no scraping.

- **URL:** `https://fduknights.com/calendar.ashx/calendar.ics`
- As of Dec 2026: about 181 events, Nov 2026 to May 2027
- Fields per event: `UID`, `DTSTART`, `DTEND`, `LOCATION`, `SUMMARY`, `DESCRIPTION`, `URL`
- Example `SUMMARY`: `Fairleigh Dickinson University Women's Soccer vs #3 Stonehill - Semifinal`. Finished games get a bracketed result prefix such as `[W]`.
- Example `LOCATION`: `Hackensack, N.J., Bogota Savings Bank Center` or `Teaneck, N.J., Macron Stadium`
- Times are UTC. Some events are all-day (`DTSTART;VALUE=DATE:...`). Some locations are `TBD`.

**Parsing rules**
- Use `UID` as the stable key and **upsert** (insert new events, update changed ones).
- Strip any bracketed result prefix (`[W]` and similar) before parsing.
- Sport = the text between `Fairleigh Dickinson University ` and ` vs ` / ` at `.
- Opponent = the text after `vs` / `at`, minus rankings (`#3`) and suffixes (` - Semifinal`).
- **Home = the location matches a known FDU venue (Hackensack or Teaneck). Don't go by the word "vs":** some "vs" events are at neutral or opponent sites. Fencing meets, for example, are often away.
- Keep a list of FDU venues with coordinates in a config file.
- Never delete an event that has check-ins. If it disappears from the feed, mark it hidden.
- Save a copy of the feed as `tests/fixtures/fdu-calendar.ics` for tests.
- SIDEARM runs the athletics sites for hundreds of schools, so for many of them a second school should just be a new `schools` row with a different feed URL. Check each school's feed before you promise it.

## 7. Data model (first pass)

```
schools        id, name, slug, ics_url, email_domain
teams          id, school_id, name, sport_key, roster_size
profiles       id (= auth user id), school_id, display_name, team_id, role ('athlete' | 'host' | 'admin')
events         id, school_id, source_uid (unique), sport_key, title, opponent,
               starts_at, ends_at, all_day, venue, is_home, points, is_spotlight, hidden, url
checkins       id, school_id, event_id, user_id, created_at, location_verified
               unique (event_id, user_id)
announcements  id, school_id, title, body, created_by, created_at
```

## 8. Privacy and permissions

- Collect only email, display name, team and check-ins.
- Location is checked in the browser and stored only as pass/fail.
- Public leaderboards show first name and last initial only.
- Row Level Security on every table. Only admins can read everyone's check-ins.
- A one-page privacy note in plain English, linked from the sign-in screen.
- A school can ask for a CSV export of its data, or for its data to be deleted, at any time.

## 9. Not in the MVP

Native apps, other schools, a general-student mode, a prize store, push notifications, chat or social features, GroupMe bot.

## 10. Open questions (settle before launch)

- [ ] **Compliance:** can athletes get merch or prizes for attending other teams' games? Are team-level rewards (a trophy, a team meal) simpler? Ask the athletics compliance office in writing.
- [ ] **Partnership:** when you pitch athletics, confirm in a short follow-up email that you own the app, FDU is the pilot school, and you'll export or delete FDU's data whenever they ask.
- [ ] **Branding:** may FDU's program use the FDU name and Knights marks inside the app? Who approves? Keep the design unbranded until someone says yes.
- [ ] **Prizes:** what can athletics marketing provide, and when (monthly, or end of season)?
- [ ] **Admins:** who runs this after the current SAAC exec board turns over?
- [ ] **Roster sizes:** take them from the fduknights.com roster pages, or have SAAC reps confirm them?
- [ ] **Baseline:** about how many athletes show up to other teams' games now?
