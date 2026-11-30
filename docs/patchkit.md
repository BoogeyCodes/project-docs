# patchkit

> Parse, summarise and apply unified diffs — from a library, a CLI, or a web viewer.

- **Repository:** https://github.com/BoogeyCodes/patchkit
- **Status:** Complete (v0.2 — added the web viewer)
- **Primary stack:** Python 3.10+ (library: standard library only); FastAPI for the `[web]` extra
- **Last updated:** 2026-11-30

## Overview

patchkit reads a unified diff into a structured model, summarises what it touches (files, hunks, lines
added/removed), classifies each file (new/deleted/renamed/modified), and applies the patch to in-memory
file contents so the result can be checked — all without shelling out to `git apply`, and with a
dependency-free core.

v0.2 adds a **web viewer** (`patchkit serve`, the optional `[web]` extra): paste a unified diff and see
it rendered — a summary, a per-file diffstat, and each hunk with old/new line numbers and coloured
add/remove lines — then dry-run **apply** a file's change to pasted content and get the result or the
exact context-mismatch error. Every view has a JSON twin (`/api/parse`, `/api/apply`) sharing the same
compute, and the library itself stays dependency-free.

## Purpose and goals

An AI coding agent hands its work back as a unified diff. To evaluate a run you need to know what the
diff actually does and whether it even applies cleanly to the given code. patchkit is the small toolkit
for that: a parser, a summariser and an in-memory apply.

## Key design decisions

**A faithful unified-diff parser.** Handles `diff --git`, `---`/`+++` headers, `@@` hunks and
`/dev/null` for new/deleted files, counting added/removed lines per hunk and per file.

**Apply with a precise failure.** `apply_patch` returns a new `path -> contents` mapping without
mutating the input; a hunk whose context does not match raises `ApplyError` naming the exact line, so
you learn immediately that a patch does not fit the code it claims to.

**Git-style summaries.** `summary()` gives the one-liner, `stat()` the per-file `(path, added, removed)`.

**One engine behind three front ends.** The viewer reuses the parser and apply unchanged: a pure
`view.py` turns a `Patch` into a render model (each hunk line paired with its old/new line numbers, the
per-file diffstat, and a single-file apply), and `web.py` renders that as HTML and the same JSON. So the
CLI, the web pages and the API all compute from the same model, and the render model is unit-tested like
the rest of the library.

## Testing

Thirty-three tests over parsing (modifications, new files, deletions, multi-file summaries, hunk counts,
singular/plural wording, non-diff rejection), applying (modify, create, delete, add-only hunks, context
mismatch, missing target, immutability) and the CLI — plus the viewer's render model (hunk
line-numbering, change kinds, diffstat, single-file apply) and the FastAPI app via `TestClient`
(rendering, the JSON API, apply success and context mismatch). CI on Python 3.10–3.13.

## Links

- Repository: https://github.com/BoogeyCodes/patchkit
- Related: [sandrun.md](sandrun.md), [difflens.md](difflens.md)
