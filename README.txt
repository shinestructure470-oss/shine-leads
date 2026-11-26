# Shine Tensile Quotation Manager (iPhone PWA)

## What it does
- Starts with the 19 leads transcribed from your screenshot.
- One-tap sent/not-sent toggle and automatic sent date.
- Search, status filters, follow-up dates, client response, notes, WhatsApp links.
- Saves data in this browser's local storage and caches the app for offline use.
- JSON backup and restore.

## Important
A Home Screen installable offline web app must be served from an HTTPS website. This package is ready to publish, but it is not hosted yet. The data stays on the same iPhone/browser profile; it does not sync to another device. Export a backup regularly. Clearing Safari website data can erase local leads.

## Publish (one-time setup)
1. On a computer, sign in to GitHub and create a new **public** repository, e.g. `shine-leads`.
2. Upload `index.html`, `manifest.json`, and `sw.js` from this folder to the repository root.
3. In repository **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish the site. Your address will look like `https://YOUR-USERNAME.github.io/shine-leads/`.
5. On your iPhone, open that HTTPS address in **Safari**.
6. Tap **Share → Add to Home Screen → Add**.
7. Open **Shine Leads** from the new Home Screen icon once while online. It will then be available offline after the first successful load.

## Data safety
Use **Backup / Restore → Download backup** regularly and keep the JSON file in Files/iCloud Drive. Do not use private browsing. Do not clear Safari website data unless you have a backup.
