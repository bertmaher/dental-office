# BrightSmile — Dental Practice Management (Mockup)

A clickable, self-contained prototype of a dental practice management system. It's a
single HTML file with **no build step, no server, and no dependencies** — open it in any
modern browser and it just works. All data is stored locally in your browser
(`localStorage`), so nothing is sent anywhere.

> ⚠️ **This is a feedback mockup, not production software.** There's no login, no
> backend, and no real data security. It's meant for evaluating workflows and layout.

## Getting started

```sh
open index.html        # macOS
# or just double-click index.html in your file browser
```

The app loads with a set of realistic sample patients, appointments, and clinical
records so you can explore immediately.

## What's included

**Front office**
- **Dashboard** — today's schedule, production estimate, A/R, and a "needs attention" list.
- **Schedule** — weekly grid (Mon–Fri, 8am–6pm), color-coded by provider; click a slot to book.
- **Patients** — searchable roster with a tabbed clinical record per patient.
- **Recall & Recare** — who's due/overdue for hygiene, with one-click reminders.
- **Communications** — log of SMS / email / phone outreach.

**Clinical (per-patient tabs)**
- **Tooth Chart** — clickable odontogram (Universal numbering); mark caries, fillings,
  crowns, root canals, and missing teeth per surface.
- **Perio** — 6-point periodontal probing chart with deep-pocket highlighting.
- **Treatment Plans** — phased plans built from CDT procedure codes, with cost rollups.
- **Clinical Notes** — dated, provider-signed visit notes.
- **Prescriptions** — Rx history with common-medication quick picks.
- **Imaging & Docs** — radiograph/consent/form records (metadata only in the mockup).
- **Ledger** — per-patient billing history and account balance.

**Financial**
- **Billing & Ledger** — invoices with CDT line items, insurance vs. patient payments.
- **Insurance Claims** — submitted claims and carrier responses.
- **Reports** — production, collections, procedure mix, and per-provider numbers.

**Practice**
- **Lab Cases** — track cases sent to outside labs with due dates.
- **Inventory** — supplies with low-stock reorder alerts.
- **Settings** — practice info, providers, operatories, fee schedule (CDT codes),
  plus data export and reset.

## Data & resetting

- Your changes persist in the browser you're using.
- **Settings → Export data (JSON)** saves a backup.
- **Settings → Reset to sample data** restores the original demo set.
- Clearing your browser's site data will also wipe everything.

## Project layout

```
index.html    The entire application (UI + logic + sample data)
CLAUDE.md     Notes for AI-assisted development
README.md     This file
```

## Roadmap / not yet built

Intentionally out of scope for the mockup: real authentication & multi-user roles,
a backend/database, true file uploads for imaging, automated insurance eligibility &
benefit calculation, printable statements/claims, and e-prescribing. These are the
big pieces if/when this graduates from prototype to a real product.
