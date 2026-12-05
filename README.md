# Focus Bouquet

A calm, night-time focus timer. Stay focused and a pointillism bouquet of lilies, roses, lavender and baby's breath grows in a paper wrap, one flower at a time.

- **Timer mode** – pick a length (5 min – 4 h). The bouquet fills evenly and is in full bloom exactly when time runs out.
- **Stopwatch mode** – count up; a new flower blooms every 5 focused minutes (24 flowers max).
- Pause, resume, restart (tap twice), and a finish screen with confetti and your locked-in time.
- Drag to spin the bouquet, pinch or scroll to zoom, tap it to make the lilies bloom again.

It is a single static file (`index.html`). Three.js and the Quicksand font load from public CDNs, so it needs an internet connection.

## Run it locally

Double-click `index.html`, or serve the folder:

```bash
python -m http.server 8765
```

Then open <http://localhost:8765>. Add `?speed=60` to the address to make time run 60× faster for testing — this only works locally, never on the published site.

## Publish on GitHub Pages

1. Create a new repository on GitHub (e.g. `focus-bouquet`) and push this folder to its `main` branch.
2. In the repository go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
4. After a minute the site is live at `https://<your-username>.github.io/focus-bouquet/`.

## Usage stats (optional)

The app can send anonymous usage counts to [GoatCounter](https://www.goatcounter.com) — free for personal projects, no cookies, no personal data, so no consent banner is needed.

1. Sign up at goatcounter.com and pick a site code, e.g. `focusbouquet`.
2. In `index.html`, near the top, set:

   ```html
   window.FB_ANALYTICS = { goatcounter: "focusbouquet" };
   ```

3. Commit and push. Visits from `localhost` or the local file are never counted.

Your GoatCounter dashboard then shows page visits plus these events:

| Event | Meaning |
|---|---|
| `start/timer-25m`, `start/timer-50m`, … | A timer session started, with the length chosen |
| `start/stopwatch` | A stopwatch session started |
| `complete/timer-25m`, … | A timer session ran to the end |
| `complete/stopwatch/15-30m`, … | A stopwatch session was finished, grouped by how long it ran |
| `quit/timer-50m/after-5-15m`, … | A session was restarted early, and how far in |
| `focus-5min` | Sent once per 5 focused minutes — total focus time = count × 5 min |
| `visit/first` | Someone opened the app for the first time on this browser |
| `visit/return/same-day`, `1-7d`, `7-30d`, `30d-plus` | A returning visitor, and how long since their last visit |
| `visits/2nd`, `3-5`, `6-10`, `10-plus` | Which visit number this is for a returning visitor |
| `leave/after-15-30m`, … | The tab was closed, and how long the page had been open |
| `leave/mid-session/timer-25m/after-5-15m`, … | The tab was closed while a session was still running |

Returning visitors are recognised only by a date and a counter stored in their own browser — no ID or personal data is sent. Coming back within 30 minutes of leaving (or reloading) counts as the same visit. Clearing browser data or switching device counts as a first visit. Leave events can be missed if the browser is killed, or on phones when the app is just swiped away.

Duration groups: `under-5m`, `5-15m`, `15-30m`, `30-60m`, `1-2h`, `2h-plus`.
