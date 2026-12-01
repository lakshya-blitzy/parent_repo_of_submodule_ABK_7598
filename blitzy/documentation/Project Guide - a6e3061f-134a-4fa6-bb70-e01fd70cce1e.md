# 1. Executive Summary

This release covers both services: a first unit test suite and its measurement for `customer-orders-api`, and a documented handler and accurate run instruction for `warehouse-catalogue-api`.

## 1.1 Project Overview

`services/customer-orders-api` is a small FastAPI service: seven handlers in one module, three pydantic models and three in-memory stores let a customer register, log in, browse a catalogue and order. `services/warehouse-catalogue-api` is its Express sibling: six routes over two Maps take in inventory, ship stock and dispatch. This release gives the Python service sixteen unit tests driving every handler in process plus the coverage tooling that measures its 57 statements, and gives the warehouse service a one-line summary above its application object and a run instruction naming the entry point that serves.

## 1.2 Completion Status

29.5 hours are complete out of 41.5 total, **71% complete**, with 12.0 hours remaining. The remainder is path-to-production work: pipeline enforcement, the interpreter floor, the warehouse `start` script, the root-level command form, artefact hygiene, splitting test tooling from runtime pins, and one assertion gap.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Completion — 71% Complete
    "Completed Work (29.5h)" : 29.5
    "Remaining Work (12h)" : 12
```

| Metric | Value |
|---|---|
| Total Hours | 41.5 |
| Completed Hours (Baseline: Human with agentic-assist) | 29.5 |
| Remaining Hours | 12.0 |
| Completion | 71% |

## 1.3 Key Accomplishments

- Sixteen unit tests drive all seven handlers in process
- All six error paths asserted on status and exact message
- Order total proven as `round(price * quantity, 2)`
- Mutating handlers asserted through the store each wrote
- 57 of 57 statements covered, under a 50% floor in the command's exit status
- All six warehouse routes and every guard exercised over HTTP
- The warehouse README publishes the command that serves
- One documentation line above the Express application

## 1.4 Critical Unresolved Issues

**10 of 33** audited items remain open: six path-to-production needs, three capabilities no automated test covers, and one accepted caveat. Both documentation items are complete.

| Issue | Impact | Owner | ETA |
|---|---|---|---|
| Path-to-production (6) — no pipeline runs either suite or the 50% floor | A red suite, a sub-floor coverage run or a failing Node test can merge; the floor only fires when a human runs the command | Service owner | 6 h, next iteration |
| Path-to-production (6) — the coverage pin requires Python 3.11+ and nothing declares it | An older interpreter fails at install with a pip resolution error instead of a clear requirement | Service owner | 1.5 h |
| Path-to-production (6) — `package.json` maps `start` to `src/server.js`, which never listens | An operator reaching for the conventional script gets exit 0 and no server, with no diagnostic | Service owner | 0.5 h |
| Path-to-production (6) — the README publishes only the service-directory form of the command | A reader at the checkout root sees `tests/unit` not found (exit 4) instead of a coverage run | Service owner | 0.5 h |
| Path-to-production (6) — `.coverage`, `coverage.xml`, `__pycache__/` and `.pytest_cache/` have no ignore rule | A careless `git add -A` commits generated files and machine-specific paths | Service owner | 1 h |
| Path-to-production (6) — test tooling shares the runtime manifest | Any image built from `requirements.txt` installs pytest, pytest-cov, coverage and httpx | Service owner | 2 h |
| Never covered (3) — no automated test exercises the warehouse service beyond `/health` | Inventory intake, shipment creation, the decrement, lookup, dispatch and all five guards rest on manual runs; a logic edit there would go unverified | QA owner | Decide before the next warehouse change |
| Never covered (3) — no test covers the Python 422 envelope, concurrent orders, negative price or stock, or route authentication | Those failure modes are unproven; a negative price is accepted today (201) and yields a negative total | QA owner | Pre-release |
| Never covered (3) — no live purchase journey across the two services, and no browser or storefront journey | Cross-service and client-side integration are unverified, and the repository ships no UI | Product owner | Not scheduled |
| Accepted caveat (1) — `create_product`'s returned key set and product-id uniqueness are unpinned | A constant id or an extra response key would pass every assertion | Service owner | 0.5 h |

## 1.5 Access Issues

No access issues identified. Neither service needs a credential, secret, database, broker, external endpoint or seeded data: both keep state in memory, listen on loopback for manual runs, and run offline.

## 1.6 Recommended Next Steps

1. [High] Run both suites and the 50% floor in a pipeline.
2. [High] Declare the Python 3.11 floor in a version file and the README.
3. [High] Repoint the warehouse `start` script at `src/index.js`.
4. [Medium] Publish the root-level command form and ignore the run artefacts.
5. [Low] Split test tooling from the runtime manifest and pin the two missing assertions.

# 2. Project Hours Breakdown

Hours are estimated bottom-up from the delivered artefacts and the verification each required, and are scoped to the work this project was defined against plus the path to production. Completed work is 29.5 hours; remaining work is 12.0 hours; the project total is 41.5 hours.

## 2.1 Completed Work Detail

| Component | Hours | Description |
|---|---|---|
| Order-creation unit tests (5 tests) | 8 | Money path with a rounding-sensitive case (10.005 x 1 = 10.01) beside the blueprint's 51.0 and 100.0 totals; three guards with their precedence proven (404 before 400 before 409); full-depletion boundary with stock at 0; rejected orders leave stock unchanged and the store empty (`services/customer-orders-api/tests/unit/test_main.py:19-62`) |
| Registration and login unit tests (5 tests) | 4.5 | Returned id equals the id held in the store, no password field in the response, duplicate email rejected with 409, login returns exactly `user_id` and `token-<id>`, and both 401 paths asserted separately from the shared raise site (`tests/unit/test_main.py:64-97`) |
| Order lookup, product creation, catalogue listing and health tests (6 tests) | 5 | Order record compared against a literal of exactly its four keys, unknown order 404, product persistence asserted against `model_dump()`, catalogue compared against both entries field for field in insertion order, empty store returns `[]`, health returns exactly `{"status": "ok"}` (`tests/unit/test_main.py:99-135`) |
| Coverage capability in the manifest | 2 | `pytest-cov==7.1.0` and `coverage==7.17.5` appended to the flat manifest after `httpx==0.28.1`, resolved and compatibility-checked against pytest 8.3.4 and starlette 0.41.3 (`requirements.txt:5-6`) |
| Suite command and refreshed gap list in the customer-orders README | 1.5 | The unit command with its coverage flags and the whole-suite command published in the "Existing tests" section; the four now-tested behaviours removed from the analysis-gap list and the two real gaps kept (`README.md:9-17`) |
| Coverage and suite verification of the Python service | 6 | The unit command with the 50% floor, the statement map to 57 of 57, the whole suite with the four pre-existing route tests, and a live-HTTP cross-check of every value the suite pins |
| Warehouse handler comment, corrected run instruction and their verification | 2.5 | One `/** ... */` summary line above the exported Express application (0.5 h); the one replaced run line in the warehouse README, from a command that exits without listening to the one that serves (0.5 h); and driving all six routes and every guard over HTTP plus the Node suite and syntax checks (1.5 h) |
| **Total** | **29.5** | |

## 2.2 Remaining Work Detail

| Category | Hours | Priority |
|---|---|---|
| CI enforcement of both suites and the 50% floor (path-to-production) | 6 | High |
| Interpreter floor declared and provisioning documented (path-to-production) | 1.5 | High |
| `start` script repointed at the entry point that listens (path-to-production) | 0.5 | High |
| Checkout-root form of the suite command published (closes divergence D2) | 0.5 | Medium |
| Run artefacts kept out of version control (path-to-production) | 1 | Medium |
| Test tooling separated from the runtime manifest (path-to-production) | 2 | Low |
| Supplementary assertion hardening — returned key set, product-id uniqueness (accepted caveat) | 0.5 | Low |
| **Total** | **12.0** | |

The three capabilities no automated test covers (Section 1.4) carry no estimate here: whether the warehouse routes and the Python HTTP envelope gain tests is a scope decision for the service owner rather than a defined piece of work, and no hour in either table covers anything outside the delivered scope.

## 2.3 Hours Reconciliation

**Completed 29.5 h + Remaining 12.0 h = Total 41.5 h**, and **29.5 / 41.5 = 71.1%**, reported as 71% throughout this document.

The same three figures are used everywhere they appear: Section 1.2's metrics table, Section 1.2's chart, the totals of Sections 2.1 and 2.2, the chart in Section 7, and the narrative in Section 8. Of the 12.0 remaining hours, 11.5 trace to the six path-to-production needs and 0.5 to the accepted assertion caveat.

# 3. Test Results

Run on the delivered tree with Python 3.13.18: `python -m pytest tests/unit --cov=app --cov-report=term-missing --cov-report=xml:coverage.xml --cov-fail-under=50` reported `16 passed`, `TOTAL 57 statements, 0 missed, 100%` and "Required test coverage of 50% reached. Total coverage: 100.00%" with exit status 0; `python -m pytest` then reported `20 passed` with one third-party `DeprecationWarning` from `starlette/testclient.py`. On Node v22.23.5, `CI=true npm test` in `services/warehouse-catalogue-api` reported `# tests 1 # pass 1 # fail 0` with exit status 0. Nothing is skipped or marked as an expected failure.

| Area / Category | Framework | Tests | Passed | Failed | Coverage | What This Proves |
|---|---|---|---|---|---|---|
| Order creation — money path, guard order, stock mutation | pytest 8.3.4 | 5 | 5 | 0 | whole unit run: 57/57 (100%) | The stored total is exactly `round(price * quantity, 2)`, an unknown product returns 404 before the quantity check can return 400, and stock is decremented, depleted to 0 or left untouched on rejection |
| Registration and login | pytest 8.3.4 | 5 | 5 | 0 | included in the 57/57 | An account is keyed on email with a generated id and its password never echoed; the token is `token-<id>`; duplicate email, wrong password and unknown email each fail with their exact status and message |
| Order lookup, product creation, catalogue listing, health | pytest 8.3.4 | 6 | 6 | 0 | included in the 57/57 | An order is served with exactly its four keys, an unknown id returns 404, a product persists exactly as submitted, the catalogue projects both entries in insertion order, and health returns its exact body |
| Customer-orders HTTP envelope | pytest 8.3.4 + fastapi TestClient | 4 | 4 | 0 | not measured (outside the unit command's collection) | Status codes and response serialisation produced through the real ASGI envelope still hold for health, registration, product creation and an unknown-product order |
| Warehouse health route | node --test on Node 22.23.5 | 1 | 1 | 0 | not measured (no coverage tooling configured) | A real HTTP listener on an ephemeral port answers `/health` with 200 and its exact body |
| **Total** | | **21** | **21** | **0** | | |

**Not Covered** — delivered capability that no test exercises, and what a human should test before release:

- **The warehouse service beyond `/health`.** Inventory intake, shipment creation, the in-place stock decrement, shipment lookup, dispatch, and every guard — duplicate sku 409, invalid payload 400, unknown sku 404, insufficient inventory 409, repeat dispatch 409, unknown shipment 404 — are exercised only by hand over HTTP. A logic change to `src/server.js` would pass the suite whatever it did.
- **Framework request validation (422) on the Python service.** Pydantic rejects a malformed body before a handler runs; no test asserts it. Observed during runtime validation (`POST /orders` with `quantity: "abc"` returns 422 with an `int_parsing` detail) but not pinned by any test.
- **Concurrency and oversell.** The Python stock check and decrement are not atomic, so two simultaneous orders for the last unit could both pass the `stock < quantity` check. No test runs concurrent requests, and no test runs either service with more than one worker.
- **Input validation of price, stock and email.** A product at price -5.0 is accepted with 201 and yields a negative order total; empty-string credentials and differently-cased duplicates are accepted; `EmailStr` is imported but no field applies it. On the warehouse side `reorderLevel` accepts any type and no upper bound or length limit applies to `quantity` or `name`. Nothing asserts or prevents any of this.
- **Authentication and authorisation.** No route on either service requires the token `POST /login` issues, and passwords are stored and compared verbatim. No test covers this, and asserting it today would describe behaviour neither service has.
- **A live purchase journey across the two services, and a browser or storefront journey.** No automated test covers either, and the repository contains no UI. Both are recorded in the customer-orders README as deliberate analysis gaps (`services/customer-orders-api/README.md:17`).
- Everything else delivered — all seven Python handlers, all six error paths, the money path, the stock mutation, the stored record shapes, the catalogue projection, the one-line handler summary and the documented warehouse run command — is covered by a test listed above or exercised end to end at runtime, and the 57-statement set carries no unexecuted line.

# 4. Runtime Validation & UI Verification

Both services were started on loopback and driven end to end over HTTP: the Python service with `python -m uvicorn app.main:app --host 127.0.0.1 --port 21400` on Python 3.13.18, and the warehouse service with the command its README now documents, `PORT=21405 node src/index.js` on Node v22.23.5.

- ✅ Python start-up and shutdown — uvicorn logged "Application startup complete", served every request below, and shut down cleanly with "Application shutdown complete".
- ✅ Health, registration and login — `GET /health` returned 200 `{"status":"ok"}`; `POST /users` returned 201 with a generated uuid and no password field, then 409 `{"detail":"email already registered"}` for the same body; `POST /login` returned 200 `{"user_id":"<uuid>","token":"token-<uuid>"}` and 401 `{"detail":"invalid credentials"}` for a wrong password.
- ✅ Catalogue and the order money path — `GET /products` returned `[]` on the fresh process; `POST /products` at price 10.005 with stock 1 returned 201; `POST /orders` for quantity 1 returned 201 with `total: 10.01`, the half-cent rounding the suite pins, across the real JSON boundary, and the product listing then showed stock 0.
- ✅ Order guards and lookup — an unknown product with quantity 0 returned 404 `{"detail":"product not found"}` (404 beats 400); quantity 0 on an existing product returned 400 `{"detail":"quantity must be positive"}`; quantity above stock returned 409 `{"detail":"insufficient stock"}`; `GET /orders/{id}` returned exactly its four keys and an unknown id returned 404 `{"detail":"order not found"}`.
- ✅ Warehouse start-up — the documented command logged `warehouse API listening on 21405`, honoured the port override, and defaults to 3000 when `PORT` is unset; `npm start`, by contrast, exits 0 in under a second with nothing listening.
- ✅ Warehouse inventory — `GET /inventory` returned `[]`; `POST /inventory` returned 201 with the item echoed and `reorderLevel` defaulted to 5; the same sku again returned 409 `{"error":"duplicate sku"}`; a negative quantity returned 400 `{"error":"invalid inventory payload"}`; the listing then returned the item in insertion order.
- ✅ Warehouse shipments — `POST /shipments` returned 201 with an `SHP-<n>` id and the quantity deducted in place (8 to 6); an unknown sku returned 404 `{"error":"sku not found"}`; a quantity beyond stock returned 409 `{"error":"insufficient inventory"}`; `GET /shipments/SHP-1` returned the stored record; dispatch returned 200 with `status: "dispatched"` and the carrier, a repeat returned 409 `{"error":"shipment cannot be dispatched"}`, and an unknown id returned 404 `{"error":"shipment not found"}`.
- ⚠ Python framework validation — a non-numeric quantity returned 422 with pydantic's `int_parsing` detail; observed in this session, asserted by no test.
- ⚠ Warehouse framework surfaces — a malformed or oversized body returns the framework's HTML error page with a stack trace, no response carries security headers, no route is authenticated, and `npm start` serves nothing. All are pre-existing characteristics this release was not permitted to change.
- ⚠ External integrations — none exist in either service: the Python module imports only fastapi, pydantic and uuid, and the warehouse service imports only express; neither opens a socket to another system, a file or a clock.

**Never exercised at runtime:** any browser or storefront journey (the repository ships no UI), concurrent submission or more than one worker process against either service, any run against a persistent datastore, and the warehouse service running as more than one replica. Python state is the three module-level dictionaries in `app/main.py:6` and warehouse state is the two `Map`s in `src/server.js:6-7`; nothing survives the process that holds it.

# 5. Compliance & Quality Review

The matrix shows where each deliverable stands now, against the quality and compliance benchmarks this work was held to.

## 5.1 Compliance Matrix

| Deliverable | Benchmark | Status | Progress |
|---|---|---|---|
| `tests/unit/test_main.py` — 16 unit tests over 7 handlers | Blueprint fidelity: 5 order, 2 register, 3 login, 2 lookup, 1 product, 2 catalogue, 1 health | ✅ Pass | 100% |
| Unit level by construction | Handlers called in process; no `TestClient`, ASGI transport, socket or subprocess in the unit file | ✅ Pass | 100% |
| Error-path coverage | All six `HTTPException` raise sites asserted on status and exact `detail` (`app/main.py:28,37,54,56,58,72`) | ✅ Pass | 100% |
| Assertion strength and isolation | Value or status plus message; every mutating handler asserted through the store it wrote; `setup_function` clears all three stores; no fixtures, mocks or conftest | ✅ Pass | 100% |
| Line-coverage bar | 50% floor carried by `--cov-fail-under=50`; measured 57 of 57 statements, 100% | ✅ Pass | 100% |
| Coverage capability declared | `pytest-cov==7.1.0` and `coverage==7.17.5` exact-pinned in the manifest that already holds pytest (`requirements.txt:5-6`) | ✅ Pass | 100% |
| Suite command published | Unit and whole-suite commands in the customer-orders README verbatim; the checkout-root form is unpublished | ⚠ Partial | 90% |
| Production integrity | `app/main.py` and `app/__init__.py` byte-identical to their baseline; the four pre-existing route tests unmodified and passing | ✅ Pass | 100% |
| Warehouse handler documentation | One `/** ... */` summary on a single line directly above the exported Express application, describing what it does, with no tags, no example and every other byte of the file unchanged (`src/server.js:2`) | ✅ Pass | 100% |
| Warehouse run instruction | The documented command starts the service and served every route; the README stays at 13 lines with no section added; no environment configuration or hardening introduced (`README.md:6-7`) | ✅ Pass | 100% |
| Scope discipline | One added line and one replaced line across the whole release; no other file, test, lockfile, dependency, handler, CI file or configuration added on the warehouse side, and the Python side's four mapped files unchanged | ✅ Pass | 100% |
| Defect discipline and repository hygiene | No `xfail`, `skip` or marker in either suite; no run artefact in any commit; three trees clean at the end of every check | ✅ Pass | 100% |

## 5.2 AAP & Rule Divergences and Gaps

Six divergences were established. Three were directed by the human's request and are recorded as **Sanctioned**: the request to document the request handler and correct the run instructions outranks the plan's earlier scope statements, so those changes are correct as delivered rather than defects. The other three are carried from the earlier test-suite delivery. No user rules were supplied for this project, so no rule departure exists.

| # | What the AAP/Rule Required | What Was Delivered Instead | Why It Diverged | Impact | Remediation |
|---|---|---|---|---|---|
| S1 (Sanctioned) | The plan excluded `services/warehouse-catalogue-api/**` from the work entirely | One `/** ... */` summary line added above the exported Express application (`services/warehouse-catalogue-api/src/server.js:2`) | The human's request named `server.js` as the file to comment, and that is the only `server.js` in the repository | None on execution: the line is a comment, and removing it reproduces the previous file byte for byte | None required. Documenting the six route functions was not requested |
| S2 (Sanctioned) | The plan fixed a four-file deliverable set for the Python service and mapped no production file | The delivered change set is the warehouse `src/server.js` and its `README.md`; none of the four mapped Python files changed | The human's request limited this work to those two files | The plan's file mapping no longer describes this release's change set; this document records the delivered set instead | None required. The four Python files remain as delivered and unmodified |
| S3 (Sanctioned) | The plan recorded the customer-orders README as the README work of the project | The warehouse README's run line was edited; the customer-orders README is byte-identical to its delivered content | The human's request named the README beside `server.js`, and the two named files form one change to one service | None: each README documents its own service accurately | None required |
| D1 | The `create_order` happy-path blueprint fixes one scenario: stock 3, price 25.5, quantity 2, total 51.0 | The same test also places a second order — price 10.005, quantity 1, total 10.01 (`services/customer-orders-api/tests/unit/test_main.py:27-29`) | The rounding requirement and the blueprint's values pull against each other: 25.5 x 2 and 25.0 x 4 are exact at two decimals, so a removed or loosened `round()` would leave every assertion green; folding the case into the existing function holds the suite at 16 tests | None on production behaviour, coverage (still 57/57) or the blueprint's own values; the function carries two scenarios instead of one | None required. Literal case-per-function fidelity needs a 17th test, which changes the stated 16 unit + 4 integration profile |
| D2 | The request asked for one command that runs the whole unit suite from the repository root and writes a line-coverage report | `services/customer-orders-api/README.md:11` publishes only the service-directory form; run from the checkout root it exits 4 | The checkout root is a metadata-only parent with the code in a submodule, and the README was settled in the service-directory form | A reader at the root gets `file or directory not found: tests/unit` instead of a coverage run, and must infer the directory | Publish the prefixed form beside the existing command (0.5 h, Section 2.2) |
| D3 | No requirement governs import ordering; the repository's only other test file uses its own ordering | `import pytest` precedes `from fastapi import HTTPException` (`tests/unit/test_main.py:1-2`), which a default isort profile would reorder | The Python service ships no linter and no lint configuration, and its existing test file orders imports the same way | Cosmetic: nothing in the repository enforces ordering and no tool reports it | None unless the project adopts a linter, at which point both test files should be ordered together |

**S1 — the comment lives in the service the plan excluded.** The plan written for the earlier test-suite work states that `services/warehouse-catalogue-api` is "not named by the request, so nothing in it is touched", and that exclusion was correct for that work. The human's request then named `server.js` directly, and the repository holds exactly one: `services/warehouse-catalogue-api/src/server.js`. The delivered line sits immediately above `const app = express();`, the one object in the file that handles every inbound request, and reads "Express application that handles the warehouse inventory and shipment HTTP requests". Removing it restores the previous file byte for byte, so nothing about the service's behaviour, its dependencies or its tests depends on this change.

**S2 — the deliverable set is two files, not four.** The plan mapped a new unit file, two manifest lines, a README update and one read-only reference file, and recorded that no production file would appear in its table. This release instead edits the warehouse `src/server.js` and `README.md` and leaves all four mapped files exactly as they were; the diff is one added line and one replaced line. The reader should treat the delivered set as authoritative for what changed and the plan's mapping as the record of the test-suite work it still describes, which remains in place and passing.

**S3 — the README that changed is the warehouse one.** The plan recorded two edits to `services/customer-orders-api/README.md`, and both are present and unchanged. This release corrected a different README: line 7 of `services/warehouse-catalogue-api/README.md` published `npm start`, which maps to `node src/server.js` — a module that only assigns `module.exports = app` and never calls `listen` — so the documented command exited 0 without serving. It now publishes `node src/index.js`, which binds the port, and the file keeps its 13 lines and its three existing sections.

**D2 — the suite runs from the service directory only.** The command in the customer-orders README is exactly the one specified, and it works as published from `services/customer-orders-api`: 16 tests pass, the coverage output shows 57 of 57 statements, and the 50% floor is reached. From the checkout root the same string collects nothing and exits 4, because `python -m pytest` resolves the `app` package only when the service directory is current and the service has no `conftest.py`. The gap is documentation rather than function: one prefixed line — `cd services/customer-orders-api && python -m pytest tests/unit --cov=app --cov-report=term-missing --cov-report=xml:coverage.xml --cov-fail-under=50` — costs half an hour and removes the one way a newcomer can misread the README.

# 6. Risk Assessment

| Risk | Category | Severity | Probability | Mitigation | Status |
|---|---|---|---|---|---|
| Passwords are stored and compared verbatim, and no route requires the token `POST /login` issues, so anyone who reaches the customer-orders service can read and modify every order | Security | High | High | Hash passwords with a per-user salt, enforce the bearer token on catalogue and order routes, and keep the service on loopback until then | Open — production code intentionally unchanged here |
| No warehouse route is authenticated, no response carries security headers, `X-Powered-By` is disclosed, and a malformed or oversized body returns the framework's HTML error page with a stack trace naming absolute host paths | Security | High | High | Put the service behind an authenticating gateway with an error handler and a production `NODE_ENV`, and never expose it as it stands | Open — pre-existing; adding hardening was outside this release |
| Nothing enforces either suite: there is no pipeline, hook or gate, so a regression can merge with the Python suite red, its coverage below the floor, or the single Node test failing — and `npm start` exits 0 without serving while the documented command is the only one that works | Operational | High | Medium | Run both suites and the coverage floor in CI on every change, and repoint the `start` script | Open — 6.5 h (Section 2.2) |
| Customer-orders state lives in three module-level dictionaries: a restart, a crash or a second worker discards every user, product and order, and the non-atomic stock check-then-decrement lets concurrent orders oversell the last unit | Technical | High | Low at single-worker use | Move the stores behind a persistent, lock-protected store and add a concurrency test once scope allows | Open — recorded, untested |
| Warehouse state lives in two in-process `Map`s: a restart or a second replica loses or diverges inventory and shipment state, and any logic edit to `src/server.js` would pass the only test whatever it did | Technical | Medium | Medium | Persist the stores behind a shared backend, and add tests for intake, decrement, lookup and dispatch before the next logic change | Open — decision needed on whether the service is maintained |
| No input validation: `EmailStr` is imported but unused and `email-validator` undeclared, so a future field adopting it fails at import; a negative price is accepted and yields a negative order total; `reorderLevel` accepts any type and `quantity` and `name` have no bounds | Technical | Medium | Medium | Declare `email-validator`, add field constraints on both services, and cover each rule with a unit case | Open |
| The coverage pin raises the manifest's effective interpreter floor to Python 3.11 while the repository declares no Python version, so an older interpreter fails at install with a pip resolution error instead of a clear requirement | Operational | Medium | Medium | Declare the floor — a `.python-version` of 3.11 or later plus a README statement — and document the install command | Open — 1.5 h (Section 2.2) |
| The flat manifest installs test tooling — pytest, pytest-cov, coverage, httpx — into any image built from it, and the warehouse service carries no lockfile, so a fresh clone's `npm test` fails until `npm install` runs and its transitives can resolve differently between installs | Integration | Medium | High | Split a dev/test requirements file, install runtime pins only in production images, and accept or pin the Node transitives | Open — 2 h (Section 2.2) |

# 7. Visual Project Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Hours Breakdown
    "Completed Work (29.5h)" : 29.5
    "Remaining Work (12h)" : 12
```

| Status | Hours | Share |
|---|---|---|
| Completed Work | 29.5 | 71% |
| Remaining Work | 12.0 | 29% |
| **Total** | **41.5** | 100% |

Remaining hours by priority, matching Section 2.2:

| Priority | Hours | Items |
|---|---|---|
| High | 8.0 | CI enforcement of both suites and their floor (6 h); the interpreter floor (1.5 h); the `start` script repointed at the entry point that listens (0.5 h) |
| Medium | 1.5 | Checkout-root command in the README (0.5 h); artefact ignore rules (1 h) |
| Low | 2.5 | Test tooling split from the runtime manifest (2 h); assertion hardening (0.5 h) |
| **Total** | **12.0** | |

Hours delivered by capability, matching Section 2.1:

| Capability | Hours |
|---|---|
| Customer-orders unit suite — order creation, registration and login, read paths | 17.5 |
| Coverage capability, documented commands and Python verification | 9.5 |
| Warehouse handler comment, corrected run instruction and their verification | 2.5 |
| **Total** | **29.5** |

# 8. Summary & Recommendations

The `customer-orders-api` service now has a unit suite where it had none: sixteen tests call every one of its seven handlers in process, exercise all six `HTTPException` raise sites on status and exact message, and assert the state each mutating handler leaves behind. The money path is proven rather than assumed — the stored total is `round(price * quantity, 2)`, demonstrated by a half-cent order that a removed, loosened or integer-truncated rounding could not survive; the guard order returns 404 for an unknown product before it can return 400 for a bad quantity; stock is decremented, depleted to zero and left untouched on rejection. One command carries the 50% floor in its own exit status and reports 57 of 57 statements covered. The `warehouse-catalogue-api` service gained the two documentation facts an operator needs: a single summary line above the application object that receives every request, and a run instruction that names the entry point which actually binds a port. Every other byte of both services is unchanged.

This project is **71% complete**: 29.5 hours delivered of 41.5 total, with 12.0 hours remaining. No AAP requirement is outstanding — twenty of the twenty-one are fully met and the twenty-first lacks only the checkout-root form of the command, which is costed once under the path to production. The remaining hours, in dependency order: enforce both suites and the coverage floor in a pipeline (6 h), declare the Python 3.11 floor the coverage pin introduces and document the install (1.5 h), repoint the warehouse `start` script at the entry point that listens (0.5 h), publish the checkout-root form of the command and ignore the run artefacts it writes (1.5 h), split test tooling out of the runtime manifest (2 h), and close the remaining assertion gap (0.5 h).

| Success metric | Target | Delivered |
|---|---|---|
| Unit tests over the seven Python handlers | 16 | 16 passing |
| Error paths asserted on status and message | 6 of 6 | 6 of 6 |
| Line coverage of `app/main.py` | at least 50% (29 of 57) | 100% (57 of 57) |
| Pre-existing Python route tests preserved | 4 passing | 4 passing |
| Warehouse routes serving under the documented command | 6 of 6 | 6 of 6 |
| Python production files changed | 0 | 0 |
| Files changed across the release | 5 | 5 (3 Python-service, 2 warehouse) |

**Production readiness: ready as tested codebases, not yet ready as services to expose.** The Python suite, its coverage gate and its documentation are complete and repeatable, and the warehouse service is now documented accurately enough to start and exercise. Four things must be settled before either service faces a network: passwords are stored and compared in plaintext and no route requires the token login issues; negative prices and unvalidated quantities are accepted; the state that every handler mutates is process-local, so a restart or a second worker loses it; and the warehouse service carries no authentication, no security headers and a framework error page that leaks stack traces. Those are pre-existing characteristics this release was not permitted to change.

The first step that changes the trajectory is the pipeline. Until the documented commands run on every change, the regression net built here fires only when someone remembers to pull it, and the single warehouse test protects nothing that a logic edit would touch. Pair that with a decision on the warehouse service: either it gains tests for its five journeys and its guards, or it is explicitly retired as a fixture — in which case the only work it needs is the `start` script and the ignore rules.

# 9. Development Guide

Every command below was run against this repository and is copy-pasteable. The two services are independent: `services/customer-orders-api` is Python and needs its own interpreter; `services/warehouse-catalogue-api` is Node and needs only its manifest.

**System prerequisites**

| Requirement | Version verified | Notes |
|---|---|---|
| Python | 3.13.18 (3.11 or later required) | `coverage==7.17.5` declares `Requires-Python >=3.11`; nothing older can install the Python manifest |
| pip | 25.x | Comes with the interpreter; used only to install the manifest |
| Node.js and npm | 22.23.5 / 11.x | Runs the warehouse service and its `node --test` suite |
| Git | any recent | Needed to clone; neither service needs anything else |
| Database, cache, broker, Docker | not required | The Python service holds all state in three in-process dictionaries and the warehouse service in two in-process Maps |
| Environment variables or secrets | none | `PORT` is passed on the command line only, and defaults to 3000 |

**Python service — environment setup**

Create the virtual environment **outside** the checkout. An environment placed inside `services/customer-orders-api` is collected as tests by the whole-suite command and inflates the test count.

```bash
python3 -m venv ~/.venvs/customer-orders
~/.venvs/customer-orders/bin/python -m pip install --upgrade pip
~/.venvs/customer-orders/bin/python -m pip install -r services/customer-orders-api/requirements.txt
~/.venvs/customer-orders/bin/python -m pip check
```

Expected: six pins install in one pass — fastapi 0.115.6, uvicorn 0.34.0, pytest 8.3.4, httpx 0.28.1, pytest-cov 7.1.0, coverage 7.17.5 — and `pip check` prints `No broken requirements found.` Activating the environment and calling `python` directly is equivalent; the explicit interpreter path is shown so that a shell with several interpreters cannot pick the wrong one.

Do not run this suite against a global interpreter: a global environment carrying pytest 9.x and starlette 1.x cannot satisfy fastapi 0.115.6, which requires `starlette >=0.40, <0.42`.

**Python service — syntax check and suites**

```bash
cd services/customer-orders-api
~/.venvs/customer-orders/bin/python -m compileall -q app tests
```

Exit status 0 means both packages compile. There is no build step, no lock file and no lint or type-check configuration.

```bash
cd services/customer-orders-api
~/.venvs/customer-orders/bin/python -m pytest tests/unit --cov=app --cov-report=term-missing --cov-report=xml:coverage.xml --cov-fail-under=50
```

Expected output (observed):

```text
................                                                         [100%]
Name              Stmts   Miss  Cover   Missing
app/__init__.py       0      0   100%
app/main.py          57      0   100%
TOTAL                57      0   100%
Required test coverage of 50% reached. Total coverage: 100.00%
16 passed
```

`--cov=app` restricts measurement to production code, `--cov-report=term-missing` prints uncovered line numbers, and `--cov-fail-under=50` makes a sub-50% run exit non-zero. `coverage.xml` is written into the service directory and is a run artefact: do not commit it.

The same command from the checkout root, prefixed:

```bash
cd services/customer-orders-api && ~/.venvs/customer-orders/bin/python -m pytest tests/unit --cov=app --cov-report=term-missing --cov-report=xml:coverage.xml --cov-fail-under=50
```

The whole suite, and a single test:

```bash
cd services/customer-orders-api && ~/.venvs/customer-orders/bin/python -m pytest
cd services/customer-orders-api && ~/.venvs/customer-orders/bin/python -m pytest tests/unit/test_main.py::test_health_returns_ok -q
```

Expected: `20 passed` — 16 unit tests plus the 4 pre-existing route tests — with one third-party `DeprecationWarning` from `starlette/testclient.py` about `anyio.abc.BlockingPortal`, and `1 passed` for the single test. The warning comes from an installed dependency, not from this project, and nothing escalates warnings to errors.

**Python service — start it and exercise it**

```bash
cd services/customer-orders-api
~/.venvs/customer-orders/bin/python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Wait for `Application startup complete`, then in another shell:

```bash
curl -s http://127.0.0.1:8000/health
# {"status":"ok"}

curl -s -X POST http://127.0.0.1:8000/users -H 'content-type: application/json' \
  -d '{"email":"a@example.com","password":"pw"}'
# {"id":"<uuid>","email":"a@example.com"}         (201, no password field)

curl -s -X POST http://127.0.0.1:8000/login -H 'content-type: application/json' \
  -d '{"email":"a@example.com","password":"pw"}'
# {"user_id":"<uuid>","token":"token-<uuid>"}

curl -s -X POST http://127.0.0.1:8000/products -H 'content-type: application/json' \
  -d '{"name":"Keyboard","price":10.005,"stock":1}'
curl -s http://127.0.0.1:8000/products
curl -s -X POST http://127.0.0.1:8000/orders -H 'content-type: application/json' \
  -d '{"product_id":"<product-id>","quantity":1}'
# {"id":"<uuid>","product_id":"<product-id>","quantity":1,"total":10.01}

curl -s -X POST http://127.0.0.1:8000/orders -H 'content-type: application/json' \
  -d '{"product_id":"missing","quantity":0}'
# {"detail":"product not found"}                   (404, before the 400 for quantity)
```

Expected statuses: 200 health and login, 201 registration, product and order, 400 for a non-positive quantity, 401 for either login failure, 404 for an unknown product or order, 409 for a duplicate email or insufficient stock, 422 for a body the models reject. Stop the server with Ctrl-C; state is discarded with the process.

**Warehouse service — install, test, start**

```bash
cd services/warehouse-catalogue-api
CI=true npm install --no-package-lock --no-audit --no-fund
node --check src/server.js && node --check src/index.js && node --check test/routes.test.js
CI=true npm test
```

Expected: the install reports the manifest's single dependency, express 4.21.2, and writes **no** `package-lock.json` (`--no-package-lock` guarantees it); both `node --check` calls exit 0; `npm test` prints `ok 1 - health route responds` with `# pass 1 # fail 0`.

```bash
cd services/warehouse-catalogue-api
node src/index.js                      # listens on 3000
PORT=3000 node src/index.js            # the same thing, stated explicitly
```

Wait for `warehouse API listening on 3000`, then in another shell:

```bash
curl -s http://127.0.0.1:3000/health
# {"status":"ok"}

curl -s -X POST http://127.0.0.1:3000/inventory -H 'content-type: application/json' \
  -d '{"sku":"KB-1","name":"Keyboard","quantity":8}'
# {"sku":"KB-1","name":"Keyboard","quantity":8,"reorderLevel":5}      (201)

curl -s http://127.0.0.1:3000/inventory
# [{"sku":"KB-1","name":"Keyboard","quantity":8,"reorderLevel":5}]

curl -s -X POST http://127.0.0.1:3000/shipments -H 'content-type: application/json' \
  -d '{"sku":"KB-1","quantity":2,"destination":"Berlin"}'
# {"id":"SHP-1","sku":"KB-1","quantity":2,"destination":"Berlin","status":"created"}   (201)

curl -s http://127.0.0.1:3000/inventory
# quantity is now 6: the shipment decremented it in place

curl -s -X POST http://127.0.0.1:3000/shipments/SHP-1/dispatch -H 'content-type: application/json' \
  -d '{"carrier":"DHL"}'
# {"id":"SHP-1",...,"status":"dispatched","carrier":"DHL"}             (200)
```

Use `npm start` for nothing: it maps to `node src/server.js`, a module that only exports the application object, so it exits 0 in under a second and nothing listens. The command above is the one the service README publishes.

**Troubleshooting**

| Symptom | Cause | Resolution |
|---|---|---|
| `file or directory not found: tests/unit`, or `no tests ran` with exit 4 | Command run from the checkout root | `cd services/customer-orders-api` first |
| `ModuleNotFoundError: No module named 'app'` with bare `pytest` | The console script does not put the current directory on `sys.path` | Use `python -m pytest` |
| `unrecognized arguments: --cov=app` | The active interpreter lacks pytest-cov | Install the manifest into that environment |
| `ModuleNotFoundError: No module named 'fastapi'` | A global interpreter was used instead of the provisioned environment | Invoke `~/.venvs/customer-orders/bin/python -m pytest` explicitly |
| Test count higher than 20 | A virtual environment was created inside the service directory and is being collected | Recreate it outside the checkout |
| `ImportError: email-validator is not installed` | A model field was given `EmailStr`, which no field uses today | Add `email-validator` to the manifest at the same time as the field |
| `DeprecationWarning: The anyio.abc.BlockingPortal alias is deprecated` | Emitted by `starlette/testclient.py`, used by the four route tests | Expected; do not add `-W error`, which would turn it into a failure |
| `.coverage`, `coverage.xml`, `__pycache__/` appear as untracked | The documented command writes them into the service directory | Delete after a run, or add ignore rules (Section 2.2); never commit them |
| A Python run below 50% exits non-zero | `--cov-fail-under=50` is the floor | Add tests until the TOTAL row clears it; do not lower the flag |
| `npm test` fails with a module-resolution error on `express` | Dependencies were never installed in that checkout | `CI=true npm install --no-package-lock --no-audit --no-fund` |
| `npm start` exits instantly and nothing listens | `package.json` maps `start` to the non-listening `src/server.js` | Run `node src/index.js` instead (Section 2.2 repoints the script) |
| A `package-lock.json` appears in the warehouse service | npm was run without `--no-package-lock` | Delete it; the repository tracks no lockfile |

# 10. Appendices

Reference material for building on, running and troubleshooting this project. Every path is relative to the repository root.

## A. Command Reference

| Purpose | Command | Notes |
|---|---|---|
| Provision the Python environment | `python3 -m venv ~/.venvs/customer-orders` | Outside the checkout, always |
| Install Python dependencies | `~/.venvs/customer-orders/bin/python -m pip install -r services/customer-orders-api/requirements.txt` | Six exact pins |
| Verify the environment | `~/.venvs/customer-orders/bin/python -m pip check` | Expect `No broken requirements found.` |
| Python syntax check | `cd services/customer-orders-api && ~/.venvs/customer-orders/bin/python -m compileall -q app tests` | Exit 0 |
| Unit suite with coverage | `cd services/customer-orders-api && ~/.venvs/customer-orders/bin/python -m pytest tests/unit --cov=app --cov-report=term-missing --cov-report=xml:coverage.xml --cov-fail-under=50` | 16 passed, TOTAL 57/57, floor reached |
| Whole Python suite | `cd services/customer-orders-api && ~/.venvs/customer-orders/bin/python -m pytest` | 20 passed |
| Python route tests only | `cd services/customer-orders-api && ~/.venvs/customer-orders/bin/python -m pytest tests/test_routes.py -q` | 4 passed |
| One Python test | `cd services/customer-orders-api && ~/.venvs/customer-orders/bin/python -m pytest tests/unit/test_main.py::test_health_returns_ok -q` | 1 passed |
| Start the Python service | `cd services/customer-orders-api && ~/.venvs/customer-orders/bin/python -m uvicorn app.main:app --host 127.0.0.1 --port 8000` | Wait for `Application startup complete` |
| Install warehouse dependencies | `cd services/warehouse-catalogue-api && CI=true npm install --no-package-lock --no-audit --no-fund` | express 4.21.2, no lockfile written |
| Warehouse syntax check | `cd services/warehouse-catalogue-api && node --check src/server.js && node --check src/index.js && node --check test/routes.test.js` | Exit 0 |
| Warehouse test suite | `cd services/warehouse-catalogue-api && CI=true npm test` | 1 passed (health route) |
| Start the warehouse service | `cd services/warehouse-catalogue-api && node src/index.js` | Listens on 3000; `PORT=<n>` overrides |
| Health probes | `curl -s http://127.0.0.1:8000/health` and `curl -s http://127.0.0.1:3000/health` | `{"status":"ok"}` from both |
| Changed files on the Python side | `git -C services/customer-orders-api diff --stat 04259f8..HEAD` | `README.md`, `requirements.txt`, `tests/unit/test_main.py` |
| Changed files on the warehouse side | `git -C services/warehouse-catalogue-api diff --stat f9f72d1..HEAD` | `README.md`, `src/server.js` |

## B. Port Reference

| Service | Port | Binding | Notes |
|---|---|---|---|
| `customer-orders-api` (uvicorn) | 8000 | 127.0.0.1 | The port its README documents; any free port works — the live validation for this project used 21400 |
| `warehouse-catalogue-api` (Node) | 3000, or `PORT` | 127.0.0.1 | The default the service README states; the live validation used 21405 via `PORT` |
| Python tests | none | — | The 16 unit tests call handlers in process and the 4 route tests use an in-process TestClient; no socket is opened |
| Warehouse tests | ephemeral | 127.0.0.1 | The single test binds port 0 and closes its server in a `finally` block |

## C. Key File Locations

| Path | Role |
|---|---|
| `services/customer-orders-api/app/main.py` | The Python service's entire production surface: FastAPI app, three request models, three stores, seven route handlers (73 lines). Read-only for this project |
| `services/customer-orders-api/app/__init__.py` | Empty package marker so `app` imports |
| `services/customer-orders-api/tests/unit/test_main.py` | The unit suite: 16 tests, the `setup_function` store reset and two seeding helpers (135 lines) |
| `services/customer-orders-api/tests/test_routes.py` | The four pre-existing route tests; the convention reference the unit suite follows |
| `services/customer-orders-api/requirements.txt` | Six exact pins, including the two coverage pins on lines 5-6 |
| `services/customer-orders-api/README.md` | Run instructions, the unit and whole-suite commands, and the analysis-gap list |
| `services/warehouse-catalogue-api/src/server.js` | The Express application object (documented on line 2), two Maps and six routes (54 lines); exports the app and never listens |
| `services/warehouse-catalogue-api/src/index.js` | The entry point: the only `app.listen` call, port from `PORT` with default 3000 (3 lines) |
| `services/warehouse-catalogue-api/test/routes.test.js` | The single health-route test on an ephemeral port (17 lines) |
| `services/warehouse-catalogue-api/README.md` | Install and run instructions, the test command and the deliberate analysis gaps (13 lines) |
| `services/warehouse-catalogue-api/package.json` | Express 4.21.2 as the only dependency, empty `devDependencies`, `start` and `test` scripts |
| `.gitmodules`, `README.md` (root) | Submodule declarations and the note that the parent holds no application source |

## D. Technology Versions

| Component | Version | Source | Note |
|---|---|---|---|
| Python | 3.13.18 | Host interpreter | 3.11 or later required by the coverage pin; the repository declares no version of its own |
| fastapi | 0.115.6 | `requirements.txt` | Requires starlette `>=0.40, <0.42` |
| starlette | 0.41.3 | Transitive beneath fastapi | Resolved by the manifest; not pinned directly |
| pydantic | 2.14.4 | Transitive beneath fastapi | Supplies the three request models |
| uvicorn | 0.34.0 | `requirements.txt` | Runtime server only; no test uses it |
| pytest | 8.3.4 | `requirements.txt` | Test framework and runner |
| httpx | 0.28.1 | `requirements.txt` | Used by the pre-existing route tests' TestClient |
| pytest-cov | 7.1.0 | `requirements.txt` | Produces the line-coverage report; no upper pytest bound |
| coverage | 7.17.5 | `requirements.txt` | Measurement engine; requires Python 3.11 or later |
| Node.js | 22.23.5 | Host interpreter | Runs the warehouse service and `node --test`; 20 or later is sufficient |
| express | 4.21.2 | `services/warehouse-catalogue-api/package.json` | The warehouse service's only dependency, exact-pinned |

## E. Environment Variable Reference

| Variable | Required by | Default | Purpose |
|---|---|---|---|
| `PORT` | `warehouse-catalogue-api` | 3000 | The port the service binds; the only runtime setting in either service, read in `src/index.js:2` |
| — | `customer-orders-api` service and its tests | — | None required: `app/main.py` imports no `os` module and reads no environment variable, and the suite needs none |
| `PYTHONPYCACHEPREFIX` | Optional Python hygiene | unset | Keeps `__pycache__/` out of the tracked tree during a run |

## F. Developer Tools Guide

| Tool / flag | What it does here | When to use it |
|---|---|---|
| `python -m pytest tests/unit` | Runs the 16 Python unit tests only | After any change to a handler or a test |
| `python -m pytest` | Runs unit and route tests in one process; both files reset the stores themselves | Before committing |
| `--cov=app` | Restricts measurement to production code, keeping framework and test packages out of the percentages | Whenever coverage is read; without it the TOTAL covers test code as well |
| `--cov-report=term-missing` | Prints uncovered line numbers beside the table | Locating the statement no test reaches |
| `--cov-report=xml:coverage.xml` | Writes a machine-readable report beside the source | Consumed by coverage tooling; never commit it |
| `--cov-fail-under=50` | Turns the 50% bar into the command's exit status | In any gate, and locally before a push |
| `-k "<expression>"`, `tests/unit/test_main.py::<test>` | Narrows collection to matching tests or one test | Working on a single behaviour |
| `-q`, `-vv --tb=long`, `-x` | Quiet output, verbose failures, stop at first failure | Fast loops; debugging a red run |
| `python -m compileall -q app tests` | Python syntax check without executing anything | First check after an edit; there is no build step |
| `pip check` | Confirms the installed set has no broken requirements | After provisioning, and when a version error appears |
| `uvicorn app.main:app --port <n>` | Serves the Python app for manual checks | Runtime validation of a change |
| `node --check <file>` | JavaScript syntax check without executing anything | First check after editing the warehouse service |
| `node --test` (via `CI=true npm test`) | Runs the warehouse suite | After any change under `services/warehouse-catalogue-api` |
| `node src/index.js` | Starts the warehouse service; `PORT` selects the port | Runtime validation of a change |
| `npm ls --depth=0` | Confirms the single express dependency and its exact version | After installing, and when a resolution error appears |

## G. Glossary

| Term | Meaning in this project |
|---|---|
| Handler | One of the seven Python functions in `app/main.py` that a route calls: `health`, `register`, `login`, `create_product`, `list_products`, `create_order`, `get_order` |
| Unit test | A test that imports a handler and calls it directly in process, with no HTTP layer, socket or subprocess in between |
| Integration (route) test | A test that drives the Python app through `TestClient`, exercising the framework's request validation, routing and response serialisation |
| Store | One of the three module-level dictionaries in `app/main.py:6` — `users`, `products`, `orders` — that hold the Python service's state for the life of the process |
| Seeding helper | A small function inside the unit test file (`_register_user`, `_create_product`) that creates data through the public handler and returns its result |
| Guard precedence | The order in which `create_order` applies its checks: product existence (404), then quantity (400), then stock (409) |
| Line coverage | The share of executable statements a test run executed, read from the coverage report's `TOTAL` row; here 57 statements in `app/main.py` and none in `app/__init__.py` |
| Coverage floor | The minimum coverage at which the command exits successfully — `--cov-fail-under=50`, so the bar is the exit status rather than a number a reader must inspect |
| Collection scope | Which tests a run picks up; the unit command scopes to `tests/unit` so the figure describes the unit suite alone |
| HTTP envelope | Everything the framework does around a handler: request parsing, `422` validation responses, routing, status codes and JSON serialisation |
| `TestClient` | FastAPI's in-process HTTP client, used only by `tests/test_routes.py` |
| Express application object | The `app` created by `app.listen`-less `express()` in `services/warehouse-catalogue-api/src/server.js:3`, exported for the entry point to listen on; it receives every inbound request and carries the file's single documentation line |
| `node --test` | Node's built-in test runner, invoked by the warehouse service's `test` script |
| Run artefact | A file a run writes rather than a deliverable: `.coverage`, `coverage.xml`, `__pycache__/`, `.pytest_cache/`, `node_modules/`, `package-lock.json` |
| `xfail` / `skip` | Test markers that record an expected failure or skip a test; neither appears in either suite, because nothing exposes a production defect and nothing is skipped |
