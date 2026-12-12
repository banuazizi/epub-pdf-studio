# Offline EPUB & MOBI to PDF Studio — v3.3 (build 3.3.12-2026)

Created by Amir Fard · Modified in Claude AI Sonnet 5.5

Installable web app (PWA). Everything runs in the browser; books never leave the device.

## Put it on GitHub Pages
1. github.com → New repository → name it (e.g. `epub-pdf-studio`) → Public → Create.
2. "uploading an existing file" → drag in the CONTENTS of this folder
   (`index.html`, `manifest.webmanifest`, `sw.js`, `icons/` folder) → Commit.
3. Settings → Pages → Source: "Deploy from a branch" → Branch: `main`, folder `/ (root)` → Save.
4. After ~1 minute the site is at https://YOUR-USERNAME.github.io/epub-pdf-studio/

## Install on Android
Open that address in Chrome or Samsung Internet → menu (⋮ or ≡) → "Install app" / "Add to Home screen".
After the first load it also works offline. Sharing an .epub/.mobi to "EPUB→PDF" from a file manager opens it directly.

## Updating
Replace `index.html` (and bump `CACHE` in `sw.js`, e.g. `studio-app-v3.4`), commit. Installed apps show a "New version available — Update now" banner by themselves.
