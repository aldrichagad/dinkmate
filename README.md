# DinkMate

An installable, offline-capable pickleball open-play matcher for a flexible roster, one court, doubles.

## Files
- `index.html` — app
- `manifest.webmanifest` — install metadata
- `sw.js` — offline app-shell cache
- `icon.svg`, `icon-192.png`, `icon-512.png` — app icons

## Publish free with GitHub Pages
1. Create a GitHub account at https://github.com/ if needed.
2. Create a new **public** repository named `dinkmate`.
3. Upload all files in this folder to the repository root (not the ZIP file).
4. Open repository **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Choose branch `main` and folder `/ (root)`, then Save.
7. Wait for the published URL, usually `https://YOUR-USERNAME.github.io/dinkmate/`.

## Install on iPhone
1. Open the published URL in **Safari** (not an in-app browser).
2. Tap the Share icon.
3. Choose **Add to Home Screen**.
4. Enable **Open as Web App** if shown, then tap Add.
5. Open DinkMate from its new Home Screen icon once while online. This lets it cache its app files for offline use.

## How it works
- Selects the four players with the fewest completed games.
- Prioritizes longest rest among players tied on game count, then randomizes ties.
- Chooses among the three possible doubles team splits, minimizing repeated teammate pairings first and repeated opponent pairings second.
- Game counts and history are saved locally in the browser on the controlling device.

## Important
This is a single-device app. It does not sync across phones. Keep using the same installed app/browser profile and do not clear Safari website data if you want to preserve the session. Export/backup and cross-device sync are not included in this first version.

Offline use requires the app to have been opened online at least once after publishing. Service workers require HTTPS; GitHub Pages provides HTTPS.

## Version 2
Upload index.html, sw.js and README.md to the existing repository root. Reopen online and reload after the new service worker installs. Existing v1 history is retained; unscored games count toward GP but not win percentage. Custom matches, score edits, match deletion, roster management and leaderboard are included. New players start at zero games and may receive priority until caught up.

## v2.1 — Match lifecycle
Generate or confirm teams, then explicitly Start match. Live matches lock teams and roster changes, survive reloads, and can be finished with scores or abandoned without statistics. Existing pending matches remain ready to start.

## v3 live mode
Upload index.html, sw.js and README.md. Sign in on the main URL; share ?view=live. Use one host device. First host initialization requires internet. Changes during an open offline host session are saved locally and sync on reconnect. Public liveSession contains roster and scores. QR sharing not included.

## v3.1 — Game timer
Start records a timestamp; Finish freezes it before score entry. Canceling score entry leaves the match ended; reopen Enter final score to save. History stores duration and timestamps; Edit duration accepts minutes:seconds. Older games have unknown duration and are excluded from averages. Spectators calculate elapsed time locally from synced timestamps; device clock differences can affect live display. No new Firebase configuration. Existing offline limitations remain.
