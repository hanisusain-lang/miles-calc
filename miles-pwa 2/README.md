# Miles 3D Print Cost Calculator — PWA

A Progressive Web App (PWA) version of the Miles cost calculator. Installs to the home screen on **iPhone** and **Android** like a native app, runs full-screen, and works **offline** once installed.

---

## What's in this folder

```
miles-pwa/
├── index.html              ← The app
├── manifest.webmanifest    ← PWA metadata (name, icons, colors)
├── service-worker.js       ← Offline caching
├── logo-white.png          ← Header logo (white version on dark bg)
├── icon-*.png              ← App icons in all required sizes
└── README.md               ← This file
```

Everything is needed. Don't rename any file.

---

## Quick start: host it for free in 5 minutes

A PWA must be served over **HTTPS** to be installable on mobile (this is a hard browser requirement, not a Miles thing). Pick any free option:

### Option A — Netlify Drop (zero config, easiest)
1. Go to **https://app.netlify.com/drop**
2. Drag the entire `miles-pwa` folder onto the page
3. You'll get a URL like `https://miles-calc.netlify.app` — that's it
4. Visit that URL on your phone → install (instructions below)

### Option B — GitHub Pages (free, permanent)
1. Create a new repo on GitHub (e.g. `miles-calculator`)
2. Upload all files from this folder to the repo
3. Settings → Pages → Source: `main` branch, root folder
4. Wait ~1 min, get URL like `https://yourusername.github.io/miles-calculator/`

### Option C — Vercel
1. Go to **https://vercel.com**, sign in
2. Drag the folder, deploy. Done.

### Option D — Your own server / IT department
Just upload the folder to any web server with HTTPS. No backend needed — it's static files.

---

## Install on Android (Chrome)

1. Open the hosted URL in **Chrome**
2. You'll see an install banner inside the app — tap **Install**
   - **OR** tap the ⋮ menu (top-right) → **Install app** / **Add to Home screen**
3. The Miles icon appears on your home screen. Tap it — opens full-screen, no browser bar.

## Install on iPhone (Safari)

1. Open the hosted URL in **Safari** (must be Safari — Chrome on iOS can't install PWAs)
2. Tap the **Share** button (square with up-arrow, bottom of screen)
3. Scroll and tap **Add to Home Screen**
4. Confirm. The Miles icon appears on your home screen.

The app will work fully **offline** after the first launch.

---

## Updating the app

When you change anything (formula, design, etc.):

1. Open `service-worker.js`
2. Change `const CACHE_VERSION = 'miles-calc-v1'` to `'miles-calc-v2'` (bump the number)
3. Re-upload the folder to your host

Phones will automatically pull the new version next time they open the app while online.

---

## Tech notes

- **No backend, no database** — pure static PWA. Inputs are saved locally on each phone via `localStorage`.
- **Offline:** the service worker caches everything on first load. After that, no internet needed.
- **Profit margin:** 20% is hardcoded in the JavaScript (search for `profitMargin: 20` in `index.html`). Edit that line to change it.
- **Calculations are identical** to the original spec.
