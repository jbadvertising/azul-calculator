# Azul Scoring Calculator

Visual Azul wall scoring calculator, published with GitHub Pages.

- `index.html` — the whole site (no build step)

Two modes:

- **Round-by-Round** — a progressive score tracker. Each round, click
  the tiles you move to the wall (any order; they are scored
  top-to-bottom, as in the real game), mark that round's floor line,
  and tap End Round. Placement points are added, the floor penalty is
  deducted (never below 0), and the score carries into the next round.
  The +2/+7/+10 end-game bonuses are scored once, after the game ends,
  so they are shown separately with a projected final total and are not
  included in the running score. An optional base score sets the score
  before the first tracked round.
- **Full Board** — recreate a finished wall in any click order, enter
  your score-track total from before end-game bonuses, and mark any
  final floor-line tiles not yet deducted (the starting-player marker
  counts as one). Placement points are already inside that base score,
  so they are not added again. Per the rulebook order, the floor line
  is deducted first (score never below 0) and bonuses are added after.

Each mode keeps its own board and base score, saved in the browser
(localStorage) on each device.
