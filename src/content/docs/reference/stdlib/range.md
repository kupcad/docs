---
title: Range
description: Spans of numbers, inclusive or exclusive, with an optional step, to iterate, test and turn into Arrays.
sidebar:
  order: 8
---

A `Range` is a span of numbers: `a..b` includes `b`, `a...b` leaves it out. It counts by 1
unless given a step with [`step`](#step), which may be negative or a fraction. Ranges are
values that never change.

```kupcad
puts (1..4).to_a.inspect               # [1, 2, 3, 4]
puts (1...4).to_a.inspect              # [1, 2, 3]
puts (0..1).step(0.25).to_a.inspect    # [0, 0.25, 0.5, 0.75, 1]
puts (10..0).step(-5).to_a.inspect     # [10, 5, 0]
```

A Range's ends are Numbers. Between two one-character Strings, `..` and `...` make an Array of
the characters instead: `"a".."c"` is `["a", "b", "c"]`.

Iterating with a block (`each`, a `for` loop) has no length limit, as a `while` loop has none.
Building an Array (`to_a`, the Array `map` returns) is capped at 10,000,000 values.

`==` compares two Ranges by their ends, step and exclusivity. A Range indexes an Array or a
String: `a[1..2]`.

## Iteration

### each

```kupcad frame="none"
r.each { |n| ... }
```

Calls the block with each number of the Range in turn. A `break value` ends it with that value.

**Returns:** the Range.

**Raises:** `ArgumentError` without a block.

### map

```kupcad frame="none"
r.map { |n| ... }
```

The block's result for each number. **Returns:** `Array`.

**Raises:** `ArgumentError` without a block; `ValueError` for more than 10,000,000 numbers.

### step

```kupcad frame="none"
r.step(n)
```

A Range with the same ends that counts by `n`. A negative step counts down, from the first end
to the second.

**Returns:** `Range`.

**Raises:** `ValueError` for a step of 0 or one that isn't finite.

### filter

```kupcad frame="none"
range.filter { |i| ... }
range.reject { |i| ... }
```

The values the block is truthy for (`filter`; Ruby's `select`), or false or nil for (`reject`),
as an Array: an Array's `filter` and `reject` over the Range's values.

**Returns:** an Array.

```kupcad
puts (0...6).filter { |i| i.even? }.inspect   # [0, 2, 4]
puts (0...6).reject { |i| i.even? }.inspect   # [1, 3, 5]
```

### each_with_index

```kupcad frame="none"
r.each_with_index { |i, index| ... }
r.each_slice(n)
r.zip(*others)
r.flat_map { |i| ... }
```

An Array's methods over the Range's numbers: `each_with_index` gives each with its position (and
returns the Range), `each_slice(n)` the numbers `n` at a time, `zip` them paired with the items
of `others`, `flat_map` the block's Arrays joined. See [Array](/reference/stdlib/array/).

**Raises:** `ValueError` for more than 10,000,000 numbers, as `to_a`.

```kupcad
puts (1..5).each_slice(2).inspect               # [[1, 2], [3, 4], [5]]
puts (1..3).zip([:a, :b, :c]).inspect           # [[1, :a], [2, :b], [3, :c]]
puts (1..3).flat_map { |i| [i, -i] }.inspect    # [1, -1, 2, -2, 3, -3]
```

### to_a

```kupcad frame="none"
r.to_a
```

The numbers of the Range. **Returns:** `Array`.

**Raises:** `ValueError` for more than 10,000,000 numbers; iterate with `each` instead.

```kupcad
holes = (0...6).map { |i| cylinder(r: 1.5, h: 5).translate(x: i * 10) }
for t in (0..1).step(0.5)
  puts t                     # 0, 0.5, 1
end
squares = (1..3).map { |i| i * i }
puts squares.inspect         # [1, 4, 9]
```

## Inspection

### size

```kupcad frame="none"
r.size
r.length
r.count
r.count { |x| ... }
```

How many numbers the Range yields, worked out without iterating it; with a block, how many of
them make the block truthy (`(1..10).count { |i| i.even? }` is `5`). **Returns:** `Number`.

### sum

```kupcad frame="none"
r.sum
r.sum { |i| ... }
```

The numbers added up, worked out without walking them, so a Range of any size sums at once
(`(1..1_000_000_000).sum`); with a block, the block's results added up, as an Array's `sum`
adds. 0 for an empty Range.

**Returns:** `Number`. **Raises:** `RangeError` when the total is past the largest Number.

### min

```kupcad frame="none"
r.min
r.max
```

The least, or the greatest, number the Range yields; `nil` when it yields none
(`(5..1).min`). **Returns:** `Number` or `nil`.

### include?

```kupcad frame="none"
r.include?(x)
r.cover?(x)
```

Whether the Number `x` lies between the ends (the second end too for `..`). `x` need not fall
on a step: `(1..4).include?(2.5)` is `true`. Anything that isn't a Number is `false`. A Range
in a `case`/`when` matches the same way.

**Returns:** `Boolean`.

### first

```kupcad frame="none"
r.first
r.last
```

The first end, or the second end as written, even for an exclusive Range (`(1...4).last` is
`4`). They take no count. **Returns:** `Number`.

### exclusive?

```kupcad frame="none"
r.exclusive?
```

Whether the Range leaves its second end out (`...`). **Returns:** `Boolean`.

### to_s

```kupcad frame="none"
r.to_s
```

The Range as `puts` prints it: `1..4`. **Returns:** `String`.

```kupcad
r = 1...4
puts r.size              # 3
puts r.include?(4)       # false
puts r.last              # 4
puts r.exclusive?        # true
puts (1..100).sum        # 5050
puts (0..10).step(3).max # 9
puts (1..10).step(3).size   # 4
```
