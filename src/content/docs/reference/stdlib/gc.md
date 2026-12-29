---
title: GC
description: The garbage collector of a script's memory, to run a collection or read how much it holds.
sidebar:
  order: 19
---

`GC` is the garbage collector of the script's memory: the strings, arrays, maps and instances
it makes. It collects on its own, and before memory would cross the project's
`vm_memory_limit` (see [Configuration](/reference/tooling/configuration/)), so a script rarely
needs it. The meshes of the shapes a script has evaluated count against that limit too, and a
collection frees those no shape uses any more.

## collect

```kupcad frame="none"
GC.collect
```

Runs a collection now, freeing what the script no longer holds. **Returns:** `nil`.

## bytes_allocated

```kupcad frame="none"
GC.bytes_allocated
```

How many bytes the memory limit counts now: the script's own values, the geometry graph it has
built, and the meshes of the shapes evaluated so far (see
[Memory limits](/reference/tooling/configuration/#memory-limits)). It is what the limit is
compared with, the same on every platform, not what the operating system reports for the
process. **Returns:** `Number`.

```kupcad
before = GC.bytes_allocated
scratch = (0...10000).map { |i| [i, i * 2] }
scratch = nil
GC.collect
puts GC.bytes_allocated <= before + 100_000   # true

ball = sphere(r: 10, segments: 64)
described = GC.bytes_allocated
ball.volume                                    # evaluates it: now it has a mesh
puts GC.bytes_allocated - described > 100_000  # true
```
