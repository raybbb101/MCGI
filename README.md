# ハコニワ (Hakoniwa)

ほって、つんで、きみだけの箱庭をつくろう。
An original voxel sandbox game that runs in the browser — no install, no build step.

**▶ Play:** https://raybbb101.github.io/MCGI/

## Play fullscreen / install from Chrome

1. Open the link above in Chrome (PC or Android).
2. Press **「全画面にする」** on the title screen, or **F11** on a PC.
3. To install it as an app: press **「アプリとしてインストール」** on the title screen,
   or use Chrome's install icon in the address bar (⋮ menu → *Install app* / *Add to Home screen*).
   The installed app opens fullscreen and also works offline after the first visit.

On iPhone/iPad: Safari → Share → *Add to Home Screen*.

## Features

- Endless worlds made from a seed: grassland, forest, desert, snowfield, sakura hills, beaches, mountains, caves and ores
- 30+ blocks with hand-drawn (code-drawn) pixel textures; glowing **ひかり石** lights up the night
- Creative mode (unlimited blocks, flying) and Survival mode (health, fall damage, air, crafting)
- Original creatures: **モフ** (fluffy, friendly) and **カゲボウ** (shadow slime at night)
- Realistic clear water: refraction, sky and cloud reflections, waves, shore foam, caustics on the seabed
- **氷の術 (Ice skill)** — throw an ice orb (key **Q** / snowflake button). Water near the impact freezes into thin ice
  you can walk on (it's slippery!), then melts back after about 20 seconds. Enemies hit by it are frozen.
- **紅月の刻 (Crimson Moon, world skill)** — key **R** / red-moon button. Night falls, the moon turns crimson, the sea becomes blood,
  the world sinks into red fog with drifting embers, heartbeats and a low drone, and red-eyed カゲボウ swarm out.
  Lasts 40 seconds, then the world returns to its normal time (25 second cooldown).
- Day/night cycle, clouds, stars, sound effects, auto-save in the browser
- Phone controls: joystick, touch look, on-screen buttons

## Controls (PC)

| Key | Action |
| --- | --- |
| WASD | Move |
| Mouse | Look |
| Left click | Break / hit |
| Right click | Place |
| Space | Jump (double-tap to fly in Creative) |
| Shift | Fly down |
| Ctrl | Sprint |
| Q | Ice skill |
| R | Crimson Moon (world skill) |
| 1–9 / wheel | Choose block |
| E | Inventory and crafting |
| F3 | Coordinates |
| Esc | Menu |

## Run locally

Everything is in `index.html`. Open it directly, or serve the folder so the install/offline features work:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Files

- `index.html` — the whole game (WebGL2, no libraries)
- `manifest.webmanifest`, `sw.js`, `icon-*.png` — let Chrome install it as a fullscreen app and play offline
