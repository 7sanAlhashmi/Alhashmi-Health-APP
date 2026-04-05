# Hassan Health — Installation Guide

## What you have
A Progressive Web App (PWA) — no App Store needed. Works fully offline after first load.

---

## Step 1 — Host it free on GitHub Pages

1. Go to github.com → Sign up for a free account (or log in)
2. Click the **+** button → **New repository**
3. Name it: `hassan-health`
4. Set to **Public**
5. Click **Create repository**
6. Click **uploading an existing file**
7. Drag ALL 5 files into the upload area:
   - index.html
   - manifest.json
   - sw.js
   - icon-192.png
   - icon-512.png
8. Click **Commit changes**
9. Go to **Settings** → **Pages** (left sidebar)
10. Under "Source" → select **main** branch → click **Save**
11. Wait ~60 seconds → your URL appears: `https://YOUR-USERNAME.github.io/hassan-health`

---

## Step 2 — Install on iPhone

1. Open **Safari** on your iPhone (must be Safari, not Chrome)
2. Go to your GitHub Pages URL
3. Wait for it to fully load
4. Tap the **Share button** (box with arrow pointing up)
5. Scroll down → tap **"Add to Home Screen"**
6. Name it **"HH"** → tap **Add**
7. Done — it's on your home screen like any app

**To make it feel native:**
- Open it from the home screen icon (not Safari)
- It will open full-screen with no browser chrome
- Works offline — all data saved on your phone

---

## Step 3 — Install on MacBook

**Option A — Safari (recommended):**
1. Open Safari → go to your GitHub Pages URL
2. Go to **File** → **Add to Dock** (macOS Sonoma+)
3. Or: open in Chrome → click the install icon (⊕) in the address bar → **Install**

**Option B — Chrome:**
1. Open Chrome → go to your URL
2. Look for the install icon (computer with down arrow) in the address bar
3. Click it → **Install**
4. The app appears in your Applications folder and Dock

---

## How the score works

| Action | Points |
|---|---|
| Prayer at mosque | +27 |
| Prayer at home | +1 |
| Missed prayer | −5 |
| Meal checked off | +5 each |
| Protein target hit (85%+) | +15 |
| Calorie target hit (80%+) | +10 |
| Creatine taken | +10 |
| Warmup completed | +5 |
| Each exercise checked | +3 |
| Recovery completed | +10 |
| Sauna session | +8 |
| Steam room | +6 |
| Quran reading | +20 |
| Journaling | +8 |
| 8+ hrs sleep | +15 |

**Starting score: 750** (based on your health scan — multiple markers to improve)
**Level up: 1000 = Progressing, 1500 = Advanced, 2000+ = Elite**

---

## Your data
All data is stored locally on your device (localStorage).
It does NOT sync between iPhone and MacBook automatically — each device is independent.
If you want sync, let me know and I can add a simple cloud sync option.

---

## Updating the app
If you want to make changes:
1. Edit the files
2. Re-upload to GitHub (drag and drop over existing files)
3. App updates automatically within minutes
