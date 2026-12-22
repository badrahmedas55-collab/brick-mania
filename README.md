# كسّار الطوب — Brick Breaker (mobile web game)

A one-finger brick breaker for phones. Portrait, full screen, Arabic UI, works offline, installs to the home screen.

## Files

```
index.html              the whole game (HTML + CSS + JS, no libraries)
manifest.webmanifest    web app manifest (name, icons, fullscreen, portrait)
sw.js                   service worker: caches the shell so it works offline
icon-192.png            app icon
icon-512.png            app icon
icon-maskable-512.png   Android adaptive (maskable) icon
icon-180.png            iOS home screen icon
```

No build step, no dependencies, no network calls.

## Run it locally

From this folder:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000> on the same computer, or `http://<your-computer-ip>:8000` from a phone on the same Wi-Fi.

Any static server works (`npx serve`, `php -S localhost:8000`, VS Code Live Server, ...).

Use `localhost` or `127.0.0.1` rather than opening `index.html` as a `file://` URL: the game itself runs from a file, but the service worker (offline caching and the install prompt) only works on `localhost` or `https`.

## Install on the phone

1. Open the page in Android Chrome.
2. Menu (⋮) → **Add to home screen** / **Install app**.
3. It launches fullscreen, portrait, without browser chrome, and keeps working with no connection.

On iOS, Safari → Share → *Add to Home Screen* works too (no service worker install prompt there, but the offline cache still applies once the page has been opened).

## Publishing

Upload the folder as-is to any static host over HTTPS (Netlify, Vercel, GitHub Pages, Cloudflare Pages, S3 + CloudFront...). No configuration needed; `index.html` is the entry point.

If you replace the files later, bump `CACHE = 'brick-breaker-v1'` in `sw.js` so returning players get the new version instead of the cached one.

## How it plays

- **Drag anywhere** on the screen to move the paddle (the paddle follows your finger with a little smoothing).
- **Tap** to launch the ball. After losing a ball, the ball sits on the paddle until you tap again.
- Bricks break with a short flash and a small particle burst. Some rows take two hits (they are darker and outlined).
- Lives: 3. Score: 10 per brick, 25 for a two-hit brick, 50 × level bonus when a level is cleared.
- Levels get denser (more rows and columns, tighter gaps) and faster (ball speed rises per level, capped so it stays playable).
- The game pauses itself when the app loses focus, and there is a pause button at the top left.
- Game over shows the score and a **«إعادة»** button; the best score is saved on the device.

## Where things live in the code

| What | Where |
| --- | --- |
| Colours, spacing, text styles | `<style>` block at the top of `index.html` |
| Arabic strings | the markup (overlays, HUD) and the two canvas texts (`اضغط لإطلاق الكرة`, level banner) |
| Level difficulty | `levelConfig(n)` — rows, columns, speed, number of two-hit rows |
| Brick colours | `COLORS` array; each level shifts the palette |
| Ball speed / physics | `SPD`, `stepBall()`, `moveBall()` (sub-stepped so the ball cannot tunnel through bricks) |
| Sound | `sfx` object (Web Audio oscillators, no audio files) |
| Saved data | `localStorage`: `brickBreaker.best.v1` (high score), `brickBreaker.mute.v1` (sound on/off) |

The mute button is the speaker icon next to the pause button; the choice is remembered.

Sound starts only after the first tap (mobile browsers block audio until a user gesture), which is why the start button also unlocks the audio context.
