---
title: Vector
description: A point or a direction of two or three numbers, with dot, cross, length, normalize and angle_to.
sidebar:
  order: 12
---

A `Vector` is a point or a direction: two numbers in the XY plane, or three in space. It adds,
subtracts and scales as a position does, and measures what a model's layout needs: lengths,
distances, angles, the dot and cross products. It is never changed once made; every method
gives a new one.

An Array of numbers is still a point wherever a built-in takes one, and a Vector may be given
in its place: `translate`, `mirror`, a `rotate`'s `axis:` and `about:`, the points of a
`polygon` or a `line`. What a shape measures (`bbox.center`, `center_of_mass`) is an Array,
which `Vector.new` takes.

```kupcad
hole = Vector.new(30, 10, 0)
post = Vector.new(10, 40, 0)
span = post - hole
puts span.inspect                    # Vector(-20, 30, 0)
puts span.length.round(3)            # 36.056
puts hole.lerp(post, 0.5).inspect    # Vector(20, 25, 0)
puts Vector::X.angle_to(span).round(2) # 123.69

plate = cube(x: 50, y: 50, z: 4)
plate - cylinder(r: 2, h: 4).translate(hole) - cylinder(r: 2, h: 4).translate(post)
```

## Vector.new

```kupcad frame="none"
Vector.new(x, y)
Vector.new(x, y, z)
Vector.new(array)
Vector.new(vector)
```

A Vector of two or three numbers, given apart or as an Array (`Vector.new(solid.bbox.center)`).
One of two numbers lies in the XY plane: its `z` is 0, and a sketch's built-ins take it where
they take `[x, y]`.

**Returns:** `Vector`.

**Raises:** `ArgumentError` for one number or more than three; `TypeError` for anything but
numbers; `ValueError` for an Array of fewer than two or more than three, and for a number that
isn't finite.

## Constants

| Constant | Value |
|---|---|
| `Vector::X` | `Vector(1, 0, 0)` |
| `Vector::Y` | `Vector(0, 1, 0)` |
| `Vector::Z` | `Vector(0, 0, 1)` |
| `Vector::ZERO` | `Vector(0, 0, 0)` |

## Operators

```kupcad frame="none"
a + b
a - b
-a
a * number
number * a
a / number
a == b
```

`+` and `-` take a Vector or an Array of numbers on either side: `v + [1, 0, 0]` and
`[1, 0, 0] + v` are both Vectors. (Two Arrays still join: `[1, 2] + [3, 4]` is `[1, 2, 3, 4]`.)
A Vector of two numbers and one of three give one of three. `*` and `/` scale by a Number; there
is no `Vector * Vector`: use `dot` or `cross`.

`==` holds for two Vectors of the same numbers. A Vector equals no Array, and one of two numbers
no one of three, so `Vector.new(3, 4) == Vector.new(3, 4, 0)` is `false`. Vectors that are equal
are the same Map key. For positions that arithmetic made, compare with [`close?`](#close).

**Raises:** `TypeError` for operands the operator doesn't take; `ZeroDivisionError` for `/ 0`;
`RangeError` when a number of the result is beyond the largest number.

```kupcad
a = Vector.new(1, 2, 3)
puts (a + [1, 1, 1]).inspect   # Vector(2, 3, 4)
puts (2 * a - a).inspect       # Vector(1, 2, 3)
puts (-a).inspect              # Vector(-1, -2, -3)
puts a == Vector.new(1, 2, 3)  # true
puts a == [1, 2, 3]            # false
```

## x, y, z

```kupcad frame="none"
v.x
v.y
v.z
v[index]
v.size
v.to_a
```

| Method | Gives |
|---|---|
| `x`, `y`, `z` | One number of it. `z` is 0 for a Vector of two numbers. |
| `v[index]` | The number at 0, 1 or 2, from the end for a negative index; `nil` past them. |
| `size` | 2 or 3: how many numbers it was made of. |
| `to_a` | Its numbers, an Array of two or three. |

```kupcad
v = Vector.new(3, 4)
puts v.x, v.z                # 3, 0
puts v.size                  # 2
puts v.to_a.inspect          # [3, 4]
```

## dot

```kupcad frame="none"
v.dot(other)
```

The dot product with `other`, a Vector or an Array of numbers: positive when the two point the
same way, 0 at right angles.

**Returns:** `Number`.

## cross

```kupcad frame="none"
v.cross(other)
```

The cross product. Of two Vectors in space it is the Vector at right angles to both, by the
right-hand rule. Of two in the XY plane (each of two numbers) it is a Number, the z that Vector
would have: the area of their parallelogram, positive when `other` is counter-clockwise from
`v`.

**Returns:** `Vector`, or `Number` for two Vectors of two numbers.

```kupcad
puts Vector::X.cross(Vector::Y).inspect        # Vector(0, 0, 1)
puts Vector.new(1, 0).cross([0, 2])            # 2
puts Vector.new(1, 2, 3).dot([4, 5, 6])        # 32
```

## length

```kupcad frame="none"
v.length
```

How long the Vector is.

**Returns:** `Number`.

## normalize

```kupcad frame="none"
v.normalize
```

The Vector of length 1 that points the same way.

**Returns:** `Vector`.

**Raises:** `ValueError` for a Vector of no length, which points nowhere.

```kupcad
v = Vector.new(3, 4)
puts v.length                # 5
puts v.normalize.inspect     # Vector(0.6, 0.8)
```

## distance_to

```kupcad frame="none"
v.distance_to(other)
```

How far the two points are apart.

**Returns:** `Number`.

## angle_to

```kupcad frame="none"
v.angle_to(other)
```

The angle between the two directions, in degrees, from 0 to 180. Their lengths don't matter.

**Returns:** `Number`.

**Raises:** `ValueError` when either has no length.

```kupcad
puts Vector.new(1, 1).distance_to([4, 5])          # 5
puts Vector::X.angle_to([1, 1, 0]).round(6)        # 45
```

## lerp

```kupcad frame="none"
v.lerp(other, t)
```

The point `t` of the way from `v` to `other`: `v` at 0, `other` at 1, the middle at 0.5, and
beyond either past them.

**Returns:** `Vector`.

## close?

```kupcad frame="none"
v.close?(other, tolerance = 1e-9)
```

Whether the two are within `tolerance` of each other, as points. Positions that arithmetic made
are rarely exactly equal, so compare them with this, not with `==`.

**Returns:** `Boolean`.

**Raises:** `ValueError` for a negative tolerance.

## zero?

```kupcad frame="none"
v.zero?
```

Whether every number of it is 0.

**Returns:** `Boolean`.

[Transform](/reference/stdlib/transform/) · [Transforms](/reference/geometry/transforms/) ·
[Math](/reference/stdlib/math/)
