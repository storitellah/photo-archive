# Home Archive by Storitellah

A single-file, **local-first** family archive for managing, preserving, organising, printing, backing up and sharing family photos, videos, documents, audio memories, notes and back stories.

> Home Archive is not a photo editor. It is a keeper of stories. Your original files are never edited, compressed, deleted or degraded — every change is stored as metadata only.

**Live app:** open `index.html` in any modern browser, or deploy it (see below).
Made by [Storitellah](https://storitellah.com).

---

## Highlights

- **Local-first & private** — no server, no login, no tracking, no analytics. Everything lives in your browser (IndexedDB) on your own device.
- **Originals are sacred** — files are never modified, compressed or deleted. All edits (tags, dates, notes, stories, renames) are metadata only.
- **Import anything** — photos, videos, audio, PDFs, scans, letters, drawings, receipts, certificates, text records.
- **Reads real metadata** — EXIF date taken, camera, lens, GPS and dimensions, with the file's modified date as a fallback.
- **Organise** — Dashboard, Timeline, Calendar (day / month / year / timeline / On This Day), People, Locations, Collections and Memories.
- **Search** across names, people, places, notes, dates, camera data and more.
- **Memories** — weave files, people, a place and a written back story into one keepsake.
- **Bulk rename** with presets (saved to XML) — as archive metadata, or exported as renamed copies.
- **Backup & sync** — XML / JSON export and merge-import, plus optional passphrase encryption (Web Crypto).
- **Print** — photos, contact sheets, timelines, calendars, memories and collections across A4/A5/A3/Letter/Legal/square/photo sizes.
- **Zine & Photobook studio** — drag photos and text onto pages, span a photo across two facing pages, print or export as PDF.
- **Safety** — Content Security Policy, sanitised inputs, sandboxed PDF previews, rate limiting and an automatic kill switch that never touches your files.
- **Warm, archival glass UI** with dark / light mode. Works on desktop and mobile.

---

## Deploy

This is a single self-contained HTML file. No build step, no dependencies.

### GitHub Pages
1. Push this repository to GitHub.
2. **Settings → Pages → Source: Deploy from a branch**, branch `main`, folder `/ (root)`, **Save**.
3. Your app goes live at `https://<username>.github.io/<repo>/` within a minute (served from `index.html`).

### Cloudflare Pages
1. **Create a project → Connect to Git** and pick this repo.
2. Framework preset **None**, no build command, output directory `/`.
3. **Deploy.**

### Run locally
Just open `index.html` in your browser — or double-click it.

---

## Sync between devices

There is no cloud. To move an archive between your computer and phone:

1. On the source device, export a backup (**Backup** tab → XML / JSON / encrypted package).
2. Transfer both your original files and the backup file however you like (USB, your own cloud drive, email).
3. On the other device, import your files, then import the backup — tags, dates and stories re-attach automatically (matched by original filename and size).

---

## Honest browser limitations

- Browsers cannot silently save full-size originals to disk — that always needs a click. Keep your originals safe in their own folder or drive.
- Email uses `mailto:`; a backup file downloads first and you attach it manually. Nothing is ever sent automatically.
- Clearing this site's browser data removes the archive *index* (not your original files) — export a backup first.
- AI features are off by default and only ever talk to an endpoint you configure yourself.

---

## Files

| File | Purpose |
|------|---------|
| `index.html` | The app (served at the site root by Pages). |
| `home-archive-by-storitellah.html` | Identical copy under its full name. |
| `.nojekyll` | Tells GitHub Pages to serve files as-is. |
| `LICENSE` | MIT. |

---

## Privacy & security

Home Archive collects nothing and sends nothing. A Content Security Policy inside the file blocks external scripts; all user text is rendered with safe DOM methods; imported files are validated and active content is rejected; imported XML/JSON is sanitised; PDFs preview in a script-disabled sandbox. Location is only ever read from file metadata — never from live tracking.

---

_Version 1.0.0 — made with care by [Storitellah](https://storitellah.com)._
