# Installing this as a home-screen app (Android & iPhone)

The app is already built as an installable **PWA** (Progressive Web App) — it has an icon, an app name, and works offline. There's just one catch: **phones only allow "install to home screen" for apps served over a real web address (https://...), not for a file opened directly from Downloads.** This is a phone/browser security rule, not something this app can work around.

The good news: putting it online takes about 2 minutes and is completely free.

## Step 1 — Put the files online (pick one)

### Option A — Netlify Drop (fastest, no account needed)
1. Go to **[app.netlify.com/drop](https://app.netlify.com/drop)**.
2. Drag the whole app folder (all the files: `index.html`, `manifest.json`, `service-worker.js`, the icon PNGs, etc.) onto the page.
3. Netlify gives you a live URL like `https://random-name-123.netlify.app`. That's your app's address — open it on your phone.
4. *(Optional)* Make a free account on Netlify afterward to keep the link permanent and get a nicer name — un-claimed drops can expire.

### Option B — GitHub Pages (permanent, free, needs a free GitHub account)
1. Create a new repository on [github.com](https://github.com) (e.g. `hr-assessment-app`), and upload all the app files to it.
2. Go to the repo's **Settings → Pages**.
3. Under "Build and deployment," set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
4. After a minute, GitHub gives you a URL like `https://yourusername.github.io/hr-assessment-app/`. That's your app's address.

Either option works — Netlify is quicker to try today, GitHub Pages is nice if your IT team already uses GitHub.

## Step 2 — Install it on Android
1. Open the app's URL in **Chrome**.
2. Tap the **⋮** menu → **Install app** (or **Add to Home screen**). You can also tap the **📲 Install App** button in the app's sidebar if it appears.
3. It now opens from an icon on the home screen, full-screen, no browser bar.

## Step 3 — Install it on iPhone
1. Open the app's URL in **Safari** (must be Safari, not Chrome, for this to work on iOS).
2. Tap the **Share** icon (square with an arrow) at the bottom.
3. Scroll down and tap **Add to Home Screen**.
4. Tap **Add**. It now opens from an icon, full-screen, no browser bar.

## Offline use after installing
The first time each staff member opens the app (online), it caches everything it needs — the app itself and the OCR engine. After that, it keeps working with no signal, including scanning and saving results. Results just wait in the app until the phone is back online, then sync to your Google Sheet automatically.

## If you update the app later
If you ever want to change something in `index.html` in the future, re-upload the updated files to whichever host you chose. Phones will pick up the update automatically the next time they're online (may take one extra reopen of the app to fully refresh).
