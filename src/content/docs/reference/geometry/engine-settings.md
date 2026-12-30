---
title: Engine settings
description: CAD.config and its settings — the engine, the tolerance and the resolution — and what the B-Rep engine supports today.
sidebar:
  order: 13
---

The `CAD` object holds the settings geometry is built under. The shared settings mean the same
on both engines, so a model reads the same whichever engine builds it.

## CAD.config

```kupcad frame="none"
CAD.config(engine: :manifold, tolerance: 1e-5, resolution: { ... }, max_vertices: 5_000_000, manifold: { ... }, brep: { ... })
```

Changes the settings for the rest of the script. Only the settings given change. A module the
script imports starts with the settings the script started with, and the settings it puts in
force end with it.

**Returns:** `nil`.

**Raises:** `ArgumentError` for a setting that doesn't exist, naming the ones that do; `TypeError`
for a value of the wrong type; `ValueError` for a value the engines can't use (a tolerance of 0,
a 2-edge circle). Nothing is applied then.

```kupcad
CAD.config(
  engine: :manifold,          # or :brep (exact B-Rep, for STEP)
  tolerance: 1e-5,            # points closer than this are the same point
  resolution: {               # how finely curves are cut into straight edges
    segments: 0,              # edges per full circle; 0 = from the two rules below
    min_angle: 12,            # at most this many degrees of arc per edge ...
    min_length: 2,            # ... and edges no shorter than this, whichever gives fewer,
    chord: 0.02,              # ... but never an edge straying further than this from its arc
  },
  max_vertices: 5_000_000,    # most vertices one operation may produce
  manifold: { simplify_coplanar: false },                       # mesh engine only
  brep: { max_newton_trials: 50, max_marching_steps: 500 },     # B-Rep only
)
```

## CAD.with_config

```kupcad frame="none"
CAD.with_config(settings) do ... end
```

Runs the block with the settings applied on top of the current ones, then puts the current ones
back, however the block ends. The settings are those of `CAD.config`.

**Returns:** the block's value.

```kupcad
fine_ball = CAD.with_config(resolution: { min_angle: 5 }) do
  sphere(r: 10)
end
```

## CAD.current_config

```kupcad frame="none"
CAD.current_config
```

The settings in force, as a Map with the keys `CAD.config` takes (groups as nested Maps).

**Returns:** Map.

```kupcad
puts CAD.current_config[:resolution].inspect   # {segments: 0, min_angle: 12, min_length: 2, chord: 0.02}
```

## CAD.preview?

```kupcad frame="none"
CAD.preview?
```

`true` while the editor's or the playground's live preview runs the script (and for the hovers
that read that run); `false` under `kupcad build` and `run`. A script can leave out
detail only an export needs, as OpenSCAD's `$preview` lets one. What it builds then differs from
the export, so keep the difference to detail.

**Returns:** Boolean.

```kupcad
thread_turns = CAD.preview? ? 0 : 12
```

To make the whole preview coarser, and so quicker, give it its own resolution at the top of the
script; the build keeps the defaults:

```kupcad
CAD.config(resolution: { min_angle: 24, min_length: 4, chord: 0.1 }) if CAD.preview?

sphere(r: 20) - cylinder(r: 8, h: 50, center: true)
```

## Settings

| Setting | Type | Default | Meaning |
|---|---|---|---|
| `engine` | Symbol | `:manifold` | The engine new geometry is built on: `:manifold` (meshes) or `:brep` (exact). |
| `tolerance` | Number | `1e-5` | The distance below which two points are the same point. Greater than 0. |
| `resolution` | Map | | How finely curves are drawn; see below. |
| `resolution[:segments]` | Number | 0 | Edges per full circle; 0 takes them from `min_angle` and `min_length`. 3 to 2048 otherwise. |
| `resolution[:min_angle]` | Number | 12 | At most this many degrees of arc per edge. Above 0, at most 180. |
| `resolution[:min_length]` | Number | 2 | Edges no shorter than this, in mm. Above 0. |
| `resolution[:chord]` | Number | 0.02 | The most an edge may stray from the arc it stands for (its sagitta), in mm: a small circle gets the segments this takes, up to the angle rule's count. Above 0. |
| `max_vertices` | Number | 5,000,000 | The most vertices one operation may produce, for a Solid or a Sketch; the Sketches one union or difference takes count together. At least 1. A run with a memory limit allows no more than the limit has room for, at 1 KiB a vertex. |
| `manifold[:simplify_coplanar]` | Boolean | `false` | Mesh engine: merge coplanar triangles (within the tolerance) after each boolean, hull and union. |
| `brep[:max_newton_trials]` | Number | 50 | B-Rep engine: iteration limit of the solvers that project points onto surfaces; 1 to 1,000. |
| `brep[:max_marching_steps]` | Number | 500 | B-Rep engine: step limit along a surface–surface intersection in a boolean; 1 to 100,000. |

### Resolution

`resolution` is OpenSCAD's `$fn`, `$fa` and `$fs`. Curved shapes (`sphere`, `cylinder`,
`circle`, `torus`, `offset`, `revolve`, rounded corners) take their segment count from it:

- With `segments` above 0, every full circle gets that many edges.
- With `segments` 0, a circle of radius `r` gets `360 / min_angle` edges or
  `2πr / min_length`, whichever is fewer, rounded up: at least 5, at most 2048. A circle then gets at least the edges that keep each within `chord` of its arc, `π / acos(1 - chord / r)`, up to the angle rule's count: with the length rule alone a 3.4 mm hole was a 10-gon 3.2 mm across the flats, undersized for its screw; it gets 24 edges now, while a 200 mm cylinder gets 32. An automatic count is rounded up to a multiple of 4, so a quarter arc ends on the axes. Small circles
  get few edges, large ones up to the angle's limit.

`segments:` on a call overrides the resolution for that call. A rounded corner gets its circle's
share of segments, rounded up, so it is never a single chord. A sweep that turns the profile gets
its share of a full turn (see [Sweeps](/reference/geometry/sweeps/)). A count that isn't whole
(`segments:`, `sides:`, `slices:`) is rounded down, as OpenSCAD does with `$fn`.

The B-Rep engine may cut two curved faces finer than this where they lie close together, so that
a thin wall keeps its thickness in the triangles (see
[What the model may hold](/reference/geometry/export/#what-the-model-may-hold)).

`text` follows the resolution too: its glyphs are drawn as finely as a circle half the text size
(`tolerance:` on the call sets the chord tolerance itself).

### Tolerance

`tolerance` is the one distance tolerance:

- The B-Rep engine welds points and sews faces within it.
- `manifold: { simplify_coplanar: true }` merges coplanar faces within it.
- `contains?` counts a point within it of a shape's outline or surface as inside, the same on
  both engines. `intersects?` counts an overlap of more than its cube.
- `simplify` without a tolerance uses it, and so does joining two Paths with `+`.

### Settings stick to geometry

Geometry keeps the settings it was made under. A part made inside
`CAD.with_config(engine: :brep) do ... end` is a B-Rep part wherever it is later measured or
exported, and `CAD.config` changes the settings for what is made after it, not before. A part is
measured under its own tolerance too: `contains?`, `simplify` without a tolerance, and a
drawing's arcs read the one it was made under, not the one in force where they are called. The
same part made under two settings is two parts.

```kupcad
coarse = sphere(10)
CAD.config(resolution: { segments: 128 })
fine = sphere(10)          # coarse is still drawn as it was made
```

## The B-Rep engine today

`engine: :brep`, and every STEP export, runs on Locus, KupCAD's own exact B-Rep engine, which is
still being written. Today it builds:

- cubes, cylinders, cones, spheres and polyhedra, exact (a cylinder's side is two half-faces of
  one cylindrical surface, a sphere two hemispheres); a polyhedron whose triangles pass through
  each other is refused, where the mesh engine keeps it;
- the sketches `square`, `circle` (exact), `polygon` and `text` (its glyphs' outlines filled by
  the even-odd rule, as the mesh engine fills them), `square(round_r:)`, `polygon(round_r:)` and
  `polygon(chamfer:)` with their corner arcs exact, and a Path's `close` with its lines and arcs
  exact (a cubic curve is chorded on both engines);
- booleans on sketches (`+`, `-`, `&`, `union`, `difference`, `intersection` of Sketches), exact:
  a circle cut by a square keeps its arc;
- a sketch's `offset` (every join, a negative `delta` too) and `shell`; shrunk with `:square`
  or `:miter` joins, an outline that touches itself at a point gets a cap on both tips there,
  as a hair-thin crossing would, wherever the sketch is placed; one that misses touching by a
  few millionths of a mm can be refused, its caps' sides a sliver from the band;
- the convex hull of sketches (`hull`), exact: where it runs along a circle its edge is that
  arc, joined to the next by their tangent line (the mesh engine hulls the circle's segments, so
  its hull is short of the exact one by their chords);
- a sketch's outlines (`export_svg` and `export_dxf`, each arc drawn exact), its `contains?`, and
  whether it is convex;
- their extrusions (`extrude(h)`, so `cube(round_r:)` with its edges truly rounded, and
  `cube(chamfer:)`; a twist or a
  taper is refused), revolutions (`revolve`, with or without `segments:`; a profile across the
  axis is refused, where the mesh engine clips it; a profile with a hole revolves into a solid
  with a void) and sweeps along one line or one arc (`sweep`; a path of several segments joins
  its pieces with a boolean); a sketch that passes through one point twice (a hole touching its
  outline) sweeps a solid touching itself, which is refused by design as the booleans refuse
  it, where the mesh engine keeps it; an extrusion no taller than twice the tolerance is refused;
- any solid it makes (a sweep, a hull, a polyhedron, a scaled part) with two faces lying on each
  other within the tolerance (a hull or polyhedron flatter than twice the tolerance somewhere, a
  sketch strip that narrow swept) is refused, as a boolean's result is;
- every move, turn, uniform scale and mirror (`translate`, `rotate`, `scale`, `mirror`,
  `transform`; a non-uniform scale of a curved part is refused, as its surfaces have no exact
  form); a uniform scale scales the part's tolerance with it, as OpenCASCADE does, so what was
  within the tolerance stays within it (a boolean of parts at two tolerances works to the larger
  one); a non-uniform scale that squeezes two faces of a part, or two edges of a sketch, closer
  than the tolerance allows is refused;
- the convex hulls of flat-faced solids (`hull`, `batch_hull`);
- the exact `volume`, `surface_area`, `genus` and `bbox` of all of them (so `align`, `center`
  and `resize` too), and a sketch's `area` and `bbox`;
- a solid's `contains?`, `ray_cast` and `min_gap`, on its exact geometry: a cylinder's gap is its
  circle's, not its polygon's (the mesh engine's differs from it by up to a chord's sagitta), and a
  ray grazing an edge or a corner, or tangent to a curved face, is an entry and an exit at the same
  distance, as the mesh engine reports a grazed corner, and a ray passing within the tolerance of
  an edge meets the surface there, so it never slips through the seam where a boolean joined two
  faces;
- meshes of all of them (STL, glTF, 3MF and OBJ export, `center_of_mass` and the viewer): every
  circle cut on the grid the resolution gives its radius, as the mesh engine cuts it, a free-form
  curve where its certified chords say, curved faces gridded between their edges, every mesh closed,
  built once per part and kept; a part with a face the engine can't mesh at the resolution (its
  outline crossing itself where no finer chords help) is refused for an export, `center_of_mass` and
  a triangle count, the error naming the face, while the preview draws the face roughly filled and
  warns of the part; the live preview of a very large part (a fine resolution on a big
  sphere, say) is drawn within a preview budget at once, coarser than the part's own mesh, which an
  export always builds;
- materials (`material`), kept on every face and carried into glTF, 3MF and OBJ exports;
- booleans on solids with flat faces (`+`, `-`, `&`, `union`, `difference`, `intersection`, and
  chains of them, the first less the rest), exact: solids touching along a face merge into one,
  touching along an edge or at a corner stay two, a part left inside another is a void; a curved
  operand (a cylinder, a sphere) is refused for now, and a result that would touch itself along
  a line or at a point inside one solid (a pocket meeting a face along an edge of its own, or a
  void touching the outer surface or another void) is refused by design, where the mesh engine
  keeps it (a STEP solid's void touches nothing of its own solid); so are operands exactly the engine's
  tolerance apart (0.00002 for parts of 1 to 100 mm, to the last digit), and faces or corners
  exactly half that apart (0.00001: whether they are one plane or one point), which it can
  neither take as touching nor as apart: move one by a hair either way; so is a result with a face
  narrower than 0.00001 (a cut a hair past the tolerance from an edge, the edge's side kept,
  leaves its ends that thin), a face no part of the engine's may have: move the cut further; so
  are two faces almost parallel (within the angle tolerance, about 0.8°) that cross each other
  where they meet at an edge, a cut that leaves a corner of one face nearer another part of
  that face's outline than the tolerance, and a corner of one part between once and twice the
  tolerance off another part's face just beside where they cut each other (too near to be apart,
  too far to lie on it), and two faces that lie in one plane at some corners where they overlap
  but a hair past the tolerance off it at another, their edges crossing there (move one face onto
  the other's plane or clear of it). Each of these is decided alike whichever operand comes
  first, and when the parts are moved, turned or mirrored. The one exception is far from the
  origin (millions of mm), where "exactly" covers the coordinates' coarser rounding, so parts a
  hair from one of these limits can be refused there where they work near the origin;
- `trim_by_plane` and `split_by_plane` of solids with flat faces, the part on the side the normal
  points to, as the mesh engine cuts them;
- `decompose`: each solid with the voids inside it (the mesh engine gives a void back as a part of
  its own, inside out);
- empty shapes (`union([])`, an intersection of parts apart);
- the `slice` of all of them, its lines and arcs exact (a cylinder's section is a circle), the
  solid just above the plane as the mesh engine cuts it (a cube sliced at its top is empty, and
  so is one sliced within the tolerance of it); a section that would be an ellipse or another
  conic (a tilted cylinder or cone) or that crosses a free-form surface is an error that says so,
  and so is a face crossing the plane almost parallel to it (within about 0.8°), which has no
  clear line there (see [`slice`](/reference/geometry/modifiers/#slice));
- STEP files of them, every surface kind as its own STEP entity.

Everything else is a `NotImplementedError` that names what is missing and suggests
`engine: :manifold`, rather than a stand-in answer:

- shapes and operations: `extrude(twist:)`, `extrude(scale:)`, `helix`, `loft`; booleans,
  `trim_by_plane` and `split_by_plane` of solids with curved faces; hulls of curved solids; a
  solid's `offset`, `shell` and `round_edges` and `minkowski` (Minkowski sums), `project`.

Each of these turns on as Locus implements it. `kupcad check` reports what the B-Rep engine can't do
yet before the script runs ([`brep-unsupported`](/reference/tooling/lint-rules/)).

A STEP file holds only exact geometry, so a part built by the mesh engine (left on the default
engine, or made in a `CAD.with_config(engine: :manifold)` block) is a `NotImplementedError` that
names the part.
