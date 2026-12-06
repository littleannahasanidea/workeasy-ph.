# WorkEasy PH — Workspace PWA

A local-first, offline-capable workspace. No external libraries, accounts, or API keys.

## Deploy on GitHub Pages
1. Create a repository on GitHub (for example `workeasy-ph`).
2. Extract this ZIP. Upload **the contents** of the extracted folder directly into the repository root, preserving the `icons/` folder. Commit the files to `main`.
3. Open repository **Settings → Pages**. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Open the published HTTPS URL shown in Pages settings. After its first successful online load, the app is cached for offline use.
5. In Chrome or Edge, use the Install app button if available, or the browser menu's install option. On iPhone/iPad, use Safari's Share → Add to Home Screen. A browser may not offer an install action until its own requirements are met.

## Use the workspace
- **Game Plan:** Date navigation (no monthly calendar), task editing, task color, duplicate/delete/reorder, completion and planned work hours. Start a client timer with ▶, click the elapsed time to pause/resume, and Stop to record actual work. Manual logs can be corrected on Finances. A running timer includes elapsed time even if the app closes, unless paused. It attributes time to the plan date; for multi-day work use separate sessions.
- **Deliverables:** Monthly client cards and Notion-style calendar. Click a date to add or a card to edit. Drag a card to move its deadline on desktop; on mobile edit the date. Deadline and hour warnings are shown in the app. New months automatically generate recurring entries on first visit: Four-Seven Mondays (2 posts per deadline, two-week preparation), EWCA Saturdays (1 post), Sharing Ministry day 7 (7 posts). Change those defaults in Edit client. Existing customized/completed entries are preserved; optional refresh replaces untouched generated entries in the selected month. Edit a deadline to make it a customized entry.
- **Finances:** Monthly hours, hourly rates, and received payments update totals immediately. Actual hours come from timers and manual time logs. Edit rates on this page for the selected month only; use Edit client for defaults for future months. Expense entries are editable and can be added/deleted; edit default expenses from Settings. Starting estimates: 15h × ₱220, 5h × ₱220, 7h × ₱380; revenue ₱7,060, expense ₱5,000, expected take-home ₱2,060. Actual earnings assume all logged hours are billable.
- **Settings:** Workspace name/logo, client profiles, archive/restore, default expenses, export/import JSON backups. Archiving preserves existing history and avoids new recurring entries; manually remove any unwanted future deliverables already generated. The initial December 6, 2026 plan is included as a sample; use the date selector to find it if opening on a later date.

## Storage and limitations
Data stays in localStorage on the device/browser and site origin. It is not uploaded to GitHub, shared with teammates, or synced between devices. Export JSON backups regularly, especially before clearing browsing data or switching devices. The exported JSON contains your private work and financial information; do not commit it to a public repository. Import replaces local data after confirmation. Offline access requires one successful online load/service worker installation. Reminders are in-app only, not push notifications while closed. The app is a planning and estimation tool, not an accounting system. Use a local HTTP server or GitHub Pages for full PWA capabilities; opening index.html directly may have browser-dependent storage and won't install the service worker. No historical settings changes are automatically reconstructed for months not previously opened.

## Updating the app
Replace the source files in your repository, preserving relative paths. For a new release, change the CACHE version in sw.js so old cached assets are removed. Keep the data schema compatible or implement a migration. Existing local data normally survives upgrades on the same origin. Back up before updating.
