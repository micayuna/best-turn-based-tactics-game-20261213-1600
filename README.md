# Garuda Tactics v7 — Clean Battle HUD, 12 Classes, 36 Skills, 12 Maps, LETHAL Forecast, Shop & Recruit, Boss Rush

[![make.fun](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
[![make.fun rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/micayuna/best-turn-based-tactics-game-20261213-1600/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard)
[![make.fun reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/micayuna/best-turn-based-tactics-game-20261213-1600/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)

**THE RULE: FLANK +30% DMG · SHRINE +2 ATK TEAM · RED ARROWS = PIRATE INTENT · ZoC = FREE HIT**

Turn-based grid tactics across the Nusantara seas. Pick a squad of 6 from
**12 hero classes** (Garuda Panglima, Tombak, Pemanah, Kavaleri, Meriam,
Tabib, Keris Bayangan, Dalang Bayang, Pawang Hujan, Pendekar Silat, Juru
Api, Penjala Jaring), each with **3 working skills (36 total)**, and fight
**13 pirate kinds and 3 bosses** across **12 campaign maps** with varied
objectives (rout, seize fort, seize shrine, defeat boss, survive) and
**6 map events** (ambush, arrow rain, storm, festival, eruption, tide).

![Cover battle](screenshots/1-cover-battle.jpg)
![Campaign maps](screenshots/2-campaign-maps.jpg)
![Roster classes](screenshots/3-roster-classes.jpg)
![Boss finale](screenshots/4-boss-finale.jpg)

## How to play

- **Modes:** Campaign (12 maps in order), Skirmish (random map), Daily Seed
  (same map for everyone today), Boss Rush (3 bosses). **Difficulties:**
  Story / Normal / Legend scale enemy HP and ATK for real.
- **Roster:** click class cards to build a squad of exactly 6; the squad is
  used in every mode. Heroes gain XP and level up between maps.
- **Flanking:** pincer a pirate with 2+ heroes orthogonally adjacent for
  +30% damage — pirates flank you back, including on counterattacks.
- **Zone of Control:** pink tiles beside a pirate are dangerous; moving out
  provokes an opportunity attack (half ATK, 75% hit).
- **Intent arrows + threat overlay:** red dashed arrows show who each pirate
  hunts; the red wash (toggle `T`) shows everywhere they can strike next turn.
- **Shrine seize:** end a move on the golden candi for +2 ATK to the whole
  team for 3 turns. Seize the fortress to win seize-fort maps instantly.
- **Forecast:** giant damage / hit % / crit 12% (x1.5) / flank / cover /
  counterattack before you commit. Terrain cover: forest/candi/shrine +2 DEF.
- **Skills + combo:** 3 skills per class with per-skill cooldowns; dealing
  and taking damage fills the combo gauge — at 100% the next skill is
  EMPOWERED and ignores cooldown.
- **Items:** Potion (+14 HP x3), Tonic (+50 gauge x2), Ward (+10 shield x2).
- **v7 CLEAN battle HUD (rebuilt after v6's cluttered cover):** calm navy
  panels, big plain green grid tiles with one simple decoration each
  (tree / mountain / wave / house), units with a small HP bar above and
  **no stacked name plates**, one small event banner pill at the top of
  the grid, tidy squad sidebar (round portrait + name + HP + HP bar),
  clean unit card (round portrait, big name, stars, role, green HP bar,
  5 big stats ATK/DEF/MOVE/HIT/RNG), clean forecast (giant damage /
  hit % / crit, one flank+cover+counter line, red **LETHAL** badge,
  ATTACK button), tidy item + Wait/Undo row, jumbo orange **END TURN**,
  3 skill cards + orange REKRUT & TOKO card along the bottom, one-line
  synergy strip and one-line footer. No giant banner, no log panel, no
  objective block on the cover. Every v6 feature still works — 33 click
  tests and 50 unit tests pass (`?test=1`), 0 console errors.
- **Shop & recruit:** spend gold on potions/tonics/wards, team jamu heal,
  silat training (+1 team ATK this battle), or recruit a bench hero into the
  last squad slot for the next map.
- **Elites:** crowned pirates (+50% HP, +2 ATK) drop bonus gold/score.
- **Controls:** mouse click hero → blue move tiles / red attack tiles;
  arrow keys, Enter, Tab next hero, W wait, Space end turn, U undo,
  T threat, H help, Esc cancel. Pause, help, mute, battle log, objective tracker.
- Procedural WebAudio effects + gamelan-flavoured loop; all art drawn from
  code, no external assets. Deterministic scenes via `?shot=1..4`, tests via
  `?test=1`.

## Structure

- `game/index.html` — the whole game, one static file
- `screenshots/` — 4 screenshots rendered from the game itself
- `main.ts` — copies `game/` and `screenshots/` to output, writes
  `dossier.json` via `vendor/makefun-game.ts`

Open `game/index.html` in desktop Chrome to play. MIT licensed.
