---
title: Configuration
description: The .kupcad.json settings file, and the environment variables kupcad reads.
sidebar:
  order: 2
---

A project's settings live in `.kupcad.json`: the lint rules' levels, the formatter's widths and
the memory limits. `kupcad check`, `kupcad fmt`, `kupcad build` and the editor all read the same
file.

```json
{
  "lint": { "unused-variable": "off", "self-subtraction": "error" },
  "fmt": { "line_width": 120 },
  "vm_memory_limit": 2000000000
}
```

## Where it is found

The `.kupcad.json` that applies to a script is the one in the script's folder or the nearest
folder above it, as git finds a repository, so a project's settings hold in every folder of it,
and a subfolder's own hold for the files in it, whatever directory a command starts in:
`kupcad check sub/a.kup` reads `sub/.kupcad.json` when there is one. `kupcad build`, `run`,
`check` and `fmt` each read the settings of each file they are given. The editor looks
the same way from each document's folder, so it lints and formats as `kupcad check` and
`kupcad fmt` do. `kupcad fmt --stdin` reads the current folder's.

`kupcad check --config <file>` and `kupcad fmt --config <file>` read the settings from `<file>`
instead, for every file. Settings that can't be read fail the files they hold for.

## Settings

| Key | Type | Default | Description |
|---|---|---|---|
| `lint` | object | every rule at its default | Each [lint rule](/reference/tooling/lint-rules/)'s level, by its id: `"off"`, `"info"`, `"warning"` or `"error"`. |
| `fmt.line_width` | integer | `100` | The longest line the [formatter](/reference/tooling/formatter/) keeps a call, list or chain on. |
| `fmt.indent_width` | integer | `2` | Spaces per indentation level. |
| `fmt.sort_imports` | boolean | `true` | Sort a run of imports by path. |
| `vm_memory_limit` | integer | none | The most script memory a run may hold, in bytes. See [Memory limits](#memory-limits). |
| `compiler_memory_limit` | integer | none | The most memory `kupcad check` may use to parse one file, in bytes. |

A key the file doesn't have, or a value it can't take, is an error that gives its line and
column, so a mistyped rule is never silently ignored:

```text
Error: .kupcad.json:1:30: unknown setting (see the lint rules with `kupcad check --help`)
Error: .kupcad.json:1:38: unknown value (a lint rule's level is off, info, warning or error)
```

A rule set to `"error"` fails `kupcad check`, which makes it a CI gate.

## Memory limits

`vm_memory_limit` caps the memory a script's model takes, in two parts counted together.

- **The script's own values:** strings, arrays, maps, instances, the text a built-in writes as
  it grows (an interpolated or `%`-formatted String, an `inspect`, what `puts` and `warn`
  print), and the tables of the geometry graph it builds (a loop of transforms adds a node
  each).
- **The geometry it has made:** the mesh of every Solid and Sketch evaluated so far (measured,
  cut, joined, exported), counted by its vertices and triangles, and the B-Rep engine's bodies
  by their tables. A shape only described, not yet evaluated, takes none. A shape moved
  counts as a mesh of its own.

Garbage is collected before a new object would cross the limit, so what the script no longer
holds doesn't count, a shape's mesh included.

Each value is counted at what it takes, the memory kupcad keeps for it besides its own, so the
process stays near the limit: within about 1.5 times it for a script of millions of short strings,
and closer for larger values. A mesh is counted at what its arrays hold; the kernel's working
memory while one operation runs comes on top, and can't be counted until the operation is done.
So under a memory limit one operation makes no more vertices than the limit has room for, at
1 KiB a vertex (what the kernel holds at its peak), or than `max_vertices`
([Engine settings](/reference/geometry/engine-settings/)) when that is fewer: 524,288 under
`512MB`, about 4 million under 4 GiB. One that would make more is a `GeometryError` before it
runs:

```text
GeometryError: offset would produce about 4320096 vertices, above the 524288 the memory limit of 536870912 bytes has room for; lower the resolution (segments:) or simplify the model
```

A run that needs more raises an `OutOfMemoryError` naming the limit and, where it is known, what
couldn't grow:

```text
OutOfMemoryError: the script exceeded its memory limit of 2000000 bytes (Array#push)
OutOfMemoryError: the script exceeded its memory limit of 64000000 bytes (union: the model's geometry holds 81264304 bytes)
```

The second is geometry past the limit: the operation named made a result that took the model
over, and that result isn't kept.

The script can rescue it; memory comes back once nothing holds it. The error is built in a 64 KB
reserve past the limit, so it can be raised however full the memory is, but a script that keeps
the errors it rescues uses the reserve up and then stops.

| Command | Memory limit | Instruction limit |
|---|---|---|
| `kupcad build`, `kupcad run` (a single run) | `--memory-limit`, `KUPCAD_MEMORY_LIMIT`, `vm_memory_limit`, or none | none |
| `kupcad build --watch`, `kupcad run --watch`, the language server | `--memory-limit`, `KUPCAD_MEMORY_LIMIT`, `vm_memory_limit`, or 4 GiB | 100 million |

The limit comes from the first of these that is set: the `--memory-limit` option of `build`,
`run` and `lsp`; the `KUPCAD_MEMORY_LIMIT` environment variable; the project's
`vm_memory_limit`. The option and the variable take a whole number with a unit, `512MB` or
`8GB` (`KB` and `B` too, 1024-based), or bytes alone. They are for whoever runs a project they
didn't write: the desktop app and the VS Code extension pass their memory limit setting (8 GB
by default) as the option, for the preview and an export alike, and a CI job sets the
variable once for every command. A project's `vm_memory_limit` can't lift them, as a
parameter's default can't override `-p`.

```sh
kupcad build part.kup -o part.stl --memory-limit 2GB
KUPCAD_MEMORY_LIMIT=2GB kupcad run check.kup
```

## Environment variables

| Variable | Description |
|---|---|
| `KUPCAD_MEMORY_LIMIT` | The most script memory a run may hold, as `512MB` or `8GB`, when `--memory-limit` isn't given; it wins over the project's `vm_memory_limit`. Empty counts as unset. See [Memory limits](#memory-limits). |
| `KUPCAD_HOME` | The package store, an absolute path. Default `~/.kupcad`; empty counts as unset, and a relative path is an error. See [Packages](/reference/inputs/packages/#the-store). |
| `KUPCAD_VIEWPORT_PORT` | The port the language server's viewport socket prefers. Default `9001`; when it is taken, a free port is used and reported to the editor. |
| `KUPCAD_CRASH_DIR` | A directory to write crash reports to. Unset, none are written. See [Crash reports](/reference/tooling/cli/#crash-reports). |
| `KUPCAD_NO_PROGRESS` | Set and not empty, turns the progress line off. It shows only on an interactive terminal anyway: never when stderr is piped or redirected, in CI or with `TERM=dumb`. See [Common behaviour](/reference/tooling/cli/#common-behaviour). |
| `CI` | Set and not empty (as CI services set it), no progress line is shown. |
| `NO_COLOR` | Set and not empty, turns coloured output off. |
| `CLICOLOR_FORCE` | Set and not empty, keeps coloured output when it is piped or redirected. |
