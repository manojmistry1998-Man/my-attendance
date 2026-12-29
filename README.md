# My Attendance (Installable PWA)

Mobile-first daily attendance tracker & analytics dashboard powered by **Google Sheets + Apps Script**.

> **Privacy:** Zero personal data, spreadsheet IDs, dates, URLs, or passwords are stored in this repository. Everything stays strictly inside your own Google Sheet and phone browser (`localStorage`).

## Features
- **Feed (Daily Entry):** Date switcher, one-tap `P / A / Holiday / Sunday`, IN/OUT time pickers, `Punch IN/OUT Now`, quick presets, live work duration, late/OT/target badges, offline queue, and recent entries.
- **Dashboard:** All-Time or monthly filter, KPI cards (Present %, Total Hours, Absent, Late), interactive Monthly/Daily SVG bar charts, Status Breakdown donut, Punctuality distribution, Day-of-Week averages, and Streaks/Records.
- **Calendar:** Color-coded monthly heatmap with tap-to-inspect & edit.
- **History & Export:** Search (display date or ISO `YYYY-MM-DD`), month/status filters, CSV export, JSON backup & restore.
- **Optional App Lock (Your Choice):** Switch anytime between **Direct Open (No Lock)** and **PIN / Touch Lock** (SHA-256 hashed 4–6 digit PIN + WebAuthn Fingerprint/Face unlock + auto-lock on background). Stored strictly on your phone.
- **Live Google Sheets Sync:** 1-tap header **Sync** button + optional **Auto-sync on app open**, plus offline **`Local Mode`** when no Sheet is connected.

## Tech Stack
- **Frontend (`index.html`):** Single-file HTML + Vanilla CSS + Vanilla JavaScript (zero frameworks, zero Python).
- **PWA (`manifest.json`, `sw.js`):** Installable on Android & iOS. `sw.js` uses network-first for HTML so pushed updates load automatically (remember to bump `CACHE_NAME` when releasing major changes).
- **Backend (Google Apps Script `Code.gs`):** JavaScript REST endpoint (`doGet` / `doPost`) attached to your Google Sheet's `Present` tab (`A:H` = `DATE`, `DAY`, `BOX`, `P/A`, `IN TIME`, `OUT TIME`, `Work Duration`, `Remarks`), preserving formulas, batching writes, and supporting optional `SECRET_TOKEN` via `POST` body.

## Continuing with Any AI Later
Share this repo URL (or upload `index.html`, `manifest.json`, `sw.js`, and your `Code.gs`), **never** paste your real Apps Script Web App URL or `SECRET_TOKEN`, and ask:

```text
This is my installable PWA attendance tracker ("My Attendance" v3.2) hosted on GitHub Pages with zero personal data in the repo.
- Frontend: Single-file HTML + Vanilla CSS + JS (index.html), manifest.json, sw.js (network-first HTML, bump CACHE_NAME on updates). Includes Day/Week/Month/Year/All-Time Avg Work Hours, History pagination, CSP, fetch timeouts, pending-conflict merge, auto-push on reconnect, validated JSON restore, and CSV injection guard.
- Backend: Google Apps Script (Code.gs) for the "Present" tab (A:H: DATE, DAY, BOX checkbox, P/A, IN TIME, OUT TIME, Work Duration, Remarks) using doPost (action: list/save/bulkSave) + backward-compatible doGet with optional SECRET_TOKEN.
- Security & Offline: localStorage offline mode + pending queue, optional client-side SHA-256 PIN (with 5-try cooldown) + WebAuthn fingerprint lock (Direct Open vs Locked mode).
Help me add/modify this feature without breaking Google Sheets sync, PWA installability, or keeping personal data out of GitHub: [describe your change here]
```
