# Garuda Tactics — 4 Island Maps, 6 Hero Classes, 6 Skills, Boss Finale, 9 Terrains + Turn Order

[![make.fun](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
[![make.fun rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/micayuna/best-turn-based-tactics-game-20261213-1600/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard)
[![make.fun reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/micayuna/best-turn-based-tactics-game-20261213-1600/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)

A turn-based tactics game across the Nusantara seas. Command a six-hero Garuda
warband against pirate crews on a 12×9 grid: move with terrain costs, check the
attack forecast, unleash class skills, capture villages and fortresses, level
up between maps, and face the Kapten Perompak in the boss finale.

![Cover battle](screenshots/1-cover-battle.jpg)

## How to play

- **Goal:** defeat every pirate — or capture their fortress — on each of the
  4 campaign maps (Pulau Rempah, Selat Naga, Gunung Api, Benteng Terakhir).
- **Mouse:** click a hero to see blue movement tiles and red attack rings,
  click a blue tile to move, click a red-ringed pirate for the attack
  forecast (damage, hit %, counter-attack), then ATTACK or Cancel.
- **Skills:** every class has one (3-turn cooldown) — Garuda Cry, Piercing
  Thrust, Arrow Rain, Cavalry Charge, Cannon Blast, Mass Heal.
- **Terrain matters:** forest +2 DEF, hill +1 DEF, fortress +3 DEF, water and
  volcano rock block movement; villages/forts give gold and healing when captured.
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
- 9 terrain types, each drawn (rain forest, volcano, stilt villages, fortress)
  with defense/evade/movement effects shown in the HUD
- Attack forecast with counter-attack, 6 skills with cooldowns, stun and buffs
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
