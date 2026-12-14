# Card Game Scorekeeper

A mobile-first, offline-capable PWA built with HTML, CSS and vanilla JavaScript.

## Included
- Unlimited players; rename and remove (removed players' historic scores remain in the log)
- Signed score entry with per-player PLUS/MINUS toggle
- Live cumulative totals, last-round score and leader highlight
- Editable/deletable round history and Undo Last Round
- Multiple independent games
- New Game retains the player list; Reset Everything clears all data after confirmation
- Automatic local persistence with `localStorage`
- PWA manifest, service worker and iPhone home-screen icons

## Host online
A PWA service worker requires a secure origin (HTTPS), except on `localhost`.
1. Upload the contents of this folder to any static host that serves HTTPS (for example GitHub Pages, Netlify or Cloudflare Pages).
2. Keep `index.html`, `app.js`, `styles.css`, `manifest.json`, `service-worker.js`, and `icons/` together at the same path.
3. Open the hosted URL once in Safari while online. This loads the app and installs its offline cache.
4. Test by reopening the URL after the first load. The app shell and saved scores work offline.

For GitHub Pages: create a repository, upload these files to its root, enable Pages in repository Settings → Pages, then use the HTTPS Pages URL.

## Install on iPhone
1. Open the HTTPS app URL in **Safari** (not an in-app browser).
2. Tap **Share** (square with upward arrow).
3. Scroll and tap **Add to Home Screen**.
4. Keep the suggested name or edit it, then tap **Add**.
5. Launch Scorekeeper from the new Home Screen icon.

## Data and privacy
Scores and player/game data stay in this browser's local storage on this device. No account or server is used. Clearing Safari website data, using private browsing, or removing browser storage can erase the data. For important games, keep a separate backup; this simple version does not sync between devices or export backups.

## Notes
- A service worker can only be registered on HTTPS or localhost.
- The app uses no runtime libraries. The stylesheet requests DM Sans from Google Fonts when online; if unavailable, the system font stack is used. The app itself remains usable offline.
- Updating a hosted version may require a reload once to activate the new service worker cache.
