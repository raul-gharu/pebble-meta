# Pebble The Penguin

An original 2D momentum-based platformer for mobile, built with JavaScript and HTML5 Canvas. No frameworks, no build step.

Pebble, a young penguin, races across a melting ice shelf to relight the aurora beacons before the long night. Build speed down slopes, belly-slide through loops, and collect snow crystals — but take a hit and they scatter everywhere.

## Play

Open `index.html` in any modern browser, or serve the folder with any static host (GitHub Pages, Vercel, Netlify).

To run locally:

```bash
npx serve .
# or
python3 -m http.server
```

Then open the local address on your phone or desktop. Landscape works best on mobile.

## Controls

**Touch (mobile)**
- Left / right buttons — run
- Jump button — jump (tap for a short hop, hold for a higher jump)
- Slide button — belly-slide (low friction, gains speed downhill)
- Hold slide + tap jump, then release — charge-dash

**Keyboard (desktop)**
- Arrow keys or A/D — run
- Space — jump
- Down or S — belly-slide
- P — pause

## Zones

1. **Ice Shelf** — slippery slopes, full loops and a cracking-ice bridge.
2. **Crystal Caves** — glowing caverns, water currents and bounce pads.
3. **Aurora Summit** — night climbs with wind updrafts under the aurora.

Each zone has checkpoints, snow crystals to collect, snow-crab enemies, springs, boost pads, spikes and a goal beacon. Completing a zone unlocks the next.

## How it works

- **Fixed timestep** at 60 updates per second, so the physics feel identical on any screen.
- **Momentum physics**: ground speed with acceleration, deceleration, friction and a top speed; a slope factor makes Pebble speed up downhill and slow down uphill.
- **Angle-based ground sensors** let Pebble run over slopes, curves and complete loops, tilting to match the ground angle.
- **State machine** with separate ground and air states, plus sliding, charging and hurt states.
- **Scatter mechanic**: taking a hit drops Pebble's snow crystals, which bounce and can be re-collected for a few seconds. Get hit with no crystals and he loses a life.
- **Generated audio**: chiptune music and sound effects are synthesised live with the Web Audio API — no audio files.
- **Mixed art style**: 16-bit pixel-art foreground over smooth vector aurora skies, all drawn in code.

All physics values live in one clearly commented place in the code, so the feel is easy to tweak.

## Originality

Everything in this game is original: the hero, world, zone names, art, music and level layouts were created for this project. No characters, sprites, music, sound effects or designs from any existing game are used.

## Roadmap

- Split the single file into modules (player, physics, tilemap, camera, entities, UI)
- Original sprite art (Piskel/Aseprite) and levels designed in Tiled
- Installable PWA version
- More zones and a boss
