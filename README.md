# 🥷 Ninja Hands

A browser-based hand gesture detector that triggers dramatic visual effects using your webcam. No installs, no servers — pure client-side magic.

## How to use

1. Open `index.html` in Chrome or Safari (desktop or mobile)
2. Allow camera access when prompted
3. Hold a hand sign steady for ~8 frames — the effect fires!

## Gestures

| Sign | Gesture | Effect |
|------|---------|--------|
| 🤙 | **Hang Loose** — thumb + pinky extended | Purple lightning bolts arc across the screen |
| ✌️ | **Peace** — index + middle finger V | Matrix rain: green falling katakana |
| 🤘 | **Rock On** — index + pinky up | Fire bursts from screen bottom, red flicker |
| 👌 | **OK Sign** — thumb + index circle | Rotating portal vortex expands from center |
| 🖐️ | **Open Palm** — all fingers extended | Shockwave ring + screen shake |
| 🤞 | **Crossed Fingers** — index over middle | Gold + white sparkle explosion |
| 🤫 | **Silence** — index finger pointing up | Spotlight follows your fingertip |

## Technical details

- **Hand detection**: [MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands) via CDN — 21 landmarks per hand, runs entirely in-browser
- **Gesture logic**: finger extension derived from landmark Y-positions (tip vs MCP knuckle)
- **Debouncing**: gesture must be held for 8 consecutive frames before triggering
- **Cooldown**: 2 seconds between re-triggers of the same gesture
- **Effects**: Canvas API with requestAnimationFrame — particles, shaders, compositing
- **No build step**: single `index.html`, deployable to GitHub Pages as-is

## Browser support

- Chrome 90+ ✓
- Safari 15+ ✓
- Firefox 90+ ✓ (may need `media.devices.insecure.enabled` for localhost)
- Requires HTTPS or localhost for camera access

## Deploy to GitHub Pages

```bash
git push origin main
# Enable GitHub Pages in repo Settings → Pages → main branch / root
```
