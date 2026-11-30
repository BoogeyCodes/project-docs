# globlite

> A tiny, zero-dependency glob matcher for TypeScript (compiled to RegExp) — plus an interactive
> playground to see what a pattern matches.

- **Repository:** https://github.com/BoogeyCodes/globlite
- **Status:** Complete (v0.2 — added the playground app)
- **Primary stack:** TypeScript (library: standard library only), tsup, Vitest; Vite 5 for the app
- **Last updated:** 2026-11-30

## Overview

globlite matches file paths against glob patterns — `*`, `**`, `?`, character classes and brace
expansion — by compiling the pattern to a regular expression. It matches strings, not the file
system, so it drops in wherever you already have a list of paths.

v0.2 adds the **globlite playground**, a Vite + vanilla-TypeScript app that makes a pattern tangible:
type one or more globs (with `!` negation) and an editable list of paths highlights the matches live,
with a "N of M paths match" count, the compiled `RegExp` and the brace expansion shown per pattern,
and `nocase`/`dot` toggles — all driven by the library itself.

## Purpose and goals

Matching paths against a pattern is a recurring need, and the full glob libraries are heavy. The goal
was the subset people actually use, translated to an inspectable `RegExp`, with no dependencies.

## Tech stack

| Area | Technology | Why |
| --- | --- | --- |
| Language | TypeScript 5 | Typed API |
| Dependencies | None | Small and self-contained |
| Build | tsup | ESM + CJS + types |
| App | Vite 5 + vanilla TS | The playground; pinned to 5 to keep Node 18 in CI |
| Tests | Vitest | Matching, brace expansion, and the playground view model |
| CI | GitHub Actions matrix | Linux/Windows, Node 18/20/22 (lib + app build) |

## Key design decisions

**Compile to RegExp.** A pattern is brace-expanded, then each result is translated to an anchored
regex source: `*` → `[^/]*`, `?` → `[^/]`, `**/` → `(?:[^/]*\/)*` so it spans or skips whole segments,
character classes map across, and every other character is escaped to match literally. Matching is
then a fast, inspectable `RegExp`.

**Brace expansion is separate.** `a.{js,ts}` is expanded to `['a.js', 'a.ts']` before translation,
with nested and multiple groups handled, which keeps the translator simple.

**Path-aware wildcards and dotfiles.** `*` and `?` do not cross `/`, and by default they do not match
a leading dot in a segment (so `*` does not match `.env`); `{ dot: true }` and `{ nocase: true }`
adjust this.

**A DOM-free view model for the playground.** The app keeps all of its logic — parsing the pattern
box (comma- or newline-separated, with commas inside `{…}` kept together), compiling each pattern to
its RegExp source and brace expansion, and deciding each path's match via the library's `isMatch` — in
a `web/model.ts` that touches no DOM, so it is unit-tested like the library. (Building it surfaced a
real bug: naive comma-splitting broke `src/**/*.{ts,tsx}`; the fix makes splitting brace-aware.)

## Testing

Thirty-four tests. The library (19): single-segment vs cross-segment wildcards, `?`, character classes
and negation, brace alternation (including nested), dotfiles, literal special characters,
case-insensitivity, pattern arrays, and `filter`. The playground (15): the brace-aware pattern parser,
the compiled view, live matching, negation and multiple patterns, and the match count. CI runs the
library and app typecheck, tests and build on Linux and Windows across Node 18/20/22.

## Future work

- `extglob` patterns.
- A `\`-separator mode for Windows paths.

## Links

- Repository: https://github.com/BoogeyCodes/globlite
