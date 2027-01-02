---
title: Global functions
description: puts, print, inspect, warn, assert, assert_equal, assert_near, benchmark and debugger, and where the other global functions are documented.
sidebar:
  order: 1
---

These functions are called by name from anywhere in a script, with or without parentheses. Each
is also a class method of `Kernel`: `Kernel.puts("x")` is `puts("x")`.

**Where output goes.** Under `kupcad run`, what `puts`, `print` and `inspect` print goes to
stdout: the script is the program there, so `kupcad run a.kup > out.txt` and a pipe get its
output. `warn` and `benchmark` write to stderr, with the errors. Under `kupcad build`,
`kupcad test` and every other command, all of it goes to stderr, so it never mixes with what
the command itself writes to stdout (a test report or a check's findings as JSON). A preview's
run (in the editor, the desktop app or the playground) keeps it instead, for the console beside
the model: the first 64 KiB of it.

## puts

```kupcad frame="none"
puts(*values)
```

Writes each value on a line of its own. A String or a Symbol is written bare, an instance by
its class's `to_s` when it defines one (which must return a String), and anything else as
`inspect` shows it, an Array on one line. `nil` is written as `nil`. With no arguments, `puts`
writes nothing.

**Returns:** `nil`.

```kupcad
puts "Generating parts..."
puts 1, [2, [3]], :m3, nil
```

```text title="stderr"
Generating parts...
1
[2, [3]]
m3
nil
```

## print

```kupcad frame="none"
print(*values)
```

Writes each value as `puts` does, one after another with nothing between them and no line
break after the last.

**Returns:** `nil`.

```kupcad
print "width: ", 40, "\n"
```

## inspect

```kupcad frame="none"
inspect(*values)
```

Writes each value on a line of its own as `.inspect` shows it (Strings quoted, Symbols with
their colon), after the line and column of the call. An instance is shown by its class's
`inspect`, or by its `to_s` when the class defines only that.

**Returns:** its last argument, or `nil` with none. A value can be inspected where it is used:
`w = inspect(width * 2)` prints it and still assigns it.

```kupcad
width = 20
w = inspect(width * 2)   # prints [line 2, col 5] 40
inspect("bolt", :m3)     # prints [line 3, col 1] "bolt", then [line 3, col 1] :m3
```

## warn

```kupcad frame="none"
warn(*values)
```

Writes `[Warning] ` and then its values, each as `puts` shows a built-in value, with nothing
between them and a line break after. The script goes on: to stop it, `raise` or `assert`.

In the editor and the preview it is a warning of the run too: underlined on the line that
called it, and in the viewer's list of problems. One a library's function gives is shown in the
library, at its own line.

**Returns:** `nil`.

```kupcad
wall = 1.2
warn("the wall is ", wall, " mm, under 1.5 mm") if wall < 1.5
# [Warning] the wall is 1.2 mm, under 1.5 mm
```

## assert

```kupcad frame="none"
assert(condition, message = "Assertion failed.", error_class = AssertionError)
assert(condition) { message }
```

Raises when `condition` is `false` or `nil`, and does nothing otherwise.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `condition` | any | — | What must hold. Only `false` and `nil` fail. |
| `message` | String | `"Assertion failed."` | The error's message. |
| `error_class` | Class | `AssertionError` | The class of the error raised: `Exception` or a class under it. |
| block | — | — | Builds the message, called only when the assertion fails. It must return a String. |

**Returns:** `nil`.

**Raises:** `AssertionError` (or `error_class`) when the condition fails; `TypeError` when the
message isn't a String, or when the condition fails and `error_class` isn't an error class
(`Array`). A `break` in its block is an `ArgumentError`.

```kupcad
thickness = 3
assert(thickness > 0, "Thickness must be positive")
assert(thickness < 10, "too thick", ValueError)
assert(thickness.integer?) { "thickness #{thickness} isn't whole" }
```

## assert_equal

```kupcad frame="none"
assert_equal(actual, expected, message = nil)
```

Raises when `actual` and `expected` differ, as `==` tells, naming both: `expected 4, got 3`,
or `the count: expected 4, got 3` with a message. Does nothing when they are equal.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `actual` | any | — | What the script made. |
| `expected` | any | — | What it should be. |
| `message` | String | — | Put before the values in the error's message. |

**Returns:** `nil`.

**Raises:** `AssertionError` when the values differ; `TypeError` when they differ and the
message isn't a String (the message is read only then).

```kupcad
plate = cube(x: 20, y: 10, z: 2)
assert_equal(plate.genus, 0)
assert_equal(plate.bbox.size, [20, 10, 2], "the plate")
assert_equal(plate.volume, 400)   # AssertionError: a mesh's volume is 400 within the tolerance, not exactly
```

## assert_near

```kupcad frame="none"
assert_near(actual, expected, message = nil, tolerance: CAD.config.tolerance)
```

Raises when two numbers differ by more than `tolerance`, naming both and the tolerance:
`expected 10 within 0.00001, got 10.5`. Two Arrays of numbers compare item by item, a point or a bounding box's size at once. A measure of a mesh (a volume, a bounding box, a
centre of mass) is never exact, so compare it with this, not with `assert_equal`.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `actual` | Number | — | What the script measured. |
| `expected` | Number | — | What it should be. |
| `message` | String | — | Put before the values in the error's message. |
| `tolerance:` | Number | the active tolerance | How far apart the two may be, zero or more. The active tolerance is `CAD.config`'s, 1e-5 unless set. |

**Returns:** `nil`.

**Raises:** `AssertionError` when the numbers are further apart than the tolerance;
`TypeError` when `actual` or `expected` isn't a number, or when they differ and the message
isn't a String; `ValueError` for a negative tolerance.

```kupcad
plate = cube(x: 20, y: 10, z: 2)
assert_near(plate.volume, 400)
assert_near(plate.center_of_mass[2], 1, "the plate's middle", tolerance: 0.01)
assert_near(plate.bbox.size, [20, 10, 2], tolerance: 0.05)
```

## assert_raises

```kupcad frame="none"
assert_raises(error_class = StandardError, message = nil) { ... }
```

Runs its block and raises when nothing was raised in it, when what was raised isn't of
`error_class` (`StandardError` or below when none is given), or when its message isn't
`message` (when given). The compiler writes it as a `begin ... rescue`, so it works anywhere
a block does.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `error_class` | Class | `StandardError` | The class the error must be, or a class under it. |
| `message` | String | — | The message the error must have, exactly. |
| block | — | — | What should raise. It takes no parameters. |

**Returns:** the error raised, for more checks on it.

**Raises:** `AssertionError` when nothing was raised, or the wrong class or message was;
`TypeError` for an `error_class` that isn't an error class.

```kupcad
e = assert_raises(ArgumentError, "a size must be greater than zero") do
  raise ArgumentError, "a size must be greater than zero"
end
puts e.message   # a size must be greater than zero
```

## benchmark

```kupcad frame="none"
benchmark(label = "Execution") { ... }
```

Runs its block, writes `[Benchmark] label: 1.234 ms` with the time it took, and returns what
the block returned. The geometry kernel runs an operation on shapes when a shape is measured or
exported, not when the operation is called, so the time includes the kernel's work only when
the block measures a shape (`.volume`, `.bbox`). A `break` in its block is an `ArgumentError`.

**Returns:** the block's value.

```kupcad
n = benchmark("totals") { (1..1000).map { |i| i * i }.sum }   # [Benchmark] totals: 0.123 ms
puts n                                                         # 333833500
```

## debugger

```kupcad frame="none"
debugger()
```

Pauses the script and opens an interactive prompt on stderr, when `kupcad run` or
`kupcad build` (with `--watch` or not) runs from a terminal. Anywhere no one could answer it (piped input,
the language server, the viewport, the browser) it does nothing, so a forgotten breakpoint
never stalls a build or an editor.

In VS Code, a script run under the [debugger](/reference/tooling/debugger/) stops there as at a
breakpoint.

At the prompt, an expression is evaluated in place, and these commands are available:

| Command | Short | Does |
|---|---|---|
| `.step` | `.s` | Runs the line and stops before the next, so the line's result is there after it. |
| `.continue` | `.c` | Resumes the script. Ctrl+D does the same. |
| `.locals` | `.l` | Shows the local variables of the method or block it stopped in; none at a script's top level. |
| `.stack` | `.st` | Shows the call stack. |
| `.globals` | `.g` | Shows the top-level variables: the script's own, where it stopped outside a method. |
| `.help` | `.h` | Lists the commands. |
| `.quit` | `.q`, `.exit` | Stops the run, which then fails. Ctrl+C does the same. |

An expression is evaluated where the script paused: it reads the locals there, and an
assignment to one changes it for the rest of the run. One that raises an error says why, and the script stays
paused where it was: its own `rescue` doesn't catch what is typed at the prompt. After `.step`,
the prompt says the line it stopped at.

**Returns:** `nil`.

## Other global functions

| Functions | Documented in |
|---|---|
| `cube`, `cylinder`, `sphere`, `torus`, `polyhedron` | [Solids](/reference/geometry/solids/) |
| `square`, `circle`, `regular_polygon`, `polygon`, `text` | [Sketches](/reference/geometry/sketches/) |
| `line`, `polyline`, `arc` | [Paths](/reference/geometry/paths/) |
| `union`, `batch_hull` | [Booleans and hulls](/reference/geometry/booleans/) |
| `assemble` | [Assemblies and parts lists](/reference/geometry/assemblies/) |
| `ghost`, `highlight` | [Materials, names and display](/reference/geometry/appearance/) |
| `param`, `params` | [Parameters](/reference/inputs/parameters/) |
| `import_json` | [Data files](/reference/inputs/data-files/) |
| `import_stl`, `import_obj`, `import_3mf`, `import_step` | [Meshes and STEP](/reference/inputs/meshes/) |
| `import_dxf`, `import_svg` | [Drawings](/reference/inputs/drawings/) |
| `import_font` | [Fonts](/reference/inputs/fonts/) |
| `raise` | [Errors](/reference/language/errors/) |
| `yield`, `block_given?` | [Blocks and lambdas](/reference/language/blocks-and-lambdas/) |

The built-in names can't be assigned or redefined: `cube = 5` is the compile error
`builtin-redefined`, as is any other form that gives the name to something else (see
[Syntax](/reference/language/syntax/)).
