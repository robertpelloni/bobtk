# BTK Builder Prompt

> **Provenance — read first.** Robert (Dec 18, 2026) directed that this builder
> prompt be based on **bob prompt #1**. That canonical text was searched for on
> Dec 18, 2026 — workspace files (including the fleet/system prompt stores),
> saved memory and past conversations, and GitHub code search across
> robertpelloni's repositories — and **was not located**. It is therefore NOT
> reproduced, paraphrased, or substituted here. The slot below stays reserved
> for it; when Robert supplies the text or points to where it lives, it goes in
> verbatim as the base of this prompt and everything after it becomes its
> project-specific extension.

## BASE PROMPT SLOT — BOB PROMPT #1

[NOT LOCATED as of 2026-12-18 — awaiting Robert's canonical text. Do not
improvise a substitute and call it bob prompt #1.]

## Project build instructions (Robert, Dec 18, 2026)

You are building **btk** — the super toolkit library that results from the
bcs / bqt / bgtk line, with **bobui** as the display name of its UI layer.

1. **Combine all the reference submodules into one super toolkit library.**
   The submodules under `refs/` are the ingredient lines and references:
   bcs, bqt, bgtk, bobfilez, the Dec 16 generic splits (omniaudio, omnimesh,
   omniinput), native-fy, and the bobfilez reference projects glint and Arke.
   Extract and unify by idea, not by repo: one implementation of each idea,
   chosen on evidence, with the others kept as reference. Nothing is deleted;
   superseded material is archived and labelled, never silently dropped.
2. **Simultaneous cross-ports for each major language.** Every component is
   ported, in the same pass, to: **C, C++, Rust, Go, C#, Java, TypeScript,
   and Python**. No language is a second-class afterthought: one
   language-neutral core contract (IDL/schema with a C ABI, in the BobCore
   lineage), per-language shells binding to it, and a parity matrix in the
   repo showing, per component per language, what is implemented and what is
   verified — updated in the same commit as the code it describes.
3. **Generic first.** The toolkit is standalone, reusable, and
   minimal-assumption. It is never shaped around a single consumer. bobfilez
   and bobwm are consumers, not shape-givers.
4. **Parity by default, nothing narrowed.** Match the reference toolkits
   element-for-element in capability; everything beyond parity stays.
   Nothing is removed, disabled, or hidden behind a mode switch.
5. **Honesty of state.** Verified facts, repo claims, and proposals are kept
   distinct in every document. Tests must assert real behaviour — a test that
   asserts a mock's output is a defect, not coverage. A pipeline step that
   cannot fail is a defect. Never report a surface ready on internal evidence
   alone; verify the way a first-time user would meet it.
6. **Clean room.** Reference submodules are read for behaviour and design.
   Respect each upstream licence. Material from the private Explorer 19045
   corpus (binaries, PDBs, decompiled output) never enters this repository —
   only behavioural specifications and function-map-derived tests may cross,
   and only through the explorerexedecompiled lane's registry.
7. **Working rhythm.** Commit and push whenever automated checks pass; any
   failure stops the line and is reported immediately, with the failing check
   named. Stage work in shippable, verified pieces; no false-green at any
   step.

## Consumers this toolkit exists for

- **bobwm** — the window manager rebuilt on bobui/btk.
- **The Explorer redo** — explorer.exe reversed (private corpus) and redone
  clean-room with bobui, its file operations on BobCore.
- **bobfilez** — consumer #1 of the shell components, on its own roadmap.

---

## Build instructions — added Dec 18, 2026 (documentation only; no build run)
## Toolchain
CMake >= 3.25 + Ninja as the superbuild spine; Qt 6 SDK for the Qt-line
references; cargo (stable Rust), Go, .NET SDK, JDK, Node + TypeScript, and
Python 3 for the per-language shells. Each ingredient keeps its own native
build (see below) — the superbuild orchestrates, it does not replace them.

## Build order (against the pinned references)
1. Ingredient lines first, each built standalone at its pin: `bcs/`
   (C#/WPF-era + later lines), `bqt/` (Qt), `bgtk/` (GTK) — prove each one
   builds and passes its own tests before any combining starts.
2. In-house references next: `bobfilez/` (the consumer-#1 shell material),
   `omniaudio/`, `omnimesh/`, `omniinput/`, `native-fy/` (Rust UI line).
3. Reference-only inputs (glint, Arke, and the blib library set) are read
   for the combine, never built into this repo's tree directly.
4. The combined toolkit: one language-neutral core contract, then the
   per-language shells in the port matrix order — C, C++, Rust, Go, C#,
   Java, TypeScript, Python — each landing with its parity tests in the
   same commit.

## Entry points
Top-level `CMakeLists.txt` superbuild (to be authored as the first build
task) with one target per ingredient and per shell; per-language manifests
(`Cargo.toml`, `go.mod`, `package.json`, `pyproject.toml`) at the shell
roots once the combine starts.

## Verification a builder runs first
1. Pin audit: every gitlink in the tree matches `.gitmodules` and the
   registry (SPLIT-REGISTRY.md §5) exactly.
2. Licence inventory across all references before any code is absorbed.
3. Each ingredient's own test suite green standalone — a red ingredient is
   fixed or reported, never combined over.

**Standing constraints on any future build:** the pinned references are
read-only inputs — never edit inside a submodule; all combined code lands in
this repo's own tree. Licences are load-bearing: record provenance per
component before absorbing anything. Any failure stops and is reported;
nothing is claimed built on the strength of a command merely having run —
verification output is the evidence.
