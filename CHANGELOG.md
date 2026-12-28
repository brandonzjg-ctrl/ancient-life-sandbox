# Changelog — Ancient Life Sandbox

A record of what changed in the game (`index.html`). Newest first.
Controls: W A S D walk · Shift run · drag to look · E interact · F strike · C craft ·
I inventory · R eat · T sip · V pee · B poop · X sit · Y crop · P pause · H fullscreen · Esc close.

## 2026-12-27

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
