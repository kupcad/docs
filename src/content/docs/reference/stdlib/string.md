---
title: String
description: Text values, indexed by character, with case, splitting, padding, search and conversion methods and %-formatting.
sidebar:
  order: 4
---

A `String` is UTF-8 text. Strings are values that never change: every method returns a new
String. For how strings are written (quotes, escapes, interpolation with `"#{...}"`, heredocs
and `%q()`), see [Syntax](/reference/language/syntax/).

## Indexing and operators

A String is indexed by character, as an Array is by item: `s[0]` is the first character,
`s[-1]` the last, and `s[1..2]` the substring from the second to the third. An index past the
end is an `IndexError`.

`length` costs nothing, whatever the String's size, and so does `s[i]` in plain ASCII text.
In text with other characters (`é`, `⌀`), `s[i]` is found from the character read before it,
so going over a String by index, forwards or backwards, costs the same as in ASCII; only
jumping about a long one walks the characters in between.

`+` joins two Strings; anything else must be converted first or interpolated (`"#{n} mm"`).
Each `+` makes a new String, so a long text built with `+=` in a loop is copied again at every
step: 160,000 lines appended one by one take about half a minute. Collect the pieces in an
Array and [`join`](/reference/stdlib/array/) them once, which takes a fraction of a second.
`==` and `!=` compare by content, and `<=>` gives `-1`, `0` or `1` by byte order (`nil` against
a value that isn't a String). `<` and `>` aren't defined for Strings, and there is no `*`.

```kupcad
s = "héllo"
puts s[1]          # é
puts s[-1]         # o
puts s[1..3]       # éll
puts "M" + "3"     # M3
puts("a" <=> "b")  # -1
```

## String.new

```kupcad frame="none"
String.new(text = "")
```

The String `text`, or an empty one. **Returns:** `String`.

## Measuring

### length

```kupcad frame="none"
s.length
s.size
```

The number of characters (not bytes): `"héllo".length` is `5`. **Returns:** `Number`.

### empty?

```kupcad frame="none"
s.empty?
```

Whether the String has no characters at all: `"".empty?` is `true`, `" ".empty?` is `false`.
Every value answers it ([Object](/reference/stdlib/object/#empty)). **Returns:** `Boolean`.

### blank?

```kupcad frame="none"
s.blank?
```

Whether the String is empty or nothing but spaces, tabs, carriage returns and line feeds: what
`s.strip.empty?` says. A text parameter the user left out arrives as `""` from one host and as a
few spaces from another; `blank?` reads both as none. Every value answers it: on anything but a
String it is `empty?`, so `nil.blank?` is `true`
([Object](/reference/stdlib/object/#blank)). **Returns:** `Boolean`.

```kupcad
label = param(:label, default: "")
engraving = label.blank? ? nil : text(label, size: 8)
```

### include?

```kupcad frame="none"
s.include?(other)
```

Whether `other` occurs in the String. **Returns:** `Boolean`.

### index

```kupcad frame="none"
s.index(target, start = 0)
```

The position, in characters, of the first occurrence of `target` at or after `start` (counted
from the end when negative); `nil` when there is none.

**Returns:** `Number` or `nil`. **Raises:** `ArgumentError` when `start` isn't a whole number.

```kupcad
puts "M3x12".index("x")            # 2
puts "a-b-c".index("-", 2)         # 3
puts "M3x12".index("y").inspect    # nil
```

### start_with?

```kupcad frame="none"
s.start_with?(prefix)
```

Whether the String begins with `prefix`. **Returns:** `Boolean`.

### end_with?

```kupcad frame="none"
s.end_with?(suffix)
```

Whether the String ends with `suffix`. **Returns:** `Boolean`.

```kupcad
name = "bracket_left.kup"
puts name.length                # 16
puts name.include?("left")      # true
puts name.start_with?("brack")  # true
puts name.end_with?(".kup")     # true
```

## Changing

### upcase

```kupcad frame="none"
s.upcase
s.downcase
```

The String with its ASCII letters in upper case, or lower case. Other characters are kept as
they are: `"ÉCOLE".downcase` is `"École"`. **Returns:** `String`.

### capitalize

```kupcad frame="none"
s.capitalize
```

The String with its first letter in upper case and the rest in lower case (ASCII letters, as
`upcase` and `downcase` change). **Returns:** `String`.

### reverse

```kupcad frame="none"
s.reverse
```

The characters in the opposite order. **Returns:** `String`.

### replace

```kupcad frame="none"
s.replace(target, replacement)
```

The String with every occurrence of `target` replaced by `replacement`. An empty `target` is
found before each character and at the end, as in Ruby: `"abc".replace("", "-")` is
`"-a-b-c-"`. (Ruby's `replace` swaps the whole content; this one is Ruby's `gsub` with a plain
string, so there is no `gsub`.)

**Returns:** `String`.

### sub

```kupcad frame="none"
s.sub(target, replacement)
```

The String with the first occurrence of `target` replaced by `replacement`; the String as it
is when there is none. An empty `target` is found at the start. **Returns:** `String`.

```kupcad
puts "M3-M4-M5".sub("-", " / ")       # M3 / M4-M5
puts "M3-M4-M5".replace("-", " / ")   # M3 / M4 / M5
```

### strip

```kupcad frame="none"
s.strip
```

The String without the spaces, tabs, carriage returns and line feeds at its ends.
**Returns:** `String`.

### lstrip

```kupcad frame="none"
s.lstrip
s.rstrip
```

The String without those characters at its start (`lstrip`) or its end (`rstrip`) only.
**Returns:** `String`.

### rjust

```kupcad frame="none"
s.rjust(width, pad = " ")
s.ljust(width, pad = " ")
s.center(width, pad = " ")
```

The String padded to `width` characters: `rjust` puts the padding before it (right-justifying
it), `ljust` after, `center` on both sides (the right side taking the one left over). The
padding repeats `pad`, from its first character on each side, cut to fit. A String already
`width` long or longer is returned as it is.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `width` | Number | — | The length to reach, in characters; a fraction is dropped. |
| `pad` | String | `" "` | What to fill with; not empty. |

**Returns:** `String`.

**Raises:** `ArgumentError` for an empty `pad` or a width that isn't finite; `RangeError` when
more than 1,000,000 characters would be added.

```kupcad
puts "7".rjust(3, "0")     # 007
puts "ab".ljust(5, "-.")   # ab-.-
puts "lid".center(7, "*")  # **lid**
puts "M3 bolt".replace("bolt", "screw")  # M3 screw
puts "  lid \n".strip.inspect            # "lid"
puts "Bracket".upcase                    # BRACKET
```

## Splitting

### split

```kupcad frame="none"
s.split(delimiter)
```

The pieces of the String between occurrences of `delimiter`, empty pieces included.
`split("")` gives the characters. The delimiter is required.

**Returns:** `Array` of Strings.

### chars

```kupcad frame="none"
s.chars
```

The characters, each a String (the same as `split("")`). **Returns:** `Array`.

**Raises:** `ValueError` when the String isn't valid UTF-8.

### lines

```kupcad frame="none"
s.lines
```

The lines of the String, without their line ends (`\n` or `\r\n`), where Ruby keeps them. A
last line end starts no empty line. **Returns:** `Array` of Strings.

```kupcad
puts "a,b,,c".split(",").inspect   # ["a", "b", "", "c"]
puts "abc".chars.inspect           # ["a", "b", "c"]
puts "base\nlid\n".lines.inspect    # ["base", "lid"]
```

## Converting

### to_f

```kupcad frame="none"
s.to_f
```

The String read as a decimal number, with a fraction and an exponent if it has them (`"2.5"`,
`"-4"`, `"-2.5e3"`), or `nil` when the whole String isn't one: `"2.5mm"`, `" 3"`, `"0x10"`,
`"1_000"`, `"nan"` and `"inf"` are `nil`, where Ruby reads what it can.

**Returns:** `Number` or `nil`.

**Raises:** `RangeError` for a number past the largest one (`"1e400".to_f`).

### to_i

```kupcad frame="none"
s.to_i
```

The String read as a whole number in decimal digits (`"12"`, `"-5"`), or `nil` when the whole
String isn't one: `"3.5"`, `"1e3"`, `"0x10"` and `"1_000"` are `nil`.

**Returns:** `Number` or `nil`.

**Raises:** `RangeError` for a number past the largest one.

### to_sym

```kupcad frame="none"
s.to_sym
```

The Symbol of that name: `"m3".to_sym` is `:m3`. **Returns:** `Symbol`.

### to_s

```kupcad frame="none"
s.to_s
```

The String itself. **Returns:** `String`.

```kupcad
puts "12".to_i + 1            # 13
puts "2.5".to_f * 2           # 5
puts "2.5mm".to_f.inspect     # nil
puts "-2.5e3".to_f            # -2500
puts "0x10".to_i.inspect      # nil
puts "m3".to_sym.inspect      # :m3
```

## Formatting

```kupcad frame="none"
format % value
format % [value1, value2, ...]
```

`%` fills in the directives of the format String from its right operand, as Ruby's `format`
does: from an Array's items in order, or from the one value. A directive is `%`, then optional
flags, a width and a precision (`.2`), and a conversion.

| Conversion | Writes |
|---|---|
| `%d`, `%i` | A whole number, the value truncated toward zero. |
| `%f` | A number with a fixed number of decimals (6 unless a precision is given). |
| `%e` | A number in scientific notation: `1.234568e+04`. |
| `%g` | A number as `%e` when its exponent is below -4 or at least the precision (6 by default), else as `%f`; trailing zeros dropped unless `#`. |
| `%x`, `%o`, `%b` | A whole number in hexadecimal, octal or binary. |
| `%s` | The value as `puts` shows it (a precision cuts it to that many characters). |
| `%p` | The value as `inspect` shows it. |
| `%%` | A `%` sign. |

| Flag | Effect |
|---|---|
| `-` | Left-justifies within the width. |
| `0` | Pads a number with zeros instead of spaces. |
| `+` | Writes a `+` before a positive number. |
| space | Writes a space before a positive number. |
| `#` | Writes the base's prefix (`0x`, `0`, `0b`), or keeps the point of a `%f` with no decimals. |

`%f` rounds the decimal digits the number prints with, halves away from zero, so
`"%.2f" % 2.675` is `"2.68"` (C's `printf` gives `2.67`).

**Returns:** `String`.

**Raises:** `ArgumentError` when the format has more directives than there are arguments, or
fewer (Ruby ignores extra arguments), or an unknown directive (`%c`).

```kupcad
puts "%05.1f mm" % 3.14159              # 003.1 mm
puts "%s x %d" % ["M3 bolt", 4]         # M3 bolt x 4
puts "%-6s|%6.2f|" % ["lid", 2.5]       # lid   |  2.50|
puts "%#x %b" % [255, 5]                # 0xff 101
puts "%d%%" % 50                        # 50%
```
