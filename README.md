## Oliver Boyd

Self-taught developer from Cumbria, looking for a **Level 6 degree apprenticeship** in software development or digital engineering.

I learn by building things I actually use, then rebuilding them once I understand what I got wrong the first time.

---

### 🧭 LifeOS — [`boydy-78/lifeos`](https://github.com/boydy-78/lifeos)

An AI-powered personal operating system. Fitness, sleep, finances, calendars and tasks pulled out of six apps that never talk to each other, into one dashboard that can answer *"what should I do right now?"*

My life data was scattered and none of it connected. WHOOP knew I slept badly, Strava knew I trained hard yesterday, my calendar knew today was packed — but nothing joined those into a decision. LifeOS does.

**Try it in under a minute — no accounts, no sign-up, no API keys.** Set `NEXT_PUBLIC_LIFEOS_DEMO=1` and the whole app runs on a fictional dataset.

What I built into it:

- **Next.js 16 + React 19 + TypeScript (strict)** on Supabase Postgres — 25 sequential migrations, row-level security on every table
- **Eight third-party API integrations** — health, training, banking, brokerage, two calendar providers and weather — behind one shared client with typed errors, token refresh and rate-limit handling
- **A deterministic decision engine** — scores 11 activity types against recovery, weather, calendar gaps and training load. Pure TypeScript, no AI call, unit-tested
- **Claude agents** with read-only tools over the live data, and a rule engine that fires actions with cooldowns
- **Packaged as a Windows desktop app** with Electron, alongside the web deployment
- **Graceful degradation throughout** — every module renders when its integration is unconfigured, rather than breaking

It's a single-user system and the README says so. It also documents [how it was built](https://github.com/boydy-78/lifeos/blob/main/docs/HOW_THIS_WAS_BUILT.md), including where AI assistance was wrong and how I caught it.

---

### Working with

`TypeScript` · `JavaScript` · `React` · `Next.js` · `SQL / Postgres` · `Supabase` · `Python` · `Java` · `C#` · `Git`

Currently getting better at: testing discipline, API design, and knowing which abstraction to *not* build.

---

### Background

**BTEC Level 3 Extended Certificate in Computing — Distinction.** A Levels in Product Design and Geography. 104 UCAS points.

Two years working in a busy village shop alongside full-time study — opening and closing, cash reconciliation, stock, and solving problems live at the till with nobody to escalate to. It taught me more about reliability than any coursework did.

Competitive endurance cyclist. Structured training in blocks, reviewing the data weekly to decide what changes next — which turns out to be roughly how you build software too.

---

### Get in touch

[LinkedIn](https://linkedin.com/in/oliver-boyd-80053540b) · boydoli@outlook.com
