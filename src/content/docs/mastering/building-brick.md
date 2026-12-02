---
title: 7. Building brick
description: A toy brick that stacks — studs on top, and underneath tubes, posts and ribs whose sizes are worked out from the studs they hold, with the grip measured and tested in the script.
sidebar:
  order: 7
---

A stud-and-tube brick looks like a box with bumps. What makes it work is underneath: every
tube, post and rib is exactly where the studs of the brick below leave room, so the brick
touches each stud on several sides and holds. This build types in five sizes and works the
rest out from them, measures the fit, and ends with tests that keep it right. The sizes are the
ones the well-known bricks use, so a printed one should stack with them. (LEGO® is a
trademark of the LEGO Group, which does not sponsor or endorse KupCAD.)

## What's new

- A grid of copies: [`repeat_linear`](/reference/geometry/transforms/#repeat_linear) twice.
- A part drawn flat and extruded once: a sketch's
  [`shell`](/reference/geometry/modifiers/#shell), and `+`, `-` and `&` on sketches.
- Sizes worked out from other sizes, not typed in.
- `if` and `elsif` choosing what is built.
- A press fit: parts that touch, and a `grip` to tighten or loosen them.
- [`test` blocks](/reference/language/tests/) and
  [`kupcad test`](/reference/tooling/cli/#kupcad-test).

## Let's go

### 1. A box with studs

```kupcad
studs_long = 4
studs_wide = 2
plates = 3

pitch = 8
plate_h = 3.2
stud_d = 4.8
stud_h = 1.7

length = studs_long * pitch
width = studs_wide * pitch
height = plates * plate_h

CAD.config(resolution: { segments: 48 })

def grid(shape, nx, ny)
  shape.repeat_linear(nx, x: pitch).repeat_linear(ny, y: pitch)
end

stud = cylinder(d: stud_d, h: stud_h).translate(pitch / 2, pitch / 2, height)
cube(x: length, y: width, z: height) + grid(stud, studs_long, studs_wide)
```

Bricks live on a grid: a stud every 8 mm, the `pitch`, and a height counted in plates of
3.2 mm, three plates to a brick. So a brick's size is three whole numbers, and `length`,
`width` and `height` follow.

`grid` puts a shape at every stud position. `repeat_linear(nx, x: pitch)` makes a row of
`nx` copies, each a pitch further along x, joined into one shape; repeating that row along y
makes the grid. The first stud stands half a pitch in from the corner, on top of the box.

A stud is only 4.8 mm across. `CAD.config(resolution: { segments: 48 })` draws it with 48
edges; left alone, a circle that small gets a handful, and a stud drawn as a hexagon fits
nothing.

### 2. Hollow, from a plan

```kupcad
studs_long = 4
studs_wide = 2
plates = 3

pitch = 8
plate_h = 3.2
stud_d = 4.8
stud_h = 1.7
wall = 1.2
play = 0.1

length = studs_long * pitch
width = studs_wide * pitch
height = plates * plate_h

CAD.config(resolution: { segments: 48 })

def grid(shape, nx, ny)
  shape.repeat_linear(nx, x: pitch).repeat_linear(ny, y: pitch)
end

def outline(inset)
  square([length - 2 * inset, width - 2 * inset]).translate(inset, inset)
end

plan = outline(play).shell(wall)

top = outline(play).extrude(wall).translate(z: height - wall)
body = plan.extrude(height - wall) + top
studs = grid(
  cylinder(d: stud_d, h: stud_h).translate(pitch / 2, pitch / 2, height),
  studs_long,
  studs_wide,
)
brick = body + studs
puts(brick.bbox.size.inspect)   # [31.8, 15.8, 11.3]

brick.rotate(180, 0, 0)
```

The inside of a brick is the same all the way up, so draw it once, flat, and extrude it. That
drawing is `plan`. For now it is only the walls: `outline(play)` is the brick's rectangle, and
a sketch's `shell(wall)` keeps a band 1.2 mm wide along its edge.

`outline(inset)` is the rectangle drawn `inset` in from the grid on every side. The brick
itself is drawn 0.1 mm in, the `play`: a brick is 15.8 mm wide, not 16, or a row of them
side by side would bind. The method comes back in every step, with a different inset.

The plan is extruded up to where the top begins, and the top, a slab of the same outline,
closes it. The last line turns the brick over so the picture shows the inside; the studs are
underneath, out of sight.

### 3. Tubes, sized by the studs

```kupcad
studs_long = 4
studs_wide = 2
plates = 3

pitch = 8
plate_h = 3.2
stud_d = 4.8
stud_h = 1.7
wall = 1.2
play = 0.1

length = studs_long * pitch
width = studs_wide * pitch
height = plates * plate_h

tube_d = pitch * Math.sqrt(2) - stud_d
puts(tube_d.round(2))   # 6.51

CAD.config(resolution: { segments: 48 })

def grid(shape, nx, ny)
  shape.repeat_linear(nx, x: pitch).repeat_linear(ny, y: pitch)
end

def outline(inset)
  square([length - 2 * inset, width - 2 * inset]).translate(inset, inset)
end

tube = circle(d: tube_d) - circle(d: stud_d)
plan = outline(play).shell(wall) +
  grid(tube.translate(pitch, pitch), studs_long - 1, studs_wide - 1)

top = outline(play).extrude(wall).translate(z: height - wall)
body = plan.extrude(height - wall) + top
studs = grid(
  cylinder(d: stud_d, h: stud_h).translate(pitch / 2, pitch / 2, height),
  studs_long,
  studs_wide,
)

(body + studs).rotate(180, 0, 0)
```

A brick two studs wide has tubes down its middle. When it sits on another brick, each tube
comes down between four studs and touches all four. That fixes its size. The four studs'
centres are a pitch apart, so from the tube's centre to each stud's centre is half the
diagonal, `pitch * Math.sqrt(2) / 2`; take off the stud's radius and what is left is the
tube's radius. Doubled: `tube_d = pitch * Math.sqrt(2) - stud_d`, which prints as 6.51.

Nobody typed 6.51. Change `stud_d` and the tubes still fit, which is what working a size out
buys. The tube's hole is `stud_d` across, so a stud fits inside it too, and a brick can sit
half a pitch off the grid.

A tube stands where four stud positions meet, so there is one fewer each way than there are
studs: `grid(tube.translate(pitch, pitch), studs_long - 1, studs_wide - 1)`.

### 4. One stud wide

```kupcad
studs_long = 4
studs_wide = 1
plates = 3

pitch = 8
plate_h = 3.2
stud_d = 4.8
stud_h = 1.7
wall = 1.2
play = 0.1

length = studs_long * pitch
width = studs_wide * pitch
height = plates * plate_h

tube_d = pitch * Math.sqrt(2) - stud_d
post_d = pitch - stud_d
puts(post_d.round(2))   # 3.2

CAD.config(resolution: { segments: 48 })

def grid(shape, nx, ny)
  shape.repeat_linear(nx, x: pitch).repeat_linear(ny, y: pitch)
end

def outline(inset)
  square([length - 2 * inset, width - 2 * inset]).translate(inset, inset)
end

plan = outline(play).shell(wall)
if studs_long > 1 && studs_wide > 1
  tube = circle(d: tube_d) - circle(d: stud_d)
  plan += grid(tube.translate(pitch, pitch), studs_long - 1, studs_wide - 1)
elsif studs_long > 1
  plan += grid(circle(d: post_d).translate(pitch, pitch / 2), studs_long - 1, 1)
elsif studs_wide > 1
  plan += grid(circle(d: post_d).translate(pitch / 2, pitch), 1, studs_wide - 1)
end

top = outline(play).extrude(wall).translate(z: height - wall)
body = plan.extrude(height - wall) + top
studs = grid(
  cylinder(d: stud_d, h: stud_h).translate(pitch / 2, pitch / 2, height),
  studs_long,
  studs_wide,
)

(body + studs).rotate(180, 0, 0)
```

A brick one stud wide has no four studs to sit between. It has posts instead, each between
two studs in a row, and the same reasoning gives the size: the studs are a pitch apart, so
`post_d = pitch - stud_d`, 3.2 mm.

`if` picks what goes between the studs. Tubes need more than one stud both ways; posts run
along whichever way the brick is long; and a brick of one stud has neither. `repeat_linear`
with a count of 1 gives the shape itself, so a row of posts is a grid one deep.
`studs_wide` is 1 here to show them.

### 5. Ribs on the walls

```kupcad
studs_long = 4
studs_wide = 2
plates = 3

pitch = 8
plate_h = 3.2
stud_d = 4.8
stud_h = 1.7
wall = 1.2
play = 0.1
rib_w = 0.6

length = studs_long * pitch
width = studs_wide * pitch
height = plates * plate_h

tube_d = pitch * Math.sqrt(2) - stud_d
post_d = pitch - stud_d
reach = (pitch - stud_d) / 2
puts(reach.round(2))   # 1.6

CAD.config(resolution: { segments: 48 })

def grid(shape, nx, ny)
  shape.repeat_linear(nx, x: pitch).repeat_linear(ny, y: pitch)
end

def outline(inset)
  square([length - 2 * inset, width - 2 * inset]).translate(inset, inset)
end

bars = grid(square([rib_w, width]).translate((pitch - rib_w) / 2, 0), studs_long, 1) +
  grid(square([length, rib_w]).translate(0, (pitch - rib_w) / 2), 1, studs_wide)
band = outline(play) - outline(reach)
plan = outline(play).shell(wall) + (bars & band)
if studs_long > 1 && studs_wide > 1
  tube = circle(d: tube_d) - circle(d: stud_d)
  plan += grid(tube.translate(pitch, pitch), studs_long - 1, studs_wide - 1)
elsif studs_long > 1
  plan += grid(circle(d: post_d).translate(pitch, pitch / 2), studs_long - 1, 1)
elsif studs_wide > 1
  plan += grid(circle(d: post_d).translate(pitch / 2, pitch), 1, studs_wide - 1)
end

top = outline(play).extrude(wall).translate(z: height - wall)
body = plan.extrude(height - wall) + top
studs = grid(
  cylinder(d: stud_d, h: stud_h).translate(pitch / 2, pitch / 2, height),
  studs_long,
  studs_wide,
)

(body + studs).rotate(180, 0, 0)
```

The studs at the edge still need holding from outside. The side of an outer stud is
`(pitch - stud_d) / 2`, 1.6 mm, in from the grid, the `reach`. The wall's inner face is only
1.3 mm in (the play and the wall), so there is a gap of 0.3 mm. Thicker walls would close it
and waste plastic; a thin rib beside each stud does it for nearly nothing.

The ribs are drawn the easy way round. `bars` are strips right across the brick, one through
every row and column of studs. `band` is the ring between the brick's outline and the
rectangle the studs' sides reach, `outline(play) - outline(reach)`. A bar's part inside that
ring, `bars & band`, is a rib at each end and nothing in the middle. `&` keeps what two
sketches share, as it does for solids.

### 6. Do two bricks hold?

```kupcad
studs_long = 4
studs_wide = 2
plates = 3

pitch = 8
plate_h = 3.2
stud_d = 4.8
stud_h = 1.7
wall = 1.2
play = 0.1
rib_w = 0.6

length = studs_long * pitch
width = studs_wide * pitch
height = plates * plate_h

tube_d = pitch * Math.sqrt(2) - stud_d
post_d = pitch - stud_d
reach = (pitch - stud_d) / 2

CAD.config(resolution: { segments: 48 })

def grid(shape, nx, ny)
  shape.repeat_linear(nx, x: pitch).repeat_linear(ny, y: pitch)
end

def outline(inset)
  square([length - 2 * inset, width - 2 * inset]).translate(inset, inset)
end

bars = grid(square([rib_w, width]).translate((pitch - rib_w) / 2, 0), studs_long, 1) +
  grid(square([length, rib_w]).translate(0, (pitch - rib_w) / 2), 1, studs_wide)
band = outline(play) - outline(reach)
plan = outline(play).shell(wall) + (bars & band)
if studs_long > 1 && studs_wide > 1
  tube = circle(d: tube_d) - circle(d: stud_d)
  plan += grid(tube.translate(pitch, pitch), studs_long - 1, studs_wide - 1)
elsif studs_long > 1
  plan += grid(circle(d: post_d).translate(pitch, pitch / 2), studs_long - 1, 1)
elsif studs_wide > 1
  plan += grid(circle(d: post_d).translate(pitch / 2, pitch), 1, studs_wide - 1)
end

top = outline(play).extrude(wall).translate(z: height - wall)
body = plan.extrude(height - wall) + top
studs = grid(
  cylinder(d: stud_d, h: stud_h).translate(pitch / 2, pitch / 2, height),
  studs_long,
  studs_wide,
)
brick = body + studs

below = studs.translate(z: -height)
overlap = body & below
puts(body.min_gap(below, 1).round(3))   # 0
puts(overlap.volume.round(3))   # 0

assemble(
  name: "Two bricks",
  parts: [
    brick.named("lower").material(color: "#C0392B"),
    brick.translate(2 * pitch, 0, height).named("upper").material(color: "#2E86C1"),
  ],
)
```

`studs.translate(z: -height)` is where the studs of a brick underneath would be. Two measures
say how they meet this brick's underside: [`min_gap`](/reference/geometry/inspection/#min_gap),
the shortest distance between them, and the volume of what the two share. Both print 0: the
underside touches the studs and cuts into none of them. Every size underneath was worked out
to make that so, and now the script has checked it.

The picture stacks two bricks the way bricks are laid, the upper one two studs along.
[`assemble`](/reference/geometry/assemblies/#assemble) keeps them apart as two parts, each
with its colour.

### 7. Grip

```kupcad
studs_long = 4
studs_wide = 2
plates = 3
grip = 0.1

pitch = 8
plate_h = 3.2
stud_d = 4.8
stud_h = 1.7
wall = 1.2
play = 0.1
rib_w = 0.6

length = studs_long * pitch
width = studs_wide * pitch
height = plates * plate_h

tube_d = pitch * Math.sqrt(2) - stud_d + 2 * grip
post_d = pitch - stud_d + 2 * grip
reach = (pitch - stud_d) / 2 + grip

CAD.config(resolution: { segments: 48 })

def grid(shape, nx, ny)
  shape.repeat_linear(nx, x: pitch).repeat_linear(ny, y: pitch)
end

def outline(inset)
  square([length - 2 * inset, width - 2 * inset]).translate(inset, inset)
end

bars = grid(square([rib_w, width]).translate((pitch - rib_w) / 2, 0), studs_long, 1) +
  grid(square([length, rib_w]).translate(0, (pitch - rib_w) / 2), 1, studs_wide)
band = outline(play) - outline(reach)
plan = outline(play).shell(wall) + (bars & band)
if studs_long > 1 && studs_wide > 1
  tube = circle(d: tube_d) - circle(d: stud_d)
  plan += grid(tube.translate(pitch, pitch), studs_long - 1, studs_wide - 1)
elsif studs_long > 1
  plan += grid(circle(d: post_d).translate(pitch, pitch / 2), studs_long - 1, 1)
elsif studs_wide > 1
  plan += grid(circle(d: post_d).translate(pitch / 2, pitch), 1, studs_wide - 1)
end

top = outline(play).extrude(wall).translate(z: height - wall)
body = plan.extrude(height - wall) + top
studs = grid(
  cylinder(d: stud_d, h: stud_h).translate(pitch / 2, pitch / 2, height),
  studs_long,
  studs_wide,
)
brick = body + studs

below = studs.translate(z: -height)
overlap = body & below
puts(body.min_gap(below, 1).round(2))   # 0
puts(overlap.volume.round(2))   # 2.37
puts((100 * overlap.volume / below.volume).round(1))   # 1

brick.rotate(180, 0, 0)
```

Touching exactly is right on paper. Plastic is not paper: printed studs come out a little fat
and holes a little tight, or the other way round, and a brick that only touches falls off.
`grip` is how far the underside presses into each stud. It widens the tubes and posts by
twice itself, once for each side, and moves the ribs' reach in by itself.

At 0.1 the gap is still 0, and now the two share 2.37 mm³, 1% of the studs: a press fit, held
by the plastic giving. Set `grip` to -0.1 and the lines read 0.1, 0 and 0: a tenth of a
millimetre of air round every stud. One number moves every surface that touches a stud, and
none that doesn't.

### 8. Tests and parameters

The two `puts` lines of the last steps checked the fit once, by eye. A `test` block checks it
every time:

```kupcad frame="none"
test("the brick above holds the studs of the one below") do
  below = studs.translate(z: -height)
  assert_near(body.min_gap(below, 1), [-grip, 0].max, tolerance: 0.01)
  assert((body & below).volume < 0.05 * below.volume) { "the underside cuts deep into the studs" }
end
```

A test is a name and a body that asserts. `kupcad build` and the preview compile it to
nothing, so it costs the model nothing; `kupcad test` runs it:

```sh
$ kupcad test building_brick.kup
building_brick.kup
  ok   a brick is as big as its studs and plates say
  ok   the brick above holds the studs of the one below
  ok   bricks side by side don't bind
3 passed, 0 failed in 1 file
```

The gap must be 0 for any grip of 0 or more and `-grip` below that, which `[-grip, 0].max`
says; [`assert_near`](/reference/stdlib/kernel/#assert_near) compares within a tolerance,
because a measure of a mesh is never exact. The other two tests hold the brick's size, three
numbers compared at once as an array, and the 0.2 mm between two bricks side by side.
[Keeping it correct](/mastering/keeping-it-correct/) has more on tests.

The whole script makes the three counts and the grip the parameters. The sizes of the system
stay plain variables: a brick with another pitch fits nothing.

## Printing tips

Print it studs up, with no supports. The top is a bridge from the walls to the tubes, 8 mm at
most, which any printer manages; the studs print last and come out clean.

Tune the grip once per printer and plastic. Print a 2 × 2 at `grip` 0 and try it on a brick
you have. Too tight to push on: lower it by 0.05. Falls off: raise it. Many printers lay
plastic a little wide and end below 0. A first layer squashed onto the bed spreads, and
narrows the mouth of the underside; if only the first millimetre is tight, that is why, and
the slicer's elephant-foot setting fixes it better than the grip does.

Keep the 48 segments. Studs with fewer edges touch the tubes at corners, and the fit is
gone.

## Make it yours

- A tile: a plate with no studs. A parameter `studs_on`, and `brick = studs_on ? body + studs : body`.
- A baseplate: a thin slab of studs with no underside at all, as large as your bed.
- Your name on a stud: the [text recipe](/recipes/text-on-a-face/) cuts it into the top.
- A hole through the side at every tube, a cylinder along y, for an axle.
- A double-size brick for small hands: `brick.scale(2)` doubles every size at once, the play
  and the grip too.

## The whole script

```kupcad
# @title Building brick
# @description A stud-and-tube toy brick of any size: the tubes, posts and ribs underneath sized from the studs they hold, and the grip checked by the script's own tests

studs_long = param(
  :studs_long,
  default: 4,
  validate: { min: 1, max: 12 },
  step: 1,
  title: "Studs long",
)
studs_wide = param(
  :studs_wide,
  default: 2,
  validate: { min: 1, max: 6 },
  step: 1,
  title: "Studs wide",
)
plates = param(
  :plates,
  default: 3,
  validate: { min: 1, max: 9 },
  step: 1,
  title: "Height in plates",
  description: "A plate is 1, a brick 3",
)
grip = param(
  :grip,
  default: 0,
  validate: { min: -0.2, max: 0.2 },
  step: 0.05,
  unit: "mm",
  title: "Grip",
  description: "How far the underside presses into a stud: 0 touches, more holds harder, less frees it",
)

# The system's sizes. Everything else follows from them.
pitch = 8 # stud to stud
plate_h = 3.2
stud_d = 4.8
stud_h = 1.7
wall = 1.2
rib_w = 0.6
# Each side stops this short of the grid, so bricks side by side don't bind
play = 0.1

length = studs_long * pitch
width = studs_wide * pitch
height = plates * plate_h

# What is under a brick holds the studs of the brick below by touching them, so its sizes are
# the room the studs leave: a tube between four studs, a post between two, and the walls'
# ribs out to a stud's side.
tube_d = pitch * Math.sqrt(2) - stud_d + 2 * grip
post_d = pitch - stud_d + 2 * grip
reach = (pitch - stud_d) / 2 + grip

# A 4.8 mm stud drawn with the default handful of edges isn't round enough to fit anything
CAD.config(resolution: { segments: 48 })

# `shape` at every stud position of an `nx` by `ny` grid
def grid(shape, nx, ny)
  shape.repeat_linear(nx, x: pitch).repeat_linear(ny, y: pitch)
end

# The brick's outline, `inset` in from the grid on every side
def outline(inset)
  square([length - 2 * inset, width - 2 * inset]).translate(inset, inset)
end

# The underside, drawn flat: the walls, a rib on them beside every stud, and between the
# studs tubes, or posts when the brick is one stud wide
bars = grid(square([rib_w, width]).translate((pitch - rib_w) / 2, 0), studs_long, 1) +
  grid(square([length, rib_w]).translate(0, (pitch - rib_w) / 2), 1, studs_wide)
band = outline(play) - outline(reach)
plan = outline(play).shell(wall) + (bars & band)
if studs_long > 1 && studs_wide > 1
  tube = circle(d: tube_d) - circle(d: stud_d)
  plan += grid(tube.translate(pitch, pitch), studs_long - 1, studs_wide - 1)
elsif studs_long > 1
  plan += grid(circle(d: post_d).translate(pitch, pitch / 2), studs_long - 1, 1)
elsif studs_wide > 1
  plan += grid(circle(d: post_d).translate(pitch / 2, pitch), 1, studs_wide - 1)
end

top = outline(play).extrude(wall).translate(z: height - wall)
body = plan.extrude(height - wall) + top
studs = grid(
  cylinder(d: stud_d, h: stud_h).translate(pitch / 2, pitch / 2, height),
  studs_long,
  studs_wide,
)
brick = (body + studs).named("brick").material(color: "#C0392B")

test("a brick is as big as its studs and plates say") do
  assert_near(brick.bbox.size, [length - 2 * play, width - 2 * play, height + stud_h])
end

test("the brick above holds the studs of the one below") do
  below = studs.translate(z: -height)
  assert_near(body.min_gap(below, 1), [-grip, 0].max, tolerance: 0.01)
  assert((body & below).volume < 0.05 * below.volume) { "the underside cuts deep into the studs" }
end

test("bricks side by side don't bind") do
  assert_near(brick.min_gap(brick.translate(x: length), 1), 2 * play, tolerance: 0.001)
end

brick
```

[repeat_linear](/reference/geometry/transforms/#repeat_linear) ·
[shell](/reference/geometry/modifiers/#shell) · [Sketches](/reference/geometry/sketches/) ·
[Booleans](/reference/geometry/booleans/) · [Control flow](/reference/language/control-flow/) ·
[min_gap](/reference/geometry/inspection/#min_gap) · [Tests](/reference/language/tests/) ·
[assert_near](/reference/stdlib/kernel/#assert_near) ·
[CAD.config](/reference/geometry/engine-settings/#cadconfig) ·
[Parameters](/reference/inputs/parameters/)

Next: [Designing for the printer](/mastering/designing-for-the-printer/).
