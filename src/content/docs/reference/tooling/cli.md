---
title: Command line
description: Every kupcad command and its options.
sidebar:
  order: 1
---

`kupcad` is one executable: it runs scripts, exports models, checks and formats code, manages
packages and serves editors.

```sh
kupcad build part.kup -o part.stl                  # export
kupcad build part.kup -p width=50 -o part.step     # with a parameter
kupcad check .                                     # lint every script under here
kupcad fmt --write .                               # format them
```

| Command | Does |
|---|---|
| [`build`](#kupcad-build) | Runs a script and exports its model. |
| [`run`](#kupcad-run) | Runs a script for what it prints, writing no model. |
| [`repl`](#kupcad-repl) | Runs code typed line by line, printing each value. |
| [`test`](#kupcad-test) | Runs the test blocks of scripts. |
| [`check`](#kupcad-check) | Reports syntax errors, compile errors and lint findings. |
| [`fmt`](#kupcad-fmt) | Formats scripts. |
| [`doc`](#kupcad-doc) | Prints a script's parameters and metadata as JSON. |
| [`pkg`](#kupcad-pkg) | Manages dependencies. |
| [`lsp`](#kupcad-lsp) | Starts the language server. |
| [`dap`](#kupcad-dap) | Starts the debug adapter. |
| [`version`](#kupcad-version) | Prints the version. |
| [`dev`](#kupcad-dev) | Compiler and VM tools. |

## Common behaviour

- **Exit status.** Every command exits 0 on success and 1 on any failure: bad arguments, an
  unreadable file, a syntax or runtime error, a failed export, a lint error. Each is safe as a CI
  step.
- **Help.** `kupcad --help` lists the commands. Every command explains its options with `--help`
  (or `-h`) wherever it appears: `kupcad build --help`, `kupcad check part.kup -h`. An option a
  command doesn't take is an error that prints its usage.
- **Version.** `kupcad --version` (or `-V`) prints the version.
- **Colour.** Output is coloured only on a terminal; piped or redirected output is plain.
  `NO_COLOR=1` turns colours off everywhere, and `CLICOLOR_FORCE=1` keeps them when redirected.
- **Progress.** While `build` and `run` (each run under `--watch` too), `check`, `fmt` and `pkg add` or
  `install` work, a line on stderr says how far they are: a spinner with the stage and the time
  so far where how long is unknown (`⠹ Building part.kup · evaluating geometry 1.8s`), a bar where
  the work is counted (`[=========>          ] 46% Checking 23/49 files`, or a download of a
  known size). It shows after 0.2 s, so a fast command prints nothing, and comes off before
  anything else is printed, so what a script prints stays whole. It shows only on an interactive
  terminal: never when stderr is piped or redirected, in CI (`CI` set), with `TERM=dumb` or with
  `--errors json`. `KUPCAD_NO_PROGRESS=1` turns it off. A Windows console without the UTF-8 code
  page gets an ASCII spinner (`|/-\`).
- **Errors.** A syntax or compile error is printed with its file, line and column and a code in
  brackets (`part.kup:2:1: E: 'cube' is a built-in and can't be assigned [builtin-redefined]`).
  An uncaught runtime error is printed once with its class and where it was raised. See
  [Errors](/reference/language/errors/).

## kupcad build

```sh
kupcad build <file.kup> [options]
```

Runs a script and exports its model, the script's last value. Without `-o`, it writes a `.glb`
file next to the script, named after it (`-f` picks another format).

| Option | Description |
|---|---|
| `-o`, `--output <file>` | The output path; its extension picks the format: `.stl`, `.glb`, `.gltf`, `.step`, `.stp`, `.3mf`, `.obj`, `.svg`, `.dxf`. Repeatable: the script runs once and is written to each. |
| `-f`, `--format <name>` | `stl`, `glb`, `gltf`, `step`, `3mf`, `obj`, `svg` or `dxf`. With a single `-o`; an extension it contradicts is an error. |
| `-d`, `--draco` | Compress glb and gltf meshes with Draco. |
| `--draco-bits <n>` | Quantize Draco positions to `n` bits, 1 to 30 (default 14: an error of a part's size / 16384). Finer files are larger. |
| `--stroke-width <mm>` | An SVG's outline width (default 0.1), such as a laser's hairline. |
| `--mtl` | Also write an OBJ's materials as a library beside it (`<output>.mtl`; `materials.mtl` with `--split`). |
| `--bom <file.json>` | Also write the model's parts list: each part, its count, volume, size and mass. |
| `--split <dir>` | Write each part to its own file in `<dir>`, as made and not placed, named after it; STL unless `-f` names another format. See [Split files](#split-files). |
| `-p`, `--param <name=value>` | A parameter's value, read as its kind (an Array's or a Map's as JSON). Repeatable. |
| `-P`, `--params <file.json>` | Parameter values from a JSON object. Repeatable. |
| `--memory-limit <size>` | The most script memory the run may hold, as `512MB` or `8GB`, in place of `KUPCAD_MEMORY_LIMIT` and the project's `vm_memory_limit`. See [Memory limits](/reference/tooling/configuration/#memory-limits). |
| `--errors <text\|json>` | How a failure is told: in words (`text`, the default), or with one line of JSON last on stderr for a program that runs the build: `{"error": {"kind", "message", "file", "line", "column"}}`, the kind one of `settings`, `read` (a script or its folder that can't be opened too), `syntax`, `compile`, `runtime`, `export` and `write`. Its strings are UTF-8, a byte that isn't (a DXF layer named in its codepage) U+FFFD. |
| `--watch` | Runs again on every change, writing the model each time: see [Watching for changes](#watching-for-changes). |

The folders an output, the `--mtl` library, the `--bom` list and `--split` go in are made when
they aren't there, so `-o build/part.stl` needs no `build/` first.

```sh
kupcad build part.kup -o part.stl -o part.glb          # one run, two files
kupcad build part.kup -f 3mf                           # part.3mf beside the script
kupcad build part.kup -o part.glb --draco --draco-bits 12
kupcad build part.kup --bom bom.json -o part.3mf
kupcad build part.kup --split parts/                   # parts/plate.stl, parts/M3 bolt.stl, ...
kupcad build part.kup -P bracket.json -p width=50      # the later value wins
```

`--draco`, `--mtl` and `--stroke-width` apply to the outputs they fit, and each must fit one:
`--mtl` without an `.obj` output is an error. A `.step` output is built on the exact B-Rep
engine, so it is a build of its own. What each format holds, and what a model must be for it, is
on [Export formats](/reference/geometry/export/). The `--bom` file is
`{"parts": [...]}`, each part as [`bom`](/reference/geometry/assemblies/) gives it, with `null`
for what a part has none of. Parameter values are described on
[Parameters](/reference/inputs/parameters/#giving-values).

### Split files

`--split` names each file after its part, with the characters a file name can't hold as `_`
(`a/b` is `a_b.stl`), `part_2` for a part without a name, and a number after a name used twice
(`M3 bolt_2.stl`). A name that is a Windows device name gets a `_` (`CON_.stl`), and a long one
is cut to 200 bytes, between characters. All the names are settled before any file is written.

### Files a script can read and write

A build reads and writes files from its script's root, where its packages are installed too. For
a script under the working directory, that is the nearest folder from the script's own up to
the working directory that holds a `kupcad.pkg.json`, else the working directory, so
`kupcad run proj/main.kup` reads `proj`'s packages as `kupcad run main.kup` does inside `proj`.
For a script outside it, the nearest folder above the script that holds a `kupcad.pkg.json` or
`.kupcad.json`, else the script's own folder. Imports and `import_*` calls can't reach
outside it, through `..` or through a symbolic link. A script's `export_*` methods write only
files named for their format (`export_stl` a `.stl`), so neither a script nor a package it
imports can write over the project's scripts or settings.

## kupcad run

```sh
kupcad run <file.kup> [-p name=value]... [-P file.json]... [--memory-limit <size>] [--errors json] [--watch]
```

Runs a script and writes no model. What it prints and the errors it raises are the result, for a
script that computes or checks rather than models. What it prints with `puts`, `print` and
`inspect` goes to stdout, to redirect or pipe (`kupcad run sizes.kup > sizes.txt`); warnings,
`benchmark` times and errors go to stderr. A model that is one Solid is evaluated by the
geometry kernel, as the editor's preview evaluates it, so a kernel error in it (a `polyhedron`
that isn't closed) fails the run as it would a build. An Array or an Assembly of Solids is built
but not evaluated, so a kernel error in one waits for `kupcad build`. The script can still write
files itself with `export_*`. Takes `-p`, `-P`, `--memory-limit`, `--errors` and
[`--watch`](#watching-for-changes) as `build` does.

## kupcad repl

```sh
kupcad repl [file.kup] [-p name=value]... [-P file.json]... [--memory-limit <size>] [--timeout <time>]
```

Runs what is typed line by line and prints each value, with what the script defines if one is
named. `-p`, `-P` and the limits are as `run` takes them, and each line has the time limit to
itself. Lines piped in are run to their end. See
[Interactive session](/reference/tooling/repl/).

## kupcad test

```sh
kupcad test [<file|dir>...] [--filter <text>] [--fail-fast] [--watch] [--format text|json] [--memory-limit <size>] [--timeout <time>]
```

Runs the [test blocks](/reference/language/tests/) of the files named, and of every `.kup` file
under the directories named (the current directory without any) that holds one, except in
hidden directories (`.kupcad`, with the installed packages). A file named outright runs whether
or not it holds a test; from a directory, a file without one is left alone. Each file runs as
`run` runs it, then its tests in order, and the report names each test:

```text
tests/bolt_test.kup
  ok   a bolt is as long as asked
  FAIL a bolt is round
       AssertionError: expected 0, got 1
           from script:12:3:in 'script'
1 passed, 1 failed in 1 file
```

A test fails by an assertion (`assert`, `assert_equal`, `assert_near`), by any other error
raised in its body, or by a kernel error, and the next test runs. A test its own
[`skip:`](/reference/language/tests/#test) skips is listed as `skip name: reason` and counted
as skipped. An error that stops the run
(a syntax error, an error outside any test, the memory limit) ends the file, reported as not
run. Exit 1 when a test fails, when a file doesn't run, or when no file holds a test, so a
mistyped path can't pass a CI job.

| Option | Does |
|---|---|
| `--filter <text>` | Runs only the tests whose name contains `<text>`; the rest are counted as skipped (`1 passed, 0 failed, 3 skipped in 1 file`) and not listed. |
| `--fail-fast` | Stops at the first test that fails or file that doesn't run: the tests after it in its file are counted as skipped, the files after it aren't run, and the report ends with `Stopped at the first failure (--fail-fast): 2 files not run`. |
| `--watch` | Runs the tests, then again whenever something they depend on changes: a `.kup` file under the paths named, a module one of them imports (wherever it is), a file one reads as data, or a new file in a test file's folder. Every file runs again each time; `Ctrl+C` stops. |
| `--format json` | Writes one JSON document to stdout instead of the report: `passed`, `failed`, `skipped`, `files`, `files_failed`, and `results`, each file's `path`, whether it `ran`, and its `tests` with `name`, `status` (`passed`, `failed`, `skipped`, or `stopped` when the run ended inside it), for a failure its `failure` text and the `line` and `column` it was raised at, and for a test skipped by its own `skip:` with a reason, its `skip_reason`. |
| `--memory-limit <size>`, `--timeout <time>` | As `run` takes them, for each file. |

In the editor, a `Run test` button above each test block and `Run all tests` above the first
run this command in a terminal.

## Watching for changes

```sh
kupcad build <file.kup> [options] --watch
kupcad run <file.kup> [options] --watch
```

With `--watch`, `build` and `run` run the script, then again whenever it, a module it imports
or a file it reads as data changes; a file restored to an older version counts as a change. A
data file that was missing, and a module an import couldn't read (a file not written yet, a
package not installed), are watched until they appear: creating one, or `kupcad pkg install`,
runs it again. The command's other options hold for every run, `--errors json` among them.
The script itself runs each time, even when only an import changed. Under `build`, each run
that succeeds writes the model as the export options say, for a slicer or viewer that reloads
the files; under `run`, nothing is written, and what the script prints is shown each time. A
failed run is reported as a single one is, syntax and compile errors with their file, line and
column, and with `--errors json` the JSON line after each failure; watching goes on until the
fix. `Ctrl+C` stops it. [`kupcad test --watch`](#kupcad-test) does the same for tests.

A watched run stops after 100 million instructions and, unless `--memory-limit`,
`KUPCAD_MEMORY_LIMIT` or the project's `vm_memory_limit` says otherwise, at 4 GiB of
memory (the script's values and the shapes it has built), so a script that loops forever can't hang it.

## kupcad check

```sh
kupcad check [--fix] [--format text|json|sarif] [--max-warnings <n>] [--config <file>] <file|dir>...
```

Reports syntax errors, compile errors and lint findings, without running the scripts.

| Option | Description |
|---|---|
| `--fix` | Apply the fixes that keep the model the same, rewrite the files, then report what is left. |
| `--format <kind>` | `text` (the default), `json`, or `sarif` for code scanning. JSON and SARIF write one document to stdout. |
| `--max-warnings <n>` | Fail when there are more than `n` warnings; `0` fails on any. |
| `--config <file>` | Read lint settings from `<file>`, for every file, instead of each file's nearest `.kupcad.json`. |

Errors fail the check; warnings and infos alone don't, unless `--max-warnings` says so. Given a
directory, `check` takes every `.kup` file under it except in hidden directories (`.git`,
`.kupcad`); a hidden path named outright is still taken. `kupcad check --help` lists the rules.
See [Lint rules](/reference/tooling/lint-rules/).

## kupcad fmt

```sh
kupcad fmt [--check | --write] [--config <file>] <file|dir>...
kupcad fmt --stdin [--check] [--config <file>]
```

Prints the files formatted. `--write` rewrites the ones that change, in place; `--check` lists
the ones that aren't formatted and fails if there are any; `--stdin` formats the source piped in.
Directories are walked as `check` walks them. See [Formatter](/reference/tooling/formatter/).

## kupcad doc

```sh
kupcad doc <file.kup>
```

Prints the script's `# @title`, `# @description` and `# @author` comments (those above its first
statement), its parameters, and its documented methods (`functions`: each top-level `def` with a
[doc comment](/reference/language/doc-comments/), its name, line, signature, `doc`,
`params`, `returns` and `example`) as JSON, without running it, for a host to build controls
from. A documented parameter has its `name`, its `types` (`["String", "nil"]`, empty when the
comment names none) and its `description`; `returns` has `types` and `description`. It takes one file; anything more is an error. See
[Parameters](/reference/inputs/parameters/#kupcad-doc).

## kupcad pkg

```sh
kupcad pkg init
kupcad pkg add <alias>=<source>
kupcad pkg install
kupcad pkg prune [--force]
kupcad pkg doctor
```

Manages a project's dependencies (`kupcad.pkg.json`, `kupcad.pkg.lock`) and the shared package store.
See [Packages](/reference/inputs/packages/).

## kupcad lsp

```sh
kupcad lsp [--stdio] [--viewport-origin <origin>] [--memory-limit <size>]
```

Starts the language server on stdin and stdout, the only transport (`--stdio`, which language
clients pass, is accepted). Editors start it themselves. `--viewport-origin` lets the page at
`<origin>` (`scheme://host[:port]`, such as `tauri://localhost`) read the viewport socket,
besides VS Code's webviews. `--memory-limit` holds every preview to that much script memory, as
`build` takes it. See [Language server](/reference/tooling/language-server/).

## kupcad dap

```sh
kupcad dap [-p name=value]... [-P file.json]... [--memory-limit <size>] [--trace requests|values]
```

Runs a script under an editor's debugger, over the Debug Adapter Protocol on stdin and stdout.
VS Code's extension starts it. `-p` and `-P` give parameters values as `run` takes them; a value the
editor's launch gives wins. See [Debugger](/reference/tooling/debugger/).

## kupcad version

```sh
kupcad version [--json]
```

Prints the version, as `--version` does. With `--json` it prints a JSON object with the protocol
version front ends check and the platform the binary was built for:

```json
{"version": "0.1.0", "protocolVersion": 1, "os": "macos", "arch": "aarch64"}
```

## kupcad dev

```sh
kupcad dev ast-dump <file>
kupcad dev disasm <file>
kupcad dev lex-dump <file>
kupcad dev bench <file> [--repeat <n>] [--no-profile] [--no-eval] [--json]
kupcad dev crash panic|abort
kupcad dev brep-readiness [path...]
kupcad dev brep-trace <file>
```

Tools for working on KupCAD itself. The dumps, `bench` and `brep-trace` take one file;
anything more is an error.

| Subcommand | Does |
|---|---|
| `ast-dump` | Writes the syntax tree (`part.kup.dump`): a node per line, indented two spaces per level, with each name's kind (local, upvalue, global, instance variable) and the parameters each def, lambda and block binds. |
| `disasm` | Writes the compiled bytecode (`.disasm`). |
| `lex-dump` | Writes the token stream (`.lex`). |
| `bench` | Times parse, compile, the VM run and the evaluation of the geometry it leaves (a Solid, a Sketch, an Assembly's parts, or an Array of them), each from cold, and prints the median of `--repeat` runs (5 by default). A further run with the profiler gives a table per function (`--no-profile` skips it); `--no-eval` skips the geometry; `--json` prints the medians as JSON. Below the times come two memory figures: `Memory counted`, what the [memory limit](/reference/tooling/configuration/#memory-limits) counts when a run ends, with the geometry's share, the same on every machine; and `Process peak`, the most the whole process held as the operating system counts it, the kernel's working memory included. The script's own output isn't shown. |
| `crash` | Ends the process with a panic or an abort, to check that crash reports are written. |
| `brep-readiness` | Builds each script given (a folder: its `.kup` files, in name order; `examples/` without a path) on the B-Rep engine, as a STEP export does, and prints a line per script: `builds`, or the error naming what the engine still lacks; then how many build. The report succeeds whatever the scripts lack; a path that can't be read fails it. |
| `brep-trace` | Runs the script on the B-Rep engine with the kernel's trace on and writes the body after each phase of each operation into `<file>.trace/` (`001-transform-mapped.json`, `002-transform-checked.json`, …), each a body JSON file. The script's failure, if any, is reported after the phases it left, and fails the command. |

## Crash reports

With `KUPCAD_CRASH_DIR` set to a directory, a crash of any command (a panic, or a fatal signal
such as an abort in the geometry kernel) writes `kupcad-crash-<seconds>-<pid>.txt` there and says
so on stderr. The report holds the version, the platform and build mode, the subcommand, what
happened and, for a panic, the stack, but nothing of the script: not its text, its path or its
other arguments. Without the variable nothing is written. Linux and macOS.
