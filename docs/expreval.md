# expreval

> A safe arithmetic expression evaluator for Python (no `eval`) — plus a web calculator and function
> plotter built on it.

- **Repository:** https://github.com/BoogeyCodes/expreval
- **Status:** Complete (v0.2 — added the web app)
- **Primary stack:** Python 3.10+ (library: standard library only); FastAPI for the `[web]` extra
- **Last updated:** 2026-11-30

## Overview

expreval evaluates a mathematical expression from a string safely: a tokenizer feeds a shunting-yard
parser, and the resulting postfix is evaluated. It supports operators, parentheses, functions,
constants and variables — and nothing else, so it cannot run arbitrary code the way `eval` can.

v0.2 adds a **web app** (`expreval serve`, the optional `[web]` extra) over the same evaluator: a
**calculator** (type an expression, bind variables like `x=3, y=4`, pick from a palette of the
constants and functions) and a **function plotter** (enter an expression in `x` over a range; it is
sampled server-side and drawn as an inline SVG curve where points that fail — such as `log(x)` for
`x ≤ 0` — become gaps rather than errors). A JSON API (`/api/eval`, `/api/plot`) shares the same
compute, and the library itself stays dependency-free.

## Purpose and goals

Evaluating a user-supplied formula with Python's `eval` is a security hole. The goal was a small,
dependency-free evaluator that computes the arithmetic itself, handles the real parsing concerns
(precedence, associativity, unary minus, function arguments), and reports every failure as a clear
`ExprError`.

## Tech stack

| Area | Technology | Why |
| --- | --- | --- |
| Language | Python 3.10+ | Clear, and `math` provides the functions |
| Library dependencies | None | Safe and self-contained |
| App (`[web]` extra) | FastAPI + Uvicorn + Jinja2 | The calculator, plotter and JSON API |
| Charting | Hand-built inline SVG | No plotting dependency; the curve is a string |
| Tests | pytest | Arithmetic, functions, variables, errors, CLI, the compute helpers, the app |
| CI | GitHub Actions matrix | Python 3.10–3.13 |

## Architecture

```
  string -> tokenize -> shunting-yard parse (-> postfix) -> stack evaluation -> float
                                                                   ▲
  compute.py  parse_vars / evaluate_request / sample_expression / render_chart_svg
                                                                   │
  web.py  calculator + plotter pages and /api/eval, /api/plot  ────┘
```

The web layer reuses the evaluator: `compute.py` holds pure, DOM-free helpers (parse a bindings
string, evaluate to a value-or-error dict, sample an expression across a range with `None` for failed
points, and render the samples as an SVG line chart), and `web.py` is a thin FastAPI layer over them —
so the pages and the JSON API compute identically and the helpers are unit-tested like the library.

## Key design decisions

**Shunting-yard, not `eval`.** Tokens are reordered into postfix by the shunting-yard algorithm,
respecting precedence and the right-associativity of `^`, then evaluated on a stack. The only
operations available are the ones built in, so a formula cannot reach outside arithmetic.

**Unary minus bound correctly.** Unary minus is given a precedence between `*` and `^`, so `-2^2` is
`-(2^2) = -4`, matching mathematical convention, and the parser distinguishes unary from binary minus
by what precedes it.

**Function argument counting in the parser.** The parser tracks how many comma-separated arguments a
call has, so `max(1, 2, 3)` and the optional-argument `log(x, base)` and `round(x, n)` all work, with
arity checked at evaluation.

**Every failure is an ExprError.** Unbalanced parentheses, unknown names, wrong argument counts,
division by zero and math domain errors all raise one exception type with a message, never a bare
crash.

## Testing

Sixty-one tests covering precedence and associativity, unary minus, scientific notation, constants,
single/variadic/optional-argument functions, nested calls, variables, and every error path, plus the
CLI. The app adds tests for the pure compute helpers (the bindings parser, value-or-error evaluation,
and the sampler producing the right number of points with `None` where evaluation fails) and the
FastAPI app via `TestClient` (the calculator and plotter pages, and the JSON endpoints). CI runs on
Python 3.10–3.13.

## Challenges and lessons

**`round` needs an integer precision.** Passing a float second argument to Python's `round` raises a
`TypeError`; the fix was to coerce it, and to wrap such library errors as `ExprError` so the evaluator
never leaks an unexpected exception type.

## Future work

- Boolean and comparison operators.
- A pluggable function registry.
- Plotting two expressions at once, and a shareable permalink for a plot.

## Links

- Repository: https://github.com/BoogeyCodes/expreval
- Related docs: [gridcalc.md](gridcalc.md) (a formula parser in TypeScript)
