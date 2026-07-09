# Security Policy

## Our model
Home Archive is local-first: no server, no login, no tracking, no analytics. Your files and metadata live only in your browser on your own device, and original files are never edited, compressed or deleted.

Built-in safeguards:
- A Content Security Policy inside the file blocks external scripts and plugins.
- All user text is rendered with safe DOM methods — never as HTML.
- Imported files are validated; executable / active content is rejected.
- Imported XML and JSON are parsed defensively and sanitised.
- PDFs preview inside a script-disabled sandbox.
- Heavy actions are rate-limited; a kill switch pauses risky actions if anything looks wrong, without ever touching your files.

## Reporting a vulnerability
Please report security issues privately via https://storitellah.com rather than opening a public issue. Include steps to reproduce and the affected browser/OS. We aim to acknowledge reports promptly.

## Supported versions
| Version | Supported |
|---------|-----------|
| 1.0.x   | ✅        |
