# Dashy Daily — Project Context

This file is the onboarding/brain-dump for anyone (human or AI assistant) picking up
work on this project in a **fresh chat** with no memory of prior sessions. Read this
top to bottom before touching anything. It's kept in the repo so it travels with the
code regardless of which chat, machine, or assistant is working on it.

If you're an AI assistant: also read `CLAUDE.md` for standing authorizations (what
you're pre-approved to do without asking each time).

---

## 1. What this is

**Dashy Daily** is a daily operations dashboard for a GP medical practice (YourGP
Canberra). Reception/admin staff upload call-centre and task data once a day; the
site turns it into a readable report (call volumes, critical-task streaks, Cloop
queue stats, staff/doctor leave) and keeps a historical archive, one folder per date.

- **Live site:** Vercel project `dailyreport-x15l`, deployed from the `main` branch.
- **Repo:** `AtifWan/dailyreport` on GitHub.
- **Primary user:** the practice's Daily Reporting workflow owner. Call Logs exports
  are usually provided by a colleague (seen in commit history / Teams as Chloey Leow).

## 2. Branch model — this is the part that trips people up

There are **three branches with different jobs**. Mixing them up is the single most
common source of confusion.

| Branch | Purpose | What lives here |
|---|---|---|
| `claude/zip-component-analysis-0jm9or` | **The daily data-pipeline branch.** This is the repo's default/HEAD branch on GitHub. | Only `assets/data/reports/` (the report JSON archive) + `scripts/` (the PDF/CSV parsers). Deliberately does **not** carry the latest `api/` or `assets/js/` app code — those live on `main`/the app branch and never get merged backward onto this one. |
| `main` | **Production.** This is what Vercel deploys. | Everything: the app code (`api/`, `assets/js/`, `index.html`, …) *and* a copy of the report data (kept in sync by merging the daily branch in). |
| `dashy-daily/report-checklist-workflow` | **Website app-code development branch.** | Changes to the Report Checklist / Generate UI (`assets/js/pages/checklist.js`), the Generate API (`api/generate/*.py`), etc. Gets merged straight into `main` when a fix/feature is ready — it does **not** go through the daily data branch. |

**The data flow, one-way:**
```
claude/zip-component-analysis-0jm9or  ──merge──>  main  <──merge──  dashy-daily/report-checklist-workflow
     (data commits land here first)      (prod)      (app-code commits land here first)
```

**Standing authorization** (see `CLAUDE.md`): after committing new report data to the
daily branch, merge it into `main` and push, `--no-ff`, no need to ask each time. App-code
branch merges to `main` are not blanket-pre-authorized the same way, but have been done
with the user's explicit go-ahead in-session (e.g. "yes, fix it now").

**Merge-conflict gotcha:** `index.json` and a given date's `leave.json` are sometimes
committed independently to *both* `main` and the daily branch by the website's own
backend (via GitHub's Contents API — see §5), which gives them no shared git ancestry
for that one file. A later `git merge` of the daily branch into `main` can then report
an add/add or content conflict that **is not a real disagreement** — both sides usually
hold identical or compatible content, just arrived at via different commits. Established
safe procedure: `git merge --abort`, diff `origin/main`'s content against the daily
branch's *pre-fix* content to confirm they're otherwise identical, then apply the same
fix directly to `main` with `git show <daily-branch>:<path> > <path>` + commit + push,
explaining the git-ancestry-gap reasoning in the commit message. If a conflict ever looks
like a **real** content disagreement, stop and ask the user — don't guess.

## 3. Data model

```
assets/data/reports/
  index.json                 # { "dates": [...sorted ISO dates...], "latest": "YYYY-MM-DD" }
  2026-12-04/
    overview.json             # the assembled "front page" — built from the other 4
    tasks.json                # Critical Daily Tasks checklist + streaks
    call-logs.json             # inbound/outbound call stats for the day
    cloop.json                 # Cloop queue/email metrics for the day
    leave.json                 # Staff & Drs weekly leave grid
```

- `index.json`'s `"latest"` is what the dashboard shows by default; `"dates"` is what the
  date-picker will let you navigate to (see `assets/js/datepicker.js` — a date not in this
  list is invisible in the UI even if its folder exists).
- Every JSON file has its own `_source` (and often `_note`) field documenting provenance
  and any known data-quality quirk for that date. **Read it** before assuming a number is
  wrong — most "weird" numbers are already-documented quirks, not new bugs.
- A report is only "complete" once all four of `call-logs.json` / `cloop.json` /
  `tasks.json` / `leave.json` exist for that date; only then can `overview.json` be built
  and `"latest"` advanced.

## 4. How a day's report actually gets built — three paths

### Path A (primary, current): the website's own Generate flow
`assets/js/pages/checklist.js` → `/api/generate/report.py` (on `main`).

- Staff drag the raw CSV exports (Call Logs: `ExportCallRecords_*`, `InboundCalls_*_Detailed`,
  `CallQueue_Detailed_*`; Cloop: `Real Time Metrics Report*`, two `Historical Metrics
  Report*`) into the Report Checklist page. Validated **entirely client-side**, parsed
  text stashed in browser `localStorage` (not sent anywhere yet).
- Clicking **"Generate today's report"** POSTs everything to `/api/generate/report`,
  which parses it server-side, writes `call-logs.json` / `cloop.json` / `tasks.json` /
  `leave.json`, and — critically — reads the **actual report date from the Call Logs'
  own `CallDateTime` column**, never from "today". Call Logs are routinely uploaded a
  day (or, after a weekend, several days) behind.
- It then usually *also* builds `overview.json` and advances `"latest"` instantly, via
  `build_overview_json` (deterministic rules + two cross-check tolerances —
  `CALL_LOGS_GRAND_TOTAL_GAP_THRESHOLD`, `EMAIL_HANDLED_AGENT_GAP_THRESHOLD` — read its
  own docstring). It only *doesn't* finish this last step when something needs a human's
  eyes (an unmatched Cloop agent name, a cross-check gap bigger than tolerance, or an
  earlier date still pending) — that's what the dialog's "still needed" list after
  Generate is telling you.
- Staff & Drs Leave is typed directly into a weekly grid (not a CSV), saved via
  `/api/generate/leave-grid.py` — see the gotcha in §6.

### Path B: the daily OneDrive-check scheduled routine (STEP 1–6)
A scheduled trigger fires once a day (cron, UTC) with a long, explicit 6-step prompt.
In practice this has been **mostly inert for weeks** — see §7 — because the actual raw
PDF/CSV exports it expects in OneDrive haven't been landing there; Path A above has
been doing all the real work. The steps, briefly:

1. **STEP 1** — look in the practice's OneDrive `Reports` folder for a new daily PDF
   (filename pattern `Daily Operations Report - Nth Month YYYY.pdf`), strictly after
   `index.json`'s `"latest"`. Cross-checks the cover date against the PDF's own internal
   signals (trend-chart labels, Cloop extraction note, leave-page week header, sequential
   report number) — printed cover dates have been wrong before.
2. **STEP 2** — extract all 5 files from the PDF via text extraction (not pixel-reading),
   using the most recent existing date as the exact schema template. A specific
   cross-check tripwire: a new day's 10-point trend array, positions 1–9, must equal the
   immediately-preceding day's positions 0–8 — any mismatch gets written through with an
   explanatory `_note`, never silently "corrected".
3. **STEP 3 / 3b** — commit to the daily branch, rebuild the dashboard Artifact bundle
   (`scripts/build-artifact.py`), republish it, then merge daily branch → `main` (the
   standing-authorized action).
4. **STEP 4** — tell the user, but only if something actually happened or needs their
   eyes (new report processed, cross-check mismatch, merge conflict). A quiet day needs
   no message.
5. **STEP 5** — independently of 1–4: look for raw Call Logs/Cloop CSV exports in their
   own OneDrive folders, parse them with `scripts/parse_call_logs.py` /
   `scripts/parse_cloop.py` (deterministic, not PDF-based), commit, then (STEP 5e) try to
   push a status update to the website's checklist via a GitHub Actions workflow dispatch
   — **this step has been broken since 2026-10-07** (see §7).
6. **STEP 6** — a safety net: walk `index.json`'s dates right after `"latest"`; for the
   first one that has all 4 source files but no `overview.json`, build it (same rules as
   Path A) and advance `"latest"`. This is what catches dates that came in via Path A's
   raw-CSV side-door without ever hitting the "instant" Generate button, or that Path A
   deliberately stopped on.

### Path C: manual historical backlog (paused, do not touch without asking)
Older PDFs (roughly May–October 2026) were processed by hand, including a known data
gap around Aug 4–7. This backlog is explicitly paused — STEP 1 above is told to ignore
every PDF in the OneDrive folder that isn't strictly after `"latest"`, specifically so
it never touches this backlog. Don't resume it unless the user explicitly asks.

## 5. Key files

| File | What it does |
|---|---|
| `api/generate/report.py` | The Generate endpoint. `build_overview_json`, `build_leave_json`, `find_prev`/`immediate_prev_date` (carry-forward search — **only looks strictly *before* the target date**, see §6 gotcha). |
| `api/generate/leave-grid.py` | Saves the typed weekly leave grid. `add_date_to_manifest` registers the save's date in `index.json` so the date-picker can actually show it (this was a real bug once — see §6). |
| `api/generate/call-logs.py`, `api/generate/cloop.py` | Earlier/alternate generate-related endpoints — check these still exist on whichever branch you're on (the daily branch's `api/` is stale, see §2). |
| `assets/js/pages/checklist.js` | The Report Checklist / Generate page. Client-side CSV validation, `localStorage`-backed upload readiness tracking, the Generate button's gate logic. |
| `assets/js/datepicker.js` | Dashboard date picker — only shows dates present in `index.json`'s `"dates"` array. |
| `scripts/parse_call_logs.py`, `scripts/parse_cloop.py` | Deterministic raw-CSV parsers for Path B/STEP 5. Filter out non-reception phone lines / the "Failed Communication" queue; read `--known-staff-dir assets/data/reports` by default. |
| `scripts/detect_reports.py` | Filename/date parsing logic for the OneDrive PDF folder (STEP 1 mirrors this). |
| `scripts/build-artifact.py` | Rebuilds the dashboard bundle published as a Claude Artifact (separate from the Vercel site — a convenience preview, not production). |
| `api/checklist/*.js` | The remote checklist-status board (Vercel KV-backed) — see the known 403 issue in §7. |

## 6. Known bug *patterns* (so these don't get re-diagnosed from scratch)

**(a) The Leave grid always saves under the browser's own "today" (Canberra time), with
no way to pick a different date.** This causes two distinct failure modes that have
each hit production:

- *Invisible save*: a Leave-only save has no `overview.json`/`call-logs.json`/etc. to
  anchor it, so without `add_date_to_manifest` registering it in `index.json`, the date
  is committed but has nowhere to be viewed — the date-picker won't show it. **Fixed**
  in `leave-grid.py`.
- *Wrong-week save*: if "today" in Canberra is chronologically *after* the Monday the
  week's grid actually describes (e.g. saved Tuesday morning for a grid describing
  Monday–Friday), `build_leave_json`'s carry-forward search — which only looks *strictly
  before* the target date — can't see it when generating the earlier date's report, and
  fails with a "looks like a new working week" error. **Established fix pattern**:
  backfill a copy of that `leave.json` under the correct earlier date (same content,
  only `reportDate`/`reportTitle` changed, plus a `_source` note cross-referencing the
  original), and register that date in `index.json` too. This has recurred more than
  once — if a Leave save seems to "not show up" or a report generation fails with a
  working-week error, check this first.

**(b) The Report Checklist's upload readiness can silently desync from what's actually
saved.** Every Call Logs/Cloop CSV is stashed as full text in `localStorage`, bucketed
by calendar day, with (before the 2026-12-07 fix) **no cleanup ever** — not even after
a successful Generate. Weeks of daily use fills the browser's storage quota, and the
failed write used to be swallowed silently, so the upload log still showed a false
"✓ ready to generate" for a file that never actually saved, while the Generate button's
own readiness check (reading the same, now-incomplete storage) stayed stuck on
"Still need: Call Logs" forever. **Fixed** 2026-12-07: `saveEntry` now reports success/
failure, a failed save shows up honestly in the log, old days get swept out of storage
automatically on every page load (`pruneOldChecklistEntries`), and a successful Generate
clears that day's own bucket too. If this symptom reappears (files look "ready" but
Generate stays disabled), the first thing to check is whether this cleanup is somehow
not running, **not** to re-diagnose from zero.

**(c) `git merge` conflicts on `index.json`/a `leave.json` between the daily branch and
`main`** — covered in §2. Not a real conflict; use the established abort-and-verify
procedure.

## 7. Open / known-broken things as of 2026-12-07

- **STEP 5e's checklist-status sync is broken** (confirmed 2026-10-07): dispatching the
  `sync-checklist.yml` GitHub Actions workflow 403s with "Resource not accessible by
  integration" — the GitHub App connected to automated sessions doesn't have "Actions:
  Read and write" permission on this repo. Fix needs either that permission grant, or
  running the workflow by hand from the repo's Actions tab in the meantime.
- **The dedicated OneDrive "Call Logs"/"Cloop" folders that Path B/STEP 5 used to read
  from have gone stale** — their old folder IDs no longer resolve. In practice nothing
  of substance has landed in OneDrive for these exports in a long time regardless; Path
  A (the website's own upload flow) has been carrying essentially all recent days. If
  Path B/STEP 5 is ever revived, these folders need re-locating/re-creating first.
- **The Microsoft 365 connector has needed repeated manual re-authorization** from the
  user's side (claude.ai connector settings) — it cannot be fixed from inside a session.
- No `gh` CLI / GitHub MCP tool access is guaranteed consistent across sessions/tools —
  check what's actually available (`gh api` REST vs. `mcp__github__*` tools) before
  assuming either exists.

## 8. For a brand-new chat picking this up

1. Read `CLAUDE.md` for what you're pre-authorized to do without asking.
2. Figure out which branch you're actually on and why (§2) before touching anything —
   this is the #1 way to get confused on this project.
3. Check `assets/data/reports/index.json`'s `"latest"` vs `"dates"` to see where the
   pipeline currently stands.
4. If something "isn't showing up" or "stays pending", check §6's known patterns before
   assuming it's a new bug.
5. Any report-data commit to the daily branch gets merged into `main` immediately
   (standing-authorized) so the live Vercel site stays current — don't leave the daily
   branch ahead of `main` for data changes.
