# Garuda Tactics — Cover, Counterattacks & Fortress Seize: 4 Island Maps, 6 Classes, Combo Skills, Boss Finale

[![make.fun](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
[![make.fun rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/micayuna/best-turn-based-tactics-game-20261213-1600/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard)
[![make.fun reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/micayuna/best-turn-based-tactics-game-20261213-1600/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)

A turn-based tactics game across the Nusantara seas. Command a six-hero Garuda
warband against pirate crews on a 12×9 grid of sawah terraces, palm forest,
candi temples and smoking volcanoes: use terrain COVER to blunt damage, read
the attack forecast (damage, hit %, cover, COUNTERATTACK), fill the COMBO
gauge to cast empowered skills, SEIZE the fortress to win instantly, level up
between maps, and face the Kapten Perompak in the boss finale.

![Cover battle](screenshots/1-cover-battle.jpg)

## How to play

- **Goal:** defeat every pirate — or SEIZE their fortress for an instant win — on each of the
  4 campaign maps (Pulau Rempah, Selat Naga, Gunung Api, Benteng Terakhir).
- **Mouse:** click a hero to see filled blue movement tiles and filled red
  attack tiles, click a blue tile to move, click a red pirate for the attack
  forecast (damage, hit %, terrain cover, counterattack) with a target line,
  then ATTACK or Cancel.
- **Skills + COMBO gauge:** every class has a skill (3-turn cooldown) —
  Garuda Cry, Piercing Thrust, Arrow Rain, Cavalry Charge, Cannon Blast, Mass
  Heal. Dealing/taking damage fills the combo gauge; at 100% the next skill
  is EMPOWERED (+damage/healing) and ignores cooldown.
- **Cover matters:** palm forest/candi +2 DEF & evade, hill/flooded sawah
  +1, fortress +3 — shown in the forecast before you commit. Water and
  volcano rock block movement; villages give gold/healing, seizing the
  fortress wins the map.
- **Keyboard:** arrows/WASD move the cursor, Enter selects/confirms, Tab jumps
  to the next hero, Space ends the turn, U undoes a move, Esc cancels.
- Heroes gain XP, level up, and carry gold/score across the campaign. Win with
  more heroes standing for up to 3 stars.

## Features

- 12×9 grid tactics with BFS movement ranges, attack ranges, initiative turn
  order panel, and animated enemy AI that advances and strikes back
- 6 hero classes (Garuda Panglima, Tombak, Pemanah, Kavaleri, Meriam, Tabib)
  vs 5 pirate classes including the Kapten Perompak boss — every figure drawn
  in detail from code (wings, horse, cannon, bow, staff, tricorn hat…)
- 11 terrain types, each drawn dense (sawah terraces, flooded sawah, palm
  forest, candi temple, smoking volcano, stilt villages, fortress, river boats)
  with defense/evade/movement effects shown in the HUD
- Attack forecast with cover + counterattack, 6 skills with cooldowns,
  combo gauge with empowered casts, stun and buffs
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
