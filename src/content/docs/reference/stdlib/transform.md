---
title: Transform
description: A move, turn, scale or mirror as a value, to join, undo, and apply to points and shapes.
sidebar:
  order: 13
---

A `Transform` is a move, a turn, a scale and a mirror, or any of them one after another, as a
value. It is built with the names and arguments that move a shape, so it answers what a shape's
own methods can't: where a point of the shape ends up, how to bring one back, and how to move
several things the same way. It is never changed once made; every method gives a new one.

```kupcad
bracket = cube(x: 40, y: 20, z: 5) - cylinder(r: 3, h: 5).translate(30, 10, 0)

seat = Transform.new.rotate(z: 30).translate(x: 100)
moved = bracket.transform(seat)

# Where the hole is now: the same steps, applied to its centre
hole = seat.apply([30, 10, 0])
puts hole.inspect                        # Vector(120.98076211353316, 23.660254037844386, 0)
puts seat.inverse.apply(hole).close?([30, 10, 0]) # true

moved + cylinder(r: 1, h: 20).translate(hole)
```

## Transform.new

```kupcad frame="none"
Transform.new
Transform.new(matrix)
```

Without an argument, the Transform that moves nothing. With one, the Transform of the twelve
numbers [`solid.transform`](/reference/geometry/transforms/#transform) takes: column-major, the
images of x, y and z, then the translation.

**Returns:** `Transform`.

**Raises:** `ValueError` for an Array that isn't twelve finite numbers; `TypeError` for anything
else.

## translate, rotate, scale, mirror

```kupcad frame="none"
Transform.translate(...)
Transform.rotate(...)
Transform.scale(...)
Transform.mirror(...)

t.translate(...)
t.rotate(...)
t.scale(...)
t.mirror(...)
```

Each takes exactly what the shape's method of its name takes
([translate](/reference/geometry/transforms/#translate),
[rotate](/reference/geometry/transforms/#rotate) with its `axis:` and `about:`,
[scale](/reference/geometry/transforms/#scale),
[mirror](/reference/geometry/transforms/#mirror)), and refuses what it refuses. On the class it
gives the Transform of that one step; on a Transform it gives that Transform followed by the
step, so a chain reads in the order a shape's does:

```kupcad
t = Transform.new.rotate(z: 90).translate(x: 10)
puts t.apply([1, 0, 0]).inspect          # Vector(10, 1, 0)

same = cube(2).rotate(z: 90).translate(x: 10)
puts cube(2).transform(t).bbox.min == same.bbox.min # true
```

**Returns:** `Transform`.

## Operators

```kupcad frame="none"
a * b
t * point
a == b
```

`a * b` joins two Transforms: it moves as `b` does, then as `a`, so `(a * b).apply(p)` is
`a.apply(b.apply(p))`. That is the other way round from a chain, where
`b.translate(...)` adds its step after `b`. `t * point` is [`t.apply(point)`](#apply).

`==` holds for two Transforms of the same twelve numbers, and equal ones are the same Map key.
For Transforms built two ways, compare with [`close?`](#close).

```kupcad
move = Transform.translate(x: 10)
turn = Transform.rotate(z: 90)
puts (move * turn).apply([1, 0, 0]).inspect  # Vector(10, 1, 0)
puts (turn * move).apply([1, 0, 0]).inspect  # Vector(0, 11, 0)
puts move * turn == turn.translate(x: 10)    # true
```

## apply

```kupcad frame="none"
t.apply(point)
```

Where the Transform puts `point`, a Vector or an Array of numbers. A point of two numbers lies
in the XY plane and stays one of two.

**Returns:** `Vector`.

**Raises:** `ValueError` for a point of two numbers when the Transform moves the XY plane out
of itself (it tilts it, or moves it along z): give the point as `[x, y, 0]`.

## apply_direction

```kupcad frame="none"
t.apply_direction(vector)
```

Where the Transform points a direction: turned, scaled and mirrored as a point is, but not
moved. For a normal or an axis, which has no position.

**Returns:** `Vector`.

```kupcad
t = Transform.new.rotate(z: 90).translate(5, 5, 5)
puts t.apply([1, 0, 0]).inspect            # Vector(5, 6, 5)
puts t.apply_direction([1, 0, 0]).inspect  # Vector(0, 1, 0)
```

## inverse

```kupcad frame="none"
t.inverse
```

The Transform that undoes this one: `t.inverse.apply(t.apply(p))` is `p`, to within rounding.

**Returns:** `Transform`.

**Raises:** `ValueError` for a Transform that flattens what it moves (its determinant is 0),
which nothing undoes.

## determinant

```kupcad frame="none"
t.determinant
```

The factor the Transform grows volumes by: 1 for a move or a turn, 8 for `scale(2)`, negative
for one that mirrors.

**Returns:** `Number`.

## translation

```kupcad frame="none"
t.translation
```

Where the Transform puts the origin.

**Returns:** `Vector`.

## to_a

```kupcad frame="none"
t.to_a
```

Its twelve numbers, as `Transform.new` and `solid.transform` take them.

**Returns:** `Array`.

## identity?

```kupcad frame="none"
t.identity?
```

Whether the Transform moves nothing.

**Returns:** `Boolean`.

## close?

```kupcad frame="none"
t.close?(other, tolerance = 1e-9)
```

Whether each number of the two Transforms is within `tolerance` of the other's.

**Returns:** `Boolean`.

**Raises:** `ValueError` for a negative tolerance; `TypeError` when `other` is no Transform.

```kupcad
a = Transform.rotate(z: 30)
b = Transform.rotate(z: 10).rotate(z: 20)
puts a.close?(b)                         # true
puts Transform.scale(2).determinant      # 8
puts Transform.mirror(x: 1).determinant  # -1
puts Transform.translate(1, 2, 3).translation.inspect # Vector(1, 2, 3)
```

## Moving a shape

[`shape.transform(t)`](/reference/geometry/transforms/#transform) moves a Solid by a Transform,
and lands it where the same steps chained on the shape put it. A Sketch lies in the XY plane,
so it takes a Transform that keeps it there (moves in x and y, a turn about z, a mirror across a
line in the plane) and refuses one that tilts it or lifts it.

[Vector](/reference/stdlib/vector/) · [Transforms](/reference/geometry/transforms/)
