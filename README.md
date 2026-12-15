# Sangforth VC Portal

An operations platform for a venture capital firm. It prepares you for every meeting, turns the
conversation afterwards into reviewed CRM updates, and keeps a running read on the sector around
your portfolio.

**[▶ Watch the product tour](https://palaksanghvi1.github.io/vc-portal-showcase/)** — 14 screens,
about 90 seconds, no sign-up.

**[Open the live demo](http://5.78.222.163:8081)** — one click in as "Partner". Nothing to install.

> The demo is a self-contained environment. Every company, person, meeting and document in it is
> fictional, no external service is contacted, and nothing a visitor does is saved.
> *Source is in a private repository; this is a public write-up of the work.*

---

## What it does

![Home](docs/screenshots/home.png)

**The morning read.** Today's intelligence digest and the day's meetings land on one page, so the
first thing you see is what actually needs you.

![Meeting brief](docs/screenshots/meeting-brief.png)

**Every meeting, prepared.** Before a call, the portal assembles a brief from the CRM record and
recent signals: who the company is, why you're meeting, the questions worth asking, what has changed.
Afterwards, the transcript becomes a summary that lives on the same page — and the CRM changes it
implies are drafted and held for review. **Nothing reaches the CRM until a human approves it.**

![Intelligence](docs/screenshots/intelligence.png)

**The sector, filtered to your portfolio.** News and podcasts are tracked continuously, transcribed,
enriched, and narrowed to what touches the companies you actually hold — then sent as a daily digest.

![Search](docs/screenshots/search.png)

**One search across everything.** Companies, people, briefs, articles and episodes in a single
full-text index, searchable by theme rather than just by name.

---

## How it's built

A deliberately boring, dependency-light stack — chosen so it runs on one small VPS and stays
debuggable years later.

| | |
|---|---|
| **Runtime** | PHP 8.5 (FPM) behind nginx |
| **Storage** | SQLite in WAL mode, 60 tables, FTS5 for search |
| **Front end** | Server-rendered HTML, vanilla JS, no build step |
| **Integrations** | Google Calendar · Gmail · Drive · Attio CRM · Granola · Whisper |
| **AI** | Pluggable per feature — Anthropic, OpenAI or Google, via CLI or API |

**~40,900 lines of PHP across 119 files**, plus ~1,900 lines of JS and ~1,800 of CSS:

| Area | Files | Lines |
|---|---:|---:|
| `includes/` — engine | 50 | 23,749 |
| pages | 17 | 7,505 |
| `admin/` | 11 | 4,866 |
| `cron/` — scheduled jobs | 24 | 3,490 |
| `api/` | 8 | 1,523 |
| `bin/` — tooling | 6 | 823 |

### Engineering decisions worth calling out

**One dispatcher for every AI call.** All nine AI features — brief generation, meeting synthesis,
CRM proposals, deck extraction, chat, and four intelligence pipelines — route through a single
`llm_dispatch($feature, $prompt)`. Each feature is bound in the database to a model and a backend,
so routing changes are a config edit, not a deploy. Swapping a model across the product touches one row.

**Every integration behind one gateway function.** Attio has 54 functions and exactly *one* place it
touches the network. Same for Granola, Gmail, Drive, Calendar and Whisper. That made the demo
environment below possible as a small, auditable change rather than a fork.

**Writes are serialized through an OS-level lock.** SQLite's `busy_timeout` doesn't reliably rescue
`BEGIN IMMEDIATE` in WAL mode when several FPM workers collide, so multi-statement write transactions
queue on a `flock()` instead of racing each other in PHP retry loops.

**Nothing writes to the CRM unattended.** Post-meeting analysis produces *proposals* with a citation
and a rationale, which sit in `pending` until a partner approves them.

---

## The demo environment

The hardest part of this project wasn't a feature — it was making the product safely showable.

`APP_ENV=demo` turns the same codebase into a self-contained showcase. It is **one codebase, not a
fork**, so the demo can never drift from the real product:

- **No database writes.** A `PDO` subclass intercepts `INSERT`/`UPDATE`/`DELETE`/DDL at the driver
  level. Every visitor sees the same seeded baseline, a reload resets anything they did, and two
  people clicking at once can't see each other. The demo is tamper-proof by construction.
- **No outbound network calls.** Each integration gateway returns canned fixtures. Verified with a
  packet capture while exercising every page: **zero packets** to any external host.
- **No credentials.** The seed script wipes the credentials table and `.env`, then repopulates with
  obvious placeholders so the admin screens still look populated.
- **Dates roll forward on their own.** Fixtures are seeded relative to today and re-seed on the first
  page load of a new day. The demo sat untouched for four months and still opened showing meetings
  today, yesterday's with summaries, and tomorrow's with a brief ready.
- **One-click entry.** No account, no password, no OAuth round-trip.

"Generate brief" still works in the demo — it returns pre-written content, cycles between variants
when you press it again, and the result vanishes on reload because it was never persisted.

---

## Screens

| | |
|---|---|
| ![Meetings](docs/screenshots/meetings.png) | ![Admin](docs/screenshots/admin.png) |
| Meetings, each linked to its company | Admin: backend health, model routing, audit history |

---

*Built by [Palak Sanghvi](https://github.com/PalakSanghvi1),
[Pranav Sanghvi](https://github.com/PranavSanghvi) and
[Thomas Bamforth](https://github.com/thomasbamforth).*
