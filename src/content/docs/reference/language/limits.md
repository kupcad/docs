---
title: Limits
description: Every fixed limit of the language, the built-ins, the files a script reads and the hosts it runs in, and what happens past each.
sidebar:
  order: 13
---

KupCAD's limits are fixed, the same on every platform, and set far above what a model needs.
They exist so that a mistake (a recursion that never ends, a loop that grows an array forever, a
hostile file) stops with an error instead of hanging or crashing whatever runs the script.

Past a limit, a script either doesn't compile, and `kupcad check` and the editor show the
diagnostic code given here, or raises the error named here when it runs. `rescue` can catch
these errors, except `Call stack overflow`, which ends the run.

## Code

What one script or one function may hold. Each is a compile error with its diagnostic code.

| Limit | Value | Past it |
|---|---|---|
| A source file | 10 MiB | The file isn't read |
| Problems listed for one file (`kupcad check`, the editor) | 1,000 | The first 1,000 are listed, then one [`too-many-problems`](/reference/language/errors/) says how many were left out |
| Nesting of expressions, blocks and string interpolation | about 1,500 levels | `nesting-too-deep` |
| Parameters of one `def`, block or lambda | 255 | `too-many-parameters` |
| Arguments in one call, after `*` spreads them | 255 | `too-many-arguments`; spread at run time, an `ArgumentError` |
| Variables in one function | 65,535 | `too-many-variables` |
| Variables a block or lambda captures from outside | 255 | `too-many-variables` |
| Constants in one function (number, string and symbol literals, and the names it uses) | 65,535 | `too-many-constants`: split the function up |
| Entries in one map literal | 32,767 | `too-many-constants`: add the rest with `[]=` |
| Keyword arguments in one call | 32,767 | `too-many-constants`: pass the rest in a Map with `**` |

## Running

| Limit | Value | Past it |
|---|---|---|
| Calls deep (a method calling itself, or others) | 100,000 | `Call stack overflow` ends the run |
| Calls nested inside built-ins (a method calling itself from a block it gives `map`, `each` or another built-in) | 200 | `Call stack overflow` ends the run |
| Imports inside imports | 64 | `ImportError` |

[Methods](/reference/language/methods/#recursion) says how to keep a recursion inside these.

## Numbers

A Number is a 64-bit float.

| Limit | Value | Past it |
|---|---|---|
| Whole numbers held exactly | up to 2⁵³ (9,007,199,254,740,992) | Rounded: `2 ** 53 + 1 == 2 ** 53` is `true` |
| Largest number | about 1.8 × 10³⁰⁸ | `RangeError` (`1e308 * 10 overflows`) |
| A result that is no number (`Math.sqrt(-1)`) | none | `MathError` |
| Operands of `&`, `\|`, `^`, `<<`, `>>`, `~` | whole numbers within a 64-bit integer | `RangeError` |
| Shift count of `<<` and `>>` | 0 to 63 | `RangeError` |

Division and `%` by zero are a `ZeroDivisionError`. See [Operators](/reference/language/operators/).

## Built-ins

| Limit | Value | Past it |
|---|---|---|
| `segments`, `sides` and `slices` of a shape, and `CAD.config`'s resolution | 0 to 2,048 | `ValueError` |
| Slices a whole twist (`extrude(twist:)`, `helix`) is cut into | 2,048 | `ValueError` when `slices:` asks for more; [fewer a turn](/reference/geometry/sweeps/#slices-in-a-long-twist) with a warning when the resolution does |
| Vertices one operation produces, a Solid's or a Sketch's, and those of the Sketches one union or difference takes together | 5 million by default; [`CAD.config(max_vertices:)`](/reference/geometry/engine-settings/) sets it. Under a memory limit, no more than it has room for at 1 KiB a vertex: about 4 million under 4 GiB, 1 million in the browser | `GeometryError`: lower the resolution or simplify |
| Copies `repeat_linear` and `repeat_polar` make | 10,000 | `ValueError` |
| Points a `sweep` follows | 10,000 | `ValueError` |
| Corners of one `polyhedron` face | 4,096 | `ValueError` |
| Solids an `assemble` places (an assembly inside counted each time it is placed) | 100,000 | `ValueError` |
| Shapes a model's Arrays hold (one held in several Arrays counted each time) | 100,000 | `ValueError` when the model is exported or shown |
| Characters one `text()` draws | 10,000 | `ValueError`: draw it in pieces |
| Arrays of shapes inside Arrays, in the model a script leaves | 64 levels | `ValueError` when it is exported |
| Values `Range#to_a` and `Range#map` build | 10 million | `ValueError`: iterate with `each` instead |
| Arrays `Array#combination` and `Array#product` build | 10 million | `ValueError` |
| Items the Arrays of one `Array#combination` hold together | 100 million | `ValueError` |
| Characters `rjust` and `ljust` add, and the width of a `%` format | 1 million | `RangeError` |
| `CAD.config(brep: { max_newton_trials: })` | 1 to 1,000 | `ArgumentError` |
| `CAD.config(brep: { max_marching_steps: })` | 1 to 100,000 | `ArgumentError` |

`each`, `times`, `upto` and `downto` have no count limit: a loop runs as long as the host allows
(see [Hosts](#hosts)).

## Files a script reads

Past any of these, the import raises an `ImportError` naming the file.

| File | Limit |
|---|---|
| JSON ([Data files](/reference/inputs/data-files/#limits)) | 64 MiB; arrays and objects nested 256 deep |
| STL, OBJ, 3MF ([Meshes](/reference/inputs/meshes/#errors-and-limits)) | 256 MiB; a face of 4,096 corners |
| A 3MF package | 512 MiB unpacked; its build places at most 20 million triangles and 100,000 meshes |
| DXF, SVG ([Drawings](/reference/inputs/drawings/)) | 64 MiB; an SVG's `<use>` clones draw at most 1 million elements, a DXF's blocks place at most 8 million points |
| A font ([Fonts](/reference/inputs/fonts/)) | 32 MiB |
| Any other file | 256 MiB |

`--watch` and the editor's preview rebuild when a file the run read changes; they watch the
first 256 files one run reads. [Packages](/reference/inputs/packages/) have limits of their own,
listed there.

## Hosts

Where a script runs sets two more limits: how many instructions it may take and how much memory
its model may hold: the script's own values and the meshes of the shapes it has evaluated.

| Where | Instructions | Script memory |
|---|---|---|
| `kupcad build`, `kupcad run`, `kupcad test` | no limit (`--timeout` sets a time) | no limit, unless set |
| `--watch`, the language server (the editor's preview and hovers, the desktop app) | 100 million | 4 GiB, unless set |
| The playground and the IDE in the browser | 100 million | 1 GiB |

Past the instruction limit the run stops with `Execution limit`; past the memory limit it raises
an `OutOfMemoryError`, which `rescue` can catch.
[Configuration](/reference/tooling/configuration/#memory-limits) says how the memory limit is
set (`--memory-limit`, `KUPCAD_MEMORY_LIMIT`, `vm_memory_limit`), and
[the CLI](/reference/tooling/cli/) gives `--timeout`.

A time limit holds inside one long operation too. A boolean, a hull or a Minkowski sum is
stopped where it is, on either engine, and the run ends with `Time limit`, which `rescue`
can't catch. A sketch's offset or boolean can't be stopped part way: `kupcad build`, `run` and
`test` end a second past the limit with the same error and write nothing, and a host that
keeps running (`--watch`, the editor's preview) waits for that operation to finish.
