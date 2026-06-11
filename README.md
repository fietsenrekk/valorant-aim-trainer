# RANGE+ — VALORANT Aim Trainer

A 3D browser aim trainer tuned to feel like VALORANT. Single HTML file, no build step, no dependencies beyond Three.js via CDN.

**Play it:** https://fietsenrekk.github.io/valorant-aim-trainer/

> For real mouse capture (pointer lock), open it in Chrome or Edge and click a mode — your cursor disappears and you aim like in-game. Type your VALORANT sensitivity in settings and your cm/360 matches exactly.

## Why it feels like VALORANT

- **103° horizontal FOV**, locked, recomputed per aspect ratio
- **1:1 sensitivity** — uses VALORANT's actual formula (0.07° per mouse count × sens) with raw input (`unadjustedMovement`)
- **Vandal ballistics** — 9.75 rounds/sec, 160 head / 40 body vs 100 HP bots (heads one-tap, bodies take 3), 25-round mag with R-reload, spray bloom after the 3rd bullet, heavy movement inaccuracy (stop to shoot)
- **Range-style arena** with distance markers at 15/20/25 m and the headshot ding at the real ~1245 Hz pitch
- Full crosshair editor (color / length / gap / thickness / dot / outline) with live preview

## Modes

| Mode | Drill |
|---|---|
| Gridshot | 3 orbs live at all times, 60 s — raw speed & precision |
| Flick Shot | 30 single targets — scores your flick reaction time in ms |
| Tracking | Strafing bot with random direction flips — scored by time-on-target |
| Range Bots | Headshot discipline at real ranges, Vandal damage model |

## Road to +50%

No trainer can honestly *guarantee* an aim boost — this one **measures** it. Your first 3 sessions per mode set a baseline; the menu tracks your rolling average against it with a progress bar to the +50% goal. Progress and settings persist in `localStorage`.

## Low latency

Pointer lock with raw input, desynchronized WebGL canvas, no antialiasing / shadows / post-processing, uncapped at your monitor's refresh rate with an FPS readout and an optional render-scale tradeoff.

## Run locally

Serve the folder with any static server and open it in a browser, e.g.:

```
npx serve .
```
