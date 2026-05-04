# Practice Management & CRM

A single-file practice management tool for small accountancy firms. Tracks clients, contacts, prospects, time entries against rate cards, and invoicing — all in one HTML file you can open in any browser.

## What it does

- **Clients** with location, phone, email, and per-client rate cards
- **Contacts** linked to clients (multiple per client)
- **Prospects** — track potential clients, convert to clients in one click
- **Time logging** against work-item SKUs (Preparation of accounts, Preparation of tax, General — and add your own)
- **Per-client rate cards** that override SKU defaults
- **Invoice generation** from outstanding time entries, with print/save-as-PDF
- **Three-state billing view**: outstanding (unbilled), billed-but-unpaid, paid

## Getting started

1. Download `index.html`
2. Double-click to open in any modern browser
3. Click "Firm details" in the sidebar to set your firm name and address (these appear on invoices)
4. Add your first client and start logging time

## How data is stored

Data lives in your browser's `localStorage`, tied to whichever browser you open the file in. The same file opened in Chrome and Edge will show different (separate) data. Closing the tab does not wipe data — but clearing site data will.

This means:

- ✅ Persistent across sessions on the same browser
- ✅ Private — nothing leaves your machine
- ❌ Not synced across devices
- ❌ Not multi-user
- ❌ Lost if you clear browser storage

For a single user on a single machine, it's fine. For anything beyond that, see [Limitations](#limitations).

## Hosting via GitHub Pages

If you want to access this from any browser without downloading:

1. Push this repo to GitHub
2. Settings → Pages → Source: `main` branch, `/` (root)
3. Visit `https://yourusername.github.io/your-repo-name/`

Each browser still keeps its own data — the page itself is just the app shell.

## Limitations

This is a starting point, not production software. Known constraints:

- **Single user, single browser.** No sync, no shared access.
- **No backups.** If you want safety, periodically copy your `localStorage` data out (open DevTools → Application → Local Storage → copy the `firm-data` value).
- **No authentication.** Anyone with access to your browser sees everything.
- **Invoice PDFs go through the browser print dialog.** Set destination to "Save as PDF" when printing.
- **Currency is hardcoded to GBP (£).** Edit the source if you need something else.
- **No VAT / tax line.** Invoices show line items and a total only.

If the firm grows or you want shared access, this needs porting to a hosted app with a real database. The data model is straightforward to migrate — see the source.

## Tech

- React 18 (loaded from CDN)
- Babel standalone (in-browser JSX compilation)
- No build step, no `node_modules`, no package.json
- Fonts: Fraunces + IBM Plex Sans + IBM Plex Mono (Google Fonts)

The whole app is one file. Open it in a text editor to read, modify, or fork the design.

## License

MIT. See [LICENSE](LICENSE).
