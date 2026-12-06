# SHRINK RAY! — a word-shrinking game

![make.fun bounty](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)
![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/LiJie2006/shrink-ray-word-game/rank.svg)
![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/LiJie2006/shrink-ray-word-game/reward.svg)

An entry for the make.fun bounty [Build a Word Game People Want to Play](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01).

**The twist:** every word is one letter too long. Your shrink ray deletes exactly one
letter per zap — but the letters left behind must still spell a real English word.
Shrink each word down to 3 letters to clear the round:
`PLANETS → PLANTS → PANTS → ANTS → ANT`.

- 5 themed rounds that climb in difficulty — 🌱 Warm-Up (everyday things) →
  🌿 Nature Trail → 🐾 Animal Kingdom → 🚀 Space & Sky → 🏆 Ray Master Finale
  (7 letters, often one winning first zap). 60 seconds each, 3 lives. A round
  banner, category chip and progress pips always show where you are in the climb.
  There is usually more than one correct path; a word with no valid shrink is a
  dead end — Undo and try another letter.
- Scoring: +100 per shrink, +25 combo bonus per consecutive good zap (with
  floating score popups), +30 rare-letter bonus (J/Q/X/Z/K/V), +200 plus
  5 points per second left on a round clear, and +150 for a PERFECT round
  (no mistakes, no hints). Hints cost 50 points (3 per game) and preview the
  word the suggested zap leaves behind.
- Finish to earn a rank from Ray Rookie to Grand Shrinker, with a per-round
  breakdown, a 🟩/🟥 results grid and a copyable result summary to share.
- Controls: click/tap a letter tile, or type the letter; `U` undo, `H` hint.
  Touch-friendly responsive layout for phone widths. The game page itself
  shows the full rules and controls.

## Play it

The game is one self-contained file with no network requests. Serve `game/` with any
static server and open `index.html`, or just open `game/index.html` in a desktop browser:

```bash
python3 -m http.server 8000 --directory game
# then open http://localhost:8000/
```

## Repository layout

- `game/index.html` — the whole game (HTML + CSS + JS, with an embedded dictionary of
  10,793 common English words, 3–7 letters). No build step, no dependencies.
- `main.ts` — the hand-in program the grader runs: copies `game/` and `screenshots/`
  to the output directory and writes `dossier.json` with the vendored library.
- `vendor/makefun-game.ts` — make.fun's dossier library, unchanged from the bounty kit.
- `screenshots/` — renders of the game: start screen with rules, a round in
  progress (category chip, combo popups, hint preview), and the results card
  with rank, per-round breakdown and shareable summary.

## License

MIT — see `LICENSE`.
