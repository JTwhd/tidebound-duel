# Tidebound Duel

[![make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/JTwhd/tidebound-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/JTwhd/tidebound-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

Entered in the make.fun bounty [Make the best card game](https://make.fun/bounty/best-card-game-20261218-0000).

A complete, original card duel for the desktop browser: you are the Lantern-Keeper of the
last harbour light, and Captain Vess — the drowned admiral — has come back from the deep
to claim it. First duelist to fall to 0 HP loses the tide.

![Title screen](screenshots/1-title.jpg)

## Play it

Open `game/index.html` in any desktop browser. That is the whole install: one static
file, fully offline, zero external requests, no build step, no libraries.

## How it plays

- Both duelists start at **30 HP** with a shuffled 26-card deck and a 5-card hand.
- Each turn you get **3 energy** (lantern-light) and draw 1 card. Cards cost 0–3 energy;
  unspent energy is lost when you end your turn.
- Twelve original card types across four families:
  - **Attack** — Lantern Spark, Gale Cut, Harpoon Throw, Wavebreaker, Tide Siphon
    (damage, and one drain that heals you as it hits).
  - **Guard** — Plank Guard and Harbour Aegis raise a shield that soaks damage first.
  - **Mend** — Warm Broth and First Dawn restore HP (never past 30).
  - **Trick** — Star Chart draws, Signal Flare surges energy, Riptide hits and draws.
- **Momentum:** chain 3 cards in a single turn and the lantern flares for +1 energy,
  once per turn — cheap cards become fuel for one more play.
- Captain Vess is a heuristic AI: she takes lethal when she sees it, shields and mends
  harder at low HP, and the game telegraphs her heaviest possible blow before your turn
  so you can decide whether to shield up or race her down.
- Empty decks reshuffle their discard pile, so a duel always reaches a finish; a typical
  game runs 6–9 rounds.

## Controls

- **Mouse:** click a card to play it, click END TURN to pass.
- **Keyboard:** `1`–`7` play the card in that slot, `E` end turn, `R` restart,
  `M` mute, `Enter` to start / duel again.
- Sound is synthesised live with WebAudio (hits, shields, heals, win/lose stingers);
  the drifting ember-and-star background is a small canvas animation. No audio or image
  files are loaded.

## Screenshots

Real renders of the game itself (the `?scene=` parameter presents each genuine game
state — title, mid-duel, victory, defeat — for capture):

| File | Shows |
| --- | --- |
| `screenshots/1-title.jpg` | Title screen with the rules |
| `screenshots/2-battle.jpg` | Mid-duel: both hands, HP bars, shields, energy, battle log |
| `screenshots/3-win.jpg` | Victory screen with duel statistics |
| `screenshots/4-lose.jpg` | Defeat screen with duel statistics |

![Mid-duel](screenshots/2-battle.jpg)

## Repository layout

- `game/index.html` — the entire game (markup, styles, logic, sound, background).
- `main.ts` — the entry program: copies `game/` and `screenshots/` to the output
  directory (`/output`, or `MAKEFUN_OUTPUT_DIR` locally) and writes `dossier.json`
  with the vendored make.fun library under the scorer's caps, printing every refusal
  reason if the entry would be rejected.
- `vendor/makefun-game.ts` — the make.fun game library, copied byte-for-byte from the
  official kit (not my code; see its header).
- `screenshots/` — the four renders above.
- `LICENSE` — MIT.

Run the entry program locally with Node 22.18 or later:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`. The vendored `vendor/makefun-game.ts` remains under its own terms
as stated in that file.
