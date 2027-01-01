# Ancient Life Sandbox

**Play in your browser — short link:** <https://is.gd/ancientlife> (mirror <https://tinyurl.com/ancientlifegame>; all five sandboxes at <https://is.gd/sandboxes>; full address <https://brandonzjg-ctrl.github.io/ancient-life-sandbox/>, QR in `link-qr.png`) — or open `ancient-life-sandbox.html` (single file, works offline).

A single-file Three.js sandbox of Neolithic life in the Yellow River valley, China.
You wake with a band of seven around a campfire (Ai the healer among them) and live off the land: gather, hunt,
farm, craft, keep a fire alive, found tribes, and explore an endless streaming world.

## Your first morning — the guide

The first time you enter the valley (a new game, or an existing save the first time this version loads it) a **guide card** opens over the fire with the basics in one screen:

- the keys: **WASD** walk, hold **Shift** to run, drag the mouse to look; **E** interact; **F** strike; **C** craft; **I** pack; **R** eat; **T** sip; **X** sit; **Y** crop; **G** field guide; **P** pause
- the left column: health, food, water, warmth, rest, greens and **germs** — red means deal with it
- food and water: drink at the river with E, eat with R; raw meat, raw fish, river water and spoiled food add germs, cooking and drying take them down
- the fire (wood with E, cook, X to rest, huts to sleep at night) and the band of six (talk, gift, stock the camp store)
- dying wakes you again in China with your band around you

`Enter` / `Esc` / `E` or the **Take your first steps** button closes it. Dismissing it sets `localStorage['ancient-guide-seen'] = '1'`, so it opens only once per browser; the pause menu has a **How to play · the basics** button that reopens it, and `__ancient.guide()` / `__ancient.closeGuide()` / `__ancient.guideSeen()` are available for probes. At the 1236×730 game window the card is 605 px tall and fits without scrolling.

## Trading with the tribes

Any campfire that is not the home fire can be settled: **E** → *Found a new tribe at this fire* plants a tribe of two or three settlers there (one tribe per campfire). Every tribe keeps its own basket (`t.store`) and its own economy:

- **Stock**: a new tribe is seeded with 4–8 goods (berries, fiber, wood, stone, millet, herbs, bamboo, shrooms, seeds, gourd, plus raw meat, fish and cooked food); then `updateTribeStock` adds one item every 12–22 s from what its members produce (Hunter → raw meat / fish / hide, Gatherer-berries → berries, Gatherer-nodes → wood, stone, fiber, bamboo, millet, seeds, Firekeeper → cooked food, dried fish), capped at 30 items with 9 per kind. Existing saves get seeded on the next tick.
- **Where**: the prompt at a tribe's fire is now *Trade with the NAME — N settlers* (priority 4.5), and a tribe's own store structure (when they build one) reads *Trade at the NAME basket* — both call `openTrade(t)`. Your own camp store is untouched.
- **The barter screen (`#trade`)**: two columns — your pack (Offer / −) and their basket (Take / −) — each line showing the item's worth (or what they ask). Worth comes from `tradeVal(k)`: `TRADE_VAL` for materials and special fungi (wood 1, stone 1, flint 2, fiber 1, bamboo 1, hide 3, herb 3, truffle/matsutake/morel 6, …), else `round(FOOD_VAL[k]/6)` (berries 2, raw meat 4, fish 4, cooked 8, dried 5, apple 3, gourd 5). They ask `ceil(worth × 1.3)`. The deal line turns green when your offer covers it and **Trade** moves both sides at once; Esc / E / T closes. While open it is part of `uiBlocking()` and swallows keys.
- **Hooks**: `__ancient.trade(i)` (tribe index, default 1), `closeTrade()`, `tradeSums()`, `tradeAdjust('gp'|'gm'|'tp'|'tm', key)`, `tradeDeal()`, `stockTribe(i)`.
- **Knowledge for sale (`t.know`, 3–4 ids)**: `seedKnow(t)` picks unknown blueprints (`bp:<id>`), fungus lore (`fun:<kind>` from `FUN_LORE`) and unheard tales (`tale:<i>`) at founding (and on load for old saves). `renderTrade` lists `t.know` (minus what you know) under their basket as compact `.krow` rows — `📜 The art of Snaring · they ask 19 worth` — and `myKnowledge()` (minus `t.know`) under your pack — `· they pay 8 worth`. Knowledge keys are `'k:'+id` in `tradeGive`/`tradeTake`; `tradeVal(k)` returns the ask price, `tradeWorthG(k)` the pay; `tradeAdjust` accepts `gp/gm/tp/tm` on them with guards (you cannot offer lore they know, nor take lore you know). `tradeDeal()` calls `teachKnow(t,id,true)` / `learnKnow(t,id,true)`: blueprint → `blueprints[id]=true` (+ crafting skill, workshop refresh), tale → `talesHeard[i]=true`, fungus → `noteFungus(kind)`. Prices: bp ask 14 / pay 8, tale 5 / 3, fungus 4 / 2 (the take side is still ×1.3 → 19 / 7 / 6). Saved: `t.know` with the tribes, `d.tales` for `talesHeard`; `tellStory()` marks a tale heard when you are within 12 m of the home fire. Hooks: `__ancient.knowledge()`, `__ancient.knowInfo(id)`.
- Verified headless: tribe of 3 knows 3 things; buy `bp:herbalism` for 19 wood → `blueprints [herbalism]`; buy a tale + death cap for 12 wood → `talesHeard ['3']`, `fungiFound.deathcap`, field guide 1, chronicle entries; sell `bp:knapping` (8 worth) for 1 wood → `t.know` includes it; guards hold; card scrolls (919 px content in a 670 px card at 1280×713 with 17 rows + 3 knowledge rows; `overflow:auto`).

## Stories by the fire

At night, when band members sit around the home fire, they now actually tell the twenty **TALES** in the game (the ten suns, Nuwa mending the sky, the river's gift, the weaver and the herdsman, Shennong tasting the herbs, the dragon in the river of stars, the first grain, the first pot, the great flood, the silk thread, the jade disc, the hare in the moon, the bear mother, the buried seed, the dog who brought grain, the thunder drum, the coal in the pot, the star that fell, the crane's promise, the ancestor's fire).

- `updateStories(dt)` (called from `updateWorld`) waits for night (`isNight()`), a sitter by the fire (`storySitters()`), then calls `tellStory()`: a random non-child member sitting within 7.5 m of `HOME_FIRE` speaks; the same tale never twice running; `storyT = 13` s. Next tale: 9–17 s later if you are sitting within 7 m of the fire, otherwise 28–54 s.
- **The story card** (`#storybar`, fixed bottom-centre above the prompt) shows `WHO · ROLE — tells an old tale`, the title and the text — only if you are within 12 m of the home fire; walk beyond 13 m and it hides. The tale always goes into the chronicle (`📖 … told the tale of … by the fire.`).
- **Sound**: with Sound on (`M` / Sound button) `speakStory()` reads `NAME tells an old tale. TITLE. text` through the browser's `speechSynthesis` (Chrome on Linux → speech-dispatcher / espeak-ng); the card is held open while the voice runs (`storyT` is re-armed while `_storySpeaking`), mute stops it at once, pause stops the voice and resuming re-speaks the same tale from the top (Chrome ignores `speechSynthesis.pause()`), walking past 13 m stops it. While the real voice speaks the band-passed noise murmur in `updateAmbient` is skipped; when no voice is available (or muted) the murmur alone carries the telling — syllables 420–840 Hz, 0.07–0.12 s every 0.11–0.28 s, volume falling with distance; it respects M (mute).
- The prompt at the home fire at night offers *Sit by the fire and listen to the stories* (priority 4.2): it sits you down and schedules a tale within 1.5 s.
- **Hooks**: `__ancient.tellStory()` (forced tale, returns `{who,title,heard}`), `__ancient.story()` (`{t,next,last,tales,speaking,paused,hasVoice,muted}`).

## Without a keyboard (phones & tablets)

On any touch screen a round **movement circle** appears at the bottom-left: drag the golden knob to walk, push it to the rim to run, let go to stop. Drag anywhere else on the screen to turn the camera — one thumb on the circle, the other looking around. Every action has a button at the bottom-right (Strike, Eat, Drink, Craft, Inventory, Use, Sit, Field guide) and Fullscreen, Sound and Pause sit at the top-right. The circle stays hidden on keyboard computers; add `?touch=1` to the address to force it on.

## Germs and a fever that cannot be cured

A new **Germs** meter sits under Greens in the HUD. Raw meat (+20), raw fish (+12), spoiled food (+18), a mouthful of river water (+4) and waterskin sips (+2) feed it. Well fed, watered and rested the body clears about 12% a minute (about 4% when starving or exhausted). At **35%** the belly germs are taking hold (flash + chronicle). At **48%** the gut turns **rough**: waves of **nausea** (7–12 s each, every 18–34 s) sway and roll the camera like the dizzy spell after a spin, the vignette dims, and the alert reads `ROUGH GUT N% — nausea comes in waves` / `NAUSEA — your gut heaves`. **Toadstools** are the worst offender: 80% of the time one gives +26 germs plus a 14–22 s bout of nausea (on top of the unchanged 50% food poisoning). **Cooking and drying clean food**: eating cooked food removes 6 germs, dried meat or dried fish removes 8. At **60%** the rough immune system flares: a **germ fever that cannot be cured** — herbs (R), a healing salve and a night's sleep all fail to break it (they say so) — burning about 200 s and only breaking once the germs drop below 55%, otherwise it flares again. While it burns you are tired and sleepy: rest drains at +0.24/s, you cannot sprint, you walk at 78%, you nod off on your feet every 16–30 s, the vignette dims and health does not heal. The HUD shows a Germs bar (`#vr-germs`, amber from 35%, the red critical flash only while nausea grips you — a germ fever leaves it calm), an amber alert for each stage (the germ-fever banner never turns red and never paints the screen edges red), and the inventory's Ailments list shows `germ fever (Ns — cannot be cured)`. Saved with the vitals (`vitals.germs`, `ail.germFever`); reset by newWorld, death/respawn and load; debug hooks `__ancient.setGerms(n)`, `__ancient.setGermFever(s)`.

## Domestication — taming the animals

- **Taming**: `offerBerries(a)` (E prompt "Offer berries to the X — trust N/3", needs `pack.berries>0`; the prompt shows while carrying berries or after the first offer, radius 3.0). Each offer costs 1 berry, sets `a.trust++`, `a.calmT=35`, `a.cool=10`, `a.atk=0`, clears aggro/flee. At trust 3 `tameAnimal(a)` → `petSetup(a)`: `tame=true`, `calmT=1e9`, `home` = home fire ±7 m, `name` from `PET_DEF[kind].names`, `prodT`. Tamed boar = pig, wolf = dog (labels in `PET_DEF`). A calmed wild boar/wolf (`calmT>0`) uses the same wandering branch as a tame one and stops charging; when `calmT` runs out it is wild again.
- **Behaviour**: tame animals are skipped by the player's spear (`strike()`), by the band (`nearestPrey`, the defend loop, a running hunt task is cancelled) and by wolves' deer hunt. Deer/rabbit/fox skip their flee trigger (`!a.tame`) and deer/fox roam a tighter radius when tame. `updatePets(dt)` runs from `updateAnimals`.
- **Growth**: a young (`young=true`, `grow` 0→1 over 150 s, group `scale` 0.45→1) grows up with a flash + chronicle.
- **Products** (`PET_PROD`): with a tame adult at the home fire (within 18 m) every 85 s (pig) / 70 s (rabbit) → `store.truffle` / `store.fiber` +1 with a flash; timers `petProdT`.
- **Breeding**: two grown tame adults of one kind within 18 m of the home fire → every 95–165 s `petBorn(kind,x,z)` (spawn + `young`, scale 0.45), capped at 9 tame animals (`tamedCount()`); timers `petBreedT[deer|boar|rabbit|fox|wolf]`.
- **Dog guard**: in `updatePets`, a tame wolf targets the wild wolf nearest the home fire within 12 m, closes at 5.5 m/s and bites (1 dmg / 1.2 s, `hurtAnimal(tgt,1,w)`), barking once every 6 s.
- **Slaughter**: prompt at 1.8 m, priority 2.8, two-step (`promptSlaughter` arms `killArm` for 4 s, second E kills). `slaughterPet(a)` gives `PET_DEF[kind].raw` + `hide`, hides the mesh, `tame=false` (so `restockAnimals` may revive it as a wild animal later).
- **Save**: `pets:[{k,x,z,y,g,n}]` from `petsAll().filter(alive&&tame)`; `restorePets(d.pets)` resets all animals (`resetPets()`), reuses a free wild animal of that kind or spawns one, restores position/young/grow/name. `newWorld()` calls `resetPets()`; `reviveAnimal` clears tame flags and re-homes.
- **Goals**: new goal at index 4 ("Tame a wild animal — stand close and offer it berries (E)"); `loadGame` shifts an 8-entry `d.goals` by one for saves from before the goal existed.
- Hooks: `__ancient.pets()`, `__ancient.offer()` (offers a berry to the nearest wild animal within 3.4 m), `__ancient.slaughterPet()` (nearest tame adult within 3.4 m, no confirmation).

## Sheep, donkeys, horses and dogs

- Four more species next to deer/boar/rabbit/fox/wolf: `sheep`, `donkeys`, `horses`, `dogs` arrays + `makeSheepMesh(scale,horned)`, `makeDonkeyMesh`, `makeHorseMesh`, `makeDogMesh`, spawners `spawnSheep/Donkey/Horse/Dog` (initial 5 / 2 / 3 / 2, restocked to those counts in `restockAnimals`, revived in `reviveAnimal` with hp 2 / 4 / 4 / 2). All four share `updateGrazer(a,dt,{fleeR,fleeSpd,walk,range,wander,fleeT,cool,bob})` (gentle graze-wander, shy from the player and band, head home when tame).
- `PET_DEF`/`PET_KINDS`/`BEASTS`/`spawnKind` carry them: sheep→sheep, donkey→donkey, horse→horse, dog→dog (wolf still tames to dog). `PET_PROD` now has `sheep:{item:'wool',every:80}` and `donkey:{item:'wood',every:95}` with per-kind `msg(name)` flashes (boar/rabbit rewritten the same way). Breeding timers `petBreedT` extended (sheep 85, donkey 95, horse 110, dog 100) and the tame cap raised 9 → 12. The dog guard loop in `updatePets` now walks `petsAll()` for kinds `wolf` and `dog`.
- Spear hits: `strike()` loops the four arrays; `hurtAnimal` makes them flee (2.6 s) and adds icons; `killAnimal` YIELD entries (sheep 4 raw +1 hide, donkey 5+1, horse 6+1, dog 3+1).
- **Riding**: global `riding` (null or a horse object; reset in `die`, `respawn`, `newWorld`, `loadGame`). `horseNear(r)` finds a tame grown horse; prompt "Ride NAME the horse" (priority 2.55, 2.9 m; suppressed inside slaughter range) → `mountHorse(a)` (sits you up: `toggleSit` if sitting, clears `fleeT`); while `riding`, `updatePlayer` multiplies speed by 2.0 and lifts the player mesh 0.98 m with legs/arms bent, `updateGrazer` pins the horse under the player (yaw = P.yaw); prompt becomes "Dismount NAME the horse" (priority 3.2, top). Tame horses are excluded from the slaughter prompt (`pt.kind!=='horse'`); `toggleSit` dismounts first.
- **Hand shearing (no killing needed)**: a tame grown sheep with its fleece on (`a.woolT` 0/unset) offers the prompt `Shear NAME the sheep · +1 wool` (pr 3.1 — outranks the Slaughter prompt's 2.8, which stays available once the sheep is shorn). `shearSheep(a)` sets `a.woolT=WOOL_T` (75 s), adds +1 `wool` to the **pack**, calls `setSheepShorn(a.g,true)` and flashes "🐑 You shear NAME the sheep · +1 wool into your pack — … The sheep lives on." `setSheepShorn(g,on)` hides the 5 fleece puffs (`g.userData.sheepWool.puffs`) and swaps the body to `matc(0xd6bda6)`; `updatePets` decrements `a.woolT` for every sheep and restores the fleece at 0. Hook `__ancient.shear()`. The passive camp shearing (`PET_PROD.sheep`: +1 wool to the camp store) is unchanged and does not depend on `a.woolT`.
- **Wool**: new item `wool` (🧶, ITEM_NAME/ICON, TRADE_VAL 4, GIFT_ORDER, Materials groups in GIFT_GROUPS + renderInv, DEPOSIT_KEYS, chips list). `silkcloak` recipe: 3 wool + 1 silk + 2 fiber → `tools.silkCloak` (saved as `tools.cloak`, restored in `loadGame`, reset in `newWorld`); `torchK` in `updateVitals` is multiplied by 0.75 when worn (night warmth loss 10 → 7.5 per 10 s at 0.25/s).
- Verified headless: counts 5/2/3/2 on the ground; wild horse prompt "Offer berries to the horse — trust 0/3"; taming via 3 offers; "Ride Comet the horse" → "Dismount Comet the horse"; mounted travel 10.0 vs 5.0 m per 1.0 s (ratio 2.00); X dismounts; sheep +1 wool and donkey +1 wood in the store on their timers; cloak craft, warmth ratio 0.75, save/load round-trip (pets, cloak), newWorld reset, old save without `tools.cloak` loads, spear kills a wild sheep (+4 raw, +1 hide), 600-tick soak errs []; VLM read all four meshes as their animals with no defects and the riding pose as seated correctly.

## Silk — silkworms, cocoons and cloth (sericulture)

- **Mulberry leaves & wild silkworms**: the prompt loop gives every mulberry tree (`frSp==='mulberry'`) `worms=1`, `wormAt=0`, `leafAt=0` the first time it is seen. Prompt `Collect wild silkworms (+1) — on the mulberry bark` (priority 3.0; after collecting `wormAt=worldT+300`) → `collectSilkworms(t)` → `pack.silkworm+1`. Prompt `Pick mulberry leaves (+3)` (priority 2.9, `leafAt=worldT+35`) → `pickMulberryLeaves(t)` → `pack.mulberryLeaf+3`. Fruit picking (priority 2.6) still follows once the leaves are on cooldown. A mulberry was added to the home grove (`['mulberry',-14,16]`).
- **Silkworm Tray** (`TRAYS`, `placeTray/clearTrays/refreshTray`, `makeTrayGroup`): recipe `silkwormtray` (2 wood, 2 fiber, 1 silkworm) places one 2.2 m ahead (max 4, 2 m apart, height ≥ 0.5; `stocked=true`). Mesh: wicker tray on four legs, leaf bed, 4 white worms (`wormG`) and 3 cocoons (`cocoonG`) — `refreshTray` shows worms while feeding, cocoons when ready. Prompts: `Harvest silk cocoons (+3)` → `harvestCocoons`; `Stock the tray with silkworms (1)` → `stockTray`; `Feed mulberry leaves to the silkworms (N/4 fed)` → `feedTray`; info prompts otherwise.
- **Spinning**: `LEAVES_PER_SPIN=4`, `SPIN_TIME=35`, `COCOONS_PER_SPIN=3`. At 4 leaves `spinT=35`; `updateTrays(dt)` (called from `updateAutomation`) counts down → `cocoons=3` + flash within 40 m. Harvesting resets `leaves/spinT/cocoons` and sets `stocked=false`.
- **Reel & weave**: `reelsilk` (3 cocoons + 1 wood, `req:()=>playerNearFire(6)` / `reqTxt:'a lit fire nearby'`) → +2 `silk`; `weavesilk` (2 silk + 1 fiber) → +1 `silkCloth`. `silkcloak` (3 wool + 1 silk + 2 fiber) was added by the sheep/wool pass.
- **Items & values**: `mulberryLeaf` 🍃, `silkworm` 🐛, `cocoon` 🪺, `silk` 🧵, `silkCloth` 🧣 — ITEM_NAME/ICON, pack chips, `DEPOSIT_KEYS` (camp store + trade lists), inventory group **Silk & textiles**, `TRADE_VAL` mulberryLeaf 1 / silkworm 2 / cocoon 6 / silk 14 / silkCloth 36.
- **Goal**: appended at the end of `GOALS` (index 9 — "Raise silkworms and weave a silk cloth", done when `pack.silkCloth + store.silkCloth > 0`). Old 9-entry saves default it to false; the length-8→9 migration is untouched.
- **Save**: `d.trays:[{x,z,l,sp,c,s}]`; `loadGame` calls `clearTrays()` then `placeTray(x,z,l,sp,c,s)`; `newWorld()` clears them. Hook `__ancient.trays()`.
- **Verified headless** (`silk_scenario.py`): wild silkworm prompt → `pack.silkworm 1`; leaf pick → +3, second pick after `worldTime(36)` → 6; tray craft → `TRAYS 1, stocked true`; 4 E-feeds → `leaves 4, spin 35`; `updateTrays(36)` → `cocoons 3`; harvest prompt → `pack.cocoon 3, stocked false`; restock + feed 2 (2 leaves left) + spin → harvest → `cocoon 6`; `reelsilk` away from fire returns false ("You need a lit fire nearby first"), at HOME_FIRE → `silk 2`; `weavesilk` → `silkCloth 1`; `updateWorld(0.05)` next tick → goal done[9] true; inventory shows "Silk & textiles"; `tradeVal('silkCloth')=36`; save → `d.trays` present; load → tray restored; `newWorld` → `trays 0`; `errs []`.

## A whole year (the last goal)

- `yearOf(d)` = `Math.floor(((d||day)-1)/(SEASON_LEN*4))+1` (one year = 16 days = four seasons of 4). The last `GOALS` entry: `t:'Live a whole year in the valley — all four seasons'`, `cur:()=>Math.min(16,Math.max(0,day-1))`, `max:16`, `lbl:()=>'Year '+yearOf()+' · Day '+day+' · '+Math.min(16,Math.max(0,day-1))+'/16 days'`, `done:()=>day>=17`, `year:true`. Title is kept short enough to wrap to two lines (50 → 33 px) so the left column still fits a 713 px window (pack panel bottom 692 px).
- Completion: `updateGoals` fires the normal 🏆 flash, then for `GOALS[i].year` a special flash "🎊 A full year on the Yellow River — …" + chronicle "🎊 A whole year lived on the Yellow River — Year N begins." It is the final goal, so `activeGoal()` returns −1 and the panel reads "Every goal is met — the valley is yours."
- Save: `d.goals` grows to 11 entries; `loadGame` maps by index (length-8 saves keep their shift), so an old 9- or 8-entry save gets the year goal from `done()` (day ≥ 17 ⇒ done) and no migration is needed.
- Verified headless: GOALS 11 with the year goal last; forced to the last goal → "Year 1 · Day 1 · 0/16 days" bar 0 %; day 5 → 4/16 bar 25 %; day 16 → 15/16 bar 94 % not done, Year 1; day 17 → done, Year 2, Spring, 🎊 flash, activeGoal −1, panel "Every goal is met"; saved `goals` length 11 with index 10 true; 9-entry and 8-entry old saves load with index 10 done for day 86, errs [].

## Share links and the boot guard

- Links: **https://is.gd/ancientlife** (primary) and https://tinyurl.com/ancientlifegame (mirror) both redirect to https://brandonzjg-ctrl.github.io/ancient-life-sandbox/. The title screen shows both.
- A small `<script>` right before the game script (`window.__bootErr`) catches boot errors in the capture phase: no WebGL → "This device could not start the 3D view — WebGL is unavailable or blocked…" and Begin is disabled; any other boot error shows "The game could not start: …". `#bootmsg` is a fixed banner at the bottom of the overlay. The guard ignores errors once the overlay is hidden (a running game is never covered).
- If your own browser will not open the link: try the mirror short link or the direct Pages URL; the page itself is one 512 KB HTML plus `three.min.js`.

## Online multiplayer (LAN relay)

`~/.local/share/ancient-mp/relay.py` (launcher `~/.local/bin/ancient-mp`) is a small Python process that does three things: serves this folder over HTTP on **:8765**, relays players over WebSocket on **:8766**, and proxies `/llm/v1/*` to the AI gateway with CORS headers (so Ai can talk to the LLM from any page origin).

- Start it: `python3 ~/.local/share/ancient-mp/relay.py` (it prints `relay ready · http://<lan-ip>:8765/ · ws://<lan-ip>:8766`).
- Players open `http://<lan-ip>:8765/`, press **Play online** on the title screen, and join the same room (default `valley`) — the server box is prefilled with `ws://<host>:8766`. In-game **Enter** opens the chat bar (`netChatOpen/netSendChat`), Esc closes it.
- Client (`NET`, `netPeers`, `netJoin`, `netTick`, `netMsg`, `netChat`, `sayLine`, `updateSays`): joins with `{t:'join',room,name,x,z,tunic,sash,skin}`; sends `{t:'state',x,z,yaw,act,hp,gt}` at ~8 Hz; receives `welcome/join/leave/state/chat`. Peers render as `makeHumanoid` avatars with a blue `.tag.mp` name plate and `.say` speech bubbles; remote chat also pops above their head.
- Clock: the lowest-numbered player in the room is the time authority; others snap `worldT` when their day fraction drifts > 0.05 (max once per 5 s). The world sim (animals, band, crops) stays per-client — presence, chat and time of day are what is shared.
- Hooks: `__ancient.net()`, `__ancient.mpJoin(server,room,name)`, `__ancient.mpLeave()`, `__ancient.chat(text)`. URL params: `?mp=host:port&room=r&name=n` auto-joins.
- Relay test: two python `websockets` clients on `ws://127.0.0.1:8766` (join → welcome roster → state → chat → leave) and a harness run with a fake peer: peer joined, page chat reached the peer, peer chat + state reached the page (name plate "Bo friend", say bubble text, log line, peer removed on leave), `errs []`.

## Ai the healer (band of seven) and smarter band

- `BAND_DEFS` gains `{name:'Ai', role:'Healer', …}` (band of seven; title/guide/notes/README copy updated; old saves get Ai added in `loadGame` if missing).
- Healer branch in `updateBand`: deliver carried herbs to the store; if the player (poison/fever/V.hp<55) or a band member (poison/fever/germFever/hp<7) is sick and `store.herb>0` → run over, consume the herb, cure (player: `cureAilments()`, `subGK('wound',10)`, `subGK('skin',8)`, +10 hp; member: poison/fever 0, germs −30, +6 hp); if no herb, pick one from the nearest `herb` node (`healerHerbNode`); keep `store.herb` at 3; night/rest → fire; otherwise follow the player ("at your side").
- Talk: `computePrompt` gives Ai a priority-3.5 "Talk to Ai · Healer" even when you carry gifts; `talkMember` routes Healer → `aiOpen(m)` → `#aichat` modal (`aiSubmit`, `aiAsk`). `aiSystemPrompt()` describes the persona + day/season/weather/vitals/store context; `aiLLM()` POSTs `${base}/chat/completions` (model from `/models`, default `muse-glimmer-1.5-30b-basalt`, 16 s timeout, reply clamped to 260 chars); `aiScripted()` is the intent-matched fallback; `aiProbe()` caches `AI.base` from candidates `?ai=…`, `location.origin+'/llm/v1'`, `http://127.0.0.1:8765/llm/v1` (shared in-flight promise `AI.probeP`). `#aiNote` shows which answered.
- Verified: probe → `http://127.0.0.1:8765/llm/v1`; `aiAsk('Ai, who are you…')` → `source:'llm'` with an in-character reply; chat UI bubbles (`· thought through the gateway`); with the gateway unreachable → scripted (`her own wits`).
- Smarter six: `memberAmbient`/`memberLine` speech bubbles every ~16–40 s when the player is within 6.5 m (`sayLine`, `updateSays`); `bandHelpChop` sends the nearest free gatherer to a tree you strike; hunters now also fight a wolf within 6 m of themselves; non-hunters (and collectors) run for the fire when a wolf is within 9 m; members under 8 hp rest at the fire first (`memberNeedErrand`).
- Verified: band length 7 with Ai Healer; 100 s sim → Ai gathers herbs (store.herb 2) and stands at your side; ambient line from Hua; gatherer takes the struck tree ("I will help with the tree."); Hua "running from the wolf!"; weak gatherer "too weak — resting by the fire"; hunter "fighting the wolf!" (wolf hp 20→18); errs [].

## Seasonal weather

Weather kinds live in `WXC` (dim/grey/fog/cloud/rain plus `snow`, `petal`, `leaf` lanes) with `WX_ICON`/`WX_NAME`: clear, cloudy, overcast, rain, storm, fog, plus **snow**, **blizzard** (winter), **windy** (autumn), **heat** (summer), **blossom** (spring petal wind).

- `rollWeather(silent)` now rolls by season: winter gives snow 34 % / blizzard 8 % and a mostly grey sky; spring leads with rain 26 % + blossom (22 % of the calm picks); summer gets heat 14 % and storms 16 %; autumn gets windy 24 %. Turning seasons (`updateDayNight`) re-roll the sky silently before the season flash.
- Visuals: `makeFlakeSys(n,size,palette)` builds vertex-coloured `THREE.Points` rings around the player — `snowSys` (760 flakes), `petalSys` (460 petals), `leafSys` (420 leaves) — stepped by `stepFlakes(sys,dt,density,fall,drift,swirl)` from `updateWeather` (wind drift uses `windDir`/`windStr`). `applyWeatherToSky` tints the background/fog/hemisphere-ground for snow (whitening, fog 26→104 m) and for heat (warm gold; sun colour reset each frame first).
- Gameplay: `wxColdK()` (snow 1.25, blizzard 1.7) multiplies night warmth loss for the player and the band mirror; `wxDayK()` (snow −0.35, blizzard −0.8, heat 1.3) scales the daytime warmth drift (clamped ≥0); `wxThirstK()` (heat 1.45) scales thirst; `wxBurnK()` (windy/blizzard 1.3) scales fire burn; `spoilHeat()` ×1.3 in heat. Events: blizzard (winter), heat (summer), windy (autumn).
- Verified: 600 rolls per season (Spring rain 294/blossom 32, Summer storm 128/heat 43, Autumn windy 104, Winter snow 210/blizzard 48); sky per weather (fog far 30 blizzard, 104 snow, 220 clear; snowPts visible, hemi ground #9b9ea1); night warmth loss 10 s winter: clear 10.1 → snow 12.6 → blizzard 17.2; summer thirst 30 s: clear 6.29 → heat 9.12; band mirror same 6.29→9.12; fire fuel 30 s: clear 28.9 → windy 37.5 → rain 41.9; season turn re-rolls the sky with the season flash; shots in scratch `wx/` (snow and blizzard read clearly; petals/leaves confirmed in crops: 30+ flecks in view). errs [].

## First-look video

`first-look.mp4` (45 s, 1280×820, H.264, silent, ~8.8 MB; poster `first-look.jpg`) is the "new here?" tour linked from the title screen, notes.html and the hub. Thirteen 3–5 s scenes over a caption strip, real game stills with a slow Ken Burns drift and 0.45 s crossfades, ending on a card with is.gd/ancientlife + QR. Scenes 10–11 show the seasonal weather: a 2×2 collage of spring blossom wind / summer storm / autumn wind & leaves / winter snow, then snow → blizzard.

- Stills came from the headless harness: `__ancient.tp/nearest/setTime`, `openCraft()`, `openInv()`, `toggleSit()`, calling `computePrompt().fn()` to take the berry prompt, and `offer()` for the deer. For the deer shot the animal is frozen (`cool=99; fleeT=0; grazeT=1e9; tx=x; tz=z`) and the camera yaw is offset so the player does not hide it.
- Composition is PIL (1280×820: 1280×713 game still + 107 px caption band, `DejaVuSans` 26 px / gold kicker 15 px spaced) piped as rawvideo to ffmpeg (`libx264 -crf 22 -preset slow -pix_fmt yuv420p -movflags +faststart`).
- Weather stills: stage the season with an absolute `worldT=(D-1)*200+8` (day 2 blossom, 6 storm/heat, 10 windy, 14 snow/blizzard), `lastSeason=seasonIdx()`, `weather=…`, `weatherTimer=99999`, `eventT=99999`, call `updateWeather` 200×, then clear the toast with `flashUntil=0; flashEl.style.opacity=0` and wait a frame. Petal/leaf closeups need `camPitch≈0.03`, snow `0.08`. Collage built in PIL from `14c_blossom_sky`, `15_summer_storm`, `16c_windy_sky`, `17b_snow_sky` → `14_seasons.png` (labels bottom-left).
- Caption rule: one line must measure ≤1152 px at DejaVuSans 26 (band() wraps at 1280−128); scene 2 is the only deliberate 2-liner.
- Regenerate: the generator lives in scratch `vid/make_video.py`; list of scenes/sources is in `/vid/stills/`.

## Pee and poop removed

The bladder and bowel mechanics are gone entirely — no Bladder or Bowel meters, no V/B keys, no Pee/Poop buttons, no accidents, no wet patches, no poop piles, no pants mold, no band "needs a moment" errands and no urine puddles.

- `V` no longer has `bladder`/`bowel`; `updateVitals` and `tickMemberNeeds` don't fill or check them; `holdBladder`/`holdBowel`/`holdU`/`holdS`, `reliefT`/`reliefCd`, `pantsWet`/`pantsSoil`/`pantsMold`/`peeMold`, `pantsFx`/`updatePantsFx`, `spawnReliefMark`/`reliefMarks`/`updateReliefMarks`, `accident`, `pee`, `poop`, `memberAccident`, `nearPoop`, the band relief errand (`m.relief`) and the SFX are deleted.
- HUD rows `#vr-bladder`/`#vr-bowel`, CSS `#b-bladder`/`#b-bowel`, the two touch buttons, `KeyV`/`KeyB` handlers, the guide keys line and the bars/alerts for them are gone. `__ancient.pee`/`poop`/`marks` hooks removed; `__ancient.setVitals(hp,hunger,thirst,warmth)` takes four values now.
- Save: `vitals.bladder`, `vitals.bowel` and `pants:[...]` are no longer written; `loadGame` deletes `V.bladder`/`V.bowel` after `Object.assign(V,d.vitals)` and strips them from band needs, so old saves load clean. `state().systems`/`band` outputs no longer print them.
- Germ knock-ons: **skin** now comes from damp clothes — `wet>=50 && !isRaining()` +0.45/s (rain still washes it at `wet>=60`); **flies** come from `nearCompost` 2.6 m only; the poop pile/dung insect spot is compost-only (`nearCompost`, 4 m). The belly "wet stools" stage is now just a flash + chronicle at `GERM.wet` 35 (`germWetOn` latch kept); the `wet stools` ailment text, toadstool/food `bowel` bumps and the `V.bowel` eat line are removed.
- Docs: guide keys/tips (`X` only, no bladder/bowel in the meter list), `notes.html` (band needs, rates line, Your body bullets, germs list) and this README updated.

## Vitals pacing (slower danger)

Every vital drains more slowly, so danger arrives later — the numbers are in `updateVitals` (player) and `tickMemberNeeds` (band, same rates so the two stay consistent):

| Vital | Drain | From 100 to the danger line |
|---|---|---|
| Food | 100 / 800 s (was 430) | 20% at 640 s, 10% at 720 s (spring; summer ×1.05, winter ×1.15) |
| Water | 100 / 620 s (was 340) | 20% at 496 s (spring), 382 s in summer (×1.3), 526 s in winter (×0.95) |
| Rest awake | 0.07/s idle, 0.16/s running (was 0.115 / 0.27) | 8% at 1,314 s idle from 100 |
| Greens | 100 / 2,600 s (was 1,500) | 8% at 2,392 s |
| Warmth at night (no fire) | 0.85/s (was 1.35) × torch 0.5/0.4 × wind × wet 1.35 × season | 100 → 25% at ~104 s in spring without a torch |

Measured in the harness by ticking `updateWorld(0.5)` with the other vitals pinned: hunger → 20 at 640 s, thirst → 20 at 409 s in summer, rest → 8 at 1,314 s, greens → 8 at 2,392 s, warmth → 25 at 104 s at night (bladder and bowel are gone).

## Six kinds of germs: belly, chest, wound, skin, marsh and worms

`V.germs` is still the one meter the HUD draws, but it is now the sum of `gk = {belly, chest, wound}`:

- **belly** (violet) — the original germs: raw meat +20, raw fish +12, spoiled +18, toadstool +14, river water +4, sip +2. Stages: belly germs taking hold ≥35 (`GERM.wet`, flash only), rough gut / nausea ≥48 (`GERM.gut`) → germ fever ≥60 (`GERM.fever`).
- **chest** (blue) — from someone's cough (`coughSpray` gives the player chest germs instead of belly) and from being soaked and cold (`wet>55 && V.warmth<60` → +0.55/s up to `GKC.fever`). Stages: coughing ≥15 (`GKC.cough`; `playerCough()` strength from `gk.chest`) → lung fever ≥44 (`GKC.fever`); a fire drains chest germs 1.5×.
- **wound** (red) — from `damagePlayer` (wolf +18, boar +14), bug stings (+3) and mosquito bites (+1). Stages: angry wound ≥20 (`GKW.angry`, HP regen stops) → wound fever ≥44 (`GKW.fever`). An herb cleans 12 wound germs and a healing salve 25 (`addWound(-12/-25)`).
- **One fever at a time**: `startGermFever(kind)` sets `germFever=200`, `germFeverKind` and the flash/chronicle text (`fevName()` → germ / lung / wound fever); when it runs out the re-flare test uses `fevThresh(kind)-5` (a re-flare adds 60 s). Band members' germ fever uses the same 200 s / 60 s (their bar is still the single `n.germs`). All the fever effects (rest and thirst drain, dozing, no sprint, 78% walk, no regen) are shared.
- **Recovery** is proportional (`gkDrain(rate)` — well fed 100/520 per s, else 100/1400); negative `addGerms(n)` (cooked −6, dried −8) drains all kinds evenly.
- **HUD**: `#b-germs` is a stacked `linear-gradient` of the three kinds; `#gkleg` (9 px legend under the Germs row) lists the nonzero kinds; `#vr-germs` title carries `Belly N% · Chest N% · Wound N%`; alerts are `BELLY GERMS`, `ROUGH GUT`, `CHEST GERMS`, `WOUND GERMS` and the fever row (`GERM/LUNG/WOUND FEVER Ns`), all amber (no crit, no red vignette).
- **skin** (amber) — damp clothes: `wet>=50 && !isRaining()` +0.55/s: rash at 18% (`skinItchOn`, holds until it falls to `GKSK.itchOff` 12), scratch flashes every 12–24 s costing 4 rest, skin fever at 40. Rain (`wet>=60`) drains skin 1.5×; a salve cleans 25 and an herb 6.
- **marsh** (magenta) — mosquito bites (`updateBugs`) add 5 marsh germs each: chills at 12% (`marshChillOn`, holds until `GKM.biteOff` 7) draining warmth 0.35/s and rest 4 every 16–30 s, marsh fever at 40.
- **worms** (green) — raw fish +12, raw meat +10 (raw fish belly 12 + worm 12, raw meat belly 20 + worm 10): `GKWO.eat` 15 → hunger drains ×1.25; `GKWO.pass` 30 → a worm passes every 45–85 s; `GKWO.fever` 42 → **worm fever**; decay weight 0.12 (clear ~8× slower).
- **Decay weights** `GKDECAY` in `gkDrain(n)` (proportional, weighted): belly/chest/wound/marsh 1, skin 1.25, worm 0.12.
- **Fourteen more kinds (`GKEXTRA`, `GKNEW`, `GKFEV`)** — each row `{th, fev, dec, hint, on, tick, rest?}`: `on` is the stage message when `gk[k]>=th`, then `tick` repeats on a 12–24 s timer costing `rest` (default 3) while the stage is on (off below `th*0.6`), `fev` starts `startGermFever(k)` named by `GKFEV` (every one of the fourteen now has a fever, plus worm), `dec` is its clear rate in `gkDec(k)`. `gkStageOn`/`gkTickT` hold per-kind latch + timer.
  - Sources (all tuned so a steady source reaches its stage in ~40–50 s and its fever in ~90–145 s on a clean, well-fed body — the body's own clearing is 0.19/s and used to outrun the weaker sources): `rot` (spoiled food: belly 18 + rot 14; toadstool bad gut: belly 14 + rot 14), `river` (wading `heightAt<-0.05` +0.5/s; `drinkRiver` +3), `foot` (wading +0.5/s; `wet>=50` +0.5/s; `gkStageOn.foot` → walk speed ×0.88 in `updatePlayer`; `th` 15), `smoke` (within 2.0 m of a lit fire +0.55/s), `spore` (`pickupNode` of a `MUSH_KINDS` node +10), `fly` (`nearCompost` 2.6 m +0.55/s; the old poop-pile and pants sources are gone), `tick` (`nearBush` 2.2 m, 13%/s → +4), `tooth` (eat berries +4 / fruit +5 / leafy greens `GREENS>=12` scrubs 5 via `subGK`; `th` 12, `fev` 30), `crowd` (night, per band member within 2.6 m +0.5/s up to 2), `night` (night and not `nearFire` +0.5/s; stage drains warmth 0.2/s), `hide` (`loadRack` +10, `cookAtFire` +6), `leech` (wading 3%/s → +12; stage drains HP 0.04/s floored at 1; `pullLeech()` via a prompt "Pull the leech off your leg" while `gk.leech>=10`), `chaff` (`harvestPlot` +12), `slime` (speared fish +10).
  - `subGK(kind,n)` is targeted cleaning (herbs → wound 12, skin 6; salve → wound 25, skin 25); `addGerms(-N)` still calls `gkDrain` (weighted, all kinds).
  - HUD legend shows the five heaviest nonzero kinds + "+N more"; the hover title lists all 20. Alerts: one generated row per new kind pushed into `ALERTS` (flag-based, amber). New kinds appear in `inventory` germ-load line automatically; `gkSave()` writes all kinds in the save + `systems().ail.gk`; `gkZero()` builds all 20; `setGermKinds(b,c,w,sk,ma,wo,extra)` takes an optional `{kind:value}` object for the rest.
- **HUD** legend/title/gradient loop over `GKINDS`/`GCOL`/`GCOLT`; alerts `SKIN GERMS` (flag), `MARSH GERMS` (flag), `WORMS`, plus `SKIN FEVER`/`MARSH FEVER` via `fevName()`.
- Save: `ail.gk {belly, chest, wound, skin, marsh, worm}` + `ail.gfk`; an old save without `gk` puts the whole `vitals.germs` in belly. Hooks: `__ancient.setGermKinds(b,c,w,sk,ma,wo)`, `__ancient.germs()` → `{total, belly, chest, wound, skin, marsh, worm, feverKind}`; `setGerms(n)` is belly-only now.
- Verified headless: chest 18 → cough at ~15 s spraying all six band mates +4..+7; wolf +18, boar +14 → 32, `woundAngryOn`, HP held at 50; herb cleaned 12; `setGermKinds(0,0,45)` → `germFeverKind 'wound'` and the row `WOUND FEVER 140s` with no vig; night rain adds 0.5/s chest; drain 90 → 60 keeps the 4:3:2 ratio; save/load/newWorld round-trip.

## Everyone gets germs — coughs spread them

Every band member now carries **germs of their own** (a small violet meter at the right-hand end of each name's row in the band list with its percentage written inside; red ring during a germ fever). They pick them up the same way you do — raw meat +22, raw fish +14, spoiled food +30, toadstools +26, deathcap/fly agaric +12, river water +4 — and cooked food (−6) and dried meat/fish (−8) clean them. At 60% they come down with a **germ fever that no herb cures**: they shiver by the fire, rest drains, health stops healing, and it burns ~140 s, breaking only once their germs fall below 55% (otherwise it flares again).

**Coughing spreads it.** Anyone over 24% germs — you included — coughs every 15–30 s, and each cough sends a pale cloud of droplets over everyone within about 3.8 m, adding germs by how close they stand (`4 + 0.12·(germs−24)` at full strength). Stand near a coughing band mate at the fire and you will breathe it in; cough near them and they will catch it from you. A germ fever leaves you (and them) resistant to fresh cough germs for 7 minutes (`GERM.immune=420`), so an outbreak rolls through the camp and dies down rather than locking everyone at 100%.

Hooks for testing: `__ancient.setBandGerms(i,n)`, `__ancient.coughBand(i)`, `__ancient.cough()`; `__ancient.band()` now reports `need.germs`, `germFever`, `germImmune`.

## The bug family

22 bugs live around you — butterflies, moths, honeybees, bumblebees, dragonflies, grasshoppers, crickets, cicadas, ants, termites, ladybirds, beetles, stag beetles, caterpillars, earthworms, snails, praying mantises, stick insects, dung beetles, flies, mosquitoes and spiders. They come out by day, dusk, night or rain, gather at bushes, compost, deadwood and the river, flutter, hop, crawl, roll, sway or swarm. Walk up and press E to catch one; they go in your pack (most are food — grasshoppers, crickets and cicadas are best; ladybirds are bitter; raw snails, flies and spiders can poison you; bees and spiders can sting when caught) and are recorded in the field guide's new **Bugs** tab (G → Fungi 58 / Bugs 22). Mosquitoes at dusk/night bite unless you stay near a fire.

## The band lives by your rules — and the camp tool rack

Every member of your band now has the same needs you do: food, water, warmth, rest, greens, food poisoning and fever — and they drain at your rates. Rain soaks them, cold nights chill them, fires warm and dry them. When hungry, thirsty, malnourished or sick they walk to the **camp store** and help themselves: the best food on the shelf (cooked, dried, fruit, berries before raw meat; stale or spoiled only when nothing else is left), an **herb** to cure an illness, or **water at the river bank**. When cold or worn out they sit by the nearest burning fire. A member who runs completely dry **collapses** and is carried back to the fire — nobody dies for good. The band list flags it: ⚠ hungry · ⚠ thirsty · ⚠ cold · ⚠ tired · ⚠ malnourished · 🤢 sick · 🤒 fever.

**Tools wear out.** Every tool carries a condition percentage (HUD, pack, store): a stone axe about 45 chops, a spear about 33 thrusts, flint versions half again as long and dropping to their stone tier when they fail, a torch about two nights of light. The camp store has a **tool rack** — the store panel's "Tools for the camp" list lets you give your axe, spear or torch to the band (and take one back when you carry none). Hunters take a spear from the rack — or lash one together from the store's wood, flint and fiber — and hit harder with it; gatherers with an axe chop trees for the store's wood between other chores. Members' tools wear out too and they come back to the store for another. The firekeeper burns a rack torch in the fire when there is no wood, and when you already own a tool, villagers keep up to two spares on the rack.

## Plant and fungus shapes

The stinkhorn and the bamboo fungus now come up out of a white egg sac with a torn collar and unopened eggs beside it: a spongy waisted pale stalk, a pointed olive cap pitted with slime and a bare pale tip, and a ragged white veil hanging under the cap (on the bamboo fungus it hangs almost to the ground as a lacy net). The banana plant is rebuilt as a real *Musa*: a pseudostem of rolled leaf sheaths, eight long arching leaves (curling spine, midrib ribbon, torn edges) and a rolled new leaf at the heart, with a drooping stalk under the crown carrying rings of yellow bananas and the big maroon bud at its tip. White rot spreads a lobed pale mycelial crust over a fallen log with tiered white fan brackets on the top and flanks, mycelial cords, white nodules and white rings in the cut ends.

## Title screen & notes

The game opens on a title screen: **Continue** (when a save exists), **Enter the valley** and **New World**, plus a **Notes & controls →** link. The full how-to-play notes live on their own page, `notes.html` (controls, your band, your body, food/rot/compost, the 58-species fungus guide, fruit trees and the open world), with a back button to the game.

## Run it

Just open `index.html` in a browser (everything is self-contained; `three.min.js`
lives beside it). To serve it locally:

    python3 -m http.server 57701 --bind 127.0.0.1

then open http://127.0.0.1:57701/index.html in a browser.

## Single-file build

`ancient-life-sandbox.html` is the whole game in one standalone file — Three.js is inlined,
so you can copy that single file anywhere and double-click it (no server, no other files).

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
| X | sit / stand |
| B | fart — makes gas; by a fire or at 100% gas your butt catches fire (B again to drop and roll, or run into the river) |
| Y | cycle crop for new farm patches |
| P | pause / resume (Esc or Enter also resumes) |
| H | toggle fullscreen |
| Esc | close menus |

**Farts, gas and a burning butt** — press **B** (or the Fart button on touch screens): a synthesized
fart (Web Audio, a fresh one every time) and a puff of yellow-green gas from behind your backside;
a **Gas** bar appears in the left column while it lasts (decays ~2%/s). Fart within 5 m of a lit
campfire, or keep going until the gas reaches 100%, and **your butt catches fire**: your own gas
ignites, the nearest fire flares up (+8 fuel), flames lick your backside, and you burn 2.5 health/s
for up to 6.5 s. Put it out by running into the river, or press B again to drop and roll. Burning
to death shows "Your own gas caught fire — you burned to death."

## What is in the game

- **Endless world** — terrain chunks stream in as you walk; the Yellow River always runs nearby.
- **Band of six** — gatherers, hunters, a firekeeper and a child; they work, eat, talk, grow up, and travellers can be invited in with food.
- **Camp building** — campfires, huts, farm patches (millet, wheat, rice, gourd, beans), camp store baskets, drying rack, woodpile.
- **Crafting** — stone axe, spear, torch, waterskin, plus villagers who craft structures and tools from the camp store's surplus.
- **Tribes** — one tribe per campfire. Found a new tribe at any lit, unclaimed campfire; its settlers keep their own hearth and their own camp store.
- **Farming, foraging and fishing** — berries, reeds, bamboo, lotus, herbs, mushrooms of many kinds, fish, deer, boar, rabbits, foxes, wolves.
- **Mushrooms** — red fly-agaric clumps, toadstools, chanterelles, shiitake, puffballs, honeycomb morels, glowcaps (they glow at night and grant night eyes), pale death caps, and fairy rings. Each grows where it does in life: under trees, on the riverbank, or in open grass.
- **Weather & seasons of the day** — rain, storms, night frost, campfire warmth, and a save that keeps your camp across restarts.
- **Your goal** — a chain of guiding objectives on the HUD (first axe, waterskin, farm patches, camp store, a bigger band, a second tribe, Day 3, thriving with three tribes, a silk cloth, and finally living a whole year); progress is saved.
- **Strong warnings** — low vitals turn their HUD bars red and pulsing, stack persistent alert banners at the top of the screen, glow the screen edges red when you are in real danger, and trigger urgent spoken-style flashes when you start losing health.
- **Crafting progression, tiers & blueprints** — tools upgrade in tiers (Stone Axe → Flint Axe, Spear → Flint Spear, Waterskin → Big Waterskin with 5 sips); blueprints unlock new recipes (Flint knapping, Tanning, Drying food, Herbalism, Snaring) and are discovered by playing — carrying flint, holding hides, cooking, picking herbs, reaching Hunting 2, or reading the old pictographs.
- **Layered needs** — beyond Food/Water/Warmth you now have **Greens** (a varied diet of berries, vegetables, herbs and mushrooms; without it you cannot heal) and **Rest** (sitting by a fire or sleeping in a hut; exhausted legs slow you and stop you sprinting).
- **Fruit trees (32 species)** — 15 orchard trees in the first wave (apple, pear, orange, lemon, peach, apricot, cherry, kiwi, mulberry, avocado, banana, coconut palm, walnut, chestnut, peanut) plus 17 more: mango, lychee, fig, plum, pomegranate, persimmon, jujube, olive, almond trees and grape, strawberry, honeydew, watermelon, pineapple, lettuce, tomato and hazelnut plants. E picks, trees refruit, fruit is food.
- **Fruit trees** — 15 species (apple, pear, orange, lemon, peach, apricot, cherry, kiwi, mulberry, avocado, banana, coconut palm, walnut, chestnut, peanut): an orchard ring around camp plus wild trees in every chunk, picked by habitat. E picks all ripe fruit; trees refruit over time, can be chopped for wood, and every fruit is edible food that spoils, gifts and stores like the rest.
- **Pack rot** — leave spoiled food in your pack and rot pressure builds; when it brims over, 2 spoiled food turn into a rot fungus (fuzzy rot most often) and the rest of your food spoils ~2× faster. Clear the spoiled food (compost heap) and the rot fades.
- **Lichens & wood-rot fungi** — crust, leaf and beard lichens (edible, beard lichen cools a fever) and four rot fungi on fallen logs (white rot, brown rot, fuzzy rot, slime mould) that go into the compost heap for +2 compost each; the field guide now lists 58 species in sixteen family groups.
- **36 more mushrooms — every mushroom you can find** — the field guide's mushroom family grows to 51 species: boletes (porcini, bay bolete, slippery jack), russulas and milk caps, woodland pickers (matsutake, blewit, amethyst deceiver, hedgehog, horn of plenty), honey clusters (honey fungus, enoki, tea-tree mushroom, maitake), earthstars & earthballs, stinkhorns (stinkhorn, bamboo fungus with its lacy skirt), coral & cauliflower fungi, jellies (snow ear, witches' butter, orange peel), inkcaps (shaggy mane, common inkcap), the tricksters (jack-o'-lantern, false morel, roll-rim, sulfur tuft, webcap — poisonous; magic mushroom — visions), and more brackets (turkey tail, reishi, dryad's saddle, beefsteak) plus the panther cap. Each has its own model and habitat; edibles feed you (matsutake +30, reishi +12 health & cools fever, turkey tail +8 health), poison kinds risk food poisoning, inkcaps spoil in about a minute.
- **Fungus family** — 15 mushrooms and toadstools across four families (field mushrooms, chanterelles, morels, puffballs, shiitakes, glowcaps, death caps + oyster mushrooms, chicken of the woods, wood ear, lion's mane, fly agaric and truffles). Press **G** for the field guide: it records each species you pick with its habitat and effect. Spores scatter after a pick and the bloom event flushes every fungus; lore-friendly uses (lion's mane cools fever, truffle boosts a bond, fly agaric poisons).
- **Compost heap** — spoiled food is not waste: build a Compost Heap (blueprint *Composting*, 4 spoiled food + 1 wood), fork spoiled food in, and every item rots into 1 compost. Spread compost on a farm plot (E) for 35% faster growth and +2 on its next harvest.
- **Food spoils** — every food has its own shelf life of **1 to 4 days** (berries 2 days, raw meat 1.8, cooked 2.3, apples 2.3, walnuts 3.2, millet 3.4, seeds 4) with the days shown in the inventory beside the freshness %, and a freshness % in the store (fast in Summer and beside a fire, slow in Winter and in rain). Spoiled food turns into `spoiled food`, still edible at a price.
- **Risk-reward ailments** — raw meat/fish, spoiled food and poisonous mushrooms can give you **food poisoning** (drains health until cured) and fevers come from the cold; herbs, the Healing Salve recipe and sleeping it off cure them.
- **Active nights** — wolves see you from much further at night and pack events bring them close; the firelight keeps them off you (stay within ~7 m of a lit fire) and burning torches help.
- **Elements & physics** — wind strength and direction shift (driving clouds, rain and wind-chill, feeding fires and leaning flames), rain soaks you until a fire dries you out, wet fuel burns faster, storms throw lightning that splits a tree into flame, and rivers can be fished out for a while.
- **Living ecosystem** — deer, rabbits and foxes breed over time, wolves move on when prey runs out, fish stocks deplete and recover, and mushrooms bloom after rain.
- **Dynamic events** — herds, bumper berries, mushroom blooms, fish runs, storm fronts, fog banks, travellers and night wolf packs arrive every couple of minutes.
- **Seasons** — 4-day seasons: Spring (mild, wet, fast regrowth), Summer (warm nights, fast thirst and spoilage, storms), Autumn (heavy harvests, good keeping), Winter (hard cold, scarce wild food, hungry fires).
- **Points of interest** — standing stones, old hearths, bone middens and painted rocks are generated with the world: search them for loot, skill experience and blueprints.
- **Base automation** — drying racks turn raw meat and fish into long-keeping dried food, rabbit snares catch meat while you are away, the band cooks raw food at the camp fire into the store, and the firekeeper keeps the hearth alive.
- **Skill mastery** — Foraging, Hunting, Crafting, Farming and Fire-keeping gain xp from what you do and level up to 5, changing yields, damage, material refunds, growth and fire burn (see Skills in the Inventory).
- **Menus & the keyboard** — Esc closes any menu, and C / I / E close the menu they opened, so menus never trap the keyboard (movement pauses while a menu is open). In fullscreen a tap of Esc also stays in fullscreen and just closes menus — hold Esc ~2 s to leave fullscreen, or press H.
- **Pause** — P freezes the whole world (band, animals, weather, fires, vitals) and saves; resume with P, Esc, Enter or the Resume button.

## Notes

- Saves live in the browser's localStorage (per-origin).
- `window.__ancient` exposes read/inspect hooks used for testing.

## Entry gate (one-time, shared with the hub)

`index.html` (and the standalone `ancient-life-sandbox.html`, which is built from it) opens with a
one-time entry gate: player name, birthdate, parent/guardian's Gmail when under 13, the Valley
Policies tick → a 6-digit seal code shown on the slip → in. It reads/writes the same `localStorage`
card as the hub (`sandbox-hub-card-v1` = `{accounts:{…}, session}`), so on GitHub Pages (one origin
for the hub and every sandbox) entering on any of them signs you in everywhere; entering once is
remembered forever in that browser. `window.__gate.status()` is `'passed'` or `'pending'`,
`window.__gate.state()` / `.cards()` expose the card, and `window.__gatePass()` is called on pass if
the page defines it. The header block `<!-- sandbox-gate:start --> … <!-- sandbox-gate:end -->` sits
right after `<meta charset>` so its capture-phase key blocker is registered before any game script —
the game hears nothing while the gate is up. The gate was verified in the CDP harness (keys
blocked while gated, pass → game starts, reload stays entered) and the top-level verify.py seeds a
card (`enter()`) before its checks.

## Giving to Ai

Ai the healer had only "Talk to Ai · Healer" on E, so there was no way to hand her anything. Her chat
window now has a `🎁 Give` button (`#aiGive` in `.aibar`): it closes the chat and calls `openGift(ai)`
— the normal gift picker (Food/Materials groups, millet included) → `giveGift(ai, k)`. `giveGift`
gained a Healer thank-you line and `Healer:'herb'` in the back-gift map (guarded so an unknown role
never writes a bogus `pack[undefined]` key); the gift dialog's "Just talk" button still returns to
her chat.

## The band eats again (starvation with a full store)

Two reach/logic bugs starved the band while the camp store was full (reported day 95, band of 13):

- **Store errands walked to per-index spots outside the eating reach.** `memberNeedErrand` and the gatherer/hunter
  deposit walks used `STORE.x+(i-2)*0.7, STORE.z+1.2` (deposit: `(i-0.5)*0.9` / `(i-3)*0.9`). Only indexes 0-5 land
  inside the 2.5 m (deposit 2.7 m) zone; member #6 (`Ai`) was at 3.05 m. From #7 up they walked to their target,
  stopped 0.5 m short of it, never came within `sd<=2.5`, and looped "going to the camp store for berries" forever
  while hunger fell to 0. Now `storeSpot(i, r)` puts everyone on a tight golden-angle ring (two alternating radii,
  r+0.35) around the basket, well inside reach (`storeSpot`: gatherer deposit 1.45, hunter 1.6, herb 1.2, food 1.4,
  tools 1.5). Same fix for the deposit walks so member #7+ can hand goods over.
- **"Too weak — resting by the fire" pre-empted eating.** `if(m.hp<8)` sat the member down before any hunger/thirst
  errand; hp regen needs `hunger>50`, so a weak member (hp<8) could never eat, hunger hit 0, hp fell, collapse,
  recover to hunger 45, repeat. Now the weak-rest branch is skipped while `hunger<42 || greens<30 || thirst<42`:
  they eat/drink first, then rest and heal.
- **Spoiled food no longer piles up in the basket.** Store spoilage did `store.spoiled += n` forever (251 on day 95,
  counted as food by `storeFood()`). In `updateSpoilage` the store's `spoiled` now rots away: `dt*(0.25+spoiled*0.004)`
  per second, 6 rotted → 1 `compost` in the store.

Verified by loading the user's real day-95 save in the harness and stepping `updateBand(0.05)` 900×: before, six
members sat at 4.6-6.7 m from the basket "going to the camp store" while hunger fell 22→15 and Yan/Ming collapsed
at the fire; after, all 13 eat (berries 22→15→17), Yan hp 0.7→5.4 and Ming 7.3→11.9 recovering by the fire, hunger
restored to 51-98, no collapses, errs [].

## The wolf den

A landmark out on the high ground (~68 m from camp, at 67, -21.8 on the standard valley): an earthen mound with a
dark mouth facing the camp, rim stones, bones, a skull and paw prints, and a **wolf cub** playing at its front.

- `spawnDen(saved)` builds it (`findDenSpot()` scans rings 44–72 m for the best high, dry, open spot; the position is
  saved so it stays put across loads). Trees and POIs keep 5.5 m / 9 m clear (`genChunkTrees`, `genChunkPOI`), the den
  pushes an obstacle r=2.5. Called from `begin()`, `newWorld()`, `loadGame()` (save field `den:{x,z,blocked,blockedUntil,pup}`).
- **The cub**: `DEN.pup`, a wild young wolf (0.45 scale) that `updateWolf` keeps calm by day (`calmT` refresh) and
  wandering round the den. The existing "Offer berries to the wolf (young) — trust 0/3" prompt tames it (3 berries →
  dog, grows up like any young pet). Its trust is saved (`den.pup.trust`).
- **Block the wolf den · 4 stone, 2 wood** (prompt within 4.6 m, `blockDen()`): spends the goods, `DEN.blocked=true`,
  `blockedUntil=worldT+3*DAY_LEN` (600 s), shows the stone-and-timber block mesh over the mouth, drives off every
  wild wolf (the pack bolts, cub included unless tamed), and the night `wolves` event is skipped while blocked
  (`ok:()=>!(DEN&&DEN.blocked)`). While blocked the prompt reads "…the pack digs it open in about N h".
- `reopenDen()` runs from the world tick once `worldT>blockedUntil`: chronicle + a flash when you're within 64 m —
  the pack digs it out and the night wolves event returns. The event line now reads "🐺 Wolves howl down from their den…".
- Hooks: `__ancient.den()` ({x,z,blocked,blockedUntil,blockShown,pup}) and `__ancient.blockDen()`.

Verified headless: den at (67,-21.8) h 8.78, 68 m from camp; prompt → block (stone 6→2, wood 5→3, wolves 0 alive,
event ok false); blocked prompt "72 h"; `updateWorld` tick after blockedUntil → reopened, event ok true → run adds
2 wolves; fresh den pup → 3 berry offers → "🐕 The wolf is tame now — Fang will live at your fire" (pets list, young);
save/load round-trips blocked state and pup trust (1); the real day-95 save loads with the den and the prompt; errs [].

## Band size cap raised to 16

`const BAND_MAX=16` (next to `DAY_LEN`) replaces the hard-coded 12 in all four places: the travellers event
(`ok:()=>band.length<BAND_MAX&&strangers.length<2`), `spawnWanderer()` (`band.length>=BAND_MAX` → null),
`inviteStranger()` ("Your band is already 16 strong.") and the Thrive goal (`'Thrive — 3 tribes, 16 in your band, 25 food…'`,
`Math.min(BAND_MAX,band.length)`, max `3+BAND_MAX+25` = 44). Everything else already scales with band size:
`bandSeatAngle` uses `Math.max(6,band.length)`, store rings are `storeSpot(i,r)` golden-angle, the band panel prints
`alive/band.length`, and WANDER_NAMES holds 42 names. Verified headless: grew the band 7→16 (9 travellers invited,
`spawnWanderer()` then returns null), goal label "16/16 band"; 45 s `updateBand` sim with 16 members and a stocked
store → no collapses, everyone ate (cooked 45→29), errs [].

## The heart — ECG monitor, rhythms and CPR

A small ECG monitor sits under the map (`#ecgpanel`, 198 px): a live trace, the rhythm name (`♥ ECG · Sinus`) and
bpm, with a one-line caption. Seven rhythms (same waveform engine as the voxel sandbox's ECG): sinus, bradycardia,
tachycardia, PVCs, VTach, VFib, asystole. `updateHeart(dt)` runs every world tick: your heart rate is 64 at rest,
~84 walking, ~134 running, and shifts with fever, poison, cold, fear, low health and sitting; the rhythm is bpm ≥ 128
tachycardia, ≤ 54 bradycardia, health < 26 PVCs, health < 10 VT.

When health hits 0 `die(cause)` starts a **cardiac arrest** if a band member (not down, not the child) is within 22 m
(Ai preferred): the death card reads "Your heart has stopped", the trace runs VFib → asystole, and that member runs to
you and does chest compressions (8, 0.4 s apart, 24 s window). Success revives you at 26 health; otherwise the normal
death screen (`finishDeath`) appears. A band member who collapses (`collapseMember` / `hurtMember`) gets `m.arrest`
and a prompt **"CPR NAME — chest compressions (0/8)"** (E, 0.3 s apart): 8 compressions restart their heart; without
CPR they come round at the end of the 24 s timer, weak. While an arrested member is within 4.6 m the monitor traces
them. Hooks: `__ancient.heart()`, `__ancient.cpr(name)`; `resetHeart()` on begin/newWorld/loadGame/respawn.

## Iron — ore in the hills, smelting and iron tools

**Iron ore** (`ironOre`, ⛰️) sits in rust-brown boulders on high ground: `makeNodeSet({kind:'ironore', store:'ironOre', n:14, … ok: h>6 …})`
— 14 in the home valley, 22% as many per generated chunk, respawn 150 s. Prompt "Mine iron ore (+1)"; `pickupNode` refuses a
stone axe (needs flint tier or better). Carrying ore discovers the **Iron smelting** blueprint (`smelting`), which unlocks
**Smelt Iron** (2 ore + 2 wood at a lit fire → 1 iron), the **Iron Axe** (tier 3, needs a Flint Axe: chop gives 2 wood + 40%
for another; wear 1.1/chop) and the **Iron Spear** (tier 3, needs a Flint Spear: 5 damage a thrust; wear 1.6). `TIER_NAME`
gained the tier-3 names, `wearTool` steps 3 → 2 → 1 → gone, and the goal list has a new "Mine iron ore in the hills and smelt
iron at a lit fire" step before the silk goal. Trade values: ore 3, iron 12.

