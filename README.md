# Slide & Stone

A curling game in one HTML file: real sliding physics, curl, stone-on-stone
collisions, eight ends, hammer, and a rival that throws with a small amount of
human error.

## Play

Open `index.html` in any modern browser. No build step, no dependencies.

- **Throw**: press anywhere on the ice and drag back, like a slingshot. How far
  you pull sets the weight; the sideways part of the drag sets the line.
- **Turn**: `In-turn` / `Out-turn` (keys `I` and `O`). In-turn curls toward the
  centre line, out-turn away from it.
- **Ends**: four stones each, alternate throws. The team without the hammer
  throws first. The team closest to the button scores one point for every stone
  of theirs that is nearer than the opponent's best.
- `N` or the button advances to the next end; `R` cancels an un-thrown drag.

## Physics

Units are metres and seconds, on a 4.75 m x 42 m sheet.

| Quantity | Value | Note |
| --- | --- | --- |
| Ice friction | 0.28 m/s^2 | constant deceleration along the direction of travel |
| Curl | 0.0055 per (m/s x spin) | lateral acceleration, strongest while the stone is quick |
| Collisions | restitution 0.88 | equal masses, impulse along the contact normal |
| Stop threshold | 0.022 m/s | below this the stone is at rest |
| Integration | 1/240 s steps | sub-stepped inside the render frame |

Weight is honest: at full power a stone runs about 38 m, which is a touch past
the button from the hack, so a draw needs roughly 90% weight.

## Files

- `index.html` - the whole game: layout, physics, scoring, rival, drawing.
- `LICENSE` - MIT.
