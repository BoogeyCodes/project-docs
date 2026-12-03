# Outcome

> Lightweight Result and Option functional types for C# — plus **Outcome Studio**, a live
> railway-oriented programming playground built on them.

- **Repository:** https://github.com/BoogeyCodes/outcome
- **Status:** Complete (v0.2 — added Outcome Studio, the pipeline engine and the web app)
- **Primary stack:** C# / .NET 8 (library, NuGet-packable); ASP.NET Core 8 for the studio
- **Last updated:** 2026-12-03

## Overview

Outcome provides two types: `Option<T>` for a value that may be absent, and `Result<T, TError>` for an
operation that may fail with a typed error. Both come with `Map`, `Bind` and `Match` so operations
compose, and a missing value or an error short-circuits the rest of a chain. It is a small, focused
implementation of the "railway-oriented" pattern.

v0.2 makes that pattern tangible with **Outcome Studio**, an ASP.NET Core web app that runs real
multi-step workflows — a user signup, a store checkout, a money transfer — each built entirely from
`Result`, `Bind`, `Ensure` and `Option`. For a given input it draws the *railway*: a green success
track across the top with each step as a station, and the moment a check fails, a red switch dropping
to the error track while every station that never ran is greyed out. Because the engine threads state
through the steps with the library's own `Result.Bind`, the picture is not a mock-up — it is the real
short-circuiting behaviour made visible.

## Purpose and goals

`null` and exceptions are the usual ways to express "might be missing" and "might fail", and both are
easy to misuse: a `null` slips past the compiler, and exceptions for expected failures are heavy and
easy to forget. The goal was to put both cases in the type system, so the compiler forces you to
handle them, in a couple of small structs.

The studio's goal is to answer the question the library always raises in a review — *"what does this
buy me over `try`/`catch`?"* — by showing a non-trivial pipeline running on live input and making the
derailment the centre of the picture.

## Tech stack

| Area | Technology | Why |
| --- | --- | --- |
| Language / runtime | C# / .NET 8 | `readonly struct` fits value types |
| Packaging | NuGet | The library is reusable as a dependency |
| Engine | A small `Outcome.Pipeline` library | A reusable railway runner over the library |
| Web | ASP.NET Core 8 minimal API | The studio and its JSON API, little ceremony |
| Diagram | Inline SVG rendered in C# | No client framework; the diagram is server-rendered |
| Tests | xUnit, `WebApplicationFactory` | Combinators, the engine, and the booted app |
| Deploy | Multi-stage Dockerfile (sdk → aspnet) | One container for the studio |
| CI | GitHub Actions matrix | Linux/Windows; builds and packs the package |

## Architecture

```
  Browser ──► GET /            studio page (HTML + JS, pipeline catalogue embedded as JSON)
          └─► POST /api/run ──► PipelineRegistry.Find(key).Execute(inputs)
                                     │
                                     ▼
                                Railway.Run(seed, steps)   ← threads state with Result.Bind
                                     │  records a StepTrace per station (Ok / Error / Skipped)
                                     ▼
                                PipelineTrace ──► RailwayDiagram.Render() → inline SVG
                                     └────────► RunResponse (JSON): steps + summary + diagram
```

Three layers, each buildable on its own: `Outcome` (the dependency-free library, packed to NuGet),
`Outcome.Pipeline` (the engine and the demo pipelines, referencing the library), and `Outcome.Web`
(the studio, referencing the engine). The library is never touched by the app.

## Key design decisions

**Immutable value types.** Both core types are `readonly struct`s with value equality, so they compare
and behave like the values they wrap rather than reference objects.

**The combinator set.** `Map` transforms the contained value; `Bind` chains an operation that itself
returns the type (errors/absence short-circuit); `Match` collapses both cases into a result. `Result`
adds `MapErr`, `Ensure`, `Tap`/`TapErr` and `ToOption`; `Option` adds `Where` and `ToResult`.

**Bridges to the rest of C#.** `Option.From` turns a nullable (reference or value) into an Option;
`TryGetValue` follows the familiar `out` pattern; implicit conversion lets a value become `Some`; and
`Result.Try` captures a thrown exception as an error, so exception-based APIs fold into the type.

**The engine uses `Bind`, and wraps a trace around it.** `Railway.Run` could not just call `Bind`
down the chain and show the answer — it needs to report *every* step, including the ones that never
ran. So it steps the list itself: while the running `Result` is `Ok`, it `Bind`s the next step and
records the outcome via `Match`; once the `Result` is `Err`, each remaining step is recorded as
`Skipped` without running. The short-circuit is still the library's; the engine only observes it. This
is what lets the diagram distinguish "failed here" from "never reached".

**The demo pipelines showcase the whole surface.** Each step is a `Result`-returning function over an
immutable state record. Validation steps use `Ensure` (`age >= 13`, enough stock, sufficient funds);
catalogue, promo and coupon lookups return an `Option` turned into a `Result` with `ToResult(error)`,
so an absent-but-optional value passes through while an unknown one derails. The signup, checkout and
transfer flows were chosen so each derails at a different, recognisable point.

**The diagram is rendered in C#, not the browser.** `RailwayDiagram.Render` walks the `PipelineTrace`
and emits a self-contained SVG (its own `<style>` block, `WebUtility.HtmlEncode` on every label), so
`POST /api/run` returns both the structured steps *and* the finished picture. The page only injects it.
A run is also shareable: `/?p=signup&age=11&run=1` opens the studio and runs that exact input.

## Data and interface

**Library:** `Option<T>` — `IsSome`/`IsNone`, `Match`, `Map`, `Bind`, `Where`, `GetValueOr`,
`TryGetValue`, `ToResult`, `Option.Some`/`None`/`From`. `Result<T, TError>` — `IsOk`/`IsErr`, `Match`,
`Map`, `MapErr`, `Bind`, `Ensure`, `Tap`/`TapErr`, `GetValueOr`, `TryGetValue`, `ToOption`,
`Result.Ok`/`Err`/`Try`.

**Studio API:**

```
GET  /                  the studio page
GET  /api/pipelines     the catalogue: each pipeline's input fields and example presets
POST /api/run           { pipeline, inputs } → { success, summary, derailedAt, steps[], diagramSvg }
GET  /healthz           liveness
```

## Testing

Fifty-six tests across the solution. The library (21) covers construction, `Match`,
`Map`/`Bind`/`MapErr`, filtering, fallbacks, null-bridging and implicit conversion, `Try`, the
`Option`/`Result` conversions, `TryGetValue`, value equality, and a composed pipeline. The engine (26)
covers short-circuiting, the `Skipped`-after-derail trace, and each demo pipeline's success and every
distinct derailment point. The web app (9) boots the real application with `WebApplicationFactory` and
checks the page, the JSON API, the 400 on an unknown pipeline, and the diagram for both a success (an
`Ok` terminal) and a derailment (`error` then `skipped` steps and an `Err` terminal). CI runs on Linux
and Windows and builds the NuGet package.

## Challenges and lessons

**Showing "never reached" means not using `Bind` all the way.** The natural instinct is to fold the
steps with `Bind` and render the result — but that throws away which steps were skipped. Stepping the
list manually, and only consulting the library's `Bind`/`Match` at each station, kept the real
short-circuit while recovering the information the diagram needs.

**A separate project keeps the library honest.** The core stays dependency-free and NuGet-packable; the
engine and the web app live in their own projects that reference it. Adding a whole web product did not
add a single dependency or line to the thing people actually install.

## Future work

- Async combinators (`MapAsync`, `BindAsync`) and a studio that can run async steps.
- LINQ query syntax (`Select`/`SelectMany`) for the library.
- A pipeline builder in the studio so a visitor can compose their own steps.

## Links

- Repository: https://github.com/BoogeyCodes/outcome
- Related docs: [statemachine.md](statemachine.md) (another "make the control flow visible" app)
