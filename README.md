# Azul Scoring Calculator

Visual Azul wall scoring calculator, published with GitHub Pages.

- `index.html` — the whole site (no build step)

Two modes:

- **Round-by-Round** — each round, click the tiles you move to the wall
  from the top row to the bottom; that is the order they score in, and
  placement points depend on it. The current score is base + placement
  only: the +2/+7/+10 end-game bonuses are scored once, after the game
  ends, so they are shown separately with a projected final total and
  are not included in the current score. Floor-line penalties are not
  counted in this mode. An optional base score adds points earned before the
  tiles clicked here.
- **Full Board** — recreate a finished wall in any click order, enter
  your score-track total from before end-game bonuses, and mark any
  final floor-line tiles not yet deducted (the starting-player marker
  counts as one). Placement points are already inside that base score,
  so they are not added again. Per the rulebook order, the floor line
  is deducted first (score never below 0) and bonuses are added after.

The board state is saved in the browser (localStorage) on each device.
