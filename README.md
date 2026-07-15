# JEE Battle Royale Tracker — Offline App Bundle

## What changed for offline use

- **Auto-save to device storage**: the app no longer depends on Claude's `window.storage`
  (which only exists inside claude.ai). It now uses the browser's built-in `localStorage`
  automatically whenever that Claude-specific API isn't present — which is the case once
  this is opened as its own app. Every checklist tick, test, and daily log saves instantly,
  with zero setup, and works with no internet connection at all.
- **Backup/Restore stays as a bonus**, not a requirement — useful only if you switch phones
  or want an extra copy. Since data now lives on the device itself, you won't lose anything
  by just closing the app.
- **Offline installable (PWA)**: `manifest.json` + `sw.js` were added so the app can be
  "installed" (Add to Home Screen) and fully cached for offline use, which is also the
  standard first step toward turning it into a real APK (see below).
- **Reset / Clear All Data**: a red "🗑 Reset All Data" button next to Backup/Restore wipes
  everything on this device (with two confirmation prompts, since it can't be undone).
- The shared **Leaderboard** tab relied on Claude's shared cloud storage across users —
  that piece has no equivalent once fully offline/standalone, so it will just show your
  own device's data (or stay empty) instead of syncing with other people.

## Fixing colors that look faded on some phones

This was almost certainly Android's **WebView "Force Dark"** behavior — many phones auto-adjust
colors on web pages that don't explicitly declare their own color scheme, which mutes custom
dark-theme palettes inconsistently across devices/OS versions. Two things were added to stop it:

- `<meta name="color-scheme" content="dark only">` in the page head, plus `color-scheme: dark only;`
  on `html`/`body` in CSS — this tells the browser/WebView "this page is intentionally dark,
  don't reprocess its colors," which also fixes native-styled `<select>`/`<input>` widgets
  defaulting to a washed-out light theme on some phones.
- A `<meta name="darkreader-lock">` tag, plus duplicate `theme-color` tags for both light/dark
  system preference — extra insurance against browsers/extensions that try to auto-recolor
  pages based on the phone's system theme.
- `forced-color-adjust: none` and `print-color-adjust: exact` — stops some accessibility/print
  color-simplification modes from flattening the palette.
- Every gradient background across the app now also has a plain solid `background-color`
  fallback right behind it. On some lower-end phones/older WebViews, multi-stop gradients can
  render with visible banding or reduced saturation depending on the screen's color depth and
  the WebView's compositor — the solid fallback keeps the base tone consistent everywhere even
  if the gradient itself renders differently.
- If you package this as a TWA/APK with Bubblewrap, you can also force this at the Android
  level: after `bubblewrap init`, the relevant flag to add to the generated
  `AndroidManifest.xml` is `android:forceDarkAllowed="false"` on the `<application>` tag, which
  stops Android from touching the WebView's colors at all regardless of phone/OS version.
- If you instead used a generic "website to APK" builder tool (rather than Bubblewrap/PWABuilder),
  check its settings for anything named "Night mode", "Dark mode", "Reader mode", or "Data saver"
  and turn it off — several of these tools apply their own color-inversion layer on top of the
  page by default, which no amount of page-level CSS can override.

## Files in this bundle
```
index.html              → the app itself
manifest.json           → app name/icon/theme metadata (PWA)
sw.js                   → offline caching (service worker)
icon-192.png            → app icon, rounded corners (small)
icon-512.png            → app icon, rounded corners (large)
icon-192-maskable.png   → full-bleed version for adaptive/Android icon shapes (small)
icon-512-maskable.png   → full-bleed version for adaptive/Android icon shapes (large)
```
Keep all seven files together, in the same folder, when hosting or packaging.

## Turning this into an actual installable APK

An APK is an Android package — Claude can't compile and sign one directly inside this chat
(that needs the Android SDK/build tools, which aren't available here). But since this is
already a working offline-capable PWA, there are two realistic, low-effort paths:

### Option A — PWABuilder (easiest, no coding, browser-only)
1. Host these 5 files somewhere reachable by a URL — even a free static host works
   (GitHub Pages, Netlify, Vercel, Cloudflare Pages — drag-and-drop the folder in).
2. Go to **https://www.pwabuilder.com**, paste your hosted URL, and let it scan the site.
3. Click **Package for Stores → Android**. It will generate a signed (or ready-to-sign) APK/AAB
   using your `manifest.json` and icons automatically.
4. Download the APK and install it on an Android phone (enable "install from unknown sources"
   if prompted), or upload the AAB to the Play Store.

### Option B — Bubblewrap CLI (if you want it fully local/offline)
Requires Node.js, and Bubblewrap will download the Android SDK + JDK on first run (needs
internet once, for setup only):
```bash
npm install -g @bubblewrap/cli
bubblewrap init --manifest https://your-hosted-url/manifest.json
bubblewrap build
```
This produces a signed APK you can sideload directly — no app store needed.

Either way, once installed as an APK, the app runs fully offline and saves data straight to
the phone's local storage automatically, exactly as it does in the browser version — there's
nothing extra to configure.
