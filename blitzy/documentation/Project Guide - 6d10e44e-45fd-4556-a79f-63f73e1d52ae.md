# 1. Executive Summary

## 1.1 Project Overview

The warehouse catalogue API is the Express service behind inventory intake, shipment creation, shipment lookup and dispatch. This delivery closes one input-validation gap (CWE-20). `POST /inventory` accepted any truthy `sku` and `name`, never inspected `reorderLevel`, and stored whatever it received in a `Map` that `GET /inventory` re-serves to every caller. The guard before the store now admits only a bounded non-empty string for `sku` and `name` and a non-negative integer for `quantity` and `reorderLevel`. Warehouse clients and catalogue readers are the users affected, and no ill-typed record can now enter the store.

## 1.2 Completion Status

All 26 scoped requirements are delivered (21.5 h); the remaining 15.0 h are production-readiness work the change surface excluded — dependency advisories, runtime and dependency pinning, deployment configuration, CI, two parser-boundary assertions and documentation alignment. Completion = 21.5 h / (21.5 h + 15.0 h) = 58.9 %.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Completion — 58.9% Complete
    "Completed Work (21.5h)" : 21.5
    "Remaining Work (15.0h)" : 15.0
```

| Metric | Value |
|---|---|
| Total Hours | 36.5 |
| Completed Hours (Baseline: Human with agentic-assist) | 21.5 |
| Remaining Hours | 15.0 |
| Percent Complete | 58.9 % |

## 1.3 Key Accomplishments

- ✅ Every ill-typed `sku`, `name`, `quantity` and `reorderLevel` refused before the store is touched, with one constant body naming no field.
- ✅ Guard ordering: a malformed payload for an existing SKU answers `400`, not `409`.
- ✅ 41 route tests: 19 detection classes (including the precedence case), 10 regression classes, four boundaries, seven preserved-behaviour assertions.
- ✅ Every refusal proven to write nothing — store length and contents compared for all 29 rows.
- ✅ Preserved contract: `201` echo with the default `5`, `409 duplicate sku`, typed read-back, the parser's own `400`.
- ✅ Two-file change, with no dependency, route, script or configuration change.
- ✅ Gate green: 52 tests, `src/server.js` at 98.63 % lines and 100 % functions.
- ✅ Shipment credential, ownership and dispatch behaviour intact, covered by 10 tests.

## 1.4 Critical Unresolved Issues

The single security finding this work was scoped against is closed — **1 of 1**. Seven items remain open on the path to production; none is inside the fix's change surface.

| Issue | Impact | Owner | ETA |
|---|---|---|---|
| Four dependency advisories in the `express` 4.21.2 tree (1 moderate, 3 high, all denial-of-service) | Reachable on the anonymous routes; a request flood can degrade the service | Backend | 0.5 day |
| The service cannot be deployed as documented: the listener takes no host, the caller registry is provisioned nowhere, and the start script does not serve | No environment can run it unattended; shipment routes answer `401` until the registry exists | Platform | 0.5 day |
| No declared runtime or dependency pinning (no `engines`, `.nvmrc` or lockfile) | A different Node release or transitive resolution can change behaviour between the tested and deployed tree | Platform | 0.5 day |
| No CI gate for either service | A change can merge with a red suite; the 52-test evidence is manual | Platform | 1 day |
| The parser's over-limit `413` and unsupported-charset `415` paths carry no assertion | An `express.json()` option change could move those thresholds silently | Backend | 0.25 day |
| The pre-existing health test's `fetch` carries no abort bound while the other request sites do | A handler that accepts and never answers stalls that test instead of failing it | Backend | 0.1 day |
| Documentation drift: the service README still lists a duplicate-SKU test as missing, documents `npm start`, and the scope's prose describes the shipment routes as credential-free | Operators follow stale instructions; the security model reads inconsistently | Backend | 0.25 day |

## 1.5 Access Issues

No repository, credential or tooling barrier blocks building, testing or running either service from a fresh checkout.

| System/Resource | Type of Access | Issue Description | Resolution Status | Owner |
|---|---|---|---|---|
| `WAREHOUSE_API_KEYS` caller registry | Runtime secret (environment) | Not provisioned in any target environment; absent or empty means the three shipment routes answer `401` by design | Open — required before deployment | Platform |
| CI runner | Build service | No pipeline consumes the two suites; evidence is produced by hand | Open — required before release | Platform |

## 1.6 Recommended Next Steps

1. **[High]** Upgrade `express` to 4.22.3 and re-run both gates, lifting four advisories.
2. **[High]** Make it deployable: explicit bind host, a provisioned caller registry, a start target that serves.
3. **[Medium]** Declare the Node floor and commit a lockfile.
4. **[Medium]** Run both suites in CI on every change.
5. **[Medium]** Assert the parser's `413` and `415` paths.

# 2. Project Hours Breakdown

## 2.1 Completed Work Detail

Every component traces to a requirement the work set; hours are engineering effort with the acceptance evidence included.

| Component | Hours | Description |
|---|---|---|
| Guard field contract | 4.0 | `MAX_SKU_LENGTH = 64`, `MAX_NAME_LENGTH = 200` and the module-private `isBoundedNonEmptyString` beside the two stores; the guard at `POST /inventory` admits a string non-empty after trimming within its bound for `sku` and `name`, keeps the existing integer-and-non-negative clauses for `quantity`, and adds them for `reorderLevel`; an absent `reorderLevel` still resolves to the destructuring default `5` while an explicit `null` is refused (`services/warehouse-catalogue-api/src/server.js:9-16`, `:89-96`) |
| Guard ordering, single rejection and validated writes | 2.0 | All six clauses sit ahead of the duplicate-SKU lookup, one constant `400` body names no field and is indistinguishable from the refusal the handler already returned, and the record literal and `Map` key are built from the guard's own locals so nothing unvalidated can be stored (`src/server.js:90-103`) |
| Preserved-behaviour contract | 3.0 | The rest of the module is byte-identical: `201` echo including `reorderLevel`, `409 {"error":"duplicate sku"}`, `GET /inventory` read-back, the shipment lookup and in-place decrement, the parser's own `400`/`413`, and all six routes at their original paths and methods |
| Detection and regression case matrices | 6.0 | `DETECTION_CASES` with 18 malformed-field classes plus the setup-carrying precedence entry, `REGRESSION_CASES` with the 10 classes the field rules already refused, one generator per table, and the shared `assertRefused` helper that asserts the setup's `201`, the `400`, the exact body, an unchanged store length and unchanged store contents (`test/routes.test.js:73-189`) |
| Preserved-behaviour and boundary assertions | 3.0 | Seven hand-written preserved-behaviour tests (valid create with default `5`, explicit level honoured, duplicate conflict, read-back with four fields, stored record types, malformed-JSON parser refusal, store-wide type sweep) and four boundary cases at 64/200/`reorderLevel: 0`/`quantity: 0` (`test/routes.test.js:191-347`) |
| Suite robustness and durable documentation | 2.0 | A 5 s `AbortSignal.timeout(REQUEST_TIMEOUT_MS)` bound at the three request sites the change owns, so a handler that never answers fails its test instead of stalling the file; the contract, case-table and precedence comments state the rule the guard enforces in the present tense, with the 64/200 rationale recorded once (`test/routes.test.js:19-29`, `:52`, `:60`, `:311`) |
| Scope discipline and install hygiene | 1.5 | Exactly two files changed and four reference files untouched; no lockfile, dependency, script or configuration change; the runner still discovers all three suites with `node --test` and `devDependencies` stays empty |
| **Total** | **21.5** | |

## 2.2 Remaining Work Detail

No requirement of this work remains outstanding. The categories below are the production-readiness work that deploying and operating the delivered guard still requires.

| Category | Hours | Priority |
|---|---|---|
| Dependency advisory upgrade — `express` 4.21.2 → 4.22.3 (lifts `body-parser`, `path-to-regexp` and `qs`), then re-run the package gate and the route suite | 3.0 | High |
| Deployment configuration — explicit bind host instead of the host-less listener, provisioning of the `WAREHOUSE_API_KEYS` caller registry per environment, and a start target that serves (the `start` script runs a module that only exports the app) | 3.0 | High |
| Runtime and dependency pinning — declare the Node floor (≥ 20.3, because the end-to-end harness uses `AbortSignal.any`; the route suite's `AbortSignal.timeout` needs ≥ 17.3) through `engines`/`.nvmrc`, and commit a lockfile so the tested tree is reproducible | 2.5 | Medium |
| CI gate wiring — install from the lockfile, then run `CI=true npm test` in `services/warehouse-catalogue-api` and `.venv/bin/python -m pytest -q` in `services/customer-orders-api` on every change | 4.0 | Medium |
| Parser-boundary test coverage — assert the over-limit `413` (with `text/html` and no handler body) and the unsupported-charset `415`, so the thresholds the fix preserves cannot move silently | 1.0 | Medium |
| Request-bound consistency — add the same abort bound to the pre-existing health test's `fetch` once the verbatim-preservation constraint on that test no longer applies | 0.5 | Low |
| Documentation alignment — correct the service README's stale "deliberate analysis gaps" list and its `npm start` instruction, record the accepted input-shape residuals beside the field contract, and align the security-model prose with the delivered credential layer | 1.0 | Low |
| **Total** | **15.0** | |

# 3. Test Results

| Area / Category | Framework | Tests | Passed | Failed | Coverage | What This Proves |
|---|---|---|---|---|---|---|
| Inventory rejection matrix (`test/routes.test.js`) | `node:test` | 29 | 29 | 0 | measured once at package level | Every malformed `sku`, `name`, `quantity` and `reorderLevel` class — arrays, objects, numbers, booleans, strings, `null`, negatives, fractions, whitespace-only, over-length, and the malformed-duplicate precedence case — answers `400` with the constant body and writes nothing |
| Preserved behaviour and boundaries (`test/routes.test.js`) | `node:test` | 11 | 11 | 0 | measured once at package level | `201` echo with the `reorderLevel` default of `5`, an explicit level honoured, the `409 duplicate sku` conflict, `GET /inventory` read-back with four typed fields, the four boundary values accepted, and the parser's own `400` HTML page |
| Health route (`test/routes.test.js:7`) | `node:test` | 1 | 1 | 0 | measured once at package level | The liveness signal still answers `200 {"status":"ok"}` and is untouched by the change |
| Shipment authorization and ownership (`test/security.test.js`) | `node:test` | 10 | 10 | 0 | measured once at package level | The Bearer registry fails closed when unconfigured, a shipment is readable and dispatchable only by its creator, and a foreign identifier answers exactly what an unknown one answers |
| End-to-end shipment journey (`test/e2e/shipment-flow.test.js`) | `node:test` | 1 | 1 | 0 | measured once at package level | A spawned process takes intake → shipment → dispatch → read-back with the decremented quantity and the default level intact |
| Package gate, all three files (`CI=true npm test`) | `node:test` (Node v22.23.5) | 52 | 52 | 0 | `src/server.js` 98.63 % lines, 85.45 % branches, 100 % functions; all files 96.96 / 86.81 / 90.24 | All of the behaviour above holds in a single run of the command the service ships with, in 369 ms |
| Customer-orders API suite (`services/customer-orders-api`) | `pytest` 8.3.4 | 4 | 4 | 0 | none configured | The sibling service is untouched and its four route tests pass |

**Not Covered** — capabilities that are delivered but exercised by no automated test, and what a human should check before release:

- **Parser over-limit and charset paths.** The `413` threshold (measured at 102 401 bytes, with 102 400 bytes reaching the handler) and the `415` unsupported-charset answer are preserved in code but carry no assertion; add both before changing any `express.json()` option.
- **Concurrency.** Ten simultaneous posts of one SKU (observed: exactly one `201` and nine `409`), parallel reads and concurrent dispatches were driven by hand against a running service but are not asserted by any test; a regression in the guard-to-write sequence would not be caught.
- **Request-bound behaviour.** The 5 s abort bound fires only on a failure path no test reproduces; a handler that accepts and never answers is the scenario to rehearse.
- **Routing and content negotiation.** Unknown paths, wrong methods, `OPTIONS`, `HEAD`, `Accept` variants and query parameters were verified by driving the service, not by tests.
- **The `npm start` path.** Not exercised by any test and not a serving entry point (Section 2.2, deployment configuration); run the service with `node src/index.js` until that is addressed.
- **Deployed configuration.** No test or run has exercised the service behind a TLS terminator, in a container, with a rotated or absent caller registry in a real environment, or across more than one process — all state is in-process memory.
- **The customer-orders service beyond its four tests.** Users, login, products, orders and stock decrement have no coverage in this work and are unchanged by it.

# 4. Runtime Validation & UI Verification

Every flow below was driven against a running instance on loopback (`PORT=31111 WAREHOUSE_API_KEYS='warehouse-a:…,warehouse-b:…' node src/index.js` for the warehouse service, `.venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 31112` for the customer-orders service), and the process was stopped and the port released afterwards.

- ✅ **Service start-up** — one log line naming the port, empty stderr, `GET /health` → `200 {"status":"ok"}` independent of store contents.
- ✅ **Inventory intake** — `POST /inventory {"sku":"SMOKE-1","name":"Widget","quantity":10}` → `201` echoing `{"sku":"SMOKE-1","name":"Widget","quantity":10,"reorderLevel":5}`; a 64-character `sku` accepted.
- ✅ **Duplicate conflict** — the same body re-posted → `409 {"error":"duplicate sku"}`.
- ✅ **Guard ordering** — the stored SKU re-posted with `reorderLevel:-4` → `400 {"error":"invalid inventory payload"}`, not `409`.
- ✅ **Refusal classes** — array `sku`, `null` and string `reorderLevel`, whitespace-only `sku`, fractional `quantity` and fractional `reorderLevel` each → the byte-identical `400` body, with `GET /inventory` unchanged before and after.
- ✅ **Catalogue read-back** — `GET /inventory` → `200` listing exactly the accepted records, four fields each, types `string/string/number/number`.
- ✅ **Shipment credential** — `POST /shipments` without a credential → `401 {"error":"unauthorized"}`; with `Authorization: Bearer <registry token>` → `201` with `SHP-<uuid>` and no `owner` field.
- ✅ **Per-caller ownership** — the creator reads its shipment `200`; a second registry caller receives `404 {"error":"shipment not found"}`, identical to an unknown id.
- ✅ **Dispatch and stock effect** — dispatch → `200` `status:"dispatched"`, `carrier:"standard"`; the catalogue then shows `quantity` `10 → 6`.
- ✅ **Customer-orders service** — boots clean, `GET /health` → `200 {"status":"ok"}`, Swagger UI at `/docs` → `200`, and an invalid body → `422` naming the missing field.

**No user interface exists.** Both services speak JSON over HTTP and ship no template, static asset or client, so there is no screen, visual state or browser flow to verify; every check above was made with `curl` over loopback.

**Never exercised at runtime:** the `413` and `415` parser paths were measured but not asserted; the delivered service has never run behind a TLS terminator, in a container, with the caller registry rotated or absent in a real environment, or as more than one process (all state is process memory that a restart discards); the `npm start` path was not driven as a serving command (Section 2.2, deployment configuration); and no client of either API was exercised.

# 5. Compliance & Quality Review

## 5.1 Compliance Matrix

| Deliverable | Benchmark | Status | Evidence |
|---|---|---|---|
| Change-surface discipline | Only the files the work scoped change; no dependency, route, script or configuration change | ✅ PASS | `git diff 5b36be8..b7e0323` = `src/server.js` +17/−1 and `test/routes.test.js` +330/−0; `package.json`, `src/index.js` and the e2e suite byte-identical |
| Input-validation coverage | Every field the endpoint persists is constrained where it enters the code | ✅ PASS | `src/server.js:90-99` constrains all four fields at the single ingress; no field is validated twice and none is unguarded |
| Rejection uniformity and non-disclosure | One refusal path, no field-level detail, no new disclosure | ✅ PASS | Single `400` literal at `src/server.js:98`; identical body observed across every refusal class; no field name, echoed value or stack trace |
| Ordering and existence-oracle removal | Type and shape rules evaluated before any store lookup | ✅ PASS | Guard `:90-99` precedes `inventory.has` at `:100`; the precedence case at `test/routes.test.js:154-158` proves `400` where a later ordering would answer `409` |
| Write-path integrity | Only guard-validated values reach the store, and a refusal writes nothing | ✅ PASS | Record literal `:101` and key `:102` read the guard's own locals; `assertRefused` compares store length and contents for all 29 refusal rows |
| Contract preservation | Existing status codes, bodies, defaults and route surface unchanged | ✅ PASS | `201`/`409`/`400`/`401`/`404` behaviour reproduced live; six routes at their original paths; `express.json()` options untouched |
| Acceptance evidence per input class | One test per rejected class, generated from a case table | ✅ PASS | 19 `DETECTION_CASES` + 10 `REGRESSION_CASES` + 4 `BOUNDARY_CASES` rendered by generators; titles name the class |
| Boundary handling | Values exactly at a bound accepted, one past it refused, zero not replaced by a default | ✅ PASS | `sku` 64/65, `name` 200/201, `reorderLevel` 0 and `quantity` 0 covered from both sides |
| Test hygiene and order independence | Cases independent of run order; store assertions relative, never absolute | ✅ PASS | Case-unique SKUs, delta assertions, `DUP-1` used only by its own setup/payload pair; suite green in reversed file order, serially, single-process and per-test filtered |
| Dependency and install hygiene | No dependency drift and no install artefact in the delivered change | ✅ PASS | `express` 4.21.2 exact, `devDependencies` empty, no lockfile written, `node_modules/` untracked and git-excluded |
| Code quality | Complete implementations, no placeholders or dead code, helpers private to the module | ✅ PASS | No `TODO`/`FIXME`/stub/placeholder in any tracked file; predicate and constants unexported; the module's single export is the app |
| Credential handling | No credential in source; secrets supplied by the environment | ✅ PASS | The only credential source is `process.env.WAREHOUSE_API_KEYS`, parsed per request; the README documents it with placeholders; tokens never appear in a response or a log line |

## 5.2 AAP & Rule Divergences and Gaps

No user-specified rules exist for this project, so no rule could be departed from. Five divergences or gaps between what the agreed scope required and what the codebase delivers are recorded below; the first is sanctioned by the scope's own correction of the request wording.

| # | What the AAP/Rule Required | What Was Delivered Instead | Why It Diverged | Impact | Remediation |
|---|---|---|---|---|---|
| D1 | The request's fix statement: store only "those coerced values", i.e. coerce a non-string `sku` to a string | A non-string `sku` or `name` is refused with `400` rather than coerced (`src/server.js:15-16`; rationale in the comment at `:12-14`) | The scope's own measured correction: a `Map` keeps key identity, so coercion would merge `42` and `"42"` onto one key and would turn an object into the well-formed key `"[object Object]"` — a key no caller sent. The agreed scope outranks the request wording | Callers posting numeric or object SKUs now receive `400` instead of a normalised record; no record can exist under a key the caller did not send | None required — the divergence is the fix. A future coercion rule would be a contract change, not a correction |
| D2 | The agreed scope describes the listener as credential-free for the shipment routes and `express.json()` as the only middleware | The three shipment routes require `Authorization: Bearer` from the `WAREHOUSE_API_KEYS` registry, fail closed when it is unset, and scope each shipment to its creator (`src/server.js:18-84`, `:108`, `:123`, `:133`) | The credential and ownership layer predates this change — it is present at the fix's baseline commit `5b36be8` — and the agreed scope forbids changing the other handlers' contracts, so it was left exactly as found | Shipment calls need a provisioned registry; the inventory routes stay anonymous; the scope's security-model prose no longer matches the module | 3.0 h (Section 2.2, deployment configuration) to provision the registry per environment, and 1.0 h to align the documentation |
| D3 | Every request the suite sends should fail rather than stall | A 5 s `AbortSignal.timeout` bound sits at `postInventory`, `getInventory` and the malformed-JSON request, while the pre-existing health test's `fetch` (`test/routes.test.js:11`) carries none | The agreed scope requires `health route responds` to be kept exactly as it stands, so the one request site this change does not own was left untouched | A handler that accepts and never answers would stall that one test rather than fail it; the other request sites are bounded | 0.5 h to add the same bound when the preservation constraint no longer applies (Section 2.2) |
| D4 | The parser's own `400` and `413` must stay unchanged | Both are preserved in code (`express.json()` untouched) and the malformed-body `400` is asserted at `test/routes.test.js:305`, but the over-limit `413` and the unsupported-charset `415` carry no assertion | The agreed scope's preserved-behaviour set names only the malformed-body `400`, so nothing required the other two | A later change to the parser's options could move the size threshold or the charset behaviour without a red test | 1.0 h to assert both (Section 2.2, parser-boundary test coverage) |
| D5 | Not a scope requirement — a gap in the delivered state | The service README still lists "duplicate SKU" among behaviours that need tests although `test/routes.test.js:226` asserts it, and documents `npm start` although `src/server.js` only exports the app so the start script binds no port | The agreed scope excludes `README.md` and `src/index.js` from the change surface, so neither was touched | An operator following the README gets a process that exits without serving, and cannot tell which behaviours are already covered | 1.0 h documentation pass plus the start target in the 3.0 h deployment item (Section 2.2) |

**D1 — refusing a non-string `sku` instead of coercing it.** The guard tests `typeof value === 'string'` (`src/server.js:16`), so `{"sku":42}`, `{"sku":{"a":1}}` and `{"sku":["A"]}` all answer the constant `400`, and the duplicate lookup can only ever see string keys. The consequence a reader must plan for is visible on the wire: payloads that previously stored a numeric or object SKU are now refused, and there is no compatibility window because the store is process memory that a restart discards. The rationale is recorded beside the predicate so the decision cannot be silently reversed. If a numeric identifier is genuinely wanted, it needs a normalisation rule (fixed width, explicit prefix) rather than coercion — that is a contract change and should be decided deliberately.

**D2 — shipment routes carry a credential the scope's prose does not describe.** `authenticate` (`src/server.js:43-70`) parses the `WAREHOUSE_API_KEYS` registry on every request, requires exactly one well-formed `Authorization` header, compares tokens in constant time behind a length check, and stores the caller on the request; `POST /shipments`, `GET /shipments/:id` and `POST /shipments/:id/dispatch` mount it, and a non-owner receives exactly the `404` an unknown id receives. Nothing in this change altered that layer, and the inventory routes stay anonymous by design. Deployment therefore has to supply the registry — unset or empty means every shipment call answers `401` — and any specification text describing those routes as open needs correcting so operators do not treat the refusals as a fault.

**D4 — two preserved parser behaviours have no assertion.** The service inherits `express.json()`'s defaults: a body above 100 kb answers `413`, and an unsupported request charset answers `415`, both raised before the handler runs and both answering the framework's HTML page. The suite pins the malformed-body `400` and its `text/html` content type but not the other two, so the thresholds the change promises to leave alone are protected only by the parser's defaults. Anyone who changes the body limit, `strict`, `type` or `inflate` should add those two cases first; measured on the delivered build, 102 400 bytes reach the handler and 102 401 bytes answer `413`.

**D5 — the run book and the start script disagree with the service.** The README tells an operator to `npm install` then `npm start`, but the `start` script runs `src/server.js`, which only exports the app and exits without binding a port; the service starts with `node src/index.js`. The README's "deliberate analysis gaps" list also still asks for a duplicate-SKU test that `test/routes.test.js:226` supplies. Both are documentation-surface facts a new owner will hit in the first ten minutes, and both are cheap to fix once the start target is decided.

# 6. Risk Assessment

| Risk | Category | Severity | Probability | Mitigation | Status |
|---|---|---|---|---|---|
| Four advisories ship in the dependency tree (`express` 4.21.2 → `body-parser` ×2, `path-to-regexp`, `qs`; 1 moderate, 3 high, all denial-of-service). The `qs` advisories are reachable through Express 4's default extended query parser on every route, and the `body-parser` trailing-bytes advisory through the anonymous `POST /inventory` because `inflate` defaults on; the `path-to-regexp` ReDoS is not reachable because no route carries more than one path parameter | Security | High | Medium | Upgrade `express` to 4.22.3 (non-major) and re-run both gates — 3.0 h (Section 2.2) | Open |
| The inventory routes answer without a credential and the store has no capacity limit, so any peer that reaches the listener can create records, read the whole catalogue and grow process memory until the service is restarted | Security / Operational | High | Medium | Per-field length bounds already cap each record at roughly 264 characters; the durable fix is a credential on the inventory routes plus a record cap or eviction, which is a product decision outside this change's surface — decide before exposing the service beyond a trusted network | Accepted — decision required |
| The listener is created without a host, so the anonymous routes are reachable on every interface of the host rather than loopback only | Security | Medium | High | Bind an explicit or environment-configured host — part of the 3.0 h deployment item; network policy as a stop-gap | Accepted |
| Parser-level disclosure: malformed or oversized bodies answer Express's HTML page carrying a stack trace and absolute install paths when `NODE_ENV` is not `production`, the same stack is written to stderr, and the parser's message embeds up to a ten-character prefix of the rejected body | Security | Low | High | Run with `NODE_ENV=production`, or add a terminal error handler that returns the service's JSON envelope — a surface this change deliberately left untouched | Accepted with caveat |
| Input-shape residuals inside the contract: emptiness is tested with `trim()` only, so a `U+200B`-only or `NUL`-bearing `sku` is accepted; the 64/200 bounds count UTF-16 code units, so 32 emoji fill the SKU bound; keys are stored exactly as sent, so `" A-1"`, `"a-1"` and NFD spellings of one name are distinct records; and neither number field has an upper bound (`1e308` and `9007199254740993` are accepted as integer-valued doubles) | Technical | Medium | Medium | A contract revision adding Unicode normalisation, grapheme-aware bounds and magnitude limits — a deliberate behaviour change with its own tests; record the residuals beside the field contract until then (1.0 h) | Accepted |
| No declared runtime floor and no lockfile: a different Node release or a fresh transitive resolution can change test or service behaviour between the tree that was verified and the tree that deploys | Operational | Medium | Medium | `engines`/`.nvmrc` for Node ≥ 20.3 and a committed lockfile — 2.5 h (Section 2.2) | Open |
| Coverage gaps that would let a preserved behaviour drift silently: no assertion for the `413`/`415` parser paths, no automated concurrency case, and an unbounded `fetch` in the health test | Technical | Medium | Medium | Add the two parser assertions (1.0 h) and the request bound (0.5 h); keep the concurrency probes as a documented pre-release rehearsal | Open |
| Shipment `destination` and `carrier` are stored and echoed without a shape check — the same defect class the inventory guard closes, on the adjacent route | Integration | Medium | Medium | Apply the existing bounded-string rule to `destination` and an allow-list to `carrier` in a follow-up change; the route's contract currently accepts any JSON value | Accepted — outside this change |

# 7. Visual Project Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Hours Breakdown
    "Completed Work (21.5h)" : 21.5
    "Remaining Work (15.0h)" : 15.0
```

The delivered work is 21.5 h of the 36.5 h total: every requirement of the input-validation fix and its acceptance suite. The 15.0 h that remain are production-readiness items — the dependency upgrade and deployment configuration first, then pinning and CI, then two parser-boundary assertions, one request bound and a documentation pass.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#B23AF2', 'pie2': '#A8FDD9', 'pie3': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Remaining Work by Priority
    "High priority (6.0h)" : 6.0
    "Medium priority (7.5h)" : 7.5
    "Low priority (1.5h)" : 1.5
```

| Priority | Hours | Items |
|---|---|---|
| High | 6.0 | Dependency advisory upgrade (3.0 h); deployment configuration (3.0 h) |
| Medium | 7.5 | Runtime and dependency pinning (2.5 h); CI gate wiring (4.0 h); parser-boundary assertions (1.0 h) |
| Low | 1.5 | Request-bound consistency (0.5 h); documentation alignment (1.0 h) |

# 8. Summary & Recommendations

The inventory intake contract is closed and evidenced. `POST /inventory` no longer stores a value it has not typed, bounded and sign-checked: `sku` and `name` must be strings non-empty after trimming within 64 and 200 characters, `quantity` and `reorderLevel` must be non-negative integers, an absent level still defaults to `5`, an explicit `null` is refused, and every refusal returns the handler's single `{"error":"invalid inventory payload"}` body without naming a field. The ordering matters as much as the clauses: because the guard precedes the duplicate lookup, a malformed payload for an existing SKU answers `400`, so the route stops confirming which SKUs exist. The 41 route tests, 10 shipment-authorization tests and the end-to-end journey all pass in one gate run, with `src/server.js` at 98.63 % line and 100 % function coverage, and the 29 refusal rows each prove the store was left byte-identical.

Completion against the plan stands at **58.9 %** — 21.5 h of 36.5 h. That number deserves a plain reading: every requirement the work set for itself is delivered (26 of 26, and 1 of 1 scoped security finding closed); what is outstanding is the production-readiness work the change surface deliberately excluded. Until it is done the service cannot be deployed as documented, the dependency advisories it ships are reachable on anonymous routes, and nothing prevents the tested tree from differing from the installed one.

The critical path is short and sequential. First, upgrade `express` to 4.22.3 and re-run both gates — one non-major change that lifts four advisories. Second, make the service deployable: an explicit bind host, the `WAREHOUSE_API_KEYS` registry provisioned per environment, and a start target that actually serves, since the documented `npm start` currently runs a module that only exports the app. Third, pin the runtime and commit a lockfile so the verified tree is the deployed tree. CI, the two parser-boundary assertions and the documentation pass follow, and the health test's request bound closes the set.

Production readiness: **conditionally ready for a trusted network, not ready for general exposure.** The input-validation boundary is sound and well covered, the surrounding contract is preserved feature-for-feature, and the code carries no placeholder, dead path or credential. What holds it back is operational rather than functional — an unprovisioned credential registry, a listener bound to every interface, reachable dependency advisories, and no automated gate. The one decision only the owner can take is whether the inventory routes stay anonymous and whether the store is capped; until that is settled, the accepted risks in Section 6 should be documented for whoever operates the service.

Success measures for the next milestone: both gates green on every change; `src/server.js` coverage held at or above its current 98.63 % lines; zero advisories in the dependency tree; `npm start` and the documented run command serving on an explicit host; and the parser's `413`/`415` thresholds asserted so the preserved behaviour cannot drift.

# 9. Development Guide

## Prerequisites

| Requirement | Version used and verified | Notes |
|---|---|---|
| Node.js | v22.23.5 | The route suite needs `AbortSignal.timeout` (≥ 17.3) and the end-to-end harness uses `AbortSignal.any` (≥ 20.3); no `engines` field is declared yet |
| npm | 11.21.3 | Install without a lockfile — the repository is lockfile-free by design |
| Python | 3.13.18 (`/usr/bin/python3.13`) | Only for `services/customer-orders-api`; 3.13 is required because the pinned FastAPI/pydantic stack has no 3.14 wheels |
| Shell and tools | bash, `curl` | Every check below is a plain HTTP call |

## Install the warehouse service

```bash
cd services/warehouse-catalogue-api
CI=true npm install --no-package-lock
```

Resolves `express` 4.21.2 into `node_modules/` and writes **no** `package-lock.json`; `git status` stays clean because `node_modules/` is excluded. `devDependencies` is empty — the suites run on Node built-ins only.

## Install the customer-orders service

```bash
cd services/customer-orders-api
/usr/bin/python3.13 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

Installs fastapi 0.115.6, uvicorn 0.34.0, pytest 8.3.4 and httpx 0.28.1. The whole-venv approach matters: the system Python is externally managed, so packages belong in the virtual environment.

## Run the warehouse service

```bash
cd services/warehouse-catalogue-api
PORT=31111 WAREHOUSE_API_KEYS='warehouse-a:<high-entropy-token>,warehouse-b:<other-token>' \
  node src/index.js
```

Expected output — a single line, nothing on stderr:

```
warehouse API listening on 31111
```

- `PORT` defaults to `3000`. The listener takes no host argument, so it binds every interface; treat the service as network-exposed.
- `WAREHOUSE_API_KEYS` is the caller registry the three shipment routes authenticate against, parsed per request as comma-separated `callerId:token` entries. Unset or empty means every shipment call answers `401` — fail-closed by design, not a fault. Choose your own high-entropy tokens and never commit one.
- Do **not** use `npm start`: it runs `src/server.js`, which only exports the app and exits without binding a port.
- All state is process memory — a restart discards the catalogue and every shipment.

## Run the customer-orders service

```bash
cd services/customer-orders-api
.venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 31112
```

Expected output ends with `Uvicorn running on http://127.0.0.1:31112`. Interactive API documentation is served at `http://127.0.0.1:31112/docs`.

## Test and verify

```bash
# whole-package gate for the warehouse service: 52 tests, 41 route + 10 authorization + 1 end-to-end
cd services/warehouse-catalogue-api && CI=true npm test

# a single suite
cd services/warehouse-catalogue-api && node --test test/routes.test.js

# syntax gate (there is no linter or formatter configured)
cd services/warehouse-catalogue-api && node --check src/server.js

# coverage, for information only — no threshold is configured
cd services/warehouse-catalogue-api && node --experimental-test-coverage --test

# customer-orders gate
cd services/customer-orders-api && .venv/bin/python -m pytest -q
```

Observed results: `# tests 52 / # pass 52 / # fail 0` in 369 ms; `node --test test/routes.test.js` → 41/41; coverage `src/server.js` 98.63 % lines, 85.45 % branches, 100 % functions; `4 passed` for the Python suite.

Use `.venv/bin/python -m pytest`, never `.venv/bin/pytest`: the console script fails collection with `ModuleNotFoundError: No module named 'app'`.

## Example usage

With the warehouse service running on port 31111 and the registry above:

```bash
BASE=http://127.0.0.1:31111
JSON='Content-Type: application/json'
AUTH='Authorization: Bearer <the warehouse-a token>'

# create a stock record — reorderLevel defaults to 5
curl -s -X POST "$BASE/inventory" -H "$JSON" \
  -d '{"sku":"SMOKE-1","name":"Widget","quantity":10}'
# {"sku":"SMOKE-1","name":"Widget","quantity":10,"reorderLevel":5}

# every malformed payload answers the same constant body, naming no field
curl -s -X POST "$BASE/inventory" -H "$JSON" \
  -d '{"sku":"SMOKE-1","name":"Widget","quantity":10,"reorderLevel":-4}'
# {"error":"invalid inventory payload"}

# a well-formed duplicate answers 409 instead
curl -s -X POST "$BASE/inventory" -H "$JSON" \
  -d '{"sku":"SMOKE-1","name":"Widget","quantity":10}'
# {"error":"duplicate sku"}

# read the catalogue (no credential required)
curl -s "$BASE/inventory"

# reserve stock: the shipment needs a registry credential
curl -s -X POST "$BASE/shipments" -H "$JSON" -H "$AUTH" \
  -d '{"sku":"SMOKE-1","quantity":4,"destination":"Berlin"}'
# {"id":"SHP-<uuid>","sku":"SMOKE-1","quantity":4,"destination":"Berlin","status":"created"}

# the creator can read and dispatch it; any other caller gets the same 404 as an unknown id
curl -s "$BASE/shipments/<id>" -H "$AUTH"
curl -s -X POST "$BASE/shipments/<id>/dispatch" -H "$JSON" -H "$AUTH" -d '{}'
# {"id":"SHP-<uuid>",...,"status":"dispatched","carrier":"standard"}
```

Against the customer-orders service on port 31112:

```bash
curl -s http://127.0.0.1:31112/health
# {"status":"ok"}

curl -s -X POST http://127.0.0.1:31112/products -H 'Content-Type: application/json' \
  -d '{"name":"Widget","price":9.5,"stock":20}'
# {"id":"<uuid>","name":"Widget","price":9.5,"stock":20}
```

Every field of `ProductRequest` (`name`, `price`, `stock`) is required; a body missing one answers `422` naming it.

## Common issues and resolutions

| Symptom | Cause | Resolution |
|---|---|---|
| `npm start` exits immediately without a port line | `src/server.js` only exports the app; the start script is not a serving entry point | Run `node src/index.js` (Section 2.2, deployment configuration, tracks the start target) |
| Every `POST /shipments` answers `401` | `WAREHOUSE_API_KEYS` unset, empty, or holding no `callerId:token` entry | Start the process with the registry, and present `Authorization: Bearer <token>` |
| `GET /shipments/<id>` answers `404` for a shipment you just created | The id belongs to a different registry caller; ownership answers exactly what an unknown id answers | Read it with the token that created it |
| `.venv/bin/pytest` fails with `ModuleNotFoundError: No module named 'app'` | The console script does not put the project root on `sys.path` | Use `.venv/bin/python -m pytest` |
| A malformed or oversized body returns an HTML page with a stack trace | `express.json()` raises before the handler runs and the service has no terminal error handler | Expected framework output; run with `NODE_ENV=production` to suppress the trace |
| `npm install` reports advisories | `express` 4.21.2 carries four advisory-bearing transitive packages | Ignored deliberately by this change; the upgrade is scheduled in Section 2.2 |
| State disappeared after a restart | The catalogue and shipments live in process memory | Expected; there is no persistence layer |
| `EADDRINUSE` on `PORT` | Another process holds the port | Pick a free port with the reservation one-liner in Appendix A |

Ports, default port assignments and the suites' ephemeral-port behaviour are in Appendix B.

# 10. Appendices

## A. Command Reference

| Purpose | Command | Working directory |
|---|---|---|
| Install the warehouse service | `CI=true npm install --no-package-lock` | `services/warehouse-catalogue-api` |
| Start the warehouse service | `PORT=<port> WAREHOUSE_API_KEYS='<callerId>:<token>,…' node src/index.js` | `services/warehouse-catalogue-api` |
| Whole-package gate (52 tests) | `CI=true npm test` | `services/warehouse-catalogue-api` |
| One suite | `node --test test/routes.test.js` (or `test/security.test.js`, `test/e2e/shipment-flow.test.js`) | `services/warehouse-catalogue-api` |
| Named tests only | `node --test --test-name-pattern="ahead of the duplicate 409"` | `services/warehouse-catalogue-api` |
| Syntax gate (no linter exists) | `node --check src/server.js` | `services/warehouse-catalogue-api` |
| Coverage, informational | `node --experimental-test-coverage --test` | `services/warehouse-catalogue-api` |
| Create the Python environment | `/usr/bin/python3.13 -m venv .venv && .venv/bin/pip install -r requirements.txt` | `services/customer-orders-api` |
| Start the customer-orders service | `.venv/bin/uvicorn app.main:app --host 127.0.0.1 --port <port>` | `services/customer-orders-api` |
| Customer-orders gate | `.venv/bin/python -m pytest -q` | `services/customer-orders-api` |
| Reserve a free loopback port | `node -e "const n=require('net');const s=n.createServer();s.listen(0,'127.0.0.1',()=>{console.log(s.address().port);s.close()})"` | any |
| Release a port held by a stray process | `kill $(ss -ltnp \| grep ':<port>' \| sed -E 's/.*pid=([0-9]+).*/\1/')` | any |

## B. Port Reference

| Service | Process default | Suggested local range | Binding |
|---|---|---|---|
| warehouse-catalogue-api | `3000`, overridable with `PORT` | `31000` and upward | `app.listen(port)` with no host argument — every interface |
| customer-orders-api | uvicorn default `8000` | `31001` and upward | Whatever `--host` is passed; `127.0.0.1` for local work |

The test suites bind no fixed port: `test/routes.test.js`, `test/security.test.js` and the in-process `TestClient` in the Python suite need none, and `test/e2e/shipment-flow.test.js` reserves a free loopback port before it spawns the service, so suites cannot collide with a running instance or with each other.

## C. Key File Locations

| Path | Role |
|---|---|
| `services/warehouse-catalogue-api/src/server.js` | The whole warehouse service: the payload guard, the two stores, and the six route handlers (146 lines) |
| `services/warehouse-catalogue-api/src/index.js` | The entry point: reads `PORT` and binds the listener |
| `services/warehouse-catalogue-api/test/routes.test.js` | The inventory payload contract: case tables, the precedence pair, boundary and preserved-behaviour tests (41 tests) |
| `services/warehouse-catalogue-api/test/security.test.js` | Shipment credential, ownership and dispatch coverage (10 tests) |
| `services/warehouse-catalogue-api/test/e2e/shipment-flow.test.js` | The process-level intake → shipment → dispatch → read-back journey |
| `services/warehouse-catalogue-api/package.json` | Manifest: `express` 4.21.2 exact, empty `devDependencies`, `node --test` runner |
| `services/warehouse-catalogue-api/README.md` | Run book: authentication model and the analysis gaps (see Section 5.2, D5) |
| `services/customer-orders-api/app/main.py` | The sibling FastAPI service: users, login, products, orders, stock decrement |
| `services/customer-orders-api/tests/test_routes.py` | The sibling service's four route tests |
| `blitzy/documentation/Technical Specifications.md` | The system specification for the two services |

## D. Technology Versions

| Technology | Version | Source |
|---|---|---|
| Node.js | v22.23.5 | Host runtime; no `engines` field or `.nvmrc` declares a floor |
| npm | 11.21.3 | Host package manager; installs run with `--no-package-lock` |
| `express` | 4.21.2 | Exact pin in `services/warehouse-catalogue-api/package.json` |
| `body-parser` | 1.20.3 | Transitive under `express`, resolved at install |
| `node:test`, `node:assert/strict` | Node built-ins | The test runner and assertion library for all three suites |
| Python | 3.13.18 | `services/customer-orders-api/.venv` |
| fastapi / uvicorn | 0.115.6 / 0.34.0 | `services/customer-orders-api/requirements.txt` |
| pytest / httpx / pydantic | 8.3.4 / 0.28.1 / 2.14.4 | `requirements.txt` plus resolved pydantic |

## E. Environment Variable Reference

| Variable | Read by | Required | Effect when absent |
|---|---|---|---|
| `PORT` | `services/warehouse-catalogue-api/src/index.js:2` | No | Defaults to `3000` |
| `WAREHOUSE_API_KEYS` | `services/warehouse-catalogue-api/src/server.js:62` | Yes, for shipment routes | Empty registry: `POST /shipments`, `GET /shipments/:id` and `POST /shipments/:id/dispatch` answer `401`, while health and the inventory routes keep working |
| `NODE_ENV` | Express / `finalhandler` (framework) | No | When not `production`, the parser's HTML error page includes a stack trace |

Format of `WAREHOUSE_API_KEYS`: comma-separated `callerId:token` pairs, for example `warehouse-a:<token-a>,warehouse-b:<token-b>`. Everything after the first colon of an entry is the token, so a token may itself contain colons; an entry without a colon is ignored.

## F. Developer Tools Guide

- **No linter, formatter or type checker is configured** (`devDependencies` is `{}`, there is no eslint/prettier/tsconfig), so `node --check` is the available static gate and `git diff --check` catches whitespace problems.
- **Test selection** — `node --test --test-name-pattern="<title fragment>"` runs one generated case; the titles name the input class, for example `POST /inventory refuses an array sku`.
- **Reporter** — `node --test --test-reporter=spec` prints one line per test, which is the quickest way to see that each case class has its own test.
- **Coverage** — `node --experimental-test-coverage --test` reports per-file line, branch and function percentages; nothing enforces a threshold.
- **Installing without a lockfile** — `npm install --no-package-lock` keeps the repository lockfile-free by design. Because of that, `npm audit` exits with `ENOLOCK`; to see advisories, copy `package.json` into a scratch directory, generate a throwaway lockfile there and audit that.
- **Driving the API** — `curl` is sufficient; add `-w ' [%{http_code}]'` to see the status, and `jq keys` to confirm an error body's shape.
- **Python service** — `uvicorn app.main:app --reload` gives a development reload loop; `TestClient` in the suite needs no port.

## G. Glossary

| Term | Meaning in this project |
|---|---|
| SKU | Stock-keeping unit identifier; the store key for a catalogue record, 1–64 characters, non-empty after trimming |
| `reorderLevel` | Per-record integer threshold stored for a future reorder rule; no route consumes it yet, default `5` |
| Guard | The single `if` in `POST /inventory` that validates the four payload fields before anything is stored |
| Shipment | A reservation of catalogue stock: `SHP-<uuid>`, the quantity reserved, a destination, and a status |
| Dispatch | The transition of a shipment from `created` to `dispatched`, which records a carrier (`standard` by default) |
| Registry | The `callerId:token` set parsed from `WAREHOUSE_API_KEYS` that the shipment routes authenticate against |
| Fail-closed | An absent or empty registry refuses every shipment request rather than admitting it |
| Process-lifetime store | The module-level `Map`s that hold catalogue and shipments in memory; a restart discards them |
| CWE-20 | Improper input validation — the weakness class this work closes on `POST /inventory` |
| Denial of service (DoS/ReDoS) | Resource exhaustion from crafted input; the class of the advisories in the dependency tree (Section 6) |
| Ephemeral port | A port the operating system assigns on request, which the tests use so that concurrent runs cannot collide |
