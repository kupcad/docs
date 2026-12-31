---
title: Map
description: Key-value tables in insertion order, keyed by Symbols, Strings or any value, with lookup, iteration and transformation methods.
sidebar:
  order: 7
---

A `Map` holds values under keys, in the order the keys were first put in. It is KupCAD's name
for Ruby's Hash.

```kupcad
bolts = { m3: 3.4, m4: 4.5 }     # keyed by the Symbols :m3 and :m4
names = { "lid" => 1, "base" => 2 }
width = 40
size = { width: }                # { width: width }
```

## Keys

`{ width: 10 }` keys by the Symbol `:width`. `{ "w" => 10 }`, `{ k => 10 }` and
`{ part.name => 10 }` key by the value before `=>`, whatever it is. A Symbol key and a String
key are different keys: `m[:a]` and `m["a"]` are two entries. (A JSON file's objects are
[JsonObjects](/reference/stdlib/json-object/), which find a key by either.)

A key is found as `==` compares it: an Array, a Map or a Range by what it holds, so
`{ [1, 2] => :a }[[1, 2]]` is `:a`. An Array changed after it keys an entry no longer finds
it. Numbers are one type, so `1` and `1.0` are the same key.

## Reading and writing

`m[key]` is the value under `key`, or `nil` when there is none. `m[key] = value` puts a value
in, at the end for a new key and in its place for one already there. `==` compares two Maps by
their entries, in any order.

```kupcad
m = { m3: 3, m4: 4 }
puts m[:m3]               # 3
puts m[:m5].inspect       # nil
m[:m5] = 5
puts m.inspect            # {m3: 3, m4: 4, m5: 5}
puts({ a: 1, b: 2 } == { b: 2, a: 1 })   # true
```

## Map.new

```kupcad frame="none"
Map.new
```

An empty Map, the same as `{}`. **Returns:** `Map`.

## Lookup

### fetch

```kupcad frame="none"
m.fetch(key)
m.fetch(key, default)
```

The value under `key`. Without one, `default` when it is given (`nil` too), else a `KeyError`
naming the key and the keys the Map has.

**Returns:** the value.

**Raises:** `KeyError` for a missing key without a default.

### get

```kupcad frame="none"
m.get(key, default)
```

The value under `key`, or `default` when there is none. Both arguments are required.
**Returns:** the value.

### dig

```kupcad frame="none"
m.dig(key, *more)
```

What the keys lead to, through nested Maps and Arrays: each step is a key into a Map (a String
or a Symbol into a JsonObject) or a whole number into an Array (negative from the end). Where a
step finds nothing the result is `nil`, as in Ruby. (A JsonObject's `dig` raises there
instead.)

**Returns:** the value, or `nil`.

**Raises:** `TypeError` for a step into a value that has no entries (a Number, a String).

### key?

```kupcad frame="none"
m.key?(key)
```

Whether the Map has an entry under `key`. **Returns:** `Boolean`.

```kupcad
holes = { m3: 3.4, m4: 4.5 }
puts holes.fetch(:m3)           # 3.4
puts holes.fetch(:m5, 5.5)      # 5.5
puts holes.get(:m6, 0)          # 0
puts holes.key?(:m4)            # true
spec = { bolts: [{ d: 3, len: 10 }] }
puts spec.dig(:bolts, 0, :len)  # 10
puts spec.dig(:nuts, 0).inspect # nil
```

## Size and contents

### size

```kupcad frame="none"
m.size
m.length
```

How many entries the Map holds. **Returns:** `Number`.

### empty?

```kupcad frame="none"
m.empty?
m.blank?
```

Whether it holds no entries; `blank?` says the same of a Map (it differs on a String, where
spaces alone are blank: [String](/reference/stdlib/string/#blank)). **Returns:** `Boolean`.

### keys

```kupcad frame="none"
m.keys
m.values
```

The keys, or the values, in insertion order. **Returns:** `Array`.

### to_a

```kupcad frame="none"
m.to_a
```

The entries as `[key, value]` pairs, in order. **Returns:** `Array`.

## Changing

### delete

```kupcad frame="none"
m.delete(key)
```

Removes the entry under `key`. The other entries keep their order, and a key put in again
afterwards goes last. It takes the same time however big the Map is.

**Returns:** the removed value, or `nil` when there was none.

### merge

```kupcad frame="none"
m.merge(other)
```

A new Map of `m`'s entries and then `other`'s, a value of `other` replacing `m`'s under the
same key (in `m`'s place). `m` is left as it was. **Returns:** `Map`.

### symbolize_keys

```kupcad frame="none"
m.symbolize_keys(deep: false)
m.stringify_keys(deep: false)
```

A new Map whose String keys are Symbols, or whose Symbol keys are Strings. Only the Map's own
keys change, unless `deep: true`: then those of the Maps in it, and of the Maps in its Arrays,
change too, at every level, each a new Map or Array. Data a JSON file gave (a JsonObject's
`to_h`) is keyed by Strings at every level, which `symbolize_keys(deep: true)` makes Symbols.
When two keys become one (`"a"` and `:a`), the later entry's value is kept. `m` is left as it
was.

**Returns:** `Map`.

**Raises:** `ValueError` with `deep: true` past 256 levels of nesting, a Map that holds itself;
`ArgumentError` for any other argument.

### slice

```kupcad frame="none"
m.slice(*keys)
m.except(*keys)
```

A new Map of the entries under those keys, in the order given (`slice`; a key the Map hasn't is
left out), or of the entries without them (`except`). `m` is left as it was. **Returns:** `Map`.

```kupcad
defaults = { width: 20, depth: 10 }
spec = defaults.merge({ width: 40 })
puts spec.inspect                   # {width: 40, depth: 10}
spec.delete(:depth)
puts spec.keys.inspect              # [:width]
puts({ "w" => 1 }.symbolize_keys.inspect)   # {w: 1}
nested = { "gear" => { "teeth" => 12 }, "holes" => [{ "d" => 3 }] }
puts nested.symbolize_keys(deep: true).inspect   # {gear: {teeth: 12}, holes: [{d: 3}]}
puts defaults.slice(:depth).inspect          # {depth: 10}
puts defaults.except(:depth).inspect         # {width: 20}
```

## Iteration

A block given the entries gets the key and the value as two parameters, `|key, value|`. It is
given the entries there when it began, each with its value when its turn comes: one the block
deletes before its turn isn't given, and one it adds isn't either (a key deleted and put again
is an added one, at the end). A `for` loop over a Map does the same: `for key, value in m`.
Neither copies the Map: leaving at the first entry costs one step, however long the Map is. A `break value` in the block ends the iteration with that
value.

### each

```kupcad frame="none"
m.each { |key, value| ... }
```

Calls the block with each entry. **Returns:** the Map.

### map

```kupcad frame="none"
m.map { |key, value| ... }
m.map
```

The block's result for each entry, or the `[key, value]` pairs without a block.
**Returns:** `Array`.

### filter

```kupcad frame="none"
m.filter { |key, value| ... }
m.reject { |key, value| ... }
```

A new Map of the entries the block is truthy for, or (`reject`) false or `nil` for.
**Returns:** `Map`.

### transform_values

```kupcad frame="none"
m.transform_values { |value| ... }
```

A new Map of the same keys, each with the block's result for its value. **Returns:** `Map`.

### transform_keys

```kupcad frame="none"
m.transform_keys { |key| ... }
```

A new Map of the same values, each under the block's result for its key; when two keys become
one, the later entry's value is kept. **Returns:** `Map`.

```kupcad
clearance = { m3: 3.4, m4: 4.5, m5: 5.5 }
clearance.each { |size, d| puts "#{size}: #{d} mm" }
puts clearance.filter { |size, d| d < 5 }.keys.inspect       # [:m3, :m4]
puts clearance.transform_values { |d| d + 0.2 }.inspect      # {m3: 3.6, m4: 4.7, m5: 5.7}
labels = clearance.map { |size, d| "#{size}=#{d}" }
puts labels.inspect                                          # ["m3=3.4", "m4=4.5", "m5=5.5"]
```

## Searching and ordering

Ruby's Enumerable methods, the block given each entry's key and value. An entry they return is
a `[key, value]` pair.

### count

```kupcad frame="none"
m.count
m.count { |key, value| ... }
```

How many entries there are, or how many make the block truthy. **Returns:** `Number`.

### any?

```kupcad frame="none"
m.any?
m.any? { |key, value| ... }
m.all? { |key, value| ... }
m.none? { |key, value| ... }
```

Whether any entry, every entry, or no entry makes the block truthy; without a block, whether the
Map has entries (`any?`), `true` (`all?`), or has none (`none?`). Each stops at the first entry
that settles the answer. **Returns:** `Boolean`.

### find

```kupcad frame="none"
m.find { |key, value| ... }
```

The first entry the block is truthy for. **Returns:** `[key, value]`, or `nil`.

### sort_by

```kupcad frame="none"
m.sort_by { |key, value| ... }
m.min_by { |key, value| ... }
m.max_by { |key, value| ... }
```

The entries ordered by the block's result (Numbers or Strings, as
[`Array#sort_by`](/reference/stdlib/array/#sort_by) orders), or the entry with the least or the
greatest; the first of equal ones. **Returns:** an `Array` of `[key, value]` pairs
(`sort_by`), a `[key, value]` pair or `nil` (`min_by`, `max_by`).

### sum

```kupcad frame="none"
m.sum { |key, value| ... }
```

The block's results added up, as [`Array#sum`](/reference/stdlib/array/#sum) adds; 0 for an
empty Map. **Returns:** `Number`.

### group_by

```kupcad frame="none"
m.group_by { |key, value| ... }
```

A Map from each group the block gives to its entries, `[key, value]` pairs in their order.
**Returns:** `Map`.

```kupcad
stock = { bolt: 40, nut: 80, washer: 20 }
puts stock.count { |part, n| n > 30 }                # 2
puts stock.any? { |part, n| n == 0 }                 # false
puts stock.find { |part, n| n > 50 }.inspect         # [:nut, 80]
puts stock.sort_by { |part, n| n }.inspect           # [[:washer, 20], [:bolt, 40], [:nut, 80]]
puts stock.min_by { |part, n| n }.inspect            # [:washer, 20]
puts stock.sum { |part, n| n }                       # 140
puts stock.transform_keys { |part| part.to_s }.inspect   # {"bolt" => 40, "nut" => 80, "washer" => 20}
```
