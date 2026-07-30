# AscendOS

A personal career operating system for one user, built for iPhone. IT skill tracking, English practice, habits, goals, journal and analytics — all offline, all on your device.

No server, no database, no monthly bill. Your data lives in your phone's storage and never leaves it.

---

## Put it online (free, ~5 minutes)

You already have GitHub Pages at `rmshd78.github.io`, so this uses the same setup.

1. Create a new public repo called **`ascendos`**.
2. Upload these six files to the root of the repo:
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `apple-touch-icon.png`
3. Go to **Settings → Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
4. Wait about a minute. Your app is live at:
   `https://rmshd78.github.io/ascendos/`

Command line version:

```bash
git init
git add .
git commit -m "AscendOS v1"
git branch -M main
git remote add origin https://github.com/rmshd78/ascendos.git
git push -u origin main
```

## Install it on your iPhone 14 Pro

1. Open the URL in **Safari** (Chrome on iOS cannot install home-screen apps properly).
2. Tap **Share** → **Add to Home Screen** → **Add**.
3. Open it from the home screen. No Safari bars, full screen, works with no signal.

Optional: tap the temperature button in the top bar once to allow location, and it shows live weather.

---

## What is in this build

| Area | What it does |
|---|---|
| Home | Day-completion core ring, level and XP arc, streak, today's mission, habit row, word of the day |
| Today | Tasks with category, priority and due date; focus timer (15/25/45 min) that logs study time; habit grid |
| Learn → IT skills | 18 seeded topics across tracks, four-state status (new → learning → practised → mastered), hours and notes per topic |
| Learn → English | Daily speaking drill, phrase of the day, vocabulary with spaced repetition (Leitner boxes), interview question drill |
| Grow | Goals with milestones and progress rings, certification tracker, morning/night journal with mood, notes |
| Stats | 12-week activity heatmap, 7-day study bars, growth bars per area, auto-generated weekly review, badges |
| Settings | Name, daily study goal, PIN lock, JSON backup export/import, full erase |

XP is awarded for completing tasks, checking habits, logging study time, reviewing words, journaling and hitting milestones. Levels get progressively harder.

## Back up your data

Everything is stored in Safari's local storage on that one device. It survives app closes and phone restarts, but it is deleted if you clear Safari website data or wipe the phone.

**Settings → Export backup** downloads a JSON file. Do it monthly, keep it in iCloud Drive. **Import backup** restores it on any device.

## Deliberate choices

- **No Three.js or particle field.** Continuous WebGL on an A16 drains battery and drops frames while scrolling. The atmosphere comes from CSS aurora layers and a masked grid, which stay at 60 fps and cost nothing.
- **No chart library.** All rings, bars and heatmaps are hand-rolled SVG and CSS. The whole app is one file with zero dependencies, so it opens instantly and works with no signal.
- **No Firebase.** One user on one phone does not need auth or a cloud database. Local storage plus JSON export is faster, private and free forever.
- **Data speaks in monospace, prose speaks in system sans.** Every number, label and readout uses SF Mono to give the instrument-panel feel; content stays in SF Pro so it reads naturally.

## Not built yet

Finance tracker, resume builder, reading tracker, project portfolio, vision board, push notifications, and the AI assistant.

The AI assistant needs one thing this build cannot do safely: an API key. A key pasted into a public static site is visible to anyone who views the source, and it will be scraped and drained. The correct free route is a Cloudflare Worker (free tier) that holds the key and proxies requests, with the app calling the Worker. That is roughly 30 lines of Worker code plus a chat panel here — worth doing as v2, once you have used v1 for a couple of weeks and know which modules you actually open.

Web push notifications work on iOS 16.4+ but only for an app installed to the home screen, and they need a push service. Local reminders through iOS Shortcuts are a simpler first step.
