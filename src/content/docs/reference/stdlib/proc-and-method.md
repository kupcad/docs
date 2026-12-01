---
title: Proc and Method
description: The callable values, lambdas and captured blocks (Proc) and bound methods (Method), and how they are called.
sidebar:
  order: 10
---

KupCAD has two kinds of callable value. A `Proc` is a lambda (`->(x) { ... }` or
`-> do ... end`) or a block captured with a `&blk` parameter. A `Method` is a method bound to
its receiver, from [`obj.method(:name)`](/reference/stdlib/object/#method). Both are values:
they are stored, passed and returned like any other, and called with `.call`. How lambdas and
blocks behave (`return`, `break`, closures) is on
[Blocks and lambdas](/reference/language/blocks-and-lambdas/).

```kupcad
double = ->(x) { x * 2 }
puts double.call(4)               # 8
puts double.class                 # Proc

round_to = 3.14159.method(:round)
puts round_to.call(2)             # 3.14
puts round_to.class               # Method
```

## call

```kupcad frame="none"
callable.call(*args, **keywords)
callable.call
```

Calls the lambda, block or method with the arguments given, which may be spread from an Array
(`*xs`) or a Map (`**opts`). Like any method call, it needs no parentheses without arguments.
The callable itself is the bare name: `f` is the value and `f(3)` is a `TypeError`. There is
no `f.()` or `f[3]`.

A Proc is lenient about its arguments, as a block is: a missing one is `nil` and an extra one
is dropped. A Method checks them as its method does: `apply(1, 2)` to a method of one
parameter is an `ArgumentError`.

**Returns:** what the callable returns.

```kupcad
plate = ->(w, h = 10, thickness: 2) { cube(x: w, y: h, z: thickness) }
a = plate.call(30)
b = plate.call(30, 20, thickness: 3)

add = ->(a, b) { [a, b] }
puts add.call(1).inspect          # [1, nil]
puts add.call(1, 2, 3).inspect    # [1, 2]
```

## Passing as a block

`&f` passes a Proc as a call's block, and a method that takes `&blk` captures its block as a
Proc. `&nil` passes no block. A Method can't be passed with `&`: wrap it in a lambda,
`&->(v) { m.call(v) }`.

```kupcad
double = ->(x) { x * 2 }
puts [1, 2, 3].map(&double).inspect   # [2, 4, 6]

def keep(&blk)
  blk
end
inc = keep { |v| v + 1 }
puts inc.call(1)                      # 2
```

## to_s

```kupcad frame="none"
callable.to_s
```

The callable as `inspect` and `puts` show it: a Proc by its class, a Method with the method it
is bound to.

**Returns:** `String`.

```kupcad
double = ->(x) { x * 2 }
puts double                       # #<Proc>
puts [1, 2].method(:size).inspect # #<Method Array#size>
```

## What else they answer

`Proc` and `Method` are classes with two methods of their own, `call` and `to_s`; the rest are
[Object](/reference/stdlib/object/)'s. They have no `arity`, `parameters` or `curry`. To
accept either a callable or a plain value, test `respond_to?(:call)`:

```kupcad
def resolve(size)
  size.respond_to?(:call) ? size.call : size
end

puts resolve(5)          # 5
puts resolve(-> { 2 + 3 }) # 5
```

A callable's own `call` is the callable: `f.method(:call)` is `f`. Like every built-in class,
`Proc` and `Method` are sealed: `class Proc ... end` is the compile error `builtin-redefined`.
