---
title: 12. Keeping it correct
description: The tools that catch a wrong model before it is printed — lint, the formatter, assertions and warnings, errors you can rescue, the debugger, and test blocks.
sidebar:
  order: 12
---

A CAD script can be wrong in ways a program can't: it runs, it exports, and the part doesn't
fit. KupCAD gives a script several ways to say what must be true of the model and to find out
when it isn't.

## Lint

`kupcad check` reads a script without running it and reports what is likely a mistake: a size
of zero or less, a variable never read, a shape subtracted from itself, a parameter declared
after it is used, a `segments:` where `sides:` was meant. The editor shows the same findings
as you type, with a fix where there is one.

```sh
kupcad check .                       # every script under the folder
kupcad check --max-warnings 0 .      # fail on any finding, for CI
kupcad check --format json part.kup  # for tools
```

A finding that is deliberate is hidden with a comment naming the rule, and a reason:

```kupcad
# kupcad:disable-next-line unused-variable -- kept for the next revision
spare = cube(5)
cube(2)
```

A directive that hides nothing is itself reported, so they don't pile up. Rules can be turned
up, down or off per project in `.kupcad.json`. [Lint rules](/reference/tooling/lint-rules/)
lists them all.

## Format

`kupcad fmt --write .` lays scripts out one way: argument lists that don't fit on a line are
broken one per line, method chains one call per line, trailing commas in. `kupcad fmt --check`
exits 1 when a file isn't formatted, which keeps a repository tidy without anyone arguing.
Every script in this section is formatted that way; the long `param` calls are what that
looks like. [Formatter](/reference/tooling/formatter/) has the settings.

## Assertions

An assertion is a sentence about the model that must be true, checked when the script runs:

```kupcad
wall = 1.2
diameter = 30
height = 40

assert(wall >= 0.9) { "a wall of #{wall} mm is thinner than two lines" }
assert(diameter > 2 * wall + 5) { "no room inside a #{diameter} mm cup" }

cup = cylinder(d: diameter, h: height) - cylinder(d: diameter - 2 * wall, h: height).translate(z: wall)
assert(cup.bbox.z_max <= 250) { "taller than the printer" }

cup
```

A failed assertion stops the script with the message; the editor shows it on the line,
`kupcad build` prints it and exits 1. The block is only run when the assertion fails, so a
message can do arithmetic freely. Assert what the geometry must get right — a gap, a wall, a
size, a volume — as [Designing for the printer](/mastering/designing-for-the-printer/) shows
with `min_gap` and `intersects?`.

## Warnings

Some things are worth saying but not worth stopping for:

```kupcad
wall = 1.2
warn("a wall of #{wall} mm prints as two lines; 1.35 is cleaner") if wall < 1.35
cube(x: 20, y: 20, z: wall)
```

`warn` writes `[Warning] ...` to the console and the script goes on. The editor shows warnings
with the output; `kupcad build` prints them to stderr. Use them for advice the person at the
sliders should hear and may ignore.

## Errors you can rescue

An operation that can't be done raises an error with a class and a message: an empty boolean
is a `GeometryError`, an import that doesn't exist an `ImportError`, a parameter out of its
range a `ValueError`. A script can catch what it knows how to handle:

```kupcad
label_font = begin
  import_font("./fonts/Missing.ttf")
rescue ImportError
  "sans-bold"
end

text("OK", size: 8, font: label_font).extrude(1)
```

Rescue only what you have an answer for; anything else should stop the build, loudly.
[Errors](/reference/language/errors/) has the classes and `begin`/`rescue`/`ensure`.

## The debugger

In VS Code, click beside a line number and press F5: the script stops there, and shows its
variables beside it. [Debugger](/reference/tooling/debugger/) has the rest. The same can be done in a
terminal.

When a number comes out wrong and you can't see why, stop the script there and look.
`debugger()` on a line pauses `kupcad build` (with `--watch` or not) when it runs in a terminal,
and gives a prompt where you can read any variable, evaluate any expression and go on line by
line:

```kupcad
width = 40
holes = 3
plate = cube(x: width, y: 20, z: 4)
spacing = width / (holes + 1)
debugger()
cuts = (1..holes).map { |i| cylinder(d: 3, h: 10).translate(i * spacing, 10, -1) }
plate.difference(cuts)
```

```text
$ kupcad build bracket.kup -o bracket.stl
Break at line 5, col 1
(dbg) > spacing
10
(dbg) > .globals
--- User Globals ---
holes: 3
width: 40
plate: #<Solid>
spacing: 10
...
(dbg) > .step
Break at line 6, col 9
(dbg) > .step
Break at line 7, col 1
(dbg) > cuts.size
3
(dbg) > cuts[0].bbox.min
[8.5, 8.5, -1]
(dbg) > .continue
Resuming execution...
Successfully built bracket.stl (13284 bytes)
```

Anything that isn't a command is evaluated where the script stopped, so `spacing` prints the
spacing and `cuts[0].bbox.min` says where the first hole is. A command starts with a dot:

- `.step` (`.s`) runs one line and stops before the next, so a line's result is there one
  step later: after the first `.step` above, `cuts` doesn't exist yet.
- `.continue` (`.c`, or Ctrl+D) lets the script run on; `.quit` (`.q`, or Ctrl+C) stops the
  build, which then fails.
- `.globals` (`.g`) lists the script's own variables, and `.locals` (`.l`) a method's or a
  block's, where the script stopped inside one; `.stack` (`.st`) shows how it got there.
- `.help` (`.h`) lists them all; the [`debugger` reference](/reference/stdlib/kernel/#debugger)
  has the full table.

An assignment at the prompt changes the variable for the rest of the run, which is a quick way
to try another value without editing the file. An expression that raises an error only prints
it: the script stays paused, and the build carries on when you continue.

Anywhere no one could answer the prompt (the editor's preview, the playground, `kupcad run`,
a pipe in CI) `debugger()` does nothing, so one left in a script never stalls a build. There,
`puts` and `.inspect` are the tools: `puts section.bbox.inspect` after a suspicious line says
what the sketch has become.

## Tests

A test is a `test` block at the top level of a file: a name and a body that asserts. It
compiles to nothing when the file is built, previewed or imported, and `kupcad test` runs it,
so a library's tests live in the library's own file, next to what they test, and cost its
users nothing:

```kupcad
def bolt(len)
  cylinder(r: 3, h: len)
end

test("a bolt is as long as asked") do
  assert_near(bolt(10).bbox.z_size, 10)
end

test("a bolt is solid on its axis") do
  assert(bolt(10).contains?([0, 0, 5]))
end

export { bolt }
```

`assert_equal` and `assert_near` say what they compared when they fail (`expected 10 within
0.00001, got 10.5`); a measure of a mesh is never exact, so compare it with `assert_near`. A
failed assertion, or any other error, fails its own test and the next one runs; `kupcad test`
reports each and exits 1 when one failed, so the step fits next to `check` and `fmt --check` in
[the CI recipe](/recipes/parts-list-in-ci/). In the editor, a `Run test` button above each block
runs it in a terminal. Document what the library exports with a
[`# @doc` comment](/reference/language/methods/#doc-comments) above each `def`: the hover shows
it to whoever calls the method. Test what the users of the library depend on:
that a hole goes through, that a thread's major diameter is what the parameter says, that a
gear's pitch radius matches its module and teeth.

## Reading an error

An error names its class, says what was wrong in plain words and points at the line:

```text
error(vm): TypeError: translate expects a number for x, got Array
error(vm):     from script:53:38:in 'script'
```

The message says what it expected and what it got; the second line is where. In the editor the
line is underlined and the hover carries a link to the error's page in this documentation.
[Errors](/reference/language/errors/#compile-error-codes) lists the compile errors.

[kupcad check](/reference/tooling/cli/#kupcad-check) · [Lint rules](/reference/tooling/lint-rules/) ·
[Formatter](/reference/tooling/formatter/) · [assert, warn](/reference/stdlib/kernel/) ·
[Tests](/reference/language/tests/) · [kupcad test](/reference/tooling/cli/#kupcad-test) ·
[Errors](/reference/language/errors/) · [debugger](/reference/stdlib/kernel/#debugger) ·
[Language server](/reference/tooling/language-server/)

Next: [Where next](/mastering/where-next/).
