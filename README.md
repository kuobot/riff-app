# Riff

Tap the photo, get a new one, crossfade between them. That's the whole app.

## 1. Test locally

Just double-click `index.html` — it opens straight in your browser, no server needed.
The photos load over regular HTTPS from picsum.photos, so this works offline except for that fetch.

## 2. Put it on GitHub Pages (free)

1. Create a new repo on GitHub (public).
2. Add these three files to it: `index.html`, `manifest.json`, `icon-512.png`, `icon-180.png` (all in the repo root, not in a subfolder).
3. Go to the repo's **Settings → Pages**.
4. Under "Build and deployment", set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`. Save.
5. Wait about a minute, then refresh that Pages settings screen — it'll show your live URL, something like:
   `https://yourusername.github.io/riff-app/`

## 3. Add it to your phone home screen

**iPhone (Safari):**
1. Open the GitHub Pages URL in Safari.
2. Tap the Share icon (square with an arrow).
3. Tap **Add to Home Screen**.
4. It installs with the icon and name "Riff," and opens full-screen with no browser chrome.

**Android (Chrome):**
1. Open the URL in Chrome.
2. Tap the ⋮ menu → **Add to Home screen** (Chrome may also just prompt you automatically).

That's it — from then on it behaves like a real installed app, not a bookmark.
