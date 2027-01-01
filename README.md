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
- **Full Board** — click the tiles on a finished wall and the score
  climbs as you click: placement points are counted in click order
  (click in the order tiles were placed for exact placement points),
  then the final floor line is deducted (score never below 0, the
  starting-player marker counts as a floor tile), then the +2/+7/+10
  end-game bonuses are added once. The previous-score input is usually
  left at 0. If you instead know your score-track total before bonuses
  (placement points already inside it), untick "Count tile placement
  points from my clicks" and enter that total; a second checkbox covers
  a total that already has the final floor line deducted, so it is not
  deducted twice. Shows the complete-row tiebreak and warns if no row
  is complete, since the game would not have ended yet. Colored wall
  side only; the gray variant is not modeled.

Each mode keeps its own board and base score, saved in the browser
(localStorage) on each device.
