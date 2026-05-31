# CLAUDE.md — notes for working in this repo

## What this is
A **mockup** dental practice management system, built as a single self-contained
`index.html` (no build step, no server, no dependencies). It runs from `file://` —
just open it in a browser. All data lives in `localStorage`.

It exists so the user (a software engineer) can collect feedback from his sister
(a practicing dentist, the real end-user) before committing to a real architecture.
**Prioritize breadth of believable clinical workflows and visual polish over technical
depth.** This is a feedback prototype, not production code.

## Architecture (all in `index.html`)
- **One file, three sections:** `<style>` (design system), HTML shell (sidebar +
  topbar + `#page` container + modal), and one big `<script>`.
- **No framework.** UI is built with a tiny `el(tag, attrs, children)` helper that
  creates DOM nodes. `on*` attrs attach listeners; `class`/`html` are special-cased.
- **State** is a single `state` object loaded from / saved to `localStorage` under
  `STORAGE_KEY` (currently `brightsmile-pms-v2`). `loadData()` seeds sample data on
  first run via `seedData()`. `saveData()` persists after every mutation.
- **Routing** is a manual `setView(view)` switch that clears `#page` and calls the
  matching `render*()` function. `renderNav()` redraws the sidebar (with live counts).
- **Patient record** is tabbed: `patientTab` + `PATIENT_TABS`; each tab is a
  `pt*(body, patient)` function (e.g. `ptChart`, `ptPerio`, `ptLedger`).
- **Modals** use one shared `#modal`; `openModal(title, node, wide?)` /`closeModal()`.
  Forms are built ad hoc and read back with `collectForm(root)`.
- **Shared UI helpers:** `statCard`, `statusBadge`, `pageHeader`, `table(headers, rows)`,
  `field`/`fieldFull`/`selectField`. Reuse these instead of hand-rolling markup.

## Data model (keys on `state`)
`providers`, `operatories`, `procedures` (CDT codes + fees), `patients`,
`charts` (per-patient tooth conditions, keyed by tooth number 1–32),
`perio` (created on demand), `treatmentPlans`, `appointments`, `clinicalNotes`,
`prescriptions`, `documents`, `invoices`, `claims`, `labCases`, `communications`,
`inventory`, `settings`. See `seedData()` for the canonical shape of each.

## Conventions
- IDs via `uid()`; patient IDs are seeded as `p1..p7` (don't assume that for new ones).
- Tooth numbering = **Universal (1–32)**. `UPPER_TEETH` / `LOWER_TEETH` define layout
  order; `toothName(n)` gives the anatomical name.
- Money via `money(n)`; dates stored as ISO `YYYY-MM-DD`, displayed via `fmtDate` /
  `fmtDateLong` / `fmtTime`. Seed dates are relative to "today" via `offset(n)`.
- Match the existing terse, dense code style in the `render*`/`pt*` functions.
- Use real dental terminology — the audience is a dentist (CDT codes, SOAP notes,
  6-point perio, surfaces M/O/D/B/L, etc.).

## How to verify changes
There are no tests. After editing, syntax-check the inline script:
```sh
node --check <(node -e "const fs=require('fs');process.stdout.write(fs.readFileSync('index.html','utf8').match(/<script>([\s\S]*?)<\/script>/)[1])")
```
Then `open index.html` and click through the affected views. Because data persists in
`localStorage`, use **Settings → Reset to sample data** (or bump `STORAGE_KEY`) after
changing `seedData()` shape, or the old cached data will mask the change.

## Known scope boundaries (intentionally mocked, not real)
- No auth, no backend, no real file upload (imaging stores metadata only).
- Insurance estimates / production figures in Reports are illustrative, not computed
  from a real fee/benefit engine.
- Single-user, single-location. No printing/statements/e-prescribing integration.
