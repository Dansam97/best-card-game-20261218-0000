# Ember Sigils

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/Dansam97/best-card-game-20261218-0000/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/Dansam97/best-card-game-20261218-0000/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**Ember Sigils** is an original lane-duel card game. Three lanes, twenty life,
and one Warden standing between you and the dawn.

Each round your energy grows by 1 (up to 8). Summon creatures from a 24-card
deck of four sigils — 🔥 Ember burns the Warden on summon, 🌊 Tide draws cards,
🌿 Thorn mends your life, ✨ Star strikes hard — into the Ember, Tide and Star
lanes, paying each card's blue cost. End your turn and the Warden answers with
its own summons, choosing lanes where it wins the clash or slips damage past
your guard. Then every lane clashes: cards deal their ⚔ attack to the card
opposite, and any unblocked attack wounds the duelist behind it. Reduce the
Warden from 20 ❤ to zero before your own life — or your deck — runs out.

- Title screen with full how-to-play, a readable table (both hands, costs,
  attack/health, life totals, energy, deck counts), and victory/defeat screens.
- Mouse (click card, click lane) and keyboard (1–7 pick, Q/W/E summon,
  Space end turn, Esc cancel, M mute, R rematch).
- Synthesized WebAudio sound effects; no audio files, no network, no build
  step — plain static files under `game/`.

## Run it

Open `game/index.html` in desktop Chrome, or serve the folder:

```sh
python3 -m http.server 8080 --directory game
# then visit http://localhost:8080
```

Hand the entry in (copies `game/` + `screenshots/` to the output directory and
writes `dossier.json` via the vendored kit library):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=p62m1pd8&utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
