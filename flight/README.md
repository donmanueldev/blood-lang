# flight

A flight over endless mountains in the terminal, written in [Blood](https://github.com/anomalyco/blood).

```sh
blood run
```

| Key | What it does |
|---|---|
| Left, Right | Turn |
| Up, Down | Climb and dive |
| `L` | Jump to the next light |
| `q`, Esc, Ctrl-C | Leave |

Every flight starts over different land, at dawn. The light goes through day, dusk and night in
about two minutes. Leave the keys alone and the plane flies itself; it climbs before it reaches
a mountain, so you can't crash. The land is a square that joins up with itself, so it never ends.

Many terminals don't report when a key is let go. In those, a turn goes on for an instant after
you lift your finger.

## How it works

| File | What it does |
|---|---|
| `src/main.blood` | Reads the arguments and reports errors |
| `src/player.blood` | Runs the flight at 30 frames a second; the only file that touches the terminal |
| `src/trip.blood` | One flight: the parts below, plus the instruments |
| `src/land.blood` | Heights and colours of the land, worked out before take-off |
| `src/plane.blood` | Steering, and keeping clear of the land |
| `src/sky.blood` | The four lights and how they fade into each other |
| `src/view.blood` | Draws the land and the sky |
| `src/color.blood` | Mixing colours |

The view is drawn a column at a time. Each one looks along a line over the land, from near to
far, and paints whatever rises above what it has already painted. Two pixels share a cell, one
above the other, so they come out square.

The same seed, size and keys always fly the same flight, so the tests run without a terminal.

## Tests

```sh
blood test
```
