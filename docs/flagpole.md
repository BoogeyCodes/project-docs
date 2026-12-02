# flagpole

> A feature-flag service with deterministic percentage rollouts and a management dashboard, on FastAPI.

- **Repository:** https://github.com/BoogeyCodes/flagpole
- **Status:** Complete (v0.2 — added the dashboard and SQLite persistence)
- **Primary stack:** Python 3.11+, FastAPI, Pydantic; Jinja + SQLite for the dashboard
- **Last updated:** 2026-12-01

## Overview

flagpole is a service for feature flags. A flag has a master on/off switch, per-user allow and
deny lists, and a percentage rollout. The interesting part is the rollout: asked "is this user in the
40%?", flagpole answers the same way every time for the same user, so a gradual rollout does not make
a feature flicker on and off between requests.

v0.2 turns the service into a product: a **management dashboard** (`flagpole serve`) on top of the
JSON API, backed by a persistent **SQLite** store. The dashboard lists flags with rollout bars,
creates and edits them from forms, and adds the two tools that make a rollout legible — an **evaluate
tester** that shows whether a given user is on and *which 0–99 bucket* they fall in against the
threshold, and a **rollout simulator** that evaluates a synthetic cohort so the measured percentage
can be checked against the target. Both render over the exact same evaluation functions as the API, so
the engine is still the visible subject.

## Purpose and goals

Feature flags let a team deploy code switched off and turn it on gradually. The common failure is the
percentage rollout: if membership in "the 40%" is decided by a random number or a per-process hash, a
user moves in and out of the feature on every request or after every restart, which makes a rollout
impossible to reason about or debug.

Goals:

- Decide rollout membership **deterministically** per user, and make raising the percentage only ever
  add users (monotonicity), never remove them.
- Support explicit allow and deny lists alongside the percentage.
- Validate input at the edge so bad requests fail cleanly.
- Keep the evaluation logic pure and exhaustively testable.

Non-goals: persistence, multi-environment support and audit history are listed as future work. The
store is in memory behind a small interface so a database can be added without touching the API.

## Tech stack

| Area | Technology | Why |
| --- | --- | --- |
| Framework | FastAPI | Typed request/response models and automatic OpenAPI with little code |
| Validation | Pydantic | Declarative model validation; bad input becomes a 422 for free |
| Server | uvicorn | Standard ASGI server |
| Hashing | `hashlib` (sha256) | A process-stable digest for rollout bucketing |
| Dashboard | Jinja2 templates | Server-rendered management UI over the same store |
| Persistence | SQLite (`sqlite3`) | A thread-safe store so flags survive restarts |
| Deploy | Dockerfile | Serves the dashboard with the database on a `/data` volume |
| Tests | pytest + FastAPI `TestClient` | Pure unit tests for logic, end-to-end tests for API + dashboard |
| CI | GitHub Actions matrix | Python 3.11, 3.12, 3.13 |

## Architecture

```
  HTTP request ─────────────┬──────────────────────┐
      │ JSON API            │ dashboard (HTML)
      ▼                     ▼
  FastAPI routes (app.py)   web.py (Jinja: list / edit / tester / simulator)
      │ both depend on the one injected store
      ▼
  FlagStore  ──  in-memory (store.py)  |  SqliteFlagStore (sqlite_store.py)
      │ flag
      ▼
  evaluate / bucket_for / rollout_estimate   (evaluation.py) — pure, stable bucket
      │
      ▼
  Evaluation { enabled, reason }
```

The store is injected by `create_app(store)` (and `create_web_app(store)`), so each test gets a fresh
store and the routes never reach for global state. The dashboard is the API app with HTML routes added
over the same store, so the two always agree.

## Key design decisions

**Determinism from a cryptographic hash.** The rollout bucket is `sha256(key + ":" + user) mod 100`.
Python's built-in `hash()` is salted per process, so using it would move a user to a different bucket
after every restart. A sha256 digest is stable across processes and machines, which is the exact
property a rollout needs. The test suite asserts determinism and that a user enabled at X% stays
enabled at every higher percentage.

**Rule precedence is explicit.** Evaluation applies rules in a fixed order — master switch, deny
list, allow list, then the percentage — and returns a human-readable reason for the decision. The
reason is part of the response, so an operator can see *why* a user got the answer they did.

**Evaluation is a pure function.** `evaluate(flag, user_id)` does no I/O, so its properties can be
tested cheaply and exhaustively, including a statistical check that a 30% rollout lands roughly 30% of
2,000 users on.

**One interface, two stores.** `FlagStore` is a dozen lines, and the API, dashboard and rules depend
only on its shape. `SqliteFlagStore` (v0.2) implements the same surface with a thread-safe SQLite
connection and JSON-encoded list fields, so persistence was added without touching a route — and a
PostgreSQL or Redis store would drop in the same way.

**The dashboard reuses the engine, not a copy of it.** `web.py` renders HTML over the same
`evaluate`, `bucket_for` and `rollout_estimate` functions the API calls, so the evaluate tester and
the rollout simulator show the real decision and the real bucket, never a re-implementation that could
drift. The tester surfaces `bucket_for` directly, turning the deterministic rollout from a black box
into something an operator can see.

## Data and interface

**Flag:** `key` (lowercase slug), `description`, `enabled`, `rollout_percentage` (0–100),
`enabled_for`, `disabled_for`.

**REST surface.**

```
GET    /health
GET    /api/flags                           list
POST   /api/flags                           create (201, 409 on duplicate)
GET    /api/flags/{key}                     fetch (404 if absent)
PUT    /api/flags/{key}                     replace
DELETE /api/flags/{key}                     delete (204)
GET    /api/flags/{key}/evaluate?user_id=   { enabled, reason }
GET    /docs                                Swagger UI
```

## Testing

Forty-five tests. The evaluation logic is unit-tested in isolation for rule precedence, determinism,
monotonicity in the percentage, and the rough distribution of a partial rollout. The API is tested
end to end with FastAPI's `TestClient`: full CRUD, duplicate (409) and not-found (404) handling, key
and percentage validation (422), and the evaluate endpoint reflecting the lists and the rollout. The
`SqliteFlagStore` is tested for round-trips, duplicate/not-found handling and persistence across
connections, and the dashboard through the `TestClient`: listing, create/edit/delete via forms,
seeding, and the evaluate tester and rollout simulator. CI runs them across Python 3.11 to 3.13.

## Running and deployment

`pip install -e ".[web]"` then `flagpole serve --db flagpole.db` runs the dashboard and API on port
8000 (Swagger at `/docs`); the JSON-only app is still `uvicorn flagpole.app:app`. The included
`Dockerfile` serves the dashboard and keeps the SQLite database on a `/data` volume, so a real
deployment is now a single container — persistence is no longer the missing piece.

## Challenges and lessons

**The built-in hash trap.** The first instinct for bucketing is `hash((key, user)) % 100`. It passes
a quick manual test and fails silently in production, because Python salts `hash` per process, so
every restart reshuffles who is in the rollout. Writing the determinism test first surfaced it
immediately and forced the switch to `hashlib`. A good reminder that "works once" and "works
repeatably" are different claims, and only the test proves the second.

**Testing a percentage.** You cannot assert an exact count for a hash-based rollout, so the test
checks that 30% of 2,000 users lands in a sensible band and, more usefully, that membership is
monotonic in the percentage — a property that must hold exactly and catches real logic errors.

## Future work

- A PostgreSQL or Redis store behind the same `FlagStore` interface for multi-instance deployments.
- Audit history on the dashboard: who changed a flag and when.
- Per-environment flag values (dev / staging / prod).
- Bulk evaluation of all flags for a user in one request.

## Links

- Repository: https://github.com/BoogeyCodes/flagpole
- Related docs: [ratekit.md](ratekit.md) (the same emphasis on deterministic, testable logic)
