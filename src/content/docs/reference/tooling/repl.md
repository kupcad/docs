---
title: Interactive session
description: kupcad repl runs KupCAD code line by line and prints each value, on its own or with a script loaded.
sidebar:
  order: 7
---

`kupcad repl` runs what you type, line by line, and prints each value. Use it to try the
language, or to ask a finished script questions: a volume, a size, what a function returns.

```text
$ kupcad repl bracket.kup -p width=80
KupCAD session. .help shows the commands, .exit ends it.
> width
80
> part.volume
1600
> def area(h)
..   width * h
.. end
nil
> area(3)
240
```

With a script, the script runs first, as [`kupcad run`](/reference/tooling/cli/#kupcad-run) runs
it, and its variables, functions, classes and modules are there to use. Without one, the session
starts empty.

:::note
The session is not the model. What you type is in no file and is gone when the session ends:
copy what you want to keep into your script. Nothing is drawn, and nothing is written unless a
line calls an `export_*`.
:::

## What stays from line to line

- **Variables, functions, classes and modules** stay for the lines after. A class or module can be
  opened again to add to it, nested ones too.
- **Shapes** are made when they are needed, as in a script: a line that makes one shows
  `#<Solid>` at once, and asking for its `volume` builds it.
- **Imports** are read from beside the script, or from the current folder without one. A file is
  read once: after an edit, `.reset` reads it again.

## Commands

| Command | What it does |
| --- | --- |
| `.vars` | Shows what has a name: variables with their values, functions, classes and modules. |
| `.reset` | Starts again: what you typed is gone, and the script is read and run as it is now, with the same options. |
| `.help` | Shows the commands. |
| `.exit` | Ends the session, as <kbd>Ctrl</kbd>+<kbd>D</kbd> on an empty line does. |

A script that fails after a `.reset` leaves the session open: fix it and type `.reset` again.

## Typing

- A line that isn't finished (a `def` without its `end`, an open bracket or string) is continued
  at the `..` prompt. A method chain typed by hand goes on only if the line ends with its dot.
- Pasted code runs as it does in a script: a chain's next line may begin with its dot. An empty
  line ends the chain, which it doesn't in a script.
- <kbd>↑</kbd> and <kbd>↓</kbd> bring back lines typed before, for this session only.
- <kbd>Home</kbd> and <kbd>End</kbd>, or <kbd>Ctrl</kbd>+<kbd>A</kbd> and <kbd>Ctrl</kbd>+<kbd>E</kbd>,
  go to the line's start and end. <kbd>Ctrl</kbd>+<kbd>W</kbd> deletes the word before the cursor,
  <kbd>Ctrl</kbd>+<kbd>U</kbd> all before it. (On Windows the console's own keys edit the line.)
- <kbd>Ctrl</kbd>+<kbd>C</kbd> stops the line that runs, or drops what is typed. The session goes
  on. A few operations (a sketch's `offset`, reading a file) stop only once they are done: press
  it again after two seconds to end the session instead. On Windows it ends the session at once.
- A line that calls `debugger` opens the debugger, whose `.step` goes on line by line.

An error ends its line, not the session. What the line did before the error stays done. The places
in errors count the script's lines first, then the lines typed.

`--timeout` and `--memory-limit` are as `run` takes them, and each line has the time limit to
itself.

## Piped in

Without a terminal it reads lines to their end, with no prompts:

```sh
echo 'part.volume' | kupcad repl bracket.kup
```

A line runs once the next one is there, which may go on with its method chain. A program that
waits for each answer sends an empty line after its own.

Values and what the script prints go to stdout, errors to stderr. It exits 0 even when a line
failed, and 1 when the script did.
