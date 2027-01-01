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
- **Full Board** — recreate a finished wall in any click order and enter
  your score after the final round's placement points, before the
  +2/+7/+10 end-game bonuses. Placement points are already inside that
  score, so they are not added again (a finished wall alone cannot
  reconstruct them — placement order matters). Final-round order per
  the rulebook: floor line deducted first (score never below 0, the
  starting-player marker counts as a floor tile), then bonuses added
  once. If your entered score already has the final floor line
  deducted, tick the checkbox and the floor line is ignored instead of
  being deducted twice. Shows the complete-row tiebreak and warns if
  no row is complete, since the game would not have ended yet. Colored
  wall side only; the gray variant is not modeled.

Each mode keeps its own board and base score, saved in the browser
(localStorage) on each device.
