# Azul Scoring Calculator

Visual Azul wall scoring calculator, published with GitHub Pages.

- `index.html` — the whole site (no build step)

One board, tracked from a fresh game:

- Each round, click the tiles you move to the wall (any order; they
  are scored top-to-bottom, as in the real game), mark that round's
  floor line, and tap **End Round**. Placement points are added, the
  floor penalty is deducted (never below 0, the starting-player marker
  counts as a floor tile), and the score carries into the next round.
- End-game bonuses (+2 per complete row, +7 per complete column, +10
  per complete color) are **not** in the running score. Tap **End
  Game** and the current round is finalized first (its floor-line
  minus points deducted and cleared), then the bonuses are calculated
  and added once, with the complete-row tiebreak shown. If no row is complete yet, it warns that a real game
  would not have ended and asks you to tap again to end anyway.
- After End Game the board locks; **Reopen Game** removes the bonuses
  so you can make corrections. Undo reopens the last completed round,
  and removing a tile from an earlier round re-simulates the whole
  game so later rounds stay exact.

**New Game** asks how many players' scores you want to track on this
device (1–4) — each gets a tab at the top with their own board, rounds,
and score, so one device can track several players or just you.

Both board sides are supported: switch between **Standard** and
**Variability** (the gray side) in the ⋮ menu. In Variability mode
the wall starts blank — tap a space and choose its color from those
still available (a color may not repeat in its row or vertical line,
per the rulebook variant). Switching sides starts a new game. The boards are
saved in the browser (localStorage) on each device.
