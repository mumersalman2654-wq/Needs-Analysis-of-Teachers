# Teacher TNA & CPD Platform

A Training Needs Analysis (TNA) and Continuous Professional Development (CPD)
platform for **every teaching cadre** — Early Childhood Educators, Primary,
Elementary, Secondary, Higher Secondary, Subject Specialists, and
HeadMistresses/Headmasters/Principals — with two switchable frameworks:

- **Sindh Mode** — domains aligned to the National Professional Standards for
  Teachers (NPST) as used in Sindh's CPD model, with output that maps directly
  onto PITE / STEDA / cluster-based CPD planning, bilingual English/Urdu UI,
  and a CSV export shaped for DEO/PITE-style reporting.
- **General Mode** — a cadre-neutral, TALIS/UNESCO-style competency set for
  use in any education system, anywhere.

It is a **self-hosted, offline-friendly** web app: one small Node server, a
flat JSON datastore (no database server to install), and a installable
(PWA) frontend that keeps working on the school's slow or intermittent
internet connection.

## Why this design

Existing Sindh systems (PITE, STEDA, DCAR, TEMIS) already run large-scale,
government CPD delivery and M&E. This app is deliberately **not** trying to
replace them — it fills a gap they don't: a fast, individual- and
school-level **diagnostic layer** that turns "what training does this
specific teacher/school need, right now" into a ranked, evidence-based list
that a HeadMistress or trainer can act on immediately, and that a teacher can
keep re-checking over time. See `FEASIBILITY.md` for the full analysis of
what already exists and how this complements it.

## Features

- **Dynamic needs-assessment survey** generated per cadre from a JSON
  competency framework (no hard-coded forms — add a domain once, every cadre
  survey updates).
- **Instant gap analysis**: self-rating vs. target level, per competency
  domain, visualised as a radar chart.
- **Training-priority ranking** that blends the measured gap with the
  teacher's own flagged priorities, then maps straight to a library of
  concrete training modules (with a Sindh-specific delivery channel — e.g.
  "Cluster Hub School via PITE/TTI" — or a generic one in General Mode).
- **Individual Development Plan** generator (one click, from the dashboard).
- **CPD log & points**: teachers log completed trainings; hours/points
  accumulate automatically — the backbone of *continuous*, not one-off, PD.
- **Monthly pulse re-check**: retake the survey anytime; a trend line shows
  whether training is actually closing the gap over time.
- **Trainer / Admin (HeadMistress, DEO, PITE trainer) dashboard**: filter by
  cadre/school/district, see an aggregated gap heatmap across all teachers who
  have been assessed, and get ranked **cluster training priorities** — exactly
  the input a cluster-based CPD session needs to be planned well.
- **CSV export** for onward government reporting.
- **Bilingual UI** (English / اردو) with a one-click toggle; RTL layout for
  Urdu.
- **Two-mode switch** (Sindh / General) so the same codebase can be piloted in
  Sindh first, then reused nationally or internationally without rewriting.
- **PWA + offline app-shell caching** so it installs like an app and the
  interface still loads with no signal (data syncs once the connection
  returns).

## Project structure

```
teacher-tna-app/
├── server.js               # Express API + static file server
├── package.json
├── data/
│   ├── frameworks.json      # competency domains per mode/cadre (edit this to add/change domains)
│   ├── recommendations.json # training-module library keyed by domain
│   └── db.json               # created automatically at first run (git-ignored)
└── public/                  # frontend (plain HTML/CSS/JS + Chart.js, no build step)
    ├── index.html
    ├── styles.css
    ├── app.js
    ├── i18n.js
    ├── manifest.json
    └── sw.js
```

## Run it locally

Requires only **Node.js 18+** (no database server, no build step).

```bash
git clone https://github.com/<your-username>/teacher-tna-app.git
cd teacher-tna-app
npm install
npm start
```

Then open **http://localhost:3000** in a browser.

- Pick **Sindh Mode** or **General Mode**, and English/Urdu, from the top bar.
- Create a profile → take the needs assessment → view your dashboard.
- Open the **Trainer / Admin View** to see the aggregate/cluster view (in a
  real rollout this is the HeadMistress/trainer login).

To reset all data, stop the server and delete `data/db.json` — it's
recreated empty on next start.

### Deploying for a school/cluster (not just localhost)

Run it on any small VPS or an office PC on the school network:

```bash
PORT=3000 npm start
```

then have devices on the same Wi-Fi open `http://<server-ip>:3000`. Because
data lives in one JSON file, backing up the platform is just copying
`data/db.json`. For a full district rollout, swap the datastore in
`server.js` for Postgres/MySQL (the API surface stays identical) — flagged as
a roadmap item below.

## Publishing this to GitHub

From inside this folder:

```bash
git init
git add .
git commit -m "Initial commit: Teacher TNA & CPD platform"
git branch -M main
git remote add origin https://github.com/<your-username>/teacher-tna-app.git
git push -u origin main
```

(Create the empty repo first on github.com, then run the commands above.)

## Editing the competency framework

Everything the survey asks is data, not code:

- Add/edit a domain in `data/frameworks.json` under `modes.sindh.domains` or
  `modes.general.domains`. Set `"cadres": "all"` or a list like
  `["headmistress"]` to restrict it to specific cadres.
- Add a matching entry (same `domain` id as the key) in
  `data/recommendations.json` with one or more training modules.
- Restart the server — the survey, scoring, and dashboards update
  automatically, with no frontend code changes required.

## Roadmap (beyond this MVP)

- Swap flat-file storage for Postgres + proper auth (roles: teacher / HM /
  DEO / PITE-trainer) for a multi-district rollout.
- Native mobile wrapper (Capacitor) for offline data capture in areas with no
  connectivity at all, syncing when back online.
- Optional AI-assisted narrative feedback on open-ended reflection questions
  (pluggable — the codebase already isolates the recommendation engine so an
  LLM call could enrich, not replace, the rule-based scoring).
- Item-level Urdu/Sindhi translation of every survey question (domain labels
  are already bilingual; item text currently ships in English, structured so
  translated strings can be dropped in per item).
- Integration hooks for TEMIS so aggregate results can feed existing Sindh
  M&E reporting rather than living in a separate silo.

See `FEASIBILITY.md` for the environment scan and analysis of whether this
model works for trainers and for continuous (not one-off) PD.
