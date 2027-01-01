---
title: Debugger
description: Breakpoints, stepping, variables and expressions for a .kup script in VS Code, and what kupcad dap gives any other editor.
sidebar:
  order: 6
---

A script runs under the debugger as `kupcad run` runs it, and stops where you ask: at a
breakpoint, at an error, or wherever it is when you pause it. Stopped, it shows its variables
and evaluates what you type. It writes the files the script writes, and nothing else.

On the command line, [`debugger()`](/reference/stdlib/kernel/#debugger) opens a prompt instead.

## In VS Code

Open a `.kup` file, click beside a line number to set a breakpoint, and press <kbd>F5</kbd>.

```kupcad
# @title Drilled plate
width = param(:width, default: 40)
holes = 3
spacing = width / (holes + 1)
plate = cube(x: width, y: 20, z: 4)
cuts = (1..holes).map { |i| cylinder(d: 3, h: 10).translate(x: i * spacing, y: 10, z: -1) }
plate.difference(cuts)
```

| Key | Does |
|---|---|
| <kbd>F5</kbd> | Starts, and goes on to the next breakpoint. |
| <kbd>F10</kbd> | Runs the line, the methods it calls included, and stops at the next. |
| <kbd>F11</kbd> | Steps into the method or block the line calls. |
| <kbd>Shift</kbd>+<kbd>F11</kbd> | Runs to the end of the method or block, and stops where it was called. |
| <kbd>F6</kbd> | Pauses a script that runs. |
| <kbd>Shift</kbd>+<kbd>F5</kbd> | Ends the run. |

- **Breakpoints** are set by line. A block on the line of its call, as the one of `cuts` above,
  has a place of its own: **Add Inline Breakpoint** stops in it, once each time it runs. A line with nothing
  to run on it moves the breakpoint to the next that has. One in an imported file is grey until the
  script has imported that file.
- **Variables** shows the method's or block's own variables, those a block took from around it,
  `self`, and the script's globals. An object is shown by its fields: its `to_s` and `inspect`
  aren't run. A solid's volume, surface area and bounding box, and a sketch's area, are worked out when
  you click them.
- **Watch** evaluates an expression at each stop, for half a second at most.
- **The Debug Console** evaluates what you type in the frame chosen in the Call Stack, for ten
  seconds at most. An assignment there changes the variable for the rest of the run. Breakpoints
  don't stop what you type. What you type means what it would on the line where the script stopped:
  a variable set further down isn't there yet. In a block, a variable around it that the block
  doesn't use is refused (`variable-not-captured`): choose the frame it belongs to in the Call Stack.
- **Errors:** the script stops where an error is raised that nothing rescues. **Raised
  Errors**, under Breakpoints, stops at the rescued ones too.
- `debugger()` in the script stops there, as a breakpoint does.

<kbd>Ctrl</kbd>+<kbd>F5</kbd> runs the script without stopping, and shows what it prints in the Debug Console.

The script runs as it is on disk. VS Code saves the files you have open first; the console
names any that still has changes.

### Launch configuration

Without a `launch.json`, F5 debugs the script in the editor, with the parameter values set in the
viewer. To keep another way to start, add a configuration to `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "kupcad",
      "request": "launch",
      "name": "Wide bracket",
      "program": "${workspaceFolder}/bracket.kup",
      "params": { "width": 80 }
    }
  ]
}
```

| Attribute | Value | Meaning |
|---|---|---|
| `program` | a path | The script. `${file}` is the one in the editor. |
| `params` | `"viewer"` | The values set in the viewer. This is the default. |
| | `"defaults"` | The script's own defaults. |
| | an object | These values, by parameter name. |

Restart runs the script again, with the values the viewer has by then.

Nothing else is taken: which `kupcad` runs and how much memory it may hold are the extension's
settings, so a project you open can't choose them. The debugger is off in a folder you haven't
trusted.

## In another editor

`kupcad dap` is a debug adapter: it speaks the
[Debug Adapter Protocol](https://microsoft.github.io/debug-adapter-protocol/) on stdin and
stdout, for an editor to start.

```sh
kupcad dap [-p name=value]... [-P file.json]... [--memory-limit <size>] [--trace requests|values]
```

Start it in the project's folder. A `launch` request takes `program`, an absolute path, and
`params`, an object of parameter values; `noDebug` runs the script without stopping. `-p` and `-P`
give values as [`kupcad run`](/reference/tooling/cli/) takes them, and the launch's win over them.

- What the script prints comes as `output` events. Past 1 MB in a second the rest is left out, and a
  note says how much.
- `KUPCAD_TIMEOUT` limits the run as it does `kupcad run`'s. Time spent stopped doesn't count.
- The adapter ends when its stdin closes, whatever the script is doing.
- `--trace requests` logs each request and how long it took on stderr. `--trace values` logs the whole
  messages, the script's values among them.

## What it doesn't do yet

Conditional breakpoints, log points, and changing a variable in the Variables view (assign to it in
the Debug Console instead). The viewer shows the model of the script, not of the line it is stopped
at. The desktop app and the playground have no debugger.
