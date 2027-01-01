# Changelog — Ancient Life Sandbox

A record of what changed in the game (`index.html`). Newest first.

## 2026-12-31

### Farts, gas and a burning butt
- **B** (or the **Fart** touch button) fires a fart: `SFX.fart()` synthesizes one on the fly through the existing Web Audio graph (saw/square oscillator with an exponential pitch drop, tanh waveshaper, resonant lowpass, a flutter gain curve with a random stutter, plus a bandpass-noise rasp — random pitch, length and flutter every time) and `gasPuffFx()` throws 9 yellow-green puffs out behind the player through the shared `puffs` particle pool.
- **Gas** (`gas` 0–100): each fart adds 12–20; it decays 2/s (15/s while burning). A new **Gas** HUD row (`#vr-gas` / `#b-gas`, hidden while gas is 0, `.low` at ≥70 or while burning) shows the level.
- **Your butt can catch fire** (`buttFire` 6.5 s): a fart within 5 m of a lit campfire when gas ≥ 28 ignites, and reaching 100% gas ignites on its own. `igniteButt()` zeros the gas, flares the nearest fire (+8 fuel), plays `SFX.ignite()`, flashes "🔥 YOUR BUTT IS ON FIRE — run for the river, or press B to drop and roll!" and shows three flame cones (`buttFlames`) on the player's backside. While burning: −2.5 hp/s, +12 warmth/s. Out by: `waterNear()` (river/marsh — "the fire hisses out"), pressing B again ("you drop and roll in the dust"), the timer running out ("the flames burn out on their own"), or death — `CAUSE_TEXT.burn` = "Your own gas caught fire — you burned to death."
- Resets: `newWorld()`, `respawn()` and `loadGame()` clear gas/buttFire. Not saved (ephemeral, like the puffs). Hooks: `__ancient.gas()`, `__ancient.fart()`. Verified in the headless harness: key B → gas 14.6, 9 puffs, flash; 6 farts in the open → 100% → ignite; 6×`updateFarts(0.5)` → hp −7.5, flames visible; roll → out; river → sizzle out; campfire → 2 farts ignite, fire 80→88; death by burn card; respawn/save/load/newWorld reset; 240-tick soak errs []. Rebuilt `ancient-life-sandbox.html` (game script byte-identical).

### Performance — crop pools draw only what exists
- The crop part pools (`CPOOL`) were allocated for the worst case (15000 grains, 3500 leaves…) and every unused slot was still drawn every frame even though it sat hidden at scale 0.0001. `trimCPools()` now sets each pool's `InstancedMesh.count` to the slots actually allocated (`CPOOL[k].n`), called at the end of `makePlot` and `refreshPlot`. Scene triangles at the fresh camp: 6.04M → 5.51M (−525k, ~9%), draw calls unchanged; planting, adding a plot and a 300-tick soak stay clean, errs [].

### Iron — ore in the hills, smelting and iron tools
- **Iron ore** (`ironOre`, ⛰️): 14 rust-brown boulders (dodecahedron rock with reddish lumps) on high ground — `heightAt > 6`, off the river, at least 25 m from camp; chunk generation adds 22% as many to every new chunk; respawn 150 s. The prompt reads **"Mine iron ore (+1)"**. A stone axe cannot break it ("locked in hard rock — bring a flint axe"); a flint or iron axe can.
- **Blueprint "Iron smelting"** — discovered as soon as you carry iron ore. Unlocks three recipes:
  - **Smelt Iron** (`smelt`) — 2 iron ore + 2 wood at a lit fire → +1 iron (🔩).
  - **Iron Axe** (tier III) — 2 iron + 1 wood + 1 fiber, requires a Flint Axe: every chop gives 2 wood plus a 40% chance of a third (flint gives 1–2); wears 1.1 per chop (flint 1.5, stone 2.2).
  - **Iron Spear** (tier III) — 2 iron + 2 wood + 1 fiber, requires a Flint Spear: 5 damage a thrust (stone 2, flint 3) — two hits kill a boar; wears 1.6 per use (flint 2.2, stone 3).
- `wearTool` now steps down a tier at a time: tier 3 → flint ("🔩 The iron axe head chipped — you are left with a flint axe."), flint → stone, stone → gone.
- New goal (before the silk one): "Mine iron ore in the hills and smelt iron at a lit fire" — 0/2 → "ore mined · 1/2" → done. Iron ore and iron appear in the HUD pack, the inventory Materials list, the gift list, the store deposit list and trade value (ore 3, iron 12).
- Verified headless: 14 home ore nodes (h 6.8–15.1) plus 19 chunk sets; prompt "Mine iron ore (+1)"; stone axe refused; flint axe → +1 ore, blueprint discovered on the next discovery tick; smelt 2 iron from 4 ore + 6 wood at a fire; Iron Axe and Iron Spear crafted ("Iron Axe", "Iron Spear"); iron axe 12 chops → gains [2,2,2,3,2,3,3,3,3,2,2,2], 1.1 wear each (flint axes chop 1–2); boar 9 hp → 4 → dead in two iron thrusts; wearTool 3→2→1; save/load keeps iron, tier and blueprint; 600-tick soak errs []. VLM: "large rust-brown boulder … E Mine iron ore (+1)".

### The heart — ECG monitor, rhythms and CPR
- **ECG monitor** in the top-right corner, under the map (`#ecgpanel`, 198 px): a live 3.6 s trace (`#ecgcv`), the rhythm name (`♥ ECG · Sinus`) and bpm. Seven rhythms carried over from the voxel sandbox's ECG engine: **sinus, bradycardia, tachycardia, PVCs (bigeminy), VTach, VFib, asystole** — each with its own colour (the card border takes the rhythm colour too).
- **Your heart rate** (`updateHeart`, every world tick): 64 at rest, ~84 walking, ~134 running (Shift); +18 fever, +14 poison, +26 when health < 25, +10 tired, +8 cold, −14 sitting; a wolf within 8 m or a boar hunting you within 10 m adds +24/+22; smoothed at 1.2/s. The rhythm follows: bpm ≥ 128 tachycardia, ≤ 54 bradycardia, health < 26 PVCs, health < 10 VT — each with a caption line under the trace.
- **Cardiac arrest**: `die(cause)` no longer kills outright. If a band member (not down, not the child) is within 22 m (Ai preferred, −5 m) you collapse with **"Your heart has stopped"**, the trace runs VFib for 6 s then flattens to asystole, and that member runs to you and pumps chest compressions (1 per 0.4 s, 8 needed, 24 s window). Success → `reviveFromArrest()`: health 26 and "♥ NAME brings you back — you gasp, and your heart beats again." Failure — nobody near, the window runs out, or a second death before you respawn — gives the usual "You have died" screen (`finishDeath`).
- **CPR for members**: `collapseMember` / `hurtMember` stop the member's heart (`m.arrest={t,prog,cd}`); the prompt **"CPR NAME — chest compressions (0/8)"** (pr 3.7, 2.5 m) → `cprMember(m)` (E, 0.3 s apart); 8 compressions → "♥ NAME's heart starts again — they gasp and their eyes open!", down 1.2 s, health 0.45·MHP. Untreated: they come round on their own when the 24 s timer ends, weak (health 0.55·MHP). While an arrested member lies within 4.6 m the monitor traces **them** (title "♥ ECG · He · VFib", bpm "no pulse", "Press E at their side to do CPR").
- Hooks `__ancient.heart()`, `__ancient.cpr(name)`; `resetHeart()` on `begin` / `newWorld` / `loadGame` / `respawn`. Verified headless: 64 → 134 running (tachy) → 50 sitting (brady); hp 20 → PVCs, hp 8 → VT; die('hunger') → Ai ran, 8 compressions, revived at 3.2 s (hp 26, spent), a second death went straight to "You have died", respawn reset; member arrest → "CPR He" prompt → 8× E → ROSC; no-CPR wake after 24 s; flatline `peak 0.01` / "no pulse"; 900-tick soak and save/load clean, errs []; VLM previews: "♥ ECG · Sinus · 64 bpm · Normal sinus rhythm — steady" and "♥ ECG · He · VFib · no pulse · chaotic waves".

### The "Your band" panel is wider
- The band list card is now **432 px wide** (the other left-column cards stay 238 px): `#leftcol{width:432px;align-items:flex-start}` + `#leftcol>.panel{width:238px}` + `#leftcol>#bandpanel{width:432px}`. With 12+ members every row ("Tu Gatherer ♥1 — gathering berries for the camp store" + the germ bar) used to be cut to ~76 px of activity text; at 432 px **0 of 16 rows clip** (measured in the DOM).

### The band can grow to sixteen
- **Band size cap raised from 12 to 16** (`BAND_MAX`): travellers keep coming until 16, `inviteStranger` says "Your band is already 16 strong." when full, `spawnWanderer` stops at the cap, and the **Thrive** goal now reads "3 tribes, 16 in your band, 25 food in the store" (max 44). Seat angles, the camp-store standing ring and the band panel all already scale with the band size.

### The wolf den
- **A den for the pack**, out on the high ground (~68 m from camp — 67, -21.8 in the standard valley): an earthen mound with a dark mouth facing the camp, rim stones, bones, a skull and paw prints, and a **wolf cub** playing at its front. Its position is saved (`den:{x,z,blocked,blockedUntil,pup}`); trees and POIs keep clear of it.
- **Block the wolf den · 4 stone, 2 wood** — stand at the den (E): you pile stone and timber over the mouth, the pack bolts (every wild wolf is driven off) and **no wolves come for the night for 3 days**. The blocked prompt counts down the hours; then the wolves dig the den open again ("🐺 The wolves have dug their den open again") and the night event returns.
- **The night's wolves howl down from their den** — the `wolves` event is skipped while the den is stopped up, and its line now says so.
- **Tame the cub** — the young wolf at the den is calm and playful; offer it berries three times (the existing prompt reads "Offer berries to the wolf (young) — trust 0/3") and it becomes a dog at your fire. Its trust is saved.
- Hooks: `__ancient.den()`, `__ancient.blockDen()`. Docs: notes.html taming card, README, this entry.

### The band eats again — starvation with a full camp store
- **Members #7 and up could never reach the basket.** Store errands and the gatherer/hunter deposit walks used per-index points `STORE.x+(i-2)*0.7, STORE.z+1.2` (deposit `(i-0.5)*0.9` / `(i-3)*0.9`): only indexes 0–5 land within the 2.5 m eating reach (#6 Ai was already at 3.05 m), so a band of 13 left six people standing "going to the camp store for berries" until they starved while the basket stayed full. New `storeSpot(i, r)` = tight golden-angle ring (alternating radius r / r+0.35) around the basket, used by all five store walks (food 1.4, tools 1.5, herbs 1.2, gatherer 1.45, hunter 1.6) — everyone reaches and eats.
- **"Too weak — resting by the fire" no longer blocks eating.** `hp<8` sent a member to sit before any hunger/thirst errand, and healing needs hunger>50 — a weak member starved at the fire. Now the rest only starts when hunger ≥ 42, greens ≥ 30 and thirst ≥ 42, so they eat and drink first, then rest and mend.
- **Spoiled food in the camp store rots away** instead of piling up forever (251 on day 95, still counted as food): `dt*(0.25+spoiled*0.004)` per second, every 6 rotted becomes 1 compost in the basket.

### Give Ai millet (gifts for the healer)
- Talking to **Ai** now opens a chat window with a **🎁 Give** button — the same gift picker as for the rest of the band (Food / Materials, millet included). Picking millet hands it over: "🎁 You give Ai 🌾 millet — For the sick and the tired — a healer never turns down a gift."
- She thanks you in her own voice and sometimes gives **herbs** back (new Healer line in `giveGift`'s thanks map and `Healer:'herb'` back-gift; defensive guard so unknown roles can never write a `pack[undefined]` key). The gift dialog's "Just talk" still returns to her chat.

### Germs rebalanced: every infection can fever, even growth, longer fevers
- **Every one of the twenty germ kinds can now end in its own fever.** The seven that could never fever do: **worm fever** 42 (`GKWO.fever`, new branch in the fever chain), **smoke** 40, **fly** 44, **tooth** 30 (stage 12), **leech** 40, **chaff** 40, **slime** 40 — all named in `GKFEV` and wired through `fevThresh()`/`fevName()`/`startGermFever()`.
- **Fevers last longer**: a germ fever burns **200 s** (was 140) and a re-flare adds **60 s** (was 50) — player and band members alike.
- **Even growth**: several kinds used to grow slower than the body clears (0.19/s), so they could barely ever take hold. Steady sources now reach their stage in ~40–50 s and their fever in ~90–145 s: chest +0.55/s, skin +0.55/s, river +0.5/s, foot +0.5/s (wading, and soaked feet too, `th` 15), smoke +0.55/s, fly +0.55/s, ticks 13%/s (+4), crowd +0.5/s per band mate (up to 2), night +0.5/s, leech attaches 3%/s; mosquito bites now add 5 marsh germs.
- **Event doses brought into line**: raw meat belly 20 + worm 10, raw fish belly 12 + worm 12, berries tooth +4 / fruit +5 (greens scrub 5), spore +10 a mushroom, hide +10 (rack) / +6 (cook), chaff +12 a harvest, slime +10 a fish.
- **Decay weights**: tick 0.5 (was 0.3), tooth 0.5 (was 0.35).
- Docs: notes.html germ bullets and README germ sections updated to the new numbers.
- Verified headless: 20/20 kinds start their own fever at `fevThresh(k)` with the right name; fever timer 200; stage/fever times: river 37.5/96 s, soaked feet 38.5/101 s, smoke stage 32 s, tick 71/107 s, night 40.5 s, crowd 17.5/50 s, chest 32/91.5 s, skin reaches the rash (slower while wet>=60 still washes it, as before); numeric sim matches (stage 36–50 s, fever 112–143 s); events: berries tooth 4, fish belly 12 worm 12, raw meat belly 20 worm 10, mushroom spore 10; save/load round-trips the new kinds; errs [].

## 2026-12-30

### Stories are read aloud when Sound is on
- When a band member tells an old tale by the fire, the game now **speaks it**: the teller's name, the tale's title and the whole text are read with the browser's speech synthesis (`speechSynthesis`; Chrome on Linux → speech-dispatcher / espeak-ng), and the story card stays up until the voice has finished (`storyT` is re-armed while the voice runs).
- Follows the Sound button / **M**: muted, the card still shows and nothing is spoken; muting mid-tale stops the voice at once. **P** / Esc pause stops the voice and resuming reads the same tale again from the top (Chrome on Linux ignores `speechSynthesis.pause()`); walking away from the fire (>13 m) hides the card and stops the voice. The band-passed murmur syllables are skipped while the real voice speaks (they still cover when no voice is available or the sound is off).
- Hooks: `__ancient.story()` now also returns `speaking, paused, hasVoice, muted`.
- Verified headless: Sound on → `tellStory()` opens the card and `speechSynthesis.speaking` true; `storyT` forced to 0.4 held at 0.3 while speaking; pause → voice stopped (`paused:true`), resume → speaking again; mute → stopped at once and the next tale shows silently; unmute → the next tale speaks; walking 30 m away → card hidden, silent; errs [].


## 2026-12-30

### Shear a sheep without killing it
- Walk to a tame adult **sheep** and press **E**: the prompt now offers **"Shear NAME the sheep · +1 wool"** first — +1 wool straight into your pack, the sheep lives on, and it visibly looks shorn (no fleece puffs, bare tan body). The fleece grows back in about **75 seconds**, then you can shear it again.
- Slaughter is still there when you want meat (it shows on E once the sheep is shorn; two presses as before). Donkeys, horses and the rest are unchanged.
- The camp's own passive shearing (+1 wool into the camp store) still runs as before.
- Verified headless: wild sheep → "Offer berries to the sheep — trust 0/3"; tame → "Shear Minty the sheep · +1 wool" → E gives wool 0→1, sheep alive, shorn look, prompt becomes "Slaughter Minty the sheep…"; after 30 s woolT 75→45, after 80 s fleece back; second shear → wool 2; ≠ donkey prompt unchanged; errs []. Vision check: shorn sheep clearly slimmer and fleece-less beside the woolly one, no defects.

## 2026-12-30

### New goal: live a whole year
- The goal chain now ends with **"Live a whole year in the valley — all four seasons"**: a year is 16 days (four seasons of four), progress shows `Year N · Day D · n/16 days`, and it is met when **Day 17** dawns.
- Finishing it flashes 🎊 "A full year on the Yellow River — the seasons have come full circle and you are still here." and chronicles "A whole year lived on the Yellow River — Year N begins."; it is the last goal, so the panel then reads "Every goal is met — the valley is yours."
- `yearOf(d)` helper added (one year = `SEASON_LEN*4` days). No save migration needed: old 8- or 9-entry goal saves get the year goal from `done()`.
- Verified headless: 11 goals with the new one last; day 5 → 4/16 (25 %), day 16 → 15/16 (94 %) not yet done, day 17 → done + 🎊 flash + `activeGoal()=-1`; HUD title wraps to two lines and the left column still fits 713 px; 8- and 9-entry old saves load with the goal done at day 86; errs [].

## 2026-12-30

### Silkworms and silk — mulberry leaves, trays, cocoons, cloth
- **Mulberry trees** now give **mulberry leaves** (+3, 35 s cooldown) and **wild silkworms** (+1 per tree, back after 300 s) as E prompts on the bark; a mulberry tree also grows in the home grove.
- **Silkworm Tray** recipe (2 wood, 2 fiber, 1 silkworm): a woven tray (max 4) fed 4 leaves → the worms spin 35 s → 3 cocoons; harvest empties the tray and it is restocked with a fresh silkworm. **Reel Silk Thread** at a lit fire (3 cocoons + 1 wood → 2 silk thread) and **Weave Silk Cloth** (2 silk + 1 fiber → 1 silk cloth, worth 36 in trade; silk thread 14, cocoons 6). `silkcloak` (sheep pass) uses silk thread too.
- New items `mulberryLeaf` 🍃, `silkworm` 🐛, `cocoon` 🪺, `silk` 🧵, `silkCloth` 🧣 — pack chips, inventory "Silk & textiles" group, camp store + trade, saved trays (`d.trays`, `__ancient.trays()`), cleared by `newWorld`. New goal at the end of `GOALS`: *Raise silkworms and weave a silk cloth*.
- Notes page gets a "Silk — mulberry leaves, silkworms and cloth" card; README section added.
- Verified headless: full chain leaf → worm → tray → 4 feeds → spin → cocoons → reel (fire-gated) → weave → goal, save/load, newWorld, `errs []`.

### Sheep, donkeys, horses and dogs — wool, pack donkeys, riding and a cloak
- New herds on the hills: **sheep** (5, some horned), **donkeys** (2), **horses** (3) and wild **dogs** (2). All tameable with three berry offers like the rest; they graze and wander with a shared grazer, flee from people while wild, and are restocked to their counts each dawn.
- Tame adults earn their keep: **sheep are sheared → +1 wool** to the camp store; **donkeys haul firewood → +1 wood**; dogs and tamed wolves guard the camp; all four kinds breed at the fire (tame cap 9 → 12).
- **Riding**: press E at a tame grown horse to mount — twice as fast, Shift to gallop, E to dismount (sitting, sleeping, dying and reloading all dismount). Tame horses cannot be slaughtered; wild ones can be speared (horse 6 raw + hide, sheep 4+1, donkey 5+1, dog 3+1).
- **Wool** (new item, trades for 4) + the **Silk-lined Cloak** recipe (3 wool, 1 silk, 2 fiber): night cold bites 25 % less (saved on the tool state as `tools.cloak`).
- The same working tree also carries the silkworm sericulture pass (mulberry leaves, wild silkworms on mulberry bark, silkworm trays, cocoons, reeling silk thread at the fire, weaving silk cloth).
- Verified headless: spawn counts/grounding, offer prompt, taming, ride prompt/mount/dismount, mounted speed 2.00×, sit dismounts, wool/wood production, cloak craft + warmth 10→7.5 per 10 s, save/load + old-save compat, newWorld reset, spear kill yields, 600-tick soak errs []; isolated previews read by the vision model as sheep (horned/plain), donkey, horse, dog, and the riding pose as seated correctly.

## 2026-12-30

### First-look video v2 — seasonal weather scenes (45 s)
- Re-cut `first-look.mp4` (45.2 s, 1356 frames, ~8.8 MB): new scene **10 · FOUR SEASONS** — a 2×2 collage of SPRING · BLOSSOM WIND / SUMMER · STORM / AUTUMN · WIND & LEAVES / WINTER · SNOW — and **11 · SNOW & BLIZZARD** (snow → blizzard split). New poster frame `first-look.jpg` taken from the four-seasons collage.
- Captions updated: title says "About forty-five seconds"; "1 · YOU WAKE" and the end card now say band of seven; all links retitled 37 s → 45 s (title button, notes.html, links.html, README).
- Game look tweaks that came out of the captures: storm skies darker slate (`0x5d6a78` grey target, stronger blend), heat gets a warmer/golden tint and closer haze (fog 42–168), so both read on screen.
- Verified: frame sweep of all 13 scenes — every caption fits the 107 px band and (except the deliberate 2-line scene 2) sits on one line; collage labels and weather read in tuned frames; video/Pages checks after push.

### Seasonal weather
- New skies: **snow**, **blizzard**, **windy**, **heat**, **blossom** (with icons/names in `WX_ICON`/`WX_NAME`, saved/loaded fine).
- `rollWeather` now rolls by season (Spring rain + blossom wind, Summer heat + storms, Autumn windy, Winter snow + blizzard), and a season change re-rolls the sky silently before the season flash.
- Falling particles: snow flakes, pink petals, autumn leaves (`makeFlakeSys`/`stepFlakes`, 760/460/420 points drifting on the wind); snow greys and whitens the light and pulls the fog in to ~104 m, blizzard to 30 m; heat adds a warm golden light and haze.
- Effects: snow/blizzard multiply night cold loss (×1.25/×1.7) and cool you by day (−0.35/−0.8 of the day warming rate) for you and the band; heat: thirst ×1.45 and spoil ×1.3; windy: fire burns ×1.3; new events blizzard/heat/windy.
- Notes page gets a "Seasonal weather" card; README documents it.
- Verified headless: season roll distribution over 600 rolls each; sky/particle states per weather; warmth 10.1→12.6→17.2 (clear/snow/blizzard), thirst 6.29→9.12 (heat), fire 28.9→37.5 (windy), season turn → winter sky; screenshots in scratch `wx/`; errs [].

### Online multiplayer + Ai the healer (band of seven) and a smarter band
- **Relay** `~/.local/share/ancient-mp/relay.py` (+ `~/.local/bin/ancient-mp`): serves the game over HTTP on 8765, relays WebSocket rooms on 8766, and proxies `/llm/v1/*` to the AI gateway with CORS.
- **Play online** (title button + `#mp` modal: server / room / name; `#mpHud` roster + chat log; `#chatbar` on Enter; Esc closes). Peers render as blue-named avatars (`netPeers`, `.tag.mp`), their chat floats above their head (`.say`), room clock follows the lowest-id player. URL `?mp=host:port&room=&name=` auto-joins. Hooks `net()`, `mpJoin()`, `mpLeave()`, `chat()`.
- **Ai the healer** — seventh band member (role Healer): follows you, picks herbs from herb nodes, keeps the store stocked, treats your fever/poison/wounds and band members' illnesses with herbs. Press E → "Talk to Ai · Healer" opens a chat window; replies come from the local AI gateway (`/llm/v1/chat/completions`, context-aware system prompt, `aiProbe` caching, 16 s timeout) or from `aiScripted` when no gateway is reachable. `#aiNote` says which.
- **Smarter band**: speech bubbles as you pass (contextual lines — hunger, cold, wolves, night fire, greetings), gatherers come to help when you chop a tree, hunters fight wolves that come at them, children/gatherers run to the fire from a wolf, badly hurt members rest before working.
- Copy: band of six → band of seven in the title, guide, notes, README; old saves get Ai added on load.
- Verified headless: band 7 (Ai Healer); Ai gathers herbs (store.herb 0→2) and stands at your side; prompt "Talk to Ai · Healer" even with berries in the pack; aiAsk → `source:'llm'` in-character reply through `http://127.0.0.1:8765/llm/v1`; scripted fallback; fake WS peer: join/roster/chat both ways/state/leave with name plate + say bubble + log; help-chop, wolf flee, hunter self-defence, weak-rest all trigger; `errs []`.

### First-look video (37 s) for new players
- `first-look.mp4` (1280×820, 30 fps, H.264, 7.2 MB, silent) + poster `first-look.jpg`: eleven scenes with a caption strip under each — title, you wake, watch the bars, gather (berries prompt → +2 picked), drink at the river, chop & hunt, craft panel, night fire, tame a deer (trust 0/3 → 1/3), valley wide — then an end card with the link and QR (is.gd/ancientlife, brandonzjg-ctrl.github.io/ancient-life-sandbox, hub is.gd/sandboxes).
- Built from real game stills captured in the headless harness (`__ancient.tp`, `nearest()`, `setTime`, `openCraft()`, `openInv()`, `toggleSit()`, `computePrompt().fn()`, `offer()`; deer shot freezes the animal with `cool=99; fleeT=0; grazeT=1e9; tx=x; tz=z` and offsets the camera so it is not hidden behind the player). Ken Burns + captions + crossfades rendered in PIL, piped to ffmpeg (`-crf 22 -preset slow`). Generator kept in scratch `vid/make_video.py`.
- Title card: new "▶ Watch the first look (37 s)" link beside "Notes & controls →" (hidden automatically when the page is opened from `file:`); notes.html has "New here? ▶ Watch the 37-second first look" at the top; links.html hub + README mention it. Desktop has `Ancient Life - First Look.mp4`.
- Verified: title link visible over http, hidden rule in the boot-guard script, game still boots (`errs()` []), standalone script sync, Pages serves `first-look.mp4` (video/mp4).

### Boot guard + more share links
- If the page cannot start (WebGL missing/blocked, a script failed to load) the title screen now shows why and greys out Begin instead of being silently dead (`window.__bootErr`, a capture-phase `error` listener, `#bootmsg` banner; skipped once the overlay is hidden so late errors never cover a running game).
- Title screen share line now lists both short links: `is.gd/ancientlife` and `tinyurl.com/ancientlifegame`.
- Verified: guard shows the WebGL banner and disables Begin on a simulated context error; game still boots cleanly with WebGL (errs []).

### Pee and poop removed
- Deleted the whole bladder/bowel feature: `V.bladder`/`V.bowel` (fills, alerts, HUD bars), hold timers + `accident()`, `pee()`/`poop()` and their `KeyV`/`KeyB` handlers and `#btnPee`/`#btnPoop` buttons, `pantsFx`/`updatePantsFx`, `pantsWet`/`pantsSoil`/`pantsMold`/`peeMold` (+ their mold drops), `spawnReliefMark`/`reliefMarks`/`updateReliefMarks`/`nearPoop`, the SFX, the band's `bladder`/`bowel` needs, `memberAccident`, the relief errand (`m.relief`) and `holdU`/`holdS`.
- HUD: `#vr-bladder` and `#vr-bowel` rows + CSS gone; hint line, touch button row, guide key row (`X` alone), guide meter list and the "dirty pants" germ tip updated; `__ancient.pee`/`poop`/`marks` hooks removed, `setVitals(hp,hunger,thirst,warmth)`.
- Save: `vitals.bladder`/`bowel` and `pants:[…]` no longer saved; `loadGame` deletes stray `V.bladder`/`V.bowel` and strips them from band needs; old saves load clean (verified with an injected save).
- Germs: **skin** now from damp clothes (`wet>=50 && !isRaining()` +0.45/s; rain still washes), **flies** from compost heaps only (`nearCompost` 2.6 m), dung/fly insect spot compost-only; belly "wet stools" stage reduced to the 35% flash/chronicle; `bowel` bumps removed from food/toadstool poison rows and `V.bowel` from eating.
- Verified headless: HUD rows/buttons/hooks absent, `state().vitals` keys = hp,hunger,thirst,warmth,rest,greens,germs; 60 s of world sim after a new game with no page errors; band texts carry no 🚽 flag; skin reaches itch (18.1) in ~65 s of soaked clothes; old-format save (with bladder 77 / bowel 66 / pants) loads and drops the fields; guide card 670 px fits.

### Vitals take longer to reach dangerous levels
- Slowed every vital drain (player `updateVitals` and band `tickMemberNeeds` together): food 100/430 → 100/800 s, water 100/340 → 100/620 s, rest 0.115/0.27 → 0.07/0.16 per s (idle/running), greens 100/1500 → 100/2600 s, bladder 100/150 → 100/260 s, bowel 100/240 → 100/420 s, night warmth 1.35 → 0.85 per s (torch/wind/wet/season multipliers unchanged). Band members: moving 0.11 / idle 0.07 rest.
- Time from a full meter to the danger line now: food 640 s (was 344), water 496 s in spring / 382 s in summer (was 272 / 260), rest 1,314 s (was 800), greens 2,392 s (was 1,380), bladder 260 s (was 150), bowel 420 s (was 240), warmth at night to 25% ≈ 104 s (was ~60).
- Measured headless with `updateWorld(0.5)` ticks: 640, 409.5 (summer), 1314.5, 2392, 259, 418, and warmth 25% at 104 s; errs [].
- Docs: notes.html band-rates line now reads 800/620/2,600/260/420 s; README "Vitals pacing" table; CHANGELOG entry.

### Domestication — tame, breed and use the animals
- `PET_DEF` (deer/boar→pig/rabbit/fox/wolf→dog: labels, names, slaughter yields) + `PET_PROD` (pig → truffle every 85 s, rabbit → fiber every 70 s, into the camp store). `BEASTS`, `petsAll()`, `wildNear(r)`, `petNear(r)`, `tamedCount(kind)`, `spawnKind`.
- **Tame**: E prompt over a wild animal within 3 m (shown while carrying berries or after the first offer) "Offer berries to the deer — trust N/3" → `offerBerries(a)`: 1 berry, `trust++`, `calmT=35`, `cool=10`, `atk=0`, no flee/aggro. Three offers → `tameAnimal` → `petSetup`: tame, `home` = Home Fire ±7 m, a name, `prodT`. Tamed boar = pig, wolf = dog. Calmed boars/wolves wander quietly until `calmT` runs out.
- **Protected pets**: `strike()` skips tame animals, `nearestPrey`/band defend/a running hunt task skip them, wolves no longer hunt tame deer; deer/rabbit/fox don't flee, deer/fox roam closer to home when tame.
- **`updatePets(dt)`** (from `updateAnimals`): young grow (grow 0→1 in 150 s, scale 0.45→1); products with a tame adult within 18 m of the home fire; breeding with two grown tame adults within 18 m (per-kind 95–165 s timers, piglet/fawn/kit at scale 0.45, cap 9 tame); dogs chase and bite the wild wolf nearest the home fire (within 12 m, 1 dmg / 1.2 s, bark flash).
- **Slaughter**: prompt at 1.8 m (priority 2.8) — first E arms a 4 s confirm ("Press E again to slaughter …"), second E kills: boar 6 raw + 1 hide, deer 4 + 1 hide, wolf 3 + 1 hide, fox 2 + 1 hide, rabbit 2 raw.
- **Save/load/newWorld**: `pets:[{k,x,z,y,g,n}]` saved; `restorePets` reuses a wild animal of the kind or spawns one; `resetPets()` on newWorld; `reviveAnimal` clears tame state and re-homes. New goal at index 4 "Tame a wild animal — stand close and offer it berries (E)" with a one-slot shift for old 8-entry `d.goals`. Hooks `pets()`, `offer()`, `slaughterPet()`.
- Verified headless: deer offered 3× → tame ("Bramble", trust 1/2/3), prompt text and no-prompt-without-berries cases; a tamed boar and deer survive 100 s of world sim and walk to the home fire (deer 7–21 m, boar 6–11 m); 2 tamed boars → piglet "Snout" at scale 0.45, grown to 1.0 in 170 s (a second piglet born meanwhile); pig → +1 truffle in the store; tamed wolf → dog "Wags" barks and bites a wild wolf (hp 6→4 in 3 s); slaughter prompt → armed → second E → +3 raw +1 hide, pet removed; tame boar ignored by spear (hp 9→9, "empty air"); tamed rabbit walks up to the player (no flee, min distance 0); save → load restores "wolf:Wolfy"; newWorld → 0 pets; errs [].

### Fourteen more germ kinds (twenty in all)
- `GKEXTRA` table + `GKNEW` + `GKFEV`: rot, river, foot, smoke, spore, fly, tick, tooth, crowd, night, hide, leech, chaff, slime. Each row `{th,fev,dec,hint,on,tick,rest?}`; `gkStageOn`/`gkTickT` latches; one generic loop in `updateVitals` flashes `on` at `th`, then `tick` on a 12–24 s timer costing rest (off below `th*0.6`); `gkDec(k)` gives per-kind clear rate; `startGermFever`/`fevName`/`fevThresh` understand the 8 new fevers (rot, river, foot, spore, tick, camp, vapor, hide).
- Sources: rot (spoiled food belly 18 + rot 14; toadstool belly 14 + rot 14), river (wading +0.35/s, `drinkRiver` +3), foot (wading +0.3/s, soaked feet +0.2/s; walk ×0.88 while the stage is on), smoke (within 2.0 m of a lit fire +0.4/s), spore (`pickupNode` mushroom +7), fly (near compost/dung 2.6 m or soiled pants +0.35/s), tick (near a bush, 3%/s → +4), tooth (berries +2, fruit +3, leafy greens scrub 3), crowd (night, band within 2.6 m +0.15/s each, max 3), night (night away from fire +0.25/s), hide (`loadRack` +6, `cookAtFire` +3), leech (wading 2%/s → +12, drains HP 0.04/s to a floor of 1, `pullLeech()` from an E prompt), chaff (`harvestPlot` +8), slime (speared fish +5).
- `subGK(kind,n)` for targeted cleaning: herbs now take exactly 12 wound + 6 skin, salve 25 + 25 (before, negative `addWound/addSkin` went through `gkDrain` and split across every kind); `addGerms(-N)` (cooked/dried food) still drains all kinds weighted.
- HUD: bar gradient over all 20 kinds; legend capped to the 5 heaviest + "+N more" (3 lines instead of 7 with everything lit); title lists all 20. Alerts: generated `ALERTS.push` rows for each new kind (flag-based, amber, `hint` text). `gkSave()` writes all kinds (save + `systems()`); `gkZero()` builds all 20; `setGermKinds(b,c,w,sk,ma,wo,extra)` accepts `{kind:value}`.
- Guide germs bullet rewritten: "Twenty kinds of germs, each with its own source: …" and still fits (card 680 px, scrollH == clientH at 1236×730).
- Verified headless: 20 kinds/20 gk keys; wading 40 s → river 10.2, foot 9.2, a leech latched with 3 tick flashes; camp 15 s → smoke 4.4, fly 4.1; near a bush 120 s → tick 6.9; night away from fire → night 1.2, at camp → crowd 4.8; berries +2 / apple +3 / lettuce −3 tooth; spoiled → belly 18 rot 14; mushroom pick → spore 7; loadRack → hide 6, cook → +3; 30 strikes in the river → slime 5; leech 12 → prompt "Pull the leech off your leg", alert LEECHES, pull clears; rot 16 → stage flash + 2 tick flashes, rest −10.6 over 40 s; fevers rot/foot/night → kind + "rot fever"/"foot fever"/"vapor fever" and thresholds 40/44/44; foot stage → speed ratio 0.87; 14 alerts at once, crit 0, vig off; save/load/newWorld across rot/river/leech/slime; errs [].

### Three more kinds of germs: skin, marsh and worms (six in all)
- `gk` grows to `{belly, chest, wound, skin, marsh, worm}` with `GKINDS`, `GCOL`/`GCOLT` (bar + legend colours), `GKLBL`, `GKDECAY` (belly/chest/wound/marsh 1, skin 1.25, worm 0.12), `gkZero()`, `addSkin/addMarsh/addWorm`; `gkDrain(n)` is now a weighted proportional drain (3 passes so capped kinds spill over).
- **skin** (`GKSK={itch:18,itchOff:12,fever:40}`): source in `updateVitals` — soiled pants +0.5/s, a wet patch +0.18/s, mouldy pants (`pantsMold`/`peeMold` ≥0.5) +0.3/s; rain (`wet>=60`) drains skin 1.5×; `skinItchOn` holds until `itchOff`; scratch flash every 12–24 s costs 4 rest; salve cleans 25 skin, herb 6.
- **marsh** (`GKM={bite:12,biteOff:7,fever:40}`): `updateBugs` mosquito bites now add 3 marsh germs instead of 1 wound germ; `marshChillOn` (holds to `biteOff`) drains warmth 0.35/s and 4 rest every 16–30 s.
- **worms** (`GKWO={eat:15,pass:30}`): raw meat → belly 16 + worm 6, raw fish → belly 8 + worm 8 (same totals); hunger ×1.25 while `gk.worm>=15`; a worm passes every 45–85 s from 30; decays at 0.12 weight.
- **Fever names**: `fevName()` adds skin fever / marsh fever; `startGermFever` has their own flash + chronicle lines; fever start chain adds skin (40) and marsh (40).
- **HUD/alerts/inventory**: stacked gradient, legend, title and inventory loop over all six; alerts `SKIN GERMS` (flag-based), `MARSH GERMS` (flag-based), `WORMS`; `vr-germs.low` includes the three new thresholds. Save `ail.gk` six keys (old saves default new kinds to 0); `setGermKinds(b,c,w,sk,ma,wo)`; `germs()`/`systems().ail.gk` six keys.
- Guide germs bullet now lists all six ("Six kinds of germs…") and still fits: card 680 px, scrollH == clientH at 1236×730.
- Verified headless: soiled pants → skin +0.5/s net, rash flash + scratch flashes, skincNow ~34 after a pants accident; addMarsh(14) → chills on, 2 chill flashes in 30 s, holds to 7; raw fish → worm 8 + belly 8, raw meat → worm 14 belly 24; hunger drain ratio 1.25; worm pass counted 1 in 100 s; marsh 41 → `MARSH FEVER 140s`, skin 41 → `SKIN FEVER 140s` (both amber); drain 30 → 25 splits belly 10→5.97 and worm 20→19.03; save/load/newWorld round-trip; old chest/wound/belly regressions (cough at 18, angry wound holds HP, wet stools) still pass; errs [].

### Three kinds of germs — belly, chest and wound — and trading knowledge with the tribes
- **Germ kinds**: `V.germs` is still the meter, now the sum of `gk={belly,chest,wound}` (helpers `gkSum/gkSync/gkDrain/addGK/addGerms/addChest/addWound`, `GKC={cough:15,fever:44}`, `GKW={angry:20,fever:44}`). Every germ source was retagged: raw meat/fish, spoiled food, toadstools, river water, waterskin sips, dirty hands, poop accidents = belly (as before); a band member's cough spray (`coughSpray`) now gives the **player** chest germs; soaked and cold in the rain (`wet>55 && V.warmth<60`) adds chest germs at 0.5/s; wolf bites (+18), boar gorings (+14), bug stings (+3) and mosquito bites (+1) add **wound** germs.
- **New stages**: chest ≥15 → you cough (`playerCough`, strength from `gk.chest`, spraying band mates), ≥44 → lung fever; wound ≥20 → the wound turns red and hot and HP regen stops, ≥44 → wound fever. One shared fever timer: `startGermFever(kind)` sets `germFeverKind`; `fevName()/fevThresh()` give germ/lung/wound fever text and the re-flare threshold (belly 55, chest/wound 39). Herbs clean 12 wound germs, a healing salve 25. A fire drains chest germs 1.5×.
- **HUD**: `#b-germs` is a stacked gradient (violet belly, blue chest, red wound), a 9 px legend `#gkleg` under the Germs row lists the nonzero kinds, `#vr-germs` title shows all three %, inventory lists the kinds and `germ load: belly N% · chest N% · wound N%`; alerts `BELLY GERMS`, `ROUGH GUT`, `CHEST GERMS`, `WOUND GERMS`, fever row kind-aware — all amber (crit false, no vignette).
- **Save**: `ail.gk`, `ail.gfk`; old saves put `vitals.germs` into belly. Hooks `setGermKinds(b,c,w)`, `germs()` (setGerms is belly-only), `systems().ail.gk/gfk`.
- Verified headless: chest 18 → cough ~15 s, 6 band mates +4..+7; rain at night +0.5/s; wound 18 → 32, angry wound + HP held; herb −12 with flash text; `setGermKinds(0,0,45)` → wound fever row, `crit false`, vig off; drain 90 → 60 keeps 4:3:2; save/load/newWorld; errs [].
- **Trading knowledge**: `FUN_LORE` (17 notable fungi), `talesHeard`, `knowInfo(id)` (bp/tale/fun with title, desc, ask and pay), `knowMine(id)`, `myKnowledge()`, `seedKnow(t)` (tribe gets 1–2 unknown blueprints + 0–1 fungus + 1–2 unheard tales), `learnKnow(t,id,quiet)`, `teachKnow(t,id,quiet)`. The trade card shows "What they can tell you" under their basket (ask ×1.3: craft 19, tale 7, fungus 6) and "What you can tell them" under your pack (craft 8, tale 3, fungus 2, up to 4 rows + "and N more"); knowledge keys `k:<id>` ride `tradeGive`/`tradeTake` with guards; `tradeWorthG(k)` for the give side. Dealt like goods — blueprint → `blueprints[id]`, tale → `talesHeard[i]`, fungus → `noteFungus(kind)`. `t.know` saved per tribe, `tales` in the save; `tellStory()` marks a tale heard. Hooks `knowledge()`, `knowInfo(id)`; founding flash says how many things they know; old saves get `seedKnow` on load.
- Verified headless: buy `bp:herbalism` 19 wood → blueprints; buy tale + `fun:deathcap` 12 wood → `talesHeard ['3']`, `fungiFound.deathcap`, field guide 1, chronicle; sell `bp:knapping` 8 → 1 wood, `t.know` grew; guards hold; save/load/newWorld.
- Guide (`#guide`) germs bullet now names the three kinds and a new bullet explains founding tribes and trading goods and lore.

### A fever no longer paints the screen red
- The germ-fever alert row was `crit` whenever germs ≥ 60%, so a fever put a red banner pulsing at 0.62 s at the top of the screen; `germFever>0` also lit the red edge vignette (`#vig.on`) and `vr-germs` flashed `crit` (`vcrt`) for the whole 140 s. All three are gone for fever: `ALERTS` germ-fever entry is `crit:()=>false` (amber row, 1.15 s pulse), `updateAlerts()`'s `vig` condition drops `germFever>0` (still fires for hp<36, hunger/thirst<10, warmth<12, rest<8, greens<8, poison, nausea), and `vr-germs` is `crit` only while `nauseaT>0` (the rough-gut heave).
- Verified headless: germs 70 + germFever 60 → alert row `alertrow` (1.15 s), `vig` off, `#vr-germs` class `vrow thin low`; real onset at germs 65 → germFever 140, same calm state; LOW FOOD 5% / HEALTH 10% still `alertrow crit` with `vig` on; plain `ailments.fever` unchanged (plain row, no vig); rough gut + `nauseaT` still crit + vig; errs [].

### Trading with the other tribes, and stories told by the fire
- **Trade with a tribe**: founding a tribe seeds its basket (`stockTribe`: 4–8 goods + raw meat/fish/cooked food), and `updateTribeStock` (every 12–22 s, cap 30 items / 9 per kind) adds what its members produce — hunters meat, fish, hide; berry gatherers berries; node gatherers wood, stone, fiber, bamboo, millet, seeds; firekeepers cooked food and dried fish. Old saves get seeded on the first tick.
- **Where to trade**: the prompt at a tribe's fire is *Trade with the NAME — N settlers* (priority 4.5) and a tribe's own store reads *Trade at the NAME basket*; both open the new `#trade` barter card. The band's own camp store is unchanged.
- **The barter card**: your pack (Offer / −) beside their basket (Take / −), every line showing its worth; `tradeVal(k)` = `TRADE_VAL` for materials/special fungi else `round(FOOD_VAL[k]/6)`; they ask `ceil(worth*1.3)`. The deal line turns green ("They accept: you give 11 worth, you get 8 worth. (their margin +3)") and **Trade** swaps both sides at once, with a 🤝 flash + chronicle. Esc/E/T closes; `tradeOpen` is part of `uiBlocking()`; keydown swallows keys while open; newWorld/loadGame close it.
- Verified headless: prompt label at the tribe fire, panel opens (take/give rows), `tradeSums` 11 vs need 11 → button enabled, after Trade `pack.wood 2→1` and `their wood 1→2`; store 13→24 items over 200 s; save/load keeps the stores; newWorld clears tribes and closes the trade.
- **Stories by the fire**: 20 `TALES` (the ten suns, Nuwa, the river's gift, the weaver and the herdsman, Shennong, the dragon in the river of stars, the first grain, the first pot, the great flood, the silk thread, the jade disc, the hare in the moon, the bear mother, the buried seed, the dog who brought grain, the thunder drum, the coal in the pot, the star that fell, the crane's promise, the ancestor's fire). At night `updateStories` → `tellStory()`: a sitting non-child band member within 7.5 m of the home fire tells a tale (never the same twice running) for 13 s, every 9–17 s if you sit with them (28–54 s otherwise). The new `#storybar` card (bottom-centre, above the prompt, no overlap: bar 464→582, prompt 602→642 at 1236×730) shows teller, title and text while you are within 12 m; walking past 13 m hides it; the chronicle always records it. `updateAmbient` adds a quiet band-passed voice murmur under the crackle (M mutes). Home fire prompt at night: *Sit by the fire and listen to the stories*.
- Verified headless: night + sitting → story auto-told (`told:5` in 450 s, bar visible 140 ticks), forced `tellStory` returns who/title/heard, `__ancient.story()` `{t,next,last,tales:20}`, no errors; VLM reads the story card ("CAO · GATHERER — TELLS AN OLD TALE / The Weaver and the Herdsman…") and the barter panel.

## 2026-12-30

### First-morning guide — the basics on your first entry
- A new `#guide` modal card ("Your first morning · THE BASICS") opens the first time you enter the valley: the keys (WASD + Shift, drag to look, E, F, C, I, R, T, V, B, X, Y, G, P), what the nine bars in the left column mean, how germs come from raw food / river water / spoiled food and how cooking and drying keep them down, keeping the fire alive, the band of six and the camp store, and that dying always wakes you again in China with your band.
- Opened from `begin()` and `loadGame()` when `localStorage['ancient-guide-seen']` is not set (so a fresh player and an existing save the first time they load this version both get it once). `openGuide()` refuses while `!started || dead` and closes the pause card if it was open; `closeGuide()` hides it and writes the flag. `guideOpen` joins `uiBlocking()` so movement stops while reading, and the keydown handler swallows keys (Enter / Space / E / Esc closes) before they reach the game.
- Reopen it any time from the pause screen — new **How to play · the basics** button — or `__ancient.guide()`; also `__ancient.closeGuide()`, `__ancient.guideSeen()`.
- Card styling: `.card.guidecard` 600 px max, `kbd` key caps (first kbd style in the game), a 2-column `.gkeys` grid and `.gtips` bullets. Fits the user's 1236×730 window without scrolling (card 62→668, button bottom 630, scrollHeight 603 = clientHeight 603); at 1600×900 605 px tall; on a 390×844 phone the card scrolls (909 vs 791) with the key grid still readable.
- Verified headless: fresh begin → guide flex, `uiBlocking()` true; Enter closes and sets the flag; reload → Continue → guide stays hidden; flag cleared + reload → Continue → guide shows again (legacy save path); Esc closes; P → "How to play" → pause closes and guide opens; close → paused false; `errs:[]`. VLM reads the heading, all key rows, bullets, the button and the note.

## 2026-12-30

### Germ meter clipped on rows with a bond — fixed
- The band-list germ meter followed the role text inside a single `white-space:nowrap; overflow:hidden` line, so on rows with "bond N" the long role ("Firekeeper bond 1" = 117 px) pushed the 46 px bar and its % past the row's right edge (205 px) and the overflow clipped it — measured in the live window: 5 of 12 rows cut the number, 1 row (Rong, Firekeeper bond 1) lost the bar entirely. That is the "meter doesn't appear".
- New row layout: `.brow` is a flex line (`display:flex; align-items:center; gap:3px`), `.bact{flex:1 1 0; min-width:0; text-overflow:ellipsis}` so the activity text is the only thing that truncates, and the germ meter is pinned at the right-hand end (`flex:none`). The percentage is now drawn **inside** the bar (`<span class="gb"><i width:N%></i><em>N%</em></span>`, 40×11 px, 8.5 px bold text with a dark text-shadow; `.gb.z` dims the 0% reading) so the number and bar are one 40 px block that always fits. Bond is written compactly as `♥N` (full "bond N" in the row title) to leave room for the activity text.
- Verified headless with worst-case names/roles (Rong Firekeeper ♥3, Ming Firekeeper ♥2, Qing Gatherer ♥3, Hui Hunter ♥2): every bar sits inside its row (right edge = row right edge), readings 7% / 96% / 0% / 57% / 12% / 0% all visible; VLM on the cropped panel reads all six rows with their meters; activity text 43–86 px wide. `node --check` + eslint clean; notes/README/CHANGELOG updated.

## 2026-12-30

### Germ meters you can actually see
- The band-list germ meter was a 40×6 px empty slot at 0% and easy to miss. It is now 46×8 px with a brighter outlined track, a lighter violet fill, and the reading written beside it as a bold percentage (`<b class="gbn">57%</b>`, dim `0%` when clear; `.gb.lo` orange ring ≥35%, `.gb.fv` red ring during a germ fever).
- The left column (`#leftcol`) now caps at `calc(100vh - 24px)` and scrolls (`overflow-y:auto`, thin scrollbar) — on a short window (e.g. 1236×730) the band list used to fall off the bottom edge; now it can be scrolled into view.
- Verified headless: HUD rows render "He Gatherer [bar] 0% / Cao 12% / Yan 57% (lo) / Shi 96% (lo fv)"; VLM on the cropped panel reads all six rows and percentages; errs [].

## 2026-12-30

### Germs for everyone — and coughs that spread them
- **Every band member has germs of their own**: `newNeeds()` gains `germs:0`; `tickMemberNeeds` clears them at the player's rate (100/520 per s well fed, watered and rested, else 100/1400) and doubles the bowel fill at `GERM.wet` (35) with a 3.5 s hold; `memberAccident('bowel')` adds +10 germs; river drinking in `memberNeedErrand` adds +4; at ≥62 bowel with wet stools they step away early (normal threshold 86). `memberEat` gives the plate's germs — raw +22, fish +14, spoiled +30, toadstool +26 (80%), deathcap/flyagaric +12, cooked −6, dried/driedFish −8. **Germ fever**: at `GERM.fever` (60) `m.germFever=140`; it cannot be cured (the herb errand only treats `n.poison`/`n.fever`), drains rest 0.24/s, blocks health regen, sends them to shiver by the fire (errand 4b) and inverts the flare rule exactly like the player's (below 55 it breaks, else `germFever=50`). `collapseMember` gains the `germfever` cause/text. `memberNeedFlags` adds `🦠 germs N%` / `🌡️ germ fever`.
- **Coughing spreads germs**: new `GERM.cough=24`, `GERM.reach=3.8` m, `GERM.immune=420` s. `coughPuff` (8 pale `COUGH_GEO` parts, low gravity — they hang) and `coughSpray(x,z,src,base)` add `round(base·(1−d/reach)+2)` germs to every band member in reach (and to the player, `+2`, when a member coughs nearby), skipped for anyone still immune (`m.germImmune`/`germImmune`, granted for 420 s when a germ fever starts and decayed each tick). Severity `coughStrength(g)=4+(g−24)·0.12`. Cadence: player `coughT` 15–25 s in `updateVitals` (`playerCough`), members `m.coughT` 16–30 s at the end of `tickMemberNeeds` (`memberCough`). Flashes: "🤧 You cough — the germs spray out, and N people close by breathe them in", "🤧 Cao coughs right beside you — you breathe in the germs (+N germs)", a rate-limited "🤧 X coughs — N close by are in the spray". Puffs reuse the `puffs` list (`p.g` optional gravity, defaults 0.9).
- **Meters**: the band list rows in `updateHUD()` gain a 40 px germ bar per member (`<span class="gb"><i style="width:N%"></i></span>`, title `Germs N%`, CSS `.brow .gb`, `.lo` orange ring at ≥35, `.fv` red ring during germ fever) — everyone's germs are visible at a glance; the player's own `#vr-germs` bar is unchanged.
- Persistence: `band[].n.germs`, `band[].gf` (germFever) and `band[].gi` (germImmune) saved; `ail.imm` (player germImmune) saved/restored; reset by `newWorld`, `respawn`, `memberRecover`, `resetAilments`. `state()` adds `germImmune`; `band()` adds `need.germs`, `germFever`, `germImmune`; hooks `setBandGerms(i,n)`, `coughBand(i)`, `cough()`.
- Verified headless: HUD 6/6 rows with meters (57% → `.gb lo`, `title="Germs 57%"`, flag `🦠 germs 57%`); player cough from 0.5 m → band +8/+4/+4 for the three inside 3.8 m, 0 beyond; sick member coughing 0.6 m from the player → +11 germs, 2 neighbours +5; immune member at 2.6 m got 0 while a non-immune one got +6; germ fever 140 → burns out in 140 ticks with germs 10 (flash "germ fever has broken"), flares at 50 when germs ≥55; wet-stool bowel rate ×2.00; `memberEat` raw 22 / cooked −6 / spoiled 30; save→load restores germs 44, gf 77, gi 222, player imm 111; newWorld zeroes germs/fever/immunity for all; 240 s outbreak from one 72% cougher spreads to neighbours (0 → 29) and the player (0 → 26); a 1,600-step soak stays error-free with the outbreak cycling through germ fevers, immunity and recovery (no one stuck at 100%). `node --check` + eslint clean.
- notes.html: band card bullet ("They catch germs too, and coughs spread them") + germs bullet rewritten (no longer "yours alone"; cough spread and immunity); README section "Everyone gets germs — coughs spread them"; CHANGELOG (this block).

## 2026-12-30

### Rough gut, nausea, toadstools and clean cooking
- **Rough gut** (germs ≥ `GERM.gut` = 48, below the fever): `germGutOn` entry flash/chronicle, `germHeaveT` 5–10 s on entry then 18–34 s; each heave sets `nauseaT` 7–12 s and flashes "A wave of nausea…". Alert `ROUGH GUT N% — nausea comes in waves` and (while `nauseaT>0`) `NAUSEA — your gut heaves; the screen sways until it passes`; the GERMS alert now only shows between 35 and 48%. Inventory Ailments adds `rough gut` / `nausea (Ns)`.
- **Nausea screen sway** in `updateCamera()`: after `lookAt`, while `nauseaT>0`, camera position jitters on three sine frequencies scaled by `camDist*0.035*k` and the camera rolls ±0.16 rad (≈9°) + pitches ±0.05 rad — the "after you spin" vertigo; measured roll range 0.317 rad against a 0.0000 baseline, camera x range 0.78 m, back to zero when it ends. `vig` vignette also on while nauseous, `#vr-germs` crit while nauseous.
- **Toadstools**: `eat()` `pack.toadstool` branch — 80% chance (`badGut`) of `addGerms(26)` + `nauseaT` 14–22 s on top of the 50% food-poisoning roll; both flashes mention the rough gut.
- **Cooking/drying cleans**: `cooked` branch in `eat()` gives `addGerms(-6)` ("cooked through, clean and safe"), `dried` and `driedFish` give `addGerms(-8)`; `cookAtFire()` flash now says the heat kills the germs. (Tested: 30 → 24 / 22 / 22.)
- Persistence: `ail.nausea` saved/restored; `respawn()` clears `nauseaT`/`germGutOn`; `resetAilments()` clears both + `germHeaveT`; state/systems expose `nausea`; hook `setNausea(s)`.
- Verified headless: toadstool 400-trial stats 79% germs / 79% nausea / 51% poison; rough gut triggers on 58 → flash at 15 ticks (7.5 s), nauseaT 12, both alerts present; save→newWorld→load nausea 17; die→respawn 0; camera roll 9.2° max; errs [].
- notes.html: Skills paragraph (how to read the Hunting level under I) + Germs bullet extended (rough gut, nausea, toadstools, clean cooking).

### Germs: wet stools and a fever that cannot be cured
- New vital **`V.germs`** (0–100), HUD row `#vr-germs` / `#b-germs` (violet bar under Bowel; `.low` from 35%, `.crit` during the fever), `GERM={wet:35,fever:60}`, `addGerms(n)`, `germFever` (seconds), `germWetOn`, `germDozeT`.
- **Sources**: `eat()` — raw meat +22, raw fish +14, and +9 for any food eaten while `pantsSoil>0||pantsWet>0` (dirty hands); spoiled food +30; `drinkRiver()` +4; waterskin sip (`drink()`) +2; `accident('bowel')` +10. **Recovery** in `updateVitals`: −100/520 per s when `V.hunger>45 && V.thirst>35 && V.rest>25`, else −100/1400 per s.
- **Wet stools** (germs ≥ 35): bowel fills ×2 (`dt*100/240*2`), the hold countdown starts at 66 instead of 100 with only 3.5 s (`holdBowel=3.5`) instead of 8 and its own flash, `poop()` accepts `V.bowel≥8` instead of 18, prints "wet stools", `addGerms(-6)`; wet accidents soil for 360 s instead of 300 with their own message. Entering/leaving 35% flashes + chronicles.
- **Rough immune fever** (germs ≥ 60): `germFever=140` s, flash "it must burn itself out", chronicle. It **cannot be cured** — `cureAilments()` (herb, salve), `sleepHut()` and the fever-cooling mushrooms only clear `ailments.fever` / `ailments.poison`; the herb and salve flashes now append "but the germ fever holds on" / "the germ fever holds on", and `sleepHut()` says "The germ fever still burns — sleep does not cure it." While it burns: rest −0.24/s extra, thirst −0.10/s, no sprint (`canRun` and `runningAny` gate on `germFever<=0`, speed ×0.78), doze flash every 16–30 s, `vig` vignette on, no health regen; at 0 it breaks only if germs < 55, else re-flares for 50 s ("eases a little, then flares again").
- **HUD**: alerts `GERMS N% — wet stools…` and `GERM FEVER Ns — it cannot be cured; it must burn itself out`; inventory Ailments list adds `germ fever (… cannot be cured)` and `wet stools (germs N%)` and its hint line; `resetAilments()` clears `germFever/germWetOn/germDozeT`; `newWorld()` zeroes `V.germs`, `respawn()` zeroes germs + germ fever; `saveGame` stores `vitals.germs` and `ail.germFever`, `loadGame` restores them; hooks `setGerms`, `setGermFever`, state/systems expose germs + germFever.
- Verified headless: sources exactly 22/14/30/4/2/9; 10 s bowel fill 4.17 → 8.33 (×2.00); wet hold starts at 3.5 s then accident (pants soil 360, −6 hp, flash); poop at bowel 12 allowed with wet stools (−6 germs) and refused clean; fever flash + `germFever=140`, rest drain 0.12 → 0.36/s, alert `GERM FEVER 130s`, vig on, row class `low crit`; herb clears poison/fever but germFever stays and says so; night sleep breaks `ailments.fever` not germFever; break message after germs dropped (259 ticks), re-flare at low timer with germs ≥ 55; save→newWorld→load returns germs 70 / germFever 140; die→respawn zeroes both; 600-tick soak errs [], day 3, alive, hp 80. `node --check` + eslint clean; notes.html "Your body" card Germs bullet, README section, CHANGELOG.
- Known design note: germs are player-only (band members have no germ load).

### More realistic stinkhorn, banana and white rot models
- **Stinkhorn and bamboo fungus** (`stinkGeo`, shared by `MUSH.stinkhorn` / `MUSH.bamboofungus`): rebuilt from primitives after the real *Phallus impudicus* / *Phallus indusiatus*. Each fruiting body now rises from a white egg-like volva sac with a torn collar (`TorusGeometry` rim) and two unopened "eggs" at the foot; the stalk is a waisted lathe profile (flared foot, slender middle, widening under the cap) instead of a plain cone; the cap is a pointed bell lathe whose lower reach is displaced with a two-frequency ridge/valley pattern (pitted gleba, olive `pal.cap`) and a separate pale smooth tip lathe over the top; the veil (indusium) is a lathe skirt attached under the cap rim whose vertices are radially ruffled and scallop-edged by `sin(θ*k)` — short and ragged on the stinkhorn (`skirt=1`), a long lacy net nearly to the ground on the bamboo fungus (`skirt=2`, longer, wider, deeper ruffle). Palettes: `STINK_PAL.skirt` a touch warmer than the stalk so the veil reads; `BAMBOO_PAL` skirt brightened, stem dimmed.
- **Banana plant** (`fruitGeo` `shape==='banana'` + new `bananaLeafGeo`/`segGeo` helpers, `BAN_OX`/`BAN_OZ`): the old cylinder + 12 boxes is replaced by a pseudostem lathe with overlapping-sheath ridges (flared foot, slender waist) and a darker outer sheath ring; the crown is 8 real leaves — custom `BufferGeometry` ribbons with a curling spine (`θ(t)=elev+droop·t^2.1`), a fold along the midrib, a width profile that is thin at the petiole, widest ~55% along, tapering to a point, plus per-row random notches on either side for torn edges, and a separate slim pale midrib ribbon raised over the blade; outer leaves leave the crown low and arch down, inner leaves stand steeper; a rolled "cigar leaf" lathe stands at the heart of the crown. From the crown a three-segment peduncle (tapered cylinders aligned with `Quaternion.setFromUnitVectors`) droops to where the bunch hangs and the big maroon bud hangs tip-down from its end (lathe teardrop + three bract rings). `fruitSpots` now puts the six bananas in two rings of three around that stalk (`TH-0.34` / `TH-0.61`) and `banana.fruitR` is 0.11 with `squash` 2.2 so the fingers read as upright bananas.
- **White rot** (`rotFungusGeo` mode `'white'`): the log is slightly longer (1.05) and thicker; on top a pale mycelial crust is built from three open partial-cylinder shells (`CylinderGeometry(..., true, thetaStart, thetaLength)` wrapping the crown of the log) whose radius and x-extent are rippled by `sin()` so the margins are lobed and irregular; ten fan brackets (`fan()`: nested wavy-margin half-spheres in four concentric colour rings — cream, white, cream, tan `pal.band`) sit in three clusters along the top and on both flanks (two facing −Z added), tilted up off the bark; six mycelial cords lie across the crust and eight white nodules dot it; both cut ends get a white ring (`TorusGeometry`). Other modes (`brown`, `fuzzy`, `slime`) unchanged apart from the log size.
- **Verified headless** (isolated preview scene in the private harness: hidden world with boolean `visible` flags — note `!(c===m||c.isLight)` evaluates to `undefined` and three only skips `visible === false`): bounding boxes stinkhorn/wrot/banana all finite (banana y 0→3.92, no NaN vertices); isolated screenshots read back by the local VLM — banana plant identified as *Musa* with "7-8 large arching paddle leaves, pale midrib, torn edges" and the hanging bunch of yellow fruit + maroon bud; stinkhorn read as domed olive caps with pale tips over a flared white skirt; white rot side view "white shelf/fan-shaped growths sticking out of the log, consistent with bracket fungi". Game: boot errs [], 800-step soak (2 game-days) errs [], 809 trees incl. banana with fruit, all node sets still build; `node --check` and eslint clean.
- notes.html: stinkhorn/white-rot bullet in the fungus card, banana bullet in the fruit-trees card; README/CHANGELOG updated; standalone rebuilt.

## 2026-12-30

### A short, reliable link
- The public address `https://brandonzjg-ctrl.github.io/ancient-life-sandbox/` is now reachable through two short links made with the shorteners' own APIs: **https://tinyurl.com/ancientlifegame** (primary — tinyurl links never expire) and **https://is.gd/ancientlife** (shorter).
- The title screen footer now reads "Play online or share: tinyurl.com/ancientlifegame" (opens in a new tab), and `notes.html` lists both short links beside the full address — so there is no need to copy the `127.0.0.1:57701/index.html?v=…` address-bar link, which only ever works on this computer.
- `link-qr.png` (repo root and Desktop) is a QR code for the short link; the Desktop also has `Ancient Life (short link).url`.
- Verified: `curl -I` on both short links → 301 to `https://brandonzjg-ctrl.github.io/ancient-life-sandbox/`; following → 200 with the full game (447,026 bytes with this change); title screen DOM contains the link; `errs()` [].

## 2026-12-30

### The band lives by your rules · camp tool rack · tools wear out
- **Every band member has your needs now.** `addBandMember()` gives each member `m.n` = hunger, thirst, warmth, rest, greens, bladder, bowel, poison, fever (+ `m.wet`), and `tickMemberNeeds()` drains them with the player's own rates and modifiers: hunger 100/430·fx.hunger, thirst 100/340·fx.thirst, bladder 100/150, bowel 100/240, greens 100/1500, rest −0.16 walking / +1.1 sitting (+2.2 at a fire), warmth +7/9 by a fire, night loss 1.35·(1+0.22·wind)·(wet>40?1.35)·fx.cold, rain soaking +10/s vs fire drying −22/s. Health (24-point member scale, ×0.24 of the player's) drains 1.0/1.2/1.4 per s at 0 hunger/thirst/warmth, 0.3/s while poisoned, and regenerates 0.55/s when fed, watered, warm, rested and well — the player's exact rules, proportionally.
- **Needs drive behaviour** (`memberNeedErrand()`): members walk to the camp store and take what they need — best food by hunger/greens/freshness (`memberPickStoreFood`/`memberEat` reuse `EAT_ORDER`/`FOOD_VAL`, `GREENS`, `MUSH_EAT`, `MUSH_POISON`, `FRUIT_EAT`, `BUG_EAT` and the raw/fish/spoiled poison risks; stale store food adds risk), an herb for sickness, or water at the river bank (`campWaterSpot()`); sit by the nearest burning fire when cold or worn out; step away from the fire at 86% bladder/bowel (leaving `spawnReliefMark` puddles/piles behind), with an 8-second hold count and an accident past 100% (−1.5 hp, wet pants); and when their health reaches 0 they **collapse** (`collapseMember()`) and are carried back to the fire — revive at hp 24 with needs partly recovered. The toilet/illness/accident rules are covered.
- **The band list flags needs**: ⚠ hungry · ⚠ thirsty · ⚠ cold · ⚠ tired · ⚠ malnourished · 🤢 sick · 🤒 fever · 🚽 needs a moment (`memberNeedFlags()`), and `__ancient.band()` now returns `need` and `tool`; `__ancient.systems()/stats()` return tool durability.
- **Tools wear out** (`tools.dur` 0..100 per tool, `wearTool()`): axe 2.2 per chop (flint 1.5), spear 3 per thrust or fish jab (flint 2.2), torch 0.5/s at night (about two nights). At 0 a flint tool drops to its stone tier (`tools.axe=2→1`, spear likewise) with a message; a stone tool breaks and is gone; a torch burns out. Recipes reset the new tool to 100. Shown as % in the HUD tools line, the inventory ("stone axe (72% condition)"), and the store rows ("· 72% condition").
- **Camp tool rack**: `store.axe/spear/torch` are now store items (`ITEM_NAME`/`ITEM_ICON` gained `axe`, `spear`, `torch`); the store panel gained a "Tools for the camp" list with **Give** buttons (a `givetool` handler empties the player's slot into the store) and shelf rows "· the camp tool rack" with **Take** (`taketool`) when the player has none. `villagerCraftFor()` now makes a spare for the rack when you already own the tool (rack capped at 2, materials ≥ need+2 as before) — no more free repairs.
- **Members use tools**: `m.tool = {k, tier, dur}` with a visible mesh on the arm (`makeMemberToolMesh`/`giveMemberTool`), wearing with use (`memberWearTool`: hunter strikes −4, axe chops −3.3; breaks → "X's stone axe broke — back to the camp store for another"). Hunters fetch a spear (rack first, else 2 wood + 1 flint + 1 fiber from the store supplies) and deal 2 damage (+1 at higher tier) with it, 1 bare-handed; node gatherers fetch an axe and chop nearby trees for store wood every third chore (`nearestTree`, `m.gatherN`); the firekeeper burns a rack torch for +24 fuel when there is no wood.
- **Save/load**: the save record now carries `tools.dur`, and each band member's `n`, `tool` and `wet`; older saves load with full-durability tools and fresh needs (verified by stripping the new fields → load). `newWorld()`, `begin()` and `respawn()` reset needs (and `newWorld()` clears tools/dur) so a fresh world starts even.
- Verified headless: boot → 6 members with needs; store's starting wood/stone/flint/fiber → Cao makes a stone axe, Yan a spear; forcing hunger 15 → eats cooked food (5→4, hunger 15→57); greens 8 → berries (+10 greens); thirst 15 → river drink (→55); bladder 90 → walks off, reliefMarks 2, bladder→7; poison 50 + store herbs → "chews an herb from the camp store", herb 2→1, poison→0; axe chop wear 100→95.6 after 2 chops; break → `axe 0`, flash "Your stone axe broke…"; flint axe at 1 → tier 1, dur 100; spear fish jab 100→97; torch burns 100→99.1 in 3 s then "Your torch burns out."; give via the store button → `store.spear 1`, shelf "spear ×1 · the camp tool rack"; hunter takes from the rack → "Yan takes spear from the camp tool rack"; villager spare → torch on the rack; collapse → down 24 → revive hp 24, hunger 45; accident → bladder 0, wet, −1.5 hp; spoiled-food poisoning 0.63 over 40 memberEat calls (rule 0.62), herb cures; chooser: starving→spoiled, normal→cooked, low greens→berries. 4-day fast-forward soak (1,600 × 0.5 s `updateWorld`): 33 member meals, 0 collapses, 0 errors, axe 100→41, spear worn to 36, child grew up and armed with an axe from store supplies; save/load keeps `dur`/needs/tool and rebuilds the mesh; `newWorld()` resets; old-shape saves load; `node --check` and eslint clean (no-undef).

## 2026-12-29

### Food spoils slower — 1 to 4 days
- **Shelf lives are now kept in days** (1 day = `DAY_LEN`, 200 s) instead of seconds: `SHELF` holds days from **1.0** (mosquito, fly, ant, earthworm, the softest berries) to **4.0** (seeds, millet, wheat, rice). Each value is a log-scale remap of the old seconds, so the old order is unchanged — berries 2.0 d, raw meat 1.78 d, fish 1.85 d, cooked 2.33 d, lotus 2.35 d, cherry 1.72 d, strawberry 1.45 d, apple 2.3 d, pear 2.13 d, walnut 3.22 d, almond 3.4 d, chestnut 2.97 d, millet 3.4 d, seeds 4.0 d, glowcap 2.65 d, truffle 2.95 d — roughly 3–10× slower than before.
- `updateSpoilage()` now uses `SHELF[k]*DAY_LEN`, so the modifiers still stack on top: summer ×1.55, autumn ×0.85, winter ×0.45, rain ×0.8, a fire within 6 m ×1.4, and pack rot ×(1+rot×0.9). The camp store uses the same day-based clock (without the fire / pack-rot terms).
- The inventory list now shows each food's shelf life beside its freshness: "berries ×6 · 100% fresh · keeps ~2.0 d".
- Verified headless: `SHELF` 123 keys, min 1, max 4; one simulated day (200 × 1 s ticks, spring, clear, no fire) takes berries 1.00→0.50, raw meat →0.438, strawberry →0.31, cooked →0.571, millet →0.706, seeds →0.75, store berries →0.50; two days spoils the berries, strawberries and raw meat into `spoiled`; 10 s of real time → 0.9774 fresh vs 0.975 expected; winter heat 0.45; save/load keeps freshness; `spoilPack()` still spoils; inventory rows show "keeps ~2.0 d"; `errs()` [].

## 2026-12-29

### Bug fixes: save safety, band tags, New World reset, wanderers, wolf text, food count
- **Enter/Space at the title screen now Continue** an existing save instead of calling `begin()` and deleting it; they take the same path as `E` and the Continue / Enter the valley buttons.
- **Band name tags stay on screen.** `clearOtherTribes()` was stripping every band member's `.tag` element at start, load and New World (its members are `tribes[0].members`); that loop is gone.
- **New World really resets the valley**: player-built fires, huts, stores and farm patches are removed from the scene with their collision obstacles, wanderers are cleared (models + tags), and `nextWanderAt`, `sitting`, the relief timers and `glowT` reset. Home camp structures are marked `home` (saved, and re-identified by position on old saves) so the three home huts and six home plots always stay.
- **Inviting a wanderer removes their old model** from the scene, so no frozen duplicate is left standing where they were.
- **Wolf attacks say wolf**: "🐺 A wolf bites you!" and "was bitten by a wolf" instead of the boar lines; `hurtMember` takes the attacker as an optional cause.
- **Camp-store food goals count fruit once**: `FOOD_KEYS` had 32 fruit keys listed twice, doubling every fruit toward "Put 10 food in the camp store" and "Thrive".

### A movement circle for devices without a keyboard
- **A round touch joystick** now appears at the bottom-left on any touch device (`any-pointer: coarse`, `maxTouchPoints`, or `?touch=1` in the address): a bevelled ring with arrow marks, a golden knob and a **Move** label. Drag the knob to walk — the offset is analog (a nudge is slow, half-way is a walk), push it to the rim to **run** (the `Shift` sprint), let go to stop. It walks relative to the camera and never turns it.
- **Two thumbs**: the drag-look handler now tracks `pointerId`, so you can hold the circle with one finger and drag anywhere on the world with the other to turn the camera. Releasing the circle no longer ends a camera drag or counts as a tap-strike.
- **Touch buttons**: the action bar gained **E Use** (runs the prompt) and **G Field guide**, so catching, interacting and the guide are reachable without a keyboard; the prompt line is still tappable. On narrow screens the action grid switches to two columns — 10 buttons — and Fullscreen / Sound / Pause move under the map instead of running off the left edge.
- **Phone layout fixes**: `body.touch` hides the keyboard hint line and the log, lifts the prompt above the buttons (196 px), and the HUD column and map shrink (`zoom:.8`) on ≤560 px screens; short landscape screens (≤520 px tall) place the circle to the right of the HUD column and keep the prompt clear. Verified with emulated touch at 390×780 and 780×390: no overlaps, circle clear of the panel column, prompt clear of the buttons.
- On a desktop with a keyboard the circle stays hidden (`display:none`) unless you pass `?touch=1`; `__ancient.touch(true/false)` and `__ancient.joy()` are exposed for testing. The notes page (notes.html) gained a "Playing without a keyboard" section.
Controls: W A S D walk · Shift run · drag to look · E interact · F strike · C craft ·
I inventory · R eat · T sip · V pee · B poop · X sit · Y crop · P pause · H fullscreen · Esc close.
Touch: the movement circle bottom-left · drag elsewhere to look · action buttons bottom-right.

## 2026-12-28

### The bug family — 22 bugs, a new field-guide tab, catching and eating
- **22 new bugs** live in the valley: butterfly, moth, honeybee, bumblebee, dragonfly, grasshopper, cricket, cicada, ant, termite, ladybird, beetle, stag beetle, caterpillar, earthworm, snail, praying mantis, stick insect, dung beetle, fly, mosquito, spider — each with its own procedural model (winged, striped, flapping, rolling, etc.).
- They **live by the clock and the weather**: butterflies, bees, dragonflies, grasshoppers, beetles and cicadas by day · moths, crickets and mosquitoes at dusk/night · mosquitoes swarm by the river · earthworms and snails come out in the rain (and vanish when it stops) · dung beetles and flies gather at poop piles and compost heaps · honeybees and caterpillars at bushes · termites on deadwood · stag beetles and stick insects near trees.
- **Behaviour**: butterflies flutter and land, bees and dragonflies dart and hover, grasshoppers and crickets hop (and leap away from you), ants/beetles/caterpillars/snails crawl and wander, caterpillars inch, earthworms writhe, dung beetles roll a ball, cicadas sit and fly off when you approach, mantises and stick insects sway, flies buzz, mosquitoes orbit and bite (−1 health, sometimes a chill; a lit fire within 4.5 m keeps them away).
- **Catch them**: walk close and press E ("Catch the butterfly", "Catch the honeybee (it may sting)") — the prompt shows for any bug within reach. Catching adds it to your pack and records it in the field guide; bees sting (−3 health) 45% of the time when caught, spiders bite (−2) 30%.
- **Eat them**: bugs are pack items like anything else (icons, names, shelf life, greens, spoil, gift/deposit/store lists). Grasshoppers, crickets and cicadas +6–8 hunger (+2 health); beetles/bee +4–6; caterpillars/worms/snails +4–6; butterflies/moths/ladybirds/flies/mosquitoes +1–3. Ladybirds are bitter (−1 health), caterpillar hairs sting 30% (−1), raw snails 15%, flies 20% and spiders 25% give food poisoning.
- **Field guide (G) now has two tabs**: Fungi (58) and Bugs (22), with live counters, the same recorded/??? rows, "New bug family entry" flashes and chronicle lines, and the discovery list saved in the save file (`bugs:[...]`). The notes page (notes.html) gained a "bug family" section.

### Title screen and a separate notes page
- The start overlay is now a proper **title screen**: big ANCIENT LIFE heading, a one-line premise, three buttons
  (▶ Continue — Day N when a save exists, Enter the valley, New World) and a single **Notes & controls →** link.
- All the how-to-play notes moved off the title card to their own page, `notes.html`: the rhythm of the day (every key),
  your band of six, your body (vitals, accidents, mold/mildew on the mess), food & the pack & rot/compost, the fungus family
  (58 species / 16 families), fruit trees & the green valley, and the wide world. Styled like the game, with a
  "← Back to the valley" button top and bottom.
- The pause dialog also links to the notes. The stale "Fullscreen version" button is gone (use H in game).
- The standalone single file (`ancient-life-sandbox.html`) and a copy of `notes.html` sit side by side on the Desktop so
  the notes link works from the file too.

### Every other mushroom — 36 new species (field guide now 58)
- The mushroom family grows from 15 to **51 species** (58 guide entries in 16 families):
  - **Boletaceae**: porcini (+26 hunger, +3 health), bay bolete (+20), slippery jack (+16, +2 health) — fat bun caps with a spongy pore layer instead of gills.
  - **Russulaceae**: russula (+14), saffron milk cap (+16, +2 health).
  - **Tricholomataceae & allies**: matsutake (+30, +4 health — rare, deep woods), blewit (+18, +2), amethyst deceiver (+10), hedgehog mushroom (+20, +2), horn of plenty (+18, dark funnels near the river).
  - **Honey fungi & clusters**: honey fungus (+16), enoki (+14, +2 — a bunch of thin stems), tea-tree mushroom (+18), maitake (+24, +3 — a spreading rosette).
  - **Puffballs, earthstars & earthballs**: earthstar (+4, famine food), earthball (poison — 80% −10 health, looks like a puffball).
  - **Stinkhorns**: stinkhorn (+4 hunger, −3 health — it reeks), bamboo fungus (+16, +3 — a lacy skirt under an olive cap, damp ground by the river).
  - **Coral & cauliflower fungi**: coral fungus (+14, +2 — a bushy pale-yellow branch), cauliflower fungus (+20, +2 — creamy ruffled lobes).
  - **Jelly fungi & cups**: snow ear (+12, +4), witches' butter (+8, +2), orange peel fungus (+6).
  - **Inkcaps**: shaggy mane (+14), common inkcap (+12) — bell caps that spoil fast (shelf life 45 s / 40 s).
  - **Lookalikes & tricksters**: jack-o'-lantern (70% −8 hp, looks like a chanterelle), false morel (85% −16 hp), brown roll-rim (80% −12 hp), sulfur tuft (80% −10 hp), webcap (90% −18 hp + fever), magic mushroom (+6 hunger, night eyes for 90 s).
  - **Wood-decay family** gains **turkey tail** (+6, +8 health — banded fans), **reishi** (+4, +12 health, fever cured — rare, shelf 1200), **dryad's saddle** (+18), **beefsteak fungus** (+16, +3 — red brackets); **Amanitaceae** gains the **panther cap** (85% −16 hp + fever).
- New procedural models for every kind (bolete pores, cone caps, brackets with concentric bands, rosettes, stinkhorn skirts, earthstar rays, coral branches, jelly blobs, cups).
- All new species: own node set with habitat rules (nearTree / open grass / riverbank), respawn, shelf life, greens value, gift & deposit lists, pack chips, field-guide entries (with "New fungus family entry" on first pick), mushroom bloom + spore scatter, and poison handling (safe/poison roll, food poisoning, fever).

### Mold on the wet patch too (pee)
- Wet pants now grow **mildew (rot)** as well: pale yellow-green crusts creep onto the thighs in three stages (~50 s, ~100 s,
  ~150 s of staying wet; rain speeds it up 1.3×). Once full, it drops a rot fungus into your pack every 20 s while the pants
  are still wet — same rot items (white/brown/fuzzy rot, slime mould) with its own flash ("☁️ Mold has grown on your wet pants").
  Drying out clears it (and the flash when the pants dry).
- Urine **puddles** on the ground also grow two pale scum patches once they have sat for 40% of their life (and vanish with the puddle).
- Pee mildew is saved with the pants (`pants:[wet,soil,mold,peeMold]`).

### Mold grows on the mess — pants pile and ground piles
- A pile of poop left in your **pants** starts growing **mold (rot)** if you stay in it: pale grey-green patches appear in three
  stages (after ~40 s, ~75 s, ~110 s; faster if your pants are also wet or it is raining). Once the mold is full, a rot fungus
  drops into your pack every 25 s while the mess is still there — 🕸️ white rot, 🧱 brown rot, ☁️ fuzzy rot or 🟡 slime mould
  (exactly the rot items a compost heap takes) — with a flash and a chronicle line. Clean pants = mold gone (the 5-minute
  scrape-out clears it, as do respawn/new world).
- **Ground poop piles** also grow pale fuzzy mold on their surface once they have sat there for about 40% of their life
  (three pale patches fade in as the pile ages; normal B-key piles and no longer the accidents).
- Mold level is saved with the game (`pants:[wet,soil,mold]`).

### Accidents show on your pants — and a poo accident leaves a pile of poop, not a mound
- Bladder accident: you wet your pants — a dark wet patch appears on both thighs for 4 minutes ("you wet your pants"), nothing is dropped on the ground.
- Bowel accident: a **pile of poop** right in your pants — stacked brown coils at the seat plus brown stains running down both legs,
  lasting 5 minutes ("a pile of poop, right in your pants!"). No mound spawns at your feet any more for either accident.
- The wet patch / pile stay on the character while they last (walk, run, sit — they move with the legs), are saved with the game
  (`pants:[wet,soil]`), and are cleared on respawn or a new world. When they wear off you get a small flash ("your pants have
  dried out" / "you scrape the mess out of your pants — clean again").
- Normal poop (B) now drops a stacked coiled **pile** on the ground too, instead of the old low three-sphere mound.

### Fruit trees, part 2 — 17 more orchard species (32 in all)
- **Trees**: 🥭 **mango** (riverbank, rare), 🍒 **lychee** (riverbank, 8 fruits), 🍐 **fig** (riverbank), 🟣 **plum**, 🍎 **pomegranate**,
  🍊 **persimmon**, 🌰 **jujube** (the Chinese date), 🫒 **olive** (grey-green leaves, 8 olives), 🥜 **almond**.
- **Vines & ground plants** (new bush/pineapple shapes): 🍇 **grape vine** (8 purple clusters), 🍓 **strawberry plant** (8 berries),
  🍈 **honeydew vine** (one pale melon), 🍉 **watermelon vine** (one big green melon), 🍍 **pineapple plant** (spiky rosette,
  one fruit), 🥬 **lettuce plant** (a leafy head, the best greens in the game +20), 🍅 **tomato plant** (6 tomatoes),
  🌰 **hazelnut bush** (6 hazelnuts).
- All 17 pick with E like the rest (e.g. "Pick mangoes (+5)", "Pick watermelons (+1)"), regrow over time, can be chopped,
  and drop real food items: hunger 10–24, with thirst on the watery fruit (watermelon +9, honeydew +8, mango +6, pineapple +6),
  health on nuts (+3), and greens (lettuce 22, tomato & persimmon 8). All spoil on their own timers (strawberry 60 s, lychee 70 s
  … almond 1200 s), gift, store and count toward greens.
- Apricot's icon changed from 🥭 to 🍑 so mango could take the 🥭 emoji.
- Every new species is guaranteed somewhere in the home valley (findFruitSpot fills in any the camp ring and chunk picks miss);
  far chunks now spawn them too. 32 fruit/plant species total.

### Fruit trees — 15 species (apple, pear, orange, lemon, peach, apricot, cherry, kiwi, mulberry, avocado, banana, coconut palm, walnut, chestnut, peanut)
- **An orchard ring around camp** (apple, pear, peach, cherry, apricot, orange) plus wild fruit trees scattered through every
  generated chunk, picked to suit the ground: riverbank species (banana, coconut, mulberry, orange, lemon, avocado) hug
  the river; peach, apricot, apple, pear, cherry, kiwi, walnut, peanut like the open valley; chestnut prefers the hills.
- Each tree has its own model: round fruit canopies (cherry with 8 small fruit, walnut/chestnut broad), **banana** with a
  thick green pseudostem and big drooping paddle leaves and a purple bud, **coconut palm** with a curved ringed trunk, 8 fronds
  and coconuts tucked under the crown, **peanut** as a low leafy bush with tan pods at the soil.
- **Pick with E**: e.g. "Pick apples (+6)" — takes all ripe fruit at once; the tree refruits after 110–210 s (season-scaled,
  listed in the field notes) and each species is recorded the first time you pick it (flash + chronicle line).
- **Every fruit is food** (R to eat, hunger 10–25, health/thirst bonuses: coconut and orange are watery, avocado and banana
  filling, walnut and peanut give +3 health). All 15 spoil on their own shelf-life timers (mulberry 70 s … walnut 900 s),
  count toward greens, can be gifted, and can be stored in the camp store.
- Fruit trees are real trees: chop them with the axe (2–5 wood) and they respawn like any tree, fruit included; their
  canopies are solid obstacles and mushrooms will grow near them like any other tree.

### Rot grows in your pack if spoiled food lingers
- Leaving **spoiled food** (🤢) in your pack now builds a hidden rot pressure (fills in roughly a minute with a
  couple of spoiled items; faster by a fire or in warm weather). When it brims over, rot blooms: 2 spoiled food
  become a **rot fungus in your pack** — usually ☁️ fuzzy rot, sometimes 🕸️ white rot, 🧱 brown rot or 🟡 slime mould —
  with a warning flash and a chronicle line. If spoiled food stays, it blooms again and again.
- While rot is growing, **everything else in your pack spoils about twice as fast**; clearing the spoiled food
  (dump it in the compost heap, or eat it) lets the rot pressure fade in about half a minute and stops the spread.
  The rot fungus you harvest from your own pack can go straight into the compost heap for +2 compost each.
- New persistent alert banner: "ROT GROWING IN YOUR PACK — dump the spoiled food in a compost heap" (turns red at the brim).
- Rot pressure is saved with the game (`fresh.rot`) and reset with a new world.

### Lichens and wood-rot fungi (field guide now 22 species)
- **Lichens** (not fungi — a fungus + alga partnership), each a new node:
  - 🧫 **crust lichen** — flat yellow-green crusts on bare stony hillsides; scrape with E; famine food +6 hunger.
  - 🍃 **leaf lichen** — pale rosettes on a mossy stone at the foot of trees; +8 hunger, +2 health.
  - 🪶 **beard lichen** — grey-green strands hanging off a fallen branch; +5 hunger, +6 health, **cools a fever**.
- **Wood-rot fungi** — tiny fallen logs with their own rot on top, all near trees:
  - 🕸️ **white rot** (bleached shelves), 🧱 **brown rot** (cubical brown chunks), ☁️ **fuzzy rot** (grey-white fuzz),
    🟡 **slime mould** (yellow blobs, damp ground near the river).
  - Not food: toss them in the **compost heap** — each rot fungus adds **+2 compost** at once (E at the heap when
    carrying them; the prompt shows the conversion).
- Field guide (G) has two new families: *Lichens* and *Wood-rot fungi* (22 species total, 7 new entries to record).
- Mushroom bloom and spore scatter stay mushroom-only; lichens/rots are recorded on pick but don't spread that way.
- All new items work in the pack, inventory, camp store (deposit keys) and gifting lists; lichens spoil on their own timers.

### The fungus family — 6 new species, field guide, spores
- New fungi, each with its own 3D model, habitat and effect:
  - 🦪 **oyster mushrooms** (dead wood) +20 hunger, +2 health
  - 🍗 **chicken of the woods** (dead wood) +26 hunger, +3 health
  - 👂 **wood ear** (dead wood) +14 hunger, +2 health
  - 🦁 **lion's mane** (dead wood) +18 hunger, +10 health, cools a fever
  - 🔴 **fly agaric** (woods near trees) poison — −14 health, fever and visions
  - 🌰 **truffle** (buried at tree roots, rare) +30 hunger, share it: a band member's bond +3
- **Field guide (G)**: "The fungus family" — 15 species (new + existing) grouped in four families
  (Amanitaceae, Agaricaceae & allies, Cantharellaceae & Tuberaceae, the wood-decay family); each entry shows
  habitat and effect once recorded; unknown ones show as ???. Picking a fungus records it (flash + chronicle).
  Saved with the game, reset on a new world.
- **Spores spread**: 40% of fungus picks bring a nearby mushroom patch back to life ("a new patch pops up nearby"),
  and the mushroom-bloom event now flushes every fungus kind, new ones included.
- New items work everywhere food does: spoilage timers, camp store, gifting, inventory, pack chips.
  G or Esc closes the guide; movement pauses while it is open.

### Esc no longer leaves fullscreen
- Entering fullscreen (H or the Fullscreen button) now takes a Keyboard Lock (`navigator.keyboard.lock()`), so a tap of
  Esc goes to the game (closing Craft/Inventory/Store menus) instead of Chrome dropping out of fullscreen.
  Hold Esc for ~2 s to leave fullscreen (Chrome's built-in safety), or use H / the Exit fullscreen button.
  Re-locks whenever the page enters fullscreen.

### Compost heap — spoiled food becomes fertilizer
- New blueprint **Composting** (hint: let food spoil in your pack or store) unlocks the **Compost Heap** recipe
  (4 spoiled food + 1 wood).
- The heap (a stone ring with a dark mound, green scraps and a fork) takes spoiled food with E; every item rots
  in ~22 s into 1 **compost** (♻️), which you dig out with E and carry in your pack (also deposit-able in the camp store).
- New key **compost** item; used on any farm plot: "Fertilise … with compost (1)" — the plot grows 35% faster and
  its next harvest yields +2 (the compost is consumed at harvest; the prompt shows the bonus).
- Saved with the world (heap queue + ready count, plot fertilised flag), reset on a new world.
- Hooks: `__ancient.systems()` now reports `composts` and `compost`.

### Fix: keyboard looked dead while a menu was open
- Opening Craft (C) / Inventory (I) / Store / Gift blocks movement, and Esc was supposed to close the menu.
  The launcher opened the page with `?fs=1`, which asked Chrome for page-level fullscreen — and Chrome swallows
  the first Esc press to leave fullscreen, so Esc never reached the game. The menu stayed open, WASD did nothing
  and the keyboard appeared broken.
- Removed the page-level fullscreen request (the app window is already a fullscreen window) and from the launcher URL.
- Menus no longer trap the keyboard: Esc closes any menu, and the key that opened a menu closes it again
  (C craft, I inventory, E store/gift); action keys are ignored while a menu is open.
- Loading a save drops junk keys left in the pack/store by older builds (e.g. a store entry literally named "null").

## 2026-12-27

### Deep systems (crafting progression, needs, seasons, events, POIs)
- **Crafting progression & tiers** — Stone Axe → Flint Axe, Spear → Flint Spear, Waterskin → Big Waterskin (5 sips);
  Flint Axe has a 40% chance of a second wood per chop, Flint Spear +1 damage.
- **Blueprints & discovery** — Flint knapping, Tanning, Drying food, Herbalism, Snaring unlock recipes and are learned by
  carrying flint, holding 2 hides, cooking at a fire, picking herbs, Hunting level 2 or studying pictographs; locked
  recipes show as "??? — an undiscovered blueprint" with a hint. Workshop header shows blueprints known.
- **New recipes** — Drying Rack, Rabbit Snare, Healing Salve (cures ailments, +15 health).
- **Layered needs** — Greens (variety; no healing without it) and Rest (sitting/sleeping; exhaustion slows movement and
  stops sprinting), each with HUD bars and warnings.
- **Food spoilage** — per-food shelf lives, freshness % in inventory/store, seasonal/rain/fire modifiers; spoiled stacks
  become "spoiled food" (edible but 62% chance of food poisoning).
- **Risk-reward ailments** — food poisoning (raw meat, raw fish, spoiled food, bad mushrooms) and fever; herbs, Healing
  Salve and sleeping cure them; poison drains health until cured.
- **Night pressure** — night wolves aggro from 13.5 m (band 8 m) instead of 7.5 m, firelight within 7.5 m keeps the
  player safe, and a night event can bring a wolf pack.
- **Elements & physics** — wind strength/direction (clouds, rain drift, wind-chill, fire burn, leaning flames), wetness
  from rain dried by fire, rain speeds fuel burn, storms can strike a tree with lightning which burns and falls.
- **Living ecosystem** — deer/rabbit/fox breeding with caps, wolves leaving when prey is scarce, fish stock depletion
  and recovery, mushroom bloom events.
- **Dynamic events** — herd, bumper berries, night wolf pack, storm front, travellers, mushroom bloom, fish run, fog.
- **Seasons** — Spring/Summer/Autumn/Winter in 4-day blocks with cold, thirst/hunger drain, spoilage, growth, regrowth,
  harvest bonus, weather probabilities and fire burn modifiers; season name in the dateline and a notice at each change.
- **Points of interest** — procedural cairns, old hearths, bone middens and painted rocks per chunk (searchable for
  loot, skill xp and blueprints; saved in the save file).
- **Base automation** — drying racks (raw → dried meat/fish, queue + 20 s per item), snares (rabbit meat over time),
  the band's fire auto-cooks raw store food into cooked food.
- **Skill mastery** — Foraging / Hunting / Crafting / Farming / Fire-keeping, xp from actions, levels 0–5 with
  concrete effects (extra yields, damage + meat, material refund chance, faster crops + harvest bonus, slower fire burn
  + longer warmth); shown with progress bars under Skills in the Inventory.
- Save now carries freshness, ailments, skills, blueprints, racks, snares, POI discoveries; new worlds reset them.
  Hooks: `__ancient.systems()`, `setNeeds`, `setAil`, `learn`, `fireEvent`, `exploreAll`, `spoilPack`.

### Stronger warnings, goals, pause
- **Vital warnings** — low Health / Food / Water / Warmth rows now tint and pulse; a harsher red
  "critical" state kicks in under 10% (Warmth 12%, Health 16%, bladder/bowel 97%).
- **Alert banners** — persistent stacked banners at top-centre: "⚠ LOW FOOD 9% — eat (R)",
  "⚠ LOW WATER …", "⚠ COLD …", "⚠ HEALTH …", "⚠ BLADDER … — press V", "⚠ BOWEL … — press B";
  amber when low, red and fast-pulsing when critical.
- **Red screen edge** — pulsing red vignette while health is low or a vital is critical.
- **Louder one-off messages** — "❌ STARVING — you are losing health!", "❌ PARCHED …",
  "❌ HYPOTHERMIA …", "🩸 Your health is failing (N%) …"; warnings now state the percentage.
- **Your goal** — new HUD panel with the current objective, counters and a progress bar.
  Chain: craft a stone axe → craft a waterskin → plant 3 seed patches → put 10 food in the
  camp store → grow the band to 8 → found a second tribe → reach Day 3 → thrive
  (3 tribes, 12 in the band, 25 food in the store). Completions flash "🏆 Goal complete: …
  — next: …", are written to the chronicle, and are saved with the game.
- **Pause mode** — press **P** (or the top-right **P Pause** button) to freeze the whole world:
  band, animals, fires, weather, crops and vitals stop, audio suspends, progress saves.
  Resume with P, Esc, Enter or the Resume button; other keys are ignored while paused.

### Choosing what you give
- Walking up to a band member and pressing E now opens a gift picker titled "Give to <name>":
  every item in your pack is listed in Materials / Food / Seeds groups with counts and a
  **Give** button each, plus a **Just talk** button.
- Inviting a traveller opens the same picker ("Invite <name> the <role> — choose a gift");
  whatever you pick is what you share when they join.
- Poisonous mushrooms can be gifted too; the empty-pack state reads "Your pack is empty —
  there is nothing to give."

### HUD
- "Your band" heading enlarged to 19 px with wide letter-spacing and a full-width rule.

## Earlier (same day)
- **Tribes** — one tribe per campfire: light a fire, press E to found a tribe; settlers move in
  with a Firekeeper, sit in a ring round their fire at night, wander by day; HUD shows the
  tribe count; tribes save and load.
- **Camp stores** — every tribe keeps its own store basket; deposit and withdraw from the modal.
- **Villager crafting** — villages spend their store's surplus (need + 2 spare) on campfires,
  huts, stores, farm patches and (for your own tribe) tools you lack; they flash a message and
  respect the same spacing caps as the player.
- **Mushrooms** — detailed meshes for fly-agaric clumps, toadstools, chanterelles, shiitake,
  puffballs (burst into spores when picked), honeycomb morels, night-glowing glowcaps, pale
  death caps and fairy rings; each species spawns where it grows in life (under trees, close to
  trunks, on the riverbank, or in open grass).
- **Lotus** — three petal tiers plus sepals, a tall dotted seed pod, a stalk, notched lily pads,
  a raised leaf on its stem and a closed bud.
- **Persistence & polish** — crafted camps save instantly, autosave every 2 s; rocks respawn
  with a pop; beans multi-harvest; the camp moved to the oak clearing; save on respawn;
  index.html carries no-cache metas so a relaunch never shows a stale build.
- **Published** — public GitHub repository: https://github.com/brandonzjg-ctrl/ancient-life-sandbox
