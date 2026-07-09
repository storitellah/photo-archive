# Contributing

Thanks for helping improve Home Archive!

## Ground rules
Home Archive is intentionally a **single, self-contained `index.html`** — HTML, CSS and vanilla JavaScript, no build step and no external runtime dependencies. Contributions must preserve:
- **Local-first:** no server, login, tracking, analytics, or silent network calls.
- **Originals are sacred:** files are never edited, compressed, deleted or degraded — changes are metadata only.
- **Offline-capable:** the app must keep working with no network after first load.
- **Security:** keep the Content Security Policy intact, sanitise all user/imported input, and never use unsafe `innerHTML` for user content.

## Working on the file
- Edit `home-archive-by-storitellah.html` (and keep `index.html` in sync — they are identical copies).
- Open the file directly in a browser to test; check the console for errors.
- Test import, metadata reading, search, export/import, encryption, printing and the zine studio in both a desktop and a mobile browser.

## Pull requests
- Keep changes focused and described.
- Update `CHANGELOG.md` and the in-app changelog when behaviour changes.
- Fill out the PR checklist.
