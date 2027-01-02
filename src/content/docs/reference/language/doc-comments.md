---
title: Doc comments
description: Comments the tools read, from a script's title to what a method takes and gives back, with their types.
sidebar:
  order: 11
---

A comment whose text starts with an `@` tag is a doc comment: the script runs as if it weren't
there, and the tools read it. There are two kinds, one for the whole script and one for a method.

```kupcad
# @title Cable clips
# @description Clips that hold a cable against a wall.

# @doc A clip for one cable, flat on z = 0.
#   The cable snaps in from above.
# @param d [Number] The cable's diameter
# @param wall [Number] The thickness round it
# @param label [String, nil] The part's name, or nil for none
# @return [Solid] The clip
# @example
#   clip(6, wall: 3)
def clip(d, wall: 2, label: nil)
  ring = cylinder(d: d + 2 * wall, h: 10) - cylinder(d: d, h: 10)
  part = ring - cube(x: d * 0.8, y: d, z: 10).translate(-d * 0.4, 0, 0)
  label.nil? ? part : part.named(label)
end

puts clip(6).bbox.z_size # 10
```

## A script's tags

| Tag | Says |
|---|---|
| `# @title` | The model's name |
| `# @description` | What it is |
| `# @author` | Who made it |

They go above the script's first statement, and the first of each counts. The parameters panel
shows the title and the description, and [`kupcad doc`](/reference/tooling/cli/#kupcad-doc) prints
all three. See [Parameters](/reference/inputs/parameters/#script-metadata).

## A method's tags

| Tag | Says |
|---|---|
| `# @doc text` | What the method does |
| `# @param name [Type] text` | What a parameter is, one line for each |
| `# @return [Type] text` | What the method gives back; `@returns` is the same |
| `# @example` | How to call it: the code on the lines under it |

They go right above the `def`, with nothing but blank space between: an empty line parts them from
it. Each is optional, and a comment without a tag documents nothing. A `def` is documented at the top
level of a file, and in a class or a module.

A parameter is named as in the `def`, without its `:`, `*` or `**`:

```kupcad
# @param parts [Array<Solid>] What to lay out
# @param gap [Number] The space between two of them
def in_a_row(*parts, gap: 5)
  x = 0
  parts.map do |part|
    placed = part.translate(x - part.bbox.min[0], 0, 0)
    x += part.bbox.x_size + gap
    placed
  end
end

puts in_a_row(cube(10), cube(20), gap: 2).size # 2
```

## Longer texts

A line indented two spaces or more past its `#` continues the tag above it:

```kupcad frame="none"
# @doc A bolt along -z, its head on z = 0.
#   The thread is cosmetic unless asked for.
```

Without the indentation the line is a plain comment, and the tools leave it out.

## Types

The type is in square brackets, right after the parameter's name or after `@return`. It is optional:
without one, the line describes the parameter and says nothing of its class.

| Written | The value is |
|---|---|
| `[Number]` | a Number |
| `[String, nil]` | a String, or `nil` |
| `[Solid, Sketch]` | a Solid or a Sketch |
| `[Array<Solid>]` | an Array of Solids |
| `[Array<Array<Number>>]` | an Array of Arrays of Numbers, such as points |
| `[Gear]` | of a class of your own, or one you import |
| `[Fasteners::Bolt]` | of a class in a module |

A type is the name `.class` gives: `Number`, `String`, `Symbol`, `Boolean`, `Array`, `Map`, `Range`,
`Proc`, `Solid`, `Sketch`, `Path`, `Assembly`, `BoundingBox`, and so on. `Shape` stands for a Solid, a
Sketch or a Path. Brackets further on in the text are only text.

Types are for the reader and the tools, and a run checks none of them: `clip("6")` isn't stopped by
`[Number]`. It fails where the method uses the String as a number. To refuse a wrong argument with a
message of your own, [raise an error](/reference/language/errors/) in the method.

## Where they show

- **In the editor**, on hover over the `def` or a call of it in the same file: the signature, the
  text, the parameters with their types, what it gives back and the example.
- **In `kupcad doc`**, as JSON, under `functions`, for a tool of your own to read:

```json
{
  "name": "clip",
  "line": 12,
  "signature": "clip(d, wall: …, label: …)",
  "doc": "A clip for one cable, flat on z = 0.\nThe cable snaps in from above.",
  "params": [
    { "name": "d", "types": ["Number"], "description": "The cable's diameter" },
    { "name": "wall", "types": ["Number"], "description": "The thickness round it" },
    { "name": "label", "types": ["String", "nil"], "description": "The part's name, or nil for none" }
  ],
  "returns": { "types": ["Solid"], "description": "The clip" },
  "example": "clip(6, wall: 3)"
}
```

The signature is read from the `def`: a keyword parameter has its colon, and one with a default is
followed by `…`. A class's method is named `Nut#solid`, and its class method `Nut.sizes`. `types` is
empty when the comment names none, and a tag that isn't there is `null`.

## Keeping them right

`kupcad check` and the editor compare a method's tags with the `def` under them, and warn of:

- a `# @param` for a parameter the method doesn't have, as after a rename;
- a parameter without one, when others have theirs (a `&block` and a name starting with `_` may go
  without);
- a type that is no class, or brackets that aren't written as one (`[number]`);
- a `# @return` type when the last line surely gives something else.

The rule is [`doc-comment`](/reference/tooling/lint-rules/#doc-comment). It reports only what the
script shows before it runs, so a type it says nothing about may still be wrong.
