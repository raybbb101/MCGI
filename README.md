# Hakoniwa

Dig, stack, and build a little world all your own.
An original voxel sandbox game that runs in the browser — no install, no build step.

**▶ Play:** https://raybbb101.github.io/MCGI/

## Play fullscreen / install from Chrome

1. Open the link above in Chrome (PC or Android).
2. Press **Fullscreen** on the title screen, or **F11** on a PC.
3. To install it as an app: press **Install as app** on the title screen,
   or use Chrome's install icon in the address bar (⋮ menu → *Install app* / *Add to Home screen*).
   The installed app opens fullscreen and also works offline after the first visit.

On iPhone/iPad: Safari → Share → *Add to Home Screen*.

## Features

- Endless worlds made from a seed: grassland, forest, desert, snowfield, sakura hills, beaches, mountains, caves and ores
- 30+ blocks with hand-drawn (code-drawn) pixel textures; glowing **Lumistone** lights up the night
- **Diamond-clear glass**: almost perfectly transparent, with cut, bevelled edges that catch the light, rainbow
  sparkles and dispersion (like a gem), sky reflections and sun glints. The sea and water stay visible through it,
  and there are no lines between neighbouring glass blocks
- **Diamond Glass** (new block): a flawless, polished crystal block, even clearer than glass, that catches the light
  like a diamond. Light is traced through the block colour by colour: it bends strongly on the way in (refractive
  index about 2), bounces off the mirror-like inner walls (total internal reflection) and splits into rainbow fire
  at the edges. Tiny sparkles that seem to sit inside the crystal flash in rainbow colours in sun and moonlight.
  Craft: 4 Glass + 1 Lumistone → 2 Diamond Glass
- Creative mode (unlimited blocks, flying) and Survival mode (health, fall damage, air, crafting)
- Original creatures: **Mofu** (fluffy, friendly) and **Kagebo** (shadow slime at night)
- Realistic clear water: refraction, waves, shore foam, caustics on the seabed, and **true mirror reflections**:
  trees, hills, sakura and creatures are reflected in the water, rippling with the waves (stronger at low angles, like real water)
- **Flowing water**: dig a hole or channel next to the sea and the water pours in and spreads into every open
  space below sea level, filling pits and tunnels step by step
- **Skill slot in the hotbar**: the slot after the blocks is the Frostbind skill. Tap it to cast,
  or select it and press Place / right-click. Q also works on PC.
- **Frostbind (ice skill)**: throw a spinning ice crystal (Q). Where it lands, ice spikes burst out of the ground
  and shatter, frost mist drifts up, and the water freezes outward from the impact into clear, cracked, sparkling
  ice you can walk on (it's slippery!). It melts back after about 20 seconds. Enemies hit by it are frozen.
- **Realistic sky**: soft clouds that drift across the sky with the wind, lit by the sun (golden and pink at sunset, silver-edged near the sun),
  a round glowing sun, a cratered moon with a halo, twinkling stars and a faint Milky Way. Clouds also reflect in the water.
- Day/night cycle with warm sunlight and cool shadows, sound effects, auto-save in the browser
- Phone controls: joystick, touch look, on-screen buttons

## Controls (PC)

| Key | Action |
| --- | --- |
| WASD | Move |
| Mouse | Look |
| Left click | Break / hit |
| Right click | Place / cast the selected skill |
| Space | Jump (double-tap to fly in Creative) |
| Shift | Fly down |
| Ctrl | Sprint |
| Q | Frostbind (ice skill) |
| 1–9 / wheel | Choose a hotbar slot (the wheel also reaches the skill) |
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
