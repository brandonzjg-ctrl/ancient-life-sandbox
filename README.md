# Ancient Life Sandbox

A single-file Three.js sandbox of Neolithic life in the Yellow River valley, China.
You wake with a band of six around a campfire and live off the land: gather, hunt,
farm, craft, keep a fire alive, found tribes, and explore an endless streaming world.

## Run it

Just open `index.html` in a browser (everything is self-contained; `three.min.js`
lives beside it). To serve it locally:

    python3 -m http.server 57701 --bind 127.0.0.1

then open http://127.0.0.1:57701/index.html in a browser.

## Controls

| Key | Action |
| --- | --- |
| WASD | walk |
| Shift | run |
| Space / LMB | attack |
| E | interact (gather, talk, invite, found a tribe, relight the fire, open a store) |
| F | chop trees / hunt |
| C | crafting menu |
| I | pack / inventory |
| R | eat · T drink from waterskin |
| V / B | pee / poop |
| X | sit / stand |
| Y | cycle crop for new farm patches |
| H | toggle fullscreen |
| Esc | close menus |

## What is in the game

- **Endless world** — terrain chunks stream in as you walk; the Yellow River always runs nearby.
- **Band of six** — gatherers, hunters, a firekeeper and a child; they work, eat, talk, grow up, and travellers can be invited in with food.
- **Camp building** — campfires, huts, farm patches (millet, wheat, rice, gourd, beans), camp store baskets, drying rack, woodpile.
- **Crafting** — stone axe, spear, torch, waterskin, plus villagers who craft structures and tools from the camp store's surplus.
- **Tribes** — one tribe per campfire. Found a new tribe at any lit, unclaimed campfire; its settlers keep their own hearth and their own camp store.
- **Farming, foraging and fishing** — berries, reeds, bamboo, lotus, herbs, mushrooms of many kinds, fish, deer, boar, rabbits, foxes, wolves.
- **Mushrooms** — red fly-agaric clumps, toadstools, chanterelles, shiitake, puffballs, honeycomb morels, glowcaps (they glow at night and grant night eyes), pale death caps, and fairy rings. Each grows where it does in life: under trees, on the riverbank, or in open grass.
- **Weather & seasons of the day** — rain, storms, night frost, campfire warmth, and a save that keeps your camp across restarts.

## Notes

- Saves live in the browser's localStorage (per-origin).
- `window.__ancient` exposes read/inspect hooks used for testing.
