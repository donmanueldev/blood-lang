# fx

Animated effects for the terminal, written in [Blood](https://github.com/anomalyco/blood).

```sh
blood run -- fire    # flames along the bottom edge
blood run -- rain    # streams of green glyphs, as in The Matrix
blood run -- donut   # an iced donut tumbling in space
```

Press `q`, Esc or Ctrl-C to leave. The effect fills the terminal and follows it when you resize
the window. It looks best in a terminal with 24-bit colour; others get the closest colours they
have.

To keep a program you can run from anywhere, build it and move it to a folder on your `PATH`:

```sh
blood build -o fx
```

## How it works

| File | What it does |
|---|---|
| `src/main.blood` | Reads the arguments and reports errors |
| `src/player.blood` | Runs an effect at 30 frames a second; the only file that touches the terminal |
| `src/effect.blood` | The `Effect` trait and the names of the effects |
| `src/fire.blood`, `src/rain.blood`, `src/donut.blood` | One effect each |
| `src/pixels.blood` | Colours, and two square pixels to a cell |

An effect only knows the grid it draws on and the random numbers it is given. The same seed and
size always play the same frames, so the tests run without a terminal.

To add one, implement `Effect` in a new file, then add it to `Kind`, to `Kind.named` and to
`play`.

## Tests

```sh
blood test
```
