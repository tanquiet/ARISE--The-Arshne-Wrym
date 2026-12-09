




https://github.com/user-attachments/assets/321f91db-ce89-4603-94c2-8400e5002c54





<img width="1179" height="538" alt="af73580b-1ba8-46f8-a496-48c324b5ea6d" src="https://github.com/user-attachments/assets/d0e09402-5f03-40ed-bd73-8f601bf8bc23" />

# ARISE: The Arshne Wrym 🐉

A gamified habit tracker where sticking to your habits helps you progress and unlock rewards — day by day, one streak at a time.

## About

ARISE turns habit-building into a game. Create the habits you want to build, check in on them each day, and watch your progress unlock as you stay consistent. The "Arshne Wrym" theme frames your daily discipline as a journey of growth — the more consistently you show up, the further you advance.

## Features

- **Create habits** — add the daily habits you want to track and build
- **Daily progress tracking** — check off habits as you complete them each day
- **365-day saga** — every marked day advances a knight's story: 12 chapters, milestone bosses, scene art, and a prologue/epilogue video. Miss 3 days in a row and it resets to Day 1
- **Month view & stats** — calendar heatmap, perfect-day streaks, and per-habit completion
- **Progress photos** — weekly photo journal with separate segments and a side-by-side compare
- **Reminders & backups** — daily nudge banner, browser notifications, and JSON export/import
- **Private by design** — everything is saved in your browser's local storage; nothing is uploaded

## Try it

Live: **https://tanquiet.github.io/ARISE--The-Arshne-Wrym/**

### Install it as an app

Arise is a Progressive Web App: once installed it opens full-screen from your home screen and works offline.

- **Android / Chrome / Edge:** open the link, then tap **Install app** (in the Reminders tab) or the browser's *Install* / *Add to Home screen* option.
- **iPhone / iPad:** open the link in **Safari**, tap **Share**, then **Add to Home Screen**.

Your data is stored on the device (IndexedDB), so use **Export backup** before switching phones or clearing browser data.

## Getting Started

This is a single-file browser app — no build step or dependencies required.

1. Clone the repository:
   ```bash
   git clone https://github.com/tanquiet/ARISE--The-Arshne-Wrym.git
   ```
2. Serve the folder (needed for offline mode / install; double-clicking `index.html` also works, just without those):
   ```bash
   cd ARISE--The-Arshne-Wrym
   npx serve .        # or: python -m http.server
   ```
3. Start creating habits and check in daily to track your progress.

## Project Structure

```
ARISE--The-Arshne-Wrym/
├── index.html             # the app (HTML, CSS, JS)
├── manifest.webmanifest   # app name, icons, colours for installing
├── sw.js                  # service worker — offline support & caching
├── assets/
│   ├── icons/             # app icons (PNG + SVG, incl. maskable & Apple)
│   ├── scenes/            # chapter scene art (chNN-N.jpg, epilogue-N.jpg)
│   └── video/             # prologue & epilogue videos
└── README.md
```

## Roadmap

- [x] Persistent storage for habits and progress across sessions
- [x] Streak stats and history view
- [x] Mobile-friendly polish
- [ ] Scene art for Chapter 9
- [ ] More unlockable stages/rewards
- [x] Move scene images/videos out of `index.html` into `assets/` for faster loading
- [x] Installable app with offline support

## 👨‍💻 Author

**Tanish**

GitHub: https://github.com/tanquiet

This project is early-stage and evolving. Issues and pull requests are welcome.

## License

No license specified yet — all rights reserved by default until one is added.
