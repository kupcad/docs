---
title: Comparable
description: The module that gives a class with <=> the comparisons <, <=, >, >=, between? and clamp, and sorting.
sidebar:
  order: 15
---

A class that defines `<=>` and includes `Comparable` gets `<`, `<=`, `>`, `>=`, `between?` and
`clamp`, each from what `<=>` says. Array's `sort`, `min`, `max` and `minmax` order its
instances by `<=>` too. It is Ruby's `Comparable`.

`<=>` gives a Number whose sign is the order: negative when the receiver goes first, positive
when the other does, 0 when they tie. It gives `nil` when the two don't compare. It is the one
operator a class may define: `def ==(other)`, `def <(other)` and the rest are syntax errors.

```kupcad
class Size
  include Comparable
  attr_reader :mm

  def initialize(mm)
    @mm = mm
  end

  def <=>(other) = self.mm <=> other.mm
end

small = Size.new(3)
large = Size.new(8)
puts small < large                                      # true
puts Size.new(5).between?(small, large)                 # true
puts Size.new(12).clamp(small, large).mm                # 8
puts [large, small, Size.new(5)].sort.map { |s| s.mm }.inspect   # [3, 5, 8]
puts [large, small].min.mm                              # 3
```

## Methods

```kupcad frame="none"
a < b
a <= b
a > b
a >= b
a.between?(min, max)
a.clamp(min, max)
```

| Method | Gives |
|---|---|
| `<`, `<=`, `>`, `>=` | Whether `a <=> b` is below 0, at most 0, above 0, at least 0. |
| `between?(min, max)` | Whether `a` is at least `min` and at most `max`. |
| `clamp(min, max)` | `min` when `a` is below it, `max` when above, `a` otherwise. |

`a <=> b` itself calls the method on any instance whose class defines it, Comparable or not; on
an instance whose class doesn't, it is `nil`.

**Raises:** `NoMethodError` when the class includes Comparable but defines no `<=>`;
`ArgumentError` when `<=>` gives `nil` (`comparison of Size with Size failed`), or for `clamp`
with its bounds the wrong way round; `TypeError` when `<=>` gives anything but a Number or `nil`.
An error raised inside `<=>` is raised by the comparison.

## Equality

`==` is not Comparable's, unlike Ruby: it stays what it is for the instance, itself only, or a
[Data](/reference/stdlib/data/) record's members. A Map's keys, `include?` and `uniq` compare
the same way, without calling a script's method. A class whose values should be equal by
content is best a Data class, which can include Comparable too.

```kupcad
Width = Data.define(:mm)
class Width
  include Comparable
  def <=>(other) = self.mm <=> other.mm
end
puts Width.new(4) < Width.new(6)     # true
puts Width.new(4) == Width.new(4)    # true
```
