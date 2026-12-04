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
- 30+ blocks with **realistic high-resolution textures** (all generated in code): weathered stone, rounded cobbles,
  real brick and mortar, wood grain with knots and nails, pebbly soil, rippled sand, woven cloth, brushed iron, bookshelves.
  Surfaces catch the sunlight with subtle relief (bump lighting). Glowing **Lumistone** lights up the night
- **Real glass**: almost perfectly clear, with soft sky reflections, a faint green tint on the outer edges, sun glints,
  and no lines between neighbouring glass blocks
- Creative mode (unlimited blocks, flying) and Survival mode (health, fall damage, air, crafting)
- Original creatures: **Mofu** (fluffy, friendly) and **Kagebo** (shadow slime at night)
- Realistic clear water: refraction, waves, shore foam, caustics on the seabed, and **true mirror reflections**:
  trees, hills, sakura and creatures are reflected in the water, rippling with the waves (stronger at low angles, like real water)
- **Skill slot in the hotbar**: the slot after the blocks is the Frostbind skill. Tap it to cast,
  or select it and press Place / right-click. Q also works on PC.
- **Frostbind (ice skill)**: throw a spinning ice crystal (Q). Where it lands, ice spikes burst out of the ground
  and shatter, frost mist drifts up, and the water freezes outward from the impact into clear, cracked, sparkling
  ice you can walk on (it's slippery!). It melts back after about 20 seconds. Enemies hit by it are frozen.
- **Realistic sky**: soft drifting clouds lit by the sun (golden and pink at sunset, silver-edged near the sun),
  a round glowing sun, a cratered moon with a halo, twinkling stars and a faint Milky Way. Clouds also reflect in the water.
- **Organic, realistic plants**: oaks grow several real branches, each ending in its own leafy cluster, so every
  crown has a natural, uneven shape with bright sunlit tops and shady insides. New **birch** trees with white bark.
  Trunks are round and tapered with root flares, and branches bend out to the
  crown, and soft leafy canopies made of hand-painted leaf clusters (pines get layered needle sprays and their own
  Pine Needles block). Grass grows as individual curved blades, flowers have stems, leaves and blooms. Everything
  sways in the wind, sunlight glows through the leaves and grass color varies naturally across the land.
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
