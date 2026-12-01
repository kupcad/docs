---
title: Contributing
description: How to help with KupCAD — report a bug, fix a page, add a part to the catalog or work on the language itself — and how it is built.
---

KupCAD is open source, and help is welcome in any size: a bug report, a clearer sentence, a part
for the catalog, a change to the language.

## Ways to help

- **Report a bug or propose an idea.** [Open an issue](https://github.com/kupcad/kupcad/issues)
  with the script that shows it and what `kupcad --version` prints. A security problem goes by
  mail instead, as the [security policy](https://github.com/kupcad/kupcad/blob/main/SECURITY.md)
  says.
- **Fix these pages.** Every page has an "Edit page" link at its foot, which opens it in the
  [docs repository](https://github.com/kupcad/docs).
- **Add a part.** The [catalog](https://github.com/kupcad/catalog) is a package of parts and
  helpers written in KupCAD: fasteners, holes, patterns. Its
  [contributing guide](https://github.com/kupcad/catalog/blob/main/CONTRIBUTING.md) says what a
  part comes with.
- **Work on KupCAD itself.** The language, the geometry and the editors are in the
  [kupcad repository](https://github.com/kupcad/kupcad). Start with its
  [CONTRIBUTING.md](https://github.com/kupcad/kupcad/blob/main/CONTRIBUTING.md).

## How KupCAD is built

<figure class="kc-diagram kc-diagram-wide">
<svg viewBox="0 0 640 384" width="640" height="384" role="img" aria-label="The core, in Zig, is built three ways: the kupcad command, a WebAssembly module and a C library. The VS Code extension and the desktop app run the command; the playground runs the module, and the websites embed the playground; the Ruby gem and the Python package load the library.">
  <g fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
    <rect x="8" y="8" width="624" height="84" rx="6" />
    <rect x="8" y="134" width="196" height="56" rx="6" /><rect x="222" y="134" width="196" height="56" rx="6" /><rect x="436" y="134" width="196" height="56" rx="6" />
    <rect x="8" y="232" width="196" height="56" rx="6" /><rect x="222" y="232" width="196" height="56" rx="6" /><rect x="436" y="232" width="196" height="56" rx="6" />
    <rect x="222" y="330" width="196" height="46" rx="6" />
    <path d="M106 92 L106 132" /><path d="M101 126 L106 132 L111 126" />
    <path d="M320 92 L320 132" /><path d="M315 126 L320 132 L325 126" />
    <path d="M534 92 L534 132" /><path d="M529 126 L534 132 L539 126" />
    <path d="M106 190 L106 230" /><path d="M101 224 L106 230 L111 224" />
    <path d="M320 190 L320 230" /><path d="M315 224 L320 230 L325 224" />
    <path d="M534 190 L534 230" /><path d="M529 224 L534 230 L539 224" />
    <path d="M320 288 L320 328" /><path d="M315 322 L320 328 L325 322" />
  </g>
  <g font-family="ui-sans-serif, system-ui, sans-serif" font-size="12" fill="currentColor" text-anchor="middle">
    <text x="320" y="34" font-size="14" font-weight="600">The core, in Zig</text>
    <text x="320" y="56" opacity="0.8">the language: parser, compiler, virtual machine, built-ins</text>
    <text x="320" y="76" opacity="0.8">two geometry engines (meshes, exact B-Rep) · the exporters · the tools</text>
    <text x="106" y="158" font-size="14" font-weight="600">kupcad</text>
    <text x="106" y="177" opacity="0.8">the CLI, the language server</text>
    <text x="320" y="158" font-size="14" font-weight="600">kupcad.wasm</text>
    <text x="320" y="177" opacity="0.8">the core in a browser</text>
    <text x="534" y="158" font-size="14" font-weight="600">libkupcad</text>
    <text x="534" y="177" opacity="0.8">the core as a C library</text>
    <text x="106" y="256">the VS Code extension</text>
    <text x="106" y="275">the desktop app</text>
    <text x="320" y="256">the playground:</text>
    <text x="320" y="275">editor, viewer, parameters</text>
    <text x="534" y="256">the Ruby gem</text>
    <text x="534" y="275">the Python package</text>
    <text x="320" y="350">kupcad.org · kupcad.dev</text>
    <text x="320" y="367">the examples on these pages</text>
  </g>
</svg>
<figcaption>One core, built three ways. Everything else is a way to reach it.</figcaption>
</figure>

Everything that knows the language or geometry is in **the core**, written in Zig. A script is
parsed, compiled to bytecode and run on a virtual machine. Running it draws nothing: each shape
is a node in a graph, and only what the model needs is built, by one of two engines. Manifold
works on meshes and is fast; Locus, KupCAD's own kernel, keeps exact faces and curves for STEP.
The exporters write the result. The formatter, the linter and the language server read the same
parsed script the compiler does.

The core is built three ways, and the rest stands on one of them:

- **`kupcad`**, the command. The VS Code extension and the desktop app run it as their language
  server, and show the previews it sends.
- **`kupcad.wasm`**, for browsers. The playground runs it in a worker; the website, the IDE and
  the examples on these pages embed the playground.
- **libkupcad**, a C library, which the Ruby gem and the Python package load.

So a new method, a fixed boolean or a better error message is one change in the core, and
reaches every one of them with the next release.

## Working on the code

[CONTRIBUTING.md](https://github.com/kupcad/kupcad/blob/main/CONTRIBUTING.md) in the kupcad
repository is the way in: how to build and test, a table of where each kind of change goes, the
conventions, and what a pull request needs. In short:

```sh
git clone --recurse-submodules https://github.com/kupcad/kupcad
cd kupcad && pnpm install
cd core && zig build        # -> core/zig-out/bin/kupcad
pnpm test:core              # the Zig test suite
```

The documents it points to, for the part you mean to change:

| To work on | Read |
|---|---|
| The language, the VM, the exporters, the CLI | [core/docs/architecture.md](https://github.com/kupcad/kupcad/blob/main/core/docs/architecture.md): the pipeline, the memory model, the layers, the limits, the tests |
| The B-Rep kernel | [Locus's README](https://github.com/kupcad/kupcad/blob/main/core/src/locus/docs/README.md) and its [architecture.md](https://github.com/kupcad/kupcad/blob/main/core/src/locus/docs/architecture.md): the model, the tolerances, each operation's pipeline |
| The editors and the viewer | [packages/README.md](https://github.com/kupcad/kupcad/blob/main/packages/README.md) and [packages/architecture.md](https://github.com/kupcad/kupcad/blob/main/packages/architecture.md) |
| The Ruby gem, the Python package | [bindings/ruby](https://github.com/kupcad/kupcad/blob/main/bindings/ruby/README.md), [bindings/python](https://github.com/kupcad/kupcad/blob/main/bindings/python/README.md) |

They live beside the code they describe, and change in the same commits; this page only points
at them.

## The licence

KupCAD is under the AGPL-3.0, and also offered under commercial licences. So that a contribution
can be in both, its author signs a
[Contributor License Agreement](https://github.com/kupcad/kupcad/blob/main/.github/CLA.md) on
their first pull request: a licence to the maintainer, not a transfer, and you keep the copyright
of your work. The [License FAQ](https://github.com/kupcad/kupcad/blob/main/LICENSE-FAQ.md) says
more. The examples and the catalog are MIT.
