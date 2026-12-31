---
title: Tests
description: Test blocks, test("name") do ... end, which kupcad test runs and everything else compiles to nothing.
sidebar:
  order: 10
---

A file's tests are `test` blocks at its top level: a name and a body that asserts. They are
compiled to nothing by `kupcad build` and `run`, by the editor's preview and when the
file is imported, so a library's tests live in its own file and cost its users nothing.
[`kupcad test`](/reference/tooling/cli/#kupcad-test) compiles and runs them.

## test

```kupcad frame="none"
test("name") do
  ...
end

test("name", skip: reason) do
  ...
end
```

```kupcad
def bolt(len)
  cylinder(r: 3, h: len)
end

test("a bolt is as long as asked") do
  assert_near(bolt(10).bbox.z_size, 10)
end

test("a bolt is round") do
  assert_equal(bolt(10).genus, 0)
end

puts bolt(10).genus   # 0
```

| Part | Description |
|---|---|
| `"name"` | A string literal, not empty: what the report calls the test, and what `--filter` matches. |
| `skip:` | Optional. Anything but `false` or `nil` skips the test; a String is the reason, shown in the report. |
| block | The test's body, without parameters. |

**The body is a block**, run after the file's whole top level has run, wherever the test
stands in it: a test written above the code it tests sees that code, and the tests keep the
order they are written in. It reads the
file's variables and methods, private ones included, and sets the file's variables, so a test
that changes one changes it for the tests after it. A variable the body first sets is its own,
gone when the test ends, so a test doesn't depend on the one before it, under `--filter`
either. The tests run in order; the file's model is left where it is, and nothing is built.

**`next` and `return` leave the test**, as they leave any block; it passes or fails on what
ran before them. `break` straight in a test's body is a compile error (`invalid-test`): the
block is given to no iterating method for it to leave. In a loop or an iterating block inside
the test, `break` works as anywhere.

```kupcad frame="none"
count = 0

test("counts a part") do
  count += 1          # the file's variable: the next test sees 1
  spare = 3           # the test's own: no other test sees it
  next if count > 5   # leaves this test, which passes
  assert_equal(count, 1)
end
```

**Each test is on its own.** A failed [`assert`, `assert_equal` or
`assert_near`](/reference/stdlib/kernel/#assert), any other error raised in the body, and a
kernel error (a measure of an impossible shape) fail that test, and the next one runs. An
error that stops the run (a stack overflow, the memory limit, `--timeout`) ends the file,
which is reported as not run. A time limit that runs out inside an operation that can't be
stopped (a sketch's offset) ends the whole `kupcad test` run there. What a test prints is printed as the file's own output is.

**A test is skipped by its own `skip:`.** `skip: true` leaves its body out of the run, and
`skip: "waiting on the new hinge"` says why; the report shows it (`skip name: reason`) and
counts it as skipped, so it isn't forgotten. The value is the file's own code, so a test can
be skipped on a condition: `test("exact volume", skip: CAD.config.engine == :manifold) do`.

```kupcad frame="none"
test "the lid snaps on", skip: "waiting on the new hinge" do
  assert_near(lid.bbox.size[0], 40)
end
```

**Only the file run has tests that run.** A file it imports has its `test` blocks compiled to
nothing, so a library's tests run from its own folder and never from a project that uses it.

**Running some of them.** `kupcad test --filter <text>` runs the tests whose name contains the
text and counts the rest as skipped; in the editor, the `Run test` button above a block runs
that one, and `Run all tests` above the first runs the file's. `--fail-fast` stops at the
first failure, and `--watch` runs the tests again whenever a file they depend on changes.
`--format json` gives the report as one document, for a CI job to read.

**Raises:** the compile error `invalid-test` for a test block inside a `def`, a class, a block
or a branch, for a `test(...)` without a block, for a name that isn't a string literal or is
an empty one, for an argument after it other than `skip:`, and for a block with parameters; `kupcad check` reports it too. `test` is a
built-in name, as `cube` is: assigning it or writing a `def test` is `builtin-redefined`.

```kupcad frame="none"
def f
  test("inside") do     # invalid-test: a test block goes at the top level of a file
  end
end

test(:name) do          # invalid-test: the name is a string literal
end
```

[kupcad test](/reference/tooling/cli/#kupcad-test) · [assert, assert_equal,
assert_near](/reference/stdlib/kernel/#assert) · [Keeping it correct](/mastering/keeping-it-correct/)
