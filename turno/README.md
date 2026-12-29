# turno

A line for heavy commands, written in [Blood](https://github.com/anomalyco/blood). Put `turno`
before a test suite or a build, and it waits until the ones before it are done, whichever
terminal they came from. What it says is in Spanish.

```sh
turno blood test
turno status
```

```
Corriendo
  blood test      2 min 10 s   ~/momotombo/blood-lang/fx   PID 4312

Esperando
  npm run build   40 s         ~/web                       PID 4410
```

| Command | What it does |
|---|---|
| `turno COMMAND...` | Runs the command when its turn comes |
| `turno status` | Shows what is running and who is waiting |
| `turno -- COMMAND...` | The same as the first, for a command that is itself called `status` |

The command gets the keyboard, the screen and the arguments as if `turno` weren't there, and
its exit code comes back. `turno` only speaks up, on standard error, when there is a wait.

## Install

```sh
blood build -o ~/.local/bin/turno
```

## Good to know

- Only commands started with `turno` get in line. It can't hold back the rest.
- Don't use it for what never ends, such as a development server or tests in watch mode: it
  would keep the turn for good.
- It covers one command, not the whole shell line. Write `cd app && turno npm test`, or
  `turno sh -c 'npm run build && npm test'` to give several steps one turn. Variables go first:
  `CI=1 turno npm test`.
- Time in line counts for whoever set a time limit. A coding agent that stops its commands after
  two minutes should run `turno` in the background.
- Ctrl-C while waiting leaves the line. While running, the command gets it.
- `kill PID`, with the PID that `turno status` shows, stops the command and passes the turn on.
- A command paused with Ctrl-Z keeps its turn.
- A `turno` inside a command that already has the turn runs right away.
- If `turno` itself is killed with `kill -9`, its command goes on alone and the next one starts.
- Shell aliases and functions aren't programs, so `turno` can't run them.

| Exit code | Meaning |
|---|---|
| 2 | The arguments make no sense |
| 125 | The line can't be used |
| 126 | The command is there but can't be started |
| 127 | There is no such command |
| Any other | The command's own |

## How it works

| File | What it does |
|---|---|
| `src/main.blood` | Reads the arguments, reports errors and picks the exit code |
| `src/order.blood` | Tells turno's own words from the command's |
| `src/turn.blood` | One command's turn: waits, runs it and passes signals on |
| `src/queue.blood` | The line, kept as files; the only file that knows where |
| `src/words.blood` | Everything it says |

Each command holds a numbered ticket in `~/.local/state/turno`, and it runs when no lower number
is left. A ticket is a file that its `turno` keeps locked. The system lets go of the lock however
the process ends, so a closed terminal or a crash never blocks the line: the next look finds the
ticket unlocked and throws it away.

Tickets hold the command line, so only your user can read them. `TURNO_DIR` picks another
folder, and with it a separate line.

## Tests

```sh
blood test
```
