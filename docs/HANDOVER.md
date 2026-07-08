# OHC Portal — Handover / Onboarding

> **Note on this document:** The original handover was never committed to git
> (a previous session reported a successful push, but nothing landed on the
> remote and the content was unrecoverable). This version was **reconstructed
> by analyzing the codebase** on `2026-07-08`. It reflects the repository as it
> actually is, not a prior session's in-progress notes.

---

## 1. What this project is

**OHC Portal** is an Occupational Health Centre management system for a
manufacturing/industrial facility. It is a **single-file web app**: essentially
all logic and UI live in `index.html`. There is **no build step, no server, and
no package.json** — you open the HTML file in a browser and it runs.

Primary use cases: employee health records, OPD register, periodic/pre-employment
medical exams, pharmacy stock, injury register (ILO C161 / OSHA 300), field
activities, and compliance reporting for an industrial OHC.

See `README.md` for the full user-facing feature list.

---

## 2. Repository layout

| Path | Purpose |
|------|---------|
| `index.html` | The entire main application (~525 KB). All UI + logic. |
| `super-admin.html` | Separate Super Admin panel (billing, invoices, Firestore CRUD). Served at `/super-admin` via a Firebase rewrite. |
| `super-admin (4).html`, `super-admin (7).html` | **Duplicate/stale copies** of the super-admin panel (browser-download artifacts). See §6. |
| `firebase.json` | Firebase Hosting config (public dir = repo root, `/super-admin` rewrite). |
| `.github/workflows/firebase-deploy.yml` | Auto-deploy to Firebase Hosting on push to `main`. |
| `README.md` | Feature overview + usage. |
| `docs/HANDOVER.md` | This file. |

Total tracked files: 8.

---

## 3. How it works technically

- **Single HTML file.** Open `index.html` in a modern browser — no install.
- **Persistence: browser `localStorage`.** All data lives under keys prefixed
  `ohc5_`. Data is per-browser, per-device; there is no automatic
  server-side sync of the main app's local data.
  Known keys:
  `ohc5_emps`, `ohc5_opd`, `ohc5_pharm`, `ohc5_injuries`, `ohc5_hosp`,
  `ohc5_health_cond`, `ohc5_certs`, `ohc5_campaigns`, `ohc5_vaccination`,
  `ohc5_workpermits`, `ohc5_audits`, `ohc5_fieldvisits`, `ohc5_healthedu`,
  `ohc5_waste`, `ohc5_dislog`, `ohc5_users`, `ohc5_audit`, `ohc5_pending`,
  `ohc5_settings`, `ohc5_theme`.
- **External libraries (loaded from CDN — internet required at runtime):**
  - SheetJS `xlsx` 0.18.5 — all Excel import/export.
  - Google Fonts (Playfair Display, DM Sans).
  - Firebase JS SDK 10.12.0 (modular) in `index.html`; Firebase 9.23.0
    (compat) in the super-admin panel.
- **Navigation** in the main app is `gotoPage('pg-…')` switching between page
  sections (e.g. `pg-dash`, `pg-opd`, `pg-emps`, `pg-pharm`, `pg-injury`,
  `pg-preemp`, `pg-vitals`, `pg-annual`, `pg-campaign`, `pg-status`,
  `pg-myohc`, `pg-search`).
- **Default login (from README):** `admin@company.com` / `Admin@123`.

---

## 4. Deployment

- **Hosting:** Firebase Hosting.
- **Trigger:** GitHub Actions workflow `firebase-deploy.yml` runs on every push
  to `main` (and via manual `workflow_dispatch`). It deploys the repo root to
  the **`live`** channel.
- **Firebase project ID (deploy target):** `ohc-portal-4f2f8`.
- **Required GitHub secret:** `FIREBASE_SERVICE_ACCOUNT` (service-account JSON).
  `GITHUB_TOKEN` is provided automatically.
- **Rewrite:** `/super-admin` → `/super-admin.html`.

To deploy: merge/push to `main`. To preview a change without deploying, work on
a feature branch (the workflow only fires on `main`).

---

## 5. Firebase configuration — ⚠️ mismatch to be aware of

There are **two different Firebase projects referenced** across the codebase:

| Location | `projectId` | `apiKey` (prefix) |
|----------|-------------|-------------------|
| `index.html` (main app) | `ohc-portal` | `AIzaSyDd0Fl…` |
| `super-admin*.html` | `ohc-portal-4f2f8` | `AIzaSyABFr…` |
| `firebase-deploy.yml` (deploy target) | `ohc-portal-4f2f8` | — |

The main app points at the **`ohc-portal`** project, while the super-admin panel
and the deploy pipeline use **`ohc-portal-4f2f8`**. Before relying on any
cloud/Firestore feature, confirm which project is the source of truth and
reconcile these. (The API keys here are Firebase web config keys, which are not
secret by design, but the project mismatch is a real correctness concern.)

---

## 6. Known cleanup items / gotchas

1. **Duplicate super-admin files.** `super-admin (4).html` and
   `super-admin (7).html` are stale download copies (differ only slightly in
   size from `super-admin.html`). Only `super-admin.html` is wired up via the
   Firebase rewrite. The extras add confusion and should likely be deleted —
   confirm with the owner first.
2. **Version numbering is inconsistent.** `index.html` `<title>` says **v5**,
   `README.md` says **v6**, and storage keys use the `ohc5_` prefix. Pick one
   source of truth for the version string.
3. **Firebase project mismatch** — see §5.
4. **`localStorage`-only main app.** The primary app's data is not backed up
   server-side automatically. Clearing browser storage loses everything unless
   the user has exported to Excel. Keep this in mind for any data-migration or
   multi-device request.
5. **No automated tests, linters, or CI checks** beyond the deploy workflow.
   Verification is manual: open `index.html` in a browser and exercise the flow.
6. **Everything is in one giant HTML file.** Editing `index.html` means working
   inside a ~525 KB file with inline `<script>` and `<style>`. Use targeted
   search (`grep`) for function/section names rather than reading top-to-bottom.

---

## 7. Working on this repo

- **Run locally:** open `index.html` directly, or serve the folder
  (`python3 -m http.server` from the repo root) and browse to it. The
  super-admin panel is `super-admin.html` (or `/super-admin` when served
  through Firebase Hosting).
- **Make a change:** edit `index.html` (or `super-admin.html`), reload the
  browser, and manually verify the affected module.
- **Ship it:** commit, push to `main` → the workflow auto-deploys to Firebase
  Hosting `live`.
- **Feature branches** do not deploy, so they're safe for review.

---

*Last reconstructed: 2026-07-08. If you change deployment, Firebase config, or
the file layout, update this document.*
