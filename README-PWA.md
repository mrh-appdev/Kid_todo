# Kid's Task – PWA (Progressive Web App)

All files live in the **same folder**. Upload the entire folder to any static host (GitHub Pages, Netlify, Cloudflare Pages, Nginx, Apache, etc.).

## Files

| File            | Purpose                                      |
|-----------------|----------------------------------------------|
| `index.html`    | Main app (HTML + CSS + JS, self-contained)   |
| `manifest.json` | Web App Manifest (installable)               |
| `sw.js`         | Service Worker (offline caching)             |
| `icon-180.png`  | Apple Touch / general icon                   |
| `icon-192.png`  | Android / install icon                       |
| `icon-512.png`  | High-res / maskable icon                     |

## How to host

1. Put all files in one directory (no subfolders required).
2. Serve over **HTTPS** (required for Service Worker & install).
3. Open `index.html` (or the folder root). The app registers the Service Worker automatically.

Example local test:

```bash
# Python 3
python3 -m http.server 8080
# then open https://localhost:8080  (or use a tool that gives HTTPS)
```

## Install / Add to Home Screen

- **Android Chrome**: menu → “Install app” or “Add to Home screen”
- **iOS Safari**: Share → “Add to Home Screen”
- **Desktop Chrome/Edge**: install icon in the address bar

## Offline behaviour

- App shell (HTML, CSS, JS, icons, manifest) is cached by `sw.js`.
- All kid data, tasks, points and history are stored in `localStorage` and therefore work offline.
- Google Fonts are requested only when online; the CSS already falls back to system rounded fonts (`PingFang`, `Nunito`, etc.).

## Updating the app

1. Change `APP_VERSION` inside `index.html` (e.g. to `3.1.1`).
2. Change `CACHE_NAME` inside `sw.js` to a new value (e.g. `kids-task-v4.1.1`).
3. Redeploy all files.
4. Users will see the in-app update banner (or get the new SW on next visit). Tapping “立即更新” reloads and activates the new cache.

## Notes

- No build step required.
- No external dependencies except the optional Google Fonts stylesheet.
- Parent PIN is stored as a SHA-256 hash in `localStorage`.
- Multi-kid profiles, backup/restore (JSON) and calendar history all work offline once the shell is cached.


## Version 4.1.0 – Active Days

- Tasks can be limited to specific weekdays (Mon–Fri, weekends, or any custom combination).
- Checklist and Daily All-Done (Hanamaru) bonus only count tasks scheduled for *today*.
- Day picker with presets appears when adding / editing a task.
- Seamless migration from v3 localStorage data.


## Version 4.1.0 – Configurable Daily Stamp Target

- Parents can set how many of today's active daily tasks are required to earn the +20 花丸 stamp (per kid).
- 0 = must finish all (classic behaviour). Any positive number = complete at least N.
- Settings UI is in Parent Settings under the manual points card.
- Fully backward-compatible; existing kids default to "all".


## Version 4.2.0 – Key Tasks for Hanamaru Stamp

- Stamp is now driven by **key tasks** instead of a numeric target.
- Parents mark specific tasks as key (in Parent Settings list, or via the checkbox when editing a task).
- Kids must complete **all key tasks that are active today** to earn the +20 花丸 stamp. Other completed tasks do not count toward the stamp.
- If no key tasks are assigned, the app falls back to the classic “finish all active daily tasks” behaviour.
- Bug Report button opens the official Google Form.
- Service worker cache bumped to `kids-task-v4.2.0` for reliable offline updates.


## Version 4.3.0 – Install Prompt, Version Check & Configurable Stamp Reward

- **Install prompt** in Parent Settings: invites users to add the app to the Home Screen, with a “don’t show again” checkbox. On mobile, shows a step-by-step install guide (iOS Safari / Android Chrome) with an “OK, got it” button. Uses the native `beforeinstallprompt` when available.
- **Version check & update** in Parent Settings (About card): shows current version, “Check for Updates” button, and “Update now” when a newer build or waiting service worker is found. Update triggers SW `SKIP_WAITING` then reload.
- **Configurable 花丸 stamp coins**: parents set how many points are awarded when all key tasks are completed (per kid, 0–500, default 20). Changing the amount while the stamp is already earned adjusts the difference correctly.
- Service worker cache: `kids-task-v4.3.0`.


## Version 4.3.1 – Clearer Install Prompt

- Primary button label depends on capability: **立即安裝** only when the browser’s native install prompt is available; otherwise **查看安裝教學**.
- When native install is available, a secondary **查看安裝教學** button is also shown.
- Context hint under the description (iOS / Android / desktop / native).
- Separate desktop install guide; improved iOS note (use Safari).
- Fixed: dynamic button label no longer overwritten by `data-i18n` translation pass.
- `beforeinstallprompt` arriving while the modal is open refreshes the buttons live.
- Service worker cache: `kids-task-v4.3.1`.
