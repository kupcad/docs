---
title: Data
description: Records with named members, made by Data.define, compared by their values and never changed in place.
sidebar:
  order: 14
---

`Data.define` makes a class of records: values with named members, such as a bearing's bore,
outer diameter and width, or a screw size's diameter and pitch. A record is made with every
member given, read by name, compared and used as a Map key by its members, and never changed
once made: `with` makes a changed copy. It is Ruby's `Data`.

A Map holds the same values, but a misspelt key reads as `nil` (`spec[:widht]`) and any key can
be added. A record's members are fixed by its class, and getting one wrong is an error that
names it.

```kupcad
Bearing = Data.define(:bore, :outer, :width)
b608 = Bearing.new(bore: 8, outer: 22, width: 7)
puts b608.outer                          # 22
puts b608.inspect                        # #<data Bearing bore=8, outer=22, width=7>
puts b608 == Bearing.new(8, 22, 7)       # true
wide = b608.with(width: 9)
puts wide.width                          # 9
puts b608.width                          # 7

seat = cylinder(d: b608.outer, h: b608.width)
cube(x: 30, y: 30, z: b608.width, center: true) - seat
```

## Data.define

```kupcad frame="none"
Data.define(*members)
```

A new record class with these members, Symbols (or Strings), each a lower-case name, none
twice. A class with no members is allowed. It takes the name of the constant it is first
assigned to: `Point = Data.define(:x, :y)` is `Point`.

**Returns:** `Class`.

**Raises:** `ArgumentError` for a name that isn't a lower-case name, or one given twice;
`TypeError` for a member that isn't a Symbol or a String.

## new

```kupcad frame="none"
Point.new(x, y)
Point.new(x: x, y: y)
```

A record of the class, its members given by position (all of them, in order) or by keyword
(all of them, by name). One argument that is a Map of Symbol keys is taken as the keywords, so a
record of one member holding such a Map is made by keyword: `Cfg.new(opts: { a: 1 })`.

**Returns:** the record.

**Raises:** `ArgumentError` naming a missing member, an unknown one, or a count that doesn't
match. `Data.new` itself is a `NoMethodError`: make a class with `Data.define` first.

## Reading

A member is read by its name: `b608.outer`. Inside the class's own methods, a member is
`self.outer`, as any method of the instance is (see
[Methods](/reference/language/methods/#calling)).

### to_h

```kupcad frame="none"
r.to_h
```

A Map from each member, a Symbol, to its value. **Returns:** `Map`.

### members

```kupcad frame="none"
r.members
Point.members
```

The member names, Symbols in order, of a record or of its class. **Returns:** `Array`.

```kupcad
Point = Data.define(:x, :y)
p = Point.new(3, 4)
puts p.to_h.inspect            # {x: 3, y: 4}
puts Point.members.inspect     # [:x, :y]
```

## Changing

A record never changes. Setting a member, from outside (`p.x = 1`) or in one of its methods
(`@x = 1`), is a `FrozenError`.

### with

```kupcad frame="none"
r.with(**changes)
```

A copy with the members named changed; the record itself when none are.

**Returns:** a record of the same class. **Raises:** `ArgumentError` for a member it hasn't, or
an argument that isn't a keyword.

```kupcad
Point = Data.define(:x, :y)
a = Point.new(1, 2)
b = a.with(y: 5)
puts b.inspect      # #<data Point x=1, y=5>
puts a.inspect      # #<data Point x=1, y=2>
```

## Equality and printing

Two records are `==` when they are of one class and their members are `==`; a record of another
class with the same members is not equal. The same goes for a Map key, `include?`, `uniq` and
`tally`. A record prints as `#<data Point x=1, y=2>`, from `puts` and `inspect` alike, unless its
class defines `to_s`.

## Methods

A record class takes methods like any class: reopen it, or make it the superclass of a class of
your own. A method reads the members as `self.name`. Defining `<=>` and including
[Comparable](/reference/stdlib/comparable/) orders the records.

```kupcad
class Screw < Data.define(:d, :pitch)
  def clearance = self.d + 0.4
  def to_s = "M#{self.d}x#{self.pitch}"
end

m3 = Screw.new(3, 0.5)
puts m3                    # M3x0.5
puts m3.clearance          # 3.4
```

```kupcad
Point = Data.define(:x, :y)
class Point
  def dist = Math.hypot(self.x, self.y)
end
puts Point.new(3, 4).dist  # 5
```
