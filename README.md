# Study Tracker

A Progressive Web App to track Dutch Grammar and Excel learning progress.

## Files
```
index.html      ← main app
manifest.json   ← PWA config
sw.js           ← service worker (offline support)
icons/
  icon-192.png
  icon-512.png
  favicon.png
```

## Deploy to GitHub Pages (5 minutes)

1. Go to github.com → click **New repository**
2. Name it `study-tracker` → keep it **Public** → click **Create repository**
3. On your computer, put all these files in a folder keeping the same structure
4. Upload them:
   - Click **Add file → Upload files**
   - Drag in all files (index.html, manifest.json, sw.js, and the icons/ folder)
   - Click **Commit changes**
5. Go to **Settings → Pages**
6. Under **Source**, select **Deploy from a branch** → choose `main` → folder `/root`
7. Click **Save**

Your app will be live in ~1 minute at:
**https://YOUR-USERNAME.github.io/study-tracker**

## Install as an app

**iPhone/iPad:**
1. Open the URL in Safari
2. Tap the Share button (box with arrow)
3. Tap **Add to Home Screen**
4. Tap **Add** — it appears on your home screen like a native app

**Android:**
1. Open the URL in Chrome
2. Tap the three-dot menu
3. Tap **Add to Home Screen** or **Install App**

**Desktop (Chrome/Edge):**
1. Open the URL
2. Look for the install icon (⊕) in the address bar
3. Click **Install**

## Features
- Works fully offline after first visit
- Dutch Grammar tracker — 3 parts, 155 lessons
- Excel tracker — 4 stages, 95 lessons
- Weekly progress strip with full history
- Progress saves in your browser (localStorage)
