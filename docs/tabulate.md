# tabulate

> Render CSV or TSV as an aligned ASCII, Unicode-box, Markdown or HTML table — from a .NET CLI or a
> web studio.

- **Repository:** https://github.com/BoogeyCodes/tabulate
- **Status:** Complete (v0.2 — added the web studio and two output styles)
- **Primary stack:** C# / .NET 8 (library + CLI); ASP.NET Core 8 for the studio
- **Last updated:** 2026-11-30

## Overview

tabulate reads CSV or TSV — from a file or stdin — and prints an aligned table. The core library
parses the CSV (quotes, embedded commas and newlines) and renders it in one of four styles: an ASCII
box or a Unicode box for the terminal, a GitHub-flavoured Markdown table for a document, or an escaped
HTML `<table>`, all with per-column alignment. A thin CLI drives it from the shell.

v0.2 adds **Tabulate Studio**, an ASP.NET Core 8 web app over the same library: paste CSV/TSV and get
a live-rendered table, choosing the delimiter, style, alignment, header and max cell width, with a copy
button and an HTML live preview. The same formatting is a `POST /api/format` JSON API, and the options
are shareable as query parameters.

## Purpose and goals

Raw CSV is unreadable in a terminal, and hand-aligning Markdown pipes is tedious. The goal was a small
tool that parses CSV properly (quotes, embedded commas and newlines), measures the columns, and prints
a correctly aligned table in either format.

## Tech stack

| Area | Technology | Why |
| --- | --- | --- |
| Language / runtime | C# / .NET 8 | Fast startup for a CLI |
| Web | ASP.NET Core 8 (minimal API) | Tabulate Studio and the JSON API over the library |
| Tests | xUnit, `WebApplicationFactory` | Reader, renderer, in-process CLI, and the web app |
| CI | GitHub Actions matrix | Linux and Windows |

## Architecture

```
  stdin / file ─┐
                ├─► Csv.Parse (RFC 4180) ─► rows ─► TableRenderer.Render ─► ASCII | Box | Markdown | HTML
  Studio form ──┘                                        ▲
  /api/format (JSON) ─► Formatter (resolve options) ─────┘

  src/Tabulate.Core   the reader + renderer (no I/O)
  src/Tabulate        the CLI (args, I/O, exit codes)
  src/Tabulate.Web    Tabulate Studio: a minimal API serving the page and /api/format
```

The reader/renderer live in `Tabulate.Core` with no CLI or web concerns, so both front ends — the CLI
(`Cli.Run`, driven in-process by tests) and the web app (`Formatter` over the same `TableRenderer`) —
are thin layers over one engine.

## Key design decisions

**Library and CLI are separate.** `Csv.Parse` and `TableRenderer.Render` know nothing about arguments
or I/O, so they are unit-tested directly, and the CLI (`Cli.Run`) is tested in process by passing args
and capturing stdout/stderr and the exit code.

**Deterministic output.** The renderer emits `\n` line endings rather than `Environment.NewLine`, so
output is byte-identical on every platform and can be asserted exactly in tests.

**Alignment in every format.** A `l,r,c` spec pads each cell left/right/center in the ASCII and
Unicode-box styles, encodes the same with the standard `:---`, `---:`, `:---:` colons in Markdown, and
becomes a `text-align` inline style in HTML. Ragged rows are padded to the widest column, and HTML
cells are escaped.

**One engine, two front ends.** The web layer resolves its string options (delimiter, style,
alignment) in a small `Formatter` and then calls the exact same `TableRenderer.Render` the CLI uses, so
the studio, the JSON API and the command line can never drift apart.

## Testing

Thirty-two tests: the CSV reader (quotes, delimiters, newlines, escapes, empty fields), the renderer
(alignment, borders, the Markdown separator row, header handling, ragged rows, empty input, and the
new Unicode-box and HTML styles with escaping), the CLI end to end (ASCII and Markdown, TSV, alignment,
help, and every error path), and the web studio driven with `WebApplicationFactory<Program>` (the page,
the JSON API across all four styles, HTML escaping, the form post and health). CI runs on Linux and
Windows.

## Challenges and lessons

**Assert against real output, not guessed output.** The Markdown separator widths and the exact
spacing were easier to get right by rendering once, capturing the output, and pinning the tests to it,
rather than predicting the strings — which also surfaced a line-ending issue that the deterministic
`\n` fixed.

## Future work

- Unicode-width awareness for CJK characters.
- CSV/JSON output styles, and file upload in the studio.

## Links

- Repository: https://github.com/BoogeyCodes/tabulate
- Related docs: [tinycsv.md](tinycsv.md), [jsondiff.md](jsondiff.md)
