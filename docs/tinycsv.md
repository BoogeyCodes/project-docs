# tinycsv

> A tiny, zero-dependency RFC 4180 CSV parser and stringifier for TypeScript — plus an interactive
> workbench that makes it tangible.

- **Repository:** https://github.com/BoogeyCodes/tinycsv
- **Status:** Complete (v0.2 — added tinycsv Workbench, the interactive app)
- **Primary stack:** TypeScript (library: standard library only), tsup, Vitest; Vite 5 for the app
- **Last updated:** 2026-12-01

## Overview

tinycsv parses and serialises CSV following RFC 4180, so quoted fields, escaped quotes, embedded
commas and newlines all work — the cases a naive `split(',')` gets wrong. It also maps to and from
arrays of objects, reads TSV via a delimiter option, and is round-trip safe.

v0.2 adds **tinycsv Workbench**, a Vite + vanilla-TypeScript app that turns the library into a tool:
paste or upload CSV/TSV, auto-detect the delimiter (or set the parse options by hand), and watch a
live parsed table, a per-column insight panel (inferred type, fill rate, distinct count, numeric
min/max) and a lossless round-trip export update as you type — with **ragged rows surfaced** rather
than hidden, and the whole session shareable via a URL. Every bit of logic lives in a DOM-free,
unit-tested model layer over the library itself.

## Purpose and goals

CSV looks trivial until a field contains a comma, a quote or a newline. The goal was a small, correct
parser and a matching stringifier that quotes only what needs quoting, with no dependencies.

## Tech stack

| Area | Technology | Why |
| --- | --- | --- |
| Language | TypeScript 5 | Typed API |
| Dependencies | None | Small and self-contained |
| Build | tsup | ESM + CJS + types |
| App | Vite 5 + vanilla TS | The workbench; pinned to 5 to keep Node 18 in CI |
| Tests | Vitest | Parse, stringify, round-trip, and the workbench model |
| Deploy | Multi-stage Dockerfile → nginx | Serves the static workbench build |
| CI | GitHub Actions matrix | Linux/Windows, Node 18/20/22 (lib + app) |

## Key design decisions

**A state-machine parser, not `split`.** Parsing walks the input character by character, tracking
whether it is inside a quoted field, so a delimiter, newline or `""` escape inside quotes is handled
correctly. Both `\n`, `\r\n` and bare `\r` endings are accepted.

**Stringify quotes only what needs it.** A field is quoted only if it contains the delimiter, a quote
or a newline (or always, on request), and `null`/`undefined` render as empty — so the output is
minimal and `parse(stringify(x))` returns the original data, which a test asserts.

**Object mapping on top.** `parseObjects` keys rows by a header; `stringifyObjects` writes a header
and rows, inferring columns or taking an explicit order.

**The Workbench is a DOM-free model over the library.** All of the app's logic lives in a pure
`web/model.ts` that imports tinycsv and is unit-tested like it: `buildWorkbench` splits text into a
renderable view and flags **ragged rows** against the modal column width; `detectDelimiter` sniffs the
likely delimiter with a quote-aware, consistency-first heuristic; `inferType`/`buildColumnStats`
derive per-column type, fill rate, distinct count and numeric range; `roundTrip` re-emits through the
library's `stringify`; and `encode/decode/mergeState` round-trip the whole session to a URL (the CSV
is only inlined when small). The browser layer only renders what the model returns, and a hand-rolled
UTF-8 byte count keeps the model free of DOM/Node globals so the library's typecheck stays clean.

## Testing

Forty-eight tests. The library (22): quoted fields with commas and newlines, doubled-quote escapes,
CRLF/CR endings, empty fields and lines, custom delimiters (TSV), trimming, trailing fields, object
mapping, selective quoting, and a parse/stringify round trip. The Workbench model (26): delimiter
auto-detection (including quoted delimiters), type inference, column stats, the view-model and
ragged-row detection, the round-trip export, and URL state encode/decode. CI runs the library and the
app typecheck, tests and build on Linux and Windows across Node 18/20/22.

## Future work

- Streaming parse for large files.
- Type coercion hooks (numbers, booleans, dates).
- Workbench: column sort/filter and a per-column histogram.

## Links

- Repository: https://github.com/BoogeyCodes/tinycsv
- Related docs: [tabulate.md](tabulate.md) (a CSV-to-table CLI in .NET)
