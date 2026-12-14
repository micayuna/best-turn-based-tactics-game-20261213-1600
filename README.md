# Garuda Tactics — Flanking, Zone of Control & Shrine Seize: Threat Overlay, Elites, 4 Island Maps, Boss Finale

[![make.fun](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
[![make.fun rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/micayuna/best-turn-based-tactics-game-20261213-1600/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard)
[![make.fun reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/micayuna/best-turn-based-tactics-game-20261213-1600/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)

A turn-based tactics game across the Nusantara seas. Command a six-hero Garuda
warband against pirate crews on a 12×9 grid of sawah terraces, palm forest,
candi temples and smoking volcanoes: **FLANK** pirates by pincering them with
two heroes for +30% damage, respect their **ZONE OF CONTROL** or eat an
opportunity attack when you slip away, read the red **THREAT OVERLAY** before
you commit, hunt crowned **★ ELITE** pirates for bonus loot, and **SEIZE the
⛩ shrine** to give your whole team +2 ATK — then take the fortress or face
the Kapten Perompak in the boss finale.

![Cover battle](screenshots/1-cover-battle.jpg)

## How to play

- **Goal:** defeat every pirate — or SEIZE their fortress for an instant win — on each of the
  4 campaign maps (Pulau Rempah, Selat Naga, Gunung Api, Benteng Terakhir).
- **⚔ Flanking:** a defender orthogonally adjacent to 2+ units of the
  attacker's side takes +30% damage. The forecast shows a red
  "⚔ FLANK +30%" badge when your pincer is set — and pirates flank you back,
  including on counterattacks.
- **⚠ Zone of Control + opportunity attacks:** pink ⚠ tiles beside a pirate
  are their Zone of Control. Moving *out* of one provokes an opportunity
  attack (half their ATK minus your DEF, 75% to hit) that doesn't spend
  their turn. The same rule bites pirates leaving a hero's ZoC.
- **👁 Threat overlay:** toggle with the top-bar button or `T`. Red
  diagonal tiles are everywhere pirates could strike next turn (move +
  range); ZoC tiles burn deeper pink.
- **★ Elites:** the strongest pirates wear a gold crown — +50% HP, +2 ATK,
  gold HP bar — and drop +100 gold / +150 score when slain.
- **⛩ Shrine seize:** end a hero's move on the golden candi shrine (one per
  map) to seize it: whole team +2 ATK for 3 turns, the hero heals +6 and
  you gain +60 gold. The shrine turns radiant gold.
- **Mouse:** click a hero to see filled blue movement tiles and filled red
  attack tiles, click a blue tile to move, click a red pirate for the attack
  forecast (damage, hit %, terrain cover, flank, counterattack) with a
  target line, then ATTACK or Cancel.
- **Skills + COMBO gauge:** every class has a skill (3-turn cooldown) —
  Garuda Cry, Piercing Thrust, Arrow Rain, Cavalry Charge, Cannon Blast, Mass
  Heal. Dealing/taking damage fills the combo gauge; at 100% the next skill
  is EMPOWERED (+damage/healing) and ignores cooldown.
- **Cover matters:** palm forest/candi/shrine +2 DEF & evade, hill/flooded
  sawah +1, fortress +3 — shown in the forecast before you commit. Water and
  volcano rock block movement; villages give gold/healing, seizing the
  fortress wins the map.
- **Keyboard:** arrows/WASD move the cursor, Enter selects/confirms, Tab jumps
  to the next hero, Space ends the turn, U undoes a move, T toggles the
  threat overlay, Esc cancels.
- Heroes gain XP, level up, and carry gold/score across the campaign. Win with
  more heroes standing for up to 3 stars.

## Features

- **Flanking (+30% pincer damage), Zone of Control with opportunity attacks,
  toggleable threat overlay, crowned ★ elite pirates with bonus loot, and a
  seizable ⛩ shrine that buffs the whole team** — all fully simulated, for
  both sides
- 12×9 grid tactics with BFS movement ranges, attack ranges, initiative turn
  order panel, and animated enemy AI that advances and strikes back
- 6 hero classes (Garuda Panglima, Tombak, Pemanah, Kavaleri, Meriam, Tabib)
  vs 5 pirate classes including the Kapten Perompak boss — every figure drawn
  in detail from code (wings, horse, cannon, bow, staff, tricorn hat…)
- 12 terrain types, each drawn dense (sawah terraces, flooded sawah, palm
  forest, candi temple, golden shrine, smoking volcano, stilt villages,
  fortress, river boats) with defense/evade/movement effects shown in the HUD
- Attack forecast with cover + flank + counterattack, 6 skills with
  cooldowns, combo gauge with empowered casts, stun and buffs
- Capture system, objective tracker, battle log, undo move, pause, help
- 4-map campaign with map select, XP levels, gold, score, 1–3 star victories
- Procedural WebAudio sound effects and a gamelan-flavoured music loop (mutable)
- Full mouse + keyboard control; deterministic screenshot scenes via `?shot=1..4`

## Structure

- `game/index.html` — the whole game, one static file, no external assets or network
- `screenshots/` — 4 screenshots rendered from the game itself
- `main.ts` — copies `game/` and `screenshots/` to the output directory and
  writes `dossier.json` via `vendor/makefun-game.ts`

Open `game/index.html` in desktop Chrome to play. MIT licensed.
