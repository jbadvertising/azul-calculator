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
  Game** and they are calculated and added once, with the complete-row
  tiebreak shown. If no row is complete yet, it warns that a real game
  would not have ended and asks you to tap again to end anyway.
- After End Game the board locks; **Reopen Game** removes the bonuses
  so you can make corrections. Undo reopens the last completed round,
  and removing a tile from an earlier round re-simulates the whole
  game so later rounds stay exact.

Colored wall side only; the gray variant is not modeled. The board is
saved in the browser (localStorage) on each device.
