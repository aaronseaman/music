# Studio Assistant

A songwriting and production console. Capture lyric, arrangement and mix decisions, watch them against a set of evidence-based patterns, and generate Suno v5.5 or Udio 1.5 prompts from the same fields.

Installable as a progressive web app: it runs full screen, works offline, and saves projects to the device.

## What's in the repo

```
index.html              the whole app — markup, styles, logic
manifest.webmanifest    name, colours, icons, standalone display
sw.js                   service worker: offline cache
icons/                  180 / 192 / 512 px PNGs, plus a maskable variant
```

No build step, no dependencies. Every path is relative, so it works from a project page like `username.github.io/studio-assistant/`.

## Put it on GitHub Pages

1. Create a repository — `studio-assistant` is a good name.
2. Upload these files at the repository root, keeping `icons/` as a folder. On the web: **Add file → Upload files**, then drag everything in.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
5. Wait a minute, then open `https://<your-username>.github.io/<repo-name>/`.

Pages serves over HTTPS, which service workers require. Opening `index.html` straight off your disk with `file://` runs the app fine but skips the offline cache and the install prompt.

## Install it on iPhone

1. Open the Pages URL **in Safari** — Chrome and Firefox on iOS can't add to the home screen.
2. Tap the Share button, then **Add to Home Screen**, then **Add**.
3. Launch it from the icon. No address bar, no tab, and it opens offline.

The app shows a one-time reminder of these steps on iOS until you install it or dismiss it.

On Android or desktop Chrome you'll get a real **Install** button instead.

## Shipping changes

Phones cache aggressively. After you edit `index.html`, bump the version string at the top of `sw.js`:

```js
const CACHE = "studio-assistant-v2";
```

That invalidates the old cache and the next launch pulls the new build.

## Where your work lives

Projects save to the browser's local storage on that device, automatically every 30 seconds and on Cmd/Ctrl+S. They do not sync between devices and they are not backed up anywhere. Use **Export project (.json)** for anything you'd be upset to lose — clearing Safari's website data will take the rest with it.

## A note on the evidence meter

The twelve criteria come from tendencies in music cognition research, hit analysis and production practice. They describe what often correlates with songs that travel, not what makes a song good. Songs you love break most of them. Treat a low score as a prompt to check your reasoning, not a defect to fix.
