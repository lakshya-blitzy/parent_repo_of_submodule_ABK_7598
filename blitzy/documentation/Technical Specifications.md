# Technical Specification

# 1. Introduction

## 1.1 Executive Summary

**Project overview.** This specification documents a repository that owns no application behaviour of its own and mounts, through Git submodules, two complete HTTP services. The parent's tracked content is three files — `README.md`, `.gitmodules`, `.gitignore` — plus two mode-`160000` gitlink entries and three specification artefacts under `blitzy/documentation/`. `README.md` line 1 names it the *Parent Repository — Submodule Scan Fixture*, line 3 states that it "contains no application source and no tests of its own", and line 10 defines the analysis rule the whole document follows: discover both gitlinks and analyse each child repository "at the exact commit pinned by the parent".

| Service (mount path) | Stack and pinned dependencies | Domain responsibility | Source of truth |
| --- | --- | --- | --- |
| Customer Orders API (`services/customer-orders-api`, pinned `04259f8`) | Python, FastAPI 0.115.6, uvicorn 0.34.0 (`requirements.txt`) | Registration, login, product catalogue, order placement with stock decrement and rounded total, order lookup | `services/customer-orders-api/app/main.py` (73 lines, 7 routes) |
| Warehouse Catalogue API (`services/warehouse-catalogue-api`, pinned `5b36be8`) | Node.js, Express 4.21.2, CommonJS (`package.json`) | SKU-keyed inventory intake, shipment creation with stock reservation, shipment read-back, one-way dispatch | `services/warehouse-catalogue-api/src/server.js` (130 lines, 6 routes) and `src/index.js` (3 lines, bootstrap) |

Across both children the product code is 206 lines (`app/main.py` 73, `src/server.js` 130, `src/index.js` 3) and the four test modules are 667 lines holding 16 automated cases: four in `tests/test_routes.py` and twelve in the Node suite (`test/routes.test.js`, `test/security.test.js` cases T1–T10, `test/e2e/shipment-flow.test.js`). There is no shared module, manifest, configuration file, lockfile, container asset, pipeline definition or database anywhere in the checkout.

**Core business problem.** Together the two services model the two halves of a single retail order-and-fulfilment journey — a customer buying against a catalogue, a warehouse receiving stock and despatching it — but each half keeps its own private ledger and knows nothing of the other. Three structural gaps define the problem the code makes visible:

- **Splintered product identity.** Orders reference a `product_id` that the order service mints as a UUID inside `POST /products` (`app/main.py` lines 42–44), while inventory is keyed by an operator-supplied `sku` (`src/server.js` lines 80–87). No mapping exists between the two identifier spaces, and neither source tree names the other's vocabulary.
- **Unreconciled stock ledgers.** Order placement decrements the order service's own `stock` field (`app/main.py` line 59); shipment creation decrements the warehouse service's `quantity` (`src/server.js` line 100). Neither handler calls the other, and neither source tree contains an outbound HTTP client. Stock can therefore be sold that the warehouse has already shipped, and despatched that no order ever reserved.
- **Identity enforced on one side only.** The warehouse service verifies a bearer credential on all three shipment routes and scopes every shipment to the caller that created it (`src/server.js` lines 12–61, 92–128). The order service exposes `POST /login` returning a string of the form `token-<user_id>` (`app/main.py` line 38) that no route, dependency or middleware ever validates, and stores passwords verbatim (`app/main.py` line 30), because no hashing library is declared in either manifest.

The repository adds a second, documentation-level problem: the specification artefact tracked at `blitzy/documentation/Technical Specifications.md` describes the warehouse service as a 53-line `src/server.js` with "no authentication surface at all", which is warehouse child commit `f9f72d1`; the parent index now pins `5b36be8`, whose `src/server.js` is 130 lines and enforces the credential contract. This document describes the pinned, checked-out code.

**Key stakeholders and users.**

| Stakeholder | What they consume | Where the contract is defined |
| --- | --- | --- |
| Client application developers | 7 JSON endpoints for registration, login, catalogue and orders | `services/customer-orders-api/app/main.py` lines 21–73 |
| Warehouse callers and operators | 6 JSON endpoints for inventory, shipment creation, read-back and dispatch, 3 of them behind a bearer credential | `services/warehouse-catalogue-api/src/server.js` lines 77–128 |
| Service maintainers | Two single-stack deployables with every direct dependency exact-pinned | `requirements.txt`; `package.json` |
| QA and test engineers | An in-process `TestClient` suite for Python and a three-tier Node suite ending in a real child-process journey | `tests/test_routes.py`; `test/routes.test.js`; `test/security.test.js`; `test/e2e/shipment-flow.test.js` |
| Platform and analysis tooling | Gitlink pins, mount paths and clone URLs | `.gitmodules` lines 1–6; `README.md` line 10 |

**Expected business impact and value proposition.**

- **A working reference for two bounded services.** Each service is a complete, dependency-light deployable: four pip pins in one file, one npm dependency, and framework-native validation instead of hand-rolled parsing. Either can be lifted into a larger estate without untangling shared code, because there is none.
- **A proven authorization pattern for the gap that matters most.** The warehouse service's per-request registry parse, constant-time comparison with a length gate, `owner`-stripped response projection and identical-404 refusals (`src/server.js` lines 12–75, 107–128) constitute a model the order service lacks entirely; the ten security cases in `test/security.test.js` turn that model into a regression net.
- **A quantified integration backlog.** The three gaps above, plus the absence of persistence, observability and CI, are the concrete work items separating this pair of fixtures from a production order-and-fulfilment capability. Each is stated with file-and-line evidence in this document rather than as an opinion.
- **Deterministic, reproducible analysis.** Exact pins in both manifests, single-commit pins in the parent, and no generated code make every claim in this specification reproducible from a clean clone with `--recurse-submodules`.


## 1.2 System Overview

### 1.2.1 Project Context

**Business context and positioning.** The pair of services covers the two commercial moments of a retail transaction: a customer-facing order intake (`services/customer-orders-api`, mounted at pin `04259f8`) and a warehouse-side fulfilment (`services/warehouse-catalogue-api`, mounted at pin `5b36be8`). Each service holds one bounded responsibility, one stack and one manifest; together they describe an order-to-dispatch capability.

The repository does not position itself as a product. `README.md` line 1 titles it a "Submodule Scan Fixture", line 3 states that it hosts no application source or tests of its own, and the children's first commits name them analysis fixtures (`Add customer orders API analysis fixture`; `Add warehouse catalogue API analysis fixture` in the warehouse child's history). There is no tenancy model, no billing, no pricing engine, no service-level commitment and no deployment target anywhere in the checkout: no Dockerfile, no pipeline definition, no orchestration file, no lockfile. Its commercial value therefore lies in the contract it pins — a small, deterministic, fully version-pinned pair of APIs whose behaviour can be verified line by line.

**Current system limitations.** The pair is also the incumbent, and the limitations below are the ones an upgrade or consolidation programme would have to address. Each is observable in the pinned code rather than inferred.

| Limitation | Evidence | Consequence |
| --- | --- | --- |
| Two incompatible identifier spaces for a product | `app/main.py` lines 42–44 mint a `product_id` UUID; `src/server.js` lines 80–87 key inventory by caller-supplied `sku` | An order cannot be traced to the stock that would fulfil it |
| Two independent stock ledgers | `app/main.py` line 59; `src/server.js` line 100 | Both halves reserve stock locally, so stock is sold twice or despatched with no order behind it |
| Identity enforced on the warehouse side only | `src/server.js` lines 12–61 guard three routes; `main.py` contains no `Depends`, middleware or security construct, and the `token-<user_id>` issued at line 38 is consumed by nothing | Any caller may create products and place orders; customer identity has no effect on the order ledger |
| Credentials stored in clear text | `app/main.py` line 30 stores the submitted password as received; no hashing library is declared in `requirements.txt` | A process dump or debugger exposes every password |
| No durable state | `app/main.py` line 6 and `src/server.js` lines 6–7 hold all state in module-level dicts and Maps | Catalogue, orders, inventory and shipments are lost on restart and unshared between processes |
| Request payloads barely constrained | `RegisterRequest`, `ProductRequest`, `OrderRequest` (`app/main.py` lines 8–19) declare types only, so a negative `price` or `stock` is accepted at creation | Order totals and available stock can carry nonsensical values |
| No observability | The only logging call in either service is the startup banner in `src/index.js` line 3 | Failed requests, refused credentials and 5xx conditions leave no trace |
| Start script binds no listener | `package.json` `start` runs `node src/server.js`, which exports the app and never calls `listen`; the sole `listen` call is `src/index.js` line 3 | Following the child's own run book (`npm start`) yields a process that exits without serving traffic |
| Documentation drift | `blitzy/documentation/Technical Specifications.md` describes a 53-line, unauthenticated warehouse `src/server.js`, matching warehouse commit `f9f72d1`, not the pinned `5b36be8` | Any analysis anchored on that artefact misdescribes the current security posture |

**Integration with the existing enterprise landscape.**

- **Composition is by Git submodule, not by packaging.** `.gitmodules` lines 1–6 declare only `path` and `url` for each child — no `branch`, `update`, `shallow` or `fetchRecurseSubmodules` keys. The commit pin lives in the parent tree as a gitlink, so `git submodule update --init` materialises exactly `04259f8` and `5b36be8`, even though the warehouse child carries 11 commits on its branch.
- **Two ecosystems, two lifecycles.** Dependency resolution is delegated to pip (`fastapi==0.115.6`, `uvicorn==0.34.0`, `pytest==8.3.4`, `httpx==0.28.1`) and to npm (`express` `4.21.2`). Nothing coordinates the two builds, and no pipeline, container or Compose file exists to deploy them together.
- **The integration surface is plain HTTP with JSON bodies.** FastAPI validates through its Pydantic body models; Express parses through `express.json()` (`src/server.js` line 4). No message broker, shared database, service registry, reverse proxy or SDK links the services, and neither source tree contains an outbound HTTP client.
- **Configuration is supplied per process.** The Python service takes host and port on the `uvicorn` command line (`services/customer-orders-api/README.md` line 7, binding `127.0.0.1:8000`); the Node service reads `PORT` (default `3000`, `src/index.js` line 2) and `WAREHOUSE_API_KEYS` (`src/server.js` line 53), and binds the runtime default address because `app.listen(port)` passes no host.
- **One contract is shared verbatim.** Both services answer `GET /health` with `{"status":"ok"}` (`app/main.py` lines 21–23; `src/server.js` line 77), which is the only interface the two implementations have in common and the readiness probe used by the Node end-to-end harness.

### 1.2.2 High-Level Description

**Primary system capabilities.**

| Capability | Endpoints | Service |
| --- | --- | --- |
| Liveness probe | `GET /health` | Both (7 order-service routes; 6 warehouse routes) |
| Customer registration and login | `POST /users`, `POST /login` | Customer Orders API |
| Product catalogue administration | `POST /products`, `GET /products` | Customer Orders API |
| Order placement with stock decrement and computed total | `POST /orders` | Customer Orders API |
| Order retrieval | `GET /orders/{order_id}` | Customer Orders API |
| Inventory intake and listing | `POST /inventory`, `GET /inventory` | Warehouse Catalogue API |
| Credentialed shipment creation, read-back and one-way dispatch | `POST /shipments`, `GET /shipments/:id`, `POST /shipments/:id/dispatch` | Warehouse Catalogue API |

**Major system components.**

| Component | Location | Role |
| --- | --- | --- |
| Order service application package | `services/customer-orders-api/app/` (`__init__.py` 0 bytes, `main.py` 73 lines) | Whole HTTP surface, three request models, three in-memory stores |
| Warehouse service application | `services/warehouse-catalogue-api/src/` (`server.js` 130 lines, `index.js` 3 lines) | Express app, credential middleware, two in-memory stores, process bootstrap |
| Python route suite | `services/customer-orders-api/tests/test_routes.py` (26 lines, 4 cases) | In-process `TestClient` checks of health, registration, catalogue and order rejection |
| Node multi-tier suite | `services/warehouse-catalogue-api/test/` (`routes.test.js` 1 case, `security.test.js` 10 cases, `e2e/shipment-flow.test.js` 1 case) | In-process contract test, black-box authorization oracle, spawned-process journey |
| Manifests and run books | `requirements.txt`, `package.json`, both `README.md` files | Dependency pins, run and test commands, documented analysis gaps |
| Fixture metadata | root `README.md`, `.gitmodules`, gitlinks | Submodule mount points, clone URLs, pinned commits, expected analysis behaviour |

**Core technical approach.**

- **Process-local state, no persistence.** `users`/`products`/`orders` are dicts keyed by e-mail, product UUID and order UUID (`app/main.py` line 6); `inventory`/`shipments` are Maps keyed by SKU and `SHP-<uuid>` (`src/server.js` lines 6–7). No database driver, migration, seed script or file store appears in either manifest.
- **Framework-native handling.** FastAPI supplies routing, status codes and body validation from Pydantic models; Express supplies routing and JSON parsing, with validation written inline in each handler (`src/server.js` lines 81, 96).
- **Deterministic identifiers.** Every product and order carries a `uuid4` string (`app/main.py` lines 29, 42, 60); every shipment carries `SHP-${crypto.randomUUID()}` (`src/server.js` line 101), replacing a walkable sequential scheme.
- **Fail-closed, constant-time credential verification.** The caller registry is re-parsed from `WAREHOUSE_API_KEYS` on every authenticated request and yields no entries when unset or empty, so the three shipment routes refuse everything rather than fall open; candidates are compared with `crypto.timingSafeEqual` behind a byte-length gate (`src/server.js` lines 12–61).
- **Ownership-scoped resources with a single response projection.** `owner` is recorded at creation from the verified credential, never read from the request body, never emitted, and enforced before any state check on both read and dispatch so a foreign record answers exactly what an unknown identifier answers (`src/server.js` lines 65–75, 107–128).
- **Three-tier, framework-only testing.** pytest plus `TestClient` in process for Python; Node's built-in runner for an in-process contract test, a ten-case security oracle and an end-to-end journey that spawns `src/index.js` on a reserved port and drives it over loopback TCP with `fetch`, bounded by 10 s readiness, 5 s per-request and 60 s overall timeouts (`test/e2e/shipment-flow.test.js` lines 12–21).

```mermaid
flowchart TB
    subgraph Parent["Parent repository — metadata only"]
        RootMeta["README.md<br/>.gitmodules<br/>.gitignore<br/>+ two gitlinks"]
        subgraph OrdersMount["services/customer-orders-api @ 04259f8"]
            OrdersApp["app/main.py<br/>FastAPI 0.115.6<br/>7 routes"]
            OrdersStore[("users / products / orders<br/>module-level dicts")]
            OrdersTests["tests/test_routes.py<br/>4 TestClient cases"]
            OrdersApp --> OrdersStore
            OrdersTests --> OrdersApp
        end
        subgraph WarehouseMount["services/warehouse-catalogue-api @ 5b36be8"]
            WhIndex["src/index.js<br/>PORT, app.listen"]
            WhApp["src/server.js<br/>Express 4.21.2<br/>6 routes + authenticate"]
            WhStore[("inventory / shipments<br/>module-level Maps")]
            WhTests["test/routes.test.js<br/>test/security.test.js T1-T10<br/>test/e2e/shipment-flow.test.js"]
            WhIndex --> WhApp
            WhApp --> WhStore
            WhTests --> WhApp
        end
    end
    Client["Client application developers<br/>JSON over HTTP"] --> OrdersApp
    Operator["Warehouse callers<br/>Bearer token + JSON over HTTP"] --> WhApp
    OrdersStore -. "no shared identifier, no call between services" .-> WhStore
```

### 1.2.3 Success Criteria

**Measurable objectives.** Each objective is asserted by executable code in the pinned repositories, so it is verifiable rather than aspirational.

| Objective | Measurable target | Assertion site |
| --- | --- | --- |
| Liveness of both services | `GET /health` returns 200 with exactly `{"status":"ok"}` | `tests/test_routes.py` line 12; `test/routes.test.js` lines 11–13 |
| Documented surface is complete | 13 routes described and 16 automated cases exercising them | `app/main.py` 7 decorators; `src/server.js` 6 registrations; 4 + 12 cases |
| Shipment operations are credential-bound | 100% of unauthenticated requests to the three shipment routes return `401 {"error":"unauthorized"}`, including empty, bare-scheme, wrong-scheme, unknown-token and joined-credential forms | `test/security.test.js` T1 (lines 88–97), T2 (99–119), T6 (206–237) |
| Credential registry fails closed | With `WAREHOUSE_API_KEYS` empty, an owner's own read returns 401 and recovers once the value is restored | `test/security.test.js` T9 (295–311) |
| Ownership cannot be probed | A foreign caller's 404 and an unknown identifier's 404 have identical status and body, before and after dispatch | `test/security.test.js` T3 (121–155), T7 (239–261) |
| Owner identity comes from the credential only | A body or header naming another caller changes neither the stored owner nor the response | `test/security.test.js` T10 (313–372) |
| Shipment identifiers are unpredictable | Every issued id matches `^SHP-<uuid-v4>$` and no two are consecutive | `test/security.test.js` T5 (176–204); `test/e2e/shipment-flow.test.js` lines 185–189 |
| Internal fields never leak | No shipment response carries `owner`; keys are exactly the five public fields plus `carrier` when dispatched | `test/security.test.js` T3, T4, T6, T10; e2e lines 191–195 |
| Inventory arithmetic holds across a real journey | 10 received, 4 shipped, `GET /inventory` reports 6 | `test/e2e/shipment-flow.test.js` line 248 |
| Order placement guards referential integrity | Unknown `product_id` returns 404 | `tests/test_routes.py` lines 24–26 |
| Journey completes inside bounded time | Ready within 10 s, each request within 5 s, whole journey within 60 s | `test/e2e/shipment-flow.test.js` lines 12, 18, 21 |
| Dependency resolution is reproducible | All five direct dependencies exact-pinned (4 pip, 1 npm) | `requirements.txt`; `package.json` |

**Critical success factors.**

- **Analysis is anchored on the pinned commit.** The parent's index pins `04259f8` and `5b36be8`; the warehouse child's branch carries 11 commits, so a branch-head reading would describe a different service from the one the fixture declares.
- **Each service stays independently runnable.** With one manifest per stack and no shared code, either service can be installed and exercised alone — `pip install -r requirements.txt` then `uvicorn app.main:app`, or `npm install` then `node src/index.js`.
- **Security defaults are closed, not open.** The shipment routes rely on the registry being unset meaning "refuse", not "allow"; T9 preserves that property as a test.
- **Test harnesses match the deployment shape.** The Node suite escalates from in-process app to real socket to spawned child process, so a regression in bootstrap or signal handling is caught rather than masked.
- **Failure is reported with its cause.** The e2e harness drains both child pipes, records spawn errors, distinguishes exit codes from signals and reports the last health-attempt failure inside its timeout message (`test/e2e/shipment-flow.test.js` lines 47–117).
- **Known gaps stay documented.** Both run books carry a "Deliberate analysis gaps" section, so thin coverage is a stated limitation rather than an implied guarantee.

**Key performance indicators.**

| KPI | Target | Current basis |
| --- | --- | --- |
| Endpoint liveness | 200 on `GET /health` for both services | Asserted in both suites |
| Authorization refusal rate on shipment routes | 100% for absent, malformed or unregistered credentials | T1, T2, T6, T9 |
| Cross-caller data exposure | 0 responses distinguishable from an unknown id | T3, T7, T10 |
| Authorized journey success | 201 create → 200 dispatch → 200 read-back, stock reduced by the shipped quantity | `test/e2e/shipment-flow.test.js` |
| Direct dependency pin coverage | 5 of 5 pinned exactly | Both manifests |
| Cross-service stock reconciliation | 0 (no handler calls the other service) | `app/main.py` line 59; `src/server.js` line 100 |
| Automated regression cases | 16 (4 Python, 12 Node) across 13 routes | `tests/test_routes.py`; `test/` tree |
| Documented-but-unasserted behaviours | 4 in the order service (invalid login, duplicate registration, stock decrement, computed totals) and 3 in the warehouse service (duplicate SKU, insufficient inventory, repeated dispatch) | Both `README.md` "Deliberate analysis gaps" sections |

The last row is the honest counterpart to the others: the pinned suites verify the warehouse authorization contract thoroughly and the order service only superficially, and the order service's own run book says so.


## 1.3 Scope

### 1.3.1 Core Features and Functionalities

**Must-have capabilities.** Thirteen routes are implemented across the two services and constitute the complete functional surface of the repository.

| Capability | Contract as implemented | Guard rails | Source |
| --- | --- | --- | --- |
| Liveness probe | `GET /health` → 200 `{"status":"ok"}` | none | `app/main.py` lines 21–23; `src/server.js` line 77 |
| Customer registration | `POST /users` → 201 `{id, email}`; e-mail becomes the store key | 409 `email already registered`; password stored as received | `app/main.py` lines 25–31 |
| Authentication | `POST /login` → 200 `{user_id, token}` where `token` is `token-<user_id>` | 401 `invalid credentials`; the token is consumed by no route | `app/main.py` lines 33–38 |
| Catalogue write | `POST /products` → 201 product with generated `id` | type coercion only; negative `price` or `stock` accepted | `app/main.py` lines 40–44 |
| Catalogue read | `GET /products` → array of products with ids | none; whole collection returned | `app/main.py` lines 46–48 |
| Order placement | `POST /orders` → 201 `{id, product_id, quantity, total}`; stock decremented in place; `total = round(price × quantity, 2)` | 404 unknown product, 400 non-positive quantity, 409 insufficient stock | `app/main.py` lines 50–67 |
| Order retrieval | `GET /orders/{order_id}` → stored order | 404 `order not found` | `app/main.py` lines 69–73 |
| Stock intake | `POST /inventory` → 201 `{sku, name, quantity, reorderLevel}`; `reorderLevel` defaults to 5 | 400 invalid payload, 409 duplicate sku | `src/server.js` lines 79–88 |
| Stock listing | `GET /inventory` → array of all items | none; open route | `src/server.js` line 90 |
| Shipment creation | `POST /shipments` → 201 public shipment view; stock reserved by in-place decrement | Bearer credential, 404 unknown sku, 400 non-positive quantity, 409 insufficient inventory (nothing decremented) | `src/server.js` lines 92–105 |
| Shipment read-back | `GET /shipments/:id` → 200 public shipment view | Bearer credential; 404 for unknown id and for another caller's record alike | `src/server.js` lines 107–115 |
| Dispatch | `POST /shipments/:id/dispatch` → 200 with `status: "dispatched"` and a carrier | Bearer credential, ownership before state, 409 when already dispatched; carrier defaults to `standard` | `src/server.js` lines 117–128 |

**Primary user workflows.**

1. **Register, then log in.** `POST /users` with an e-mail and password returns 201 with a UUID and the e-mail; a second registration for the same e-mail returns 409. `POST /login` with the same pair returns `{user_id, token}` and otherwise 401. The workflow ends at token issuance: no later request reads the token, so registering and logging in grants no additional access.
2. **Build a catalogue, then place an order.** `POST /products` mints a UUID and stores `{name, price, stock}`; `GET /products` lists the catalogue. `POST /orders` with `{product_id, quantity}` answers 404 for an unknown product, 400 for a quantity of zero or less, 409 when stock is short, and otherwise decrements `stock` and returns the rounded `total`. This is the only workflow in either service that spans three routes and mutates state.
3. **Retrieve an order.** `GET /orders/{order_id}` returns the stored record or 404. Orders are write-once: no update, cancellation, status transition or listing route exists.
4. **Receive stock.** `POST /inventory` stores a SKU-keyed item with a default `reorderLevel` of 5 and refuses duplicates with 409; `GET /inventory` returns every item. Both routes are anonymous by design.
5. **Create a shipment against stock.** The caller presents `Authorization: Bearer <token>`; the middleware resolves the caller from the registry, the handler resolves the SKU (404), enforces a positive integer quantity (400), refuses quantities beyond stock with 409 without decrementing, then reserves stock, stores `{id: SHP-<uuid>, sku, quantity, destination, status: created, owner}` and returns the projection without `owner`.
6. **Dispatch and read back.** `POST /shipments/:id/dispatch` by the owning caller flips `created` to `dispatched` and records a carrier (request `carrier`, else `standard`); a second dispatch returns 409, and a non-owner receives the same 404 as an unknown id. `GET /shipments/:id` returns the record in either state.
7. **The cross-service journey is not implementable.** No route on either service names the other, so there is no supported path from a placed order to a warehouse shipment. Executing workflows 2 and 5 independently is the only way to move both ledgers, and they will disagree.

**Essential integrations.**

- **Submodule composition.** The parent binds the two services only through gitlinks and `.gitmodules`; `git submodule update --init` materialises the pinned commits, and the parent's `README.md` line 10 declares that pinned-commit analysis as the expected behaviour.
- **HTTP with JSON bodies.** Requests and responses are JSON (`express.json()` at `src/server.js` line 4; Pydantic body models at `app/main.py` lines 8–19). No OpenAPI, JSON Schema or client SDK artefact is committed; the only machine-readable description of the surface is the framework-generated document FastAPI serves by default, which `app/main.py` does not disable.
- **Process-level configuration.** `PORT` and `WAREHOUSE_API_KEYS` are read from the environment (`src/index.js` line 2; `src/server.js` line 53); the Python service is configured by the `uvicorn` invocation in its run book. No configuration file exists in either child.
- **No service-to-service, broker, cache or shared-store integration.** Neither source tree contains an outbound HTTP client, and no shared dependency exists between the manifests.

**Key technical requirements.**

| Requirement | Implementation | Source |
| --- | --- | --- |
| Every direct dependency exact-pinned | Four `==` pins for pip; `express` at `4.21.2` for npm; no lockfile | `requirements.txt`; `package.json` |
| No database or external store | Module-level dicts and Maps created at import/require time | `app/main.py` line 6; `src/server.js` lines 6–7 |
| Credential required on shipment operations only | `authenticate` mounted on three routes; nine other routes stay open | `src/server.js` lines 92, 107, 117 |
| Constant-time credential comparison | Byte-length gate before `crypto.timingSafeEqual`, full registry walk per request | `src/server.js` lines 46–57 |
| Ownership derived from the verified credential | `owner: req.caller` at creation; body and extra headers ignored | `src/server.js` lines 102, 313–372 of the security suite |
| One response projection per resource | `publicShipment` copies five public fields plus optional `carrier` | `src/server.js` lines 65–75 |
| Deterministic error envelopes | Express routes answer `{ "error": "<reason>" }`; FastAPI raises `HTTPException` producing `{ "detail": "<reason>" }` | `src/server.js` lines 42–124; `app/main.py` lines 28–72 |
| Unpredictable identifiers | `uuid4()` for products/orders; `SHP-` + `randomUUID()` for shipments | `app/main.py` lines 29, 42, 60; `src/server.js` line 101 |
| Framework-only test tooling | pytest with `TestClient` (via `httpx`); Node's `node --test` with `node:assert/strict`; no mocking or supertest layer | `requirements.txt`; `test/` tree |
| Process bootstrap separate from app definition | `src/server.js` exports the app; `src/index.js` binds the port | `src/server.js` line 130; `src/index.js` lines 2–3 |

### 1.3.2 Implementation Boundaries

**System boundaries.**

- **Runtime.** Two independent OS processes, thirteen routes, no outbound network calls, no filesystem or database access, and all state held in process memory. Nothing in the checkout starts both services together.
- **Network.** The Python run book binds `127.0.0.1:8000` (`services/customer-orders-api/README.md` line 7); the Node bootstrap calls `app.listen(port)` without a host, binding the runtime default address on `PORT` (default `3000`). Neither configures TLS, and ten of the thirteen routes perform no credential check.
- **Composition.** The parent owns metadata only — three text files plus gitlinks. Every behavioural claim in this specification resolves to a file under `services/`.
- **Contract.** JSON bodies in and out, with two different error envelopes (`{"error"}` for Express, `{"detail"}` for FastAPI) and no versioning header, content negotiation or deprecation policy.

**User groups covered.**

| User group | Routes available | Credential |
| --- | --- | --- |
| Client application developers | All seven order-service routes, including registration, login and order placement | None required |
| Warehouse operators (modelled) | Stock intake and stock listing, plus the health probe | None required; `POST /inventory` is deliberately anonymous |
| Warehouse shipment callers | Shipment creation, read-back and dispatch | Bearer token resolved against `WAREHOUSE_API_KEYS`; each caller sees only its own shipments |
| QA and release engineers | Both test suites (`pytest -q`; `npm test`) | None |
| Analysis and platform tooling | Gitlink pins, mount paths and clone URLs | None |

End customers are not covered as users: there is no storefront, no browser-facing asset and no session concept anywhere in the checkout.

**Geographic and market coverage.** The domain is single-locale and currency-less: `price` is a bare `float` with no currency code, no tax rule and no rounding policy beyond `round(..., 2)` at `app/main.py` line 65; `destination` is a free-text string (`src/server.js` line 93) with no address validation. Coverage is one warehouse (a single `inventory` Map), one deployment host, and plain HTTP — no multi-region, multi-currency, multi-tenant or regulatory dimension is modelled.

**Data domains included.**

| Data domain | Record shape | Keyed by | Service |
| --- | --- | --- | --- |
| Customers | `{id, password, email}` with the password stored as received | E-mail address | `app/main.py` lines 27–31 |
| Products | `{name, price, stock}` plus a generated `id` | Product UUID | `app/main.py` lines 40–44 |
| Orders | `{id, product_id, quantity, total}` | Order UUID | `app/main.py` lines 60–66 |
| Inventory | `{sku, name, quantity, reorderLevel}` | Caller-supplied SKU | `src/server.js` lines 80–87 |
| Shipments | `{id, sku, quantity, destination, status, carrier?, owner}` where `owner` is never emitted | `SHP-<uuid>` | `src/server.js` lines 101–104; projection at 65–75 |

Excluded data domains: payment instruments, postal addresses, lots, serials or bins, carrier manifests, audit events, warehouse-side user identities, and any product-to-SKU cross-reference.

### 1.3.3 Out-of-Scope

**Explicitly excluded capabilities.** Each exclusion is a property of the checked-out code, not a roadmap preference.

| Excluded capability | Evidence of absence |
| --- | --- |
| Order-to-warehouse integration (reservation, dispatch triggering) | No outbound HTTP client in either source tree; neither service names the other's vocabulary |
| Persistence, migrations, seed data | No database driver, ORM, connection string, migration or seed file in source or manifests |
| Authentication and authorization on the order service | `main.py` contains no dependency, middleware or security construct; the login token is consumed nowhere |
| Password hashing, salting or rotation | No hashing library declared; password compared as plain text (`main.py` line 36) and stored as plain text (line 30) |
| Product identity mapping between `product_id` and `sku` | No mapping field, table or endpoint exists in either service |
| Payment capture, pricing rules, currency and tax | No such field or route in any model |
| Order lifecycle beyond creation | Only `POST /orders` and `GET /orders/{order_id}`; no status, cancellation, refund or listing route |
| Inventory mutation beyond intake | Only `POST /inventory` and `GET /inventory`; no update, adjustment, delete or valuation |
| Shipment listing, cancellation or re-dispatch | Only create, read-by-id and one-way dispatch; a second dispatch answers 409 |
| Pagination, filtering, sorting, bulk operations | Handlers return whole collections (`app/main.py` line 48; `src/server.js` line 90) |
| Idempotency keys, rate limiting, quotas, request tracing | No such construct in either handler or manifest |
| TLS, CORS, cookies, sessions | No such configuration in either service |
| Observability: logs, metrics, traces, dashboards | One startup `console.log` (`src/index.js` line 3); no metrics or logging route |
| Containerization, orchestration, CI/CD, environment files | No Dockerfile, Compose file, workflow definition or environment file in the checkout |
| User interface of any kind | No HTML, template, stylesheet or front-end asset in either child |
| Multi-warehouse, backorders, lot/serial tracking | One `inventory` Map keyed by SKU; shipment quantities beyond stock are refused with 409 |

**Future phase considerations.** The gaps above define a dependency-ordered backlog rather than a wish list.

1. **Shared product identity.** A SKU-to-`product_id` mapping, or one catalogue owned by one service, must precede any reconciliation between the two ledgers.
2. **Reservation integration.** Order placement would call warehouse reservation before committing, and release it on failure; this needs the outbound client neither service has.
3. **Durability.** Replace the module-level dicts and Maps (`app/main.py` line 6; `src/server.js` lines 6–7) with a store, plus migrations and seed data.
4. **Unified identity.** Extend the warehouse credential model to the order service, replace `token-<user_id>` with a verifiable credential, and hash stored passwords.
5. **Operability.** Structured logging, metrics, and a pipeline gate running `pytest -q` and `npm test`; neither exists today.
6. **Packaging.** A container image and run configuration per service, together with the `package.json` start-script correction, since `npm start` currently launches `src/server.js`, which never binds a listener.
7. **Test depth.** Cover the seven behaviours both run books flag as unasserted: invalid login, duplicate registration, stock decrement, computed order totals, duplicate SKU, insufficient inventory and repeated dispatch.

**Integration points not covered.**

- Order service → warehouse service: no reservation call, no dispatch trigger, no status feed.
- Customer identity → warehouse caller registry: no token, subject or header propagates between them.
- Warehouse → carrier network: `carrier` is a free-text string; no carrier API or tracking number exists.
- Storefront or mobile clients: no UI artefact and no browser session model.
- Payment provider, invoicing, tax engine: no fields, routes or manifests to integrate against.
- ERP or WMS feeds: no import, export, webhook or batch interface.
- Enterprise identity provider: no OIDC, SAML or directory dependency.
- Secrets management: `WAREHOUSE_API_KEYS` arrives as a plain environment value and is never read from a vault.

**Unsupported use cases.**

- Tracing a customer order to the inventory that fulfils it, or vice versa.
- Preventing oversell across the two ledgers, since each keeps an independent quantity.
- Surviving a restart: every user, product, order, inventory item and shipment disappears with the process.
- Running two instances consistently: each process holds its own stores, and neither service guards stock mutation with a lock (the Python handlers are synchronous functions executed off the event loop, so the check-then-decrement sequence at `app/main.py` lines 57–59 has no explicit synchronisation).
- Partial fulfilment of one order across several shipments: shipments carry no `order_id`, so many shipments per SKU are possible but unrelated to any order.
- Seeding a coherent negative-stock state: `POST /products` accepts a negative `price` or `stock` (`app/main.py` lines 12–15), while `POST /shipments` refuses oversell, so the two layers can disagree about what a valid quantity is.
- Auditing history: dispatch mutates the stored record in place (`src/server.js` lines 125–126) and no previous state is retained.
- Sharing a shipment between callers: only the creator can read or dispatch it (`src/server.js` lines 111, 121).
- Rotating a caller token without restarting the process: the registry is re-read per request, but from an environment fixed at spawn, so only in-process mutation (as `test/security.test.js` line 300 does) changes it.


## 1.4 References

- `README.md` — parent fixture statement (title, metadata-only claim, the two mount points, the pinned-commit scan rule at line 10).
- `.gitmodules` — the two submodule stanzas: mount paths and HTTPS clone URLs, with no branch or update keys.
- `.gitignore` — the single `.DS_Store` entry; confirms no generated or environment artefacts are tracked.
- `blitzy/documentation/` — folder holding the three tracked specification artefacts; `Technical Specifications.md` describes a 53-line, unauthenticated warehouse `src/server.js`, establishing the documentation drift noted in 1.2.1.
- `services/` — container folder for both submodules; no code, manifest, Compose file or CI configuration of its own.
- `services/customer-orders-api/` — the Python service's five tracked files (manifest, run book, application package, test module).
- `services/customer-orders-api/README.md` — scope sentence, `uvicorn app.main:app --host 127.0.0.1 --port 8000` run book, and the "Deliberate analysis gaps" list of untested behaviours.
- `services/customer-orders-api/requirements.txt` — the four exact pip pins (FastAPI 0.115.6, uvicorn 0.34.0, pytest 8.3.4, httpx 0.28.1) and the absence of any hashing, database or HTTP-client dependency.
- `services/customer-orders-api/app/` — application package; `__init__.py` is 0 bytes, so `app.main` is importable by the run book and the tests.
- `services/customer-orders-api/app/main.py` — the entire order-service surface: three request models, three in-memory dicts, seven routes, plain-text credential storage, unvalidated login token, and the stock-decrement and rounded-total logic.
- `services/customer-orders-api/tests/` — the single-module route suite folder.
- `services/customer-orders-api/tests/test_routes.py` — four `TestClient` cases plus the `setup_function` store reset; establishes the asserted order-service objectives and its superficial coverage.
- `services/warehouse-catalogue-api/` — the Node service's tracked files (manifest, run book, `src/`, `test/`).
- `services/warehouse-catalogue-api/README.md` — the credential model, per-route protection list, error contract, fail-closed behaviour, `SHP-<uuid>` identifier format and "Deliberate analysis gaps".
- `services/warehouse-catalogue-api/package.json` — `express` pinned at 4.21.2, `start` → `node src/server.js`, `test` → `node --test`, empty `devDependencies`.
- `services/warehouse-catalogue-api/src/` — the complete runtime: bootstrap and Express application.
- `services/warehouse-catalogue-api/src/index.js` — the only `app.listen` call, reading `PORT` (default 3000), and the sole logging statement in either service.
- `services/warehouse-catalogue-api/src/server.js` — six routes, `parseApiKeys`, the `BEARER_PATTERN` middleware with length-gated `timingSafeEqual`, `publicShipment` projection, ownership-first guards and in-place stock reservation.
- `services/warehouse-catalogue-api/test/` — three-tier suite folder discovered by `node --test`.
- `services/warehouse-catalogue-api/test/routes.test.js` — the health contract case over an ephemeral in-process listener.
- `services/warehouse-catalogue-api/test/security.test.js` — the ten-case T1–T10 black-box authorization oracle, including T10 at lines 313–372 proving that ownership comes from the verified credential rather than the request body or extra headers.
- `services/warehouse-catalogue-api/test/e2e/shipment-flow.test.js` — the spawned-process journey over loopback with its 10 s readiness, 5 s request and 60 s test bounds, the `SHP-<uuid>` id assertion and the 10-minus-4-equals-6 inventory assertion.

The pinned commits (`services/customer-orders-api` at `04259f8`, `services/warehouse-catalogue-api` at `5b36be8`) and the warehouse child's `src/server.js` history (`f9f72d1` 53 lines, `307e6ad` 117, `990f008` 203, `5b36be8` 130) were read from the Git object databases of the parent and the warehouse submodule. No external web sources were consulted.


# 2. Product Requirements

## 2.1 Feature Catalog

The catalog enumerates every capability the pinned checkout actually implements, and nothing it does not. Twelve features map onto the thirteen HTTP route handlers (the liveness contract, served identically by both services, is catalogued once); two further features — F-011 and F-012 — cover the credential and ownership machinery that guards the three shipment routes and owns no route itself; and three cover delivery-level capabilities, namely the pinned composition of the two child services, the automated verification suite, and the process bootstrap that turns an app object into a listening service. The parent repository owns no application behaviour of its own (`README.md` line 3: it "contains no application source and no tests of its own"), so every feature below is attributed to the child service that implements it, except F-001, which is the parent's only delivered capability.

### 2.1.1 Catalog Overview and Conventions

**Feature summary.** Identifiers run in dependency order: composition first (F-001), then the order service's routes in workflow order (F-002 to F-008), then the warehouse inventory routes (F-009, F-010), then the two access-control mechanisms (F-011, F-012) that the three shipment routes F-013 to F-015 mount, and finally the cross-cutting delivery features (F-016, F-017).

| Feature ID | Feature Name | Category | Priority |
| --- | --- | --- | --- |
| F-001 | Pinned Submodule Composition | Composition & Delivery | High |
| F-002 | Service Liveness Probe | Platform / Operability | High |
| F-003 | Account Registration | Identity | High |
| F-004 | Credential Verification | Identity | High |
| F-005 | Product Catalogue Authoring | Catalogue | Critical |
| F-006 | Product Catalogue Browsing | Catalogue | Medium |
| F-007 | Order Placement with Stock Decrement | Order Fulfilment | Critical |
| F-008 | Order Retrieval | Order Fulfilment | Medium |
| F-009 | Inventory Intake by SKU | Warehouse Inventory | Critical |
| F-010 | Inventory Listing | Warehouse Inventory | Medium |
| F-011 | Bearer Credential Enforcement | Warehouse Access Control | Critical |
| F-012 | Caller-Scoped Ownership and Response Projection | Warehouse Access Control | Critical |
| F-013 | Shipment Creation with Inventory Reservation | Shipments | Critical |
| F-014 | Shipment Retrieval | Shipments | High |
| F-015 | Shipment Dispatch | Shipments | High |
| F-016 | Automated Verification Suite | Quality Assurance | Medium |
| F-017 | Environment-Driven Process Bootstrap | Platform / Delivery | Medium |

**Implementing surface and status.** Status records whether the behaviour exists and is reachable at the pinned commits, not whether it is production-ready; section 1.3.2 records the absent persistence, money handling, observability and pipeline that production readiness would require.

| Feature ID | Implementing service | Surface or artefact | Status |
| --- | --- | --- | --- |
| F-001 | Parent repository | `README.md`, `.gitmodules`, two mode-`160000` gitlinks | Completed |
| F-002 | Both services | `GET /health` on each host (`app/main.py` lines 21-23; `src/server.js` line 77) | Completed |
| F-003 | Customer Orders API | `POST /users` (`app/main.py` lines 25-31) | Completed |
| F-004 | Customer Orders API | `POST /login` (`app/main.py` lines 33-38) | Completed |
| F-005 | Customer Orders API | `POST /products` (`app/main.py` lines 40-44) | Completed |
| F-006 | Customer Orders API | `GET /products` (`app/main.py` lines 46-48) | Completed |
| F-007 | Customer Orders API | `POST /orders` (`app/main.py` lines 50-67) | Completed |
| F-008 | Customer Orders API | `GET /orders/{order_id}` (`app/main.py` lines 69-73) | Completed |
| F-009 | Warehouse Catalogue API | `POST /inventory` (`src/server.js` lines 79-88) | Completed |
| F-010 | Warehouse Catalogue API | `GET /inventory` (`src/server.js` line 90) | Completed |
| F-011 | Warehouse Catalogue API | `authenticate` middleware (`src/server.js` lines 12-61) | Completed |
| F-012 | Warehouse Catalogue API | `publicShipment` and ownership guards (`src/server.js` lines 65-75, 107-128) | Completed |
| F-013 | Warehouse Catalogue API | `POST /shipments` (`src/server.js` lines 92-105) | Completed |
| F-014 | Warehouse Catalogue API | `GET /shipments/:id` (`src/server.js` lines 107-115) | Completed |
| F-015 | Warehouse Catalogue API | `POST /shipments/:id/dispatch` (`src/server.js` lines 117-128) | Completed |
| F-016 | Both services | `pytest -q` (4 cases); `npm test` (12 cases) | In Development |
| F-017 | Warehouse Catalogue API (runtime); both (run books) | `src/index.js` lines 2-3; `package.json` `start`; `README.md` run commands | In Development |

**Priority scale.** Priority measures how much of the product fails without the feature, judged from the call graph in the two source files, because no tracked file states a business priority.

| Priority | Definition applied in this catalog | Features at this level |
| --- | --- | --- |
| Critical | Removing it breaks a workflow no other feature can route around, or it is the only guard protecting stored state | F-005, F-007, F-009, F-011, F-012, F-013 |
| High | It is part of a primary workflow and that workflow is only partly usable without it | F-001, F-002, F-003, F-004, F-014, F-015 |
| Medium | It is a read, configuration or verification convenience over state produced elsewhere | F-006, F-008, F-010, F-016, F-017 |
| Low | Developer-facing only, with no runtime workflow depending on it | None assigned |

**Status scale.**

| Status | Criterion applied | Features at this status |
| --- | --- | --- |
| Completed | The handler or artefact exists at the pinned commit and behaves as documented below when exercised | F-001 to F-015 |
| In Development | The artefact exists and runs, but a documented path or declared behaviour is not yet satisfied or not yet asserted | F-016, F-017 |
| Approved / Proposed | Not used: no tracked file records an approved-but-unbuilt or proposed capability, and neither child run book contains a roadmap | None |

**Identifier conventions.** Features are `F-XXX`; requirements are `F-XXX-RQ-YYY`, numbered within their feature, so `F-011-RQ-004` is the fourth requirement of Bearer Credential Enforcement. Implementation considerations in section 2.4 carry the prefixes `TC-` (technical constraint), `PR-` (performance), `SC-` (scalability), `SI-` (security implication) and `MR-` (maintenance), each mapped back to one or more `F-XXX` identifiers. Requirement priority uses the three-value scale `Must-Have`, `Should-Have`, `Could-Have` defined in 2.2.1. Every claim in this section is anchored to `services/customer-orders-api` at `04259f82d5a8f87ff9d81d5fdd1dfdefaee4e564` and `services/warehouse-catalogue-api` at `5b36be8fb3781824eb88faa15f934199c2178704`, the commits the parent pins per `README.md` line 10.


### 2.1.2 F-001 Pinned Submodule Composition

| Field | Value |
| --- | --- |
| Feature ID | F-001 |
| Feature Name | Pinned Submodule Composition |
| Category | Composition & Delivery |
| Priority | High |
| Status | Completed |
| Implementing service | Parent repository (`README.md`, `.gitmodules`, two gitlinks) |
| Implementation | `.gitmodules` lines 1-6; `git ls-tree HEAD services/` |

**Overview.** The parent repository delivers the product by composition rather than by packaging. `git ls-tree HEAD services/` resolves to exactly two mode-`160000` gitlink entries — `services/customer-orders-api` at `04259f82d5a8f87ff9d81d5fdd1dfdefaee4e564` and `services/warehouse-catalogue-api` at `5b36be8fb3781824eb88faa15f934199c2178704` — and `.gitmodules` supplies, for each mount point, a `path` equal to the stanza name and an HTTPS `url` in the `lakshya-blitzy` GitHub organisation. No `branch`, `update`, `fetchRecurseSubmodules`, `shallow` or `clone-depth` key appears, so the parent's tree is the single authority on which child commit is analysed.

**Business value.** Composition by pin makes the analysed code reproducible byte for byte: `git clone --recurse-submodules` or `git submodule update --init` materialises the two child trees at exactly the commits the specification describes. That matters because the warehouse child carries eleven commits on its branch, including `f9f72d1` (a 53-line, unauthenticated `src/server.js`) that the tracked artefact `blitzy/documentation/Technical Specifications.md` still describes; only the pin distinguishes the current contract from that earlier one.

**User benefits.** A maintainer or analysis tool obtains both services from one clone with no version negotiation and no build orchestration. A reader can verify any later claim in this document by running one command and comparing commit identifiers.

**Technical context.** The parent tree holds three text files (`README.md`, `.gitmodules`, `.gitignore` containing only `.DS_Store`), the two gitlinks, and three specification artefacts under `blitzy/documentation/`; it holds no manifest, build file, container asset, CI definition or source code. `README.md` line 10 states the intended consumption: analyse the parent as a repository with no directly owned testable application behaviour, then analyse each child "at the exact commit pinned by the parent".

**Dependencies.**

| Dependency type | Detail |
| --- | --- |
| Prerequisite features | None; this is the root of the catalog |
| System dependencies | Git with submodule support; the pin lives in the parent commit object, not in `.gitmodules` |
| External dependencies | Two HTTPS remotes: `child_one_repo_of_submodule_ABK_7598.git` and `child_two_repo_of_submodule_ABK_7598.git` |
| Integration requirements | Consumption through `git submodule update --init` or `git clone --recurse-submodules`; because no branch is declared, retrieval must follow the gitlink rather than the child branch head |


### 2.1.3 F-002 Service Liveness Probe

| Field | Value |
| --- | --- |
| Feature ID | F-002 |
| Feature Name | Service Liveness Probe |
| Category | Platform / Operability |
| Priority | High |
| Status | Completed |
| Implementing service | Both services |
| Implementation | `services/customer-orders-api/app/main.py` lines 21-23; `services/warehouse-catalogue-api/src/server.js` line 77 |

**Overview.** Each service exposes one constant-success route, `GET /health`, answering HTTP 200 with exactly `{"status": "ok"}`. The Python handler returns a dict that FastAPI serialises; the Node handler is a one-line arrow function calling `res.json`. Neither handler reads or writes the in-memory stores, and neither reports a version, uptime, dependency status or a readiness-versus-liveness distinction.

**Business value.** The probe gives an operator or orchestrator a uniform, side-effect-free way to confirm that a process is serving traffic, and because both services return byte-identical bodies one probe definition covers both deployments. The warehouse end-to-end suite depends on it as its readiness gate: it polls `GET /health` every 100 ms for up to 10 s and treats the first 200 as "service ready", so the probe is what makes a spawned-process test deterministic.

**User benefits.** A caller can distinguish "process answering" from "process absent" without constructing domain state; a health check never allocates a user, product, inventory item or shipment, and needs no credential on either service.

**Technical context.** The contract is duplicated rather than shared — two implementations in unrelated languages with no common module — so the identical body is a convention held by two files, not an enforced interface. The probe is open on both hosts, which is deliberate: the warehouse service leaves `GET /health` outside the `authenticate` guard (`src/server.js` lines 77, 92) so monitoring needs no key. It is one of only two behaviours asserted in both test suites (`tests/test_routes.py` lines 11-12; `test/routes.test.js` lines 7-17).

**Dependencies.**

| Dependency type | Detail |
| --- | --- |
| Prerequisite features | None |
| System dependencies | FastAPI 0.115.6 on uvicorn 0.34.0 for the order service; Express 4.21.2 for the warehouse service |
| External dependencies | None; the handler imports nothing beyond its framework |
| Integration requirements | Probe consumer must accept HTTP 200 with a JSON body; the order service is bound to `127.0.0.1:8000` by its run book (`services/customer-orders-api/README.md` line 7), the warehouse service to `process.env.PORT` defaulting to 3000 with no explicit host (`src/index.js` line 3) |


### 2.1.4 F-003 Account Registration

| Field | Value |
| --- | --- |
| Feature ID | F-003 |
| Feature Name | Account Registration |
| Category | Identity |
| Priority | High |
| Status | Completed |
| Implementing service | Customer Orders API |
| Implementation | `services/customer-orders-api/app/main.py` lines 25-31; model at lines 8-10 |

**Overview.** `POST /users` accepts a JSON body of `{"email": str, "password": str}`, refuses an e-mail already present in the `users` store with 409, and otherwise mints a `uuid4` identifier, stores `{"id": ..., "password": ...}` under the e-mail key, and answers 201 with `{"id": ..., "email": ...}`. The e-mail is both the store key and the login handle; the identifier is the only value later returned by login.

**Business value.** Registration is the sole write path that creates a customer identity, so it is the prerequisite for credential verification (F-004) and for any future entitlement on the order service. Keying the store by e-mail gives a cheap uniqueness guarantee: a second registration for the same address is rejected with 409 rather than silently overwriting the first, which protects the credential that login will check.

**User benefits.** A caller receives a stable identifier and an echo of the registered address in one round trip, and learns immediately — through 409 — that the address is taken, instead of discovering it at first login.

**Technical context.** The handler is anonymous: `main.py` contains no dependency, middleware or security construct, so registration requires no credential and issues none. Validation is whatever Pydantic 2 enforces for two plain `str` fields — a missing field yields 422 from the framework, while format and strength are unconstrained. `pydantic.EmailStr` is imported at line 2 and never referenced, so `not-an-email` is accepted. The submitted password is stored exactly as received (line 30) with no hashing or salting, and `requirements.txt` declares no hashing library.

**Dependencies.**

| Dependency type | Detail |
| --- | --- |
| Prerequisite features | None |
| System dependencies | FastAPI 0.115.6 request-body validation over Pydantic 2 (`RegisterRequest`, lines 8-10); `uuid.uuid4` from the standard library |
| External dependencies | None |
| Integration requirements | Client posts `application/json` with both fields; the returned `id` is the handle that F-004 echoes back, and no route accepts a token in place of it |


### 2.1.5 F-004 Credential Verification

| Field | Value |
| --- | --- |
| Feature ID | F-004 |
| Feature Name | Credential Verification |
| Category | Identity |
| Priority | High |
| Status | Completed |
| Implementing service | Customer Orders API |
| Implementation | `services/customer-orders-api/app/main.py` lines 33-38 |

**Overview.** `POST /login` takes the same two-field body as registration, looks the e-mail up in the `users` store, compares the submitted password with the stored one, and answers 200 with `{"user_id": ..., "token": "token-<user_id>"}` on a match or 401 with `{"detail": "invalid credentials"}` otherwise. The handler reuses `RegisterRequest`, so a missing field is a 422 rather than a 401.

**Business value.** Login is the only place in the order service where a submitted secret is checked against stored state, and therefore the only place that could gate future protected operations. It proves possession of the password at that instant and returns a stable subject (`user_id`) that a caller can key its own records on.

**User benefits.** One round trip yields both the subject identifier and a bearer-shaped string, so a client integration can be wired end to end. A wrong password and an unknown address produce the identical 401 body, so the login route itself does not disclose which e-mail addresses are registered.

**Technical context.** The comparison at line 36 is a plain `!=` against the password persisted verbatim at registration, with no hashing, constant-time comparison, attempt counter, lockout or rate limit anywhere in the service. The issued token is `token-<user_id>` — a predictable, unsigned concatenation — and no code path consumes it: a full-text search of the service for `token` returns only the issuing line. The service therefore authenticates a caller without any protected resource to authorise it against, and the account-existence uniformity of the 401 is undercut by `POST /users` answering 409 for a duplicate address. F-011 and F-012 remain the only enforced access control in the repository.

**Dependencies.**

| Dependency type | Detail |
| --- | --- |
| Prerequisite features | F-003 Account Registration — login reads the record registration creates; without it every attempt returns 401 |
| System dependencies | FastAPI 0.115.6; the `RegisterRequest` model at lines 8-10 supplies request validation |
| External dependencies | None |
| Integration requirements | Client must reuse the exact e-mail used at registration; the returned `token` is accepted by no route, so no downstream integration can present it as a credential today |


### 2.1.6 F-005 Product Catalogue Authoring

| Field | Value |
| --- | --- |
| Feature ID | F-005 |
| Feature Name | Product Catalogue Authoring |
| Category | Catalogue |
| Priority | Critical |
| Status | Completed |
| Implementing service | Customer Orders API |
| Implementation | `services/customer-orders-api/app/main.py` lines 40-44; model at lines 12-15 |

**Overview.** `POST /products` accepts `{"name": str, "price": float, "stock": int}`, mints a `uuid4` identifier, stores the model dump under that identifier in the `products` dict, and answers 201 with the identifier merged into the stored fields — `{"id", "name", "price", "stock"}`. The handler applies no business rule beyond Pydantic's type coercion.

**Business value.** This is the only write path into the order service's catalogue and the source of the product identity that order placement consumes. The stored `price` is the multiplier behind every order total and the stored `stock` is the only quantity that order placement can decrement, so catalogue authoring decides what can be sold and at what figure.

**User benefits.** A caller obtains a durable identifier for the product it just described in a single round trip, with the values echoed back exactly as stored, so it can immediately place an order or hand the identifier to another system. No credential is needed, which keeps internal catalogue setup unencumbered.

**Technical context.** Identity is server-minted and unrelated to the warehouse's operator-supplied `sku` — the split identity recorded in section 1.2.1 — and no field in either service maps one to the other. Validation is type-only: `price: float` and `stock: int` carry no `gt`, `ge` or `Field` constraint, so a verified `POST /products` with `{"price": -5, "stock": -2}` returns 201 and stores those values; a negative price propagates into negative order totals and a negative stock makes the product unorderable with 409. A missing or mistyped field is refused by FastAPI with 422. The route is anonymous and the store is one process-local dict in insertion order.

**Dependencies.**

| Dependency type | Detail |
| --- | --- |
| Prerequisite features | None |
| System dependencies | FastAPI 0.115.6 over Pydantic 2 (`ProductRequest`, lines 12-15); `uuid.uuid4` |
| External dependencies | None |
| Integration requirements | The returned `id` is the only accepted value for `product_id` in F-007 and is the key that F-006 emits; no SKU, category, currency or supplier reference is carried, so the catalogue cannot be reconciled with warehouse inventory without an out-of-band mapping |


### 2.1.7 F-006 Product Catalogue Browsing

| Field | Value |
| --- | --- |
| Feature ID | F-006 |
| Feature Name | Product Catalogue Browsing |
| Category | Catalogue |
| Priority | Medium |
| Status | Completed |
| Implementing service | Customer Orders API |
| Implementation | `services/customer-orders-api/app/main.py` lines 46-48 |

**Overview.** `GET /products` returns a JSON array built by mapping each stored product to `{"id": key, ...value}`, so every element carries the server-minted identifier alongside `name`, `price` and `stock`. The route is anonymous and always answers 200; an empty catalogue returns `[]` rather than an error.

**Business value.** This is the only read path that makes the order-service catalogue discoverable, and therefore the only way a caller learns the `product_id` values that order placement requires. Without it the catalogue written through F-005 would be addressable only by a caller that already held the identifiers out of band.

**User benefits.** One credential-free call returns the complete catalogue with identifiers and current stock, so a client can render a product list and place an order from the same response without a second lookup per item.

**Technical context.** The handler returns the whole collection (`app/main.py` line 48) in dict insertion order with no pagination, filtering, sorting, field selection, cache header, `ETag` or total count, so the response grows without bound as products are added and cannot be narrowed by the server. The listing reports live `stock`, which order placement mutates in place (line 59), so consecutive calls can differ without any product being added. There is no equivalent route on the warehouse side: inventory is keyed by `sku` and listed separately (F-010), and no join between the two listings exists.

**Dependencies.**

| Dependency type | Detail |
| --- | --- |
| Prerequisite features | F-005 Product Catalogue Authoring — the listing reflects only what that route stored and is empty otherwise |
| System dependencies | FastAPI 0.115.6 JSON serialisation of a list of dicts |
| External dependencies | None |
| Integration requirements | Consumer must tolerate an unbounded array; identifiers obtained here are the only valid `product_id` inputs to F-007, and no warehouse SKU is discoverable through this route |


### 2.1.8 F-007 Order Placement with Stock Decrement

| Field | Value |
| --- | --- |
| Feature ID | F-007 |
| Feature Name | Order Placement with Stock Decrement |
| Category | Order Fulfilment |
| Priority | Critical |
| Status | Completed |
| Implementing service | Customer Orders API |
| Implementation | `services/customer-orders-api/app/main.py` lines 50-67; model at lines 17-19 |

**Overview.** `POST /orders` accepts `{"product_id": str, "quantity": int}`, resolves the product, enforces a positive quantity and sufficient stock, decrements the product's `stock` in place, and answers 201 with `{"id", "product_id", "quantity", "total"}` where `total = round(price × quantity, 2)`. Four refusal paths precede any mutation: 404 `product not found`, 400 `quantity must be positive`, 409 `insufficient stock`, and FastAPI's 422 for a missing field or a fractional quantity.

**Business value.** This is the only handler in either service that computes a monetary figure and the only one that mutates two records in one request — the product's stock and the new order. It is where the order half of the retail journey either holds together or does not, and the rounded total it returns is the only priced value the repository produces.

**User benefits.** A caller receives the committed order with its computed total in the same response that reserves the stock, and each failure is distinguishable by status code: a wrong product, a nonsensical quantity and a short shelf each produce a different answer instead of a generic error.

**Technical context.** The guard sequence is check-then-decrement (`app/main.py` lines 57-59) with no lock, reservation record, idempotency key or transaction, so two concurrent requests can both pass the stock check, and a retried request places and charges a second order. Money is a bare `float` rounded to two decimals with Python's `round` — banker's rounding, verified to turn a price of `19.999` × 3 into `60.0` — with no currency code or tax rule. The order records no customer: the model carries only `product_id` and `quantity`, so registration and login grant no attribution to an order. Stock decremented here is the order service's own field, disjoint from the warehouse's `quantity` (F-013), and neither handler calls the other.

**Dependencies.**

| Dependency type | Detail |
| --- | --- |
| Prerequisite features | F-005 Product Catalogue Authoring — supplies the `product_id`, `price` and `stock` this handler reads; F-006 in practice supplies the identifier to the caller |
| System dependencies | FastAPI 0.115.6 plus Pydantic 2 (`OrderRequest`, lines 17-19); no database, lock or queue |
| External dependencies | None; no payment, pricing, tax or shipping provider is contacted |
| Integration requirements | Caller must send the product UUID from F-005; the created order is readable through F-008 and is never visible to the warehouse service, which accepts only a `sku` |


### 2.1.9 F-008 Order Retrieval

| Field | Value |
| --- | --- |
| Feature ID | F-008 |
| Feature Name | Order Retrieval |
| Category | Order Fulfilment |
| Priority | Medium |
| Status | Completed |
| Implementing service | Customer Orders API |
| Implementation | `services/customer-orders-api/app/main.py` lines 69-73 |

**Overview.** `GET /orders/{order_id}` looks the identifier up in the `orders` dict and returns the stored record — `{"id", "product_id", "quantity", "total"}` — or 404 `order not found`. The response body is identical to the one order placement returned at creation.

**Business value.** This is the only way a caller can re-read a committed order, so it is what makes an order number useful after the creating request has completed: a confirmation, a receipt or a reconciliation step needs no state of its own beyond the identifier. It also closes the loop on F-007 by letting a caller verify the rounded total that was charged.

**User benefits.** A single credential-free call returns the full order; the identifier is a `uuid4` string, so it is not walkable and an invalid one fails cleanly with 404 rather than raising a server error.

**Technical context.** The handler performs no ownership check — the identifier is the only thing that stands between a caller and the record — so any party holding an order UUID reads it in full, and there is no notion of "my orders". Orders are write-once: no route updates, cancels, refunds, lists or paginates them, and the record carries no status, timestamp or customer field, so retrieval cannot report progress through a lifecycle. Storage is the process-local `orders` dict created at import (`app/main.py` line 6), so every order disappears on restart.

**Dependencies.**

| Dependency type | Detail |
| --- | --- |
| Prerequisite features | F-007 Order Placement with Stock Decrement — the sole producer of order records |
| System dependencies | FastAPI 0.115.6 path-parameter binding; no index or query layer |
| External dependencies | None |
| Integration requirements | Consumer must hold the identifier returned by F-007; there is no listing route to discover identifiers, and the response is never shared with the warehouse service |


### 2.1.10 F-009 Inventory Intake by SKU

| Field | Value |
| --- | --- |
| Feature ID | F-009 |
| Feature Name | Inventory Intake by SKU |
| Category | Warehouse Inventory |
| Priority | Critical |
| Status | Completed |
| Implementing service | Warehouse Catalogue API |
| Implementation | `services/warehouse-catalogue-api/src/server.js` lines 79-88 |

**Overview.** `POST /inventory` accepts `{"sku", "name", "quantity", "reorderLevel"}`, requires `sku` and `name` to be truthy and `quantity` to be a non-negative integer, defaults `reorderLevel` to `5`, refuses a `sku` already in the `inventory` Map with 409 `duplicate sku`, and otherwise stores `{sku, name, quantity, reorderLevel}` under the SKU and answers 201 with that object.

**Business value.** Intake is the only write path into the warehouse stock ledger and the precondition for every shipment: `POST /shipments` answers 404 for any SKU that was never received here. The stored `quantity` is the balance that shipment creation decrements, so intake decides how much can physically leave the warehouse. Rejecting duplicate SKUs prevents accidental double intake from silently doubling or overwriting a balance.

**User benefits.** A warehouse system receives stock with a minimal payload — the reorder threshold defaults — and learns immediately, through 409, that the SKU already exists rather than discovering a stale balance later. The route needs no credential, so an intake integration carries no key material.

**Technical context.** The SKU is a caller-supplied natural key with no format rule beyond being truthy: any non-empty string is accepted, unbounded in length, and case-sensitive. Validation is the single predicate at line 81, verified to refuse `quantity: -1`, `quantity: "5"` (a string is not an integer) and a missing `name` with the same 400 `invalid inventory payload`, so the reason for refusal is never disclosed. `reorderLevel` is stored and echoed but never compared against anything — no code path reads it as a threshold — so it is inert the moment the response is written. There is no update, adjustment, delete or valuation route, so a mis-keyed balance cannot be corrected in place.

**Dependencies.**

| Dependency type | Detail |
| --- | --- |
| Prerequisite features | None |
| System dependencies | Express 4.21.2 with `express.json()` body parsing (`src/server.js` line 4); the module-level `inventory` Map at lines 6-7 |
| External dependencies | None |
| Integration requirements | The SKU chosen here is the only value accepted by F-013 and reported by F-010; no `product_id` from the order service can be presented as a SKU, and no mapping exists |


### 2.1.11 F-010 Inventory Listing

| Field | Value |
| --- | --- |
| Feature ID | F-010 |
| Feature Name | Inventory Listing |
| Category | Warehouse Inventory |
| Priority | Medium |
| Status | Completed |
| Implementing service | Warehouse Catalogue API |
| Implementation | `services/warehouse-catalogue-api/src/server.js` line 90 |

**Overview.** `GET /inventory` serialises the contents of the `inventory` Map into an array and returns it, so each element carries `sku`, `name`, the live `quantity` and `reorderLevel`. The route is anonymous and always answers 200; an empty ledger returns `[]`.

**Business value.** This is the only read path over warehouse stock and the only way to confirm that a shipment actually reserved inventory. The repository's own end-to-end suite uses exactly that purpose: it receives 10 units, ships 4, and asserts through this route that the balance reads 6 (`test/e2e/shipment-flow.test.js` lines 234-248), which makes the listing the acceptance instrument for F-013.

**User benefits.** A warehouse operator or integration sees every SKU and balance in one credential-free call, immediately after a shipment, with no cache or replication delay to reason about.

**Technical context.** The handler returns the whole Map in insertion order with no pagination, filtering by SKU, sorting or field projection, so the payload grows without bound and includes `reorderLevel` even though nothing reads it as a threshold. Being open is deliberate — the child run book states that `GET /health`, `GET /inventory` and `POST /inventory` stay open while the three shipment routes require a credential — but it means stock levels are readable by any client that can reach the port. There is no shipment listing route of equivalent shape: shipments are reachable only by identifier through F-014.

**Dependencies.**

| Dependency type | Detail |
| --- | --- |
| Prerequisite features | F-009 Inventory Intake by SKU — the only producer of ledger entries |
| System dependencies | Express 4.21.2 JSON serialisation of the `inventory` Map (`src/server.js` lines 6-7, 90) |
| External dependencies | None |
| Integration requirements | Consumers must tolerate an unbounded array and must not assume ordering; the balances reported here are mutated in place by F-013 and are lost when the process exits |


### 2.1.12 F-011 Bearer Credential Enforcement

| Field | Value |
| --- | --- |
| Feature ID | F-011 |
| Feature Name | Bearer Credential Enforcement |
| Category | Warehouse Access Control |
| Priority | Critical |
| Status | Completed |
| Implementing service | Warehouse Catalogue API |
| Implementation | `services/warehouse-catalogue-api/src/server.js` lines 12-28 (`parseApiKeys`), line 32 (`BEARER_PATTERN`), lines 34-61 (`authenticate`); mounted at lines 92, 107, 117 |

**Overview.** `authenticate` is the middleware in front of the three shipment routes. It counts the `authorization` entries in `req.rawHeaders` and refuses anything other than exactly one (line 42); it matches the trimmed header against the anchored case-insensitive pattern `^Bearer +([^\s,]+)$` (line 32), so a bare scheme, a wrong scheme or two joined credentials are refused; it then parses the caller registry from `process.env.WAREHOUSE_API_KEYS` on that request (line 53), compares the presented token against every entry, and answers 401 `{"error":"unauthorized"}` on any failure or sets `req.caller` to the matching registry key and continues.

**Business value.** This is the only enforced access control anywhere in the repository, and it protects the only mutating routes that reserve stock. Because an absent, empty or entry-less registry parses to zero entries, a misconfigured deployment refuses every shipment request instead of falling open — fail-closed by construction rather than by policy. That property is what lets the audit-driven warehouse design be trusted in a fleet where the environment variable may be missing.

**User benefits.** A caller receives one indistinguishable 401 envelope for every refusal cause, so a probe learns nothing about which part of its credential was wrong; two credentials in one header or split across duplicate headers are refused outright rather than silently reduced to the first; and a 401 never leaks a token length through a thrown exception because unequal lengths are skipped before the constant-time comparison.

**Technical context.** Comparison is `crypto.timingSafeEqual` over UTF-8 buffers, walked across the whole registry so a refusal costs the same work as a success, with a byte-length gate that avoids the throw `timingSafeEqual` raises on unequal lengths. The residual signal is that gate: a caller can learn how many registry tokens share the length of its presented value, never what any token is. Parsing splits each entry at the first colon, so a token may itself contain colons, and drops blank or incomplete entries. Identity is a bare caller id with no scope, expiry, signature, revocation list or audit trail, and because the registry comes from an environment fixed at spawn, rotating a token requires a process restart — the only way it changes in-process is by mutating `process.env`, which `test/security.test.js` T9 does deliberately to prove fail-closed behaviour.

**Dependencies.**

| Dependency type | Detail |
| --- | --- |
| Prerequisite features | None technically; operationally requires an operator-supplied `WAREHOUSE_API_KEYS` value, without which every guarded request is refused |
| System dependencies | `node:crypto` (`timingSafeEqual`) and Express 4.21.2 request objects (`rawHeaders`, `headers`); registry re-parsed per request, so no cache to invalidate |
| External dependencies | Secret material supplied out of band as an environment value; no identity provider, key vault, OAuth server or JWT library is involved |
| Integration requirements | Every request to `POST /shipments`, `GET /shipments/:id` and `POST /shipments/:id/dispatch` must carry exactly one `Authorization: Bearer <token>` header whose token appears in the registry; F-012 consumes the `req.caller` value this feature sets |


### 2.1.13 F-012 Caller-Scoped Ownership and Response Projection

| Field | Value |
| --- | --- |
| Feature ID | F-012 |
| Feature Name | Caller-Scoped Ownership and Response Projection |
| Category | Warehouse Access Control |
| Priority | Critical |
| Status | Completed |
| Implementing service | Warehouse Catalogue API |
| Implementation | `services/warehouse-catalogue-api/src/server.js` lines 65-75 (`publicShipment`), line 102 (owner assignment), lines 111-113 and 121-123 (guards) |

**Overview.** Every shipment stores the verified caller id as its `owner` at creation (line 102), and every response body is built by the single projection function `publicShipment`, which copies `id`, `sku`, `quantity`, `destination` and `status` and adds `carrier` only once it is defined — `owner` is never emitted. Reads and dispatches compare the stored `owner` with `req.caller` and answer 404 `{"error":"shipment not found"}` both for an identifier that does not exist and for a record belonging to another caller, with dispatch performing that ownership comparison before its state guard.

**Business value.** Ownership scoping turns one shared in-memory ledger into isolated per-caller views without a database, a tenant column or a second service: caller A's shipments are unreachable by caller B, and because a foreign record answers exactly what an unknown identifier answers, the route cannot be used to learn that a record exists. The same rule is what allows the service to hold several customers' shipments in one process at all.

**User benefits.** A caller sees only its own shipments and receives an unambiguous 404 — never a 403 that would confirm the record exists. The response it gets is exactly the five public fields plus `carrier` after dispatch, so internal attribution never leaks into an integration, and ownership cannot be claimed by naming another caller in the body or in an `x-caller` header.

**Technical context.** Ownership is a plain string equality against the registry key, with no delegation, sharing, transfer or administrative override; a shipment is permanently bound to the caller that created it. The projection is the sole body-construction site, so any field added to the stored record is invisible until it is explicitly added there — a deliberate chokepoint rather than per-handler serialisation. Placing the ownership check ahead of the state check (lines 121-124) is what prevents a non-owner from learning a record's state through a 409, and the ten-case security suite asserts both orderings before and after dispatch.

**Dependencies.**

| Dependency type | Detail |
| --- | --- |
| Prerequisite features | F-011 Bearer Credential Enforcement — supplies the verified `req.caller` this feature records and compares |
| System dependencies | None beyond the Express request object; the rule is enforced with in-process string comparison |
| External dependencies | None |
| Integration requirements | Consumers of F-013, F-014 and F-015 must expect the projection's field set — `id`, `sku`, `quantity`, `destination`, `status`, plus `carrier` when present — and must treat 404 as covering both "not found" and "not yours" |


### 2.1.14 F-013 Shipment Creation with Inventory Reservation

| Field | Value |
| --- | --- |
| Feature ID | F-013 |
| Feature Name | Shipment Creation with Inventory Reservation |
| Category | Shipments |
| Priority | Critical |
| Status | Completed |
| Implementing service | Warehouse Catalogue API |
| Implementation | `services/warehouse-catalogue-api/src/server.js` lines 92-105 |

**Overview.** `POST /shipments`, behind the `authenticate` guard, accepts `{"sku", "quantity", "destination"}`. It answers 404 `sku not found` when the SKU is absent from the ledger, 400 `quantity must be positive` unless the quantity is a positive integer, and 409 `insufficient inventory` — leaving the balance untouched — when the request exceeds stock. On success it decrements the item in place, stores `{id: "SHP-<uuid>", sku, quantity, destination, status: "created", owner}`, and answers 201 with the owner-stripped projection.

**Business value.** This route turns on-hand stock into a reserved commitment and is the only path that reduces the warehouse ledger, so it is the fulfilment counterpart to order placement. The identifier it mints is the handle every later warehouse operation uses, and the reservation it performs is the only evidence in the repository that a quantity has been taken out of available stock.

**User benefits.** A caller receives the shipment and its unguessable identifier in one round trip; the three failure causes are distinguishable by status code; and a refused request changes nothing, so a caller that guessed the quantity wrong can correct and retry without having to reconcile a half-applied reservation.

**Technical context.** The identifier is `SHP-` followed by `crypto.randomUUID()`, a v4 UUID, deliberately replacing the earlier sequential `SHP-<n>` scheme so the identifier space cannot be walked. `destination` is free text that is stored verbatim and never validated — not required, and not an address structure — and the record carries no order reference, carrier, timestamp or line items, so one shipment cannot be tied to one order. Because the check, decrement and store all execute inside one synchronous handler turn (lines 94-104, no `await`), no second request in the same process can interleave between the stock check and the decrement.

**Dependencies.**

| Dependency type | Detail |
| --- | --- |
| Prerequisite features | F-009 Inventory Intake by SKU (the SKU must exist with sufficient stock); F-011 Bearer Credential Enforcement (credential required); F-012 Caller-Scoped Ownership and Response Projection (owner assignment and body construction) |
| System dependencies | Express 4.21.2 with `express.json()`; `node:crypto` `randomUUID`; the module-level `inventory` and `shipments` Maps |
| External dependencies | None; no order service, carrier or payment call is made |
| Integration requirements | Caller must present a registry token and a SKU previously received through F-009; the returned `id` is the only accepted input for F-014 and F-015 |


### 2.1.15 F-014 Shipment Retrieval

| Field | Value |
| --- | --- |
| Feature ID | F-014 |
| Feature Name | Shipment Retrieval |
| Category | Shipments |
| Priority | High |
| Status | Completed |
| Implementing service | Warehouse Catalogue API |
| Implementation | `services/warehouse-catalogue-api/src/server.js` lines 107-115 |

**Overview.** `GET /shipments/:id`, behind `authenticate`, looks the path parameter up in the `shipments` Map and answers 200 with the projection when the record exists and belongs to the calling credential. A record that does not exist and a record owned by another caller both answer 404 `{"error":"shipment not found"}` from the same branch (lines 111-113), so the response is byte-identical in the two cases.

**Business value.** Retrieval is what makes a reservation verifiable after the creating request has finished: a caller can confirm the quantity, destination and current state of a shipment it reserved without re-reading the stock ledger, and it is the only route that reports a shipment's lifecycle position (`created` or `dispatched`) together with its carrier.

**User benefits.** The owning caller sees exactly the fields it needs — identifier, SKU, quantity, destination, status, and the carrier once dispatched — with no internal attribution exposed, and an unentitled caller receives an answer indistinguishable from a missing record, so the route cannot be used to confirm that some other caller's shipment exists.

**Technical context.** The identifier is the entire lookup key: there is no listing route, no filter by SKU or status, and no way to discover an identifier other than from creation. Express 4.21.2's default non-strict routing means a percent-encoded identifier and a single trailing slash both match the pattern and decode to the same parameter, so the credential check still decides first — a property the security suite asserts. A path with an extra segment matches no route at all and falls through to Express's default HTML 404, which is the one warehouse response that does not use the `{"error": ...}` envelope. Records are read in either state, and the read itself mutates nothing.

**Dependencies.**

| Dependency type | Detail |
| --- | --- |
| Prerequisite features | F-013 Shipment Creation with Inventory Reservation (sole producer of shipment records); F-011 Bearer Credential Enforcement; F-012 Caller-Scoped Ownership and Response Projection |
| System dependencies | Express 4.21.2 route matching and path-parameter decoding; the `shipments` Map at `src/server.js` line 7 |
| External dependencies | None |
| Integration requirements | Consumer must hold the `SHP-<uuid>` identifier and present the token of the caller that created it; 404 must be read as "not found or not yours" with no distinction available |


### 2.1.16 F-015 Shipment Dispatch

| Field | Value |
| --- | --- |
| Feature ID | F-015 |
| Feature Name | Shipment Dispatch |
| Category | Shipments |
| Priority | High |
| Status | Completed |
| Implementing service | Warehouse Catalogue API |
| Implementation | `services/warehouse-catalogue-api/src/server.js` lines 117-128 |

**Overview.** `POST /shipments/:id/dispatch`, behind `authenticate`, resolves the record and applies the ownership rule first, then requires `status === "created"` and answers 409 `shipment cannot be dispatched` otherwise. On success it sets `status` to `"dispatched"`, records `carrier` as the request body's `carrier` when truthy and `"standard"` when absent or empty, and answers 200 with the projection.

**Business value.** Dispatch is the warehouse ledger's only state transition and the evidence that a reserved quantity actually left: it converts a created commitment into a dispatched one and attaches the carrier responsible. It is what closes the journey the end-to-end suite drives — receive stock, reserve it, dispatch it, read it back — and it is the point after which a caller can distinguish an outstanding reservation from a shipped one.

**User benefits.** The owning caller performs dispatch with the same credential and the same rules as the read, receives the updated shipment rather than a bare acknowledgement, and gets the default carrier without having to send a body at all. A non-owner receives the unknown-record 404 rather than a 409, so it cannot learn that the record exists or that it has already been spent, and a refused dispatch leaves the record untouched and therefore still dispatchable.

**Technical context.** The transition is one-way: no route reverses it, re-opens a shipment or deletes it, and a second dispatch by the owner is a 409. `carrier` is unvalidated free text stored exactly as supplied whenever it is truthy — a verified dispatch sending `{"carrier": 123}` stored and echoed the number — and an empty string falls through to `standard`. Because ownership is decided before the state guard, the order of the two checks is itself a security property rather than a stylistic choice. Nothing is sent to a carrier: there is no outbound call, no tracking number, no manifest and no record of dispatch time.

**Dependencies.**

| Dependency type | Detail |
| --- | --- |
| Prerequisite features | F-013 Shipment Creation with Inventory Reservation (a `created` shipment must exist); F-011 Bearer Credential Enforcement; F-012 Caller-Scoped Ownership and Response Projection (ownership precedes the state check and builds the response) |
| System dependencies | Express 4.21.2 with `express.json()` for the optional body; in-place mutation of the stored Map entry |
| External dependencies | None; no carrier API, webhook or message broker is contacted |
| Integration requirements | Caller must present the creating caller's token; the resulting `dispatched` status and `carrier` are observable through F-014, and no downstream system is notified |


### 2.1.17 F-016 Automated Verification Suite

| Field | Value |
| --- | --- |
| Feature ID | F-016 |
| Feature Name | Automated Verification Suite |
| Category | Quality Assurance |
| Priority | Medium |
| Status | In Development |
| Implementing service | Both services |
| Implementation | `services/customer-orders-api/tests/test_routes.py` (26 lines, 4 cases); `services/warehouse-catalogue-api/test/routes.test.js` (17 lines, 1 case), `test/security.test.js` (372 lines, T1-T10), `test/e2e/shipment-flow.test.js` (252 lines, 1 case) |

**Overview.** Sixteen automated cases cover thirteen routes in four modules. The order service has one `TestClient` module with four cases — health, registration, product creation and order rejection — isolated by a `setup_function` hook that clears the three module-level dicts. The warehouse service has three tiers: a single health-contract case over an ephemeral in-process listener; a ten-case black-box security oracle (T1-T10) driven over real loopback HTTP; and one end-to-end case that spawns `src/index.js` as a separate process, reserves a port, waits for readiness, and drives intake, shipment, dispatch, read-back and inventory re-read. Both suites pass as checked out: `pytest -q` reports 4 passed and `npm test` reports 12 passing.

**Business value.** The suite converts the warehouse authorization contract into a regression net. Its oracle does not merely assert that a foreign caller is refused; it asserts that the refusal is indistinguishable from the answer for an identifier that never existed, comparing status and body before and after dispatch, which is the property that keeps the route from becoming an existence oracle. The three tiers also decouple regressions: an in-process app, a real socket and a spawned child process fail differently, so a bootstrap or shutdown defect cannot hide behind a passing handler test.

**User benefits.** A maintainer can prove the pinned behaviour with one command per service, and a failing end-to-end run reports its cause rather than timing out silently — the harness drains both child pipes, records spawn errors, distinguishes exit codes from signals and includes the last failed health attempt in its timeout message.

**Technical context.** Tooling is framework-provided only: pytest 8.3.4 with an `httpx`-backed `TestClient`, and Node's built-in `node:test` with `node:assert/strict`, no third-party assertion, mocking or process-supervision library. Timeouts are explicit — 10 s readiness with 2 s per attempt and 100 ms polling, 5 s per request, 5 s shutdown escalation and a 60 s test backstop. Isolation differs by tier: pytest clears shared singletons before each test, while the Node suites rely on each test seeding a distinct SKU because the required app holds module-level Maps. Coverage is deliberately partial, and both run books say so: invalid login, duplicate registration, stock decrement and computed order totals are unasserted on the order side, and duplicate SKU, insufficient inventory and repeated dispatch by the owner are unasserted on the warehouse side.

**Dependencies.**

| Dependency type | Detail |
| --- | --- |
| Prerequisite features | F-002 to F-015 — every case exercises one of those behaviours; the security oracle depends specifically on F-011 and F-012 |
| System dependencies | Python with pytest 8.3.4 and httpx 0.28.1 (`TestClient`); Node's `node --test` runner with built-in `fetch`, `AbortSignal` and `node:child_process` |
| External dependencies | None; no test framework, mock server or network service outside loopback |
| Integration requirements | `pytest -q` run from `services/customer-orders-api`; `npm test` from `services/warehouse-catalogue-api`, where `node --test` discovers `test/` recursively and the e2e case needs a free loopback port and the ability to spawn a child process |


### 2.1.18 F-017 Environment-Driven Process Bootstrap

| Field | Value |
| --- | --- |
| Feature ID | F-017 |
| Feature Name | Environment-Driven Process Bootstrap |
| Category | Platform / Delivery |
| Priority | Medium |
| Status | In Development |
| Implementing service | Warehouse Catalogue API (runtime); both services (run books) |
| Implementation | `services/warehouse-catalogue-api/src/index.js` lines 1-3; `package.json` `start` script; `services/customer-orders-api/README.md` line 7; `services/warehouse-catalogue-api/README.md` lines 5-7 |

**Overview.** Configuration is supplied by the process environment and by the command line, with no configuration file in either service. The warehouse bootstrap requires the Express app from `src/server.js`, reads `PORT` defaulting to `3000`, calls `app.listen(port)` without a host, and prints one startup line naming the configured port. The order service is configured entirely by the `uvicorn` invocation in its run book — `uvicorn app.main:app --host 127.0.0.1 --port 8000` — and reads `WAREHOUSE_API_KEYS` (warehouse only) per authenticated request.

**Business value.** Splitting the app object (`src/server.js`, whose only export is `app` at line 130) from the listener (`src/index.js`) is what lets the same code run as a served process and as an in-process object the suites can bind to an ephemeral port. Environment-driven configuration keeps both services deployable with nothing but a command and a variable, which is why the end-to-end harness can start the service on a reserved port with a throwaway credential registry and no fixture files.

**User benefits.** An operator picks the port at start-up and supplies credentials without editing code or shipping a config file; because the bootstrap installs no signal handler, `SIGTERM` ends the process and releases the port, which the end-to-end shutdown path relies on with a 5 s escalation to `SIGKILL`.

**Technical context.** Status is In Development for one reason visible in the manifests: `package.json` declares `"start": "node src/server.js"`, and `src/server.js` never calls `listen`, so the documented `npm start` path exits with code 0 without serving traffic — a verified run printed only the npm banner and returned. The runnable path is `node src/index.js`, which is exactly what the end-to-end suite spawns. `PORT` is interpolated into `listen` without validation, so a non-numeric value binds a Unix socket path rather than a TCP port (verified: `listen('notaport')` reports address `notaport`). The startup banner logs the configured value rather than the bound one, which is why `PORT=0` cannot be used to obtain an ephemeral port and the harness reserves a free port itself. There is no graceful shutdown, no cluster or worker model, no health-versus-readiness distinction, and one `console.log` is the only logging statement in either service.

**Dependencies.**

| Dependency type | Detail |
| --- | --- |
| Prerequisite features | F-013 to F-015 operationally require `WAREHOUSE_API_KEYS` to be present at spawn for those routes to answer anything but 401; F-016's end-to-end tier spawns this feature directly |
| System dependencies | Node.js runtime (built-in `http` behind Express `app.listen`); for the order service, uvicorn 0.34.0 supplying host and port on the command line |
| External dependencies | None; no container runtime, process manager or orchestrator is configured in the checkout |
| Integration requirements | Operator must supply `PORT` and `WAREHOUSE_API_KEYS` in the environment and must launch the service through `src/index.js` until the `start` script is corrected |


## 2.2 Functional Requirements

Each feature of section 2.1 is decomposed into individually testable requirements, identified `F-XXX-RQ-YYY` and scoped to their feature. Every requirement states what the pinned code does, so its acceptance criterion can be checked against a route, a handler, or a test case already in the repository — never against an aspiration.

### 2.2.1 Conventions and Coverage Summary

**Priority.** `Must-Have` — the requirement carries a workflow or a guard that nothing else in the product substitutes for. `Should-Have` — the workflow remains usable but degraded or unsafe without it. `Could-Have` — a convenience over behaviour produced elsewhere.

**Complexity.** `Low` — one handler turn, no cross-cutting state and no dependency beyond the framework. `Medium` — several guards in sequence, in-place mutation of shared state, or a projection that must stay consistent. `High` — cross-cutting, security-critical, or dependent on process-level behaviour that a single handler cannot observe.

**Baseline standards.** The rows below apply wherever a requirement's table cites "baseline", so the per-feature tables record only what differs.

| Dimension | Baseline applied across the catalog | Evidence in the pinned code |
| --- | --- | --- |
| Error envelope | Express routes answer `{"error": "<reason>"}`; FastAPI raises `HTTPException`, which yields `{"detail": "<reason>"}`; a Pydantic body failure yields 422 with a `detail` array | `src/server.js` lines 42-124; `app/main.py` lines 28-72 |
| Persistence | Process-local only: three dicts created at import, two Maps created at require time; lost on restart, unshared between processes | `app/main.py` line 6; `src/server.js` lines 6-7 |
| Performance | No SLA, rate limit, cache header, pagination or query bound is implemented anywhere; the only quantified times are test-harness bounds (10 s readiness, 5 s per request, 60 s per test) | `test/e2e/shipment-flow.test.js` lines 12-21 |
| Security default | Nine of the thirteen handlers require no credential; only the three shipment routes are guarded (F-011) and owner-scoped (F-012) | `src/server.js` lines 92, 107, 117 |
| Compliance | No retention, audit, PII, payment or regulatory control is modelled; no field carries personal data beyond a registration e-mail | `app/main.py` lines 8-19; `src/server.js` lines 79-105 |
| Identifiers | `uuid4()` for user, product and order ids; `SHP-` + `crypto.randomUUID()` (v4) for shipments; no sequential or guessable identifier is issued | `app/main.py` lines 29, 42, 60; `src/server.js` line 101 |
| Transport | JSON bodies with default content types; no API version header, content negotiation or deprecation mechanism | `src/server.js` line 4; `app/main.py` lines 8-19 |

**Coverage summary.** Sixty-two requirements cover the seventeen features; forty-eight are Must-Have.

| Feature ID | Requirements | Must-Have | Complexity span |
| --- | --- | --- | --- |
| F-001 Pinned Submodule Composition | 3 | 2 | Low - Medium |
| F-002 Service Liveness Probe | 2 | 2 | Low |
| F-003 Account Registration | 4 | 3 | Low |
| F-004 Credential Verification | 3 | 2 | Low |
| F-005 Product Catalogue Authoring | 4 | 2 | Low |
| F-006 Product Catalogue Browsing | 2 | 1 | Low |
| F-007 Order Placement with Stock Decrement | 6 | 5 | Medium - High |
| F-008 Order Retrieval | 2 | 2 | Low |
| F-009 Inventory Intake by SKU | 5 | 4 | Low |
| F-010 Inventory Listing | 2 | 1 | Low |
| F-011 Bearer Credential Enforcement | 6 | 6 | High |
| F-012 Caller-Scoped Ownership and Projection | 4 | 4 | Medium - High |
| F-013 Shipment Creation with Reservation | 6 | 6 | Medium |
| F-014 Shipment Retrieval | 2 | 2 | Low - Medium |
| F-015 Shipment Dispatch | 4 | 3 | Medium |
| F-016 Automated Verification Suite | 4 | 2 | High |
| F-017 Environment-Driven Process Bootstrap | 3 | 1 | Low - Medium |
| **Total** | **62** | **48** | |


### 2.2.2 F-001 Pinned Submodule Composition — Requirements

**Requirement details.**

| Requirement ID | Requirement and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-001-RQ-001 | The parent tree records each child service as a mode-`160000` gitlink at an exact commit. Acceptance: `git ls-tree HEAD services/` lists `services/customer-orders-api` at `04259f8` and `services/warehouse-catalogue-api` at `5b36be8`, and neither child directory is a tracked subtree. | Must-Have | Low |
| F-001-RQ-002 | Each mount point is declared once in `.gitmodules` with a `path` equal to the stanza name and an HTTPS clone `url`. Acceptance: two `[submodule "..."]` stanzas, each holding only `path` and `url`; no `branch`, `update`, `shallow` or `fetchRecurseSubmodules` key. | Must-Have | Low |
| F-001-RQ-003 | The parent owns no application source, manifest, build file or test of its own. Acceptance: the parent tree contains only `README.md`, `.gitmodules`, `.gitignore`, the two gitlinks and the `blitzy/documentation/` artefacts; `README.md` line 3 states the metadata-only scope. | Should-Have | Low |

**Technical specifications.**

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-001-RQ-001 | `git clone --recurse-submodules` or `git submodule update --init` against the parent | Two child working trees materialised at the pinned commits | Deterministic: the pin resolves from the parent commit object, so the result is independent of the children's branch heads |
| F-001-RQ-002 | Git client with submodule support | `.gitmodules` INI read by Git; 6 lines, 2 stanzas | No branch is pinned, so `--remote` fetches would drift; only the gitlink is authoritative |
| F-001-RQ-003 | Repository inspection | Tracked-content list of the parent | 13 tracked paths in total, 8,352 bytes; the warehouse child carries 11 commits, which is why the pin rather than the branch head must be read |

**Validation rules.**

| Requirement ID | Business rules and data validation | Security requirements | Compliance requirements |
| --- | --- | --- | --- |
| F-001-RQ-001 | A child commit may not be assumed from its branch head; analysis must read the gitlink. | Clone URLs are HTTPS and external to the parent; no credential or token is embedded in `.gitmodules`. | None modelled; no licence, provenance or signing metadata is tracked. |
| F-001-RQ-002 | Stanza name must equal its `path` for both entries; a third stanza would contradict the two-service scope. | No secrets in the file: two public repository URLs only. | None modelled. |
| F-001-RQ-003 | Behaviour found under `services/` must be attributed to the child that owns it, never to the parent. | Not applicable — no executable content in the parent. | None modelled. |


### 2.2.3 F-002 Service Liveness Probe — Requirements

**Requirement details.**

| Requirement ID | Requirement and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-002-RQ-001 | `GET /health` answers 200 with exactly `{"status": "ok"}` on both services. Acceptance: `tests/test_routes.py` asserts the parsed body equals that object; `test/routes.test.js` asserts status 200 and `deepEqual` on the same body; the end-to-end harness treats the first 200 as readiness. | Must-Have | Low |
| F-002-RQ-002 | The probe is side-effect free and credential-free: it neither reads nor mutates any store and needs no `Authorization` header. Acceptance: handlers contain no store access (`app/main.py` lines 21-23; `src/server.js` line 77); T1-derived requests to `/health` succeed with no credential. | Must-Have | Low |

**Technical specifications.**

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-002-RQ-001 | No parameters, no body, no headers | `200` with JSON `{"status": "ok"}` | Constant work, no I/O; responsive at first poll after the listener binds (poll interval 100 ms, deadline 10 s) |
| F-002-RQ-002 | Request to either host | Same constant body regardless of store contents | Touches no key of `users`, `products`, `orders`, `inventory` or `shipments`; adds no state |

**Validation rules.**

| Requirement ID | Business rules and data validation | Security requirements | Compliance requirements |
| --- | --- | --- | --- |
| F-002-RQ-001 | The body is a constant: no version, uptime, dependency status or readiness distinction may be inferred from it. | The route sits outside the `authenticate` guard on the warehouse service, so monitoring needs no key. | None modelled. |
| F-002-RQ-002 | A probe call must never be counted as business activity. | Nothing about internal state is disclosed beyond liveness. | None modelled. |


### 2.2.4 F-003 Account Registration — Requirements

**Requirement details.**

| Requirement ID | Requirement and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-003-RQ-001 | A first registration answers 201 with `{"id", "email"}` where `id` is a `uuid4` string. Acceptance: `test_register_route_creates_user` asserts 201 and that `email` equals the submitted address; the returned `id` parses as a v4 UUID. | Must-Have | Low |
| F-003-RQ-002 | A second registration for an e-mail already in the store answers 409 `email already registered` and leaves the existing record unchanged. Acceptance: verified duplicate submission returns 409 `{"detail": "email already registered"}`; the store still holds one record for that address. | Must-Have | Low |
| F-003-RQ-003 | The stored record is keyed by the submitted e-mail and holds the generated id plus the password exactly as received. Acceptance: `users[email] == {"id": ..., "password": <submitted value>}` after the call; no transformation of the password occurs. | Must-Have | Low |
| F-003-RQ-004 | A request missing either field is refused by framework validation with 422, and no e-mail-format or password-strength rule is applied. Acceptance: `{"email": ...}` alone answers 422 with a `detail` array naming `password`; a syntactically invalid address such as `not-an-email` is accepted with 201. | Should-Have | Low |

**Technical specifications.**

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-003-RQ-001 | JSON body `{"email": str, "password": str}` | `201` `{"id": "<uuid4>", "email": "<as submitted>"}` | One dict insert; no index, uniqueness scan beyond key membership |
| F-003-RQ-002 | Same body for an existing address | `409` `{"detail": "email already registered"}` | Constant-time key lookup; no partial write |
| F-003-RQ-003 | Accepted body | Record `{"id", "password"}` under key `email` | Stored in the module-level `users` dict, lost on restart, unbounded growth |
| F-003-RQ-004 | Body with a missing or mistyped field | `422` with `detail` array (`loc`, `msg`, `input`) | No validation callback or database constraint is involved |

**Validation rules.**

| Requirement ID | Business rules and data validation | Security requirements | Compliance requirements |
| --- | --- | --- | --- |
| F-003-RQ-001 | The e-mail is the natural key: identity is the address, not the generated id. | Route is anonymous; registering grants no credential and no session. | None modelled; the e-mail is the only personal datum stored. |
| F-003-RQ-002 | Duplicate detection is exact string equality; case and surrounding whitespace are not normalised. | 409 discloses that an address is registered — an enumeration channel no other check offsets. | None modelled. |
| F-003-RQ-003 | Both fields are plain `str`; Pydantic 2 coerces nothing beyond string conversion. | Password is stored in clear text with no hashing, salting or rotation; no hashing library is declared in `requirements.txt`. | None modelled; no retention or erasure control exists. |
| F-003-RQ-004 | No format, length or strength constraint may be assumed by a caller. | Framework 422 body echoes the offending input value, so a caller must not send secrets in a malformed field. | None modelled. |


### 2.2.5 F-004 Credential Verification — Requirements

**Requirement details.**

| Requirement ID | Requirement and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-004-RQ-001 | A submitted pair matching a stored record answers 200 with `{"user_id", "token"}` where `token` is the literal string `token-<user_id>`. Acceptance: verified response `{"user_id": "<uuid4>", "token": "token-<same uuid4>"}`. | Must-Have | Low |
| F-004-RQ-002 | An unknown e-mail and a wrong password both answer 401 `{"detail": "invalid credentials"}` with an identical body. Acceptance: verified 401 for a wrong password against a registered address, and the same status and body for an address never registered. | Must-Have | Low |
| F-004-RQ-003 | The issued token is accepted by no other route and protects no resource: authentication has no consumer on the order service. Acceptance: a full-text search of the service finds `token` only at the issuing line; all six other routes answer identically with or without the token presented. | Should-Have | Low |

**Technical specifications.**

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-004-RQ-001 | JSON body `{"email": str, "password": str}` | `200` `{"user_id": "<uuid4>", "token": "token-<uuid4>"}` | One dict lookup and one string comparison; no session, cookie or server-side token record is created |
| F-004-RQ-002 | Body whose e-mail or password does not match | `401` `{"detail": "invalid credentials"}` | Constant work for both failure causes; no attempt counter is incremented |
| F-004-RQ-003 | Token string from a successful login | No response difference on any route | Nothing is stored, so the token has no lifetime, revocation or expiry state |

**Validation rules.**

| Requirement ID | Business rules and data validation | Security requirements | Compliance requirements |
| --- | --- | --- | --- |
| F-004-RQ-001 | The comparison is exact and case-sensitive on both fields; the body reuses the registration model, so a missing field is a 422 rather than a 401. | The token is a predictable, unsigned concatenation of a known prefix and the user id; it is not a verifiable credential. | None modelled. |
| F-004-RQ-002 | One refusal branch covers both causes, so the login route itself does not reveal which addresses exist. | Comparison uses `!=` on plain text, with no constant-time comparison, hashing, lockout, rate limit or backoff. | None modelled; failed attempts are not logged or audited. |
| F-004-RQ-003 | Any caller may present any string to any route and be served: the service has no authorization model. | Account-existence confidentiality gained at login is lost at registration, where 409 discloses the same fact. | None modelled. |


### 2.2.6 F-005 Product Catalogue Authoring — Requirements

**Requirement details.**

| Requirement ID | Requirement and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-005-RQ-001 | A valid product body answers 201 with the generated `id`, `name`, `price` and `stock`. Acceptance: `test_product_route_creates_product` asserts 201 and the echoed `name`; the response carries a `uuid4` `id` alongside the submitted values. | Must-Have | Low |
| F-005-RQ-002 | The generated identifier is the store key and is server-minted, never caller-supplied; the stored record is the model dump of the submitted fields. Acceptance: two identical bodies produce different ids; the store holds one entry per id. | Must-Have | Low |
| F-005-RQ-003 | `price` must be non-negative and `stock` must be a non-negative integer, refused with a 4xx when violated. Acceptance required: `{"price": -5, "stock": -2}` must not return 201. Current state: unsatisfied — the pinned handler applies no range constraint and verified such a request with 201, storing the negative values. | Should-Have | Low |
| F-005-RQ-004 | The route is anonymous and a body missing a field or carrying a mistyped one answers 422. Acceptance: `{"name": ..., "price": ...}` without `stock` answers 422 with a `detail` array; no `Authorization` header is required. | Should-Have | Low |

**Technical specifications.**

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-005-RQ-001 | JSON body `{"name": str, "price": float, "stock": int}` | `201` `{"id": "<uuid4>", "name", "price", "stock"}` | One dict insert; unbounded catalogue growth; insertion order preserved |
| F-005-RQ-002 | The same body; no id field is read even if supplied | Response `id` differs per call | Store is the module-level `products` dict keyed by id, lost on restart |
| F-005-RQ-003 | Body with negative `price` or `stock` | `201` today; the requirement is `4xx` | No range metadata exists on the model (`price: float`, `stock: int`) |
| F-005-RQ-004 | Body missing a field, or a non-numeric string where a number is required | `422` with `detail` array (`type`, `loc`, `msg`, `input`) | Framework validation runs before the handler, so no partial store write occurs |

**Validation rules.**

| Requirement ID | Business rules and data validation | Security requirements | Compliance requirements |
| --- | --- | --- | --- |
| F-005-RQ-001 | `name` is free text with no length or uniqueness constraint; duplicate names are permitted as separate products. | Anonymous write to the catalogue: any reachable client can add products. | None modelled; no currency, tax, supplier or licensing field exists. |
| F-005-RQ-002 | Identity is a server-minted UUID; no SKU, so a product cannot be matched to warehouse stock. | Identifier is a `uuid4`, therefore not walkable. | None modelled. |
| F-005-RQ-003 | Negative stock makes the product unorderable (F-007 answers 409) and a negative price propagates into negative order totals. | Not a security control, but a data-integrity gap that the order ledger inherits. | None modelled. |
| F-005-RQ-004 | Type coercion only: a numeric string may be coerced, while a fractional value where an integer is required is refused. | No credential, so the route cannot be scoped to an authoring role. | None modelled. |


### 2.2.7 F-006 Product Catalogue Browsing — Requirements

**Requirement details.**

| Requirement ID | Requirement and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-006-RQ-001 | `GET /products` answers 200 with an array in which every element carries the store key as `id` plus the stored `name`, `price` and `stock`; an empty catalogue answers `[]`. Acceptance: after one product creation the array holds exactly one element whose `id` equals the created id; with the store cleared it holds none and the status is still 200. | Must-Have | Low |
| F-006-RQ-002 | The route is anonymous and returns the whole collection in insertion order, with no pagination, filtering, sorting or field selection. Acceptance: two creations appear in creation order; no query parameter changes the payload. | Could-Have | Low |

**Technical specifications.**

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-006-RQ-001 | No parameters | `200` with a JSON array of `{"id", "name", "price", "stock"}` objects | O(n) over the catalogue per call; reads live `stock`, so consecutive calls can differ without any product being added |
| F-006-RQ-002 | No parameters; query strings are ignored | Same full array in dict insertion order | Response size grows without bound; no cache header, `ETag` or count field |

**Validation rules.**

| Requirement ID | Business rules and data validation | Security requirements | Compliance requirements |
| --- | --- | --- | --- |
| F-006-RQ-001 | Every element's `id` is the only value F-007 accepts as `product_id`. | Anonymous read: the entire catalogue, including stock levels, is readable by any client. | None modelled. |
| F-006-RQ-002 | No narrowing is available server-side, so a caller must filter client-side. | No rate limit or quota bounds repeated full-catalogue reads. | None modelled. |


### 2.2.8 F-007 Order Placement with Stock Decrement — Requirements

**Requirement details.**

| Requirement ID | Requirement and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-007-RQ-001 | A valid order answers 201 with `{"id", "product_id", "quantity", "total"}` where `id` is a `uuid4`. Acceptance: response carries the submitted `product_id`, `quantity` and a numeric `total`, and repeated identical submissions produce different order ids. | Must-Have | Medium |
| F-007-RQ-002 | An unknown `product_id` answers 404 `product not found` and creates no order. Acceptance: `test_order_rejects_unknown_product` asserts 404 for `product_id: "missing"`; the `orders` store remains empty. | Must-Have | Low |
| F-007-RQ-003 | A quantity of zero or less answers 400 `quantity must be positive` before any stock read. Acceptance: verified 400 for `quantity: 0`; the product's `stock` is unchanged. | Must-Have | Low |
| F-007-RQ-004 | A quantity greater than available stock answers 409 `insufficient stock` with no decrement. Acceptance: verified 409 for a product stored with `stock: -2`; a subsequent read of the catalogue shows the same `stock`. | Must-Have | Medium |
| F-007-RQ-005 | On success the product's stock is reduced by exactly the ordered quantity and the total equals the price multiplied by the quantity, rounded to two decimals. Acceptance: three units of a `19.999` product return `total: 60.0` and leave stock reduced by three; two successive orders against stock 8 leave stock 8 minus both quantities. | Must-Have | Medium |
| F-007-RQ-006 | A quantity with a fractional part answers 422 and a numeric string is coerced to an integer. Acceptance: verified 422 `int_from_float` for `1.5` and 201 with `quantity: 2` for `"2"`. | Should-Have | Low |

**Technical specifications.**

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-007-RQ-001 | JSON body `{"product_id": str, "quantity": int}` | `201` `{"id": "<uuid4>", "product_id", "quantity", "total"}` | Two store writes per success (product minus stock, new order); both in process memory |
| F-007-RQ-002 | `product_id` absent from the catalogue | `404` `{"detail": "product not found"}` | Single key lookup, constant work |
| F-007-RQ-003 | `quantity` <= 0 | `400` `{"detail": "quantity must be positive"}` | Checked after the product lookup, before any mutation |
| F-007-RQ-004 | `quantity` > `product["stock"]` | `409` `{"detail": "insufficient stock"}` | Guard reads the live stock value; no reservation is recorded, so the refusal leaves no trace |
| F-007-RQ-005 | Valid order | `201` with `total = round(price * quantity, 2)` | `float` arithmetic with banker's rounding; no currency, tax or minor-unit representation |
| F-007-RQ-006 | Non-integral or string quantity | `422` with `detail` array, or `201` after coercion | Framework-level; no handler code involved |

**Validation rules.**

| Requirement ID | Business rules and data validation | Security requirements | Compliance requirements |
| --- | --- | --- | --- |
| F-007-RQ-001 | The order records only product, quantity and total; it carries no customer, status, timestamp or address. | Route is anonymous; login tokens (F-004) are accepted but not required and grant nothing. | None modelled; no payment, invoice or tax record exists. |
| F-007-RQ-002 | Referential integrity is enforced against the catalogue only; the warehouse ledger is never consulted. | An invalid identifier discloses nothing beyond its own absence. | None modelled. |
| F-007-RQ-003 | The guard order is product, then quantity, then stock, so an unknown product reports 404 before a bad quantity reports 400. | No rate limit or per-caller quota, so failures cannot be throttled. | None modelled. |
| F-007-RQ-004 | Stock is checked against the live balance decremented by earlier orders, so sequential orders cannot oversell. | Concurrent requests can pass the same check (check-then-decrement with no lock), and a retried request places a second order. | None modelled. |
| F-007-RQ-005 | The total is computed from the price stored at order time, so a later catalogue change cannot alter a placed order. | Money is a binary float, so repeated arithmetic can accumulate representation error. | None modelled; no rounding or currency policy is declared. |
| F-007-RQ-006 | A fractional quantity is refused rather than truncated, so partial units cannot be ordered. | Validation runs before the handler, so no store is touched. | None modelled. |


### 2.2.9 F-008 Order Retrieval — Requirements

**Requirement details.**

| Requirement ID | Requirement and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-008-RQ-001 | `GET /orders/{order_id}` answers 200 with the stored order, whose body equals the one returned at creation. Acceptance: an order created through F-007 is read back with identical `id`, `product_id`, `quantity` and `total` values. | Must-Have | Low |
| F-008-RQ-002 | An identifier that is not in the store answers 404 `order not found`. Acceptance: verified 404 `{"detail": "order not found"}` for an arbitrary identifier; the store is unchanged. | Must-Have | Low |

**Technical specifications.**

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-008-RQ-001 | Path parameter `order_id` (UUID string) | `200` `{"id", "product_id", "quantity", "total"}` | One dict lookup; no join to the product or to any customer record |
| F-008-RQ-002 | Path parameter not present in `orders` | `404` `{"detail": "order not found"}` | Constant work; no distinction between malformed and unknown identifiers |

**Validation rules.**

| Requirement ID | Business rules and data validation | Security requirements | Compliance requirements |
| --- | --- | --- | --- |
| F-008-RQ-001 | Orders are write-once: no route updates, cancels, refunds or lists them, and the record carries no status or timestamp. | No ownership check: any caller holding the UUID reads the full order, and there is no "my orders" concept. | None modelled; no audit of who read the record. |
| F-008-RQ-002 | The identifier alone is the access path, so unguessability is the only protection. | The id is a `uuid4`, so it cannot be walked; that is a confidentiality measure, not an authorization one. | None modelled. |


### 2.2.10 F-009 Inventory Intake by SKU — Requirements

**Requirement details.**

| Requirement ID | Requirement and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-009-RQ-001 | A valid intake answers 201 with `{"sku", "name", "quantity", "reorderLevel"}` exactly as stored. Acceptance: `test/e2e/shipment-flow.test.js` deep-compares the body for `{sku: "SKU-1", name: "Widget", quantity: 10}` and receives `reorderLevel: 5`. | Must-Have | Low |
| F-009-RQ-002 | `reorderLevel` defaults to `5` when omitted and is stored verbatim when supplied. Acceptance: verified 201 with `reorderLevel: 2` when sent, and `5` when omitted. | Must-Have | Low |
| F-009-RQ-003 | A payload with a falsy `sku` or `name`, a non-integer `quantity`, or a negative `quantity` answers 400 `invalid inventory payload`. Acceptance: verified 400 for `quantity: -1`, `quantity: "5"` and a missing `name`; the store gains no entry. | Must-Have | Low |
| F-009-RQ-004 | A `sku` already present answers 409 `duplicate sku` and leaves the stored balance unchanged. Acceptance: verified 409 on re-submission; a subsequent `GET /inventory` shows the original quantity. | Must-Have | Low |
| F-009-RQ-005 | The route requires no credential. Acceptance: verified 201 for an intake request with no `Authorization` header, consistent with the child run book's statement that the inventory routes stay open. | Should-Have | Low |

**Technical specifications.**

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-009-RQ-001 | JSON body `{"sku", "name", "quantity", "reorderLevel"?}` | `201` with the stored item | One Map insert; ledger is process-local and unbounded |
| F-009-RQ-002 | Body omitting `reorderLevel`, or supplying any value | Stored and echoed `reorderLevel`, default `5` | No type check on `reorderLevel`: any JSON value is stored as given |
| F-009-RQ-003 | Body failing the predicate at line 81 | `400` `{"error": "invalid inventory payload"}` | Single boolean expression; the failing field is not identified in the response |
| F-009-RQ-004 | Body whose `sku` is already a Map key | `409` `{"error": "duplicate sku"}` | `Map.has` lookup; no merge or increment path |
| F-009-RQ-005 | Body with no credential headers | Same 201 as an authenticated call | No registry parse is performed, so an unset `WAREHOUSE_API_KEYS` does not affect this route |

**Validation rules.**

| Requirement ID | Business rules and data validation | Security requirements | Compliance requirements |
| --- | --- | --- | --- |
| F-009-RQ-001 | `sku` is a caller-supplied natural key with no format, length or case rule beyond being truthy. | Anonymous write into the stock ledger: any reachable client can create SKUs. | None modelled; no lot, serial, bin or valuation data. |
| F-009-RQ-002 | The threshold is inert: no code path compares `reorderLevel` with `quantity`. | Stored value is user-controlled and echoed verbatim into every later listing. | None modelled. |
| F-009-RQ-003 | Validation rejects strings for `quantity`, so a caller must send a JSON number. | The response never says which field failed, limiting payload probing. | None modelled. |
| F-009-RQ-004 | Correction is impossible in place: no update, adjustment or delete route exists, so a mis-keyed balance can only be changed by restarting the process. | Duplicate refusal prevents a second caller from overwriting an existing balance. | None modelled; no intake audit trail records who submitted stock. |
| F-009-RQ-005 | Intake is an internal operation with no identity attached. | Deliberate openness recorded in the run book; it means stock can be seeded or inflated by anything that can reach the port. | None modelled. |


### 2.2.11 F-010 Inventory Listing — Requirements

**Requirement details.**

| Requirement ID | Requirement and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-010-RQ-001 | `GET /inventory` answers 200 with an array holding every stored item, each carrying the live `quantity` after any reservation. Acceptance: the end-to-end case receives 10 units, ships 4, and asserts the single array element reads `quantity: 6`; an empty ledger answers `[]`. | Must-Have | Low |
| F-010-RQ-002 | The route is anonymous and returns the whole ledger in insertion order with no pagination, filtering, sorting or field projection. Acceptance: a request with no credential returns 200; no query parameter changes the payload. | Could-Have | Low |

**Technical specifications.**

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-010-RQ-001 | No parameters | `200` with an array of `{"sku", "name", "quantity", "reorderLevel"}` | O(n) per call over the Map; reads the same objects F-013 mutates, so a reservation is visible immediately |
| F-010-RQ-002 | No parameters; query strings ignored | Same full array | Response grows without bound; no cache header, count or `ETag`; `reorderLevel` is included even though unused |

**Validation rules.**

| Requirement ID | Business rules and data validation | Security requirements | Compliance requirements |
| --- | --- | --- | --- |
| F-010-RQ-001 | Quantities reported are available balances, not reserved-versus-on-hand splits; no shipment total is derived here. | Anonymous read of all stock levels, deliberately open per the child run book. | None modelled. |
| F-010-RQ-002 | No narrowing is available server-side, so a consumer must filter client-side. | No rate limit or quota bounds repeated reads. | None modelled. |


### 2.2.12 F-011 Bearer Credential Enforcement — Requirements

**Requirement details.**

| Requirement ID | Requirement and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-011-RQ-001 | A request must carry exactly one `Authorization` field; zero fields or two or more are refused. Acceptance: T1 (no credential) answers 401; a credential split across two `Authorization` fields is refused; the count is taken from `rawHeaders` so a repeated field cannot be silently dropped. | Must-Have | High |
| F-011-RQ-002 | The header must match the anchored pattern `^Bearer +([^\s,]+)$`, compared case-insensitively after trimming. Acceptance: T2 confirms 401 for an empty value, a bare `Bearer`, `Bearer ` with no token, `Basic <token>`, an unregistered token and the joined value `Bearer token-a, Bearer token-b`. | Must-Have | High |
| F-011-RQ-003 | The caller registry is parsed from `WAREHOUSE_API_KEYS` on every authenticated request, and an unset, empty or entry-less value yields an empty registry that refuses every request. Acceptance: T9 empties the variable mid-run, observes 401, restores it and observes 200; entries without a colon or with an empty caller id or token are skipped. | Must-Have | High |
| F-011-RQ-004 | Token comparison must be constant-time per candidate and must not throw on a length mismatch. Acceptance: byte lengths are compared before `crypto.timingSafeEqual`, and every registry entry is compared even after a match, so a refusal and a success perform the same number of comparisons. | Must-Have | High |
| F-011-RQ-005 | Every refusal cause produces the identical response 401 `{"error": "unauthorized"}`. Acceptance: T1, T2, T6 and T9 assert that exact status and body for all six refusal causes. | Must-Have | High |
| F-011-RQ-006 | On success the verified caller id is attached to the request as `req.caller` and no caller id is ever read from the request body or another header. Acceptance: T10 proves `owner`/`caller` body fields and `x-caller`/`x-user` headers neither redirect nor upgrade ownership. | Must-Have | High |

**Technical specifications.**

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-011-RQ-001 | `req.rawHeaders` name/value pairs | `401` on any count other than one; otherwise the header value is examined | Linear scan of the header list; no allocation beyond the count |
| F-011-RQ-002 | Trimmed `Authorization` value | `401` when the pattern does not match; otherwise the captured token | Anchored regex, so a joined credential is refused rather than partially parsed |
| F-011-RQ-003 | `process.env.WAREHOUSE_API_KEYS` string | A caller-id-to-token `Map`, empty for a non-string or entry-less value | Re-parsed per request: O(n) in entries with no cache to invalidate, and rotation requires a process restart |
| F-011-RQ-004 | Presented token as a UTF-8 `Buffer` | Matching caller id, or null | One `timingSafeEqual` per equal-length entry; the length gate avoids the throw that would answer 500 and disclose expected length |
| F-011-RQ-005 | Any refusal | `401` `{"error": "unauthorized"}` | No reason code, no delay, no counter, no log |
| F-011-RQ-006 | Verified registry key | `req.caller` set, handler invoked | Per-request only; nothing is stored server-side |

**Validation rules.**

| Requirement ID | Business rules and data validation | Security requirements | Compliance requirements |
| --- | --- | --- | --- |
| F-011-RQ-001 | Duplicate credential fields are a refusal, not a "use the first" case. | Prevents credential smuggling through duplicated headers on any proxy that forwards both. | None modelled; refusals are not audited. |
| F-011-RQ-002 | A token may not contain whitespace or a comma, so two credentials can never be concatenated into one accepted value. | Anchoring and exclusion of `,` close the joined-credential gap that Express's own header handling would otherwise leave. | None modelled. |
| F-011-RQ-003 | Registry entries are `callerId:token`, split at the first colon so a token may contain colons; blank and incomplete entries are dropped. | Fail-closed default: a misconfigured deployment refuses traffic rather than serving it unauthenticated. | None modelled; no key rotation, expiry or revocation mechanism beyond restarting the process. |
| F-011-RQ-004 | Comparison is exact on bytes, so tokens are case-sensitive after the scheme. | Residual signal is limited to how many registry tokens share the presented length; no token value is disclosed. | None modelled. |
| F-011-RQ-005 | One envelope for all causes, so a caller cannot distinguish malformed from unregistered credentials. | Uniform refusal prevents the credential check from becoming an oracle for registry contents. | None modelled. |
| F-011-RQ-006 | Caller identity comes only from the registry key that matched. | Header and body identity claims are ignored, closing privilege-escalation and ownership-redirection paths. | None modelled; no per-caller scope or role exists. |


### 2.2.13 F-012 Caller-Scoped Ownership and Projection — Requirements

**Requirement details.**

| Requirement ID | Requirement and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-012-RQ-001 | Every shipment stores the verified caller id as its `owner` at creation, taken from `req.caller` only. Acceptance: T10 creates a shipment with `owner: "warehouse-b"` in the body and proves caller B is still refused 404 while caller A reads it; extra `x-caller`/`x-user` headers change nothing. | Must-Have | Medium |
| F-012-RQ-002 | A record owned by another caller must be refused exactly as an unknown identifier is, on both the read and the dispatch route. Acceptance: T3 and T7 compare status and body of the foreign refusal with the unknown-identifier response, using `deepEqual` against `{"error": "shipment not found"}` before and after dispatch. | Must-Have | High |
| F-012-RQ-003 | Ownership must be decided before the shipment's state is examined, so a non-owner never receives a 409. Acceptance: T7 dispatches as the owner, then dispatches and reads as a non-owner and asserts neither answer is a 409 and both match the unknown-identifier body. | Must-Have | High |
| F-012-RQ-004 | Response bodies are built by a single projection that omits `owner` and emits exactly `id`, `sku`, `quantity`, `destination`, `status`, plus `carrier` when defined. Acceptance: T4 asserts the sorted key set equals those five fields; T3 and T6 assert the dispatched body adds only `carrier`; the end-to-end case asserts `"owner" in shipment === false`. | Must-Have | Medium |

**Technical specifications.**

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-012-RQ-001 | `req.caller` from F-011 | Stored record gains `owner` | Stored field only; never serialised to a response |
| F-012-RQ-002 | Path identifier plus verified caller | `404` `{"error": "shipment not found"}` for both foreign and unknown | Single Map lookup then one string comparison; identical work on both paths |
| F-012-RQ-003 | Same, against a record whose `status` is `dispatched` | `404` rather than `409` | No mutation on the refusal path, so the record stays dispatchable by its owner |
| F-012-RQ-004 | Stored shipment record | Object with five keys, plus `carrier` once set | One construction site (`publicShipment`), so a new internal field is invisible until added there |

**Validation rules.**

| Requirement ID | Business rules and data validation | Security requirements | Compliance requirements |
| --- | --- | --- | --- |
| F-012-RQ-001 | A shipment is bound permanently to its creating caller; there is no transfer, sharing or administrative override. | Closes body-based and header-based ownership spoofing. | None modelled. |
| F-012-RQ-002 | "Not yours" and "not found" are one answer; clients must not expect a 403. | Prevents the route from being used as an existence oracle for other callers' shipments. | None modelled. |
| F-012-RQ-003 | Guard order is a security property: ownership first, state second. | Prevents state disclosure (created versus already dispatched) to a non-owner. | None modelled. |
| F-012-RQ-004 | The projection is the only place a response body is assembled. | Internal attribution never leaves the process, so an integration cannot leak or rely on it. | None modelled. |


### 2.2.14 F-013 Shipment Creation with Reservation — Requirements

**Requirement details.**

| Requirement ID | Requirement and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-013-RQ-001 | The route requires a valid bearer credential and answers 401 before any body is examined. Acceptance: T1 and T6 assert 401 `{"error": "unauthorized"}` for an unauthenticated create; the guard is mounted as the route's second argument. | Must-Have | Medium |
| F-013-RQ-002 | A successful creation answers 201 with the projection and an identifier of the form `SHP-<uuid v4>` and `status: "created"`. Acceptance: the end-to-end case matches the id against the v4 pattern and asserts status `created`; T5 asserts two successive ids are non-equal, non-sequential and never match `^SHP-\d+$`. | Must-Have | Medium |
| F-013-RQ-003 | An unknown SKU answers 404 `sku not found` and creates nothing. Acceptance: a request for a never-received SKU returns 404; a bodiless request returns the same 404 because the SKU resolves as absent. | Must-Have | Low |
| F-013-RQ-004 | A quantity that is not a positive integer answers 400 `quantity must be positive`. Acceptance: verified 400 for `quantity: 1.5`, for zero and for a negative value; no shipment is stored. | Must-Have | Low |
| F-013-RQ-005 | A quantity greater than the available balance answers 409 `insufficient inventory` and does not decrement. Acceptance: the ledger still reports the original quantity after the refusal, and the shipment store gains no record. | Must-Have | Medium |
| F-013-RQ-006 | On success the item's `quantity` is reduced by exactly the reserved amount in place, and the shipment stores `sku`, `quantity`, `destination` and the owner from the credential. Acceptance: the end-to-end case receives 10, ships 4, and `GET /inventory` then reports 6; the created body contains no `owner`. | Must-Have | Medium |

**Technical specifications.**

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-013-RQ-001 | Optional body plus credential headers | `401` `{"error": "unauthorized"}` when the credential fails | Credential check runs before body fields are read |
| F-013-RQ-002 | JSON body `{"sku", "quantity", "destination"}` | `201` `{"id", "sku", "quantity", "destination", "status": "created"}` | One Map insert into `shipments`, keyed by the generated id |
| F-013-RQ-003 | Body whose `sku` is not a Map key, or no body at all | `404` `{"error": "sku not found"}` | Single lookup; checked before the quantity guard |
| F-013-RQ-004 | Body with a non-positive or non-integer `quantity` | `400` `{"error": "quantity must be positive"}` | `Number.isInteger` plus a sign check; strings are refused |
| F-013-RQ-005 | Body exceeding the balance | `409` `{"error": "insufficient inventory"}` | Comparison against the live balance; the decrement is skipped |
| F-013-RQ-006 | Valid body for a stocked SKU | `201` projection; ledger mutated | Check, decrement and insert all occur in one synchronous handler turn, so no second request interleaves within a process |

**Validation rules.**

| Requirement ID | Business rules and data validation | Security requirements | Compliance requirements |
| --- | --- | --- | --- |
| F-013-RQ-001 | Unauthenticated callers cannot create shipments even for SKUs they can read anonymously. | Credential required; identity comes from F-011, never from the payload. | None modelled. |
| F-013-RQ-002 | The identifier is random and prefixed, replacing a walkable sequential scheme; `status` starts at `created`. | An unpredictable identifier prevents enumeration through F-014. | None modelled. |
| F-013-RQ-003 | Only SKUs received through F-009 can be shipped. | The 404 does not distinguish "never received" from "removed", because nothing can be removed. | None modelled. |
| F-013-RQ-004 | Fractional quantities are refused, so partial units cannot be reserved. | Validation order is credential, SKU, quantity, stock, so failures disclose progressively less. | None modelled. |
| F-013-RQ-005 | The refusal leaves the balance intact, so a caller can retry with a corrected quantity. | No reservation record survives a refusal, so nothing can be probed about stock from an error body. | None modelled. |
| F-013-RQ-006 | `destination` is free text, stored verbatim, never validated and not required. | Body fields other than `sku`, `quantity` and `destination` are ignored entirely — including `owner`. | None modelled; no address, carrier manifest or customs data is captured. |


### 2.2.15 F-014 Shipment Retrieval — Requirements

**Requirement details.**

| Requirement ID | Requirement and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-014-RQ-001 | The owning caller receives 200 with the projection in either state — `created`, or `dispatched` with `carrier`. Acceptance: T3 reads a dispatched record as its owner and deep-compares `{id, sku, quantity, destination, status: "dispatched", carrier: "standard"}`; T4 reads a created record and asserts exactly five keys. | Must-Have | Medium |
| F-014-RQ-002 | A credential is required and an unknown identifier, a foreign record and an encoded or trailing-slash variant are all resolved behind that check, with foreign and unknown answering identically. Acceptance: T8 confirms 401 without a credential for the raw id, a `%2D`-encoded id, a first-character `%53`-encoded id and a trailing-slash form; T3 and T7 compare foreign and unknown 404 bodies. | Must-Have | Medium |

**Technical specifications.**

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-014-RQ-001 | Path parameter `id` and a valid credential | `200` with the public projection | Single Map lookup plus one ownership comparison; no mutation |
| F-014-RQ-002 | Path parameter with any encoding or an extra segment, with or without a credential | `401`, `404` `{"error": "shipment not found"}`, or Express's default HTML 404 for an unmatched route | Percent-encoded and trailing-slash forms decode to the same parameter under non-strict routing; an extra segment matches no route |

**Validation rules.**

| Requirement ID | Business rules and data validation | Security requirements | Compliance requirements |
| --- | --- | --- | --- |
| F-014-RQ-001 | The identifier is the whole lookup key: no listing, filter or discovery route exists. | The owner sees only public fields; `owner` is never emitted. | None modelled; reads are not audited. |
| F-014-RQ-002 | 404 must be read as "not found or not yours"; there is no distinguishable 403. | Uniformity keeps the route from confirming that another caller's shipment exists. | None modelled. |


### 2.2.16 F-015 Shipment Dispatch — Requirements

**Requirement details.**

| Requirement ID | Requirement and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-015-RQ-001 | The owning caller dispatching a `created` shipment receives 200 with `status: "dispatched"` and a carrier, defaulting to `standard` when the body supplies none. Acceptance: T6 dispatches without a carrier body and deep-compares `carrier: "standard"`; the end-to-end case asserts the same default. | Must-Have | Medium |
| F-015-RQ-002 | A second dispatch of the same shipment by its owner answers 409 `shipment cannot be dispatched`. Acceptance: verified 409 on the second call; the record remains `dispatched` with its original carrier. | Must-Have | Low |
| F-015-RQ-003 | A refused dispatch leaves the record untouched and still dispatchable by its owner. Acceptance: T6 dispatches as a non-owner, receives 404, then reads as the owner and asserts the status is still `created`. | Must-Have | Medium |
| F-015-RQ-004 | `carrier` is stored verbatim whenever it is truthy and is not type- or value-validated. Acceptance: a verified dispatch sending `{"carrier": 123}` stored and echoed the number; an empty string or absent field falls back to `standard`. | Should-Have | Low |

**Technical specifications.**

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-015-RQ-001 | Path parameter `id`, valid credential, optional JSON body `{"carrier"}` | `200` with `status: "dispatched"` and `carrier` | In-place mutation of the stored Map entry; no new record, no timestamp |
| F-015-RQ-002 | Same route on a non-`created` record, as its owner | `409` `{"error": "shipment cannot be dispatched"}` | State guard runs after the ownership guard |
| F-015-RQ-003 | Same route as a non-owner | `404` `{"error": "shipment not found"}` with no mutation | Ownership comparison precedes the state check, so no state is disclosed |
| F-015-RQ-004 | Body carrying a `carrier` value of any JSON type | Stored value echoed in the projection | No length, type or allow-list check; no carrier integration is called |

**Validation rules.**

| Requirement ID | Business rules and data validation | Security requirements | Compliance requirements |
| --- | --- | --- | --- |
| F-015-RQ-001 | The transition is one-way: nothing re-opens, reverses or deletes a dispatched shipment. | Ownership comes from the credential; the body cannot redirect it. | None modelled; no dispatch time or dispatch user is recorded beyond `owner`. |
| F-015-RQ-002 | Exactly one dispatch per shipment, enforced by state rather than by an idempotency key. | The 409 is available only to the owner, since ownership is checked first. | None modelled. |
| F-015-RQ-003 | A failure path must not consume the transition. | Prevents a non-owner from spending another caller's shipment by triggering an error. | None modelled. |
| F-015-RQ-004 | Carrier is descriptive free text with no reference data behind it. | User-controlled value is stored and later returned to the owner unchanged. | None modelled; no tracking number, proof of delivery or customs reference exists. |


### 2.2.17 F-016 Automated Verification Suite — Requirements

**Requirement details.**

| Requirement ID | Requirement and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-016-RQ-001 | The order service's four `TestClient` cases pass and are isolated from one another by clearing the shared stores. Acceptance: `pytest -q` from `services/customer-orders-api` reports 4 passed; `setup_function` clears `users`, `products` and `orders` before each test. | Must-Have | Low |
| F-016-RQ-002 | The warehouse service's twelve cases pass, including the ten-case T1-T10 authorization oracle and the single end-to-end journey. Acceptance: `npm test` from `services/warehouse-catalogue-api` reports 12 passing tests and 0 failures. | Must-Have | High |
| F-016-RQ-003 | The end-to-end case drives a separately spawned process over loopback with explicit bounds and reports a cause when it fails. Acceptance: the harness spawns `src/index.js` on a reserved port with `PORT` and `WAREHOUSE_API_KEYS`, drains both pipes, distinguishes exit codes from signals, and bounds readiness at 10 s (2 s per attempt, 100 ms polling), each request at 5 s and the test at 60 s. | Should-Have | High |
| F-016-RQ-004 | Both suites use only framework-provided tooling and need no external service. Acceptance: the only imports are pytest, `fastapi.testclient` and Node built-ins (`node:test`, `node:assert/strict`, `node:net`, `node:path`, `node:child_process`); no fixture file, mock server or network endpoint outside loopback is used. | Could-Have | Medium |

**Technical specifications.**

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-016-RQ-001 | `pytest -q` in the service directory | Exit status 0 with `4 passed` | In-process ASGI calls; no socket or fixture file |
| F-016-RQ-002 | `npm test` in the service directory | Exit status 0 with `# pass 12`, `# fail 0` | Two suites bind ephemeral in-process listeners, the third spawns a child process |
| F-016-RQ-003 | The entry point, a reserved port and a credential registry | Structured failure text carrying the last health attempt, exit code or signal | 10 s readiness, 5 s per request, 5 s shutdown escalation, 60 s backstop |
| F-016-RQ-004 | Node 22 built-in runner; pytest 8.3.4 with httpx 0.28.1 | Same results with no third-party test dependency installed | Test-only dependencies are declared in the same `requirements.txt` as runtime pins |

**Validation rules.**

| Requirement ID | Business rules and data validation | Security requirements | Compliance requirements |
| --- | --- | --- | --- |
| F-016-RQ-001 | Coverage is deliberately partial: invalid login, duplicate registration, stock decrement and computed totals are unasserted, as the order service run book states. | No credential behaviour is exercised on the order service because none exists. | None modelled; both run books publish their own gaps. |
| F-016-RQ-002 | State isolation differs by tier: the Node suites seed a distinct SKU per test because the required app holds module-level Maps. | T1-T10 are the regression net for F-011 and F-012 and must fail if either guard is weakened. | None modelled. |
| F-016-RQ-003 | Assertions must be on status, body and arithmetic, not on timing. | The harness proves a real bootstrap, so a listener or signal defect cannot hide behind an in-process test. | None modelled. |
| F-016-RQ-004 | Duplicate SKU, insufficient inventory and repeated dispatch by the owner remain unasserted, as the warehouse run book states. | No secret is committed: test tokens are literal values such as `token-a`, supplied per process. | None modelled. |


### 2.2.18 F-017 Environment-Driven Process Bootstrap — Requirements

**Requirement details.**

| Requirement ID | Requirement and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-017-RQ-001 | The warehouse service must serve traffic when started through `src/index.js`, binding `PORT` and defaulting to `3000`, and print one startup line naming the configured port. Acceptance: the end-to-end harness spawns that entry point with an explicit `PORT`, receives a 200 from `GET /health`, and observes `warehouse API listening on <port>` on the child's stdout. | Must-Have | Low |
| F-017-RQ-002 | Each service must start from the command its own run book documents: `npm start` for the warehouse service and `uvicorn app.main:app --host 127.0.0.1 --port 8000` for the order service. Acceptance required: `npm start` serves `GET /health`. Current state: unsatisfied — the `start` script runs `node src/server.js`, which exports the app and never calls `listen`, so a verified `npm start` exited with code 0 without binding a port. | Should-Have | Low |
| F-017-RQ-003 | Configuration must come from the environment or the command line only — no configuration file — and an invalid `PORT` must not silently change the transport. Acceptance required: a non-numeric `PORT` must fail fast. Current state: unsatisfied — the value is passed to `app.listen` unchecked, and a verified non-numeric value bound a Unix socket path instead of a TCP port. | Should-Have | Low |

**Technical specifications.**

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-017-RQ-001 | Environment `PORT` (default `3000`) | Listening socket plus one `console.log` line | No host argument, so the runtime default address is used; no cluster, worker or graceful-shutdown logic |
| F-017-RQ-002 | `npm start`; `uvicorn app.main:app --host 127.0.0.1 --port 8000` | A served HTTP surface | `package.json` `start` points at the app module rather than the bootstrap; the Python run book names the ASGI app object directly |
| F-017-RQ-003 | `PORT` and `WAREHOUSE_API_KEYS` values | Bound endpoint; credential registry for F-011 | Registry read per request from an environment fixed at spawn, so rotation needs a restart |

**Validation rules.**

| Requirement ID | Business rules and data validation | Security requirements | Compliance requirements |
| --- | --- | --- | --- |
| F-017-RQ-001 | The startup banner reports the configured value, not the bound one, so `PORT=0` cannot be used to discover an ephemeral port. | Binds the runtime default address because no host is passed, so reachability depends on the environment rather than on the code. | None modelled. |
| F-017-RQ-002 | A run book that does not serve traffic invalidates any deployment step built on it. | No signal handler is installed, so `SIGTERM` ends the process and releases the port — the property the harness shutdown path relies on. | None modelled. |
| F-017-RQ-003 | Configuration is entirely external, so the same artefact serves any port. | `WAREHOUSE_API_KEYS` arrives as a plain environment value, never from a vault or secret store. | None modelled; no audit of configuration changes. |


## 2.3 Feature Relationships

Relationships below are the ones the pinned code actually exhibits: data dependencies through a shared store key, guard dependencies through a middleware mounted on a route, operational dependencies through an environment value, and verification dependencies through a test that exercises a feature. No dependency is inferred from domain naming, and the links the two services do not have are recorded in 2.3.5 rather than omitted.

### 2.3.1 Feature Dependency Map

```mermaid
flowchart TB
    F001["F-001 Pinned Submodule Composition"]

    subgraph OrdersBranch["Customer Orders API"]
        F003["F-003 Account Registration"]
        F004["F-004 Credential Verification"]
        F005["F-005 Catalogue Authoring"]
        F006["F-006 Catalogue Browsing"]
        F007["F-007 Order Placement"]
        F008["F-008 Order Retrieval"]
    end

    subgraph WarehouseBranch["Warehouse Catalogue API"]
        F009["F-009 Inventory Intake"]
        F010["F-010 Inventory Listing"]
        F011["F-011 Credential Enforcement"]
        F012["F-012 Ownership and Projection"]
        F013["F-013 Shipment Creation"]
        F014["F-014 Shipment Retrieval"]
        F015["F-015 Shipment Dispatch"]
    end

    subgraph CrossCutting["Platform and Verification"]
        F002["F-002 Liveness Probe"]
        F016["F-016 Verification Suite"]
        F017["F-017 Process Bootstrap"]
    end

    F001 --> F002
    F003 --> F004
    F005 --> F006
    F005 --> F007
    F006 --> F007
    F007 --> F008
    F009 --> F010
    F009 --> F013
    F011 --> F012
    F011 --> F013
    F012 --> F013
    F011 --> F014
    F012 --> F014
    F013 --> F014
    F011 --> F015
    F012 --> F015
    F013 --> F015
    F015 --> F014
    F017 --> F011
    F017 --> F016
    F002 --> F016
```

| Feature | Depends on | Consumed by |
| --- | --- | --- |
| F-001 Pinned Submodule Composition | None | F-002 to F-017 — every other feature lives in a child tree this feature pins |
| F-002 Service Liveness Probe | None | F-016 (contract case in both suites; readiness gate for the spawned-process journey) |
| F-003 Account Registration | None | F-004 — login reads the record registration writes |
| F-004 Credential Verification | F-003 | None in code: the issued token is accepted by no route |
| F-005 Product Catalogue Authoring | None | F-006, F-007 — supplies `product_id`, `price` and `stock` |
| F-006 Product Catalogue Browsing | F-005 | F-007 — supplies the identifier a caller orders with, by convention rather than by code |
| F-007 Order Placement with Stock Decrement | F-005, F-006 | F-008 — sole producer of order records |
| F-008 Order Retrieval | F-007 | None |
| F-009 Inventory Intake by SKU | None | F-010, F-013 — supplies the SKU and the balance both read |
| F-010 Inventory Listing | F-009; reports the balance F-013 mutates | F-016 (end-to-end arithmetic assertion) |
| F-011 Bearer Credential Enforcement | None technically; requires `WAREHOUSE_API_KEYS` operationally (F-017) | F-012, F-013, F-014, F-015 — mounted as the guard on all three shipment routes |
| F-012 Caller-Scoped Ownership and Projection | F-011 (verified caller id) | F-013, F-014, F-015 — owner assignment and every response body |
| F-013 Shipment Creation with Reservation | F-009, F-011, F-012 | F-014, F-015, F-016 |
| F-014 Shipment Retrieval | F-013, F-011, F-012 | None |
| F-015 Shipment Dispatch | F-013, F-011, F-012 | F-014 (state it reports), F-016 |
| F-016 Automated Verification Suite | F-002 to F-015; F-017 for the spawned-process tier | None |
| F-017 Environment-Driven Process Bootstrap | None; supplies configuration to F-011 | F-011 (`WAREHOUSE_API_KEYS`), F-016 (end-to-end entry point) |


### 2.3.2 Integration Points

| Integration point | Features | Contract | Evidence |
| --- | --- | --- | --- |
| Client application → Customer Orders API | F-002 to F-008 | JSON over HTTP on the seven routes; no credential, no session, no version header; errors use `{"detail": ...}` (422 for body validation) | `app/main.py` lines 8-73 |
| Warehouse caller → shipment routes | F-011 to F-015 | `Authorization: Bearer <token>` matching a `callerId:token` entry in `WAREHOUSE_API_KEYS`; exactly one credential field; 401 `{"error":"unauthorized"}` on any refusal; 404 for both unknown and foreign shipments | `src/server.js` lines 34-61, 92-128 |
| Warehouse system → open inventory routes | F-009, F-010 | JSON over HTTP with no credential; `POST /inventory` seeds a SKU, `GET /inventory` reports balances | `src/server.js` lines 79-90 |
| Probe consumer → both services | F-002 | `GET /health` → 200 `{"status":"ok"}`; the end-to-end harness uses the first 200 as its readiness signal | `app/main.py` lines 21-23; `src/server.js` line 77; `test/e2e/shipment-flow.test.js` lines 87-104 |
| Process environment → runtime | F-011, F-017 | `PORT` selects the listening port; `WAREHOUSE_API_KEYS` supplies the caller registry and is re-read per authenticated request | `src/index.js` lines 2-3; `src/server.js` line 53 |
| Test harness → warehouse process | F-016, F-017 | Child spawned from `src/index.js` with `PORT` and `WAREHOUSE_API_KEYS`; stdout and stderr drained into one diagnosable buffer; `SIGTERM` then `SIGKILL` after 5 s | `test/e2e/shipment-flow.test.js` lines 28-137 |
| Generated API description → client developers | F-002 to F-008 | FastAPI mounts Swagger UI at `/docs` and the schema at `/openapi.json` because the app is constructed with no arguments that disable them; verified 200 for both, schema declaring `openapi: 3.1.0` and title `Customer Orders API` | `app/main.py` line 5 |
| Git remote → parent tree | F-001 | Two HTTPS submodule URLs; `git submodule update --init` materialises the pinned commits | `.gitmodules` lines 1-6 |

**Contract asymmetries that matter to an integrator.** The two services disagree on three surfaces: the error envelope (`detail` versus `error`), the identifier vocabulary (`product_id` versus `sku`), and identity enforcement (none versus bearer token). A client written for one service cannot be reused unchanged against the other, and no adapter exists in the checkout.


### 2.3.3 Shared Components

No shared module, package, workspace manifest or lockfile exists in the checkout: `services/` holds two folders and nothing else, and neither source tree imports anything from the other. What the features do share is a set of conventions, each implemented twice in different languages.

| Shared component or convention | Instances | Nature of sharing | Evidence |
| --- | --- | --- | --- |
| Liveness contract | `GET /health` on both hosts | Byte-identical body `{"status":"ok"}`, duplicated rather than defined once | `app/main.py` lines 21-23; `src/server.js` line 77 |
| JSON request/response transport | Both services | Framework body parsing and JSON serialisation; no schema registry, no versioning header | `app/main.py` lines 8-19; `src/server.js` line 4 |
| Random identifier convention | `uuid4()` for users, products, orders; `SHP-` + `crypto.randomUUID()` for shipments | Same non-guessable identity strategy, two implementations, no shared validator | `app/main.py` lines 29, 42, 60; `src/server.js` line 101 |
| In-memory store pattern | Three dicts; two Maps | Process-local state created at import/require, unshared between processes, lost on restart | `app/main.py` line 6; `src/server.js` lines 6-7 |
| Framework-native validation | Pydantic 2 models; inline predicates in each handler | Validation is delegated to the stack rather than to a shared validation layer | `app/main.py` lines 8-19; `src/server.js` lines 81, 96 |
| Error envelope convention | `{"detail": ...}`; `{"error": ...}` | Same intent, different shape — the one convention the two services implement incompatibly | `app/main.py` lines 28-72; `src/server.js` lines 42-124 |
| Framework-only test tooling | pytest with `TestClient`; `node --test` | No third-party test, mocking or process library in either service | `tests/test_routes.py`; `test/` tree |
| Single-manifest dependency declaration | `requirements.txt`; `package.json` | Every direct dependency exact-pinned; no lockfile in either service | `requirements.txt` lines 1-4; `package.json` lines 5-7 |
| Ephemeral-listener test harness | `TestClient` in process; `app.listen(0)` plus `fetch` | Same technique of binding an ephemeral loopback port and releasing it in a `finally` | `tests/test_routes.py` line 4; `test/routes.test.js` lines 8-16; `test/security.test.js` lines 26-34 |


### 2.3.4 Common Services

Every capability that both services need is supplied separately by each stack. Only liveness is implemented identically on both sides.

| Common capability | Customer Orders API | Warehouse Catalogue API |
| --- | --- | --- |
| Request validation | Three Pydantic 2 models with type annotations only | Inline predicates per handler: `!sku \|\| !name \|\| !Number.isInteger(quantity) \|\| quantity < 0` (line 81); `!Number.isInteger(quantity) \|\| quantity <= 0` (line 96) |
| Identity and access control | None: no dependency, middleware or security construct; login issues a token nothing consumes | `authenticate` middleware on three routes, registry parsed per request, `timingSafeEqual` comparison, owner recorded from the verified caller |
| Response shaping | Handlers return dicts or lists directly, including the whole stored record | Single `publicShipment` projection per resource family (`src/server.js` lines 65-75) |
| Identifier minting | `uuid.uuid4()` per user, product and order | `crypto.randomUUID()` behind an `SHP-` prefix |
| State storage | Three module-level dicts created at import | Two module-level Maps created at require time |
| Process bootstrap | `uvicorn app.main:app --host 127.0.0.1 --port 8000` from the run book; the app object is constructed at import | `src/index.js`: `PORT` default `3000`, `app.listen(port)`, one startup log line |
| Configuration source | Command line only; nothing is read from the environment | Environment: `PORT`, `WAREHOUSE_API_KEYS` |
| Observability | None — no log, metric or trace statement anywhere in `app/` | One `console.log` at startup; no request, refusal or error logging |
| Machine-readable API description | Served automatically by FastAPI at `/docs` and `/openapi.json` | None; the contract exists only in `README.md` and the code |
| Test execution | `pytest -q`, one module, four cases | `npm test` → `node --test`, three files, twelve cases |


### 2.3.5 Absent Relationships

The absence of a link is a product property here, not an omission in the documentation: each row below is verifiable by searching the two source trees.

| Absent relationship | Evidence of absence | Consequence for the product |
| --- | --- | --- |
| Order service → warehouse service | Neither source tree performs an outbound HTTP call; no handler names the other service, its routes or its vocabulary | A placed order never reserves, triggers or observes a shipment (F-007 and F-013 are independent) |
| `product_id` ↔ `sku` mapping | `ProductRequest` carries `name`, `price`, `stock` only; the inventory item carries `sku`, `name`, `quantity`, `reorderLevel`; no field, route or table joins them | The catalogue and the stock ledger cannot be reconciled, so the same physical item exists twice under two identifiers |
| Order stock ↔ inventory quantity | `app/main.py` line 59 decrements the product's `stock`; `src/server.js` line 100 decrements the item's `quantity` | Each half oversells independently: stock can be sold that the warehouse has already shipped, and shipped that no order reserved |
| Customer identity → warehouse caller identity | Login issues `token-<user_id>` (`app/main.py` line 38`); the warehouse expects `callerId:token` pairs from an environment variable; the two formats share no secret or issuer | A registered customer cannot present its identity to the warehouse, and a warehouse caller has no customer record |
| Order → shipment reference | The shipment record is `{id, sku, quantity, destination, status, owner}` (`src/server.js` line 102) with no order field; the order is `{id, product_id, quantity, total}` with no shipment field | A shipment cannot be traced to the order it fulfils, so partial or split fulfilment is unrecordable |
| Registration e-mail → order ownership | `OrderRequest` carries `product_id` and `quantity` only; the order record has no customer field | Orders belong to nobody, so no per-customer order history is possible even within the order service |
| Access control on nine of thirteen handlers | `main.py` contains no security construct; the warehouse `authenticate` is mounted only at lines 92, 107 and 117 | Catalogue authoring, order placement and both inventory routes are open to any reachable client |
| Shipment listing or search | Only `GET /shipments/:id` exists; no route enumerates the `shipments` Map | Shipments are discoverable only by an identifier the creator retained |
| Carrier network integration | `carrier` is free text stored verbatim; no outbound call, tracking number or manifest exists | Dispatch is a status change only; nothing leaves the process |
| Payment, pricing rule or tax service | No field, route, dependency or configuration mentions money beyond `price` and `total` | Totals are arithmetic on a binary float with no currency, tax or settlement meaning |


## 2.4 Implementation Considerations

The considerations that constrain how each feature can be built, run and changed are recorded once, in five registers, and mapped to the features they bind. A reader looking for "the constraints on F-013" should therefore read the mapping table in 2.4.1 and then the rows it names, rather than expect a repeated block under each feature.

### 2.4.1 Register Conventions

| Register | Prefix | What a row records | Section |
| --- | --- | --- | --- |
| Technical constraints | `TC-` | A fixed property of the stack, the manifests or the runtime that a change must respect | 2.4.2 |
| Performance requirements | `PR-` | A measurable timing or cost requirement, or an explicit statement that none exists | 2.4.3 |
| Scalability considerations | `SC-` | A limit on concurrent use, data volume or horizontal deployment | 2.4.4 |
| Security implications | `SI-` | An enforced control, a residual exposure, or an absent control that a change would have to add | 2.4.5 |
| Maintenance requirements | `MR-` | Work needed to keep the product correct, documented and verifiable | 2.4.6 |

**Feature to constraint, security and maintenance mapping.**

| Feature ID | Technical constraints | Security implications | Maintenance requirements |
| --- | --- | --- | --- |
| F-001 Pinned Submodule Composition | — | — | MR-003, MR-007 |
| F-002 Service Liveness Probe | TC-012 | SI-006 | MR-004 |
| F-003 Account Registration | TC-003, TC-005, TC-010 | SI-007 | MR-005 |
| F-004 Credential Verification | TC-005 | SI-007, SI-008 | MR-005 |
| F-005 Product Catalogue Authoring | TC-004, TC-010 | SI-005, SI-006 | MR-005 |
| F-006 Product Catalogue Browsing | TC-003 | SI-006 | MR-004 |
| F-007 Order Placement with Stock Decrement | TC-004, TC-010 | SI-005, SI-006 | MR-001 |
| F-008 Order Retrieval | TC-003 | SI-006 | MR-001 |
| F-009 Inventory Intake by SKU | TC-003, TC-009 | SI-006 | MR-001 |
| F-010 Inventory Listing | TC-003 | SI-006 | MR-001 |
| F-011 Bearer Credential Enforcement | TC-006 | SI-001, SI-002, SI-008, SI-009 | MR-004 |
| F-012 Caller-Scoped Ownership and Projection | TC-003 | SI-003, SI-004, SI-010 | MR-005 |
| F-013 Shipment Creation with Reservation | TC-004, TC-009 | SI-005, SI-010 | MR-001 |
| F-014 Shipment Retrieval | TC-013 | SI-003 | MR-005 |
| F-015 Shipment Dispatch | TC-009, TC-014 | SI-003, SI-010 | MR-001 |
| F-016 Automated Verification Suite | TC-001, TC-002, TC-007 | SI-009 | MR-001, MR-006 |
| F-017 Environment-Driven Process Bootstrap | TC-006, TC-007, TC-008, TC-012 | SI-009 | MR-002 |

**Feature to performance and scalability mapping.**

| Feature ID | Performance requirements | Scalability considerations |
| --- | --- | --- |
| F-001 Pinned Submodule Composition | — | — |
| F-002 Service Liveness Probe | PR-001, PR-004 | SC-004 |
| F-003 Account Registration | PR-004 | SC-001, SC-002 |
| F-004 Credential Verification | PR-004 | SC-001, SC-002 |
| F-005 Product Catalogue Authoring | PR-004 | SC-002 |
| F-006 Product Catalogue Browsing | PR-005 | SC-002 |
| F-007 Order Placement with Stock Decrement | PR-004 | SC-003 |
| F-008 Order Retrieval | PR-004 | SC-002 |
| F-009 Inventory Intake by SKU | PR-004 | SC-002, SC-005 |
| F-010 Inventory Listing | PR-005 | SC-002 |
| F-011 Bearer Credential Enforcement | PR-007 | SC-004 |
| F-012 Caller-Scoped Ownership and Projection | PR-004 | SC-001 |
| F-013 Shipment Creation with Reservation | PR-002, PR-004 | SC-003, SC-005 |
| F-014 Shipment Retrieval | PR-002, PR-004 | SC-001 |
| F-015 Shipment Dispatch | PR-002, PR-004 | SC-001 |
| F-016 Automated Verification Suite | PR-001, PR-002, PR-003 | SC-004 |
| F-017 Environment-Driven Process Bootstrap | PR-004, PR-006 | SC-004 |


### 2.4.2 Technical Constraints

| ID | Applies to | Constraint | Evidence |
| --- | --- | --- | --- |
| TC-001 | F-002 to F-008, F-016 | The order service runs on Python with four exact pip pins and no lockfile, so transitive versions are resolved at install time. A clean install of the declared pins resolved Starlette 0.41.3, Pydantic 2.14.4, pydantic-core 2.50.5, AnyIO 4.16.0, Click 8.5.1 and h11 0.16.0. | `requirements.txt` lines 1-4 |
| TC-002 | F-009 to F-016 | The warehouse service is plain CommonJS: `package.json` declares no `type`, `main`, `module`, `exports` or `engines` field, one runtime dependency (`express` at `4.21.2`) and an empty `devDependencies`, with no lockfile in the service folder. | `package.json` lines 1-8 |
| TC-003 | F-003 to F-015 | No persistence layer of any kind: no driver, ORM, migration, seed script or file store appears in either manifest, and all state lives in module-level dictionaries and Maps created at import or require time. | `app/main.py` line 6; `src/server.js` lines 6-7 |
| TC-004 | F-005, F-007, F-009, F-013 | Two disjoint identifier spaces exist for the same physical item: the order service keys products by a server-minted UUID, the warehouse keys stock by an operator-supplied `sku`, and no field, route or table maps one to the other. | `app/main.py` lines 40-44; `src/server.js` lines 79-88 |
| TC-005 | F-003, F-004, F-007 | The order service has no credential model: no dependency, middleware or security construct exists, and the `token-<user_id>` issued at login is consumed by nothing. | `app/main.py` lines 33-38; no other `token` reference in the service |
| TC-006 | F-011, F-017 | The warehouse caller registry comes from `WAREHOUSE_API_KEYS`, read per request from an environment fixed when the process was spawned, so adding, rotating or removing a token requires a restart. | `src/server.js` lines 12-28, 53 |
| TC-007 | F-016, F-017 | `package.json`'s `start` script runs `node src/server.js`, which exports the app and never calls `listen`; the only listener is `src/index.js` line 3. Following the run book's `npm start` therefore serves nothing, which is why the end-to-end suite spawns `src/index.js`. | `package.json` line 5; `src/server.js` line 130; `src/index.js` lines 1-3 |
| TC-008 | F-017 | `PORT` is passed to `app.listen` without validation, so a non-numeric value is treated as a socket path rather than a TCP port; a verified `listen('notaport')` reported address `notaport`. | `src/index.js` lines 2-3 |
| TC-009 | F-009, F-013, F-015 | Bodies are parsed by `express.json()` with framework defaults: JSON only, no schema, no size or field configuration in this repository, and a bodiless request reaches the handler as an empty object. | `src/server.js` line 4 |
| TC-010 | F-003, F-005, F-007 | FastAPI and Pydantic define the failure contract: a missing or ill-typed body field produces 422 with a `detail` array before the handler runs, and `price` and `total` are binary floats with no currency or minor-unit type. | `app/main.py` lines 8-19, 65 |
| TC-011 | F-002 to F-015 | No transport security or cross-origin configuration exists in either service: no TLS, CORS, cookie, session, CSRF or rate-limit setup appears in any source file. | `app/main.py`; `src/server.js` (full files) |
| TC-012 | F-002, F-011, F-017 | Observability is one statement: the startup `console.log` in `src/index.js` line 3. Neither service logs requests, refusals, errors or timings. | `src/index.js` line 3 |
| TC-013 | F-014 | Shipments are reachable only by identifier — there is no listing, search or filter route over the `shipments` Map. | `src/server.js` lines 92-128 |
| TC-014 | F-015 | The dispatch transition is one-way and state-enforced: a shipment can move `created` to `dispatched` once, and no route reverses, deletes or re-opens it. | `src/server.js` lines 117-128 |


### 2.4.3 Performance Requirements

| ID | Applies to | Requirement | Basis |
| --- | --- | --- | --- |
| PR-001 | F-002, F-016 | A spawned warehouse process must answer `GET /health` with 200 within 10 s of spawn, with each readiness attempt bounded at 2 s and polling every 100 ms. | `test/e2e/shipment-flow.test.js` lines 12-13, 71-110 |
| PR-002 | F-009, F-010, F-013, F-014, F-015, F-016 | Each request in the verified journey must complete within 5 s, enforced by a per-request abort signal. | `test/e2e/shipment-flow.test.js` line 18 |
| PR-003 | F-016 | The complete end-to-end journey — readiness, intake, shipment, dispatch, read-back and inventory re-read — must finish within 60 s. | `test/e2e/shipment-flow.test.js` line 21 |
| PR-004 | F-002 to F-015 | No handler performs network, disk or database I/O, so response work is bounded by in-memory work: O(1) for a keyed read or write, O(n) for a collection listing. | `app/main.py` lines 21-73; `src/server.js` lines 77-128 |
| PR-005 | F-006, F-010 | Collection listings have no page size, result cap or timeout, so payload size and serialisation time grow linearly and without limit with the number of stored records. | `app/main.py` line 48; `src/server.js` line 90 |
| PR-006 | F-001 to F-017 | No throughput, latency, concurrency or availability target is declared anywhere in the checkout; the objectives in this section are the only quantified timings, and they belong to the test harness rather than to a service-level commitment. | Absence across both manifests, both run books and all source files |
| PR-007 | F-011 | The cost of an authenticated request is O(r) in registry entries plus one constant-time comparison per equal-length entry, re-parsed on every request rather than cached. | `src/server.js` lines 53-57 |


### 2.4.4 Scalability Considerations

| ID | Applies to | Limit | Consequence |
| --- | --- | --- | --- |
| SC-001 | F-003 to F-015 | All state is process-local, so a second instance of either service starts with an empty catalogue, order book, inventory ledger and shipment store. | The services cannot be scaled horizontally or restarted without data loss; a shipment created on one instance is answered 404 by another |
| SC-002 | F-003 to F-015 | No collection has a cap, eviction, retention policy, TTL or reset route; the only way to clear state is to restart the process. | Memory and listing payloads grow with cumulative usage, and there is no administrative way to reclaim either |
| SC-003 | F-007, F-013 | The order service's stock check and decrement (`app/main.py` lines 57-59) are separate statements in a synchronous `def` handler executed off the event loop, with no lock or transaction, so two concurrent requests can both pass the check; the warehouse's check, decrement and insert run in one synchronous handler turn, so they cannot interleave within a process. | Concurrent order placement can oversell the order service's stock; the warehouse ledger is safe per process but shared by no two processes |
| SC-004 | F-002, F-011, F-016, F-017 | One listener per process, with no cluster, worker, or graceful-shutdown logic; `app.listen(port)` passes no host, so the bind address is the runtime default. | Throughput is bounded by a single Node event loop or a single uvicorn worker, and an operator cannot bound the interface the service listens on from the code |
| SC-005 | F-009, F-013 | No bulk or batch operation exists: stock must be received one SKU per request and shipments created one at a time, with no import, transaction or replay mechanism. | Onboarding a large catalogue or ledger requires per-item round trips and offers no atomicity across items |


### 2.4.5 Security Implications

| ID | Applies to | Control or exposure | Evidence |
| --- | --- | --- | --- |
| SI-001 | F-011 | Enforced control — the registry fails closed: an unset, empty or entry-less `WAREHOUSE_API_KEYS` yields no entries, so the three shipment routes refuse every request rather than opening. A deployment error degrades to denial, not to exposure. | `src/server.js` lines 12-28, 53-58; T9 |
| SI-002 | F-011 | Residual signal — the byte-length gate before `crypto.timingSafeEqual` reveals how many registry tokens share the presented value's length, and nothing more; omitting the gate would instead answer 500 and disclose the expected length. | `src/server.js` lines 46-57 |
| SI-003 | F-012, F-014, F-015 | Enforced control — ownership is decided before state on both the read and the dispatch route, and a foreign record answers exactly what an unknown identifier answers (404 `shipment not found`), so neither route becomes an existence or state oracle. | `src/server.js` lines 111-113, 121-123; T3, T7 |
| SI-004 | F-012 | Enforced control — `owner` is stored but never serialised; one projection function builds every shipment body, so internal attribution cannot leak through a handler that forgets to strip it. | `src/server.js` lines 65-75; T4, T10 |
| SI-005 | F-005, F-007, F-013 | Enforced control — every identifier is random (`uuid4`, and `SHP-` plus a v4 UUID), so neither products, orders nor shipments can be enumerated; the sequential `SHP-<n>` scheme is explicitly gone. | `app/main.py` lines 29, 42, 60; `src/server.js` line 101; T5 |
| SI-006 | F-002 to F-010, F-016 | Exposure — ten of the thirteen route handlers require no credential: all seven order-service routes, plus `GET /health`, `POST /inventory` and `GET /inventory`. Catalogue authoring, order placement and stock intake are therefore writable by any client that can reach the port. | `src/server.js` lines 77, 79, 90 (unguarded) versus 92, 107, 117; `app/main.py` lines 21-73 |
| SI-007 | F-003, F-004 | Exposure — passwords are stored and compared in clear text with no hashing library declared, and the login token is the predictable concatenation `token-<user_id>`, unsigned and accepted by no route. | `app/main.py` lines 30, 36, 38; `requirements.txt` |
| SI-008 | F-004, F-011 | Exposure — no rate limit, lockout, attempt counter, delay or audit record exists on either authentication surface, so credential guessing is unbounded and leaves no trace. | `app/main.py` lines 33-38; `src/server.js` lines 34-61 |
| SI-009 | F-011, F-016, F-017 | Secret handling — the caller registry arrives as a plain environment value, never from a vault, and is never logged; test suites use literal tokens (`token-a`, `token-b`) supplied per process, so no real secret is committed. | `src/index.js` lines 2-3; `test/security.test.js` line 8; `test/e2e/shipment-flow.test.js` lines 25-26 |
| SI-010 | F-013, F-015 | Exposure — `destination` and `carrier` are free text stored verbatim and echoed back to any owner, with no length, type or content validation, so a caller controls values that a downstream consumer may later trust. | `src/server.js` lines 93, 126; verified `carrier: 123` stored and echoed |


### 2.4.6 Maintenance Requirements

| ID | Applies to | Requirement | Rationale and evidence |
| --- | --- | --- | --- |
| MR-001 | F-007, F-008, F-009, F-010, F-013, F-015, F-016 | Seven behaviours are declared unasserted by the run books and must either be covered or stay stated as gaps: invalid login, duplicate registration, stock decrement and computed order totals on the order side; duplicate SKU, insufficient inventory and repeated dispatch on the warehouse side. | `services/customer-orders-api/README.md` line 13; `services/warehouse-catalogue-api/README.md` line 24 |
| MR-002 | F-017 | The `start` script must be repointed at the bootstrap — or the bootstrap merged into `src/server.js` — and `PORT` validated as a number, because the documented run path currently serves nothing and a non-numeric port silently binds a socket path. | `package.json` line 5; `src/index.js` lines 2-3 |
| MR-003 | F-001 | The tracked artefact `blitzy/documentation/Technical Specifications.md` describes warehouse commit `f9f72d1` (a 53-line, unauthenticated `src/server.js`) and must be treated as historical, not as the current contract; the pinned commit is `5b36be8`. | `blitzy/documentation/Technical Specifications.md`; `git ls-tree HEAD services/` |
| MR-004 | F-002, F-006, F-011 | Duplicated conventions must be changed in both implementations in the same change: the liveness body (two handlers), the error envelope (`detail` versus `error`) and the ephemeral-listener test harness (three Node files plus the pytest module). No shared code enforces that they stay aligned. | `app/main.py` lines 21-23; `src/server.js` line 77; `test/` tree |
| MR-005 | F-003, F-004, F-005, F-012, F-014 | Requirement identifiers in this section are stable and must not be renumbered; any change to a mapped behaviour updates the row here and the version register in 2.5.3, so a requirement ID always names the same obligation. | `F-XXX-RQ-YYY` identifiers in 2.2; 2.5.3 |
| MR-006 | F-016 | Neither suite is gated by a pipeline — no CI definition exists — and neither manifest pins transitively, so verification is manual and installed dependency versions can drift between environments. A change that adds automation should add the gate and the pins together. | No workflow, pipeline or lockfile in the checkout; `requirements.txt`; `package.json` |
| MR-007 | F-001 | Analysis and review must read each child at the gitlink commit rather than the branch head: the warehouse child carries eleven commits, and its earlier tips describe a materially different security posture. | `git -C services/warehouse-catalogue-api log --oneline` |


### 2.4.7 Assumptions Register

| ID | Assumption | Basis | Impact if false |
| --- | --- | --- | --- |
| AS-001 | The commits pinned by the parent gitlinks (`04259f8`, `5b36be8`) are the authoritative code for every requirement in this section. | `README.md` line 10; `git ls-tree HEAD services/` | Any other commit changes the assessed posture — `f9f72d1` has no credential enforcement at all |
| AS-002 | Each service runs as a single process with one in-memory state, and is not clustered. | `app/main.py` line 6; `src/server.js` lines 6-7; no cluster or worker configuration | A second instance would hold disjoint ledgers and answer 404 for records the first created (SC-001) |
| AS-003 | The operator supplies `WAREHOUSE_API_KEYS` with one high-entropy token per caller, unique across callers. | `services/warehouse-catalogue-api/README.md` line 13 | Duplicate tokens would make both callers map to one registry key, and a weak token weakens SI-002's residual protection |
| AS-004 | Clients accept complete, unpaginated collections and filter client-side. | `app/main.py` line 48; `src/server.js` line 90 | A caller with bounded response handling would fail as data grows (PR-005) |
| AS-005 | Request bodies stay within the framework's default JSON parsing limits. | `src/server.js` line 4; no body-size configuration anywhere | Oversized bodies are refused by the framework before any handler validation runs |
| AS-006 | No order-to-shipment reconciliation is expected from the product as pinned. | Absence of any outbound client or cross-reference field (2.3.5) | Any such expectation is unmet, because the two ledgers are independent (TC-004) |
| AS-007 | The literal tokens in the test suites are test-only and are never deployed. | `test/security.test.js` line 8; `test/e2e/shipment-flow.test.js` lines 25-26 | Deploying them would make registry contents public knowledge (SI-009) |
| AS-008 | Callers reach both services over a loopback or private interface. | `services/customer-orders-api/README.md` line 7 binds `127.0.0.1`; `src/index.js` passes no host; no TLS or CORS configuration exists (TC-011) | Exposing either port on an untrusted network leaves ten unauthenticated handlers and all traffic in clear text (SI-006) |


## 2.5 Traceability Matrix

Traceability runs in one direction only: from a feature to the artefact that implements it, from each requirement to the evidence that decides whether it holds, and from every requirement in 2.2 back to exactly one row here. Nothing in this section is traced to a document that outranks the code, because the only other tracked description of the warehouse service is demonstrably stale (2.5.4).

### 2.5.1 Feature-to-Implementation Traceability Matrix

| Feature ID | Implementing artefact | Requirements | Primary verifying evidence |
| --- | --- | --- | --- |
| F-001 Pinned Submodule Composition | `.gitmodules` lines 1-6; gitlinks at `04259f8` and `5b36be8`; `README.md` line 10 | F-001-RQ-001 to RQ-003 | `git ls-tree HEAD services/` and `git submodule status` by inspection |
| F-002 Service Liveness Probe | `app/main.py` lines 21-23; `src/server.js` line 77 | F-002-RQ-001, RQ-002 | `tests/test_routes.py` lines 11-12; `test/routes.test.js`; e2e readiness poll |
| F-003 Account Registration | `app/main.py` lines 8-10, 25-31 | F-003-RQ-001 to RQ-004 | `tests/test_routes.py` lines 14-17 (partial; duplicate and validation unasserted) |
| F-004 Credential Verification | `app/main.py` lines 33-38 | F-004-RQ-001 to RQ-003 | Inspection only; the run book declares login unasserted |
| F-005 Product Catalogue Authoring | `app/main.py` lines 12-15, 40-44 | F-005-RQ-001 to RQ-004 | `tests/test_routes.py` lines 19-22 (creation only) |
| F-006 Product Catalogue Browsing | `app/main.py` lines 46-48 | F-006-RQ-001, RQ-002 | Inspection only; no case reads `GET /products` |
| F-007 Order Placement with Stock Decrement | `app/main.py` lines 17-19, 50-67 | F-007-RQ-001 to RQ-006 | `tests/test_routes.py` lines 24-26 (unknown product only) |
| F-008 Order Retrieval | `app/main.py` lines 69-73 | F-008-RQ-001, RQ-002 | Inspection only |
| F-009 Inventory Intake by SKU | `src/server.js` lines 79-88 | F-009-RQ-001 to RQ-005 | e2e lines 145-168; `test/security.test.js` lines 50-55 (anonymous seeding) |
| F-010 Inventory Listing | `src/server.js` line 90 | F-010-RQ-001, RQ-002 | e2e lines 234-248 |
| F-011 Bearer Credential Enforcement | `src/server.js` lines 12-28, 32, 34-61 | F-011-RQ-001 to RQ-006 | T1, T2, T6, T9, T10 |
| F-012 Caller-Scoped Ownership and Projection | `src/server.js` lines 65-75, 102, 111-113, 121-123 | F-012-RQ-001 to RQ-004 | T3, T4, T6, T7, T10; e2e lines 191-195 |
| F-013 Shipment Creation with Reservation | `src/server.js` lines 92-105 | F-013-RQ-001 to RQ-006 | e2e lines 170-195; T1, T5, T6 |
| F-014 Shipment Retrieval | `src/server.js` lines 107-115 | F-014-RQ-001, RQ-002 | T3, T4, T8 |
| F-015 Shipment Dispatch | `src/server.js` lines 117-128 | F-015-RQ-001 to RQ-004 | T6, T7; e2e lines 197-232 |
| F-016 Automated Verification Suite | `tests/test_routes.py`; `test/routes.test.js`; `test/security.test.js`; `test/e2e/shipment-flow.test.js` | F-016-RQ-001 to RQ-004 | `pytest -q` (4 passed) and `npm test` (12 passing) |
| F-017 Environment-Driven Process Bootstrap | `src/index.js` lines 1-3; `package.json` line 5; both run books | F-017-RQ-001 to RQ-003 | e2e spawn and readiness path; manual run of `npm start` |


### 2.5.2 Requirement Verification Coverage

Of the 62 requirements, 26 are asserted by an automated case in the pinned suites, 33 are verified only by inspection of the code or by a manual request, and 3 are not met today (2.5.3).

| Feature ID | Asserted by automated tests | Verified by inspection or manual run | Unmet |
| --- | --- | --- | --- |
| F-001 Pinned Submodule Composition | 0 | 3 | 0 |
| F-002 Service Liveness Probe | 1 | 1 | 0 |
| F-003 Account Registration | 1 | 3 | 0 |
| F-004 Credential Verification | 0 | 3 | 0 |
| F-005 Product Catalogue Authoring | 1 | 2 | 1 |
| F-006 Product Catalogue Browsing | 0 | 2 | 0 |
| F-007 Order Placement with Stock Decrement | 1 | 5 | 0 |
| F-008 Order Retrieval | 0 | 2 | 0 |
| F-009 Inventory Intake by SKU | 3 | 2 | 0 |
| F-010 Inventory Listing | 1 | 1 | 0 |
| F-011 Bearer Credential Enforcement | 4 | 2 | 0 |
| F-012 Caller-Scoped Ownership and Projection | 4 | 0 | 0 |
| F-013 Shipment Creation with Reservation | 3 | 3 | 0 |
| F-014 Shipment Retrieval | 2 | 0 | 0 |
| F-015 Shipment Dispatch | 2 | 2 | 0 |
| F-016 Automated Verification Suite | 2 | 2 | 0 |
| F-017 Environment-Driven Process Bootstrap | 1 | 0 | 2 |
| **Total** | **26** | **33** | **3** |

**Where the coverage sits.** The warehouse access-control surface is the best covered area in the repository: every requirement of F-012 and both requirements of F-014 are asserted, and four of six F-011 requirements are. The order service is the weakest: of its 23 requirements (F-003 to F-008), three are asserted, so registration, login, catalogue browsing, order placement arithmetic and order retrieval are documented here from code and manual calls rather than from tests — exactly the gap its own run book declares.


### 2.5.3 Unmet Requirements Register

Three requirements are stated in 2.2 and are not satisfied by the pinned code. They are listed separately so that no reader mistakes a requirement for a delivered behaviour.

| Requirement ID | Requirement | Evidence that it is unmet | Smallest remediation |
| --- | --- | --- | --- |
| F-005-RQ-003 | `price` and `stock` must be non-negative and a negative value refused with 4xx. | `ProductRequest` declares `price: float` and `stock: int` with no constraint, and a verified `POST /products` with `{"price": -5, "stock": -2}` returned 201 and stored both values. | Add `Field(ge=0)`-style constraints to the model (`app/main.py` lines 12-15); no handler change is needed because validation already precedes it. |
| F-017-RQ-002 | Each service must start from the command its own run book documents. | `package.json` `start` runs `node src/server.js`, which never calls `listen`; a verified `npm start` exited with code 0 without binding a port, so `GET /health` was unreachable. | Repoint `start` at `src/index.js` (one line in `package.json`). |
| F-017-RQ-003 | Configuration must be environment- or command-line only, and an invalid `PORT` must fail fast rather than change the transport. | `src/index.js` line 3 passes `process.env.PORT` to `app.listen` unchecked; a verified `listen('notaport')` bound a Unix socket path and reported address `notaport`. | Validate `PORT` as an integer in `[1, 65535]` before listening, and exit non-zero otherwise. |

**Related gaps that are not requirements.** The seven behaviours both run books declare unasserted are coverage gaps rather than unmet requirements, because no requirement in 2.2 depends on them; closing them is tracked as MR-001.


### 2.5.4 Document and Requirement Version Register

| Register version | Scope | Change recorded | Basis |
| --- | --- | --- | --- |
| 1.0 | 2.1 to 2.5, initial issue | Seventeen features and 62 requirements catalogued from the pinned commits, with verification coverage, unmet requirements and implementation registers populated | `git ls-tree HEAD services/` (`04259f8`, `5b36be8`); the seven source and test files under `services/` |
| 1.1 | 2.2.1, 2.3.5, 2.5.2 | Two counting statements corrected. The unauthenticated-handler figure should read **ten of thirteen** — all seven order-service routes plus `GET /health`, `POST /inventory` and `GET /inventory` — not nine; the derivation and the correct figure are carried by SI-006 in 2.4.5. The order-service requirement total in 2.5.2 should read **21** (F-003 four, F-004 three, F-005 four, F-006 two, F-007 six, F-008 two), not 23; the asserted count of three is unchanged. | `src/server.js` lines 77, 79, 90 (unguarded) versus 92, 107, 117 (guarded); `app/main.py` lines 8-73 |

**Versioning policy.** Versions belong to this section as a whole, not to individual requirements. Requirement identifiers are immutable: a requirement that changes meaning is corrected in place and recorded here, and a requirement that is withdrawn leaves its identifier unused rather than being renumbered. Every version is keyed to the pins named in 2.1.1 rather than to a calendar date, because the repository carries no release tag, changelog or version field of its own.


### 2.5.5 Cross-References and Related Diagrams

| Reference | What it establishes | How this section uses it |
| --- | --- | --- |
| 1.1 Executive Summary | Pinned-service table, the two stacks, and the three structural gaps | Basis for attributing every feature to a child service (2.1.1) and for TC-004 |
| 1.2.1 Project Context | Limitations table, including the `npm start` defect, split identifier spaces and duplicated stock ledgers | Evidence behind SI-006, MR-002, TC-004 and 2.3.5 |
| 1.2.2 High-Level Description | Capability and component tables plus the parent/child component flowchart | The component view that the dependency map in 2.3.1 refines into per-feature links |
| 1.2.3 Success Criteria | Objectives and KPIs asserted by the suites | Cross-checked against the verification counts in 2.5.2 |
| 1.3.1 Core Features and Functionalities | Route-by-route contract table with guards | The source of the twelve route-mapped features in 2.1.1 |
| 1.3.2 Implementation Boundaries | User groups, data domains, runtime and network boundaries | Scopes F-011 and F-012 and the unauthenticated surface in SI-006 |
| 1.3.3 Out-of-Scope | Explicit exclusions with evidence of absence | Consolidated as absent relationships in 2.3.5 |
| 2.3.1 Feature Dependency Map | The feature-level flowchart for this section | The diagram a reader should open when asking which feature breaks if another changes |
| 2.4.2 to 2.4.7 | Constraint, performance, scalability, security, maintenance and assumption registers | Named by ID in the mapping tables of 2.4.1 |

**The one end-to-end process the product verifies.** No flowchart elsewhere in this document shows the warehouse journey at requirement level, so it is given here as the flow the end-to-end case asserts: intake, reserve, dispatch, read back, and a ledger that reflects the reservation.

```mermaid
flowchart LR
    Intake["POST /inventory<br/>F-009"] --> Ship["POST /shipments<br/>F-013"]
    Ship --> Dispatch["POST /shipments/:id/dispatch<br/>F-015"]
    Dispatch --> Read["GET /shipments/:id<br/>F-014"]
    Read --> Verify["Assertion: status dispatched,<br/>carrier standard, owner absent"]
    Ship --> Reserve["inventory Map decremented<br/>10 to 6"]
    Reserve --> Verify
    Guard["authenticate F-011<br/>ownership F-012"] --> Ship
    Guard --> Dispatch
    Guard --> Read
```

The order-side journey stops one step short of a diagram: placement (F-007) and retrieval (F-008) form a two-route flow whose only branch points are the 404, 400 and 409 guards, and no requirement connects any step of it to the warehouse flow above (2.3.5).


## 2.6 References

- `README.md` — parent fixture statement: metadata-only scope (line 3) and the pinned-commit analysis rule (line 10) that fixes every claim's basis.
- `.gitmodules` — the two submodule stanzas: mount paths and HTTPS clone URLs, with no branch or update key (F-001-RQ-002).
- `.gitignore` — the single `.DS_Store` entry; confirms no generated or environment artefact is tracked.
- `blitzy/documentation/Technical Specifications.md` — tracked 8,390-line artefact describing warehouse commit `f9f72d1` (53-line, unauthenticated `src/server.js`); the source of the documentation drift recorded in MR-003.
- `services/` — container of the two submodules; no shared code, manifest, Compose file or pipeline.
- `services/customer-orders-api/` — the Python service's five tracked files.
- `services/customer-orders-api/requirements.txt` — four exact pip pins and the absence of any hashing, database or HTTP-client dependency (TC-001, SI-007).
- `services/customer-orders-api/README.md` — run book binding `127.0.0.1:8000` (line 7) and the "Deliberate analysis gaps" list (line 13) behind MR-001.
- `services/customer-orders-api/app/` — application package; `__init__.py` is 0 bytes, which makes `app.main` importable for the run book and the tests.
- `services/customer-orders-api/app/main.py` — the whole order-service surface: three Pydantic models, three in-memory dicts, seven routes, plain-text credentials, the unused login token, stock decrement and rounded totals (F-003 to F-008).
- `services/customer-orders-api/tests/` — the single-module route suite folder.
- `services/customer-orders-api/tests/test_routes.py` — four `TestClient` cases plus `setup_function` store reset; the asserted order-service requirements in 2.5.2.
- `services/warehouse-catalogue-api/` — the Node service's tracked files.
- `services/warehouse-catalogue-api/package.json` — `express` pinned at `4.21.2`, `start` → `node src/server.js`, `test` → `node --test`, empty `devDependencies` (TC-002, TC-007).
- `services/warehouse-catalogue-api/README.md` — credential model, per-route protection, error contract, fail-closed statement, `SHP-<uuid>` format and "Deliberate analysis gaps" (line 24).
- `services/warehouse-catalogue-api/src/` — the complete runtime.
- `services/warehouse-catalogue-api/src/index.js` — the only `app.listen` call, `PORT` default `3000`, unvalidated port interpolation and the sole log statement (TC-007, TC-008, TC-012).
- `services/warehouse-catalogue-api/src/server.js` — six routes, `parseApiKeys`, `BEARER_PATTERN`, the length-gated `timingSafeEqual` middleware, `publicShipment`, ownership-first guards and in-place reservation (F-009 to F-015).
- `services/warehouse-catalogue-api/test/` — three-tier suite folder discovered by `node --test`.
- `services/warehouse-catalogue-api/test/routes.test.js` — health contract case over an ephemeral in-process listener.
- `services/warehouse-catalogue-api/test/security.test.js` — ten-case T1-T10 authorization oracle, including T10 (lines 313-372) proving ownership comes from the verified credential.
- `services/warehouse-catalogue-api/test/e2e/` — folder holding the process-level suite.
- `services/warehouse-catalogue-api/test/e2e/shipment-flow.test.js` — spawned-process journey with 10 s readiness, 5 s request and 60 s test bounds, the `SHP-<uuid>` assertion and the 10-minus-4-equals-6 inventory assertion (PR-001 to PR-003).

Verification commands used against the pinned trees: `git ls-tree HEAD services/`, `git submodule status`, `pytest -q` (4 passed) and `npm test` (12 passing). No external web sources were consulted; framework behaviour cited in TC-009 and TC-010 was observed by executing the pinned handlers.


# 3. Technology Stack

## 3.1 Programming Languages

Two languages are used, one per service, and they never meet. `services/customer-orders-api` is Python served by an ASGI server; `services/warehouse-catalogue-api` is JavaScript served by Node.js. Neither is compiled, transpiled or bundled — both are executed from the source files at the pinned commits (`04259f8` and `5b36be8`), so the language surface documented below is exactly what the checkout contains.

### 3.1.1 Language Inventory by Component

| Language | Version in effect | Component and files | Where the version is fixed | Verification |
| --- | --- | --- | --- | --- |
| Python 3 | 3.10 minimum in practice; no version declared; tested on 3.12.3 | `services/customer-orders-api`: `app/main.py` (73 lines), `app/__init__.py` (0 bytes), `tests/test_routes.py` (26 lines) | `requirements.txt` (four exact `==` pins and nothing else); no `pyproject.toml`, `setup.py`, `tox.ini`, `runtime.txt`, `.python-version` or `python_requires` exists | `pip install -r requirements.txt` then `python -m pytest -q` → 4 passed |
| JavaScript (ECMAScript, CommonJS) | No version declared; floor set implicitly by the built-ins used; tested on Node.js v22.23.5 | `services/warehouse-catalogue-api`: `src/server.js` (130 lines), `src/index.js` (3 lines), `test/routes.test.js` (17), `test/security.test.js` (372), `test/e2e/shipment-flow.test.js` (252) | `package.json` declares `name`, `version`, `private`, two `scripts`, one dependency and an empty `devDependencies`; it declares no `engines`, `type`, `main` or `module` field | `npm install` then `npm test` → 12 tests pass |

**Python floor is set by the transitive set, not by the manifest.** The four direct pins each declare a lower `Requires-Python` (`fastapi` ≥3.8, `uvicorn` ≥3.9, `pytest` ≥3.8, `httpx` ≥3.8), but the versions those pins resolve to require more: `pydantic` 2.14.4 and `anyio` 4.16.0 both declare `Requires-Python >=3.10`. A clean install therefore yields a working environment only on Python 3.10 or newer, and the repository states that nowhere — the constraint is emergent from unpinned transitives (see 3.3.3).

**Node.js floor is set by the built-ins the code calls.** No `engines` field constrains the runtime, so the requirement is discoverable only from the API surface:

| Built-in relied on | Site | Consequence for the runtime |
| --- | --- | --- |
| CommonJS `require` / `module.exports` | `src/server.js` lines 1–2, 130; `src/index.js` line 1 | No `type` field is declared, so ESM is not in use and no loader or transpiler is needed |
| `node:crypto` `randomUUID` and `timingSafeEqual` | `src/server.js` lines 101, 56 | Shipment identifier generation and constant-time credential comparison come from the standard library |
| `node:test` and `node:assert/strict` | All three files under `test/` | The test runner ships with the runtime, which is why `devDependencies` is empty |
| Global `fetch` | `test/routes.test.js` line 11; `test/security.test.js`; `test/e2e/shipment-flow.test.js` | No HTTP client appears in `package.json`; a runtime without a global `fetch` cannot run the suite |
| `AbortSignal.timeout` and `AbortSignal.any` | `test/e2e/shipment-flow.test.js` lines 91–96, 149 | The newest APIs the checkout depends on; `AbortSignal.any` is the binding constraint, absent from Node.js release lines before 18.17 and 20.3 |
| `Object.hasOwn` | `test/security.test.js` line 351 | Used to assert that `owner` is never serialised |

### 3.1.2 Language-Level Constraints

**Python.** All seven route handlers are synchronous `def` functions (`app/main.py` lines 21–23, 25–31, 33–38, 40–44, 46–48, 50–67, 69–73); no `async def`, `await`, context manager, generator or custom exception class appears in the service. FastAPI therefore dispatches each request to a worker thread, so the three module-level dictionaries created at line 6 are reached from more than one thread at a time. A single dictionary operation is atomic under the interpreter's global lock, but the order path's read-check-write sequence — stock read at line 59, guard at line 58, in-place decrement at line 59 — is not, so two concurrent `POST /orders` requests can both pass the check (recorded as SC-003 in 2.4.4). Numeric types are the language defaults: `price` and `total` are binary floats, rounded once with `round(price * quantity, 2)` at line 65, so no currency or minor-unit type exists. The only typing construct is the Pydantic field declaration; `EmailStr` is imported at line 2 and never applied, which is the single place the code reaches for a stricter type and stops short.

**JavaScript.** The service is non-strict CommonJS with no `'use strict'` directive, and one handler body runs to completion on a single event-loop turn, so the warehouse's check-decrement-insert sequence (`src/server.js` lines 94–104) cannot interleave within a process (also SC-003). Validation is written inline with `Number.isInteger` (lines 81, 96) rather than by a schema, and quantities are the only values type-checked: `destination` and `carrier` are stored verbatim from the body (lines 93, 126). There is no static typing, no JSDoc annotation and no type-checking step, so the shape of a shipment — `id`, `sku`, `quantity`, `destination`, `status`, optional `carrier`, internal `owner` — is documented only by the projection function at lines 65–75.

**Shared properties.** Both languages are dynamically typed, neither service ships a type checker, linter or formatter, and both serialise JSON through framework defaults rather than a schema or DTO layer. The two services share no type definitions, no validation vocabulary and no generated client, which is why the same conceptual failure (an invalid body) surfaces as a 422 `detail` array on one side and an inline 400 `error` object on the other (3.2.2, 3.4.2).

### 3.1.3 Selection Criteria and Absent Languages

The repository records no language decision, architecture decision record or comparison. The languages are inherited: `.gitmodules` pins each child at a commit, and each child's manifest and sources fix its own language (`requirements.txt`; `package.json`). The criteria below therefore describe what each choice delivers in the delivered code rather than a rationale the checkout states.

- **Python with FastAPI buys a declarative request contract.** Class-based body models (`app/main.py` lines 8–19) produce validation, a documented failure envelope and a served OpenAPI document without a line of hand-written parsing — `GET /openapi.json` and `GET /docs` answer 200 on the running service.
- **Python keeps the order arithmetic in one idiom.** `uuid4`, dictionary keying and float arithmetic (`lines 29, 42, 60, 65`) mean the whole service is 73 lines with three imports (`fastapi`, `pydantic`, `uuid`) and no helper module.
- **JavaScript on Node.js buys a one-dependency service and a zero-dependency test stack.** `express` is the only runtime package, and the runner (`node:test`), assertions (`node:assert/strict`), HTTP client (`fetch`), process control (`node:child_process`) and timing-safe comparison (`node:crypto`) all come from the runtime, which is what allows the end-to-end harness to spawn the service as a real child process (`test/e2e/shipment-flow.test.js` lines 41–45).
- **The pairing costs a shared contract.** Two languages mean two error envelopes, two identifier conventions and two test idioms, none of which any shared code enforces — the maintenance consequence registered as MR-004 in 2.4.6.

**Executable-code census.** The checkout holds 19 regular files: 3 Python, 5 JavaScript, 1 JSON manifest, 1 text manifest, 7 Markdown and the two Git metadata files. Every language named by the default reference stack beyond Python and JavaScript is absent:

| Language | Default-stack role | Presence in this repository |
| --- | --- | --- |
| TypeScript | Web and cross-platform front ends | Absent — no `.ts`/`.tsx` file, no `typescript` dependency, no build, `transpile` or `lint` script in `package.json` |
| Swift / Kotlin / Objective-C | iOS, Android, macOS native applications | Absent — zero files in any of the three languages |
| JSX / HTML / CSS / TailwindCSS | Browser-rendered UI | Absent — no component, template, stylesheet or static-asset directory; the only responses are JSON |
| SQL | Persistence queries and migrations | Absent — no query text, schema file or migration anywhere (3.5) |
| Shell / PowerShell | Operator automation | Absent — no `.sh`, `.ps1` or `.bat` script; operations are the two documented command lines in 3.6.2 |


## 3.2 Frameworks & Libraries

Each service is built on one web framework, and every other library in the checkout is either that framework's own dependency or a test-time tool. There is no ORM, no HTTP client inside either service, no template engine, no serialiser and no dependency-injection container.

### 3.2.1 Core Frameworks and Versions

| Component | Version | Layer | Declared as | Role in the delivered code |
| --- | --- | --- | --- | --- |
| FastAPI | 0.115.6 | Web framework (Python) | Direct pin, `requirements.txt` line 1 | Supplies the seven route decorators (`app/main.py` lines 21–70), `status_code=201` on the three creates (25, 40, 50), every refusal through `HTTPException` (27, 35, 43, 52, 54, 56, 71), request-body validation from the three models, and the mounted OpenAPI/docs routes |
| Uvicorn | 0.34.0 | ASGI server (Python) | Direct pin, line 2 | Serves `app.main:app`, the documented launch in `services/customer-orders-api/README.md` |
| Pydantic | 2.14.4 | Validation / serialisation (Python) | Transitive, required by FastAPI as `>=1.7.4,<3` | Declares `RegisterRequest`, `ProductRequest`, `OrderRequest` (lines 8–19), produces the 422 failure envelope, and provides `model_dump()` at line 43 |
| Starlette | 0.41.3 | ASGI toolkit (Python) | Transitive, required by FastAPI as `>=0.40,<0.42` | ASGI request/response plumbing, default exception handlers, and the `TestClient` used by the suite |
| AnyIO | 4.16.0 | Async/thread dispatch (Python) | Transitive via Starlette as `>=3.4,<5` | Runs the synchronous `def` handlers off the event loop in a worker thread |
| h11 | 0.16.0 | HTTP/1.1 parsing (Python) | Transitive via uvicorn | Wire-level request parsing, because uvicorn is pinned without its `[standard]` extra |
| click | 8.5.1 | CLI framework (Python) | Transitive via uvicorn as `>=7.0` | The `uvicorn` command line itself |
| httpx | 0.28.1 | HTTP client (Python, test-only in effect) | Direct pin, line 4 | The transport behind `fastapi.testclient.TestClient`; nothing in the service issues outbound requests |
| pytest | 8.3.4 | Test runner (Python) | Direct pin, line 3 | Runs `tests/test_routes.py` — four cases using plain `assert` and a `setup_function` that clears the three module-level dictionaries |
| Express | 4.21.2 | Web framework (Node.js) | Sole entry in `dependencies` | Supplies the six route registrations (`src/server.js` lines 77–128), the `express.json()` body parser (line 4), the middleware chain that carries `authenticate` (line 92) and `res.status().json()` for every response |
| body-parser, qs, send, serve-static | 1.20.3, 6.13.0, 0.19.0, 1.16.2 | Express internals | Transitive, 69 packages in total | JSON body parsing with its default 100 kb limit, query parsing, and file/static response helpers that the JSON-only service never exercises |
| Node.js built-ins | Runtime | Platform library (Node.js) | Not packages — no manifest entry | `node:crypto` for `timingSafeEqual` and `randomUUID` (`src/server.js` lines 56, 101); `node:test` and `node:assert/strict` as the whole test framework; `node:net`, `node:path`, `node:child_process` in the end-to-end harness; global `fetch` and `AbortSignal` as the test HTTP client |

```mermaid
flowchart TB
    subgraph OrdersService["services/customer-orders-api — Python on ASGI"]
        OrdersCode["app/main.py<br/>7 routes, 3 Pydantic models"]
        FastAPI["FastAPI 0.115.6"]
        Pydantic["Pydantic 2.14.4<br/>pydantic-core 2.50.5"]
        Starlette["Starlette 0.41.3"]
        AnyIO["AnyIO 4.16.0"]
        H11["h11 0.16.0"]
        Click["click 8.5.1"]
        Uvicorn["uvicorn 0.34.0<br/>no standard extra"]
        Httpx["httpx 0.28.1"]
        Pytest["pytest 8.3.4"]
        OrdersCode --> FastAPI
        FastAPI --> Pydantic
        FastAPI --> Starlette
        Starlette --> AnyIO
        Uvicorn --> Click
        Uvicorn --> H11
        Uvicorn -.->|"serves app.main:app"| OrdersCode
        Starlette -->|"TestClient"| Httpx
        Pytest --> Starlette
    end
    subgraph WarehouseService["services/warehouse-catalogue-api — Node.js, CommonJS"]
        WhCode["src/server.js + src/index.js<br/>6 routes, 1 auth middleware"]
        Express["express 4.21.2"]
        ExpressInternals["body-parser 1.20.3<br/>qs 6.13.0 / send 0.19.0"]
        NodeCrypto["node:crypto<br/>timingSafeEqual, randomUUID"]
        NodeTest["node:test<br/>node:assert/strict, fetch"]
        WhCode --> Express
        Express --> ExpressInternals
        WhCode --> NodeCrypto
        NodeTest --> WhCode
    end
    OrdersCode -.->|"no shared package and no call between services"| Express
```

### 3.2.2 Framework-Supplied Behaviour Observed at Runtime

Both services were started from the pinned commits and probed over loopback. The behaviours below are framework output, not application code, and they differ between the two stacks in ways a client must handle.

| Observation | Service | Observed evidence |
| --- | --- | --- |
| Missing body field yields `422` with a `detail` array before any handler runs | Python | `POST /users` with only `email` returned `{"detail":[{"type":"missing","loc":["body","password"],"msg":"Field required",...}]}` |
| Unknown path yields a JSON `404` | Python | `GET /nope` returned `{"detail":"Not Found"}` |
| Unknown path yields an HTML `404` | Node.js | `GET /nope` returned Express's default error page with `Content-Security-Policy: default-src 'none'` and `X-Content-Type-Options: nosniff` |
| Oversized body is refused by the framework, as HTML | Node.js | A 200 KB JSON body to `POST /inventory` returned `413 Payload Too Large` from `express.json()`'s default 100 kb limit, before the handler ran |
| Non-JSON content type skips body parsing entirely | Node.js | `POST /inventory` with `content-type: text/plain` left `req.body` as `{}`, so the handler's own `400 {"error":"invalid inventory payload"}` answered rather than a parse error |
| Framework identifies itself | Node.js | Every response carries `X-Powered-By: Express`; the Python service instead sends `server: uvicorn` and no `X-Powered-By` |
| Responses carry a weak validator and keep-alive | Node.js | `ETag: W/"..."` and `Connection: keep-alive` are added by Express defaults; no `Cache-Control` is set |
| Documentation routes are publicly served | Python | `GET /docs`, `GET /redoc` and `GET /openapi.json` each returned 200 because the app is built with a title and no `docs_url`/`openapi_url` override (line 5) |
| Access logging exists on one side only | Python | uvicorn's default access log printed one line per request (`INFO: 127.0.0.1:45342 - "GET /health HTTP/1.1" 200 OK`); the Node service printed only its startup banner (`src/index.js` line 3) |

Two consequences follow for anyone changing the stack. First, the shipped failure contract is two contracts: `detail` arrays and JSON 404s on one side, inline `error` objects plus framework-generated HTML for unmatched routes, oversized bodies and parse failures on the other. Second, the Python service is not silent by default — its access log is the only request-level telemetry in the system — while the Node service emits nothing per request.

### 3.2.3 Compatibility Requirements

| Requirement | Declared by | Effect if violated |
| --- | --- | --- |
| `starlette>=0.40,<0.42` and `pydantic>=1.7.4,<3` | `fastapi` 0.115.6 metadata | A Starlette release at or above 0.42, or Pydantic 3, makes dependency resolution fail rather than upgrade silently; the resolved set is Starlette 0.41.3 and Pydantic 2.14.4 |
| Python ≥3.10 | `pydantic` 2.14.4 and `anyio` 4.16.0 metadata | Installation succeeds on 3.8/3.9 (the direct pins allow it) but the resolved transitives cannot run there |
| Pydantic **v2** API | `model_dump()` at `app/main.py` line 43 | Pinning Pydantic 1.x breaks the product-creation route at runtime, not at install |
| `email-validator` to use `EmailStr` | FastAPI declares it only in its `standard` and `all` extras; neither extra is requested | Applying the unused import at `app/main.py` line 2 raises at import time until that package is added |
| httpx installed explicitly | Starlette declares httpx only in its `full` extra, but `fastapi.testclient.TestClient` imports it | Without the direct pin on `requirements.txt` line 4, the suite fails to import |
| uvicorn without the `[standard]` extra | `requirements.txt` line 2 | Only `click` and `h11` are pulled in; there is no uvloop, httptools, watchfiles, websockets or python-dotenv, so the server runs the asyncio loop over h11's pure-Python parser and offers no `--reload` |
| `engines.node >= 0.10.0` | `express` 4.21.2 metadata | No constraint in practice; the real floor comes from the built-ins in 3.1.1, not from Express |
| No `engines`, `python_requires` or lockfile | `requirements.txt`; `package.json` | Neither install fails fast on an unsupported runtime, and no transitive version is fixed (3.3.3) |

### 3.2.4 Justification and Absent Frameworks

- **FastAPI over a bare ASGI app.** The service needs three validated body shapes, 201 statuses on creates and structured refusals; declaring them as classes (lines 8–19) gives validation, the 422 envelope and a served OpenAPI document that was verified at 200. The cost is a four-level transitive stack (Starlette, AnyIO, Pydantic, pydantic-core) for 73 lines of application code, and the threadpool dispatch that makes the order path concurrency-sensitive (3.1.2).
- **Pydantic v2 accepted as a hard coupling.** It is not named in the manifest, yet the service uses its v2 serialisation API directly, so the same unpinned transitive that supplies validation also fixes the code's API generation.
- **Uvicorn deliberately minimal.** Pinning `uvicorn` without `[standard]` keeps the runtime free of C accelerators and of the reload watcher, which makes the install reproducible across platforms but removes the development reload loop and leaves throughput on the pure-Python HTTP parser.
- **pytest with `TestClient` over a live server.** The Python suite drives the ASGI app in process, so no port is bound and no `uvicorn` process is started; the Node suite deliberately takes the opposite approach (see 3.6.2), which is why the two suites verify different layers.
- **Express 4.21.2 as the only runtime package.** A single dependency supplies routing, `express.json()` and the middleware chain, with `devDependencies` empty. The cost is that validation is hand-written in each handler (`src/server.js` lines 81, 96), unmatched and oversized requests answer with Express HTML rather than JSON, and the framework advertises itself in `X-Powered-By` on every response — a header worth suppressing at any internet-facing deployment.
- **Node built-ins instead of a test framework.** `node:test`, `node:assert/strict`, `fetch` and `AbortSignal` replace Jest, Mocha, supertest and axios at the cost of a minimum runtime version that no manifest states (3.1.1).

**Documented conflict.** The tracked artefact `blitzy/documentation/Technical Specifications.md` (line 19) describes the warehouse service as `src/server.js` with 53 lines and the child repository as holding one commit, which matches warehouse commit `f9f72d1`. The pinned commit is `5b36be8`, where the same file is 130 lines and carries the `authenticate` middleware. Framework statements taken from that document describe the pre-authentication service; the observed behaviour in 3.2.2 and the table in 3.2.1 are taken from the pinned sources.

**Absent default-stack frameworks.** The reference stack names Flask, LangChain, React, React Native, Electron and TailwindCSS. None appears in either manifest or source tree: the Python manifest declares FastAPI only, `package.json` declares Express only, there is no JavaScript file outside `src/` and `test/` in the warehouse service, and a case-insensitive sweep of every tracked file for `flask`, `langchain`, `openai`, `react`, `electron`, `tailwind` and `jsx` returns no match.


## 3.3 Open Source Dependencies

The dependency surface is small at the top and wider underneath: five direct pins in total, resolving to 19 Python distributions and 69 npm packages. Both manifests are public-registry only, and neither pins what it does not declare.

### 3.3.1 Python Direct Pins and Resolved Set

`services/customer-orders-api/requirements.txt` is four lines, all exact `==` pins, with runtime and test dependencies in one list and no `-r` include:

| Package | Pin | Registry | Role | Consumed by |
| --- | --- | --- | --- | --- |
| fastapi | 0.115.6 | PyPI | Web framework | `app/main.py` line 1 |
| uvicorn | 0.34.0 | PyPI | ASGI server | `services/customer-orders-api/README.md` launch command |
| pytest | 8.3.4 | PyPI | Test runner | `tests/test_routes.py` |
| httpx | 0.28.1 | PyPI | HTTP transport for `TestClient` | `fastapi.testclient.TestClient`, imported at `tests/test_routes.py` line 1 |

A clean install of those four pins resolved the following 15 additional distributions, none of which the manifest names. The versions are those a fresh install produced during this analysis; the manifest does not fix them.

| Distribution | Resolved version | Pulled in by |
| --- | --- | --- |
| starlette | 0.41.3 | fastapi (`>=0.40,<0.42`) |
| pydantic | 2.14.4 | fastapi (`>=1.7.4,<3`) |
| pydantic_core | 2.50.5 | pydantic — ships a compiled extension (`_pydantic_core.cpython-312-x86_64-linux-gnu.so`, 5.3 MB) |
| anyio | 4.16.0 | starlette (`>=3.4,<5`) |
| h11 | 0.16.0 | uvicorn (`>=0.8`), httpcore |
| click | 8.5.1 | uvicorn (`>=7.0`) |
| httpcore | 1.0.9 | httpx |
| certifi | 2026.11.20 | httpcore |
| idna | 3.20 | anyio, httpx |
| typing_extensions | 4.16.0 | fastapi, pydantic, starlette |
| typing-inspection | 0.4.5 | pydantic |
| annotated-types | 0.8.0 | pydantic |
| iniconfig, packaging, pluggy | 2.3.1, 26.4, 1.7.0 | pytest |

Install footprint measured at 35 MB of `site-packages`, of which `pydantic_core` is 5.3 MB of compiled binary. The Python stack is therefore not pure Python: an image or host must supply a matching `pydantic_core` wheel.

### 3.3.2 npm Dependency Tree

`services/warehouse-catalogue-api/package.json` declares one runtime dependency and no development dependency:

| Package | Pin | Registry | Resolved tree | Footprint |
| --- | --- | --- | --- | --- |
| express | 4.21.2 | npm | 69 packages in total, 67 top-level directories in `node_modules` | 4.3 MB |

Notable transitives observed in the resolved tree: `body-parser` 1.20.3 (JSON parsing with its 100 kb default limit), `qs` 6.13.0, `raw-body` 2.5.2, `send` 0.19.0, `serve-static` 1.16.2, `finalhandler` 1.3.1, `http-errors` 2.0.0, `path-to-regexp` 0.1.12, `cookie` 0.7.1, `debug` 2.6.9, `mime-types` 2.1.35 with `mime-db` 1.52.0, `proxy-addr` 2.0.8. Express itself declares `engines.node >= 0.10.0`, so none of them constrains the runtime.

Everything the tests need — runner, assertions, HTTP client, process control — comes from the Node.js runtime, which is why `devDependencies` is `{}`. No Jest, Mocha, supertest, axios, sinon, eslint, prettier or TypeScript package appears in the resolved tree because none is declared.

### 3.3.3 Registries, Pinning and Reproducibility

| Aspect | Python service | Node.js service |
| --- | --- | --- |
| Registry | Public PyPI; no `pip.conf`, no `--index-url`, no private mirror, no vendored wheels | Public npm; no `.npmrc`, no scope configuration, no private registry |
| Direct version control | Exact `==` on all four | Exact `"4.21.2"` on the single dependency |
| Transitive version control | None — 15 distributions float within FastAPI's declared ranges | None — 68 transitives float within Express's ranges |
| Lockfile | None committed; no `pip freeze`, `constraints.txt`, `pip-tools` or hash pinning | None committed; `npm install` writes an untracked `package-lock.json`, which the pinned tree does not contain |
| Install command | `pip install -r requirements.txt` — the same command installs test dependencies | `npm install`; `npm ci` is unavailable until a lockfile is committed |
| Package identity | No package metadata at all: `app/__init__.py` is 0 bytes and no version is declared anywhere | `name: warehouse-catalogue-api`, `version: 1.0.0`, `private: true` — not publishable |

**Consequence.** Two installs of the same commit need not produce the same environment. The Python side resolves 15 unpinned distributions whose current versions already force Python ≥3.10 (3.1.1); the Node side resolved 69 packages with nothing recording which. Reproducibility rests entirely on how narrow the pinned frameworks' own ranges happen to be — FastAPI's `starlette<0.42` and `pydantic<3` bounds are the only thing preventing a silent major upgrade, and Express 4.x ranges are similarly open within the major.

### 3.3.4 Security and Licence Implications

- **Supply-chain surface.** One declared npm dependency expands to 69 packages, and four declared Python packages expand to 19 distributions. No audit tool is wired in: `scripts` contains only `start` and `test` (`package.json` line 5), no `npm audit` step exists, and `pip-audit`, `safety` and `pip-licenses` are neither pinned nor installed.
- **No integrity pinning.** Neither registry access uses hashes, so a re-tagged or substituted release inside a declared range changes what runs without any file in the repository changing.
- **Native binary dependency.** `pydantic_core` 2.50.5 is a compiled extension; the install is architecture- and ABI-specific (`cpython-312-x86_64-linux-gnu`), and no build toolchain is declared for platforms without a matching wheel.
- **Cryptography comes from the standard library only.** The Node service uses `node:crypto` `timingSafeEqual` and `randomUUID` (`src/server.js` lines 56, 101) and declares no hashing or password library; the Python service imports no cryptographic primitive at all, which is why passwords are stored and compared as plain strings (SI-007 in 2.4.5).
- **Validation is deliberately narrow.** `email-validator` is absent, so `EmailStr` cannot be used even though it is imported at `app/main.py` line 2; the request models therefore accept any string as an e-mail address.
- **Blocklisted-operation risk is contained on the write surfaces.** The only credential-comparison library in use is constant-time and stdlib-resident; there is no third-party auth, token or session package whose defaults could be misconfigured, because no authentication package exists at all.
- **Licence status.** The checkout contains no `LICENSE`, `COPYING` or `NOTICE` file and no licence-review record, so the terms of the code itself are unstated. The declared dependencies report permissive terms: fastapi MIT (PyPI classifier), pytest MIT, uvicorn BSD-3-Clause, httpx BSD-3-Clause, express 4.21.2 MIT and body-parser 1.20.3 MIT. The warehouse package is marked `"private": true`, so nothing in the repository is prepared for redistribution as a package.


## 3.4 Third-Party Services

No third-party service is integrated. Both services are strictly inbound HTTP servers: neither source tree contains an outbound HTTP client, a vendor SDK, a credential for a remote system, or a configuration key naming a remote endpoint. The only external inputs at runtime are two environment values and the HTTP requests themselves, which means both services function on a host with no network egress.

| Category | Would provide | Status | Evidence |
| --- | --- | --- | --- |
| Identity provider (Auth0, OIDC, SAML, JWT issuance) | Caller authentication | Absent. Authentication is a local bearer-token comparison against a registry parsed from an environment variable; the Python service issues a `token-<uuid>` string that no route consumes | `src/server.js` lines 12–61; `app/main.py` lines 33–38; zero hits for `auth0`, `oauth`, `oidc`, `jwt` |
| Cloud platform (AWS or any provider) | Compute, storage, managed data | Absent. No SDK (`boto3` and similar), no region, endpoint or credential handling, no IaC | Zero hits for `aws`, `azure`, `gcp`, `heroku`, `vercel`, `boto3`; no `*.tf` file |
| Monitoring, APM and error tracking (Prometheus, Grafana, Datadog, New Relic, Sentry) | Metrics, traces, exception reporting | Absent. No client library, no exporter, no `/metrics` route, no instrumentation hook | Zero hits for all six names; the only request record is uvicorn's default access log (3.2.2) |
| Log aggregation and distributed tracing (OpenTelemetry, Jaeger, Logstash) | Correlated request history | Absent. No tracer, no correlation identifier, no structured log format; the Node service logs one startup line | `src/index.js` line 3; zero hits for `opentelemetry`, `trace`, `correlation` |
| AI or LLM providers (LangChain, OpenAI) | Inference and generation | Absent. No client, no key, no outbound call | Zero hits for `langchain`, `openai`, `anthropic` |
| Email, SMS, payment and messaging providers | Notifications, charging, asynchronous delivery | Absent. No integration point and no queue | Zero hits for `smtp`, `sendgrid`, `twilio`, `stripe`, `kafka`, `rabbitmq`, `sqs` |
| Secret manager or vault (AWS Secrets Manager, HashiCorp Vault) | Credential distribution | Absent. The caller registry arrives as a plain environment value at process start | `src/server.js` line 53; `test/e2e/shipment-flow.test.js` lines 25, 43 |
| CDN, DNS, TLS terminator, reverse proxy | Transport security and edge caching | Absent. No certificate, no HTTPS listener option, no proxy configuration in either manifest or source file | `app/main.py`; `src/server.js` (full files); zero hits for `nginx`, `tls`, `https`, `cert` |
| Package registries (PyPI, npm) | Dependency distribution | Present at build time only. Nothing is fetched from a registry while a service runs | `requirements.txt`; `package.json` |

### 3.4.1 The One Externally Supplied Integration Input

The warehouse service reads its caller registry from `WAREHOUSE_API_KEYS` (`src/server.js` line 53), a comma-separated list of `callerId:token` pairs supplied by the operator at process start. An unset, empty or entry-less value yields no registry entries, so the three shipment routes refuse every request with `401 {"error":"unauthorized"}` — fail-closed by design, and asserted by test T9. This is configuration handed to the process, not a service the process calls: the registry is parsed in memory on each request and nothing is transmitted.

### 3.4.2 Integration Requirements Between the Components

| Interface | Producer | Consumer | Contract as delivered |
| --- | --- | --- | --- |
| JSON over HTTP/1.1 | Both services | Any HTTP client | Request bodies are JSON; the Python side validates through Pydantic models, the Node side through `express.json()` plus inline checks |
| `GET /health` → `{"status":"ok"}` | Both services | Readiness probes; the Node end-to-end harness polls it | The only interface the two implementations share verbatim (`app/main.py` lines 21–23; `src/server.js` line 77; `test/e2e/shipment-flow.test.js` line 88) |
| Application error envelope | Python service | Clients | `422` with a `detail` array for validation failures; `404 {"detail":"Not Found"}` for unmatched routes; `{"detail": "<message>"}` for `HTTPException` refusals |
| Application error envelope | Node.js service | Clients | `{"error": "<message>"}` with 400/401/404/409; framework-level failures (unmatched route, oversized body) are HTML, not JSON (3.2.2) |
| Bearer credential | Client | Warehouse shipment routes | `Authorization: Bearer <token>`, exactly one credential field per request, no other header read; refusals are `401 {"error":"unauthorized"}` |
| Caller registry | Operator environment | Warehouse service | `WAREHOUSE_API_KEYS` as `callerId:token` pairs, comma separated; rotation requires a restart because the value is read from the process environment |
| Bind address and port | Operator command line / environment | Both services | Python: `uvicorn app.main:app --host 127.0.0.1 --port 8000`; Node.js: `PORT` (default 3000) passed to `app.listen`, which binds no explicit host |
| Cross-service call | Neither | Neither | No HTTP client, no shared package, no shared identifier space: a product is a server-minted UUID on one side and an operator-supplied `sku` on the other, so an order cannot be joined to a shipment |

### 3.4.3 Absent Default-Stack Services

**AWS and cloud services.** The reference stack specifies AWS as the cloud platform. Nothing in the checkout references a provider: no SDK, no endpoint, no region, no credential chain, no infrastructure definition. Deploying either service therefore requires a host and a process supervisor chosen outside this repository (3.6.4).

**Auth0.** The reference stack specifies Auth0 for authentication. The delivered authentication is entirely local: warehouse callers present long-lived bearer tokens that are compared inside the process against an operator-supplied registry, and the customer service has no enforced authentication at all — its login returns `token-<user_id>`, an unverified string that nothing checks (SI-006, SI-007 in 2.4.5). Adopting an identity provider would replace both mechanisms rather than extend them; no token validation library, JWKS client or session store exists to build on.

**Monitoring tools.** No metrics, telemetry or error-reporting service exists, so operational visibility consists of uvicorn's access log for the Python service and nothing per-request for the Node service. Any monitoring integration is new work, not configuration.


## 3.5 Databases & Storage

There is no database. Neither service declares a driver, an ORM, a migration tool, a schema file or a connection string, and neither writes to disk. All state lives in process memory for the lifetime of the process, in five collections created at import time.

### 3.5.1 Stores, Keys and Lifetime

| Store | Data structure | Key | Service | Creation | Mutations | Read surface |
| --- | --- | --- | --- | --- | --- | --- |
| `users` | Module-level `dict` | The submitted e-mail string, verbatim | Python | `app/main.py` line 6 | Insert on `POST /users` (lines 27–31); read on `POST /login` (line 35) | None — no route lists users |
| `products` | Module-level `dict` | Server-minted `uuid4` string | Python | Line 6 | Insert on `POST /products` (lines 42–44); in-place stock decrement on `POST /orders` (line 59) | `GET /products` (line 48) |
| `orders` | Module-level `dict` | Server-minted `uuid4` string | Python | Line 6 | Insert on `POST /orders` (lines 60–67) | `GET /orders/{order_id}` (lines 69–73) |
| `inventory` | `Map` | Operator-supplied `sku` | Node.js | `src/server.js` line 6 | Insert on `POST /inventory` (lines 85–86); in-place decrement on `POST /shipments` (line 100) | `GET /inventory` (line 90) |
| `shipments` | `Map` | `SHP-<uuid v4>` | Node.js | Line 7 | Insert on `POST /shipments` (lines 101–103); status and carrier set on dispatch (lines 125–126) | `GET /shipments/:id` (lines 107–115), projected through `publicShipment` |

Each collection is created once, when the module is imported or required, and destroyed when the process exits. There is no serialisation step, no shutdown hook and no snapshot — `src/index.js` installs no signal handler at all, and the end-to-end harness relies on `SIGTERM` simply ending the process.

### 3.5.2 Persistence Strategy

- **Durability is process lifetime.** A restart discards catalogue, users, orders, inventory and shipments. Nothing in either manifest or source file references a durable store: no `sqlite`, `postgres`, `psycopg`, `mysql`, `mongo`, `mongoose`, `redis`, `dynamodb`, `knex`, `sequelize`, `prisma`, `DATABASE_URL`, `fs`, `writeFile`, `open(` or `json.dump` appears in the two services.
- **No schema, migration or seed.** The record shapes exist only as Pydantic field declarations (Python, lines 8–19) and object literals (Node, lines 85, 102). There is no migration directory, no seed script and no fixture file; the only way to populate a store is to call the API.
- **State is not shared between processes.** Two instances of either service start empty and cannot see each other's records, which is why a horizontally scaled deployment would answer 404 for a record created on the other instance (SC-001 in 2.4.4).
- **Retention is unbounded.** No collection has a size cap, TTL, eviction rule or reset route; the only way to reclaim memory is to restart the process (SC-002).
- **Listing order is insertion order.** Python dictionaries and JavaScript `Map`s both preserve insertion order, so `GET /products` and `GET /inventory` return records in the order they were created. No explicit sort, pagination or filtering exists, so payload size grows linearly and without limit (PR-005).
- **Referential integrity is enforced once, at write time, and never again.** `POST /orders` rejects an unknown `product_id` (lines 52–54) and `POST /shipments` rejects an unknown `sku` (lines 94–95), but no route deletes anything, so the references cannot later dangle. The cross-service pair of identifiers — product UUID versus inventory SKU — is never mapped (TC-004), so the two persisted views of the same physical item cannot be reconciled.

### 3.5.3 Caching and Storage Services

No cache and no storage service exists at any layer.

| Candidate | Status | Evidence |
| --- | --- | --- |
| External cache (Redis, Memcached) | Absent | No client dependency in either manifest; zero hits for `redis` and `memcached` |
| In-process cache layer | Absent beyond the stores themselves | Every request reads the dictionaries or Maps directly; there is no memoisation, no TTL map and no loaded snapshot |
| HTTP caching policy | Not configured | No `Cache-Control`, `Expires` or `Vary` header is set by either service. Express adds a weak `ETag` validator to JSON responses by default, but the application never issues a 304 path of its own and no client guidance depends on revalidation |
| Object or blob storage | Absent | No SDK, no bucket name, no file upload route; every request and response body is JSON |
| Message broker or queue | Absent | No producer, no consumer, no dead-letter handling; writes are synchronous in the request handler (zero hits for `kafka`, `rabbitmq`, `sqs`, `queue`) |
| Session store | Absent | No cookie, session or server-side session table; the Python login token is stored nowhere and checked by nothing |

### 3.5.4 Absent Default-Stack Storage

**MongoDB.** The reference stack names MongoDB as the primary database. No MongoDB driver, ODM or connection configuration exists in either service, and the manifests declare no data-access package at all. Because both services hold their own identifier space (product UUID versus warehouse SKU) and neither has an outbound client, adding MongoDB would not be a driver swap: it would require a persistence layer in each service plus a mapping between the two record models that no code and no requirement presently defines.


## 3.6 Development & Deployment

Development is "install and run from source" on two package managers, and deployment is not addressed by the repository at all. There is no build step, no artefact, no image, no pipeline and no infrastructure definition: the source files under the two submodules are exactly what executes.

### 3.6.1 Toolchain and Build

| Tool | Role | Where it comes from |
| --- | --- | --- |
| pip | Python dependency installation | `pip install -r requirements.txt` (`services/customer-orders-api/README.md`) |
| npm | Node.js dependency installation | `npm install` (`services/warehouse-catalogue-api/README.md`) |
| pytest 8.3.4 | Python test runner | Direct pin, `requirements.txt` line 3 |
| Node.js built-in test runner | Node.js test runner via `node --test` | `package.json` line 5 |
| Git submodules | Composition of the two services into the parent | `.gitmodules`; two gitlinks (`04259f8`, `5b36be8`) |

**There is no build.** No compiler, transpiler, bundler, minifier or code generator is configured or called: `package.json` declares only `start` and `test` scripts, there is no `build` script, no `tsconfig.json`, no Babel or webpack configuration and no `MANIFEST.in` or `setup.py` on the Python side. Nothing is compiled ahead of execution except the third-party `pydantic_core` wheel installed by pip.

**There is no static analysis.** No linter, formatter or type checker is declared or configured — zero hits for `eslint`, `prettier`, `ruff`, `black`, `flake8`, `mypy`, `pylint` and `tsc` in either service. No pre-commit hook, editor configuration, `CODEOWNERS` or `.editorconfig` file exists.

### 3.6.2 Run, Configure and Test Commands

| Command | Documented in | Effect | Caveat |
| --- | --- | --- | --- |
| `pip install -r requirements.txt` | `services/customer-orders-api/README.md` | Installs runtime and test dependencies together (19 distributions) | No virtual-environment or Python-version guidance in the file |
| `uvicorn app.main:app --host 127.0.0.1 --port 8000` | `services/customer-orders-api/README.md` | Serves the order service | Binds loopback only, one worker, no reload; the app itself reads no environment variable |
| `pytest -q` | `services/customer-orders-api/README.md` | Runs 4 cases in process | No port is bound and no server process is started |
| `npm install` | `services/warehouse-catalogue-api/README.md` | Resolves 69 packages; writes an untracked `package-lock.json` | Transitive versions are not fixed by the committed tree |
| `npm start` | `package.json` line 5 | Runs `node src/server.js` | That module exports the app and never calls `listen`, so the process exits without serving traffic (TC-007, MR-002) |
| `node src/index.js` | Not in either README; used by the harness at `test/e2e/shipment-flow.test.js` line 11 | The working launch path: binds `PORT` and starts the listener | Undocumented in the service's own run book |
| `npm test` | `package.json` line 5 | `node --test`: 12 cases, including a spawned-process end-to-end journey | Requires a Node.js runtime new enough for `AbortSignal.any` (3.1.1) |
| `git submodule update --init` | Implied by root `README.md` | Materialises both children at their pinned commits | Reading a branch head instead of the pin describes a different security posture (MR-003, MR-007) |

**Configuration surface.** The warehouse service reads two environment values and the order service reads none:

| Input | Service | Default | Effect |
| --- | --- | --- | --- |
| `PORT` | Warehouse | `3000` (`src/index.js` line 2) | Passed unvalidated to `app.listen`; a non-numeric value is treated as a socket path rather than a TCP port (TC-008) |
| `WAREHOUSE_API_KEYS` | Warehouse | Unset — no registry entries, so the three shipment routes answer 401 (`src/server.js` lines 12–28, 53) | Fail-closed caller registry; rotation needs a restart |
| `--host` / `--port` | Order service | uvicorn defaults (`127.0.0.1:8000`) | Supplied on the command line only; `app/main.py` contains no `os.environ` or settings object |
| Bind host | Warehouse | None passed to `app.listen`, so the runtime default applies | An operator cannot bound the interface from the code |

### 3.6.3 Runtime Requirements

| Requirement | Minimum | Verified during this analysis | Basis |
| --- | --- | --- | --- |
| Python | 3.10 | 3.12.3 | `pydantic` 2.14.4 and `anyio` 4.16.0 declare `Requires-Python >=3.10` |
| Node.js | A release line including `AbortSignal.any` (18.17 or 20.3 and later) | v22.23.5 | `test/e2e/shipment-flow.test.js` lines 91–96; no `engines` field constrains it |
| CPU architecture | Matching `pydantic_core` wheel | `cpython-312-x86_64-linux-gnu` | The Python stack includes one compiled extension (3.3.1) |
| Operating system | Any that runs Python 3.10+ and Node.js | Linux | No platform check, path separator handling, shell call or OS-specific API in either service |
| npm / pip version | None declared | pip 25.3; npm bundled with Node.js | No tool-version pin anywhere in the checkout |

### 3.6.4 Containerization, CI/CD and Infrastructure as Code

| Capability | Status | Evidence | Consequence |
| --- | --- | --- | --- |
| Containerization (Docker) | Absent | No `Dockerfile`, `.dockerignore`, `docker-compose*` or container manifest anywhere in the parent or either child | Nothing defines how the two services run together; packaging them is new work |
| Orchestration (Kubernetes, Helm, ECS) | Absent | Zero hits for `kubernetes`, `k8s`, `helm`, `ecs`; no deployment manifest of any kind | No replica count, health-check wiring, resource limit or rollout strategy exists |
| CI/CD | Absent | No `.github/` directory, no workflow, and no `*.yml`/`*.yaml` file in the checkout | The two suites are run manually; nothing gates a merge, so the 16 automated cases are advisory (MR-006) |
| Infrastructure as Code | Absent | No `*.tf`, `*.tfvars`, CloudFormation, Pulumi or Ansible file | No environment is reproducible from the repository |
| Process supervision | Absent | No `systemd` unit, `Procfile`, `supervisord` configuration or `pm2` manifest | Restart-on-failure, log rotation and graceful shutdown are the host's responsibility |
| TLS termination | Absent | No certificate, key, HTTPS listener option or proxy configuration in either service | Traffic is cleartext HTTP; a terminator must be added in front (TC-011) |

A case-insensitive sweep of both services' tracked files returns no match for `docker`, `kubernetes`, `helm`, `terraform`, `ansible`, `cloudformation`, `pulumi`, `github actions`, `gitlab`, `jenkins`, `circleci`, `aws`, `azure`, `gcp`, `heroku`, `vercel`, `nginx`, `systemd`, `supervisor`, `procfile`, `tls`, `https` or `cert`; the only `https` strings in the repository are the two `github.com` clone URLs in `.gitmodules`. The tracked artefact `blitzy/documentation/Technical Specifications.md` sets out container images and a promotion path as *derived* recommendations; none of that is delivered — the repository contains no image definition, no pipeline and no provisioning code.

```mermaid
flowchart LR
    subgraph Delivered["Delivered: manual, from source"]
        Clone["git clone --recurse-submodules<br/>pins 04259f8 and 5b36be8"]
        PyInstall["pip install -r requirements.txt"]
        NpmInstall["npm install"]
        PyRun["uvicorn app.main:app<br/>127.0.0.1:8000"]
        NodeRun["node src/index.js<br/>PORT, WAREHOUSE_API_KEYS"]
        PyTest["pytest -q<br/>4 cases"]
        NodeTest["npm test<br/>12 cases"]
        Clone --> PyInstall
        Clone --> NpmInstall
        PyInstall --> PyRun
        PyInstall --> PyTest
        NpmInstall --> NodeRun
        NpmInstall --> NodeTest
    end
    subgraph Missing["Absent: nothing in the checkout provides these"]
        BuildStage["Build / artefact stage"]
        ImageDef["Image definition"]
        Pipeline["CI pipeline and merge gate"]
        Provisioning["Infrastructure as code"]
        Terminator["Supervisor and TLS terminator"]
    end
    BuildStage -.->|"no output to promote"| ImageDef
    ImageDef -.->|"would package"| PyRun
    Pipeline -.->|"would gate"| PyTest
    Pipeline -.->|"would gate"| NodeTest
    Provisioning -.->|"would provision"| Terminator
    PyRun -.->|"manual promotion"| Terminator
    NodeRun -.->|"manual promotion"| Terminator
```

**What the stack would need to become deployable.** The gap is narrow in engineering terms and total in delivered terms: both services are single-process, single-port programs with no start-up dependency beyond their own memory, so each fits a single container behind a TLS-terminating proxy; the Python image must carry a `pydantic_core` wheel matching the base image's interpreter ABI, and the Node image must supply a runtime new enough for the APIs in 3.1.1 only if the suite runs inside it. Neither statement is satisfied by anything in the repository today.


## 3.7 References

Every version and behaviour stated in this section was read from the files and metadata listed below or observed by running the pinned code. No attachment accompanied this project.

**Repository files and folders.**

- `README.md` — declares the parent metadata-only scan contract, names the two submodules and their technology labels, and states that each child must be analysed at the commit the parent pins.
- `.gitmodules` — the only external dependency declaration in the parent: two stanzas with `path` and `url` keys and no branch or revision option; also the source of the only `https` strings in the checkout.
- `.gitignore` — one line (`.DS_Store`); establishes that a locally generated npm lockfile appears as untracked rather than being ignored.
- `services/` — contains exactly the two independent service folders and no shared manifest, configuration or code.
- `services/customer-orders-api/` — the Python service's four children (`requirements.txt`, `README.md`, `app/`, `tests/`); confirms the absence of a Dockerfile, CI configuration, settings module, migration or `pyproject.toml`.
- `services/customer-orders-api/requirements.txt` — the four exact PyPI pins with runtime and test dependencies undivided.
- `services/customer-orders-api/README.md` — the documented `pip install`, `uvicorn app.main:app --host 127.0.0.1 --port 8000` and `pytest -q` commands, plus the declared analysis gaps.
- `services/customer-orders-api/app/main.py` — the whole Python service: `FastAPI(title=...)` at line 5, the three module-level dictionaries at line 6, the three Pydantic models at lines 8–19 (with the unused `EmailStr` import at line 2), seven synchronous handlers at lines 21–73, `model_dump()` at line 43, the in-place stock decrement at line 59 and the float total at line 65.
- `services/customer-orders-api/app/__init__.py` — a 0-byte file that exists only so `app.main` is importable.
- `services/customer-orders-api/tests/test_routes.py` — `TestClient` usage, the store-clearing `setup_function` and the four cases that bound the Python suite.
- `services/warehouse-catalogue-api/` — the Node.js service's four children (`package.json`, `README.md`, `src/`, `test/`); confirms the absence of a lockfile, container file, linter configuration or TypeScript setup.
- `services/warehouse-catalogue-api/package.json` — identity and `private: true`, the two scripts (`start` → `node src/server.js`, `test` → `node --test`), the single exact `express` pin, the empty `devDependencies`, and the absent `engines`, `type` and `main` fields.
- `services/warehouse-catalogue-api/README.md` — the `npm install` / `npm start` / `npm test` sequence, the `WAREHOUSE_API_KEYS` credential contract and the declared analysis gaps.
- `services/warehouse-catalogue-api/src/server.js` — the Express app (line 3), `express.json()` (line 4), the two `Map` stores (lines 6–7), `parseApiKeys` and the fail-closed registry (lines 12–28), `timingSafeEqual` (line 56), `crypto.randomUUID` (line 101), the `publicShipment` projection (lines 65–75) and `module.exports = app` (line 130).
- `services/warehouse-catalogue-api/src/index.js` — the only `app.listen` call, the `PORT` read and the only startup log statement.
- `services/warehouse-catalogue-api/test/routes.test.js` — `node:test` and `node:assert/strict` usage, the ephemeral-port listener and global `fetch`.
- `services/warehouse-catalogue-api/test/security.test.js` — the ten authorization cases, the per-test `WAREHOUSE_API_KEYS` assignment and `Object.hasOwn`.
- `services/warehouse-catalogue-api/test/e2e/shipment-flow.test.js` — the spawned-process harness, `node:net`/`node:path`/`node:child_process`, `AbortSignal.any` and `AbortSignal.timeout`, the readiness and request timeout budgets, and the measured inventory arithmetic.
- `blitzy/documentation/Technical Specifications.md` — the tracked artefact whose warehouse description (53-line `src/server.js`, single child commit) matches commit `f9f72d1` rather than the pinned `5b36be8`, and whose container and promotion designs are derived recommendations rather than delivered files.

**Installed-package metadata (read from the resolved distributions).**

- `fastapi` 0.115.6 `METADATA` — `Requires-Python >=3.8`, `starlette<0.42,>=0.40`, `pydantic!=1.8,...,<3.0.0,>=1.7.4`, and `httpx` offered only through the `standard`/`all` extras.
- `starlette` 0.41.3 `METADATA` — `anyio<5,>=3.4.0` and `httpx` only in the `full` extra; `starlette/testclient.py` imports `httpx`.
- `pydantic` 2.14.4 and `anyio` 4.16.0 `METADATA` — `Requires-Python >=3.10`, the effective Python floor.
- `uvicorn` 0.34.0 `METADATA` — `click>=7.0`, `h11>=0.8`, and `uvloop`, `httptools`, `watchfiles`, `websockets`, `python-dotenv` present only in the `standard` extra.

**Web sources.**

- [web] PyPI JSON metadata for `fastapi` 0.115.6, `uvicorn` 0.34.0, `pytest` 8.3.4 and `httpx` 0.28.1 — the per-package `requires_python` values and licences (fastapi MIT by classifier, uvicorn BSD-3-Clause, pytest MIT, httpx BSD-3-Clause).
- [web] npm registry document for `express` 4.21.2 and `body-parser` 1.20.3 — `engines: { node: '>= 0.10.0' }` and the MIT licence.
- [web] Node.js API documentation for `AbortSignal.any`, `AbortSignal.timeout`, `crypto.randomUUID` and `Object.hasOwn` — the release lines in which each built-in became available, which set the implicit Node.js floor in 3.1.1 and 3.6.3.
- [web] Node.js built-in test-runner documentation — `node --test` discovery and the runner's stability, the reason `devDependencies` is empty.

**Observations made by running the pinned code.**

- A fresh virtual environment on Python 3.12.3 with `pip install -r requirements.txt` resolved 19 distributions (starlette 0.41.3, pydantic 2.14.4, pydantic_core 2.50.5, anyio 4.16.0, click 8.5.1, h11 0.16.0, httpcore 1.0.9 and 12 others) into a 35 MB `site-packages`, with `_pydantic_core.cpython-312-x86_64-linux-gnu.so` as the one compiled artefact; `python -m pytest -q` reported 4 passed.
- `npm install` of `express` 4.21.2 resolved 69 packages in 4.3 MB, created 67 top-level directories and wrote an untracked `package-lock.json`; `npm test` reported 12 tests passing.
- Live probes of both services produced the framework facts in 3.2.2: the 422 `detail` envelope, the JSON and HTML 404 difference, `413 Payload Too Large` from `express.json()`'s 100 kb default, `X-Powered-By` and weak `ETag` on Express responses, publicly served `/docs`, `/redoc` and `/openapi.json` on FastAPI, and uvicorn's per-request access log.
- Both services were stopped and all three Git working trees returned to a clean state after each observation.
- Case-insensitive sweeps of every tracked file in both services for the vendor, framework, datastore, monitoring, CI, container and static-analysis terms named in 3.1–3.6 returned no match.

**Related sections of this specification.**

- 1.2 System Overview — the component inventory and the limitations table this section's technology facts support.
- 2.4 Implementation Considerations — constraints TC-001 to TC-014, scalability SC-001 to SC-005, security SI-001 to SI-010 and maintenance MR-001 to MR-007, cited above where the stack forces a behaviour.


# 4. Process Flowchart

## 4.1 Core Business Processes

The repository executes processes in two independent request/response services and nowhere else. Each process starts when an HTTP request reaches a listening socket and ends when the response is written; the only work either service performs outside a request is the single startup banner at `services/warehouse-catalogue-api/src/index.js` line 3. Three consequences shape every flow described in this section:

- **Thirteen routes are the whole process surface** — seven in `services/customer-orders-api/app/main.py` (lines 21–73) and six in `services/warehouse-catalogue-api/src/server.js` (lines 77–128). No route calls the other service, so no process ever crosses the repository's internal boundary.
- **Every guard is inline in the handler**, except credential resolution, which is the one shared middleware (`authenticate`, `src/server.js` lines 34–61) and the only code that runs before a handler on three routes.
- **Every terminal outcome is an HTTP status plus a JSON body.** Express answers `{"error": "<reason>"}`; FastAPI raises `HTTPException`, which yields `{"detail": "<reason>"}`. No process has a retry, a queue, a compensator or a scheduled step, so a refused request leaves the stores exactly as the previous request left them.

### 4.1.1 Actors, Trust Boundaries and Process Inventory

**Actors and the surface each one reaches.**

| Actor | Entry surface | Credential | Routes or commands available | Evidence |
| --- | --- | --- | --- | --- |
| Client application developer | HTTP to the order service (`127.0.0.1:8000` per its run book) | None | All seven order-service routes, including registration, login, catalogue writes and order placement | `services/customer-orders-api/README.md` line 7; `app/main.py` lines 21–73 |
| Warehouse operator (modelled actor) | HTTP to the warehouse service (`PORT`, default `3000`) | None | `GET /health`, `POST /inventory`, `GET /inventory` | `src/server.js` lines 77–90 |
| Warehouse shipment caller | HTTP to the warehouse service | `Authorization: Bearer <token>` resolved against the `WAREHOUSE_API_KEYS` registry | `POST /shipments`, `GET /shipments/:id`, `POST /shipments/:id/dispatch` | `src/server.js` lines 34–61, 92–128 |
| QA or release engineer | Shell in the service directory | None | `pytest -q` (4 cases); `npm test` (12 cases) | `tests/test_routes.py`; `test/routes.test.js`, `test/security.test.js`, `test/e2e/shipment-flow.test.js` |
| Git client / analysis tooling | Git commands against the parent | None | `git submodule update --init` materialises both pins | `.gitmodules` lines 1–6; gitlinks at `04259f8` and `5b36be8` |

End customers are not actors: there is no storefront, browser asset or session anywhere in the checkout.

**Trust boundaries crossed by a request.**

| Boundary | What crosses it | Checkpoint on the order service | Checkpoint on the warehouse service |
| --- | --- | --- | --- |
| Network socket → process | JSON body, path parameters, headers | None — `app/main.py` contains no `Depends`, middleware or security construct | `authenticate` on three routes only; the other three are anonymous |
| Caller claim → verified caller identity | `Authorization` header, or body and extra headers naming a caller | No caller identity is ever derived | Header only: `req.caller` comes from the matched registry key and nothing else (`src/server.js` lines 53–60) |
| Operator configuration → process | `WAREHOUSE_API_KEYS`, `PORT` | Not applicable — the order service is configured on the `uvicorn` command line | Registry re-parsed from the environment on every authenticated request (`src/server.js` line 53); `PORT` read once at start (`src/index.js` line 2) |
| Parent tree → child tree | Nothing at runtime; only the pinned commit | — | No process spans this boundary; `.gitmodules` carries clone metadata only |

Ten of the thirteen route handlers perform no credential check: all seven order-service routes plus `GET /health`, `POST /inventory` and `GET /inventory`. The three guarded handlers are the warehouse shipment routes, and each one mounts the same middleware as its second argument (`src/server.js` lines 92, 107, 117).

**Process inventory.** Each process below is a complete route lifecycle; the "terminal outcomes" column lists every status the handler can produce after framework-level parsing succeeds.

| ID | Process | Route(s) | Requirement anchor | State written | Terminal outcomes |
| --- | --- | --- | --- | --- | --- |
| P-01 | Liveness probe | `GET /health` (both services) | F-002-RQ-001, F-002-RQ-002 | None | 200 `{"status":"ok"}` |
| P-02 | Account registration | `POST /users` | F-003-RQ-001 … RQ-004 | Insert into `users` keyed by e-mail | 201; 409; 422 |
| P-03 | Credential verification | `POST /login` | F-004-RQ-001 … RQ-003 | None | 200 `{user_id, token}`; 401; 422 |
| P-04 | Catalogue authoring | `POST /products` | F-005-RQ-001 … RQ-004 | Insert into `products` under `uuid4` | 201; 422 |
| P-05 | Catalogue browsing | `GET /products` | F-006-RQ-001, F-006-RQ-002 | None | 200 array |
| P-06 | Order placement | `POST /orders` | F-007-RQ-001 … RQ-006 | Decrement `products[stock]`; insert into `orders` | 201; 400; 404; 409; 422 |
| P-07 | Order retrieval | `GET /orders/{order_id}` | F-008-RQ-001, F-008-RQ-002 | None | 200; 404 |
| P-08 | Inventory intake | `POST /inventory` | F-009-RQ-001 … RQ-005 | Insert into `inventory` keyed by `sku` | 201; 400; 409 |
| P-09 | Inventory listing | `GET /inventory` | F-010-RQ-001, F-010-RQ-002 | None | 200 array |
| P-10 | Credential resolution (cross-cutting) | Guards P-11, P-12, P-13 | F-011-RQ-001 … RQ-006 | `req.caller` on the request object only | Passes to handler, or 401 |
| P-11 | Shipment creation with reservation | `POST /shipments` | F-013-RQ-001 … RQ-006 | Decrement `inventory[quantity]`; insert into `shipments` with `owner` | 201; 400; 401; 404; 409 |
| P-12 | Shipment retrieval | `GET /shipments/:id` | F-014-RQ-001, F-014-RQ-002 | None | 200 projection; 401; 404 |
| P-13 | Shipment dispatch | `POST /shipments/:id/dispatch` | F-015-RQ-001 … RQ-004 | Set `status` and `carrier` in place | 200; 401; 404; 409 |
| P-14 | Process bootstrap | `src/index.js` / `uvicorn` | F-017-RQ-001 … RQ-003 | Binds a listener; prints one banner line | Listening socket, or immediate exit when started through `npm start` |
| P-15 | Verification-suite run | `pytest -q`; `npm test` | F-016-RQ-001 … RQ-004 | Test-owned stores only | 4 passed; 12 passed |

### 4.1.2 Customer Order Journey

Journey J-1 is the order service's end-to-end path: a client registers an account, optionally logs in, authors a product, browses the catalogue, places an order and reads the order back. Its start point is the first request arriving at the uvicorn listener — the listener having been started by the run book command in `services/customer-orders-api/README.md` line 7 — and its end point is either a 201 order that has already reduced catalogue stock, or the 4xx branch that terminates the attempt.

| # | Step | Request | Decision and guard order | Failure and status | State effect | Req |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Register | `POST /users` `{email, password}` | Body coerced by `RegisterRequest`; then `email in users` | 409 `email already registered` | `users[email] = {id, password}` (password stored as received) | F-003 |
| 2 | Log in (optional branch) | `POST /login` `{email, password}` | `users.get(email)` falsy **or** stored password differs | 401 `invalid credentials` for both causes | None — nothing is issued server-side | F-004 |
| 3 | Author product | `POST /products` `{name, price, stock}` | No range or uniqueness guard; only Pydantic type coercion | 422 only (verified: `price: -5, stock: -2` is accepted with 201) | `products[uuid4] = {name, price, stock}` | F-005 |
| 4 | Browse catalogue | `GET /products` | None | — | None; reads live `stock` | F-006 |
| 5 | Place order | `POST /orders` `{product_id, quantity}` | (a) `products.get(product_id)`; (b) `quantity <= 0`; (c) `product["stock"] < quantity`; (d) decrement then insert | 404 `product not found`; 400 `quantity must be positive`; 409 `insufficient stock` | On success: stock reduced by `quantity`, order inserted with `total = round(price × quantity, 2)` | F-007 |
| 6 | Read order back | `GET /orders/{order_id}` | `order_id in orders` | 404 `order not found` | None — orders are write-once | F-008 |

**Decision points.** The three order-placement guards are ordered deliberately and produce different answers for the same request depending on which precondition fails first (`app/main.py` lines 52–59). The order is product existence, then quantity sign, then stock sufficiency, which means an unknown product reports 404 before a nonsense quantity reports 400, and a nonsense quantity reports 400 before an exhausted stock reports 409. Verified against a live listener: after stock reached 0, `quantity: 1` returned 409 while `quantity: 0` returned 400.

| Decision | Condition | Branch taken | Consequence for the journey |
| --- | --- | --- | --- |
| D-01 | E-mail already a key of `users` | 409, journey branch ends | The existing record is untouched; no partial write occurs |
| D-02 | Login pair matches a stored record | 200 with `token-<user_id>` | The token authorizes nothing: no later route reads it (F-004-RQ-003), so the branch is informational |
| D-03 | Product body omits or mistypes a field | 422 with a `detail` array | Framework validation runs before the handler, so no store is touched |
| D-04 | `product_id` absent from `products` | 404 | Terminates before any quantity or stock check |
| D-05 | `quantity <= 0` | 400 | Terminates after the product lookup, before any mutation |
| D-06 | `quantity > product["stock"]` | 409 | Terminates with the balance intact, so the client can retry with a smaller quantity |
| D-07 | All guards pass | 201 order, stock decremented | The order becomes readable through P-07; no rule prevents a second identical order while stock remains |

**Error handling paths.** Two are framework-level and identical for every order-service route: a malformed JSON body answers 422 with `{"type":"json_invalid","loc":["body",1]}` and a missing field answers 422 with `{"type":"missing","loc":["body","password"]}` (both verified against a live listener). The remaining four are the handler's own refusals listed above. No path retries, logs or compensates; the only per-request record of a refusal is uvicorn's default access-log line.

**Journey end states.** Either an order exists with its stock reserved in the order service's own `products` store, or the attempt ended at 400/404/409/422 with both stores unchanged. There is no cancellation, refund, status transition or order listing route, so a created order is final.

### 4.1.3 Warehouse Fulfilment Journey

Journey J-2 is the warehouse side: stock is received, a caller creates a shipment that reserves it, and the owning caller dispatches it and reads it back. Its start point is the process launched through `src/index.js` with `PORT` and `WAREHOUSE_API_KEYS` in the environment, readiness being a 200 from `GET /health`; its end point is a dispatched shipment in its terminal state, or the refusal that ended the attempt.

| # | Step | Request | Decision and guard order | Failure and status | State effect | Req |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Start process | `node src/index.js` (the working path) | `PORT` truthy, else `3000` | Non-numeric `PORT` binds a Unix socket path instead of a TCP port (verified with `PORT=abc`) | Listener bound; one banner line on stdout | F-017 |
| 2 | Receive stock | `POST /inventory` `{sku, name, quantity, reorderLevel?}` (anonymous) | `sku && name && Number.isInteger(quantity) && quantity >= 0`; then `inventory.has(sku)` | 400 `invalid inventory payload`; 409 `duplicate sku` | `inventory[sku] = {sku, name, quantity, reorderLevel: 5}` | F-009 |
| 3 | Resolve credential | Any guarded route | Exactly one `Authorization` field; anchored `^Bearer +([^\s,]+)$`; registry parsed from `WAREHOUSE_API_KEYS`; byte-length gate then `crypto.timingSafeEqual` over every entry | 401 `unauthorized` for all causes, with no reason code | `req.caller` set from the matched registry key | F-011 |
| 4 | Create shipment | `POST /shipments` `{sku, quantity, destination}` | (a) `inventory.get(sku)`; (b) integer and `quantity > 0`; (c) `item.quantity >= quantity`; (d) decrement, mint id, insert | 404 `sku not found`; 400 `quantity must be positive`; 409 `insufficient inventory` | Stock decremented in place; record stores `status: "created"` and `owner: req.caller`; response is the projection without `owner` | F-013, F-012 |
| 5 | Read shipment back | `GET /shipments/:id` | `!shipment || shipment.owner !== req.caller` (one branch) | 404 `shipment not found` — identical for a foreign record and an unknown id | None | F-014 |
| 6 | Dispatch | `POST /shipments/:id/dispatch` | Ownership first, **then** `status !== "created"` | 404 for foreign or unknown (never 409); 409 `shipment cannot be dispatched` for the owner's repeat | `status = "dispatched"`, `carrier = body.carrier || "standard"` | F-015 |
| 7 | Confirm stock | `GET /inventory` | None | — | None — reports the post-reservation balance | F-010 |

**Decision points.** The warehouse journey's decisions are ordered for disclosure control, not only for correctness.

| Decision | Condition | Branch taken | Rationale and consequence |
| --- | --- | --- | --- |
| D-08 | `Authorization` field count ≠ 1 | 401, handler never runs | Counted on `rawHeaders` because Node discards repeated fields, so a second credential is refused rather than silently ignored (F-011-RQ-001) |
| D-09 | Header fails the anchored pattern | 401 | The pattern excludes whitespace and commas, so `Bearer a, Bearer b` is refused rather than parsed to its first entry (verified) |
| D-10 | Registry empty (unset, blank or entry-less `WAREHOUSE_API_KEYS`) | 401 for every shipment request | Fail-closed by construction; T9 empties the variable mid-run and observes exactly this |
| D-11 | Presented token matches no registry entry | 401 | Every entry is compared and only a match is remembered, so a refusal costs the same work as a success |
| D-12 | `sku` not in `inventory` | 404 `sku not found` | Checked before quantity, so a bodiless request resolves as absent rather than malformed (verified) |
| D-13 | Quantity not a positive integer | 400 | `Number.isInteger` rejects `1.5` and the string `"5"` (verified) |
| D-14 | Quantity exceeds the balance | 409 `insufficient inventory` | No decrement and no shipment record, so the caller may retry |
| D-15 | Record unknown or owned by another caller | 404 `shipment not found` | One branch for both, so the route cannot be used to test whether a record exists (T3, T7) |
| D-16 | Owner dispatches a record that is not `created` | 409 `shipment cannot be dispatched` | Ownership is decided first, so a non-owner never learns the state (verified: foreign dispatch of a dispatched record answers 404, not 409) |

**Reservation semantics.** "Reserve" here is a destructive decrement, not a hold (`src/server.js` line 100). Nothing releases it: there is no cancel, expire or return route, so a shipment created and never dispatched permanently consumes its stock, and only a process restart restores the balance.

**Journey end states.** A shipment in `created` or `dispatched` (terminal — no transition out of `dispatched` exists), with the inventory balance already reduced at creation time; or a refusal at 400/401/404/409 leaving both Maps unchanged.

### 4.1.4 The Cross-Service Journey Does Not Exist

No process spans the two services, and the absence is structural rather than incidental:

- **No outbound client.** Neither source tree contains `fetch`, `axios`, `requests`, `httpx` or `http.request` outside its test files; a text sweep of both service directories returns no match in production code.
- **No shared identifier.** The order service mints a `uuid4` `product_id` (`app/main.py` line 42); the warehouse keys stock by the operator-supplied `sku` (`src/server.js` line 86). No route, field or table maps one to the other.
- **Two independent ledgers.** `POST /orders` decrements `products[stock]` (`app/main.py` line 59) and `POST /shipments` decrements `inventory[quantity]` (`src/server.js` line 100). Executing J-1 and J-2 against the same physical goods reserves the same units twice, and neither service can observe the other's balance.
- **One shared contract only.** Both services answer `GET /health` with `{"status":"ok"}`, which is the sole interface they have in common and the readiness probe the Node end-to-end harness polls (`test/e2e/shipment-flow.test.js` line 88).

A genuine order-to-dispatch process would require four things the checkout does not contain: a SKU-to-`product_id` mapping, an outbound client with a timeout and retry policy, a reservation release path for abandoned shipments, and an idempotency key so a retried order cannot reserve twice. Section 1.3.3 records each of these as out of scope for the current system; consequently the only lawful composition of the two journeys is running J-1 and J-2 independently, which is exactly what the two test suites do.


## 4.2 Integration Workflows

Two integration surfaces exist and nothing else: the Git composition that materialises the two service trees, and plain HTTP with JSON bodies that each service answers on its own port. There is no service-to-service call, no broker, no scheduler and no shared store, so "integration" in this repository means a client speaking directly to one of the two processes.

### 4.2.1 Composition and Bootstrap Data Flow

**Leg 1 — Git composition.** `.gitmodules` supplies only `path` and `url` per child; the authoritative revision is the gitlink in the parent tree (`services/customer-orders-api` at `04259f8`, `services/warehouse-catalogue-api` at `5b36be8`). `git submodule update --init` resolves the pin from the parent commit and materialises each child worktree at exactly that commit, independently of the child's branch head. No runtime data flows across this boundary.

**Leg 2 — Process bootstrap.** Each service is started separately, and each reads its own configuration from a different channel:

| Service | Start command (as documented) | Configuration source | Listener | Failure mode observed |
| --- | --- | --- | --- | --- |
| Customer Orders API | `uvicorn app.main:app --host 127.0.0.1 --port 8000` (`README.md` line 7) | The `uvicorn` command line | `127.0.0.1:8000` | Wrong port or host is an operator error; the app itself reads no environment value |
| Warehouse Catalogue API | `node src/index.js` | `PORT` (default `3000`) and `WAREHOUSE_API_KEYS` (`src/index.js` line 2; `src/server.js` line 53) | Runtime default address on `PORT`, because `app.listen(port)` passes no host | `npm start` runs `src/server.js`, which exports the app and never calls `listen`, so it exits 0 without binding (F-017-RQ-002); a non-numeric `PORT` binds a Unix socket path instead of a TCP port |

The warehouse banner reports the configured port rather than the bound one (`src/index.js` line 3), which is why the end-to-end harness reserves a free port itself and hands it to the child instead of relying on `PORT=0`.

**Leg 3 — Request data flow inside a process.** Both services follow the same four stages, with no persistence leg at either end:

| Stage | Order service | Warehouse service |
| --- | --- | --- |
| Parse and validate | FastAPI validates the body against `RegisterRequest`, `ProductRequest` or `OrderRequest` (`app/main.py` lines 8–19); a failure short-circuits with 422 | `express.json()` parses the body (`src/server.js` line 4); there is no schema, so validation is the handler's own boolean expressions (lines 81, 96) |
| Authenticate | No stage exists | `authenticate` runs before the handler on three routes and sets `req.caller` (lines 34–61) |
| Execute and mutate | Handler reads and writes `users`, `products`, `orders` in process memory | Handler reads and writes the `inventory` and `shipments` Maps in process memory |
| Serialise | Framework serialises the returned dict | Handler passes the record through `publicShipment` (lines 65–75), which is the only place a shipment body is built |

**Leg 4 — Egress.** There is none. Neither process opens an outbound connection, writes a file or emits a metric; the warehouse writes one banner line at start (plus a stack trace to stderr when `express.json()` rejects malformed JSON) and the order service relies on uvicorn's default access log, which is the only per-request logging anywhere in the two services.

### 4.2.2 API Interaction Contract

Thirteen routes compose the complete contract; the refusal column lists what a live listener actually returned during verification.

| # | Route | Guard | Request | Success | Refusals |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /health` (order) | None | — | 200 `{"status":"ok"}` | — |
| 2 | `POST /users` | None | `{email, password}` | 201 `{id, email}` | 409 `email already registered`; 422 |
| 3 | `POST /login` | None | `{email, password}` | 200 `{user_id, token: "token-<user_id>"}` | 401 `invalid credentials`; 422 |
| 4 | `POST /products` | None | `{name, price, stock}` | 201 `{id, name, price, stock}` | 422 only; negative `price` or `stock` is accepted |
| 5 | `GET /products` | None | — | 200 array in insertion order | — |
| 6 | `POST /orders` | None | `{product_id, quantity}` | 201 `{id, product_id, quantity, total}` | 404 `product not found`; 400 `quantity must be positive`; 409 `insufficient stock`; 422 |
| 7 | `GET /orders/{order_id}` | None | — | 200 stored order | 404 `order not found` |
| 8 | `GET /health` (warehouse) | None | — | 200 `{"status":"ok"}` | — |
| 9 | `POST /inventory` | None | `{sku, name, quantity, reorderLevel?}` | 201 stored item with `reorderLevel` defaulting to 5 | 400 `invalid inventory payload`; 409 `duplicate sku` |
| 10 | `GET /inventory` | None | — | 200 array in insertion order | — |
| 11 | `POST /shipments` | Bearer | `{sku, quantity, destination}` | 201 projection, `status: "created"` | 401 `unauthorized`; 404 `sku not found`; 400 `quantity must be positive`; 409 `insufficient inventory` |
| 12 | `GET /shipments/:id` | Bearer | — | 200 projection in either state | 401 `unauthorized`; 404 `shipment not found` |
| 13 | `POST /shipments/:id/dispatch` | Bearer | optional `{carrier}` | 200 projection, `status: "dispatched"` | 401 `unauthorized`; 404 `shipment not found`; 409 `shipment cannot be dispatched` |

**Contract properties that a client integration must respect.**

| Property | Rule | Evidence |
| --- | --- | --- |
| Error envelope differs per service | `{"error": …}` from Express, `{"detail": …}` from FastAPI; a body-validation failure yields `detail` as an array of `{type, loc, msg, input}` | `src/server.js` lines 42–124; verified 422 bodies |
| Body parsing is content-type dependent | `express.json()` parses only `application/json`, so a `text/plain` or empty body leaves `req.body` as `{}` and the shipment call answers 404 `sku not found` rather than a parse error | Verified against a live listener |
| Malformed JSON fails outside the envelope | Express's default error handler answers 400 with an HTML error page whose `<pre>` carries the parser message, and prints the stack trace to stderr; FastAPI answers 422 in JSON | Verified on both services |
| Unmatched routes reveal the framework | Express answers its default HTML 404 (with `Content-Security-Policy: default-src 'none'`) for an extra path segment; FastAPI answers JSON `{"detail":"Not Found"}` | T8 in `test/security.test.js`; verified |
| Response shapes are fixed by a projection | A shipment body carries exactly `id`, `sku`, `quantity`, `destination`, `status`, plus `carrier` once dispatched; `owner` is never emitted | `publicShipment`, `src/server.js` lines 65–75; T4 |
| No pagination, filtering, sorting or field selection | Listing routes return whole collections in insertion order | `app/main.py` line 48; `src/server.js` line 90 |
| No versioning, content negotiation or deprecation header | No such header is set or read by either service | Both source files |

### 4.2.3 Event, Message and Batch Processing

None exists. Both services are strictly synchronous request/response, and a text sweep of every production file in both trees returns no occurrence of `setTimeout`, `setInterval`, `process.on`, `EventEmitter`, `cron`, `queue`, `publish`, `subscribe`, `retry`, `fetch(`, `axios`, `requests.`, `http.request` or `websocket`; the sole middleware registered anywhere is `app.use(express.json())` (`src/server.js` line 4).

| Capability | Status | Evidence |
| --- | --- | --- |
| Message broker producer or consumer | Absent | No client dependency in either manifest; no publish or subscribe call in either source tree |
| Webhook or callback emission | Absent | No outbound HTTP client; no callback URL field in any model |
| Scheduled or periodic job | Absent | No scheduler, timer or cron entry; the only code that runs outside a request is the one-line banner in `src/index.js` |
| Background worker or work queue | Absent | Every mutation happens inside the request that triggered it; the process holds no work list |
| Streaming or long-poll endpoint | Absent | All responses are single JSON bodies; no `text/event-stream` or chunked write path |
| Batch import or export | Absent | No file input, no bulk route, no seed or fixture loader; the only way to populate a store is one request per record |
| Retry or dead-letter handling | Absent | No persistence of failed work, so there is nothing to replay |
| Asynchronous constructs anywhere in the repository | Test harness only | `fetch`, `AbortSignal.timeout`, `child_process.spawn` and `net.createServer` appear in `test/e2e/shipment-flow.test.js`; the order-service suite uses only the synchronous `TestClient` |

The absence is architecturally consequential rather than a gap to be filled later: because there is no durable record of a request and no queue, a caller that loses the response to `POST /orders` or `POST /shipments` cannot determine whether the mutation happened, and a duplicate submission reserves stock a second time.


## 4.3 Flowchart Requirements and Validation Rules

A faithful flowchart of this system has to encode two journeys that share no edge, one shared credential subflow, and a large set of refusal terminals. The tables below fix the attributes every diagram in 4.5 must carry, the validation rule behind each decision node, the authorization checkpoints that exist (and the ten handlers where none does), and the only timing figures the repository actually states.

### 4.3.1 Required Attributes of Each Workflow

Each diagram in 4.5 is drawn against the attributes below, so the same facts are not restated in both places.

| Attribute | J-1 Customer order journey | J-2 Warehouse fulfilment journey | P-10 Credential resolution (shared) |
| --- | --- | --- | --- |
| Start point | First request to the uvicorn listener; the process was started by the run-book command | Process launched with `PORT` and `WAREHOUSE_API_KEYS`; readiness proven by a 200 from `GET /health` | Arrival of any request at a guarded route, before the handler |
| End points | 201 order with stock decremented; or 400 / 404 / 409 / 422 with both stores unchanged | Shipment in `dispatched` (terminal) or `created`, with stock already decremented; or 400 / 401 / 404 / 409 with both Maps unchanged | Pass to handler with `req.caller` set; or 401 `{"error":"unauthorized"}` |
| Process steps | Register, log in, author product, browse, place order, read order back | Start, receive stock, resolve credential, create shipment, read back, dispatch, confirm stock | Count fields, match pattern, parse registry, compare tokens, attach caller |
| Decision points | D-01…D-07 (4.1.2) | D-08…D-16 (4.1.3) | D-08…D-11 never surface to the handler; they terminate the request |
| System boundary | The HTTP socket; nothing crosses it inside the journey | The HTTP socket, plus the environment-to-process boundary carrying `WAREHOUSE_API_KEYS` | Same as the route it guards |
| User touchpoints | One actor: the client application developer. The login step is a dead end, so it is not a touchpoint for later steps | Two actors: the anonymous operator for intake and listing, the credentialed shipment caller for create / read / dispatch | Only the credentialed shipment caller |
| Error states | 409 duplicate e-mail, 401 bad credentials, 422 body failure, 404 unknown product, 400 non-positive quantity, 409 insufficient stock, 404 unknown order | 400 invalid payload, 409 duplicate SKU, 401 unauthorized, 404 unknown SKU, 400 non-positive quantity, 409 insufficient inventory, 404 foreign or unknown shipment, 409 repeat dispatch | Six refusal causes, one response |
| Recovery paths | Correct the body or the identifier and resubmit; every refusal is side-effect free, so a retry is safe | Correct the quantity, supply a stocked SKU, or present a valid credential and resubmit; a refused dispatch leaves the record dispatchable | Correct the credential; no lockout, backoff or attempt counter exists to clear |
| Timing constraint | None implemented in the service; the fixture's own bound is 5 s per request and 60 s for the whole end-to-end case | Same; readiness is bounded at 10 s with a 100 ms poll | Runs inline in the guarded request, so it consumes part of the same 5 s bound |
| Persistence point | `users` insert; `products` insert; stock decrement plus `orders` insert | `inventory` insert; stock decrement plus `shipments` insert; `status` / `carrier` overwrite | None — `req.caller` lives only for the request |
| Diagram | 4.5.2 | 4.5.3 | 4.5.4 |

**Diagram conventions used in 4.5.** Swim lanes are subgraphs named for the actor or system that owns the step (client, order service, warehouse service, warehouse caller). Every decision diamond is labelled with its condition, and each outgoing edge carries either the status code it produces or the next step it enters, so a reader can trace a refusal without consulting the tables. Refusal terminals are drawn as their own nodes carrying the exact status and envelope; because several decisions converge on the same 401 or 404, each converging edge is drawn explicitly rather than implied. No diagram shows a compliance gate, a retry loop, a queue or a service-to-service call, because none exists.

### 4.3.2 Validation Rules at Each Step

**Order service.** Pydantic checks types only; every business rule is an `if` in the handler.

| Step | Business rule | Data validation performed | Validation absent (and its consequence) | Evidence |
| --- | --- | --- | --- | --- |
| Register | One account per e-mail string, exact match | `email` and `password` must be present strings; missing field → 422 | No format check (`EmailStr` is imported but unused), no length, no strength, no normalisation; a password is stored exactly as received | `app/main.py` lines 2, 8–10, 27–30 |
| Log in | Stored password must equal the submitted one | Same model as registration, so a missing field is 422 rather than 401 | No hashing, no constant-time comparison, no attempt limit | `app/main.py` lines 33–38 |
| Author product | None beyond field presence | `name: str`, `price: float`, `stock: int` | No non-negative range, no uniqueness, no currency; a verified `{"price": -5, "stock": -2}` returned 201 and stored both values, and the resulting product answered 409 on every order because stock was negative | `app/main.py` lines 12–15, 40–44; F-005-RQ-003 |
| Place order | Product must exist; quantity must be a positive integer; stock must cover it | `quantity: int` — a fractional value answers 422 and a numeric string is coerced | No per-customer limit, no idempotency key, no lock: the sequence at lines 52–59 is read, check, write with no synchronisation, and these `def` handlers are dispatched through AnyIO's worker thread pool (`fastapi/routing.py` line 214), so two concurrent orders can pass the same stock check | `app/main.py` lines 50–67 |
| Total | `round(price × quantity, 2)` | Binary float arithmetic | No currency, tax or minor-unit representation | `app/main.py` line 65 |
| Read order | Identifier must exist | None — the path parameter is an unvalidated string | No ownership check and no listing route | `app/main.py` lines 69–73 |

**Warehouse service.** Validation is written inline; there is no schema layer at all.

| Step | Business rule | Data validation performed | Validation absent (and its consequence) | Evidence |
| --- | --- | --- | --- | --- |
| Inventory intake | SKU and name must be truthy; quantity a non-negative integer | One boolean expression, failing with 400 `invalid inventory payload` without naming the field | `reorderLevel` unvalidated and inert (no code compares it with `quantity`); `sku` has no format or case rule | `src/server.js` lines 80–88 |
| Credential | Exactly one `Authorization` field; `Bearer <token>`; token must be a registry key | Field count on `rawHeaders`, anchored `/^Bearer +([^\s,]+)$/i`, byte-length gate then `crypto.timingSafeEqual` | Registry entries without a colon, or with an empty caller id or token, are skipped silently | `src/server.js` lines 12–61 |
| Create shipment | SKU must exist; quantity a positive integer; stock must cover it | `Number.isInteger(quantity) && quantity > 0`; string quantities are refused | `destination` is free text, never validated and not required; unknown body fields (including `owner`) are ignored | `src/server.js` lines 92–105 |
| Read shipment | Record must exist and be owned by the caller | One combined condition so both refusals answer identically | No listing or search route, so the identifier is the only access path | `src/server.js` lines 107–115 |
| Dispatch | Ownership before state; state must be `created`; carrier defaults to `standard` | `shipment.status !== 'created'` → 409 | `carrier` is stored verbatim whatever its JSON type (a verified `{"carrier": 123}` was stored and echoed as a number) | `src/server.js` lines 117–128; F-015-RQ-004 |
| Projection | Only public fields leave the process | Allow-list construction in one function | Nothing prevents a future internal field from being added to the record; it stays invisible only while `publicShipment` omits it | `src/server.js` lines 65–75 |

**Guard ordering is a rule in both services, not an implementation detail.** In the order service it decides which of 404 / 400 / 409 a caller sees (4.1.2); in the warehouse service it decides whether a non-owner can infer a shipment's state (D-15, D-16).

### 4.3.3 Authorization Checkpoints

Authorization exists in exactly one place — the warehouse shipment routes. The checkpoints below are the complete set; the order service has none, and the login token it issues is presented to no route and validated by nothing.

| Checkpoint | Location | Covers | Decision | Failure response | Regression test |
| --- | --- | --- | --- | --- | --- |
| CP-1 Field count | `authenticate`, lines 38–42 | All three shipment routes | Exactly one `Authorization` field in `rawHeaders` | 401 `{"error":"unauthorized"}` | T1, T2 (two-field case) |
| CP-2 Header shape | Lines 32, 43–45 | All three | Anchored `^Bearer +([^\s,]+)$`, case-insensitive on the scheme | 401 | T2 (seven malformed forms) |
| CP-3 Registry resolution | Lines 12–28, 53 | All three | `WAREHOUSE_API_KEYS` parsed per request; empty registry means refuse | 401, including when the variable is unset or blank | T9 |
| CP-4 Token comparison | Lines 46–57 | All three | Byte-length gate, then `timingSafeEqual` over every entry, no early exit | 401 | T2, plus the implicit constant-work property |
| CP-5 Caller attribution | Lines 58–60 | All three | `req.caller` set from the matched registry key only | Body or header claims never promote a caller | T10 |
| CP-6 Resource ownership | Lines 111, 121 | Read and dispatch | `shipment.owner === req.caller`; foreign and unknown share one branch | 404 `{"error":"shipment not found"}` | T3, T7 |
| CP-7 Guard order | Lines 118–124 | Dispatch | Ownership decided before the state guard | 404 rather than 409 for a non-owner | T7 |
| CP-8 Output projection | Lines 65–75 | All three | Responses assembled by `publicShipment` only | `owner` never emitted | T3, T4, T6, T10; end-to-end line 191 |
| — | Order service | Seven routes | No checkpoint of any kind: no `Depends`, middleware, security scheme or token read | — | No test exercises credentials on this service because none exists |

The ten unguarded handlers are all seven order-service routes plus `GET /health`, `POST /inventory` and `GET /inventory`, so any client that can reach the port can register accounts, author products at arbitrary prices, place orders, and seed or inflate stock.

### 4.3.4 Timing Constraints and SLA Considerations

The services implement no service-level target: no timeout, rate limit, quota, `Cache-Control`, `ETag` policy, pagination bound or circuit breaker appears in either source tree or manifest. The only quantified times in the repository are the end-to-end harness's own bounds, which are therefore the only timing figures a flowchart may cite.

| Constant | Value | Purpose | Where it appears |
| --- | --- | --- | --- |
| `READY_TIMEOUT_MS` | 10 000 ms | Overall readiness deadline for the spawned process | `test/e2e/shipment-flow.test.js` line 12 |
| `READY_ATTEMPT_TIMEOUT_MS` | 2 000 ms | Per health attempt, shrunk to the remaining budget | Line 17 |
| `POLL_INTERVAL_MS` | 100 ms | Pause between readiness probes | Line 13 |
| `REQUEST_TIMEOUT_MS` | 5 000 ms | Each of the five journey requests | Line 18 |
| `STOP_TIMEOUT_MS` | 5 000 ms | Escalation from `SIGTERM` to `SIGKILL` at teardown | Line 14 |
| `TEST_TIMEOUT_MS` | 60 000 ms | Backstop above the 40 s internal worst case (10 s readiness + five 5 s requests + 5 s teardown) | Lines 19–21 |

Work per request is small and bounded only by collection size: every guarded lookup is a single Map or dict operation, while `GET /products` and `GET /inventory` serialize the entire collection and grow linearly with it. Concurrency characteristics differ between the services: Express handlers run on the single JavaScript event loop, and each warehouse mutation is a synchronous block with no `await` between check and write, so it cannot interleave within a process; the order service's synchronous `def` handlers are dispatched through AnyIO's worker thread pool (`fastapi/routing.py` line 214), so the check-then-decrement sequence at `app/main.py` lines 52–59 can interleave and oversell under concurrent orders. Neither service configures a keep-alive, header or request timeout; the `uvicorn` run book passes only `--host` and `--port`.

### 4.3.5 Regulatory and Compliance Checks

No regulatory, audit, retention or confidentiality control is modelled, so a compliant diagram of these workflows contains no compliance gate — drawing one would misdescribe the system.

| Control area | Status | Evidence |
| --- | --- | --- |
| Audit trail | Absent | No route, table or file records who changed what; dispatch mutates the record in place and discards the previous state (`src/server.js` lines 125–126) |
| Refusal logging | Absent | A 401, 404 or 409 leaves no trace beyond uvicorn's access log; the warehouse writes only the startup banner |
| Personal data handling | Minimal and unmanaged | The registration e-mail is the only personal datum stored; it is the key of the `users` dict with the password in clear text beside it (`app/main.py` line 30) |
| Erasure or export | Absent | No delete, purge or export route exists; erasing a registration requires restarting the process |
| Encryption in transit | Absent | Neither service configures TLS; the order service binds loopback, the warehouse service binds the runtime default address |
| Secret handling | Environment only | `WAREHOUSE_API_KEYS` arrives as a plain environment value at spawn and is re-parsed per request; no vault, rotation or expiry mechanism exists beyond restarting the process |
| Payment, tax or invoicing records | Absent | No such field, route or manifest dependency exists |
| Export control, licensing, provenance metadata | Absent | No licence, signature or provenance file is tracked in either child |


## 4.4 Technical Implementation

Every state change in the system is a mutation of a process-local collection performed inside the handler that received the request. There is no journal, no lock, no transaction manager and no recovery log, so the unit of atomicity is the handler's own synchronous code and the unit of durability is the life of the process.

### 4.4.1 State Management

**State model.** Five collections hold all state; four of them hold records whose life cycle is one-way.

| Entity | Collection and key | States | Permitted transitions | Forbidden transitions (and answer) | Evidence |
| --- | --- | --- | --- | --- | --- |
| User | `users`, keyed by e-mail | Registered | Insert on registration | No update, delete or password change; duplicate registration answers 409 | `app/main.py` lines 27–31 |
| Product | `products`, keyed by `uuid4` | Available → stock reduced → exhausted (stock `<= 0`, including negative) | In-place decrement at order time | No restock, no price change, no delete; a product created with negative stock can never be ordered | Lines 40–44, 57–59 |
| Order | `orders`, keyed by `uuid4` | Placed | Insert on placement | No status, cancel, refund or amend; write-once by construction | Lines 60–73 |
| Inventory item | `inventory`, keyed by `sku` | Received → quantity reduced to 0 or below | In-place decrement at shipment creation | No re-intake of an existing SKU (409), no adjustment, no delete, no restock | `src/server.js` lines 79–88, 100 |
| Shipment | `shipments`, keyed by `SHP-<uuid4>` | `created` → `dispatched` | `created` → `dispatched` by the owning caller | `dispatched` → anything (409 to the owner, 404 to a non-owner); no cancel; no re-dispatch | Lines 101–104, 117–128 |
| Caller identity | `req.caller` on the request | Set per request | Set from the matched registry key | Never persisted and never read from the body or another header | Lines 53–60 |
| Test-visible resets | `users`, `products`, `orders`, `inventory`, `shipments` | Cleared between tests | `setup_function` clears the three dicts; the Node suites seed a new SKU per case | No runtime reset route exists | `tests/test_routes.py` lines 6–9; `test/security.test.js` lines 40–50 |

**Persistence points.** Each row is the only place a store is written; every write happens after all of that route's guards have passed, so a refusal never leaves a partial record.

| Store | Created | Written at | Read at | Durable? |
| --- | --- | --- | --- | --- |
| `users` | `app/main.py` line 6, at import | `POST /users`, line 30 | `POST /login`, line 35 | No — process memory only |
| `products` | Line 6 | `POST /products` line 43; stock decrement `POST /orders` line 59 | `GET /products` line 48; `POST /orders` line 52 | No |
| `orders` | Line 6 | `POST /orders` lines 61–66 | `GET /orders/{order_id}` lines 71–73 | No |
| `inventory` | `src/server.js` line 6, at require | `POST /inventory` lines 85–86; decrement `POST /shipments` line 100 | `GET /inventory` line 90; `POST /shipments` line 94 | No |
| `shipments` | Line 7 | `POST /shipments` line 103; status and carrier `POST /shipments/:id/dispatch` lines 125–126 | `GET /shipments/:id` line 108; dispatch line 118 | No |

Because the stores are created at import and destroyed at exit, a restart is a full state loss for every domain in the table, and two instances of the same service cannot see each other's records.

**Caching requirements.** None are specified, and none are implemented as a layer of their own: every read resolves against the live collection, so a stock decrement is visible to the next request with no invalidation step. There is no TTL, no memoisation and no snapshot. Express 4.21.2 adds a weak `ETag` validator to its JSON responses by default, but no handler implements a 304 path or a `Cache-Control` policy, so the header cannot be relied on for freshness; the order service sets neither.

**Transaction boundaries.**

| Boundary | Order service | Warehouse service |
| --- | --- | --- |
| Guard-to-write atomicity | Not atomic: the product read, quantity check, stock check and decrement (lines 52–59) are separate statements, and the synchronous `def` handlers run in AnyIO's worker thread pool (`fastapi/routing.py` line 214), so two concurrent orders can both pass the stock check | Atomic within a process: the handler is one synchronous block on the single event loop with no `await` between check and write, so no other request interleaves (`src/server.js` lines 94–103) |
| Multi-record write | Two writes per successful order (stock decrement, then order insert), with no rollback between them, so an interleaved reader can see reduced stock before the order exists | Two writes per successful shipment (stock decrement, then shipment insert) in the same synchronous block, so the pair is indivisible |
| Cross-process or cross-service boundary | None: no shared store, no outbound call, nothing to coordinate | None |
| Durability boundary | Process memory; the end-to-end harness relies on `SIGTERM` ending the process, since `src/index.js` installs no signal handler | Same |
| Compensating action | None — a placed order cannot be reversed, so the only correction is a new product or a restart | None — a reservation cannot be released, so an abandoned shipment consumes stock permanently |

### 4.4.2 Error Handling

**Retry mechanisms.** The production code contains no retry, backoff, circuit breaker or idempotency construct; the only retry loop in the repository belongs to the test harness, which polls `GET /health` every 100 ms until a 200 arrives or the 10 s readiness deadline expires, shrinking each attempt to the remaining budget (`test/e2e/shipment-flow.test.js` lines 71–110). Because neither create route accepts an idempotency key, a client that retries `POST /orders` or `POST /shipments` after a lost response reserves stock a second time; a refused request, by contrast, is always safe to resend, since every guard runs before any write.

**Fallback processes.** The system's fallbacks are defaults and defaults only — there is no secondary store, provider or code path to fall back to.

| Fallback | Trigger | Value | Consequence |
| --- | --- | --- | --- |
| `reorderLevel` default | Field omitted on intake | `5` (`src/server.js` line 80) | Stored and echoed; no logic reads it |
| `carrier` default | Dispatch body omits `carrier` or sends a falsy value | `"standard"` (line 126) | Recorded as the dispatch carrier |
| `PORT` default | Environment value absent | `3000` (`src/index.js` line 2) | Binds the runtime default address |
| Fail-closed credential registry | `WAREHOUSE_API_KEYS` unset, blank or entry-less | Empty registry | Every shipment request answers 401 — the intended outcome, documented as "fail-closed behaviour, not a fault" in the service README |
| No fallback | Store miss, insufficient stock, foreign record, repeat dispatch | — | The request fails; nothing is substituted, queued or replayed |

**Error notification flows.** Three channels exist, and only one is deliberate.

| Channel | What it carries | Where it is produced | Who can observe it |
| --- | --- | --- | --- |
| HTTP status plus envelope | `{"error": "<reason>"}` from Express; `{"detail": "<reason>"}` from FastAPI; a uniform `{"error":"unauthorized"}` for all six credential refusal causes | Handlers and `HTTPException` raises | The calling client |
| Framework default error page | A 400 HTML page carrying the parser message for malformed JSON, and an HTML 404 for an unmatched route | Express's built-in error handler, because no custom error middleware is registered | The calling client |
| Process output | One startup banner line; an uncaught parser stack trace on stderr; uvicorn's per-request access-log lines | `src/index.js` line 3; the body-parser stack trace; uvicorn's default logging | Whoever holds the process's stdout and stderr |

There is no alerting, metric, health-of-dependency signal or audit record: an operator learns of a failure only by reading the access log or by a client reporting it, and `GET /health` reports a constant regardless of store state.

**Recovery procedures.** Recovery is manual and coarse because nothing is durable.

| Failure | Detection | Recovery procedure | Residual effect |
| --- | --- | --- | --- |
| Process restart or crash | Clients receive connection errors; every store is empty afterwards | Restart the process and re-seed through the API: `POST /inventory` per SKU, `POST /products` per item, re-registration per customer | All prior users, orders, shipments and stock balances are unrecoverable |
| Mis-keyed stock balance | `GET /inventory` shows an unexpected quantity | Only a process restart clears it, because no adjustment, delete or re-intake route exists (a duplicate SKU answers 409) | Every other SKU in the ledger is lost with it |
| Stock consumed by an abandoned shipment | The shipment stays `created` and stock stays reduced | None available: no cancel or release route exists | The units are permanently unavailable until restart |
| Duplicate order created by a retry | `GET /products` shows an unexpected balance; the order appears in no listing route | None: orders cannot be deleted or refunded | Stock stays reduced; the duplicate order is readable only by its id |
| Credential misconfiguration | Every shipment call answers 401 | Correct `WAREHOUSE_API_KEYS` and restart, since the registry is read from an environment fixed at spawn | No per-caller state is lost beyond what the restart already discards |
| Port configuration error | Process exits or binds a Unix socket path instead of a port (verified with `PORT=abc`) | Restart with a numeric `PORT` | None |
| Non-serving start command | `npm start` exits 0 without binding a listener | Use `node src/index.js` instead; the run-book command does not serve traffic (F-017-RQ-002) | None |
| Expense of a failed browser or journey request | The client sees a 4xx with a reason envelope | Fix the request and resend; every refusal is side-effect free | None, because no partial write can occur before the guards pass |


### 4.5.1 High-Level System Workflow

The high-level workflow is a map of two processes that never meet. Each swim lane is an actor or a system boundary; the only edges that leave a lane are HTTP request/response pairs, and the parent repository contributes source materialisation rather than data flow. The two dashed edges into the gap node are deliberate: they record that no call and no shared identifier exist between the ledgers, which is the single most important structural fact in the system.

```mermaid
flowchart TB
    subgraph ParentLane["Parent repository — metadata only"]
        PinOrders["gitlink services/customer-orders-api<br/>pin 04259f8"]
        PinWh["gitlink services/warehouse-catalogue-api<br/>pin 5b36be8"]
    end

    subgraph ClientLane["Client application developer"]
        CReq["Issue a JSON request over HTTP"]
        CRes["Read the JSON response"]
    end

    subgraph OrderLane["Order service process — FastAPI 0.115.6"]
        OStart["uvicorn binds 127.0.0.1 port 8000"]
        ORoutes["7 routes — health, users, login, products, orders"]
        OStore[("users · products · orders<br/>module-level dicts")]
    end

    subgraph OperatorLane["Warehouse operator — anonymous"]
        WReq["Issue a JSON request over HTTP"]
        WRes["Read the JSON response"]
    end

    subgraph CallerLane["Warehouse shipment caller — Bearer token"]
        KReq["Issue a request carrying an Authorization header"]
        KRes["Read the JSON response"]
    end

    subgraph WhLane["Warehouse service process — Express 4.21.2"]
        WStart["node src/index.js binds PORT"]
        WOpen["GET /health · POST /inventory · GET /inventory"]
        WAuth{"authenticate passes?"}
        W401["401 error unauthorized"]
        WShip["POST /shipments · GET /shipments/:id<br/>POST /shipments/:id/dispatch"]
        WStore[("inventory · shipments<br/>module-level Maps")]
    end

    Gap["Integration gap — product uuid4 is not a SKU<br/>no outbound HTTP client in either service"]

    PinOrders -.->|"materialises source at the pin"| OStart
    PinWh -.->|"materialises source at the pin"| WStart
    OStart --> ORoutes
    CReq --> ORoutes
    ORoutes --> OStore
    OStore --> CRes
    ORoutes --> CRes
    WStart --> WOpen
    WReq --> WOpen
    WOpen --> WStore
    WStore --> WRes
    KReq --> WAuth
    WAuth -->|"no"| W401
    WAuth -->|"yes — req.caller set"| WShip
    WShip --> WStore
    WStore --> KRes
    OStore -.->|"no call, no shared store"| Gap
    WStore -.->|"no call, no shared store"| Gap
```

**What the diagram establishes.**

| Element | Reading |
| --- | --- |
| Start points | `uvicorn` binding `127.0.0.1:8000` (`services/customer-orders-api/README.md` line 7) and `node src/index.js` binding `PORT` (`src/index.js` lines 2–3); the Git pins materialise source before either starts |
| System boundaries | Each process is a closed lane: parsing, guards, mutation and serialisation happen inside it, and nothing crosses out |
| User touchpoints | Three lane entries — the client developer, the anonymous operator, the credentialed caller — matching the actor table in 4.1.1 |
| Authorization checkpoint | The single diamond in the warehouse lane; there is no counterpart in the order lane because none exists |
| Error terminal | `401 error unauthorized` is the only refusal drawn at this altitude; route-level refusals appear in 4.5.2, 4.5.3 and 4.5.4 |
| Deliberately absent | Broker, scheduler, cache, database, load balancer and any service-to-service edge — none exists in the checkout |
| Requirement trace | F-002 (health, both lanes), F-011 (the guard diamond), F-017 (warehouse bootstrap), F-001 (the pins) |


### 4.5.2 Customer Order Journey Process Flow

Journey J-1 drawn end to end. Decision labels reuse the identifiers from 4.1.2; the only decision without a counterpart there is the retrieval guard, labelled `R-01`. The 422 gate is drawn once at the top because Pydantic validation is identical for every request that carries a body. All refusal terminals converge on one end state, and the shape of that convergence is the point: no refusal can leave a partial write behind, because every guard runs before the first mutation.

```mermaid
flowchart TD
    Start(["Start — client sends its first request to the order service"])
    Parse{"Body validates against the Pydantic model?"}
    E422["422 detail array — handler never runs"]
    Reg["POST /users with email and password"]
    D01{"D-01 email already a key of users?"}
    E409a["409 email already registered"]
    RegOK["201 id and email returned, password stored as received"]
    Login["POST /login with the same pair — optional branch"]
    D02{"D-02 stored password equals the submitted one?"}
    E401a["401 invalid credentials"]
    LoginOK["200 user_id and token — no route ever reads the token"]
    Prod["POST /products with name, price and stock"]
    ProdOK["201 stored under a fresh uuid4 key"]
    Browse["GET /products — whole catalogue in insertion order"]
    Order["POST /orders with product_id and quantity"]
    D04{"D-04 product_id present in products?"}
    E404a["404 product not found"]
    D05{"D-05 quantity greater than zero?"}
    E400a["400 quantity must be positive"]
    D06{"D-06 stock greater than or equal to quantity?"}
    E409b["409 insufficient stock"]
    Commit["Decrement stock in place, then insert the order record"]
    OrderOK["201 order with total equal to price times quantity rounded to 2"]
    Read["GET /orders with the order id"]
    R01{"R-01 order id present in orders?"}
    E404b["404 order not found"]
    EndOK(["End — order readable, stock already reduced"])
    EndNo(["End — refusal, both stores unchanged"])

    Start --> Parse
    Parse -->|"no"| E422
    Parse -->|"yes"| Reg
    Reg --> D01
    D01 -->|"yes"| E409a
    D01 -->|"no"| RegOK
    RegOK --> Login
    Login --> D02
    D02 -->|"no"| E401a
    D02 -->|"yes"| LoginOK
    LoginOK --> Prod
    Prod --> ProdOK
    ProdOK --> Browse
    Browse --> Order
    Order --> D04
    D04 -->|"no"| E404a
    D04 -->|"yes"| D05
    D05 -->|"no"| E400a
    D05 -->|"yes"| D06
    D06 -->|"no"| E409b
    D06 -->|"yes"| Commit
    Commit --> OrderOK
    OrderOK --> Read
    Read --> R01
    R01 -->|"no"| E404b
    R01 -->|"yes"| EndOK
    E422 --> EndNo
    E409a --> EndNo
    E401a --> EndNo
    E404a --> EndNo
    E400a --> EndNo
    E409b --> EndNo
    E404b --> EndNo
```

**Reading notes.**

| Aspect | Detail |
| --- | --- |
| Actors | One lane in substance: the client application developer. No step in the diagram requires a credential, and the login branch issues a token that no later node consumes (`app/main.py` line 38) |
| Guard order | D-04 before D-05 before D-06 reflects `app/main.py` lines 52–59; reversing the order would change which status a caller sees for a request that fails two conditions |
| State written | Two nodes write: `RegOK` inserts into `users`, and `Commit` performs the only two-record write in the service (stock decrement, then order insert) |
| Missing business rules | No node enforces a non-negative price or stock, so a product authored with negative stock enters the flow and every order against it ends at `D-06` |
| Timing | No node carries a service-side timeout; each request is bounded only by the client's own deadline, which the fixture fixes at 5 s |
| Requirement trace | F-003 (D-01), F-004 (D-02), F-005 and F-006 (product branch), F-007 (D-04 to D-06 and `Commit`), F-008 (`R-01`) |


### 4.5.3 Warehouse Shipment Lifecycle Process Flow

Journey J-2 drawn end to end, from process start to the terminal shipment state. The credential diamond is a single collapsed node that stands for the full decision tree in 4.5.4; every other guard is expanded. The diagram shows the two properties that make this the more consequential of the two journeys: stock is consumed at the moment of creation, and dispatch is a one-way transition available only to the verified owner.

```mermaid
flowchart TD
    StartW(["Start — node src/index.js with PORT and WAREHOUSE_API_KEYS set"])
    Ready["GET /health returns 200 — process is ready"]
    Intake["POST /inventory — anonymous route"]
    I1{"sku and name truthy and quantity a non-negative integer?"}
    E400b["400 invalid inventory payload"]
    I2{"SKU already present in inventory?"}
    E409c["409 duplicate sku"]
    IntakeOK["201 item stored with reorderLevel 5"]
    Ship["POST /shipments with sku, quantity and destination"]
    Auth{"Credential resolution — expanded in 4.5.4"}
    E401b["401 error unauthorized"]
    S1{"D-12 SKU present in inventory?"}
    E404c["404 sku not found"]
    S2{"D-13 quantity a positive integer?"}
    E400c["400 quantity must be positive"]
    S3{"D-14 balance greater than or equal to quantity?"}
    E409d["409 insufficient inventory"]
    Reserve["Decrement the balance, mint SHP uuid, store status created and owner"]
    Created["201 projection without owner"]
    Choice{"Caller's next action"}
    ReadS["GET /shipments with the id"]
    Disp["POST dispatch with an optional carrier"]
    R1{"D-15 record exists and owner matches, on read?"}
    P1{"D-15 record exists and owner matches, on dispatch?"}
    E404d["404 shipment not found for foreign or unknown id"]
    R2{"D-16 status still created?"}
    E409e["409 shipment cannot be dispatched"]
    ReadOK["200 projection in created or dispatched state"]
    Dispatched["Set status dispatched and carrier, default standard"]
    DispOK["200 projection with status dispatched"]
    EndD(["End — shipment dispatched, stock already reduced at creation"])
    EndR(["End — refusal, inventory and shipments unchanged"])

    StartW --> Ready
    Ready --> Intake
    Intake --> I1
    I1 -->|"no"| E400b
    I1 -->|"yes"| I2
    I2 -->|"yes"| E409c
    I2 -->|"no"| IntakeOK
    IntakeOK --> Ship
    Ship --> Auth
    Auth -->|"no credential, malformed, unregistered or registry empty"| E401b
    Auth -->|"passes — req.caller set from the registry key"| S1
    S1 -->|"no"| E404c
    S1 -->|"yes"| S2
    S2 -->|"no"| E400c
    S2 -->|"yes"| S3
    S3 -->|"no"| E409d
    S3 -->|"yes"| Reserve
    Reserve --> Created
    Created --> Choice
    Choice -->|"read back"| ReadS
    Choice -->|"dispatch"| Disp
    ReadS --> R1
    R1 -->|"no"| E404d
    R1 -->|"yes"| ReadOK
    Disp --> P1
    P1 -->|"no"| E404d
    P1 -->|"yes"| R2
    R2 -->|"no — already dispatched"| E409e
    R2 -->|"yes"| Dispatched
    Dispatched --> DispOK
    DispOK --> EndD
    E400b --> EndR
    E409c --> EndR
    E401b --> EndR
    E404c --> EndR
    E400c --> EndR
    E409d --> EndR
    E404d --> EndR
    E409e --> EndR
```

**Reading notes.**

| Aspect | Detail |
| --- | --- |
| Actors | Two lanes in substance: the anonymous operator for intake, and the credentialed caller for creation, read and dispatch. The operator cannot create a shipment, and the caller cannot seed stock on its own behalf of the operator |
| Guard order | `Auth` precedes every handler guard, `S1` precedes `S2` precedes `S3`, and `P1` precedes `R2` so a non-owner never learns the record's state (`src/server.js` lines 94–99, 111, 121–124) |
| State written | `IntakeOK` inserts stock; `Reserve` performs the only two-record write (balance decrement, then shipment insert); `Dispatched` overwrites `status` and `carrier` in place |
| Terminal states | `EndD` is reachable exactly once per shipment; `EndR` covers every refusal and leaves both Maps untouched |
| Recovery | No edge returns from `Dispatched`, and no edge releases a reservation, so an abandoned record at `Created` holds its stock until the process restarts |
| Timing | Readiness is asserted by `GET /health`; no node carries a service-side timeout, and the fixture bounds each request at 5 s |
| Requirement trace | F-009 (`I1`, `I2`), F-011 (`Auth`), F-013 (`S1`–`S3`, `Reserve`), F-014 (`ReadS`, `R1`), F-015 (`Disp`, `P1`, `R2`, `Dispatched`), F-010 (`Ready` and the operator's listing route) |


### 4.5.4 Error Handling Flowcharts

Two error flows matter and they are drawn separately: the security decision tree, which is the only place a refusal is used to withhold information, and the framework-level routing that decides which envelope a failure travels in.

**Authorization and ownership decision tree.** Every refusal cause in this diagram produces the same status and the same body, and the two ownership branches produce an answer identical to the unknown-identifier answer.

```mermaid
flowchart TD
    Req(["Request arrives at a guarded shipment route"])
    C1{"D-08 exactly one Authorization field in rawHeaders?"}
    C2{"D-09 header matches the anchored Bearer pattern?"}
    U1["401 error unauthorized"]
    Parse["Re-parse WAREHOUSE_API_KEYS into a caller registry"]
    C3{"D-10 registry holds at least one entry?"}
    Walk["Walk every entry — byte-length gate, then timingSafeEqual, no early exit"]
    C4{"D-11 any entry matched?"}
    Pass["req.caller set from the matched registry key"]
    Own{"D-15 record exists and owner equals req.caller?"}
    NF["404 shipment not found"]
    State{"D-16 status is created?"}
    OK["Handler completes with a 200 or 201 projection"]
    Conflict["409 shipment cannot be dispatched"]

    Req --> C1
    C1 -->|"no — zero fields, or two or more"| U1
    C1 -->|"yes"| C2
    C2 -->|"no — empty value, bare scheme, wrong scheme, joined credentials"| U1
    C2 -->|"yes"| Parse
    Parse --> C3
    C3 -->|"no — unset, blank or entry-less"| U1
    C3 -->|"yes"| Walk
    Walk --> C4
    C4 -->|"no"| U1
    C4 -->|"yes"| Pass
    Pass --> Own
    Own -->|"no — unknown id or another caller's record"| NF
    Own -->|"yes"| State
    State -->|"no — already dispatched"| Conflict
    State -->|"yes"| OK
```

**Framework-level error routing.** Which envelope a failure carries is decided by the framework, not by the handler, and the two services disagree on every case except a handler's own refusal.

```mermaid
flowchart TD
    In(["Request reaches a listening service"])
    Which{"Which service"}
    FP{"Pydantic body validation passes?"}
    V422["422 detail array"]
    FH["Handler guards run in order"]
    D4["4xx with a detail reason"]
    OK2["2xx with a JSON body"]
    Match{"Express router matches the path?"}
    HTML404["Express default HTML 404"]
    EP{"express.json parses the body?"}
    HTML400["400 HTML error page plus a stderr stack trace"]
    Body["Handler reads body fields — an unparsed body stays empty"]
    WH["Handler guards run in order"]
    E4["4xx with an error reason"]
    OK3["2xx with a JSON body"]

    In --> Which
    Which -->|"FastAPI"| FP
    FP -->|"no"| V422
    FP -->|"yes"| FH
    FH -->|"refusal"| D4
    FH -->|"success"| OK2
    Which -->|"Express"| Match
    Match -->|"no"| HTML404
    Match -->|"yes"| EP
    EP -->|"no — malformed JSON"| HTML400
    EP -->|"yes, or a non-JSON content type that leaves the body empty"| Body
    Body --> WH
    WH -->|"refusal"| E4
    WH -->|"success"| OK3
```

**Reading notes.**

| Aspect | Detail |
| --- | --- |
| Uniform refusals | The four credential branches and the ownership branch converge by design; T1, T2, T3, T6, T7 and T9 assert the exact status and body of each convergence |
| Information withheld | A non-owner cannot distinguish "does not exist" from "belongs to someone else", and cannot reach the 409 state check, so state is not disclosed either (`src/server.js` lines 111, 121–124) |
| Information disclosed | The 409 on a repeat dispatch is available only to the owner, and the byte-length gate leaves one residual signal: how many registry tokens share the presented token's length |
| Caller recovery | Every 4xx is side-effect free, so the caller may correct the request and resend; there is no lockout, attempt counter or backoff to wait out |
| Operator notification | None beyond uvicorn's access log and the warehouse's startup banner; a malformed JSON body is the only case that writes a stack trace to stderr |
| Deliberately absent | No retry loop, no circuit breaker, no dead-letter path and no alerting edge, because no such mechanism exists in either service |
| Requirement trace | F-011-RQ-001 to RQ-005 (four credential branches), F-012-RQ-002 and RQ-003 (ownership before state) |


### 4.5.5 Integration Sequence Diagrams

Both services integrate only with an HTTP client, and the warehouse journey additionally integrates with its own bootstrap because the fixture proves it through a spawned process. The first sequence mirrors `test/e2e/shipment-flow.test.js` message for message; the second is the order journey as a client observes it.

**Shipment fulfilment over loopback, with process bootstrap.** Readiness is polled rather than assumed, every request carries its own deadline, and teardown escalates from `SIGTERM` to `SIGKILL`.

```mermaid
sequenceDiagram
    autonumber
    participant H as Test harness
    participant P as Warehouse process
    participant S as Express app
    participant M as inventory and shipments Maps

    H->>P: spawn node src/index.js with PORT and WAREHOUSE_API_KEYS
    P->>P: app.listen on PORT and print the banner
    loop readiness — poll every 100 ms, 10 s deadline, 2 s per attempt
        H->>S: GET /health
        S-->>H: 200 status ok
    end
    H->>S: POST /inventory with sku, name and quantity
    S->>M: set inventory sku with reorderLevel 5
    S-->>H: 201 stored item
    H->>S: POST /shipments with Bearer token-a
    S->>S: authenticate, then req.caller equals warehouse-a
    S->>M: decrement the balance, then set shipments SHP uuid
    S-->>H: 201 projection with status created and no owner
    H->>S: POST dispatch with Bearer token-a
    S->>M: status dispatched, carrier standard
    S-->>H: 200 projection with carrier
    H->>S: GET shipment with Bearer token-a
    S-->>H: 200 projection with status dispatched
    H->>S: GET /inventory
    S-->>H: 200 array with the remaining balance 6
    H->>P: SIGTERM, then SIGKILL after 5 s
    Note over H,S: Every refusal answers 400, 401, 404 or 409 and leaves both Maps unchanged
```

**Customer order journey as a client observes it.** Five requests, one of which is a dead end: the token from the login step is presented to nothing.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant A as FastAPI app
    participant D as users, products and orders dicts

    C->>A: POST /users with email and password
    A->>D: users email equals id and password as received
    A-->>C: 201 id and email
    C->>A: POST /login with the same pair
    A-->>C: 200 user_id and token — read by no route
    C->>A: POST /products with name, price and stock
    A->>D: products uuid4 equals name, price and stock
    A-->>C: 201 id and product fields
    C->>A: GET /products
    A-->>C: 200 array in insertion order
    C->>A: POST /orders with product_id and quantity
    A->>D: read product, check quantity, check stock, decrement, insert order
    A-->>C: 201 id, product_id, quantity and total
    C->>A: GET /orders with the order id
    A-->>C: 200 stored order
    Note over C,D: No credential is presented at any step, and the service never calls the warehouse
```

**Reading notes.**

| Aspect | Detail |
| --- | --- |
| Participants | The warehouse sequence includes the OS process because bootstrap is part of the contract there; the order sequence needs no such participant, since its run book starts `uvicorn` directly against the app object |
| Timing | 100 ms poll interval, 10 s readiness deadline, 2 s per health attempt, 5 s per request, 5 s shutdown escalation, 60 s test backstop (`test/e2e/shipment-flow.test.js` lines 12–21) |
| Failure reporting | The harness drains both child pipes into one buffer, distinguishes an exit code from a signal, and reports the last health-attempt failure inside its deadline message |
| Boundary | Every arrow crosses the loopback socket; no arrow crosses between the two services, and no callback or webhook returns later |
| Retries | The readiness loop is the only retry; a business request is issued once, and the harness fails the case on the first unexpected status |
| Requirement trace | F-016-RQ-003 (harness bounds and cause reporting), F-017-RQ-001 (bootstrap path), F-009, F-013, F-014, F-015 (the five business messages), F-003 to F-008 (the order sequence) |


### 4.5.6 State Transition Diagrams

Three record lifecycles exist, and all three are one-way. The diagrams are drawn from the handlers rather than from intent: the only assignment to a shipment's `status` is the dispatch line, no code path increases a stock balance, and no route mutates an order after insertion.

**Shipment lifecycle.** `created` and `dispatched` are the only states; the transition out of `created` is available once, to the owner only.

```mermaid
stateDiagram-v2
    [*] --> Created: POST shipments accepted — balance decremented, owner recorded
    Created --> Created: owner reads it — no change
    Created --> Created: refused 401 or 404 — no mutation
    Created --> Dispatched: owner dispatches — status and carrier set
    Dispatched --> Dispatched: owner repeats dispatch — refused 409
    Dispatched --> Dispatched: foreign read or dispatch — refused 404
    Dispatched --> [*]: terminal — no cancel, release or re-dispatch
```

**Stock ledgers.** Both services hold a balance that only ever falls; the two ledgers are separate and neither can restore the other.

```mermaid
stateDiagram-v2
    [*] --> Stocked: product authored with stock n, or inventory received with quantity n
    Stocked --> Stocked: reservation of q where q does not exceed the balance
    Stocked --> Depleted: balance reaches 0
    Depleted --> Depleted: further order or shipment refused 409
    note right of Depleted
        No top-up path exists in either service.
        A mis-keyed balance is cleared only by restarting the process.
    end note
```

**Order and user records.** Write-once by construction: no handler assigns to a stored order or user after insertion.

```mermaid
stateDiagram-v2
    [*] --> Placed: POST orders accepted
    Placed --> Placed: no transition exists — no cancel, amend, refund or status change
    Placed --> [*]: readable only through GET orders with the id
    [*] --> Registered: POST users accepted
    Registered --> Registered: login reads the record and changes nothing
    Registered --> Registered: duplicate registration refused 409
```

**Reading notes.**

| Aspect | Detail |
| --- | --- |
| Transition authority | Only the owner drives `Created --> Dispatched`; the state guard is evaluated after the ownership guard, so a non-owner never causes a state-dependent answer |
| Persistence points | The insert that creates `Created` and the overwrite that produces `Dispatched` are the only writes to a shipment (`src/server.js` lines 101–103, 125–126); no history is retained |
| Reachable anomalies | `Depleted` includes negative balances, because `POST /products` accepts a negative `stock` and the decrement at `app/main.py` line 59 has no floor; a shipment can therefore exist against stock that was never positive |
| Unreachable states | No `cancelled`, `failed`, `returned` or `held` state exists in either service, and nothing models an expiry |
| Recovery | A process restart returns every entity to the initial state by destroying it; there is no state-preserving recovery |
| Requirement trace | F-013-RQ-002 and F-015-RQ-001 to RQ-003 (shipment states and the one-way transition), F-007-RQ-005 and F-013-RQ-006 (balance decrements), F-003 and F-008 (write-once records) |


## 4.6 References

- `README.md` — parent scope statement: metadata-only repository, the two submodules, and the expectation that analysis follows the pinned child commits.
- `.gitmodules` — the two submodule stanzas with `path` and `url` only, and the absence of any branch pin.
- `services/` — the folder holding both services; no shared code, orchestration file, workspace manifest or configuration.
- `services/customer-orders-api/README.md` — the run and test commands (`uvicorn app.main:app --host 127.0.0.1 --port 8000`, `pytest -q`) and the documented analysis gaps that this section's timing and validation claims rely on.
- `services/customer-orders-api/requirements.txt` — the four exact pins (`fastapi==0.115.6`, `uvicorn==0.34.0`, `pytest==8.3.4`, `httpx==0.28.1`).
- `services/customer-orders-api/app/` — the whole order-service package (`__init__.py` empty; `main.py`).
- `services/customer-orders-api/app/main.py` — all seven order-service routes, the three request models, the guard order at lines 52–59, the stock decrement at line 59, the total calculation at line 65, and the three module-level dicts at line 6.
- `services/customer-orders-api/tests/test_routes.py` — the four `TestClient` cases and the `setup_function` store reset that establish the test-visible state-reset path.
- `services/warehouse-catalogue-api/README.md` — the documented credential contract, the fail-closed registry behaviour, the `SHP-<uuid>` identifier change and the remaining analysis gaps.
- `services/warehouse-catalogue-api/package.json` — `express` pinned at `4.21.2`, the `start` script pointing at `src/server.js`, and the `test` script running `node --test`.
- `services/warehouse-catalogue-api/src/` — the warehouse application and its bootstrap.
- `services/warehouse-catalogue-api/src/server.js` — the five data-flow stages and every process in this section: `express.json()` at line 4, the two Maps at lines 6–7, `parseApiKeys` at 12–28, `BEARER_PATTERN` at 32, `authenticate` at 34–61, `publicShipment` at 65–75, and the six routes at 77–128.
- `services/warehouse-catalogue-api/src/index.js` — `PORT` defaulting to `3000`, `app.listen` without a host, and the single startup banner.
- `services/warehouse-catalogue-api/test/` — the three suites whose bounds and assertions this section cites.
- `services/warehouse-catalogue-api/test/routes.test.js` — the single health case confirming the probe contract.
- `services/warehouse-catalogue-api/test/security.test.js` — T1–T10, the executable statement of each authorization checkpoint (CP-1 to CP-8) and of the refusal uniformity this section describes.
- `services/warehouse-catalogue-api/test/e2e/shipment-flow.test.js` — the spawned-process journey, the five timing constants at lines 12–21, the readiness poll at lines 71–110, the teardown escalation at 120–137 and the stock arithmetic at line 248.
- `fastapi/routing.py` line 214 — observed in the installed `fastapi==0.115.6` distribution (not part of the checkout): the `run_in_threadpool` dispatch that makes the order service's check-then-decrement sequence non-atomic.

No web sources were consulted for this section; every statement is grounded in the files above and in direct execution of both services.


# 5. System Architecture

## 5.1 High-Level Architecture

### 5.1.1 System Overview

**Architecture style.** The system is a pair of shared-nothing HTTP services, each a single-process monolith, composed at the repository level rather than at runtime.

- `services/customer-orders-api` is a FastAPI application (`app/main.py`, 73 lines) served by uvicorn. Seven route handlers cover registration, login, catalogue authoring and browsing, order placement and order retrieval, plus a liveness probe.
- `services/warehouse-catalogue-api` is an Express application (`src/server.js`, 130 lines) with two in-process stores, whose listener is started by a three-line bootstrap (`src/index.js`). Six route handlers cover inventory intake and listing, shipment creation, retrieval and one-way dispatch, plus the same liveness probe.
- The parent repository owns no code. `.gitmodules` declares two submodule mounts and the parent tree pins each child at an exact commit (`04259f8` for the order service, `5b36be8` for the warehouse service), so a clone reproduces the analysed source byte for byte.

Internally, both services use the same four-layer request shape: a runtime listener (uvicorn or Node's HTTP server behind Express), a framework router, a request-boundary layer (Pydantic body models on the Python side, the `authenticate` middleware plus inline checks on the Node side), and a handler that reads or mutates a module-level collection. No service layer, repository layer, unit-of-work, dependency-injection container or ORM exists in either tree: the handler is the boundary and the dictionary or Map is the store.

**Rationale for the style.**

| Design pressure | How the style answers it | Evidence |
| --- | --- | --- |
| Two languages, two dependency ecosystems | One manifest and one run command per service, with no shared build, workspace or composite project | `requirements.txt` (4 pip pins); `package.json` (1 npm pin) |
| Reproducible analysis of a moving target | Composition by gitlink, so the analysed code is the pinned code rather than a branch head | `.gitmodules`; `git submodule status` reports `04259f8` and `5b36be8` |
| No operational dependencies to provision | No database, broker, cache, registry or secret store to install; each service starts with an empty in-process state | `app/main.py` line 6; `src/server.js` lines 6–7 |
| Behaviour must be readable line by line | Framework defaults are relied on directly, with no vendor abstraction to trace through | FastAPI routing and Pydantic validation in `app/main.py`; `express.json()` at `src/server.js` line 4 |
| A verifiable authorization contract | Enforcement concentrated in one middleware, one registry parser and one response projection | `src/server.js` lines 12–75 |

**Architectural principles observed in the pinned code.**

- **Shared nothing.** The two processes share no memory, database, cache, queue, secret store or configuration channel. Neither source tree contains an outbound HTTP client, so the only interaction *between* the services is that a human or client can call both.
- **Process-local state is the only persistence** (TC-003). Every collection is created at import or require time and lost on restart.
- **One manifest per service, every direct dependency exact-pinned.** Transitive versions are resolved at install time (TC-001, TC-002).
- **Fail-closed security.** An unset or empty `WAREHOUSE_API_KEYS` yields an empty registry, so the three shipment routes refuse every request instead of opening (SI-001).
- **Ownership is decided before state.** On both the read and the dispatch route, the ownership comparison precedes any state guard, and a foreign record answers exactly what an unknown identifier answers (SI-003).
- **One response projection per resource.** `publicShipment` (`src/server.js` lines 65–75) is the sole construction site for a shipment body, so the internal `owner` field cannot leak through a handler that forgets to strip it (SI-004).
- **Opaque identifiers.** Products, orders and shipments carry random v4 identifiers, so no collection can be enumerated (SI-005).
- **No abstraction over the framework.** Validation is either a Pydantic model or an inline `if`; errors are either `HTTPException` or `res.status(...).json(...)`. There is no error hierarchy, result type or wrapper envelope beyond those.

**System boundaries.**

Inside the boundary of each service sit its HTTP listener, its router, its handlers and its in-process collections. Everything else is external: the clients that call the routes, the operator who supplies environment values, the GitHub remotes the children are cloned from, and the package registries their manifests resolve against.

| Interface | Service | Shape | Credential required |
| --- | --- | --- | --- |
| Ordering surface | Customer Orders API | 7 routes under `/health`, `/users`, `/login`, `/products`, `/orders`; JSON request and response bodies | No — the service has no credential model at all (TC-005) |
| Inventory surface | Warehouse Catalogue API | `POST /inventory`, `GET /inventory` | No — deliberately open (SI-006) |
| Shipment surface | Warehouse Catalogue API | `POST /shipments`, `GET /shipments/:id`, `POST /shipments/:id/dispatch` | Yes — exactly one well-formed `Authorization: Bearer <token>` verified against `WAREHOUSE_API_KEYS` |
| Shared liveness contract | Both | `GET /health` → `{"status":"ok"}` | No |
| Process configuration | Both | `PORT` and `WAREHOUSE_API_KEYS` (warehouse); host and port on the uvicorn command line (orders) | Operator-supplied |
| Repository composition | Parent | `.gitmodules` stanzas plus two gitlinks | Not applicable |

Two boundary facts are easy to miss. First, the only interface the two implementations have in common is the liveness response body (`app/main.py` lines 21–23; `src/server.js` line 77); even the error envelope differs, `{"detail": ...}` against `{"error": ...}` (TC-010, MR-004). Second, FastAPI serves `/openapi.json`, `/docs` and `/redoc` for the order service because `main.py` passes no `docs_url` or `openapi_url`; these are framework defaults, are not mentioned in either run book, and are not asserted by any test.

### 5.1.2 Core Components Table

| Component | Primary Responsibility | Key Dependencies and Integration Points | Critical Considerations |
| --- | --- | --- | --- |
| Customer Orders API application (`services/customer-orders-api/app/main.py`) | The whole ordering surface: registration, login, product authoring and listing, order placement with stock decrement and computed total, order retrieval, liveness | FastAPI 0.115.6, uvicorn 0.34.0, Pydantic v2 body models, `uuid.uuid4`; inbound JSON over HTTP; reads and writes three module-level dicts | No authentication on any route (TC-005); passwords stored in clear text (SI-007); validation is type-level only, so a negative price or stock is accepted (TC-010); stock check and decrement are separate statements, so concurrent orders can oversell (SC-003) |
| Warehouse Catalogue API application (`services/warehouse-catalogue-api/src/server.js`) | Inventory intake and listing, credential-scoped shipment creation, retrieval and dispatch, liveness, and the response projection for shipments | Express 4.21.2, `node:crypto` (`randomUUID`, `timingSafeEqual`), `express.json()`; inbound JSON over HTTP; reads and writes two module-level Maps | Every handler is synchronous, so check-decrement-insert cannot interleave within the process (SC-003); inventory routes are unauthenticated while shipment routes are not (SI-006); `destination` and `carrier` are free text stored verbatim (SI-010) |
| Warehouse process bootstrap (`services/warehouse-catalogue-api/src/index.js`) | Reads `PORT`, binds the listener, prints one startup banner | Node HTTP server via `app.listen`; `PORT` environment value defaulting to `3000` | The only listener in the service; `npm start` runs `src/server.js` instead and serves nothing (TC-007, MR-002); `PORT` is passed unvalidated, so a non-numeric value binds a socket path (TC-008); no host is passed, so the bind address is the runtime default (SC-004) |
| Credential registry and shipment authorization (`src/server.js` lines 12–75) | Parses `WAREHOUSE_API_KEYS` into a caller registry, verifies the bearer credential in constant time, attaches `req.caller`, and projects shipment records for output | `node:crypto.timingSafeEqual`; the process environment, re-read on every authenticated request | Fails closed on an unset, empty or entry-less value (SI-001); the byte-length gate is the residual timing signal (SI-002); the registry is re-parsed rather than cached, so a caller's cost is O(r) in registry entries (PR-007) |
| In-memory state stores (`app/main.py` line 6; `src/server.js` lines 6–7) | The only persistence: `users`, `products` and `orders` dicts in the Python process; `inventory` and `shipments` Maps in the Node process | Python module globals; Node module-level `Map` instances | No cap, eviction, TTL, retention or reset route (SC-002); unshared between instances, so a second process answers 404 for records the first created (SC-001); lost on restart |
| Repository composition metadata (`.gitmodules`, gitlinks, root `README.md`) | Mounts the two children at their exact commits and documents the fixture's intent | Git; two external HTTPS remotes in the `lakshya-blitzy` organisation | The pin, not the branch head, is the contract (MR-003, MR-007); the root has no build, pipeline, container or orchestration file |
| Automated verification suites (`tests/test_routes.py`; `test/routes.test.js`, `test/security.test.js`, `test/e2e/shipment-flow.test.js`) | 16 cases across three tiers: pytest with `TestClient`, Node in-process contract and security tests, and a spawned-process end-to-end journey | pytest 8.3.4 and httpx 0.28.1; Node's built-in `node:test` runner plus `node:net`, `node:path`, `node:child_process` | The e2e harness is the only code that exercises the deployment shape (a spawned process on a real socket); neither suite is gated by a pipeline (MR-006) |

### 5.1.3 Data Flow Description

**There is no inter-service data flow.** No handler in either service calls the other, and no source file in either tree performs an outbound HTTP request. An order created through `POST /orders` and a shipment created through `POST /shipments` reserve stock in two independent ledgers that share neither identifier nor reconciliation mechanism (TC-004). The system's data flow is therefore two independent request pipelines that happen to be analysed together.

**Order-service pipeline.** A request reaches uvicorn, is routed by Starlette to the matching handler, and — for the three `POST` routes that declare a body model — is validated by Pydantic before the handler body runs. A missing or ill-typed field short-circuits to FastAPI's 422 response; the handler then reads or mutates one of the three dicts and returns a plain dictionary, which FastAPI serialises to JSON. Order placement is the only handler with real logic: it looks up the product by UUID (404 when absent), rejects a non-positive quantity (400), rejects a quantity beyond stock (409), decrements `product["stock"]` in place (line 59), mints an order UUID and stores a record whose `total` is `round(price * quantity, 2)`.

**Warehouse pipeline.** A request is parsed by `express.json()` (`src/server.js` line 4) and routed. On the three shipment routes the `authenticate` middleware runs first: it counts `authorization` fields in `req.rawHeaders`, matches the trimmed value against `BEARER_PATTERN`, re-parses `WAREHOUSE_API_KEYS` into a registry, and compares the presented token against each entry with a byte-length gate followed by `crypto.timingSafeEqual`. On success it sets `req.caller` and continues; otherwise it answers `401 {"error":"unauthorized"}` without touching a store. Handlers then mutate a Map and return either the stored record (inventory) or the projected view (shipments).

**The one cross-process flow in the repository is a test.** `test/e2e/shipment-flow.test.js` reserves a free loopback port with a `net` probe, spawns `src/index.js` as a child process with `PORT` and `WAREHOUSE_API_KEYS` in its environment, polls `GET /health` until 200, drives intake → shipment → dispatch → read-back → inventory re-read over TCP with `fetch`, then stops the child with `SIGTERM` and escalates to `SIGKILL` after five seconds. That harness is the only place where the service is addressed across a process boundary.

**Data transformation points.**

| Transformation | Location | Input → Output |
| --- | --- | --- |
| Body validation and model binding | `app/main.py` lines 8–19 (`RegisterRequest`, `ProductRequest`, `OrderRequest`) | Raw JSON → Pydantic model instance, or FastAPI 422 before the handler runs |
| Model to stored record | `app/main.py` line 43 (`payload.model_dump()`) | `ProductRequest` → plain dict stored under the product UUID |
| Money computation | `app/main.py` line 65 | `price` × `quantity` → binary float rounded to two decimals |
| Identifier minting | `app/main.py` lines 29, 42, 60; `src/server.js` line 101 | No value → `uuid4` string, or `SHP-` plus `crypto.randomUUID()` |
| Environment to registry | `src/server.js` lines 12–28, invoked per request at line 53 | `WAREHOUSE_API_KEYS` string → `Map<callerId, token>`, re-derived on every authenticated request |
| Credential to caller identity | `src/server.js` lines 34–61 | `Authorization` header → `req.caller`, the entitlement key stored as `owner` at creation |
| Record to response body | `src/server.js` lines 65–75 | Stored shipment (including `owner`) → five public fields plus `carrier` when defined |
| Inventory arithmetic | `src/server.js` lines 100, 80 | Item quantity → decremented quantity in place; intake defaults `reorderLevel` to `5` |

**Key data stores and caches.** All five collections live in process memory; none is backed by a file, database, volume or external store.

| Collection | Service | Key | Value | Lifecycle |
| --- | --- | --- | --- | --- |
| `users` | Customer Orders API | E-mail string submitted at registration | `{id, password}` — password stored as received | Process lifetime; cleared by `setup_function` in the test suite |
| `products` | Customer Orders API | Product UUID minted at creation | `{name, price, stock}`, mutated in place by order placement | Process lifetime; deleted by no route |
| `orders` | Customer Orders API | Order UUID minted at creation | `{id, product_id, quantity, total}` | Process lifetime; write-once, never mutated after creation |
| `inventory` | Warehouse Catalogue API | Caller-supplied `sku` | `{sku, name, quantity, reorderLevel}`, mutated in place by shipment creation | Process lifetime; no delete or restock route |
| `shipments` | Warehouse Catalogue API | `SHP-<uuid>` | `{id, sku, quantity, destination, status, owner}` plus `carrier` after dispatch | Process lifetime; status moves once, never reversed |

**No cache layer exists** — no in-memory cache, TTL, HTTP cache header, CDN or memoisation. The single repeated computation is the per-request parse of `WAREHOUSE_API_KEYS`, and it is deliberately not memoised: the security suite empties that variable mid-run and observes the effect on the next request (`test/security.test.js` T9, lines 295–311).

### 5.1.4 External Integration Points

| System | Integration Type and Data Exchange Pattern | Protocol and Format | SLA Requirements |
| --- | --- | --- | --- |
| Ordering clients (storefront, back office or script) | Inbound synchronous request/response; the client sends a JSON body and receives the created or fetched resource, a `detail` error, or a framework 422 | HTTP/1.1 with JSON bodies over cleartext, on the interface uvicorn is given on its command line (the run book binds `127.0.0.1:8000`) | None declared (PR-006). No timeout, retry, rate limit or availability target exists in the repository, and the order service cannot authenticate a caller (TC-005, TC-011) |
| Warehouse operator callers (systems that create and dispatch shipments) | Inbound synchronous request/response, machine-to-machine, each call carrying the caller's own bearer credential; the caller identity recorded at creation governs every later read and dispatch | HTTP/1.1 with JSON bodies; `Authorization: Bearer <token>`, anchored pattern refusing whitespace or commas and requiring exactly one credential field | None declared (PR-006). Credential scale is bounded by the registry size, one constant-time comparison per equal-length entry per request (PR-007); no rate limit or lockout exists (SI-008) |
| Operator environment (process configuration) | Out-of-band configuration injection at spawn: `PORT` and `WAREHOUSE_API_KEYS` for the warehouse process; host and port arguments for uvicorn | Environment variables and process arguments; `WAREHOUSE_API_KEYS` is a comma-separated `callerId:token` list | Rotation requires a process restart because the registry is parsed from an environment fixed at spawn (TC-006, MR-002) |
| GitHub child repositories (`lakshya-blitzy/child_one_repo_of_submodule_ABK_7598`, `.../child_two_repo_of_submodule_ABK_7598`) | Build-time VCS pull by `git submodule update --init` or `git clone --recurse-submodules`; no runtime traffic | HTTPS Git protocol, read-only clone of a pinned commit | Not stated; the pin makes an unavailable remote a clone-time failure rather than a runtime one (MR-003) |
| PyPI (via pip) | Build-time dependency resolution for the order service | PEP 508 requirement lines, four exact `==` pins; transitive wheels resolved at install time | Not stated; no lockfile, so a reinstall can resolve different transitive versions (TC-001, MR-006) |
| npm registry (via npm) | Build-time dependency resolution for the warehouse service | `package.json` with one exact pin (`express` `4.21.2`) and no committed lockfile in the service folder | Not stated; the installed tree is not reproducible from the committed files alone (TC-002, MR-006) |

**No third-party service is called at runtime.** There is no payment provider, e-mail or SMS provider, identity provider, object store, message broker, metrics backend or logging service in either tree; the only network endpoints either service exposes are its own routes, and the only network traffic either generates at runtime is nothing at all.


## 5.2 Component Details

### 5.2.1 Customer Orders API (`services/customer-orders-api`)

**Purpose and responsibilities.**

- Own the customer-facing half of the transaction: register an account, verify a credential pair, author and list a product catalogue, place an order against a product with a stock reservation, and read an order back by identifier.
- Enforce referential integrity between orders and products: an order naming an unknown `product_id` is refused with 404 (`app/main.py` lines 52–54).
- Maintain the only numeric invariants in the system: a non-negative stock counter that decrements on order placement, and an order `total` computed as `round(price * quantity, 2)`.
- Authenticate nothing and authorise nothing. The service has no dependency, middleware or security construct, and the `token-<user_id>` value returned by login is consumed by no route (TC-005).

**Technologies and frameworks.**

| Technology | Version and origin | Role in this component | Evidence |
| --- | --- | --- | --- |
| FastAPI | `0.115.6`, exact pip pin | Application object, routing, status codes, request-body validation, serialisation | `requirements.txt` line 1; `app/main.py` line 5 |
| Starlette | 0.41.3, resolved transitively | ASGI routing and request/response handling beneath FastAPI | Not declared; resolved by pip (TC-001) |
| Pydantic | 2.14.x, resolved transitively | Three request models and `model_dump()` | `app/main.py` lines 2, 8–19, 43 |
| uvicorn | `0.34.0`, exact pip pin | ASGI server and process; host and port come from the command line only | `requirements.txt` line 2; `README.md` |
| `uuid` | Python standard library | `uuid4` identifiers for users, products and orders | `app/main.py` lines 3, 29, 42, 60 |
| pytest / httpx | `8.3.4` / `0.28.1`, exact pip pins | Test runner and the transport behind `TestClient` | `requirements.txt` lines 3–4; `tests/test_routes.py` line 1 |

The package is two files: an empty `app/__init__.py` that makes `app.main` importable, and `app/main.py`, which is the entire application. There is no settings module, no dependency-injection provider, no router split by domain, no service or repository module and no `os.environ` read anywhere in the service.

**Key interfaces.**

| Route | Success | Refusals | Effect on state |
| --- | --- | --- | --- |
| `GET /health` | 200 `{"status":"ok"}` | None | None — constant response, no store touched |
| `POST /users` | 201 `{id, email}` | 409 `detail: "email already registered"`; 422 on a missing or ill-typed field | Inserts `users[email] = {id, password}`; the password is stored as received |
| `POST /login` | 200 `{user_id, token}` | 401 `detail: "invalid credentials"`; 422 on body shape | None — read-only lookup, and the returned token is unsigned and unchallenged |
| `POST /products` | 201 `{id, name, price, stock}` | 422 on body shape only; a negative `price` or `stock` is accepted | Inserts `products[uuid] = {name, price, stock}` |
| `GET /products` | 200 array of `{id, name, price, stock}` | None | None — full scan of the dict, unpaged |
| `POST /orders` | 201 `{id, product_id, quantity, total}` | 404 unknown product; 400 `quantity must be positive`; 409 `insufficient stock`; 422 on body shape | Decrements the product's `stock` in place and inserts the order record |
| `GET /orders/{order_id}` | 200 order record | 404 `detail: "order not found"` | None |

Beyond these handlers, FastAPI also serves `/openapi.json`, `/docs` and `/redoc` by default, since `main.py` configures no docs paths.

**Data persistence requirements.** None are met by any external store. The service requires three module-level dictionaries, created at import (`app/main.py` line 6), keyed by e-mail, product UUID and order UUID. Nothing is written to disk, no connection string or driver is configured, and no migration or seed step exists. The requirement is therefore "the process keeps its collections in memory and nothing else", which is satisfied by a restart discarding everything (TC-003).

**Scaling considerations.**

- **No horizontal scale-out.** A second uvicorn worker or a second container starts with empty collections, so a product created on one instance returns 404 on another (SC-001).
- **No concurrency control on stock.** The stock check (line 57) and the decrement (line 59) are separate statements in a synchronous `def` handler executed in a worker thread, with no lock or transaction, so two concurrent orders can both pass the check and oversell (SC-003).
- **No pagination or cap.** `GET /products` materialises the entire catalogue on every call (PR-005), and no collection has an eviction or retention policy (SC-002).
- **Single listener, loopback by default.** The run book binds `127.0.0.1:8000`; the application itself reads no environment value, so the bind address is entirely a deployment decision (SC-004, TC-011).

### 5.2.2 Warehouse Catalogue API (`services/warehouse-catalogue-api`)

**Purpose and responsibilities.**

- Own the warehouse half: receive stock by SKU, list it, reserve stock by creating a shipment, read a shipment back, and dispatch it once.
- Authenticate every shipment operation against an operator-supplied caller registry and scope each shipment to the caller that created it (SI-001 to SI-004).
- Project every shipment response through one function so the internal `owner` field is never serialised (SI-004).
- Provide the same liveness contract as the order service (`GET /health` → `{"status":"ok"}`).

**Technologies and frameworks.**

| Technology | Version and origin | Role in this component | Evidence |
| --- | --- | --- | --- |
| Express | `4.21.2`, exact npm pin | Application object, routing, `express.json()` body parsing, default 404 and error handlers | `package.json` line 6; `src/server.js` lines 2–4 |
| Node.js HTTP server | Node standard library, version unconstrained by the manifest | Listener created by `app.listen(port)` | `src/index.js` line 3; no `engines` field |
| `node:crypto` | Node standard library | `randomUUID()` for shipment identifiers, `timingSafeEqual()` for token comparison | `src/server.js` lines 1, 56, 101 |
| `node:test`, `node:assert/strict`, `node:net`, `node:path`, `node:child_process` | Node standard library | Test runner, assertions, port reservation, path resolution and process spawning | `test/` tree; no test framework dependency |
| CommonJS module system | Runtime default (no `"type"` field) | `require` / `module.exports` across every file | `package.json`; `src/server.js` line 130 |

Two files carry the runtime. `src/server.js` builds the app, registers the middleware and routes and exports the app object (`module.exports = app`, line 130) — it never calls `listen`. `src/index.js` is the only bootstrap: it reads `process.env.PORT || 3000`, calls `app.listen(port, ...)` and prints one banner. The npm `start` script runs `node src/server.js`, which exports and exits, so the documented run path serves nothing (TC-007, MR-002); the working path is `node src/index.js`.

**Key interfaces.**

| Route | Credential | Success | Refusals | Effect on state |
| --- | --- | --- | --- | --- |
| `GET /health` | None | 200 `{"status":"ok"}` | None | None |
| `POST /inventory` | None | 201 stored item `{sku, name, quantity, reorderLevel}` | 400 `invalid inventory payload` when `sku`, `name` or a non-negative integer `quantity` is missing; 409 `duplicate sku` | Inserts `inventory[sku]`; `reorderLevel` defaults to `5` |
| `GET /inventory` | None | 200 array of every stored item | None | None — full scan of the Map, unpaged |
| `POST /shipments` | Required | 201 projected shipment with `status: "created"` | 401 `unauthorized`; 404 `sku not found`; 400 `quantity must be positive`; 409 `insufficient inventory` | Decrements `inventory[sku].quantity` and inserts the shipment with `owner = req.caller` |
| `GET /shipments/:id` | Required | 200 projected shipment | 401 `unauthorized`; 404 `shipment not found` for both an unknown id and a foreign record | None |
| `POST /shipments/:id/dispatch` | Required | 200 projected shipment with `status: "dispatched"` and `carrier` | 401 `unauthorized`; 404 `shipment not found` (ownership decided first); 409 `shipment cannot be dispatched` for a repeat dispatch by the owner | Sets `status` and `carrier` (default `standard`) in place |

**Data persistence requirements.** Two module-level `Map` instances (`src/server.js` lines 6–7) keyed by SKU and by `SHP-<uuid>`. No driver, file, migration or seed step; nothing survives a restart, and no route lists, searches or deletes shipments (TC-013).

**Scaling considerations.**

- **Per-process ledger.** Each instance holds a disjoint inventory and shipment set, so a shipment created on one node answers 404 on another (SC-001); check, decrement and insert run within one synchronous handler turn, which is safe within a process but shared by no two processes (SC-003).
- **Authenticated request cost grows with registry size.** The registry is re-parsed on every authenticated request and each equal-length entry costs one constant-time comparison (PR-007); no connection pool, keep-alive tuning, rate limit or timeout exists (SI-008).
- **One listener per process.** `app.listen(port)` passes no host, so the bind address is the runtime default and cannot be bounded from the code; there is no cluster module, worker forking or graceful-shutdown handler (SC-004). The end-to-end harness relies on that last fact: `SIGTERM` ends the process and releases the port (`test/e2e/shipment-flow.test.js` lines 119–137).
- **Unbounded growth.** Inventory items and shipments accumulate without cap or expiry, and `GET /inventory` returns all of them (PR-005, SC-002).

### 5.2.3 In-Memory State Stores

The stores are not a layer but the persistence model itself, so they are documented as a component. All five collections are created at load time and mutated directly by handlers.

| Collection | Mutation agents | Consistency behaviour | Growth and reset |
| --- | --- | --- | --- |
| `users` (dict, e-mail key) | `POST /users` inserts; `POST /login` reads | Duplicate detection is a single key check before insert (`main.py` line 27) | Unbounded; reset only by process restart, or by `setup_function` in the Python suite |
| `products` (dict, UUID key) | `POST /products` inserts; `POST /orders` mutates `stock` in place; `GET /products` scans | No transaction and no lock around the read-modify-write of `stock` (SC-003) | Never deleted, so a sold-out product stays listed with `stock` at zero |
| `orders` (dict, UUID key) | `POST /orders` inserts; `GET /orders/{id}` reads | Write-once: no route updates or deletes an order | Accumulates one record per successful order |
| `inventory` (Map, SKU key) | `POST /inventory` inserts; `POST /shipments` mutates `quantity` in place; `GET /inventory` scans | The Map's insertion order determines listing order; no restock or delete route exists | Unbounded; a SKU cannot be re-received once created (409) |
| `shipments` (Map, `SHP-<uuid>` key) | `POST /shipments` inserts; dispatch mutates `status` and `carrier`; `GET /shipments/:id` reads | One-way transition guarded inside a single synchronous handler turn | Unbounded; no listing, filter or delete route (TC-013) |

Three consequences follow from this design and are visible in the code rather than inferred. First, identifiers are the only lookup path for products, orders and shipments, so a lost identifier is an unrecoverable record. Second, because dispatch mutates the stored object, the `owner` field remains attached for the lifetime of the process and stays the entitlement key for every later read. Third, because stores are module-level, the Node suites share them across cases: `test/security.test.js` seeds a fresh SKU per case (`SKU-<pid>-<n>`, lines 36–48) rather than resetting the Maps, while the Python suite imports the three dicts and clears them in `setup_function` (`tests/test_routes.py` lines 2, 6–9).

### 5.2.4 Credential Registry and Shipment Authorization

This component is the system's only security mechanism. It comprises `parseApiKeys` (`src/server.js` lines 12–28), the `BEARER_PATTERN` constant (line 32), the `authenticate` middleware (lines 34–61) and the `publicShipment` projection (lines 65–75).

**Processing sequence for every shipment request.**

1. Count entries in `req.rawHeaders` whose name is `authorization` (case-insensitive). Anything other than exactly one is refused, because Node keeps only the first of repeated `Authorization` fields and would otherwise silently drop a second credential.
2. Match the trimmed header against `/^Bearer +([^\s,]+)$/i`. An empty value, a bare scheme, a wrong scheme, an empty token or two joined credentials all fail this anchored pattern rather than being partially parsed.
3. Parse `process.env.WAREHOUSE_API_KEYS` into a `Map<callerId, token>`: split on commas, trim each entry, take everything before the first colon as the caller id and everything after it as the token, and drop entries missing either part. An absent, non-string or entry-less value yields an empty registry.
4. Compare the presented token's UTF-8 buffer against every entry: skip entries whose byte length differs, then call `crypto.timingSafeEqual`. The loop never breaks early, so a refusal costs the same work as a success, and the length gate prevents the 500 that `timingSafeEqual` would otherwise throw and thereby disclose the expected length (SI-002).
5. On a match, set `req.caller` to the matched caller id; otherwise answer `401 {"error":"unauthorized"}` before any handler runs.

**Rejection and admission ladder.**

| Condition | Response | Where |
| --- | --- | --- |
| Zero or more than one `authorization` field | 401 `{"error":"unauthorized"}` | `src/server.js` lines 38–42 |
| Header absent, empty, non-string or failing the anchored pattern | 401 `{"error":"unauthorized"}` | lines 43–45 |
| Registry empty (unset, empty or entry-less `WAREHOUSE_API_KEYS`) | 401 `{"error":"unauthorized"}` | lines 53–58 |
| Token matches no entry | 401 `{"error":"unauthorized"}` | lines 53–58 |
| Token matches, but the record is absent or owned by another caller | 404 `{"error":"shipment not found"}` — identical body and status for both | lines 111–113, 121–123 |
| Owned record in the wrong state (repeat dispatch) | 409 `{"error":"shipment cannot be dispatched"}` | line 124 |

Ownership is deliberately evaluated before the state guard on the dispatch route, so a non-owner cannot learn from a 409 that a record exists or that it has already been dispatched (SI-003). `req.caller` is the only source of ownership: the create handler reads only `sku`, `quantity` and `destination` from the body, so a body or header naming another caller changes nothing (T10).

### 5.2.5 Component Interaction Diagram

```mermaid
flowchart TB
    subgraph Consumers
        OrderClient["Ordering client<br/>no credential"]
        WarehouseCaller["Warehouse caller<br/>Bearer token"]
    end
    subgraph OrdersProcess["Customer Orders API process<br/>uvicorn, host and port from the command line"]
        OrderRouter["Starlette router<br/>7 handlers"]
        OrderModels["Pydantic body models<br/>Register, Product, Order"]
        OrderStore[("users / products / orders<br/>module-level dicts")]
        OrderRouter --> OrderModels
        OrderRouter --> OrderStore
    end
    subgraph WarehouseProcess["Warehouse Catalogue API process<br/>node src/index.js, PORT"]
        WarehouseRouter["Express router<br/>6 handlers, express.json()"]
        Authenticate["authenticate middleware"]
        Registry["parseApiKeys<br/>plus timingSafeEqual"]
        Projection["publicShipment projection"]
        WarehouseStore[("inventory / shipments<br/>module-level Maps")]
        WarehouseRouter --> Authenticate
        Authenticate --> Registry
        WarehouseRouter --> Projection
        WarehouseRouter --> WarehouseStore
    end
    OrderClient --> OrderRouter
    WarehouseCaller --> WarehouseRouter
    OrderStore -. "no shared store, no call, no shared identifier" .-> WarehouseStore
```

**Reading the diagram.** The two processes are siblings, not tiers: there is no edge between them. Ten of the thirteen handlers require no credential (SI-006), and the dashed link records an absence rather than a dependency — the two ledgers hold the same physical stock under two incompatible keys (TC-004).

### 5.2.6 State Transition Diagrams

**Shipment record.** `status` is the only state field in the system and it moves once.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Created : POST /shipments for a verified caller
    Created --> Dispatched : POST dispatch by the owner, carrier recorded
    Dispatched --> [*] : process restart discards all state
    note right of Dispatched
        A repeat dispatch answers 409, a non-owner answers 404, and no route reverses, deletes or re-opens the record
    end note
```

**Inventory quantity.** The stock counter has no explicit state machine; it moves monotonically downward through `item.quantity -= quantity` (`src/server.js` line 100) and is refused with 409 when the requested quantity exceeds it. Intake is the only increase and happens once per SKU, because a duplicate SKU is refused (line 84). There is no restock route, so a quantity can only reach zero and stay there.

**Order record.** `orders` entries are write-once: created by `POST /orders` and never mutated, so the order lifecycle has no transitions to model. The stock decrement performed in the same handler is the only state change an order causes (see 5.2.1).

### 5.2.7 Sequence Diagrams for Key Flows

**Order placement with stock reservation** — the order service's only multi-branch flow.

```mermaid
sequenceDiagram
    autonumber
    participant Client as Ordering client
    participant Router as FastAPI router
    participant Model as OrderRequest validation
    participant Handler as create_order
    participant Store as products and orders dicts
    Client->>Router: POST /orders with product_id and quantity
    Router->>Model: bind and validate body
    alt body missing or ill-typed
        Model-->>Client: 422 detail array, handler never runs
    else body valid
        Model->>Handler: OrderRequest instance
        Handler->>Store: products.get(product_id)
        alt product absent
            Handler-->>Client: 404 product not found
        else quantity not positive
            Handler-->>Client: 400 quantity must be positive
        else stock below quantity
            Handler-->>Client: 409 insufficient stock
        else stock sufficient
            Handler->>Store: stock minus quantity, orders[order_id] stored
            Handler-->>Client: 201 id, product_id, quantity, rounded total
        end
    end
```

**Shipment creation behind the credential check** — the warehouse service's only authenticated write.

```mermaid
sequenceDiagram
    autonumber
    participant Caller as Warehouse caller
    participant Router as Express router
    participant Auth as authenticate
    participant Registry as caller registry parse
    participant Handler as shipment handler
    participant Store as inventory and shipments Maps
    Caller->>Router: POST /shipments with Authorization Bearer token
    Router->>Auth: middleware before the handler
    Auth->>Auth: count authorization fields in rawHeaders
    alt not exactly one field, or header fails the anchored pattern
        Auth-->>Caller: 401 unauthorized
    else exactly one well-formed header
        Auth->>Registry: parseApiKeys of WAREHOUSE_API_KEYS
        Registry-->>Auth: callerId to token entries
        Auth->>Auth: length gate then timingSafeEqual on every entry
        alt no entry matches
            Auth-->>Caller: 401 unauthorized
        else an entry matches
            Auth->>Handler: next with req.caller set
            Handler->>Store: inventory.get(sku) then decrement and store shipment with owner
            Handler-->>Caller: 201 projected shipment, owner never emitted
        end
    end
```

**Dispatch and read-back.** The dispatch route follows the same middleware path, then evaluates ownership before state: a foreign record answers the same 404 as an unknown identifier, and only the owner's dispatch of a `created` record sets `status` and `carrier` and answers 200 (`src/server.js` lines 117–128). The whole sequence — intake 10 units, ship 4, dispatch, read back, re-list inventory at 6 — is asserted end to end over a real socket in `test/e2e/shipment-flow.test.js` lines 139–251.


## 5.3 Technical Decisions

### 5.3.1 Architecture Style Decision

**Decision.** Run two independently deployable, single-process HTTP services — one FastAPI, one Express — composed into one repository by gitlink, with no shared runtime component of any kind. Each process owns its language, its manifest, its collections and its listener; the only thing shared is the shape of a liveness response.

**What the choice buys.**

- **No operational surface.** There is nothing to provision, connect, migrate or monitor on the data path: starting a process is the whole deployment (TC-003).
- **Independent, reproducible builds.** Each manifest resolves on its own; neither service can break the other's dependency graph (TC-001, TC-002).
- **Line-by-line legibility.** Every behaviour traces to a framework default or a handler statement, which is what makes the authorization contract auditable (5.2.4).
- **Complete failure isolation.** A crash or restart of one service affects neither the other's availability nor its data.

**What it costs.**

- **No end-to-end business process.** An order and the shipment that would fulfil it share no identifier and no code path, so order-to-dispatch cannot be traced or reconciled (TC-004, AS-006). The two stock ledgers can both reserve the same physical units.
- **Duplicated conventions that no code enforces.** The liveness body, the error envelope and the test harness exist twice; changing one without the other leaves the pair inconsistent (MR-004).
- **No shared type or contract artefact.** There is no OpenAPI file, schema registry or code generation connecting the two APIs; the FastAPI-generated `/openapi.json` describes the order service only and is consumed by nothing.

| Alternative the code does not take | What it would require | Consequence of the current choice |
| --- | --- | --- |
| One modular monolith in a single language | Rewriting one service in the other's stack; a shared routing and validation model | Two ecosystems and two manifests to maintain, but each service stays independently installable |
| Services integrated over a message broker or queue | A broker to provision; producer and consumer code; delivery, retry and dead-letter semantics | No asynchrony, no eventual consistency, and no way for a reservation in one ledger to reach the other |
| A shared relational database behind both services | A schema spanning products, orders, inventory and shipments; a driver in each manifest; migrations | No schema, no migrations and no connection management — and no durability either (SC-001) |
| Packaging the pair into images and an orchestration unit | A Dockerfile per service, an orchestrator, health-check wiring, TLS termination | Nothing defines how the two run together; the checkout contains no container, pipeline or provisioning file (3.6.4) |

### 5.3.2 Communication Pattern Decision

**Decision.** Synchronous request/response over HTTP with JSON bodies, inbound only. Neither service originates a network call, and the only protocol-level coupling between them is that both answer `GET /health` with the identical body.

**Consequences.**

- **Every multi-step journey is orchestrated by the client.** There is no server-side workflow engine; a caller that wants intake → shipment → dispatch drives three requests itself, as the end-to-end harness does.
- **No retry, idempotency key, correlation identifier or delivery guarantee exists.** Repeating `POST /orders` or `POST /shipments` creates a second record and decrements stock a second time; only dispatch is naturally idempotent in the sense that a repeat is refused with 409 rather than applied twice.
- **Failures surface as status codes only.** There is no dead-letter path, no compensating action and no queue to absorb a partially completed journey — if a shipment is created and dispatch fails, the reservation persists.
- **The transport is cleartext.** No TLS listener, proxy configuration, CORS policy or cookie/session handling exists in either tree (TC-011), so confidentiality depends entirely on a terminator that the repository does not provide.

| Pattern the code does not use | Where it would have applied | Why the current pattern still holds |
| --- | --- | --- |
| Event or message-driven integration | Order placement announcing a reservation to the warehouse | Requires a broker and a shared identifier, neither of which exists (TC-004) |
| GraphQL or RPC with a generated schema | Catalogue and inventory queries | Two REST surfaces with fixed shapes cover every read in the system; the FastAPI-generated schema is not consumed |
| Choreographed saga with compensation | Releasing a shipment reservation when an order is abandoned | No route releases stock; the only way to undo a reservation is to restart the process |

### 5.3.3 Data Storage Rationale

**Decision.** Hold all state in module-level Python dictionaries and Node `Map` instances, created at import or require time, with no persistence layer at any level.

**What the choice buys.** Keyed reads and writes are O(1) and listings O(n) with no I/O in the request path, so response work is bounded by serialisation alone (PR-004). There is no schema to migrate, no connection to pool, no credential to manage and no store to operate; the services start with a defined, empty state and a restart is a complete reset.

**What it costs.**

- **Loss on restart** of users, products, orders, inventory and shipments.
- **No sharing between instances**, which rules out horizontal scale-out without a new store (SC-001).
- **Unbounded growth** with no cap, eviction, TTL or administrative reset (SC-002).
- **No cross-collection transaction**, which is what allows order placement to oversell under concurrency (SC-003).

| Storage alternative | Fit against the pinned code | Blocking obstacle |
| --- | --- | --- |
| Relational database with transactions | Would fix durability, sharing and the oversell race in one change | Requires a schema, a driver in both manifests, migrations and a provisioning step; none exists today |
| Document store keyed by identifier | Natural match for the existing key-value access patterns | Same provisioning and dependency gap, and it would need a decision about the two identifier spaces (TC-004) |
| File-backed snapshot or append-only log | The smallest change that survives restart | Introduces concurrency, locking and corruption-handling concerns that the current synchronous handlers never face |
| Durable queue as the system of record | Would decouple reservation from fulfilment | Presumes the inter-service integration the system does not have (5.3.2) |

### 5.3.4 Caching Strategy

**Decision.** No cache exists at any tier: no in-process cache, no memoised configuration, no TTL, no `Cache-Control` or `ETag` header, no reverse proxy and no CDN. Reads are served directly from the module-level collections.

**Justification recorded in the code.** The read path is already in memory, so a cache would add an invalidation problem without removing measurable work (PR-004). The one repeated computation — parsing `WAREHOUSE_API_KEYS` into a registry on every authenticated request (`src/server.js` line 53) — is deliberately not memoised: the security suite empties that environment value mid-run and asserts that the very next request is refused and that restoring the value restores service (`test/security.test.js` T9, lines 295–311). Memoising the registry would break that property unless invalidation were added alongside it.

**Two limits of that justification.** First, an environment value cannot change in a running deployment process, so re-parsing per request does not deliver rotation without a restart (TC-006) — it buys test observability, not operational flexibility, and it costs O(r) work plus one constant-time comparison per equal-length entry on every authenticated call (PR-007). Second, nothing caches at the HTTP layer, so every listing is regenerated in full and the payload of `GET /products` or `GET /inventory` grows linearly with stored records (PR-005).

| Cache tier | Status | Consequence for a change |
| --- | --- | --- |
| Application-level cache | Absent | Any future cache must be invalidated by the same handlers that mutate the five collections, which are the only mutation sites |
| Configuration or registry memoisation | Absent by intent | Adding it requires an invalidation path, or T9's guarantee is lost |
| HTTP response caching | Absent — no cache headers are set | Clients cannot validate or reuse a response; every read is a full round trip |
| Shared cache (Redis or equivalent) | Absent | Would be the first external component in the system, and would not help while state itself is process-local |

### 5.3.5 Security Mechanism Selection

**Decision.** Authenticate warehouse shipment operations with a static, operator-supplied bearer registry compared in constant time, scope each shipment to the caller that created it, and emit responses through a single projection. Authenticate nothing on the order service.

| Control | Mechanism in the code | Alternative not taken | Tradeoff accepted |
| --- | --- | --- | --- |
| Caller authentication | Comma-separated `callerId:token` registry from `WAREHOUSE_API_KEYS`, re-parsed per request; anchored `Bearer` pattern; exactly one credential field (SI-001) | Signed tokens (JWT), OAuth client credentials, mTLS | No signing key, introspection endpoint or revocation list to manage; but no per-token expiry, claims or scopes, and rotation needs a restart (TC-006) |
| Token comparison | Byte-length gate then `crypto.timingSafeEqual` over every entry, never breaking early (SI-002) | Hashing the presented token and comparing digests, or keying a map by token | Refusals cost the same work as successes; the residual signal is only how many registry tokens share the presented length |
| Ownership check | `owner` recorded from `req.caller`, compared before any state guard; foreign record answers the same 404 as an unknown identifier (SI-003) | 403 for a foreign record, or a per-caller route namespace | A caller cannot distinguish "not yours" from "does not exist"; the cost is that legitimate ownership failures are indistinguishable from typos |
| Identifier opacity | `uuid4` for users, products and orders; `SHP-` plus a v4 UUID for shipments (SI-005) | Sequential identifiers, which the fixture explicitly moved away from | Identifiers cannot be walked or enumerated; the cost is that support cannot infer creation order from an identifier |
| Response hygiene | One `publicShipment` constructor for every shipment body, with `owner` never emitted (SI-004) | Stripping fields in each handler, or serialising the stored object | A future field is hidden until explicitly projected; the cost is that adding a field requires touching the projection |
| Customer identity | None — no middleware, dependency or session; `token-<user_id>` is returned by login and consumed by nothing (TC-005, SI-007) | Password hashing plus a signed session or bearer token, validated by `Depends` | Any caller can register, author products and place orders; passwords are compared in clear text (SI-007) |
| Secret handling | Environment value supplied at spawn, never logged, never committed (SI-009) | Vault or secret-manager integration | No dependency on a secret store; the secret is visible to anything that can read the process environment |

**One structural observation.** The order service's lack of any control is not an oversight in one handler but an absence at every layer: there is no `Depends`, no middleware, no exception handler and no `token` reference anywhere in `services/customer-orders-api` outside the login response. Treating the two APIs as one security domain is therefore incorrect — only the warehouse surface has a credential model, and it uses it for exactly three routes.

### 5.3.6 Architecture Decision Records

| ID | Decision | Status | Consequence |
| --- | --- | --- | --- |
| ADR-01 | Compose the two services by gitlink rather than by package, bundle or monorepo tooling | In force (`.gitmodules`; pins `04259f8`, `5b36be8`) | A clone reproduces the analysed code exactly; the children carry independent histories and must be updated deliberately (MR-003, MR-007) |
| ADR-02 | Keep each service a single-process monolith with no internal layering beyond router, boundary and handler | In force (`app/main.py`; `src/server.js`) | Handlers are directly testable and readable; business logic cannot be reused outside HTTP, and there is no seam for a non-HTTP caller |
| ADR-03 | Persist nothing; hold all five collections in process memory | In force (`main.py` line 6; `server.js` lines 6–7) | Zero operational dependencies, and total data loss on restart with no scale-out path (SC-001, SC-002) |
| ADR-04 | Integrate the two services not at all; clients orchestrate any journey | In force (no outbound client in either tree) | No shared identifier or reconciliation; the two stock ledgers can contradict each other (TC-004, AS-006) |
| ADR-05 | Authenticate warehouse callers with a static bearer registry read from the environment, failing closed | In force (`server.js` lines 12–61; T9) | A misconfigured deployment denies rather than exposes (SI-001); rotation requires a restart and there is no per-token metadata (TC-006) |
| ADR-06 | Compare tokens in constant time over every entry, behind a byte-length gate | In force (`server.js` lines 53–57; SI-002) | Refusal cost matches success cost; the residual signal is confined to token length |
| ADR-07 | Answer a foreign record exactly as an unknown identifier, and evaluate ownership before state | In force (`server.js` lines 111–113, 121–123; T3, T7) | Neither route works as an existence or state oracle; callers cannot distinguish authorisation failure from absence |
| ADR-08 | Mint opaque identifiers rather than sequential ones | In force (`main.py` lines 29, 42, 60; `server.js` line 101; T5) | Collections cannot be enumerated; identifiers carry no ordering information |
| ADR-09 | Build every shipment body in one projection function that never emits `owner` | In force (`server.js` lines 65–75; T4, T10) | Internal attribution cannot leak from a handler that forgets to strip it; every new field must be added to the projection |
| ADR-10 | Rely on framework defaults for validation, parsing, 404 handling and error envelopes rather than adding handlers | In force (no `exception_handler`, no Express error middleware) | Behaviour is predictable and traceable, but the two services disagree on the error envelope and unmatched routes answer HTML (5.4.3, MR-004) |
| ADR-11 | Leave authentication off the order service and off the inventory routes | In force (`main.py`; `server.js` lines 77–90) | Ten of thirteen handlers are open, so anything that can reach the port can write a product, an order or a stock receipt (SI-006) |
| ADR-12 | Verify the deployment shape by spawning the real process in the end-to-end suite | In force (`test/e2e/shipment-flow.test.js`) | Bootstrap, port binding and signal handling are exercised rather than mocked; the suite is slower and needs a modern Node runtime (PR-001 to PR-003, MR-006) |

### 5.3.7 Decision Tree for Request Admission

The tree below records the order in which the pinned code makes its admission decisions for a warehouse request. Branch order matters: the credential decision precedes identifier interpretation, and ownership precedes state.

```mermaid
flowchart TD
    Start["Incoming warehouse request"] --> RouteKnown{Matches a registered route?}
    RouteKnown -->|No| Default404["Express default 404 with HTML body"]
    RouteKnown -->|Yes| Guarded{One of the three shipment routes?}
    Guarded -->|No| OpenHandler["Health or inventory handler<br/>no credential consulted"]
    Guarded -->|Yes| FieldCount{Exactly one authorization field?}
    FieldCount -->|No| Unauthorized401["401 unauthorized, store untouched"]
    FieldCount -->|Yes| Pattern{Matches anchored Bearer pattern?}
    Pattern -->|No| Unauthorized401
    Pattern -->|Yes| TokenMatch{Registry entry of equal length and equal bytes?}
    TokenMatch -->|No| Unauthorized401
    TokenMatch -->|Yes| Owned{Record exists and owner equals caller?}
    Owned -->|No| NotFound404["404 shipment not found"]
    Owned -->|Yes| StateOk{State permits the operation?}
    StateOk -->|No| Conflict409["409 shipment cannot be dispatched"]
    StateOk -->|Yes| Success["200 or 201 projected shipment body"]
```

The same reading applies to the order service, where the tree collapses to two questions: does the body bind, and does the requested product exist with enough stock. No branch inspects a credential, because none is presented or expected (TC-005).


## 5.4 Cross-Cutting Concerns

### 5.4.1 Monitoring and Observability

Observability is effectively absent. The only signal either service emits is a constant liveness response, and the only statement that reaches a log sink is one startup banner (`src/index.js` line 3), which is why the constraint register records observability as a single line of code (TC-012).

| Capability | Status | Evidence | Operational consequence |
| --- | --- | --- | --- |
| Liveness probe | Present on both services: `GET /health` → `{"status":"ok"}` | `app/main.py` lines 21–23; `src/server.js` line 77 | A supervisor can tell that the process is accepting connections; it cannot tell anything else |
| Readiness versus liveness distinction | Absent — one route serves both purposes | Same handlers | Safe only because there is no dependency to be unready: the stores are in-process and there is nothing to warm |
| Dependency health reporting | Not applicable and not implemented | No external dependency exists (5.1.4) | A probe that reported dependency health would have nothing to report |
| Metrics (counters, histograms, latency) | Absent | No metrics library in either manifest; no instrumentation in either source tree | Refusal rates, stock levels, shipment counts and latency are unmeasured outside the test suite |
| Alerting and dashboards | Absent | No configuration file of any kind in the checkout | An outage is noticed by a caller, not by the system |
| Distributed tracing | Absent | No tracer, no span, no correlation identifier | A journey spanning both APIs cannot be reconstructed; each request stands alone |
| Audit trail | Absent | No persistence and no log statement per request | No record of who created a shipment, who was refused, or what stock existed at any past moment |
| Health-check authentication | None — the probe is open on both services | `src/server.js` line 77; `app/main.py` line 21 | The probe reveals only that the process is alive, which is why leaving it open is low risk |
| Probe fidelity | Constant body, no store read | Handlers return a literal | A process whose collections were corrupted or emptied would still report healthy |

The test harness is the only consumer of the probe: `test/e2e/shipment-flow.test.js` polls `GET /health` until 200, bounding each attempt at two seconds and the whole readiness wait at ten (PR-001).

### 5.4.2 Logging and Tracing

**Logging.** Both services are silent apart from framework defaults.

- **Warehouse:** exactly one log statement exists in the whole service — `console.log(\`warehouse API listening on ${port}\`)` in `src/index.js` line 3. It reports the value read from `PORT`, not the address actually bound, which is why the end-to-end harness reserves a concrete port and passes it in rather than using `PORT=0` (`test/e2e/shipment-flow.test.js` lines 29–31). No request, refusal, error or timing is logged, and there is no logger dependency, level, format or sink configuration.
- **Orders:** `app/main.py` contains no logging call at all. Whatever appears on the console comes from uvicorn's own defaults, not from the application.
- **What is never logged:** credentials (`Authorization` headers are read only inside the middleware and never printed, SI-009), request bodies, stock levels, shipment transitions and refusals. The absence protects secrets by omission but leaves no diagnostic trace.

**Tracing.** There is no correlation identifier, no request id propagation, no W3C trace context and no span. Because no service calls another, there is nothing to propagate a trace across; a future integration would have to introduce the mechanism from scratch.

| Diagnostic question | Answerable today | Because |
| --- | --- | --- |
| Is the process up? | Yes | `GET /health` answers 200 |
| Which caller created this shipment? | Yes, only through the record itself | `owner` is stored, but it is never logged and never emitted (SI-004), so the question needs the store |
| Why was this request refused with 401? | No | The middleware answers without logging the reason, and all refusals share one body |
| How much stock was on hand at a past moment? | No | No history is kept, and the current quantity is the only record |
| Which requests were slow? | No | No timing is measured anywhere |

### 5.4.3 Error Handling Patterns

Both services rely on framework defaults rather than on registered handlers: there is no `app.add_exception_handler` call in the Python service and no Express error middleware in the Node service. The result is a predictable but asymmetric failure contract (TC-010, MR-004).

| Failure class | Service | Response | Body shape |
| --- | --- | --- | --- |
| Body missing or ill-typed | Orders | 422 before the handler runs | FastAPI default: `{"detail": [ ... ]}` describing each field error |
| Known business refusal | Orders | 400, 401, 404 or 409 from `HTTPException` | `{"detail": "<message>"}` — for example `product not found`, `insufficient stock`, `email already registered` |
| Uncaught exception in a handler | Orders | Starlette's default 500 | Plain text `Internal Server Error`; no JSON envelope and no log line |
| Known business refusal | Warehouse | 400, 401, 404 or 409 from `res.status(...).json(...)` | `{"error": "<message>"}` — for example `unauthorized`, `shipment not found`, `insufficient inventory` |
| No route matches | Warehouse | Express default 404 | HTML, not JSON; the security suite asserts only the status (`test/security.test.js` lines 286–291) |
| Synchronous throw in a handler | Warehouse | Express default error handler → 500 | HTML containing the error stack, unless the deployment sets `NODE_ENV=production`; nothing in the repository sets it |

**Patterns that are consistent across both services.**

- **Guards precede mutation.** Every handler validates before it writes: `POST /orders` checks product existence, quantity sign and stock before decrementing (`app/main.py` lines 52–59); `POST /shipments` checks the SKU, the quantity and the stock before decrementing and inserting (`src/server.js` lines 94–103). A refused request therefore leaves the stores unchanged, which the security suite asserts for a refused dispatch (`test/security.test.js` T6, lines 217–220).
- **One refusal body per surface.** Every 401 in the warehouse service is the same `{"error":"unauthorized"}`, and a foreign record and an unknown identifier share one 404 body, so error responses are not usable as probes (SI-003).
- **No retry, backoff, circuit breaker or compensation.** Nothing absorbs a failure; the caller sees the status code and decides.
- **No error taxonomy beyond HTTP status.** There is no application error code, no machine-readable reason and no request id in a failure body, so a caller can only distinguish failures by status and message text.

**One asymmetry worth noting for integration.** A client written against the order service's `{"detail": ...}` envelope will not parse the warehouse's `{"error": ...}` envelope, and neither service answers JSON when the route is unknown. Any shared client must special-case both.

### 5.4.4 Authentication and Authorization Framework

| Surface | Authentication | Authorization decision | Failure response |
| --- | --- | --- | --- |
| All 7 order-service routes | None | None — every caller is treated identically, and `token-<user_id>` issued by login is validated by nothing (TC-005) | Not applicable |
| `GET /health`, `POST /inventory`, `GET /inventory` | None | None — deliberately open (SI-006) | Not applicable |
| `POST /shipments` | Bearer token in exactly one `Authorization` field, verified against `WAREHOUSE_API_KEYS` | Caller identity becomes `owner`; the body cannot name another caller (T10) | 401 `{"error":"unauthorized"}` |
| `GET /shipments/:id` | Same middleware | `shipment.owner === req.caller`, evaluated before any other consideration | 401 when unauthenticated; 404 `{"error":"shipment not found"}` when foreign or absent |
| `POST /shipments/:id/dispatch` | Same middleware | Ownership first, then `status === "created"` | 401 unauthenticated; 404 foreign or absent; 409 when the owner repeats a dispatch |

**Framework characteristics.**

- **Credential model:** a static, symmetric shared secret per caller. There is no token expiry, claim, scope, role, audience, signature or revocation list; the caller id is the only authorisation attribute in the system, and it maps to exactly one entitlement — access to its own shipment records.
- **Registry lifecycle:** parsed from the process environment on every authenticated request, so adding, rotating or removing a caller requires a restart of the process (TC-006).
- **Timing behaviour:** comparison is constant-time per candidate behind a byte-length gate, so refusal and success cost the same work (SI-002, PR-007).
- **Rate limiting, lockout and audit:** absent. Credential guessing is unbounded and leaves no trace (SI-008).
- **Session state:** none. No cookie, session store or CSRF token exists in either service, and neither sets CORS headers (TC-011).
- **Transport security:** none. Both services speak cleartext HTTP; a bearer token therefore crosses the network in the clear unless a terminator outside the repository provides TLS.

### 5.4.5 Performance Requirements and SLAs

**No service-level objective is declared anywhere in the repository** (PR-006): no availability target, latency budget, throughput figure, error-rate budget or concurrency limit appears in either manifest, either run book or any source file. The only quantified timings in the checkout belong to the end-to-end harness, which bounds a test rather than a service.

| Identifier | Requirement | Where it comes from |
| --- | --- | --- |
| PR-001 | A spawned warehouse process answers `GET /health` with 200 within 10 s, each attempt bounded at 2 s, polling every 100 ms | `test/e2e/shipment-flow.test.js` lines 12–13, 71–110 |
| PR-002 | Each request in the verified journey completes within 5 s, enforced by a per-request abort signal | `test/e2e/shipment-flow.test.js` line 18 |
| PR-003 | The whole journey — readiness, intake, shipment, dispatch, read-back, inventory re-read — finishes within 60 s | `test/e2e/shipment-flow.test.js` line 21 |
| PR-004 | No handler performs network, disk or database I/O; cost is O(1) for a keyed read or write and O(n) for a listing | `app/main.py` lines 21–73; `src/server.js` lines 77–128 |
| PR-005 | Listings have no page size, cap or timeout, so payload and serialisation time grow linearly with stored records | `app/main.py` line 48; `src/server.js` line 90 |
| PR-007 | An authenticated shipment request costs O(r) registry entries plus one constant-time comparison per equal-length entry | `src/server.js` lines 53–57 |

**Per-route cost profile.** All thirteen handlers are synchronous and touch only in-process collections, so a response is bounded by JSON serialisation and the number of records scanned.

| Route class | Complexity per request | Growth pressure |
| --- | --- | --- |
| Keyed read or write (`POST /users`, `POST /products`, `POST /orders`, `GET /orders/{id}`, shipment routes) | O(1) against the collection, plus O(r) for the credential registry on the three shipment routes | Registry size for authenticated calls (PR-007); unbounded memory as records accumulate (SC-002) |
| Full listing (`GET /products`, `GET /inventory`) | O(n) in stored records, with the entire collection serialised into one response | Direct: no pagination, filter or result cap (PR-005, AS-004) |

**Backpressure and limits.** None are configured. `express.json()` runs with framework defaults — JSON only, no schema, no explicit size or field configuration in the repository (TC-009) — so an over-limit body is refused by the framework before any handler validation, and a bodiless request reaches the handler as an empty object. There is no request timeout, concurrency limit, connection cap or queue: throughput is bounded by one Node event loop per warehouse process and by whatever worker count uvicorn is started with (SC-004).

**Practical implication for capacity planning.** Because state is process-local, adding instances does not add throughput for the same data: it partitions it (SC-001). Scaling the current design means scaling one process vertically and accepting that its memory grows with every order, product, inventory item and shipment it ever stored.

### 5.4.6 Disaster Recovery Procedures

**Recovery posture.** There is no backup, snapshot, replica, write-ahead log or export route in either service. The authoritative state of the system is the memory of a running process, so a restart is simultaneously the recovery procedure and the data-loss event.

| Attribute | Current value | Basis |
| --- | --- | --- |
| Recovery point objective | Zero retention — every record created since process start is lost | State is in module-level dicts and Maps (ADR-03) |
| Recovery time objective | One process start; no warm-up, migration or dependency check | Handlers touch nothing external (PR-004) |
| Backup mechanism | None | No driver, file writer, snapshot route or scheduled job exists |
| Restore mechanism | None | No import, seed or replay route exists |
| Replica or failover | None | A second instance holds a disjoint, empty state (SC-001) |
| Configuration recovery | Rederived from the operator's environment at spawn (`PORT`, `WAREHOUSE_API_KEYS`) and the uvicorn command line | `src/index.js` line 2; `app/main.py` reads no environment |
| Durable assets | The source code and its dependency pins only | `.gitmodules`; `requirements.txt`; `package.json` |

**Failure modes and their handling.**

- **Process crash or host loss.** Nothing in either service persists state, so all users, products, orders, inventory and shipments are lost. A supervisor restarts the process, which comes up healthy and empty; `GET /health` returns 200 immediately. The system is available again with no data.
- **Graceful shutdown.** The warehouse bootstrap installs no signal handler, so `SIGTERM` terminates the process and releases the port — behaviour the end-to-end harness depends on, escalating to `SIGKILL` only if the process outlives five seconds (`test/e2e/shipment-flow.test.js` lines 119–137). No connection draining, in-flight request completion or state flush occurs.
- **Lost or rotated registry.** If `WAREHOUSE_API_KEYS` is missing, empty or holds no `callerId:token` entry, the registry is empty and all three shipment routes refuse with 401 — a fail-closed degradation rather than an exposure (SI-001, T9). Recovery is a restart with the correct value.
- **Bad configuration.** `PORT` is passed to `app.listen` unvalidated, so a non-numeric value binds a socket path rather than a TCP port and the service becomes unreachable over the network (TC-008).
- **Corrupted in-memory state.** There is no integrity check, no validation on read and no way to inspect the collections other than the listing routes; the only remedy is a restart, which is total loss.

**What an operator can and cannot do.** An operator can start, stop and restart each process, supply `PORT` and `WAREHOUSE_API_KEYS`, and point uvicorn at a different host and port. An operator cannot drain, quiesce, snapshot, restore, replay or inspect a store beyond the two unpaged listing routes, and cannot rotate a caller credential without a restart. Any durability requirement therefore implies new work — a store, a migration path and a backup procedure — rather than a configuration change.

### 5.4.7 Error Handling Flow

```mermaid
flowchart TD
    Inbound["Incoming request"] --> Which{Which service receives it?}
    Which -->|Orders| BindOk{Body binds to the Pydantic model?}
    BindOk -->|No| Py422["422 with a detail array, handler never runs"]
    BindOk -->|Yes| PyHandler["Handler executes its guards, then mutates or reads a dict"]
    PyHandler --> PyRefusal{Guard rejects the request?}
    PyRefusal -->|Yes| PyDetail["HTTPException mapped to 400, 401, 404 or 409 with a detail message"]
    PyRefusal -->|No| PySuccess["200 or 201 JSON body"]
    PyHandler -->|Uncaught exception| Py500["Starlette default 500 plain text, no log line"]
    Which -->|Warehouse| AuthOk{Credential admitted by authenticate?}
    AuthOk -->|No| Wh401["401 error unauthorized, store untouched"]
    AuthOk -->|Yes| WhHandler["Handler executes its guards, then mutates or reads a Map"]
    WhHandler --> WhRefusal{Guard rejects the request?}
    WhRefusal -->|Yes| WhError["res.status.json with an error string at 400, 404 or 409"]
    WhRefusal -->|No| WhSuccess["200 or 201 projected body"]
    WhHandler -->|Synchronous throw| Wh500["Express default 500 as HTML, stack unless NODE_ENV is production"]
    Which -->|No matching route| Wh404["Express default 404 as HTML"]
```

The diagram records three properties that a client and an operator both need: refusals never mutate state, every refusal is decided before the corresponding record is read in depth, and only the warehouse service has an admission decision that precedes the handler at all.


## 5.5 References

## 5.5 References

**Repository files.**

- `README.md` — states that the parent is intentionally metadata-only with no application source or tests of its own, and that the two children are analysed at the commits the parent pins.
- `.gitmodules` — the two submodule stanzas (`services/customer-orders-api`, `services/warehouse-catalogue-api`) with their HTTPS clone URLs and no branch, update or shallow keys.
- `services/customer-orders-api/app/main.py` — the entire ordering surface: `FastAPI(title="Customer Orders API")`, the three module-level dicts, three Pydantic request models and seven route handlers with their guards and status codes.
- `services/customer-orders-api/app/__init__.py` — empty package marker that makes `app.main` importable.
- `services/customer-orders-api/requirements.txt` — the four exact pip pins (FastAPI 0.115.6, uvicorn 0.34.0, pytest 8.3.4, httpx 0.28.1) and the absence of a lockfile.
- `services/customer-orders-api/README.md` — the documented run path (`pip install`, `uvicorn app.main:app --host 127.0.0.1 --port 8000`) and the deliberate analysis gaps.
- `services/customer-orders-api/tests/test_routes.py` — the in-process `TestClient` suite, `setup_function` state reset and the four Python cases.
- `services/warehouse-catalogue-api/src/server.js` — the Express application: `parseApiKeys`, `BEARER_PATTERN`, the `authenticate` middleware, `publicShipment`, the two module-level Maps and the six route handlers.
- `services/warehouse-catalogue-api/src/index.js` — the only listener: `PORT` defaulted to `3000`, `app.listen` and the single startup `console.log`.
- `services/warehouse-catalogue-api/package.json` — the private npm manifest, the `start` script that runs `src/server.js`, the `test` script and the single dependency `express` `4.21.2`.
- `services/warehouse-catalogue-api/README.md` — the bearer-credential model, the per-route protection table, the fail-closed statement, the `SHP-<uuid>` identifier format and the deliberate analysis gaps.
- `services/warehouse-catalogue-api/test/routes.test.js` — the in-process health contract test.
- `services/warehouse-catalogue-api/test/security.test.js` — the ten-case authorization oracle (T1–T10) covering refusal shapes, ownership, projection, identifier opacity, routing normalisation and registry fail-closed behaviour.
- `services/warehouse-catalogue-api/test/e2e/shipment-flow.test.js` — the spawned-process journey, port reservation, readiness polling, timeout bounds, pipe draining and `SIGTERM`/`SIGKILL` teardown.

**Repository folders.**

- `services/` — the composition boundary: two self-contained services, no shared code, no orchestration file and no cross-service configuration.
- `services/customer-orders-api/` — manifest, run book, application package and route suite for the ordering service.
- `services/customer-orders-api/app/` — the whole HTTP surface of the ordering service.
- `services/customer-orders-api/tests/` — the single Python test module.
- `services/warehouse-catalogue-api/` — manifest, run book, runtime and three-tier suite for the warehouse service.
- `services/warehouse-catalogue-api/src/` — the Express application and its bootstrap.
- `services/warehouse-catalogue-api/test/` — the contract, security and end-to-end suites.
- `services/warehouse-catalogue-api/test/e2e/` — the only harness that runs the service as a separate process.

**Repository metadata.**

- Git submodule pins and history (`git submodule status`, `git log`) — confirm the analysed commits `04259f8` (orders) and `5b36be8` (warehouse) on branch `2511_01`, and that the root is a metadata-only composition.
- `blitzy/documentation/Technical Specifications.md` — a tracked, historical document that describes an older warehouse commit and is not the contract for this section (MR-003).

**Cross-referenced sections of this specification.**

- `1.2 System Overview` — capability inventory, component inventory and the stated limitations this section elaborates architecturally.
- `2.4 Implementation Considerations` — the constraint, performance, scalability, security, maintenance and assumption registers (TC-, PR-, SC-, SI-, MR-, AS-) whose identifiers are cited throughout 5.1 to 5.4.
- `3.6 Development & Deployment` — toolchain, run commands, runtime requirements and the absence of containerisation, CI/CD and infrastructure as code.

**External sources.** No web source was consulted for this section; every statement is derived from the files listed above.


# 6. SYSTEM COMPONENTS DESIGN

## 6.1 Core Services Architecture

### 6.1.1 Service Components

The system comprises two distinct service components and no distributed runtime. Each component is an independently installed, independently started, independently configured single-process monolith — `services/customer-orders-api` (Python/FastAPI) and `services/warehouse-catalogue-api` (Node.js/Express) — composed into one repository by two `.gitmodules` gitlinks rather than by any runtime mechanism. Core Services Architecture therefore applies to this system in the narrow sense that two boundaries and two deployment units exist; the distributed mechanics the concept normally implies — inter-service communication, service discovery, load balancing, circuit breakers, retry and fallback between components — are absent from the codebase and are recorded below as absent, each with the evidence that establishes the absence. Section 5.1.1 describes the same shared-nothing style from the component and data-flow perspective; this sub-section addresses it as an operating topology.

| Component | Start path and bind | Route surface | In-process state owned |
| --- | --- | --- | --- |
| `services/customer-orders-api` | `uvicorn app.main:app --host 127.0.0.1 --port 8000` (`README.md` line 7); reads no environment value | 7 routes under `/health`, `/users`, `/login`, `/products`, `/orders` (`app/main.py` lines 21–73) | `users`, `products`, `orders` dicts, created at import (`app/main.py` line 6) |
| `services/warehouse-catalogue-api` | `node src/index.js` with `PORT` defaulting to `3000` (`src/index.js` lines 1–3); `WAREHOUSE_API_KEYS` for the caller registry | 6 routes under `/health`, `/inventory`, `/shipments` (`src/server.js` lines 77–128) | `inventory`, `shipments` Maps, created at require (`src/server.js` lines 6–7) |
| Parent repository | No process; composition metadata only (`README.md` line 3) | None | None |

Two operational facts follow from that table. First, the declared npm entry point is not the working listener: `package.json` line 5 maps `start` to `node src/server.js`, a module that only assigns `module.exports = app` (`src/server.js` line 130) and never calls `listen`, so `npm start` exits without serving traffic; the listener lives in `src/index.js` and is reached only by `node src/index.js` (see 3.6.2, TC-007). Second, neither component reads a value naming the other, so there is no configuration channel between them at all.

#### 6.1.1.1 Service Boundaries and Responsibilities

A service boundary in this system is drawn by three observable facts only: the route surface a component exposes, the process configuration it reads, and the collection its handlers mutate. No domain contract, shared module, shared store, shared secret or shared configuration file exists between the two components.

| Boundary attribute | `customer-orders-api` | `warehouse-catalogue-api` | Shared between them |
| --- | --- | --- | --- |
| Route namespace | `/health`, `/users`, `/login`, `/products`, `/orders` | `/health`, `/inventory`, `/shipments` | Only `GET /health` → `{"status":"ok"}` (`app/main.py` lines 21–23; `src/server.js` line 77) |
| Credential model | None — every route is anonymous; `POST /login` mints `token-<user_id>` (line 38) that no code validates | Bearer token verified against `WAREHOUSE_API_KEYS` on the three shipment routes only (lines 34–61) | Nothing |
| Configuration input | None (no `os.environ`, no settings object) | `PORT`, `WAREHOUSE_API_KEYS` | Nothing |
| Durable state | None — three dicts in process memory | None — two Maps in process memory | Nothing; the stores are disjoint and unreconciled |
| Identifier space | Product and order UUIDs minted by `uuid4` (lines 42, 60) | Caller-supplied `sku`; shipment ids `SHP-<uuid>` (line 101) | No mapping exists between a product UUID and a SKU |
| Stock authority | `products[product_id]["stock"]`, decremented on order placement (line 59) | `inventory.get(sku).quantity`, decremented on shipment creation (line 100) | Two independent ledgers for the same physical quantity (TC-004) |

**Responsibility overlap without an owner.** Both components maintain a stock counter and neither is authoritative: an order and a shipment for the same physical item are unrelated records in unrelated processes, because the order service keys on a product UUID it minted itself and the warehouse service keys on a SKU a caller supplied (`src/server.js` line 80). No reconciliation, transfer or notification path connects them — a fact 5.1.3 records as the absence of inter-service data flow and this sub-section records as the system's principal architectural gap.

**The warehouse boundary is two boundaries in one process.** `GET /health`, `POST /inventory` and `GET /inventory` are deliberately anonymous, while `POST /shipments`, `GET /shipments/:id` and `POST /shipments/:id/dispatch` pass through `authenticate` (`src/server.js` lines 92, 107, 117; `README.md` line 15). An operator whose credential registry is unset keeps full anonymous write access to inventory while every shipment operation refuses all callers (6.1.3.5).

**The order component cannot become a warehouse caller as written.** Its login route issues a self-describing token that nothing verifies, and it holds no credential to present on an outbound call (5.4.4), so the only component that knows about orders has no way to authenticate against the only component that knows about inventory.

#### 6.1.1.2 Inter-Service Communication Patterns

**There is no inter-service communication.** A sweep of both runtime trees for outbound client code — `httpx`, `requests`, `axios`, `undici`, `fetch(`, `http.request` — returns no call site; the single networking statement in either source tree is `app.listen(port, ...)` in `src/index.js` line 3. `httpx` appears in `requirements.txt` line 4 only as the transport beneath FastAPI's `TestClient`, and `fetch` appears only inside `test/`. Consequently every edge in the system runs from a caller into a service, never from one service to another.

| Interaction | Pattern and protocol | Where observed |
| --- | --- | --- |
| Ordering client → order service | Synchronous request/response, HTTP/1.1, JSON bodies, no credential, no declared timeout or retry | `app/main.py` lines 21–73 |
| Warehouse operator → warehouse service | Synchronous request/response, HTTP/1.1, JSON bodies; exactly one `Authorization: Bearer` field on 3 of 6 routes | `src/server.js` lines 34–61, 92–128 |
| Order service ↔ warehouse service | None — no outbound call, no message, no event, no shared queue | Absence verified across both trees |
| Test harness → warehouse process | Loopback TCP to a spawned child process; real sockets, real readiness polling | `test/e2e/shipment-flow.test.js` lines 28–117 |

The patterns that a distributed architecture normally supplies are therefore not merely unimplemented but unexercised: there is no message broker, no event bus, no scheduler, no shared queue, no saga or compensation, no publish/subscribe, and no asynchronous path of any kind. Every handler is synchronous over in-process memory (PR-004).

**What a real integration would need.** Because the components are distributed in deployment but not in interaction, joining them is new work with four prerequisites absent from the tree: an outbound HTTP client with a bounded timeout; a credential the order service could present against `WAREHOUSE_API_KEYS`; an identity mapping between product UUIDs and SKUs; and an idempotency mechanism, since a retried shipment call would decrement stock twice (6.1.1.6). None of the four is partially present.

```mermaid
flowchart LR
    Storefront["Ordering client<br/>no credential"]
    Operator["Warehouse operator system<br/>Bearer credential"]

    subgraph Orders["customer-orders-api — one process"]
        OHTTP["uvicorn listener<br/>127.0.0.1:8000"]
        ORoutes["7 routes<br/>/health /users /login<br/>/products /orders"]
        OState["users, products, orders<br/>module-level dicts"]
        OHTTP --> ORoutes
        ORoutes --> OState
    end

    subgraph Warehouse["warehouse-catalogue-api — one process"]
        WHTTP["Node listener<br/>PORT or 3000"]
        WOpen["Open routes<br/>/health /inventory"]
        WAuth["authenticate middleware<br/>WAREHOUSE_API_KEYS re-read per request"]
        WShip["Shipment routes<br/>create, read, dispatch"]
        WState["inventory, shipments<br/>module-level Maps"]
        WHTTP --> WOpen
        WHTTP --> WAuth
        WAuth --> WShip
        WOpen --> WState
        WShip --> WState
    end

    subgraph NoIntegration["Absent: no service-to-service integration"]
        NoClient["No outbound HTTP client<br/>in either source tree"]
        NoIdentity["No product UUID to SKU mapping"]
        NoIdempotency["No idempotency key on order<br/>or shipment creation"]
    end

    Storefront -->|"HTTP/JSON"| OHTTP
    Operator -->|"HTTP/JSON + Bearer"| WHTTP
```

*Figure 6.1.1-A — Service interaction: two inbound-only components, whose only shared contract is the `GET /health` body.*

#### 6.1.1.3 Service Discovery Mechanisms

No service-discovery mechanism exists. Neither component registers itself, resolves a peer name, or is told where a peer lives; there is no registry client, no DNS-based resolution, no sidecar, no environment variable naming a remote host, and no discovery configuration file anywhere in the checkout.

| Discovery concern | Implementation | Evidence and consequence |
| --- | --- | --- |
| Service registry (Consul, Eureka, DNS SRV) | Absent | No client library in either manifest; no registration call in either tree |
| Peer address configuration | Absent | The order service reads no environment variable at all; the warehouse service reads only `PORT` and `WAREHOUSE_API_KEYS` |
| Address supply at start | Operator-supplied | uvicorn `--host`/`--port` on the command line (`README.md` line 7); `PORT` for the warehouse process (`src/index.js` line 2) |
| Readiness detection | `GET /health` polling | Consumed only by the end-to-end harness, never by a component |

**The one discovery-like mechanism in the repository is a test harness.** `test/e2e/shipment-flow.test.js` reserves a free loopback port by opening a `net` server on port 0 and releasing it (`lines 32–39`), passes that port and a throwaway registry to the spawned child through its environment (`line 43`), then polls `GET /health` every 100 ms until a 200, bounding each attempt at 2 s inside a 10 s deadline (`lines 12, 17, 71–110`). The harness cannot delegate port selection to the service because `src/index.js` logs the `PORT` value it read rather than the port it bound (`lines 29–31`), which also means an ephemeral-port deployment could not be discovered by any external mechanism either.

A second discovery fact compounds the first: the only endpoint that could serve as a discovery signal is a constant. `GET /health` returns the literal `{"status":"ok"}` on both components and reads no store (`app/main.py` lines 21–23; `src/server.js` line 77), so a probe cannot distinguish an empty process from a populated one (5.4.1).

#### 6.1.1.4 Load Balancing Strategy

No load-balancing layer is configured or implied. There is no reverse proxy, ingress, upstream block, virtual host, or client-side balancer in the repository (3.6.4), and neither component contains a listener that accepts more than one bind.

| Load-balancing function | Status | What stands in for it, and the consequence |
| --- | --- | --- |
| Ingress balancer or reverse proxy | Absent | Nothing; each process binds one socket (uvicorn CLI address; `app.listen(port)` with no host argument, so the runtime default host applies) |
| In-process worker parallelism | Not configured | The run book starts uvicorn without `--workers`, i.e. one worker (`README.md` line 7); the warehouse service is one Node event loop |
| Client-side balancing across instances | Not applicable | No client of either service exists inside the repository |
| Health-based traffic steering | Absent | The probe is never consulted by any component |
| Session affinity | Not applicable | No session, cookie or session store exists (5.4.4) |

**Balancing would be unsafe at the current design, not merely absent.** Because every record lives in the memory of the process that created it (5.1.3), a second instance of either service starts empty and holds a disjoint state (SC-001). A `GET /shipments/:id` routed to a non-owning instance returns exactly `404 {"error":"shipment not found"}` (`src/server.js` lines 111–113) — byte-identical to the answer given for a record that exists but belongs to another caller. A routing miss would therefore be indistinguishable from an authorization refusal, and no log line or metric exists to tell the two apart (5.4.2). The same applies to the order service: an order created on one instance is a 404 on the next (`app/main.py` lines 69–73).

#### 6.1.1.5 Circuit Breaker Patterns

Circuit breaking is not applicable to this system, by construction rather than by omission: a circuit breaker protects a caller from a failing dependency, and neither component has an outbound dependency. There is no state machine, no failure threshold, no sliding window, no half-open trial request, no fallback response and no breaker library in either manifest. The three controls below are the nearest analogues, and none of them opens or closes anything.

| Control | Location | Effect it provides | Circuit-breaker property it does not provide |
| --- | --- | --- | --- |
| Fail-closed credential registry | `src/server.js` lines 12–28, invoked per request at line 53 | An unset, empty or entry-less `WAREHOUSE_API_KEYS` yields an empty registry, so all three shipment routes answer `401 {"error":"unauthorized"}` instead of opening (`test/security.test.js` T9, lines 295–311) | Recovery detection: nothing re-probes the registry or restores service without a restart |
| Guards before mutation | `app/main.py` lines 52–59; `src/server.js` lines 94–103 | A refused request leaves the stores untouched — a refused dispatch leaves the record in `status: "created"` (`test/security.test.js` lines 217–220) | Failure-rate or latency-based shedding: refusals are per-request business guards, not aggregated state |
| Single response projection | `src/server.js` lines 65–75 | One construction site for shipment bodies, so `owner` cannot leak | Nothing analogous; this is a data-protection invariant, not a resilience control |

Two properties sharpen the absence. First, nothing in either service observes the other's availability, so there is no signal a breaker could act on. Second, the only observable health signal is a constant, so even an external breaker wired to `GET /health` would learn only that a process accepts connections.

#### 6.1.1.6 Retry and Fallback Mechanisms

**Server side: no retry, no idempotency, no compensation.** Neither service retries anything, because neither has anything to retry against. More consequentially, neither exposes an idempotency mechanism, and both stock-moving routes are non-idempotent by effect:

- `POST /orders` decrements `product["stock"]` and mints a fresh order UUID on every accepted call (`app/main.py` lines 59–60).
- `POST /shipments` decrements `item.quantity` and mints a fresh `SHP-<uuid>` on every accepted call (`src/server.js` lines 100–101).

A caller that retries after a timeout — including a retry caused by a lost response rather than a failed write — therefore double-applies the stock movement and creates a second record. No request identifier, deduplication key, `Idempotency-Key` handling, dedupe window or dead-letter queue exists in either tree.

**Client side: bounded waits exist only in the test harness.** The repository's only retry logic is the readiness loop of the end-to-end suite, and its purpose is deterministic testing rather than runtime resilience.

| Constant | Value | What it bounds |
| --- | --- | --- |
| `READY_TIMEOUT_MS` | 10 000 ms | Total wait for the spawned process to answer `GET /health` with 200 |
| `READY_ATTEMPT_TIMEOUT_MS` | 2 000 ms | Each individual readiness attempt, capped by the remaining deadline |
| `POLL_INTERVAL_MS` | 100 ms | Fixed spacing between readiness attempts — retry without backoff or jitter |
| `REQUEST_TIMEOUT_MS` | 5 000 ms | Each request in the journey, via `AbortSignal.timeout` |
| `STOP_TIMEOUT_MS` | 5 000 ms | Grace period after `SIGTERM` before escalating to `SIGKILL` |
| `TEST_TIMEOUT_MS` | 60 000 ms | Backstop for the whole test, set above the internal worst case |

The harness constants are declared at `test/e2e/shipment-flow.test.js` lines 12–21 and applied at lines 91–96, 149–235 and 124. They bound a test; no equivalent bound exists on either service's own request handling, where there is no server-side timeout, concurrency cap or queue (5.4.5).

**Fallback: default values, not failure paths.** The only substitution behaviour in either tree supplies a default when an input is absent, never a response when a dependency fails: `reorderLevel = 5` in the inventory destructure (`src/server.js` line 80), `carrier = req.body.carrier || 'standard'` on dispatch (line 126), and `PORT || 3000` in the bootstrap (`src/index.js` line 2). Because no component has a dependency to lose, there is no cached answer, degraded response or stale read to fall back to. When a dependency that does exist at run time is missing — the credential registry — the policy is deliberate refusal rather than substitution (6.1.3.5).


### 6.1.2 Scalability Design

This system scales vertically and only vertically. The horizontal axis is not merely unused but closed: every record lives in the memory of the process that created it, so a second instance answers for none of the first instance's data. Automated scaling has no trigger, no controller and no metric to act on. The four constraints below are load-bearing for the rest of this sub-section.

- **One process per component is the only correct deployment count.** `users`, `products`, `orders` (`app/main.py` line 6) and `inventory`, `shipments` (`src/server.js` lines 6–7) are module-level collections created at import or require time and shared by nothing (5.1.3).
- **No scaling controller exists.** The repository contains no container, orchestration manifest, process supervisor or infrastructure definition of any kind (3.6.4), so there is nothing that could add, remove or replace an instance.
- **No metric is emitted.** Neither service counts requests, refusals, latency or stock levels; the only log statement in either tree is one startup banner (`src/index.js` line 3; 5.4.1).
- **No capacity target is declared.** No availability, latency, throughput or concurrency objective appears in either manifest, either run book or any source file (PR-006; 5.4.5).

#### 6.1.2.1 Horizontal and Vertical Scaling Approach

**Vertical scaling is the supported path.** Both components are single-process programs whose per-request work touches only memory, so the response to load is a larger host: more CPU for the one event loop or the one uvicorn worker the run book starts, and more memory for the collections that are never pruned. Nothing in either service caps resource use, so the host supplies the ceiling.

**Horizontal scaling does not scale the data.** Raising the instance count is mechanically possible — the warehouse service reads its port from `PORT` (`src/index.js` line 2) and uvicorn takes `--port` on the command line — but each new instance starts with empty collections and answers only for records it created itself (SC-001). Scale-out therefore partitions state rather than sharing it, and the partition is invisible to callers because a miss and a refusal return the same body (6.1.1.4).

| Route class | Outcome if a second instance is added | Reason |
| --- | --- | --- |
| `GET /health` (both components) | Scales correctly | Returns a literal, reads no store (`app/main.py` lines 21–23; `src/server.js` line 77) |
| Keyed reads and writes (all resource routes) | Splits; roughly half of all lookups answer 404 | Records are keyed into the creating process's own dict or Map |
| Listings (`GET /products`, `GET /inventory`) | Splits; each instance returns only its own subset | The handler serialises its own collection (`app/main.py` line 48; `src/server.js` line 90) |

**Concurrency inside one instance differs between the two languages, and the difference is architectural.** The warehouse service's handlers are synchronous and touch only in-process Maps (`src/server.js` lines 79–128), so a check-decrement-insert sequence cannot interleave within the Node event loop and the process is internally consistent for stock movement. The order service declares its handlers as plain `def` functions (`app/main.py` lines 26, 41, 51), which FastAPI runs off the event loop, so requests can interleave between the stock check at line 57 and the decrement at line 59 — recorded as SC-003 in 5.1.2. Vertical scaling the order service raises that exposure rather than relieving it.

**Binding and reuse.** The warehouse listener calls `app.listen(port)` with no host argument (`src/index.js` line 3), so the bind address is the runtime default and cannot be narrowed from the code; nothing in the tree uses a Node `cluster`, SO_REUSEPORT, or a multi-worker server configuration, and the order service's run book starts uvicorn without `--workers` (`README.md` line 7).

#### 6.1.2.2 Auto-Scaling Triggers and Rules

No auto-scaling trigger, rule, threshold or policy exists. There is no metric endpoint to scale on, no controller to read one, and no instance definition to replicate (3.6.4). The quantified timings that do exist belong to the end-to-end suite and bound a test rather than a service (PR-001 to PR-003).

| Candidate trigger | Signal available today | Consequence |
| --- | --- | --- |
| CPU or memory utilisation | Only the host's own counter; neither service emits one | A controller could act on host metrics alone and would have no per-service attribution |
| Request latency or throughput | Unmeasured; no timing statement in either tree | No latency-based rule is expressible without new instrumentation |
| Error rate or refusal rate | Not counted; `401`, `404` and `409` are returned without a log line or counter | A rising refusal rate would be invisible |
| Queue depth or backpressure | No queue, buffer or concurrency limit exists (5.4.5) | Nothing to measure; admission is unbounded |
| Health-probe outcome | `GET /health` returns a constant body and reads no store | Usable as a liveness signal only; it cannot reflect load, saturation or state loss |
| Records stored | Visible only by reading the unpaged listing routes | No exporter, no metric, no threshold |

A scale-out rule would also be the wrong remedy even if a controller existed: adding an instance widens the state partition described in 6.1.2.1, so an auto-scaler keyed to load would degrade correctness as it relieved pressure. The prerequisite for any horizontal policy is externalising the five collections, which is new architecture rather than configuration.

#### 6.1.2.3 Resource Allocation Strategy

Allocation is implicit and host-wide. No component declares a CPU, memory, connection, thread or payload budget: there is no container definition to carry one (3.6.4), no pool to size, no concurrency limit to tune, and no configuration file in which a budget could be expressed.

| Resource | Allocation mechanism | Practical bound in the current design |
| --- | --- | --- |
| Memory | None; the single process owns the five collections | Unbounded — no cap, eviction, TTL or reset route; the host limit is the only ceiling (SC-002) |
| CPU / concurrency | One Node event loop per warehouse process; one uvicorn worker per order process as documented | Throughput is per-process; no worker count, thread pool size or cluster mode is configured (SC-004) |
| Request payload | `express.json()` with framework defaults (`src/server.js` line 4) | Nothing in the repository sets a size limit; an over-limit body is refused by the framework before any handler validation (5.4.5) |
| Response payload | None | `GET /products` and `GET /inventory` serialise the whole collection with no page size or cap (PR-005) |

**Memory is the binding resource.** Every accepted order, product, user, inventory item and shipment is retained for the life of the process, and no route deletes or expires anything except the in-place decrements at `app/main.py` line 59 and `src/server.js` line 100. A restart is the only event that releases memory, and it releases the records with it (6.1.3.2). Process count is fixed at one per component by the state-locality constraint, so the sizing question is "how much memory must this one process be given", not "how many instances".

#### 6.1.2.4 Performance Optimization Techniques

The optimizations present are those that fall out of using in-memory collections and framework defaults directly; the techniques a scaled service would add — caching, pooling, pagination, compression — are all absent.

| Technique | Present | Evidence or note |
| --- | --- | --- |
| O(1) keyed access | Yes | Every resource route reads or writes a dict or Map by key; only the listings are O(n) (PR-004) |
| No blocking I/O per request | Yes | No handler performs network, disk or database work (PR-004) |
| Cheap checks before expensive ones | Yes | Ownership compared before the dispatch state guard (`src/server.js` lines 121–124); byte length compared before `timingSafeEqual` (`lines 53–57`) |
| Single response construction site | Yes | `publicShipment` (`src/server.js` lines 65–75) avoids per-handler projection work and leaks |
| Caching of any kind | No | No cache layer, TTL, memoisation or HTTP cache header; the credential registry is deliberately **re-parsed on every authenticated request**, O(r) in registry entries (PR-007), because the security suite depends on that behaviour (`test/security.test.js` T9) |
| Pagination or result caps | No | Listings return the entire collection (PR-005) |
| Connection pooling, keep-alive tuning, compression | No | No server option, proxy or middleware configures any of them |
| Asynchronous or batched I/O | Not applicable | There is no external store to batch against |

The per-request cost profile that follows from the table is flat in stored data for keyed routes and linear for listings, which is why the design performs acceptably at small record counts and degrades only on the two unpaged listings and on credential-registry size.

#### 6.1.2.5 Capacity Planning Guidelines

Capacity planning for this system is a memory-and-restart exercise, not an instance-count exercise. The guidelines below are derived from the cost model in 5.4.5 and the state-locality constraint above; they describe how to size what exists, and they do not substitute for the architectural work that horizontal scaling would require.

| Capacity dimension | Unit cost or driver | Planning guidance |
| --- | --- | --- |
| Instance count | Correctness requires exactly one live instance per component (SC-001) | Size for one instance; treat any additional instance as a data partition, never as extra capacity for the same records |
| Memory | Proportional to the total number of records ever created since process start; no eviction (SC-002) | Establish the per-record footprint empirically and treat a planned restart — with total data loss — as the only memory-release event |
| Throughput | One event loop (warehouse) or one uvicorn worker (order service) per process; per-request cost O(1) plus JSON serialisation (PR-004) | Benchmark the single process and accept its ceiling, or increase host CPU; there is no in-process worker knob configured |
| Listing latency and payload | Linear in stored records, with the whole collection in one response (PR-005) | Bound the number of records on the two listing routes; beyond that the answer requires pagination, which does not exist |
| Authenticated request cost | O(r) registry entries plus one constant-time comparison per equal-length entry (PR-007) | Keep `WAREHOUSE_API_KEYS` small; the registry is re-parsed per request and never cached |
| Latency objective | None declared (PR-006); the only numeric bounds are the harness's 10 s readiness, 5 s per-request and 60 s total test limits | Do not adopt the harness constants as an SLA; any real objective must be declared and measured, and no metric exists to measure it |

```mermaid
flowchart TD
    subgraph OneInstance["Current design: one instance per component"]
        Load["Caller traffic"]
        ProcOrder["customer-orders-api process<br/>1 uvicorn worker"]
        ProcWh["warehouse-catalogue-api process<br/>1 Node event loop"]
        MemOrder["Dicts: users, products, orders<br/>unbounded, lost on restart"]
        MemWh["Maps: inventory, shipments<br/>unbounded, lost on restart"]
        Load --> ProcOrder --> MemOrder
        Load --> ProcWh --> MemWh
    end

    subgraph Blocked["Why scale-out is blocked"]
        Second["A second instance starts empty"]
        Split["State partitions instead of sharing"]
        Invisible["A miss returns the same 404 body<br/>as a foreign-record refusal"]
        Second --> Split --> Invisible
    end

    subgraph Prerequisites["Prerequisites for horizontal scaling — absent from the repository"]
        SharedStore["Shared external store for the five collections"]
        Balancer["Load balancer or ingress with health-based steering"]
        Metrics["Emitted metrics for any scaling trigger"]
        Idempotency["Idempotent stock-moving writes"]
    end

    MemOrder -.->|"would move to"| SharedStore
    MemWh -.->|"would move to"| SharedStore
    SharedStore -.-> Balancer
    Balancer -.-> Metrics
    SharedStore -.-> Idempotency
    Split -.->|"blocked until"| SharedStore
```

*Figure 6.1.2-A — Scalability architecture: the single-instance design that exists, and the four components that horizontal scaling would require but that the repository does not contain.*


### 6.1.3 Resilience Patterns

Resilience in this system is entirely in-process and framework-provided. Nothing is redundant, nothing fails over, nothing is backed up, and shutdown is not graceful; the one deliberate resilience policy in the codebase is fail-closed authorization. The posture is coherent for a two-service composition with no external dependencies — a component cannot be brought down by a failing dependency because it has none — but it leaves every state-bearing failure unrecoverable.

| Resilience concern | Status | Evidence |
| --- | --- | --- |
| Fault containment within a request | Present — guards precede every mutation | `app/main.py` lines 52–59; `src/server.js` lines 94–103 |
| Fail-closed admission | Present — empty registry refuses all shipment calls | `src/server.js` lines 12–28, 53; `test/security.test.js` T9 |
| Graceful shutdown and connection draining | Absent — no signal handler | `src/index.js` lines 1–3; `test/e2e/shipment-flow.test.js` line 119 |
| Replication, standby or warm failover | Absent | No second-process, replica or supervisor configuration anywhere |
| Backup and restore | Absent | No snapshot, export, import or replay route in either tree |
| Server-side timeout, rate limit or shedding | Absent | No timeout, limiter or concurrency cap in either tree |

#### 6.1.3.1 Fault Tolerance Mechanisms

Fault tolerance operates at two scales: per request, where the controls are real and tested, and per process, where nothing exists.

**Per-request controls.** These are the mechanisms that keep a failing request from corrupting shared state:

- **Guards precede mutation.** `POST /orders` checks product existence, quantity sign and stock before decrementing (`app/main.py` lines 52–59); `POST /shipments` checks the SKU, the quantity and the stock before decrementing and inserting (`src/server.js` lines 94–103). A refusal leaves the collections unchanged, which the security suite asserts for a refused dispatch by re-reading the record as `status: "created"` (`test/security.test.js` lines 217–220).
- **Authorization decides before state.** On both shipment routes the ownership comparison precedes the state guard (`src/server.js` lines 111, 121–124), so a non-owner cannot learn a record's state from a `409`.
- **Refusals are indistinguishable.** A foreign record and an unknown identifier return the same status and the same body (`src/server.js` lines 109–113), asserted field-by-field by `assertRefusedLikeUnknown` (`test/security.test.js` lines 79–86).
- **Comparison cannot itself fail.** The byte-length gate before `crypto.timingSafeEqual` prevents an unequal-length throw from surfacing as a `500` and disclosing the expected token length (`src/server.js` lines 48–57).
- **One response projection.** `publicShipment` is the sole body-construction site, so a handler cannot leak the internal `owner` field (`src/server.js` lines 65–75).
- **Opaque identifiers.** Product, order and shipment ids are random UUIDs (`app/main.py` lines 42, 60; `src/server.js` line 101), so no collection can be enumerated.

**Blast radius.** Because no handler performs network, disk or database I/O (PR-004), no external failure can propagate into a service, and a service failure cannot propagate outward except as refused connections. The blast radius of any single fault is one process and the records it holds.

| Failure class | Blast radius | Containment today | Remaining gap |
| --- | --- | --- | --- |
| Refused business request | One request | Guards run before mutation; stores unchanged | None observed |
| Unauthenticated or foreign shipment request | One request | Uniform `401` / `404` bodies; no state read in depth | No rate limit or lockout, so credential guessing is unbounded (SI-008) |
| Uncaught exception in a handler | One request | Framework default `500` — JSON-error conventions bypassed on the warehouse side | HTML body containing the stack unless `NODE_ENV=production`, which nothing sets (5.4.3) |
| Concurrent order placement on one instance | Whole stock ledger | None within the handler — check and decrement are separate statements (`app/main.py` lines 57–59) | Overselling window (SC-003); the warehouse service does not share it because its handlers are synchronous |
| Process crash or host loss | One component and all its data | None | No supervisor, no restart policy, no persisted state (6.1.3.2) |
| Slow or stalled client | One connection slot | None — no server-side request timeout or connection cap | A socket can be held for as long as the client keeps it open |

#### 6.1.3.2 Disaster Recovery Procedures

There is no disaster-recovery procedure in the repository, and the architecture makes one impossible without new work: the authoritative state of the system is the memory of a running process, so a restart is simultaneously the recovery action and the data-loss event (5.4.6).

| DR attribute | Current value | Consequence |
| --- | --- | --- |
| Recovery point objective | Zero retention — every record created since process start is lost | No durable copy of any user, product, order, inventory item or shipment exists to recover |
| Recovery time objective | One process start; no warm-up, migration or dependency check | A restarted process answers `GET /health` with `200` immediately |
| Backup mechanism | None | No driver, file writer, snapshot route or scheduled job in either tree |
| Restore mechanism | None | No import, seed or replay route in either tree |
| Durable assets | Source code plus four pip pins and one npm pin | `.gitmodules`; `requirements.txt`; `package.json` |

**A recovered process is indistinguishable from a healthy populated one.** `GET /health` returns the constant `{"status":"ok"}` without reading a store (`app/main.py` lines 21–23; `src/server.js` line 77), so an operator or monitor cannot tell from the probe that a restart emptied the system. Combined with the absence of metrics and per-request logs (5.4.1, 5.4.2), a silent total data loss produces no signal other than the first caller's `404`.

**Shutdown is not graceful.** `src/index.js` registers no signal handler, no connection drain and no state flush, so `SIGTERM` terminates immediately and drops in-flight requests; the end-to-end harness relies on exactly that behaviour and escalates to `SIGKILL` only if the process outlives five seconds (`test/e2e/shipment-flow.test.js` lines 119–137). Port release therefore depends on process death rather than on an orderly close.

**The documented start command is not a recovery command.** Recovery must run `node src/index.js`, because `npm start` invokes `node src/server.js`, which never binds a listener (`package.json` line 5; `src/server.js` line 130). A supervisor configured from the service's own run book would therefore restart-loop on a process that exits without serving traffic, turning a single crash into a sustained outage (3.6.2, TC-007).

#### 6.1.3.3 Data Redundancy Approach

No data is replicated. Each of the five collections exists as a single copy in one process's memory, and no mechanism writes, mirrors, snapshots or exports it.

| Data set | Copies in the system | Survives restart | Recovery source |
| --- | --- | --- | --- |
| `users`, `products`, `orders` (`app/main.py` line 6) | One, in the order process | No | None |
| `inventory`, `shipments` (`src/server.js` lines 6–7) | One, in the warehouse process | No | None |
| Credential registry (`WAREHOUSE_API_KEYS`) | Zero persisted copies — re-derived from the environment on every authenticated request (lines 12–28, 53) | Yes | The operator's process environment |
| Process configuration (`PORT`) | Zero persisted copies — read once at start (`src/index.js` line 2) | Yes | The operator's process environment |

The contrast in that table is the only genuine redundancy property in the system: **configuration is redundant by being external and stateless**, while **state is not redundant at all**. The registry re-parse is what lets the security suite empty the credential store mid-run and observe the next request fail closed (`test/security.test.js` lines 295–311).

One duplication exists but provides no resilience: both components keep a stock counter (6.1.1.1), and neither replicates to the other, so the same physical quantity is tracked twice with no reconciliation and no notification path (TC-004). Losing either process loses one ledger with no effect on the other, which is the opposite of redundancy.

#### 6.1.3.4 Failover Configurations

No failover configuration exists — no standby, no warm or hot replica, no leader election, no dual-write, no DNS or ingress failover, and no process supervisor to restart a dead process (3.6.4). Failover for this system is a manual operator action performed cold.

| Failure | Detected by | Recovery available today | Data outcome |
| --- | --- | --- | --- |
| Process crash | Nothing inside the repository; an external monitor could poll `GET /health` | Manual restart of the affected process | All records created by that process are lost |
| Host loss | External monitoring only | Manual redeploy on another host from source and pins | Total loss of both components' state |
| Port already in use | The runtime; `src/index.js` attaches no server `error` listener, so the failure is neither handled nor retried in-process | Manual diagnosis and restart on a free port | None lost, service unavailable until restarted |
| Credential registry missing or emptied | The next authenticated request, as `401` | Restart with a correct `WAREHOUSE_API_KEYS` value | None lost; shipment surface unavailable meanwhile |
| Corrupted in-memory state | Nothing — no integrity check, no read-time validation | Restart, accepting total loss | All state lost |
| Slow dependency or saturation | Not applicable — no dependency, no saturation signal | None defined | None |

**Cold start is the only failover primitive.** An operator can start a second process on a different port (`PORT`; uvicorn's `--port`), but that process begins with empty collections and answers `404` for every record the first process created (SC-001), so the outcome is a fresh service rather than a continuation. The end-to-end harness demonstrates the same primitive in isolation: `SIGTERM` ends the child, the port is released by process death, and a subsequent start binds cleanly (`test/e2e/shipment-flow.test.js` lines 28–45, 119–137).

#### 6.1.3.5 Service Degradation Policies

Exactly one degradation policy is deliberate and documented: **fail closed**. An unset, empty or entry-less `WAREHOUSE_API_KEYS` yields an empty registry, so the three shipment operations refuse every caller with `401 {"error":"unauthorized"}` instead of admitting them (`src/server.js` lines 12–28, 53; `README.md` line 19; `test/security.test.js` lines 295–311). It is the correct choice for an authorization store and the only graded behaviour the system has.

| Condition | Order service | Warehouse open routes | Warehouse shipment routes |
| --- | --- | --- | --- |
| Normal operation | Full surface available | Available | Available to registered callers, scoped by ownership |
| `WAREHOUSE_API_KEYS` unset, empty or entry-less | Unaffected — reads no environment | Available, including anonymous `POST /inventory` writes | Every request refused `401` (fail closed) |
| Registry reduced to a subset of callers | Unaffected | Available | Refused for the removed callers; their records become unreachable |
| Process memory exhausted | Unpredictable — no limit, no handler | Unpredictable | Unpredictable |
| Second instance added | Disjoint state | Disjoint inventory | Disjoint shipments; foreign-process records answer `404` |
| Bind failure at start | Process does not serve (`npm start` path exits without listening) | Serving never begins | Serving never begins |

**Degradation is binary at the route level and total at the credential level.** All three shipment operations share one registry check, so a registry problem removes shipment reads and writes together — there is no read-only mode that would let an operator continue querying shipments while creation is disabled. There is equally no queueing of refused writes, no sampling, no shedding and no rate limiting: a request is either fully served or refused with a status code, and the caller absorbs the difference.

**The degradation is asymmetric between surfaces, and the asymmetry is security-relevant.** With a misconfigured registry the shipment surface is unavailable while anonymous inventory intake keeps succeeding, so state continues to accumulate where no shipment operation can subsequently read or draw on it. Meanwhile `GET /health` still returns `200` because the probe reads no configuration and no store, so the health endpoint cannot express the outage at all — the only place a caller learns of it is a `401`.


### 6.1.4 Resilience Pattern Implementation Flow

The diagram below assembles the controls described in 6.1.3.1 into the path a single request actually takes, stops where those controls stop, and shows the process-level path that no control covers. It is the implementation view of the system's resilience patterns: two admission paths with different guarantees, one shared mutation discipline, and a terminal state in which a recovered process cannot be distinguished from a healthy one.

```mermaid
flowchart TD
    Inbound["Inbound request"] --> Branch{"Which surface?"}

    Branch -->|"order routes — no admission step"| OrderGuard["Business guards: product exists,<br/>quantity positive, stock sufficient"]
    OrderGuard -->|refused| RefuseDetail["400 / 404 / 409 detail body<br/>stores untouched"]
    OrderGuard -->|accepted| MutateOrder["Decrement stock in place,<br/>mint order UUID, store record"]

    Branch -->|"warehouse shipment routes"| Count["Count authorization fields<br/>in rawHeaders — exactly one required"]
    Count -->|"zero or several"| Refuse401["401 error unauthorized<br/>store untouched"]
    Count -->|exactly one| Pattern{"Anchored Bearer pattern<br/>matches presented value?"}
    Pattern -->|no| Refuse401
    Pattern -->|yes| Compare["Length gate, then timingSafeEqual<br/>against registry re-parsed from env"]
    Compare -->|no match| Refuse401
    Compare -->|"match: req.caller set"| Own{"Ownership compared<br/>before the state guard"}
    Own -->|"foreign or unknown id"| Refuse404["404 shipment not found<br/>identical body for both cases"]
    Own -->|owner| MutateShip["Decrement quantity,<br/>store SHP-uuid record"]

    Branch -->|"warehouse open routes"| OpenHandler["/health and /inventory —<br/>no admission decision"]
    OpenHandler --> MutateOpen["Inventory write accepted anonymously"]

    MutateOrder --> Served["Served: 200 or 201 JSON"]
    MutateShip --> Project["publicShipment projection:<br/>five fields plus carrier when set"]
    MutateOpen --> Served
    Project --> Served

    Throw["Uncaught handler throw"] --> Frame500["Framework default 500<br/>HTML body on the warehouse side"]

    Served -.->|"no server-side timeout,<br/>no drain, no snapshot"| Death["Process death: all state existed<br/>only in this process's memory"]
    Death --> Restart["Restart with empty collections"]
    Restart --> Probe["GET /health answers 200 immediately"]
    Probe --> Blind["Recovered-empty and healthy-populated<br/>are indistinguishable to the probe"]
```

*Figure 6.1.4-A — Resilience pattern implementations: the admission, guard, mutation and failure paths a request can take.*

**Request lifecycle, step by step.**

1. **Admission differs by surface.** The order service has no admission step at all — every route is anonymous (5.4.4). The warehouse shipment routes require exactly one `authorization` field, counted directly in `req.rawHeaders` because Node otherwise keeps only the first of repeated fields (`src/server.js` lines 38–42). The warehouse open routes take no decision.
2. **Verification is constant-time and fail-closed.** The presented value must match an anchored pattern that excludes whitespace and commas (line 32), and each registry entry is compared behind a byte-length gate using `crypto.timingSafeEqual` (lines 53–57). Every refusal on this path is the same `401` body with the store untouched.
3. **Authorization precedes state.** On both shipment routes the ownership comparison runs before the status guard (lines 111, 121–124), and a foreign record answers exactly what a missing one answers — the property `assertRefusedLikeUnknown` enforces (`test/security.test.js` lines 79–86).
4. **Guards precede mutation.** No handler writes before it validates, so a refused request leaves the collections byte-identical to their prior state.
5. **Mutation is a single in-process sequence.** In the warehouse service it cannot interleave, because handlers are synchronous over a Map (`src/server.js` lines 100–103). In the order service the stock check and decrement are separate statements (`app/main.py` lines 57–59), which is the one place where a correctness window exists (SC-003).
6. **Responses are projected once.** Shipment bodies are built only by `publicShipment` (lines 65–75), so the internal `owner` field cannot leak.
7. **Where the controls stop.** An uncaught throw reaches the framework's default handler — a `500` whose warehouse-side body is HTML containing the stack unless the deployment sets `NODE_ENV=production`, which nothing does (5.4.3). There is no error middleware and no registered exception handler to convert it to the service's JSON envelope.
8. **Process-level failure is uncovered.** Nothing drains connections, snapshots state or flushes on exit, and the restart that follows comes up healthy and empty, with a probe that cannot report the difference.

**Verification coverage of these controls.** The controls above are not merely implemented; most are asserted, and the unasserted ones are the process-level gaps.

| Resilience control | Asserted by | Location |
| --- | --- | --- |
| Uniform `401` for absent, malformed, wrong-scheme, joined and unknown credentials | `T1`, `T2` (seven refusal forms) | `test/security.test.js` lines 88–119 |
| Refused dispatch leaves the record in `created` | `T6` | lines 217–220 |
| Foreign record indistinguishable from unknown identifier | `T6`, `T10`, extra-segment case | lines 214–216, 286–291, 321–323 |
| Fail-closed behaviour when the registry is emptied, with restoration asserted | `T9` | lines 295–311 |
| Ownership taken from the credential, never from the body or headers | `T10` | lines 313–371 |
| Stop path depends on `SIGTERM` with no signal handler, escalating to `SIGKILL` | `stopService` in the end-to-end suite | `test/e2e/shipment-flow.test.js` lines 119–137 |
| Liveness contract on both components | `routes.test.js`; `test_routes.py` | `test/routes.test.js` lines 7–17; `tests/test_routes.py` lines 11–12 |

Four resilience behaviours are unasserted anywhere: that a restart loses all state (no test restarts a service and re-reads a record), that no server-side request timeout exists, that concurrent order placement can oversell, and that a bind failure surfaces as an unhandled error event rather than a handled refusal. Until those are covered, the system's recovery properties rest on code review rather than on evidence.


### 6.1.5 References

- `services/customer-orders-api/app/main.py` — the order service's entire HTTP surface, its three process-local stores, handler guards and the stock check/decrement sequence that carries the overselling window.
- `services/customer-orders-api/app/__init__.py` — empty package marker that makes `app.main` importable; establishes that `app/` holds no further modules.
- `services/customer-orders-api/README.md` — the documented run command and loopback bind (`127.0.0.1:8000`), the test command, and the service's own statement of deliberately untested behaviour.
- `services/customer-orders-api/requirements.txt` — four exact pins establishing `httpx` as a `TestClient` transport only and the absence of any outbound client dependency.
- `services/customer-orders-api/tests/test_routes.py` — the asserted liveness contract (`GET /health` → `{"status": "ok"}`) and the suite's in-process test model.
- `services/warehouse-catalogue-api/src/server.js` — the Express app: anonymous and authenticated route split, `parseApiKeys`, the bearer middleware with its raw-header count and length-gated `timingSafeEqual`, ownership-before-state ordering, `publicShipment`, the two process-local Maps, and the absent `listen` call that makes `npm start` serve nothing.
- `services/warehouse-catalogue-api/src/index.js` — the only listener in the warehouse service: `PORT` default `3000`, startup banner, no signal handler, no server `error` listener.
- `services/warehouse-catalogue-api/package.json` — the `start` and `test` scripts, the single `express` pin, and the entry-point divergence from the working launch path.
- `services/warehouse-catalogue-api/README.md` — the documented fail-closed credential model, per-route protection, the `401`/`404` contract, and the `SHP-<uuid>` identifier format.
- `services/warehouse-catalogue-api/test/security.test.js` — the resilience assertions cited: T1 and T2 refusal uniformity, T6 refused-dispatch immutability, T9 fail-closed registry, T10 credential-derived ownership, and the router's HTML 404 case.
- `services/warehouse-catalogue-api/test/e2e/shipment-flow.test.js` — the only cross-process harness: free-port reservation, `PORT` and `WAREHOUSE_API_KEYS` injection, `/health` readiness polling with its timeout constants, and the `SIGTERM`-then-`SIGKILL` stop path.
- `services/warehouse-catalogue-api/test/routes.test.js` — the in-process liveness contract on the warehouse side.
- `services/warehouse-catalogue-api/test/` — the three-tier suite layout (contract, security oracle, end-to-end) and its dependency-free, self-contained file structure.
- `services/` — confirms no orchestration, no shared configuration, no workspace manifest and no service-to-service wiring between the two components.
- `.gitmodules` — the two submodule stanzas that compose the components into one repository at pinned commits, rather than at runtime.
- `README.md` — the parent's statement that it is intentionally metadata-only, with all application behaviour in the two submodules.
- No web source was used: every fact in this section derives from the repository files listed above, including the absence findings, which rest on a full sweep of every file in both service trees.

Cross-references within this specification: 5.1 (architecture style, component inventory, data flow), 5.4 (observability, error handling, authentication, declared performance limits, disaster recovery), 3.6 (toolchain, run and configuration commands, absent containerization and CI), and the constraint identifiers TC-004, TC-007, SC-001, SC-002, SC-003, SC-004, SI-008, PR-001 to PR-007.


## 6.2 Database Design

### 6.2.1 Applicability Determination

**Database Design is not applicable to this system.** No component of either service opens a connection to a database, declares a schema, runs a migration, serialises a record to disk or reads one back. The state the system keeps is five collections held in the memory of two service processes: three Python dictionaries created at import in `services/customer-orders-api/app/main.py` (line 6) and two JavaScript `Map` objects created at require time in `services/warehouse-catalogue-api/src/server.js` (lines 6–7). Record shapes exist only as whatever the handlers write.

| Area examined | Finding | Evidence |
| --- | --- | --- |
| Declared dependencies | Four Python pins and one npm pin, none a data client — no driver, ORM, ODM, migration tool, connection pool or cache library | `services/customer-orders-api/requirements.txt` lines 1–4; `services/warehouse-catalogue-api/package.json` line 6 |
| Schema definition | No DDL, schema file or model layer. The only typed shapes are three request models that validate inbound JSON, not stored records | `app/main.py` lines 8–19; object literals at `src/server.js` lines 85 and 102 |
| Connection configuration | No host, port, DSN, credential or `DATABASE_URL`. The order service reads no environment variable at all; the warehouse service reads only `PORT` and `WAREHOUSE_API_KEYS` | `src/index.js` line 2; `src/server.js` line 53 |
| Migration artefacts | No migration directory, seed script, fixture file or schema-version table anywhere in either service | Full inventory of the 12 files under `services/` |
| Durable file I/O | No `open(`, `fs.`, `writeFile`, `readFile`, `json.dump` or `pickle`. Nothing is serialised except HTTP response bodies | Sweep of every `.py` and `.js` file under `services/` |
| Adjacent stores | No cache, message queue, search index, object bucket or session store — no client, endpoint or bucket name | Same sweep; 3.5.3 |

A keyword sweep of every file under `services/` for the standard datastore vocabulary (`sqlite`, `postgres`, `mysql`, `mongo`, `redis`, `dynamodb`, `knex`, `sequelize`, `prisma`, `DATABASE_URL`, `pool`, `replica`, `backup`, `snapshot`, `migration`, `retention`, `audit`, `timestamp`) matches exactly one line in the whole tree, and it concerns HTTP sockets rather than storage: "Released here rather than left to the connection pool" (`services/warehouse-catalogue-api/test/e2e/shipment-flow.test.js` line 99).

The specification of record notes that the project's default technology stack names MongoDB (3.5.4). No MongoDB driver, ODM, connection string, container definition or collection schema exists in the checkout, so there is no partially built database design to describe — the reference stack's database tier is entirely unimplemented.

**What the module-level collections imply.** A database design is the set of decisions a system makes about durable, shared, constrained data. Those decisions exist here in degenerate form, and they are load-bearing for the rest of the architecture.

| Property | Value in this system | Operational consequence | Evidence |
| --- | --- | --- | --- |
| Durability | None — records exist only in the owning process's heap | Every record is destroyed by a restart, and the liveness probe cannot report the loss | `app/main.py` line 6; `src/server.js` lines 6–7; health handlers at lines 21–23 and 77 |
| Sharing | None — one copy per process | A second instance answers `404` for records created by the first | `src/server.js` lines 107–115; 6.1.3.3 |
| Integrity | Enforced once at write time and never again; nothing is ever deleted, so references cannot later dangle | The two services hold unreconciled ledgers for the same physical stock | `app/main.py` lines 52–54; `src/server.js` lines 94–95; 3.5.2 |
| Concurrency | No transaction, lock, version field or isolation level | Check-then-write sequences can interleave: order stock (`app/main.py` lines 57–59) and dispatch state (`src/server.js` lines 124–126) | `app/main.py` line 51; `src/server.js` line 117 |
| Growth | Unbounded — no cap, TTL, eviction or delete route | Process memory is the only ceiling, and both listings return the entire collection | `app/main.py` line 48; `src/server.js` line 90 |
| Recovery | Restart from source at pinned commits; no restore path | Recovery and total data loss are the same event | `.gitmodules`; 6.1.3.2 |

Sections 6.2.2 to 6.2.7 therefore treat the five module-level collections as the schema of record. They document the keys, record shapes, relationships and constraint behaviours that do exist, and record each conventional database-design concern — indexing, partitioning, replication, backup, migration, retention, audit, pooling, batching — with the finding and the evidence for its absence.


### 6.2.2 Data Model and Entity Relationships

The schema of record for this system is the set of shapes its handlers write. No declaration enforces those shapes: the three Pydantic models in `app/main.py` validate inbound requests only (`EmailStr` is imported at line 2 and never used), and the Node service builds plain object literals at `src/server.js` lines 85 and 102 with destructured request fields. Reads re-validate nothing.

#### 6.2.2.1 Entity Inventory and Record Shapes

Five entities exist, all of them module-level collections recreated empty at every process start. Two structural peculiarities recur: a collection's key is sometimes not stored inside its record (products) and sometimes duplicated inside it (orders, inventory, shipments), and no record anywhere carries a creation or modification timestamp.

**`users` — `services/customer-orders-api/app/main.py` line 6**

| Field | Type | Rule and source |
| --- | --- | --- |
| (map key) e-mail | `str`, exactly as submitted | Primary key. An `in` membership test precedes insert and a duplicate returns `409 email already registered` (lines 27–28). No case folding, trimming or format check |
| `id` | `str`, `uuid4()` | Minted at registration (line 29); returned to the caller (line 31) and reused as the login `user_id` (line 38) |
| `password` | `str` | Stored verbatim (line 30) and compared with `!=` on login (line 36). No hashing, length floor or strength rule |

**`products` — `app/main.py` line 6**

| Field | Type | Rule and source |
| --- | --- | --- |
| (map key) product id | `str`, `uuid4()` | Minted at creation (line 42). Not stored inside the record; injected as `id` only when a record is serialised (lines 44, 48) |
| `name` | `str` | Required by `ProductRequest` (line 13); no length or content rule |
| `price` | `float` | `ProductRequest.price` (line 14); negative values accepted; read at order time to compute `total` (line 65) |
| `stock` | `int` | `ProductRequest.stock` (line 15); negative values accepted at creation; decremented in place by accepted orders (line 59) |

The stored value is `payload.model_dump()` verbatim (line 43), so a product record holds exactly the model's three fields and nothing else.

**`orders` — `app/main.py` line 6**

| Field | Type | Rule and source |
| --- | --- | --- |
| (map key) order id | `str`, `uuid4()` | Minted at creation (line 60) and also stored as `id` inside the record (line 62), duplicating the key in the value |
| `product_id` | `str` | Copy of the request field (line 63); logical foreign key to the `products` key, resolved once at insert (lines 52–54) |
| `quantity` | `int` | Copy of the accepted request quantity (line 64); positive and no greater than the product's stock at that moment (lines 55–58) |
| `total` | `float` | `round(product["price"] * quantity, 2)` (line 65) — a price snapshot. No currency, line items, tax or discount |

The record carries no customer identity, no timestamp and no status; nothing links an order to an account in `users` (lines 61–66).

**`inventory` — `services/warehouse-catalogue-api/src/server.js` lines 6 and 85**

| Field | Type | Rule and source |
| --- | --- | --- |
| (map key) `sku` | `str`, caller-supplied | Non-empty and unique; a duplicate returns `409 duplicate sku` (lines 81–84). Case-sensitive and unnormalised, so `AB-1` and `ab-1` are distinct items |
| `sku`, `name` | `str`, `str` | `sku` is duplicated inside the record (line 85); `name` must be non-empty (line 81) with no length rule |
| `quantity` | `int` | `Number.isInteger` and non-negative at intake (line 81); decremented in place by accepted shipments (line 100); never restored by any route |
| `reorderLevel` | `int` | Defaults to `5` when absent (line 80); not validated and never read by any handler, so it is stored metadata only |

**`shipments` — `src/server.js` lines 7 and 102**

| Field | Type | Rule and source |
| --- | --- | --- |
| (map key) `id` | `str`, `SHP-<uuid4>` | `SHP-${crypto.randomUUID()}` (line 101), stored as key and duplicated in the record (line 102). No uniqueness check; collision assumed impossible. `README.md` line 21 records that this replaced sequential `SHP-<n>` ids |
| `sku` | `str` | Logical foreign key to the inventory key, resolved at insert (lines 94–95) and never re-resolved |
| `quantity` | `int` | Positive integer, no greater than the item's stock at that moment (lines 96–99) |
| `destination` | `str`, optional | Free-form; destructured from the body (line 93) and copied verbatim (line 102) with no schema, length or content rule |
| `status` | `str` | Exactly `created` at insert (line 102); the only transition sets `dispatched` (line 125) behind a string-equality guard (line 124) |
| `owner` | `str` | The authenticated caller id from `req.caller` (line 102); never emitted, because `publicShipment` omits it (lines 65–75) |
| `carrier` | `str`, optional | Absent until dispatch sets `req.body.carrier` or `'standard'` (line 126); returned only once defined (line 73) |

#### 6.2.2.2 Entity Relationships

The two services hold disjoint models with no shared key, so the relationships are drawn as two schemas rather than one.

```mermaid
erDiagram
    PRODUCTS ||--o{ ORDERS : "product_id"
    USERS {
        string email PK
        string id
        string password
    }
    PRODUCTS {
        string product_uuid PK
        string name
        float price
        int stock
    }
    ORDERS {
        string id PK
        string product_id FK
        int quantity
        float total
    }
```

*Figure 6.2.2-A — `customer-orders-api` in-memory schema. `users` is an island: no record in `products` or `orders` references it.*

```mermaid
erDiagram
    INVENTORY ||--o{ SHIPMENTS : "sku"
    CALLER_REGISTRY ||--o{ SHIPMENTS : "owner"
    INVENTORY {
        string sku PK
        string name
        int quantity
        int reorderLevel
    }
    SHIPMENTS {
        string id PK
        string sku FK
        int quantity
        string destination
        string status
        string owner FK
        string carrier
    }
    CALLER_REGISTRY {
        string callerId PK
        string token
    }
```

*Figure 6.2.2-B — `warehouse-catalogue-api` in-memory schema. `CALLER_REGISTRY` is not a stored collection: it is re-parsed from `WAREHOUSE_API_KEYS` on every authenticated request (`src/server.js` lines 12–28, 53) and holds no records of its own.*

| Relationship | Cardinality | How it is enforced | Evidence |
| --- | --- | --- | --- |
| `products` → `orders` | One product to zero or more orders; each order names exactly one product | `products.get(...)` at order insert, with `404` on a miss | `app/main.py` lines 52–54, 63 |
| `inventory` → `shipments` | One SKU to zero or more shipments; each shipment reserves exactly one SKU | `inventory.get(...)` at shipment insert, with `404` on a miss | `src/server.js` lines 94–95, 102 |
| Caller registry → `shipments` | One caller to zero or more shipments; each shipment has exactly one owner | `owner` copied from the credential, compared on read and dispatch | `src/server.js` lines 102, 111, 121 |
| `users` → `orders` | None | Orders record no customer reference at all | `app/main.py` lines 61–66 |
| `products` ↔ `inventory` | None | No mapping exists between a product UUID and a warehouse SKU | `app/main.py` line 42; `src/server.js` line 80 |

#### 6.2.2.3 Referential Integrity and Absent Cross-Service Mappings

Every reference is checked once, at insert, by an explicit lookup and a `404`. No database-level constraint object, trigger or cascade exists anywhere, and no reference is re-validated after the write.

| Reference | Checked at | Behaviour on a miss | After the check |
| --- | --- | --- | --- |
| `orders.product_id` → `products` key | `create_order` | `404 product not found`, nothing written | Never re-checked; the order keeps its captured `total` even if the product's price or stock later changes |
| `shipments.sku` → `inventory` key | `POST /shipments` | `404 sku not found`, nothing decremented | Never re-checked; a later inventory change does not touch the shipment |
| `shipments.owner` → caller registry | Every shipment read and dispatch | `404 shipment not found`, byte-identical to an unknown id | Re-evaluated per request against the registry parsed from the environment |

**References cannot dangle, but only because nothing is ever deleted.** A sweep of both service trees for `DELETE`, `delete`, `purge` and `expire` finds no match; no route removes a record, so a referrer cannot outlive its referent. The integrity property is a side effect of deletion being out of scope rather than of an enforced constraint — adding a delete route would create dangling references immediately, since nothing cascades.

One referential break does occur through configuration. Removing a caller from `WAREHOUSE_API_KEYS` leaves their shipments stored but unreachable: `GET /shipments/:id` compares `shipment.owner` against the current registry-derived caller and answers `404` for a record that still occupies memory (`src/server.js` lines 111–113; 6.1.3.5). No route can list, reclaim or purge those records.

| Absent mapping | Status | Consequence |
| --- | --- | --- |
| Order ↔ shipment for the same physical item | Absent | Two independent stock counters (`app/main.py` line 59; `src/server.js` line 100); a reservation in one is invisible to the other |
| Product UUID ↔ SKU | Absent | Nothing can translate an order-service product into a warehouse item; the correspondence is re-supplied by the caller or not at all |
| User account ↔ order | Absent | The order service cannot attribute an order to an account, and no route reads orders by customer |
| User account ↔ shipment | Replaced by `shipments.owner` | Ownership is expressed against configured caller ids, not end users; a customer has no warehouse identity |


### 6.2.3 Schema Design

There is no DDL to review. Schema design in this system reduces to the properties of the two collection types: a CPython `dict` in the order service and a JavaScript `Map` in the warehouse service. Both are hash tables keyed by a single value, both preserve insertion order, and neither supports a secondary index, a range scan or a declared constraint. The four areas below record what those structures give the system, and what the conventional alternatives are absent.

#### 6.2.3.1 Keys, Indexes and the Constraint Register

Five indexes exist — one per collection, each the collection's primary key. Nothing else is indexed.

| Index | Structure and key | Access paths it serves |
| --- | --- | --- |
| IX-01 `users` (order service) | `dict`, e-mail string as key | Duplicate check `payload.email in users` (line 27); credential lookup `users.get(...)` (line 35) |
| IX-02 `products` (order service) | `dict`, `uuid4` string as key | Product lookup on order creation `products.get(...)` (line 52) |
| IX-03 `orders` (order service) | `dict`, `uuid4` string as key | Membership test and record read (lines 71–73) |
| IX-04 `inventory` (warehouse service) | `Map`, caller-supplied `sku` as key | Duplicate check `inventory.has(...)` (line 84); stock lookup on shipment creation (line 94) |
| IX-05 `shipments` (warehouse service) | `Map`, `SHP-<uuid4>` as key | Ownership-checked read (line 108) and dispatch (line 118) |

| Full-scan access path | How it iterates | Consequence |
| --- | --- | --- |
| `GET /products` | `products.items()` spread into a list of records with `id` injected (line 48) | Cost and response size grow linearly with every product ever created; no filter, page, sort or cursor |
| `GET /inventory` | `[...inventory.values()]` (line 90) | Same linear behaviour over the whole inventory; response is the raw stored items, including `reorderLevel` |

| Secondary index that a relational design would carry | Status | Why it would be needed |
| --- | --- | --- |
| `orders.product_id` | Absent | Nothing queries orders by product; such a query would scan the whole `orders` dict |
| `shipments.sku` | Absent | No route lists shipments by SKU |
| `shipments.owner` | Absent | Ownership is compared on a record already fetched by primary key, so no lookup by owner exists |
| `shipments.status`, `products.name`, `products.price` | Absent | No route filters or sorts by any of them; there is no list-shipments route at all |

Because the structures are hash tables, keyed reads are O(1) on average and carry no ordering guarantee — the order visible in the two listings is insertion order, not a sorted order. There is no query planner, no statistics and no access-path choice: the access path is whatever the handler writes.

**Constraint register.** Every constraint the system enforces is a handler guard or a collection key. None is declared, and none survives outside the process that ran it.

| ID | Constraint | Enforced by | Result when violated |
| --- | --- | --- | --- |
| C-01 | `users` e-mail key is unique | `in` membership test in `register` | `409 email already registered` (lines 27–28) |
| C-02 | Request bodies match the declared model shapes | Pydantic v2 on `RegisterRequest`, `ProductRequest`, `OrderRequest` | Framework `422` with a `detail` array (lines 8–19) |
| C-03 | Order quantity is positive | Handler guard | `400 quantity must be positive` (lines 55–56) |
| C-04 | Order quantity does not exceed the product's stock | Handler guard | `409 insufficient stock` (lines 57–58) |
| C-05 | An order references an existing product | `products.get(...)` before any write | `404 product not found` (lines 52–54) |
| C-06 | Product stock never falls below zero | Implied by C-04 only under serial execution; no lock, version or atomic decrement | Unreachable guard — concurrent requests can interleave between lines 57 and 59 |
| C-07 | Product `price` and `stock` are non-negative | Not enforced — both accept negative values from the model | Accepted and stored (lines 14–15, 43) |
| C-08 | E-mail format and password strength | Not enforced — `EmailStr` is imported and unused | Accepted as any string (line 2) |
| C-09 | Product and order keys are unique | Implicit in `uuid4()` generation; no explicit check | Collision assumed impossible (lines 42, 60) |
| C-10 | Inventory payload: `sku` and `name` non-empty, `quantity` a non-negative integer | Handler validation | `400 invalid inventory payload` (lines 81–83) |
| C-11 | Inventory SKU is unique | `inventory.has(sku)` | `409 duplicate sku` (line 84) |
| C-12 | Inventory quantity never falls below zero | Implied by C-13; handlers are synchronous on one event loop | Unreachable guard in practice (`src/server.js` lines 79–128) |
| C-13 | Shipment quantity is a positive integer | Handler guard | `400 quantity must be positive` (lines 96–98) |
| C-14 | Shipment quantity does not exceed inventory quantity | Handler guard before decrement | `409 insufficient inventory` (line 99) |
| C-15 | A shipment references an existing SKU | `inventory.get(...)` before any write | `404 sku not found` (lines 94–95) |
| C-16 | Shipment status is `created` or `dispatched` | String-equality guard before the transition | `409 shipment cannot be dispatched` (lines 124–125) |
| C-17 | A shipment is visible only to its owner | `shipment.owner !== req.caller` | `404 shipment not found`, identical to an unknown id (lines 111, 121) |
| C-18 | Exactly one well-formed `Authorization` field per shipment request | Raw-header count plus anchored bearer pattern | `401 unauthorized` (lines 38–45) |
| C-19 | `reorderLevel` and `carrier` are well-formed | Not enforced — `reorderLevel` is unvalidated, `carrier` is free-form | Stored as received (lines 80, 126) |
| C-20 | Shipment key is unique | Implicit in `crypto.randomUUID()`; no explicit check | Collision assumed impossible (line 101) |

#### 6.2.3.2 Partitioning Approach

No partitioning exists at the storage layer: each collection is a single in-heap structure holding every record the process has ever created, with no shard key, range split, hash bucket, tenant scope or time-based segment. Four de facto partitions do exist, and each one is a source of architectural consequence rather than a capacity technique.

| Partition dimension | Reality | Effect |
| --- | --- | --- |
| Collection | Six distinct name spaces across the two services (`users`, `products`, `orders`, `inventory`, `shipments`, plus the derived caller registry) | No join, no cross-store read and no shared transaction is possible between any two |
| Service | Order-service product stock and warehouse inventory quantity are separate ledgers for the same physical goods | Neither side is authoritative; nothing reconciles the pair (`app/main.py` line 59; `src/server.js` line 100) |
| Process | Every process start creates a private, empty set of the five collections | Scale-out partitions state by process: a lookup routed to a non-owning instance answers `404` |
| Bucket inside a collection | None — a single flat hash table per collection | No way to age out, archive or cap a subset; the only release is process exit |

#### 6.2.3.3 Replication Configuration

Nothing is replicated. Each of the five collections exists as exactly one copy, in the memory of the one process that created it, and no mechanism writes, mirrors, streams or exports it.

| Replication aspect | Status | Evidence |
| --- | --- | --- |
| Replica count per record | One | `app/main.py` line 6; `src/server.js` lines 6–7 |
| Replication protocol (WAL, oplog, change stream, log shipping) | Absent | No such mechanism, configuration or dependency in either tree |
| Promotion, election or failover controller | Absent | No supervisor, orchestration manifest or second-process configuration |
| Read replica | Absent | Reads and writes hit the same heap in the same handler |
| Configuration replication | Present, by re-derivation | `WAREHOUSE_API_KEYS` is re-parsed on every authenticated request (`src/server.js` line 53); `PORT` is read once at start (`src/index.js` line 2) |
| Source replication | Present, via Git | Each service is a submodule pinned to a commit (`.gitmodules`; gitlinks `04259f8` and `5b36be8`) |

The contrast is the only genuine redundancy in the system: configuration is redundant because it is external and stateless, while state is not redundant at all. The per-request re-parse of the credential registry is what lets the security suite empty the registry mid-run and observe the next request fail closed (`test/security.test.js` T9, lines 295–311).

```mermaid
flowchart LR
    Env["Operator environment<br/>PORT and WAREHOUSE_API_KEYS"]
    Code["Git checkout at pinned commits"]

    subgraph OrderReplica["customer-orders-api — exactly one replica"]
        OStore[("users / products / orders<br/>one copy in process heap")]
    end
    subgraph WarehouseReplica["warehouse-catalogue-api — exactly one replica"]
        WStore[("inventory / shipments<br/>one copy in process heap")]
    end
    subgraph AbsentReplication["Replication mechanisms absent from the repository"]
        NoStandby["No standby, follower<br/>or read replica"]
        NoSharedStore["No shared external<br/>store or cluster"]
        NoSnapshot["No snapshot, WAL,<br/>change stream or export"]
        NoFailover["No failover controller,<br/>supervisor or election"]
    end

    Code -->|"process start"| OStore
    Code -->|"process start"| WStore
    Env -->|"re-read per authenticated request"| WStore
    OStore -.->|"no copy path"| NoStandby
    WStore -.->|"no copy path"| NoStandby
    NoStandby --- NoSharedStore
    NoSharedStore --- NoSnapshot
    NoSnapshot --- NoFailover
```

*Figure 6.2.3-A — Replication architecture: two single-replica stores plus the absent mechanisms that would make either one durable or redundant.*

#### 6.2.3.4 Backup Architecture

No backup, snapshot, export, dump or restore capability exists in either service. There is no serialisation path out of a collection, no scheduled job, no backup target and no import or replay route.

| Backup attribute | Value | Evidence |
| --- | --- | --- |
| Backup mechanism and target | None — no file, volume, bucket or external store is written | No file I/O or data-client dependency in either tree |
| Schedule and retention of backups | None — no scheduler, cron, job runner or retention rule | No orchestration or job artefact in the checkout |
| Restore mechanism | None — no import, seed or replay route; the service's own README lists no such step | `README.md` files in both services; no route writes a store from input other than a request |
| Recovery point objective | Total loss — every record created since process start | `app/main.py` line 6; `src/server.js` lines 6–7 |
| Recovery time objective | One process start; the probe answers `200` immediately with no warm-up | `src/index.js` line 3; health handlers at `app/main.py` lines 21–23 and `src/server.js` line 77 |

The only durable assets the system has are its source code and its dependency pins, and the only "backup" of application state is the Git history of the two submodules — which backs up behaviour, not data. Recovery is therefore a cold start that produces a healthy-looking but empty process: because `GET /health` returns a constant and reads no store, a restarted process is indistinguishable from a populated one until the first caller receives a `404` (6.1.3.2).


### 6.2.4 Data Management

Data management in this system is memory management. There is no migration tool, no schema version, no archive tier and no cache: records are created by a request, mutated in place by later requests, and destroyed with the process that holds them. The five areas below record each concern with the mechanism that stands in for it, or the evidence that none exists.

#### 6.2.4.1 Migration Procedures

No migration procedure exists, because no data outlives a code change. There is no migration directory or tool in either service, no seed script, no fixture file and no schema-version table; the only way to populate a collection is to call the API that writes it (3.5.2). The operative migration procedure is therefore: change the handler, restart the process, and let the empty collections be created by the new code.

| Change type | Procedure actually available | Data consequence |
| --- | --- | --- |
| Add or rename a record field | Edit the object literal or model, restart | No backfill is needed and none is possible; stores are empty at start |
| Change an identifier format | Edit the generator, restart | No key rewrite required. `README.md` line 21 records exactly this: shipments moved to `SHP-<uuid>` "in place of the previous sequential `SHP-<n>` ids" with no migration step |
| Change a constraint or guard | Edit the handler, restart | Prior records that would fail the new guard are gone; nothing is re-validated |
| Run two versions at once | Not supported | Each instance holds its own records in the shape its own code writes; no version tag exists to detect the divergence (6.2.4.2) |

#### 6.2.4.2 Versioning Strategy

Nothing stored carries a version. Record versioning, schema versioning and API versioning are all absent; the only versioned artefacts are software artifacts.

| Versioned artefact | Mechanism | Evidence |
| --- | --- | --- |
| Stored record shape | No version field, discriminator or `_v` on any record | Record literals at `app/main.py` lines 30 and 61–66; `src/server.js` lines 85 and 102 |
| HTTP surface | No version prefix or media type on any route in either service | Route decorators at `app/main.py` lines 21–73; `src/server.js` lines 77–128 |
| Service release | `package.json` declares `"version": "1.0.0"`; the order service declares no version anywhere | `package.json` line 3 |
| Dependency versions | Four exact `==` pins in `requirements.txt`; one exact npm pin in `package.json`; no lockfile, so transitive Python versions float | `requirements.txt` lines 1–4; `package.json` lines 6–7 |
| Deployment revision | Submodule gitlinks pinned to a commit; `.gitmodules` names no branch, tag or revision | `.gitmodules` lines 1–6; gitlinks `04259f8` (orders) and `5b36be8` (warehouse) |

The consequence is a single-version invariant that holds only by accident: because a code change requires a restart that empties the stores, every record in a process was written by the code now running. A mixed-version fleet would break that invariant silently — the divergence would surface only as a `404` or as a missing or extra JSON field, never as an error a caller could attribute to a schema mismatch.

#### 6.2.4.3 Archival Policies

No archival policy exists. There is no delete route, no TTL, no eviction rule, no tombstone field and no cold or durable tier to archive to.

| Archival concern | Status | Consequence |
| --- | --- | --- |
| Age-based archival | None | A record lives exactly as long as the process that created it |
| Capacity-based eviction | None | Collections grow without bound; process memory is the only ceiling |
| Soft delete or tombstone | None | No field marks a record as removed, and no route removes one |
| Prior values of mutable fields | None retained | `products.stock` (`app/main.py` line 59), `inventory.quantity` (`src/server.js` line 100) and shipment `status`/`carrier` (lines 125–126) are overwritten in place; the earlier value is unrecoverable |
| Transition history | Only the terminal state | A shipment keeps `status` and `carrier` but no timeline, no intermediate states and no timestamps (line 102) |

The only archival event in the system's lifecycle is process exit, which purges everything indiscriminately. Archival and deletion are therefore the same operation, and it is never selective: an operator cannot preserve the shipments while discarding the inventory.

#### 6.2.4.4 Storage and Retrieval Mechanisms

Storage is assignment into a hash table; retrieval is a keyed `get` or a full iteration; transport is JSON in both directions. Python `dict` and JavaScript `Map` both preserve insertion order, which is the only ordering the two listing routes can produce.

| Route | Access path | Ordering and payload bound |
| --- | --- | --- |
| `POST /users` | Membership test, then keyed insert | n/a — single record (lines 27–31) |
| `POST /login` | Keyed get, then string comparison | n/a — two fields returned (lines 35–38) |
| `POST /products` | Generated key, then keyed insert | n/a — single record (lines 42–44) |
| `GET /products` | Full iteration over `products.items()` | Insertion order; unbounded (line 48) |
| `POST /orders` | Keyed get of the product, in-place stock update, keyed insert | n/a — single record (lines 52–67) |
| `GET /orders/{order_id}` | Membership test, then keyed get | n/a — single record (lines 71–73) |
| `POST /inventory` | Duplicate check, then keyed insert | n/a — single record (lines 84–87) |
| `GET /inventory` | Full iteration over `Map.values()` | Insertion order; unbounded (line 90) |
| `POST /shipments`, `GET /shipments/:id`, `POST /shipments/:id/dispatch` | Keyed get, then in-place mutation or projection | n/a — single record (lines 94–127) |

**Write visibility.** A mutation is visible to every later request served by the same process, which the end-to-end suite asserts by reading inventory back as `6` after a shipment of `4` from an intake of `10` (`test/e2e/shipment-flow.test.js` lines 234–248). Visibility stops at the process boundary: a second instance sees none of it.

**How keys reach responses.** A product's key is injected as `id` at serialisation time because the record does not store it (lines 44, 48); an order's and a shipment's key is duplicated inside the record; an inventory item's `sku` is duplicated as a field. A user's e-mail key is returned only once, at registration (line 31); login returns `user_id` and the derived token (line 38).

**Retrieval limits.** No route filters, sorts, paginates, projects selected fields or serves a conditional read from a validator it manages. The entire retrieval vocabulary available to a client is "one record by primary key" and "the whole collection in insertion order".

#### 6.2.4.5 Caching Policies

There is no application-level cache in either service. The design has nothing to cache against: the collections are the only copy of the data, keyed reads are already O(1), and no external round trip exists to avoid.

| Cache layer | Status | Cost consequence |
| --- | --- | --- |
| Application cache, TTL map or memoisation | Absent | Every read is served from the live collection, so a read can never be stale and a write is never invalidated against a second copy |
| Credential registry cache | Deliberately absent — re-parsed from `WAREHOUSE_API_KEYS` on every authenticated request | O(r) parse plus one byte-length comparison per entry, per request (`src/server.js` lines 53–57); the benefit is that a registry change takes effect without a restart |
| HTTP cache headers | Not configured — no `Cache-Control`, `Expires` or `Vary` is set by either service | No client-side caching guidance is issued |
| Conditional requests / ETag | Only the Express default weak validator on `res.json`; no 304 path is written by the service | Validators may be emitted, but the application never acts on a conditional request (3.5.3) |
| Listing memoisation | Absent | Each `GET /products` and `GET /inventory` re-serialises the entire collection (lines 48 and 90) |


### 6.2.5 Compliance Considerations

The compliance posture follows directly from the storage posture: nothing is retained by policy, nothing is backed up, nothing is encrypted, nothing is logged, and access control exists on three of thirteen routes. Each area below records the finding and the evidence rather than a policy recommendation, which belongs to the remediation register rather than to this design description.

#### 6.2.5.1 Data Retention Rules

No retention rule is declared anywhere — no policy document, configuration value, TTL or purge job. Retention is an emergent property: a record survives exactly as long as the process that created it, and there is no per-record deletion path at all.

| Data class | Retention rule | Deletion path | Evidence |
| --- | --- | --- | --- |
| User credentials (e-mail and password) | Until process exit | None per record; only a wholesale restart | `app/main.py` lines 30, 71–73 |
| Product catalogue and stock levels | Until process exit | None | `app/main.py` lines 43, 59 |
| Order records | Until process exit | None | `app/main.py` lines 61–66 |
| Inventory items | Until process exit | None | `src/server.js` lines 85–86 |
| Shipments, including destination text | Until process exit | None | `src/server.js` lines 102–103 |
| Caller registry | Not stored; re-derived per request | Removing the entry from the environment makes the caller's shipments unreachable | `src/server.js` lines 12–28, 53 |

Two consequences are worth stating plainly. Growth is unbounded, so retention is limited by memory rather than by policy. And because no erasure route exists, a data-subject erasure request cannot be satisfied for one record without destroying every record in that process.

#### 6.2.5.2 Backup and Fault Tolerance Policies

No backup, availability, recovery or failover policy is declared, in either service's README or in any configuration file. What exists is fault tolerance inside a single request, and nothing outside it.

| Policy | Status | Effect |
| --- | --- | --- |
| Declared RPO, RTO or availability target | None | Operators have no commitment to plan against; the only published figures are the harness's own timeouts |
| Backup schedule and backup retention | None | There is no recoverable copy of any record (6.2.3.4) |
| Standby, replica or failover | None | Recovery is a cold start, performed manually |
| Graceful shutdown and connection draining | None — `src/index.js` registers no signal handler | `SIGTERM` ends the process immediately and drops in-flight requests |
| Per-request fault isolation | Present — every guard runs before its mutation | A refused `POST /orders` or `POST /shipments` leaves the stores byte-identical |
| Fail-closed admission | Present — an empty credential registry refuses every shipment request | Misconfiguration fails safe rather than open (`test/security.test.js` T9, lines 295–311) |

#### 6.2.5.3 Privacy Controls

| Control | Status | Evidence |
| --- | --- | --- |
| Password protection | None — passwords are stored and compared verbatim; the login token is the literal `token-<user_id>` and is validated by no route | `app/main.py` lines 30, 36, 38 |
| Encryption at rest | Not applicable and absent — no record is written outside the heap | `app/main.py` line 6; `src/server.js` lines 6–7 |
| Encryption in transit | Not configured — the order service is documented on loopback `127.0.0.1:8000`; the warehouse listener binds the runtime default host with no TLS option | `services/customer-orders-api/README.md` line 7; `src/index.js` line 3 |
| Response minimisation | Present on shipments — `publicShipment` omits `owner`, asserted in the end-to-end suite | `src/server.js` lines 65–75; `test/e2e/shipment-flow.test.js` lines 191–195 |
| Handling of personal data | `destination` is free-form, unvalidated and stored verbatim; no notice, consent or minimisation field exists | `src/server.js` lines 93, 102 |
| Order confidentiality | No ownership check on `GET /orders/{order_id}`; any caller holding an order UUID reads the record, so the only protection is the unguessability of `uuid4` | `app/main.py` lines 69–73 |
| Subject access, export and erasure | Absent — no route lists users, exports a store or deletes a record | No `GET /users`; sweep for delete routes returns nothing |
| Personal data in logs | None — the only log statement in either service is a startup banner | `src/index.js` line 3 |

#### 6.2.5.4 Audit Mechanisms

No audit mechanism exists. Neither service has a logger, an audit table, an event stream or a history field, and no record carries a timestamp, so the four questions an audit trail must answer are unanswerable from stored data.

| Audit question | Answer available today | Evidence |
| --- | --- | --- |
| Who created a user, product, order or inventory item? | Nothing is recorded | `app/main.py` lines 30, 43, 61–66; `src/server.js` line 85 |
| Who owns a shipment? | The `owner` field — the only actor attribution anywhere in the system | `src/server.js` line 102 |
| When was any record written or changed? | Unknown; no `datetime` import, no timestamp field and no clock read exists | Sweep of every `.py` and `.js` file for `datetime`, `timestamp`, `created_at` |
| What was the value before a change? | Unknown; every mutation overwrites in place, so the prior `stock`, `quantity` or `status` is gone | `app/main.py` line 59; `src/server.js` lines 100, 125–126 |
| Who was refused, and why? | Unknown; refusals are returned as status codes and never logged | `src/server.js` lines 42, 45, 58; `app/main.py` lines 28, 54, 56, 58 |

The one property that substitutes for audit evidence is behavioural and asserted only in tests: a refused dispatch leaves the record in `status: "created"` (`test/security.test.js` lines 217–220). At run time, nothing records that the refusal occurred.

#### 6.2.5.5 Access Controls

Access control is enforced at the HTTP boundary of the warehouse service and nowhere else. The stores themselves have a single access control — the process boundary.

| Surface | Write guard | Read guard | Row-level control |
| --- | --- | --- | --- |
| `users` | None — registration is anonymous (`app/main.py` lines 25–31) | No read route exists | Key scope only |
| `products` | None — creation is anonymous (lines 40–44) | None — `GET /products` is open (line 46) | None |
| `orders` | None — any caller may place an order (lines 50–67) | None — possession of the UUID is sufficient (lines 69–73) | None |
| `inventory` | None — `POST /inventory` is anonymous (`src/server.js` lines 79–88) | None — `GET /inventory` is open (line 90) | None |
| `shipments` | Bearer credential plus ownership (`src/server.js` lines 92, 117–123) | Bearer credential plus ownership (lines 107–113) | `shipment.owner` compared to `req.caller` |
| The stores themselves | — | — | None: any handler can read or mutate any record, including the two full-collection iterations (lines 48, 90) |

Three properties sharpen the picture. The credential registry is the only secret the system holds, it is supplied entirely by the operator through `WAREHOUSE_API_KEYS`, and it fails closed (`src/server.js` lines 12–28). The order service's login token is not an access credential — no route reads it, nothing stores it and it never expires (`app/main.py` line 38). And anonymous inventory write access means an unauthenticated caller can create items that shipment operations will then decrement, so the protected surface depends on an unprotected one.


### 6.2.6 Performance Optimization

Performance in this system is a function of hash-table access and JSON serialisation. Every cost is fixed by code rather than chosen by a planner, and the five conventional optimisation levers — query tuning, caching, pooling, read/write splitting and batching — are either absent or reduce to a property of in-memory collections.

#### 6.2.6.1 Access and Query Optimization Patterns

| Pattern | Implementation | Effect | Evidence |
| --- | --- | --- | --- |
| Hash-key access | `dict`/`Map` `get`, `set`, `has` | O(1) average per record, independent of collection size | `app/main.py` lines 35, 52, 71; `src/server.js` lines 84, 94, 108, 118 |
| Denormalised snapshot | `total` computed once at order creation | Order reads need no product lookup — a materialised join written at insert time | `app/main.py` lines 65, 71–73 |
| Cheap guards first | Product existence, then quantity sign, then stock | A refused write does the minimum work and touches nothing | `app/main.py` lines 52–58; `src/server.js` lines 94–99 |
| Authorization before state | Ownership compared before the dispatch status guard | A non-owner costs one comparison and learns nothing about state | `src/server.js` lines 121–124 |
| Length gate before constant-time compare | Byte lengths compared before `crypto.timingSafeEqual` | Avoids a throw that would surface as a `500` | `src/server.js` lines 53–57 |
| Single response projection | `publicShipment` builds every shipment body | One object construction per response, no per-handler work | `src/server.js` lines 65–75 |
| No relationship traversal | No read path resolves a reference (6.2.2.3) | Read cost is independent of related collections; no N+1 pattern can arise | `app/main.py` lines 71–73; `src/server.js` lines 108–115 |
| Unpaged listings | Whole-collection iteration | O(n) time and payload — the only super-constant path in the system | `app/main.py` line 48; `src/server.js` line 90 |

There is no query planner, no statistics, no prepared statement, no index selection and no execution plan to tune. The per-request cost model is fixed:

| Operation class | Cost | Driver |
| --- | --- | --- |
| Keyed read or write | O(1) average | One hash-table operation plus JSON serialisation of one record |
| Authenticated warehouse request | O(r) | Registry entries re-parsed from the environment per request (`src/server.js` line 53) |
| Listing request | O(n) | Records in the collection, fully serialised into one response |
| Memory footprint | Monotonic in records created | No eviction, TTL or cap (6.2.4.3) |

#### 6.2.6.2 Caching Strategy

No caching layer exists in either service, and none is needed to hide a remote round trip, because there is no remote dependency (6.2.4.5). The measurable omission is the credential registry: it is deliberately re-parsed per authenticated request, so every shipment request pays O(r) parsing and one comparison per equal-length entry, in exchange for a registry change taking effect without a restart (`src/server.js` lines 53–57).

| Cache opportunity | Present | Cost today |
| --- | --- | --- |
| Parsed credential registry | No — re-parsed per request | O(r) per authenticated request; grows with operator-configured callers |
| Listing response cache | No | Full re-serialisation on every `GET /products` and `GET /inventory` |
| HTTP revalidation | Only the Express default weak `ETag`; no 304 path is written | Validators may be emitted, but the application never acts on a conditional request |
| Response object reuse | No — a new object per response | Constant per response; `publicShipment` keeps this predictable |

#### 6.2.6.3 Connection Pooling

Connection pooling is not applicable: no component opens a database connection, so there is no pool to size, bound or exhaust.

| Pooling concern | Status | Note |
| --- | --- | --- |
| Database connection pool | Not applicable | No driver, connection string or data client exists in either manifest |
| Outbound HTTP client pool | Not applicable | Neither service makes an outbound call; the only `fetch` in the tree belongs to the tests |
| Server-side keep-alive and socket limits | Not configured | Nothing in either source tree sets a keep-alive, timeout, backlog or socket cap; framework defaults apply |
| Request body limit | Not configured | `express.json()` is applied with defaults (`src/server.js` line 4) |
| Concurrency capacity | One Node event loop; one uvicorn worker as documented | No worker count, cluster mode or thread-pool size is configured (`services/customer-orders-api/README.md` line 7) |

The nearest analogue to a pool is the process itself: one process serves every request, and the only bound on concurrent work is the host's scheduler. The one "connection pool" in the repository is a comment, not a mechanism — the end-to-end suite cancels response bodies explicitly so that a socket is not left to the HTTP client's pool (`test/e2e/shipment-flow.test.js` line 99).

#### 6.2.6.4 Read/Write Splitting and Concurrency

Read/write splitting is not applicable: a single in-process store serves both reads and writes, so there is no replica to route to and no lag to tolerate. The distinction that does matter in this system is how the two runtimes schedule a handler, because it decides whether a check-then-write can interleave.

| Property | `customer-orders-api` | `warehouse-catalogue-api` |
| --- | --- | --- |
| Handler dispatch | Plain `def` functions, so FastAPI runs them in a worker thread pool | Synchronous callbacks on one event loop |
| Can a check-then-write interleave | Yes — stock check and decrement are separate statements (`app/main.py` lines 57–59), as are the duplicate-e-mail check and insert (lines 27–30) | No — no `await` exists between a guard and its mutation (`src/server.js` lines 79–128) |
| Isolation guarantee | None: no lock, transaction, version field or atomic decrement | Single-threaded serialisation of each handler body |
| Read-your-writes within the process | Yes | Yes |
| Read-your-writes across processes | No — a second instance holds none of the records | No — a second instance holds none of the records |

Two correctness windows follow. Concurrent `POST /orders` calls can both pass the stock guard and decrement past the intended floor, and two simultaneous registrations of the same e-mail can both pass the membership test and overwrite one another's record — the same exposure 6.1.3.1 records as the overselling window. Beyond ILP.

#### 6.2.6.5 Batch Processing Approach

No batch processing exists. Every write is a single record produced by a single request, and there is no bulk endpoint, queue, buffer, scheduler or background worker in either service.

| Batching concern | Status | Consequence |
| --- | --- | --- |
| Bulk write endpoint | None | N records require N requests and N response envelopes |
| Bulk read, paging or streaming | None beyond the two full-collection listings | A client cannot request a subset, an offset or a page |
| Buffered or deferred write | None | Each write is applied synchronously inside its handler |
| Background job, scheduler or queue | None | There is no asynchronous path, so nothing can be batched after the response |
| Transactional grouping | None | Each request is its own unit; no multi-request operation is atomic |

The only loop over more than one record in either service is the listing serialisation (`app/main.py` line 48; `src/server.js` line 90). The end-to-end suite illustrates the absence of a batch surface by issuing its five calls sequentially (`test/e2e/shipment-flow.test.js` lines 145–248).


### 6.2.7 Data Flow Diagrams

The two services share no data path, so the flows are drawn separately. Both terminate in the same place: memory that only the serving process can read.

```mermaid
flowchart TD
    Client["Ordering client<br/>no credential"] --> Route["POST /orders<br/>OrderRequest"]
    Route -->|"product_id not found"| E404["404 product not found"]
    Route -->|"quantity not positive"| E400["400 quantity must be positive"]
    Route -->|"quantity above stock"| E409["409 insufficient stock"]
    Route -->|"accepted"| Mut["products key stock decremented in place"]
    Mut --> Rec["orders key = id, product_id, quantity, total"]
    Rec --> Resp["201 order record"]
    Resp -.->|"process exit"| Lost["Order record and stock level lost"]
```

*Figure 6.2.7-A — `customer-orders-api` write flow: one guarded in-place mutation followed by one insert, with no durable sink.*

```mermaid
flowchart TD
    Op["Warehouse operator<br/>Bearer credential"] --> Guard{"authenticate: exactly one<br/>Authorization field and Bearer match"}
    Guard -->|"missing, malformed or unknown"| U401["401 unauthorized"]
    Guard -->|"accepted: caller set"| Create["POST /shipments"]
    Create -->|"sku not found"| N404["404 sku not found"]
    Create -->|"quantity not positive"| Q400["400 quantity must be positive"]
    Create -->|"quantity above stock"| I409["409 insufficient inventory"]
    Create -->|"accepted"| Dec["inventory item quantity decremented in place"]
    Dec --> Store["shipments set record carrying owner"]
    Store --> Proj["publicShipment projection omits owner"]
    Proj --> Resp["201 shipment view"]
    Resp -.->|"process exit"| Gone["Inventory and shipments lost"]
    Resp -.->|"second instance"| Split["Disjoint Maps; foreign records answer 404"]
```

*Figure 6.2.7-B — `warehouse-catalogue-api` write flow: credential check, three inventory guards, one in-place decrement, one insert, one projection.*

| Flow | Store effect | Response | Terminal state of the data |
| --- | --- | --- | --- |
| `POST /orders`, accepted | `products[key]["stock"]` decremented; order inserted (lines 59–66) | `201` order record | Lost at process exit |
| `POST /orders`, refused | None — every guard precedes the decrement (lines 52–58) | `404`, `400` or `409` `detail` body | Nothing written |
| `POST /shipments`, accepted | `inventory` quantity decremented; shipment inserted with `owner` (lines 100–103) | `201` public shipment view | Lost at process exit |
| `POST /shipments/:id/dispatch`, accepted | `status` set to `dispatched`, `carrier` set (lines 125–126) | `200` public shipment view | Lost at process exit |
| `GET` routes | None — reads never mutate | Record, or the whole collection on the two listings | Served from live memory; a record created by another instance answers `404` |

**No flow joins the two diagrams.** Neither service contains an outbound HTTP client, message producer, queue consumer or shared store, and nothing maps a product UUID to a warehouse SKU (6.2.2.3). The only element common to both flows is a caller that knows both APIs, so any consistency between the order-service stock counter and the warehouse inventory counter is maintained — or not — entirely outside the system (3.5.2; 6.1.1.2).


### 6.2.8 References

- `services/customer-orders-api/app/main.py` — the order service's entire runtime: the three module-level dictionaries at line 6, the three request models (lines 8–19), the duplicate-e-mail guard (27–28), credential storage and comparison (30, 36), product storage via `model_dump()` (43), the order guards and in-place stock decrement (52–59), the order record with its price-snapshot `total` (61–66) and the unguarded order read (69–73).
- `services/customer-orders-api/app/__init__.py` — empty package marker establishing that `app/` holds no data-access module, repository layer or additional store.
- `services/customer-orders-api/requirements.txt` — the four exact pins that establish the absence of any driver, ORM, migration tool, pool or cache client.
- `services/customer-orders-api/README.md` — the documented run command and loopback bind `127.0.0.1:8000` (line 7), used for the transit-encryption finding, and the documented test command.
- `services/customer-orders-api/tests/test_routes.py` — `setup_function` clearing `users`, `products` and `orders` before each test, confirming the stores are shared module-level mutable state rather than per-request objects.
- `services/warehouse-catalogue-api/src/server.js` — the two Maps (lines 6–7), the `parseApiKeys` registry derivation (12–28), the bearer middleware and length-gated comparison (32–61), the `publicShipment` projection that omits `owner` (65–75), inventory validation and insert (79–88), the full inventory listing (90), the shipment write path with its guards and in-place decrement (92–105), the ownership-gated read (107–115) and the dispatch transition (117–128).
- `services/warehouse-catalogue-api/src/index.js` — the only listener: `PORT` read once at line 2, `app.listen` at line 3 and the single startup log; establishes that no signal handler, drain hook or flush exists.
- `services/warehouse-catalogue-api/package.json` — `"version": "1.0.0"` (line 3), the single `express` pin (line 6) and the empty `devDependencies` (line 7) that bound the data-client inventory.
- `services/warehouse-catalogue-api/README.md` — the `SHP-<uuid>` identifier change from sequential ids (line 21), the fail-closed credential model (line 19) and the per-route protection map (line 15).
- `services/warehouse-catalogue-api/test/security.test.js` — T6's assertion that a refused dispatch leaves the record in `status: "created"` (lines 213–220) and T9's fail-closed registry behaviour (lines 295–311).
- `services/warehouse-catalogue-api/test/e2e/shipment-flow.test.js` — the cross-process journey that proves in-place decrement and response minimisation: `reorderLevel` default (159–168), `SHP-<uuid>` id shape and absent `owner` (185–195), dispatch projection (214–216), read-back (230–232) and the `6`-remaining inventory assertion (245–248); also the socket-pool comment at line 99, the only datastore-adjacent vocabulary match in the tree.
- `services/` — the folder inventory (12 files, no data client in either manifest, no orchestration or shared configuration) on which the absence findings and the keyword-sweep result rest.
- `.gitmodules` — the two submodule stanzas with no branch, tag or revision, which make the Git checkout at pinned commits the only durable artefact.
- `blitzy/documentation/Technical Specifications.md` — the specification of record for the default stack naming MongoDB with no implementation (§3.5.4, line 1786) and for the Express default `ETag` behaviour recorded in §3.5.3.

Cross-references within this specification: 3.5 (store inventory, persistence strategy, absent caching and default-stack storage), 5.1 (architecture style and data flow), 6.1 (single-instance topology, scalability and resilience limits), and the constraint identifiers TC-01, TC-04, SC-01 to SC-05, SI-02, SI-05, SI-06, PR-04 and PR-05.

No web source was used. Every finding above derives from the repository files listed, including the absence findings, which rest on a keyword sweep of every `.py`, `.js`, `.json` and `.md` file in the two service trees.


## 6.3 Integration Architecture

### 6.3.1 Applicability Determination and Integration Posture

Integration Architecture **is applicable** for this system, in an inbound-only form. The checkout delivers two independently deployable HTTP APIs whose consumers are, by definition, external to their processes, and one of them enforces a machine-to-machine credential contract that a third-party caller must satisfy. What does not exist is any outbound direction: neither service calls the other, calls a third party, or publishes or consumes a message. This section therefore specifies the integration surface that is present — protocol, credential, authorization, contract and documentation — and names each absent mechanism with the evidence of its absence, so that no reader infers a capability from silence.

The determination rests on three inspected facts rather than on missing configuration. First, both import graphs are closed: `services/customer-orders-api/app/main.py` lines 1–3 import only `fastapi`, `pydantic` and `uuid`, and `services/warehouse-catalogue-api/src/server.js` lines 1–2 require only `node:crypto` and `express`. Second, no HTTP client is used at runtime in either service; `httpx==0.28.1` (`requirements.txt` line 4) is the transport beneath `fastapi.testclient` in `tests/test_routes.py` line 1, and the Node service declares no client dependency at all (`package.json` line 6). Third, a case-insensitive scan of every tracked file under `services/` returns no match for any broker, queue, gateway, webhook, retry, rate-limit, OAuth, JWT, CORS or TLS term, and a semantic search for outbound-call code returns nothing.

| Integration dimension | Position in this repository | Evidence |
| --- | --- | --- |
| Inbound HTTP API surface | Present — 13 operations across two listeners | `app/main.py` lines 21–73 (7 operations); `src/server.js` lines 77–128 (6 operations) |
| Service-to-service calls | Absent — closed import graphs, no client used at runtime | `app/main.py` lines 1–3; `src/server.js` lines 1–2; `requirements.txt` line 4 |
| Message broker or async transport | Absent — no producer, consumer, topic or client in either manifest or source tree | Dependency manifests; text scan of all 14 files under `services/` |
| API gateway, proxy or ingress | Absent — each service is a directly addressed listener | `src/index.js` line 3; customer `README.md` line 7 |
| Machine-checkable credential contract | Present — warehouse shipment routes only | `src/server.js` lines 12–61; warehouse `README.md` lines 12–19 |
| Machine-readable interface description | Present — customer service only | `GET /openapi.json` (OpenAPI 3.1.0, probed 200) |
| Transport security | Absent — cleartext HTTP/1.1 on both services | Probed `http_version=1.1`; no `--ssl-*` in the documented uvicorn invocation; `app.listen` bare |
| Browser-origin integration | Absent — no CORS middleware, no `access-control-*` response header on either service | Probed response headers on both services |

**Integration surfaces and their consumers.**

| Surface | Operations | Consumers | Contract artefact |
| --- | --- | --- | --- |
| Customer Orders API | 7 (`/health`, `/users`, `/login`, `/products`, `/orders`, `/orders/{order_id}`) | Any HTTP client; Swagger UI and ReDoc readers | Generated OpenAPI 3.1.0 at `/openapi.json`; `README.md` lines 5–13 |
| Warehouse Catalogue API | 6 (`/health`, `/inventory` ×2, `/shipments`, `/shipments/:id`, `/shipments/:id/dispatch`) | Any HTTP client holding a registered bearer token (shipment routes); any client at all (health and inventory) | Operator `README.md` lines 12–21; executable specification in `test/security.test.js` |

Two properties bound every finding that follows. The process is the integration boundary — there is no in-repo fabric crossing it, so the only shared interface between the two services is the shape of `GET /health`, which returns `{"status": "ok"}` in `app/main.py` lines 21–23 and `{status: 'ok'}` in `src/server.js` line 77, and even that is consumed by nothing inside the system. And the two services share no identifier space: orders reference product UUIDs generated at `app/main.py` line 42, shipments reference caller-supplied SKUs stored at `src/server.js` line 85, and neither record names a record in the other, so composition of the two APIs is entirely a client responsibility.


### 6.3.2 API Design

Both services expose a synchronous JSON-over-HTTP interface and nothing else. The customer service is served by uvicorn 0.34.0 in front of the FastAPI 0.115.6 ASGI application (`requirements.txt` lines 1–2); the warehouse service is served by Express 4.21.2 on Node's `http.Server` (`package.json` line 6; `src/index.js` line 3). Neither service offers a second protocol: there is no gRPC, GraphQL, SOAP, XML, file-drop, WebSocket or server-sent-event surface anywhere in the checkout.

#### 6.3.2.1 Protocol Specifications

| Property | Customer Orders API | Warehouse Catalogue API |
| --- | --- | --- |
| Transport | Cleartext HTTP/1.1 over ASGI (uvicorn, h11) | Cleartext HTTP/1.1 over Node `http.Server` |
| Bind address | `127.0.0.1:8000` in the documented invocation (`README.md` line 7) | All interfaces, `PORT` or `3000` (`src/index.js` line 2) |
| Request media type | `application/json` (Pydantic body parsing) | `application/json` only (`express.json()`, `src/server.js` line 4) |
| Response media type | `application/json` | `application/json; charset=utf-8`; `text/html` for framework errors |
| Caching validators | None emitted; `If-None-Match` ignored (probed 200) | Weak `ETag`; `If-None-Match` answered `304` (probed) |
| Body size bound | None configured; a 300 KB body was accepted (201) | `express.json()` default 100 KB; a 120 KB body returned 413 (probed) |

Method usage is narrow and uniform: `GET` for reads, `POST` for every write, and no `PUT`, `PATCH` or `DELETE` operation exists in either service, so no update or delete integration is offered. Successful creates answer 201 and reads 200; the only other codes are 400, 401, 404, 409 and the framework-level 422, 405 and 413. A wrong method on a known path is answered `405` with an `Allow` header by the customer service but `404` by the warehouse service, because Express registers no method-mismatch handler.

**Customer Orders API operations** (`app/main.py`).

| Operation | Success | Domain failures | Framework failures |
| --- | --- | --- | --- |
| `GET /health` (21–23) | 200 `{"status": "ok"}` | — | — |
| `POST /users` (25–31) | 201 `{id, email}` | 409 `{"detail":"email already registered"}` | 422 validation array |
| `POST /login` (33–38) | 200 `{user_id, token}` | 401 `{"detail":"invalid credentials"}` | 422 validation array |
| `POST /products` (40–44) | 201 `{id, name, price, stock}` | — | 422 validation array |
| `GET /products` (46–48) | 200 array of products | — | — |
| `POST /orders` (50–67) | 201 `{id, product_id, quantity, total}` | 404 `product not found`; 400 `quantity must be positive`; 409 `insufficient stock` | 422 validation array |
| `GET /orders/{order_id}` (69–73) | 200 order | 404 `{"detail":"order not found"}` | 422 path coercion |

**Warehouse Catalogue API operations** (`src/server.js`).

| Operation | Success | Domain failures | Framework failures |
| --- | --- | --- | --- |
| `GET /health` (77) | 200 `{"status":"ok"}` | — | — |
| `POST /inventory` (79–88) | 201 stored item | 400 `invalid inventory payload`; 409 `duplicate sku` | 400 HTML (malformed JSON); 413 (over 100 KB) |
| `GET /inventory` (90) | 200 array of items | — | — |
| `POST /shipments` (92–105) | 201 public shipment | 401 `unauthorized`; 404 `sku not found`; 400 `quantity must be positive`; 409 `insufficient inventory` | 400 HTML; 413 |
| `GET /shipments/:id` (107–115) | 200 public shipment | 401 `unauthorized`; 404 `shipment not found` | — |
| `POST /shipments/:id/dispatch` (117–128) | 200 with `carrier` | 401 `unauthorized`; 404 `shipment not found`; 409 `shipment cannot be dispatched` | 400 HTML; 413 |

Three protocol-level properties matter to an integrator. Listing routes are unpaged and unfiltered: `GET /products` (line 48) and `GET /inventory` (line 90) return whole collections, with no `limit`, cursor, sort or filter parameter accepted anywhere. No request accepts an idempotency key, a conditional-write precondition or a correlation identifier. And there is no content negotiation: neither service reads `Accept`, and no vendor media type is defined.

Identifier formats are part of the wire contract. Products, orders and users carry bare UUID4 strings (`app/main.py` lines 29, 42, 60). Shipments carry `SHP-` followed by a v4 UUID (`src/server.js` line 101), a shape asserted by `test/security.test.js` line 15 and by `test/e2e/shipment-flow.test.js` line 187. Inventory keys are caller-supplied SKU strings and user keys are caller-supplied e-mail strings, both case-sensitive, with no normalization or format validation on either.

#### 6.3.2.2 Authentication Methods

One of the two services authenticates its callers, using static pre-shared bearer tokens. The registry is the process environment variable `WAREHOUSE_API_KEYS`, holding comma-separated `callerId:token` pairs. `parseApiKeys` (`src/server.js` lines 12–28) splits each entry at the **first** colon so a token may itself contain one, drops blank entries and any entry missing an identifier or a token, and returns an empty registry for a non-string value. The registry is re-parsed **per request** (line 53), so an operator can rotate credentials by changing the environment without restarting the process — a property `test/security.test.js` exercises by emptying the variable mid-run (lines 295–311).

| Interface | Credential mechanism | Evidence |
| --- | --- | --- |
| `POST /shipments`, `GET /shipments/:id`, `POST /shipments/:id/dispatch` | `Authorization: Bearer <token>`, exactly one credential field per request | `src/server.js` lines 34–61; `README.md` lines 13–15 |
| `GET /health`, `GET /inventory`, `POST /inventory` | None — anonymous by design | `src/server.js` lines 77–90 |
| All customer-service routes (7) | None — no route reads a request header or a token | `app/main.py` lines 21–73; header grep returns only the minted token string at line 38 |
| `POST /login` | Credential **verified** against the in-memory user record; the response token is minted but never validated anywhere | `app/main.py` lines 33–38 |

The warehouse credential check is deliberately strict in three places. Exactly one `Authorization` field must be present, counted over `req.rawHeaders` (lines 39–42), because Node discards repeated fields and a joined value would otherwise be silently parsed down to its first credential. The header must match `/^Bearer +([^\s,]+)$/i` (line 32), which excludes whitespace and commas from the token, so `Bearer a, Bearer b` is refused rather than split. And every registry entry is compared with `crypto.timingSafeEqual` after a byte-length gate (lines 53–57): the whole registry is walked with the match merely remembered, so a refusal costs the same work as a success, and the length pre-check prevents the throw that would answer 500 and disclose the expected token length. Any failure answers `401 {"error":"unauthorized"}` (lines 42, 45, 58).

The fail-closed behaviour is intentional and is the operative deployment rule: with `WAREHOUSE_API_KEYS` unset, empty, or containing no well-formed pair, the registry is empty and the three shipment operations refuse every request with 401 while the inventory routes keep answering (probed: 401 on `POST /shipments`, 201 on `POST /inventory` with no registry configured). The customer service's `POST /login` is the opposite posture: it authenticates a password against the registered record (`app/main.py` lines 35–37) and returns `{"user_id", "token": "token-<user_id>"}`, but no route consumes that token — a request carrying a valid token, or a bogus one, is answered exactly as an anonymous request (probed: `POST /products` with a bogus bearer still returns 201).

No other authentication mechanism exists in the checkout: no OAuth 2.0, no OIDC, no JWT, no mTLS, no HMAC request signing, no API-key header, no basic authentication and no session cookie. Tokens live in plaintext in the process environment and are compared as raw bytes; nothing hashes, expires or scopes them.

#### 6.3.2.3 Authorization Framework

Authorization exists in exactly one form: per-record ownership scoped to the caller identifier resolved from the verified credential. When a shipment is created, its owner is stamped from `req.caller` — never from the request body or any other header (`src/server.js` line 102) — and stored in an `owner` field that `publicShipment` (lines 65–75) never emits. Both later operations compare that field against the caller before doing anything else.

| Decision point | Rule implemented | Evidence |
| --- | --- | --- |
| Read a shipment | `shipment.owner !== req.caller` → 404, in the same branch as a missing record | `src/server.js` lines 107–115 |
| Dispatch a shipment | Ownership is decided **before** the state guard, so a non-owner cannot learn the record's state from a 409 | `src/server.js` lines 117–123 |
| Write or read inventory | No authorization at all — any anonymous caller may create and list stock | `src/server.js` lines 79–90 |
| Read or place an order | No authorization at all; order records carry no owner field | `app/main.py` lines 50–73 |

The framework is deliberately non-disclosing. An identifier that does not exist and a shipment belonging to another caller produce byte-identical responses — `404 {"error":"shipment not found"}` — so the route cannot be used as an existence oracle (`README.md` line 17; asserted for both lifecycle states by `test/security.test.js` lines 121–155 and 239–261). There are no roles, scopes, groups or tenants: the caller identifier is a flat string from the registry, and no administrative or cross-caller read path exists, so one caller can never see another's shipment even with a valid credential. The unavoidable residual signal is the timing of the length gate, which discloses only how many registry tokens share the presented value's length (commented at `src/server.js` lines 50–52).

The customer service has no authorization whatsoever. An order record stores `id`, `product_id`, `quantity` and `total` (`app/main.py` lines 61–66) with no reference to the user who placed it, and `GET /orders/{order_id}` (lines 69–73) returns any order to any caller who knows its UUID. Registration stores the password verbatim (line 30), so credential verification is a direct string comparison.

#### 6.3.2.4 Rate Limiting Strategy

No rate limiting exists in either service. There is no limiter middleware, no counter, no token bucket, no sliding window, no per-caller quota and no concurrency ceiling; a case-insensitive scan of every tracked file for `rate limit`, `ratelimit`, `throttle` and `quota` returns no match, and neither service ever emits `429`, `Retry-After` or any `X-RateLimit-*` header (probed on both). The caller identity needed to key a quota is already available after authentication (`req.caller`, `src/server.js` line 59), and nothing uses it.

The exposure this creates is asymmetric across the two surfaces. `POST /login` (`app/main.py` lines 33–38) is an unauthenticated, unthrottled credential-verification oracle against a dictionary of plaintext passwords. `POST /users` is unthrottled and appends to an unbounded module-level dictionary (`main.py` line 6). The warehouse inventory routes are anonymous writes to shared stock, and `POST /shipments` performs one timing-safe comparison per equal-length registry entry per request (`src/server.js` lines 53–57), so authentication cost grows linearly with registry size.

Only two implicit bounds exist, both framework defaults rather than policy: `express.json()`'s 100 KB body limit, which answers `413` before any handler runs (`src/server.js` line 4; probed with a 120 KB body), and the single-threaded execution of each runtime — one Node event loop, one uvicorn worker, with no `--workers` or cluster configuration in either entry path. The customer service has no request-size bound at all: a 300 KB JSON body was accepted and answered 201.

Because no limiter exists in the code, any quota enforcement must be supplied by an operator-side proxy. Two constraints govern such a deployment: the limiter must key on the bearer credential (or on the client address, which the services never read), and it must not add or duplicate an `Authorization` field, because the warehouse middleware refuses a request carrying anything other than exactly one credential field. `src/server.js` never sets Express's `trust proxy`, so forwarded client-address headers are not interpreted by the application.

#### 6.3.2.5 Versioning Approach

There is no version negotiation of any kind. No path carries a version segment (`/v1` returns no match anywhere in the checkout), no service reads a version header or an `Accept` media type, no `Deprecation` or `Sunset` header is ever emitted, and no schema registry or compatibility policy is declared. The three version-like values in the repository carry no wire meaning: `"version": "1.0.0"` in `package.json` line 3 belongs to a package marked `"private": true` that is never published; `info.version` is `"0.1.0"`, the FastAPI default, in the generated OpenAPI document; and neither service version is exposed in a response header or body.

| Version boundary | What it fixes | Evidence |
| --- | --- | --- |
| Git submodule pin | The exact source of each service; the only boundary the system enforces | `git ls-tree HEAD services/`: `04259f8` (orders), `5b36be8` (warehouse) |
| Generated OpenAPI document | Request schemas only, regenerated from code on every boot | `GET /openapi.json` (OpenAPI 3.1.0, 6 paths) |
| Operator README prose | Warehouse credential, error and identifier contract | `README.md` lines 12–21 |

The consequence is that a breaking wire change is invisible to a consumer until it is experienced. The system already contains a worked example: shipment identifiers moved from sequential `SHP-<n>` to `SHP-<uuid>` and three routes acquired a credential requirement, and the only record of either change is prose inside the same unversioned README (`README.md` lines 12–21, which describes the identifier change as occurring "in place of the previous sequential `SHP-<n>` ids"). Clients must therefore pin a commit, re-read the README and the schema, and re-run their own contract tests at every pin advance; nothing in either API distinguishes a compatible change from a breaking one.

#### 6.3.2.6 Documentation Standards

The two services document themselves to entirely different standards.

The customer service generates an OpenAPI 3.1.0 document from its type annotations and serves it, unauthenticated, at `GET /openapi.json`, with Swagger UI at `GET /docs` and ReDoc at `GET /redoc` (all probed 200; defaults of `FastAPI(title="Customer Orders API")` at `app/main.py` line 5). The document declares six paths carrying seven operations, `info.title` "Customer Orders API", `info.version` "0.1.0", and request schemas `RegisterRequest`, `ProductRequest`, `OrderRequest` plus the framework's `ValidationError` and `HTTPValidationError`. Its omissions are as significant as its contents: no `servers` entry, no `securitySchemes` entry (truthful — no route authenticates), no response schemas, because no handler declares a `response_model`, no per-operation description, tag or example, and no declaration of the 400, 401, 404 and 409 outcomes the handlers actually return. A consumer generated from this document will type the request bodies correctly and know nothing about the failures or the response shapes.

The documentation interface is also the only browser-side third-party dependency in the system: the `/docs` page loads `swagger-ui-bundle.js` and `swagger-ui.css` from `cdn.jsdelivr.net`, the `/redoc` page loads `redoc.standalone.js` from the same CDN and fonts from `fonts.googleapis.com`, and both reference a favicon at `fastapi.tiangolo.com`. On a host without egress to those origins, the schema at `/openapi.json` remains available but neither rendered document is.

The warehouse service publishes no machine-readable description: `GET /openapi.json`, `GET /docs` and `GET /redoc` all return 404. Its contract exists in two other places — the prose of `README.md` lines 12–21, which specifies the credential format, the single-field rule, the guarded and open routes, the 401 and 404 envelopes, the fail-closed behaviour and the identifier format, and the executable specification in `test/security.test.js` (ten cases, T1–T10) plus the end-to-end journey in `test/e2e/shipment-flow.test.js`.

| Aspect | Customer Orders API | Warehouse Catalogue API | Consumer impact |
| --- | --- | --- | --- |
| Error envelope | `{"detail": ...}`; 422 uses a validation array | `{"error": "message"}` for every handler failure | A client integrating with both must branch on envelope shape |
| Unknown route | JSON `{"detail":"Not Found"}` | Express HTML page (`text/html`, CSP `default-src 'none'`) | Only the status code is portable |
| Wrong method on known path | 405 with `Allow` | 404 HTML | Retry logic cannot infer support from the code |
| Validation detail | Field-level `loc`/`msg`/`type` per error | Single free-text message, one error at a time | Warehouse clients cannot render field-level errors |


### 6.3.3 Message Processing

Message processing in this system is entirely synchronous and entirely in-process. There is no broker, no queue, no stream, no scheduled job and no batch endpoint; the only message any component receives is an HTTP request, and the only message it sends is the matching HTTP response.

#### 6.3.3.1 Processing Model

Each request traverses a fixed, single-pass pipeline and completes inside the exchange that carried it. Nothing is deferred, queued or retried, and no work continues after the response is written.

| Stage | Customer Orders API | Warehouse Catalogue API |
| --- | --- | --- |
| Transport decode | uvicorn parses HTTP/1.1 and dispatches ASGI | Node `http.Server` parses HTTP/1.1 and dispatches to Express |
| Body handling | Pydantic coerces the JSON body into one of three models | `express.json()` parses `application/json`, rejecting bodies over 100 KB with 413 |
| Credential gate | None on any route | `authenticate` on the three shipment routes only (lines 34–61) |
| Handler | One of seven functions mutates or reads a module-level dict | One of six handlers mutates or reads a module-level `Map` |
| Serialization | Returned Python object encoded as JSON | `res.json(...)`, or `publicShipment(...)` for shipment bodies |
| State change | In-place mutation of `products[key]["stock"]` (line 59) | In-place mutation of `item.quantity` (line 100) and of the shipment record (lines 125–126) |

The processing model is single-threaded per process in both runtimes: one Node event loop, one uvicorn worker, with no worker, cluster or thread-pool configuration in either entry path. No timer, background task, scheduler or signal handler exists in either service, so nothing runs between requests. The only state a request can read is what an earlier request in the same process wrote, which is why the integration contract is implicitly per-process: two replicas of either service would answer differently about the same record.

#### 6.3.3.2 Event Processing Patterns

No event processing exists. Neither service constructs an event, publishes one, subscribes to one, or exposes a webhook, callback URL, event stream or notification endpoint; a scan of every tracked file for `webhook`, `callback`, `publish`, `subscribe` and `event emitter` returns no match, and the only `express.json` middleware is the sole `app.use` call in the Node service (`src/server.js` line 4).

The state transitions that a queue-based design would publish happen silently. A shipment moves from `created` to `dispatched` (`src/server.js` lines 124–126), inventory is decremented (line 100), an order is recorded with a computed total (`app/main.py` lines 59–66), and a user is registered (lines 29–31) — with no event, no outbox row, no audit record, no timestamp and no notification. Because no transition is observable except by re-reading the record, an integrating client must poll `GET /inventory`, `GET /shipments/:id` or `GET /orders/{order_id}`, and there is no `GET /shipments` collection route at all (`src/server.js` lines 77–128), so a caller cannot even discover which shipments exist without holding their identifiers.

#### 6.3.3.3 Message Queue Architecture

No message queue architecture exists at any layer. The absence is uniform across every element a queue design would require.

| Queue element | State | Evidence |
| --- | --- | --- |
| Broker or transport | Absent — no Kafka, RabbitMQ, AMQP, NATS, MQTT, SQS/SNS or Pub/Sub client in either manifest or source tree | `requirements.txt` lines 1–4; `package.json` line 6; text scan of all files under `services/` |
| Producer | Absent — no route enqueues work; every handler completes before responding | `app/main.py` lines 21–73; `src/server.js` lines 77–128 |
| Consumer, worker, consumer group | Absent — no process, loop or handler consumes anything but an HTTP request | No worker file, timer or `process.on` handler anywhere |
| Delivery semantics | Not applicable — no acknowledgement, visibility timeout, redelivery, ordering or dead-letter store exists | Same absence; no retry or DLQ code or configuration |

The architectural consequence is that every write is at-most-once from the caller's perspective: if the connection fails after the handler mutates state but before the response is read, the caller cannot know whether the write happened, and the repository offers no way to find out and no idempotency key to make a second attempt safe.

#### 6.3.3.4 Stream Processing Design

No stream processing exists. Neither service opens a streaming response, emits server-sent events, upgrades to WebSocket, or consumes a changelog; every response is a single buffered JSON document whose length is known before it is sent (`Content-Length` present on both, probed). The only long-lived connection either service supports is HTTP keep-alive — Express answers with `Connection: keep-alive` and `Keep-Alive: timeout=5` (probed) — which is connection reuse for successive request/response exchanges, not a data stream.

The closest structure to a stream is the unpaged listing at `GET /inventory` (`src/server.js` line 90), which materializes the whole collection into one array per request. With no cursor, no chunking and no `limit`, its payload grows without bound as inventory grows, and an integrating consumer cannot resume an interrupted read.

#### 6.3.3.5 Batch Processing Flows

No batch processing flow exists: no bulk endpoint, no file import or export, no bulk upsert, no cron or scheduler entry, and no CLI batch command in either service. A scan of every tracked file for `batch`, `cron` and `scheduler` returns no match, and both `package.json` scripts and the documented Python commands are limited to starting the service and running tests (`package.json` line 5; customer `README.md` lines 5–10).

The only bulk-shaped operations are the two listing reads, which return complete collections — `GET /products` builds a list comprehension over the dictionary (`app/main.py` line 48) and `GET /inventory` spreads the map values (`src/server.js` line 90). A consumer that needs to write many records must issue one request per record, and because there are no transactions, a partially completed sequence leaves the store in a mixed state with no compensating operation available to the caller.

#### 6.3.3.6 Error Handling Strategy

Error handling is per-handler and framework-default everywhere. No error-handling middleware is registered in the Express application and no exception handler is registered in the FastAPI application, so handler-raised errors are converted by the framework while parse, routing and size failures are answered before any handler runs.

| Condition | Customer Orders API | Warehouse Catalogue API |
| --- | --- | --- |
| Field type or presence violation | 422 with `{"detail":[{type, loc, msg, input}]}` | 400 `{"error":"invalid inventory payload"}` or `{"error":"quantity must be positive"}` |
| Malformed JSON body | 422 `{"detail":[{"type":"json_invalid", ...}]}` | 400 `text/html` framework error page (CSP `default-src 'none'`, `X-Content-Type-Options: nosniff`) |
| Body over the size limit | No limit configured (300 KB accepted) | 413, before the handler runs |
| Unknown path | 404 `{"detail":"Not Found"}` | 404 `text/html` |
| Missing or invalid credential | Not applicable — no route authenticates | 401 `{"error":"unauthorized"}` |
| Referenced record absent | 404 `{"detail":"product not found"}` / `order not found` | 404 `{"error":"sku not found"}` / `shipment not found` |
| Business conflict | 409 `email already registered` / `insufficient stock` | 409 `duplicate sku` / `insufficient inventory` / `shipment cannot be dispatched` |

Three integration properties follow. Error envelopes differ by service, so a client cannot parse both with one decoder. Warehouse framework-level failures are HTML, not JSON, so a consumer that assumes JSON will fail to parse a 400 or 413 — the status code is the only portable signal. And because both services answer a wrong method differently (405 with `Allow` versus 404), a client cannot infer route support from an error alone.

No retry, backoff, circuit breaker or dead-letter mechanism exists on either side, so recovery from a failed exchange is the client's responsibility with no server assistance. Whether a retry is safe depends on the route and on the guard each handler holds:

| Operation | Effect of a duplicate delivery | Retry-safe | Evidence |
| --- | --- | --- | --- |
| `POST /users`, `POST /inventory` | Second attempt answers 409 on the natural key; one record stored | Yes | `app/main.py` lines 27–28; `src/server.js` line 84 |
| `POST /products`, `POST /orders`, `POST /shipments` | Second attempt creates a second record and decrements stock a second time | No | `app/main.py` lines 40–67; `src/server.js` lines 92–105 |
| `POST /shipments/:id/dispatch` | State transition applies once; second attempt answers 409 | Effect safe, response not repeatable | `src/server.js` line 124 |
| `GET` routes | Idempotent by construction | Yes | `app/main.py` lines 21–23, 46–48, 69–73; `src/server.js` lines 77, 90, 107–115 |


### 6.3.4 External Systems

Every party outside the two processes is either an inbound caller or an install-time supplier. No external system is called at runtime, and no external system pushes data in.

#### 6.3.4.1 Third-Party Integration Patterns

| External party | Integration pattern | Direction | Evidence |
| --- | --- | --- | --- |
| Generic HTTP client of either service | Synchronous request/response, caller-initiated, JSON | Inbound | `app/main.py` lines 21–73; `src/server.js` lines 77–128 |
| Browser viewing the API documentation | Pull of generated HTML and schema; UI assets loaded from public CDNs | Inbound, browser-side egress | `GET /openapi.json`, `/docs`, `/redoc` (probed 200); asset URLs read from the served HTML |
| PyPI | Install-time dependency resolution over HTTPS; four exact pins | Outbound at build time | `requirements.txt` lines 1–4 |
| npm registry | Install-time dependency resolution; one exact pin; no lockfile, so the resolved tree is not byte-reproducible | Outbound at build time | `package.json` line 6 |
| GitHub child repositories | Read-only clone at the pinned commits over HTTPS | Outbound at checkout time | `.gitmodules` lines 3 and 6; `git ls-tree HEAD services/` |
| Operator shell | Manual process start, test run and inspection | Out of band | `package.json` line 5; customer `README.md` lines 5–10 |

The one third-party presence at browser runtime is the documentation UI described in §6.3.2.6: `cdn.jsdelivr.net` serves the Swagger UI and ReDoc bundles, `fonts.googleapis.com` serves the ReDoc fonts, and `fastapi.tiangolo.com` serves a favicon. None of these is referenced by application code, and neither service calls out to them.

No SaaS, identity provider, payment gateway, messaging provider, object store, cache, database or email relay appears in either manifest or any source file. There is likewise no service-registry, discovery or configuration service: the only environment variables read anywhere are `PORT` (`src/index.js` line 2) and `WAREHOUSE_API_KEYS` (`src/server.js` line 53).

#### 6.3.4.2 Legacy System Interfaces

No legacy system interface exists. There is no SOAP or XML endpoint, no fixed-width or CSV file exchange, no FTP or SFTP drop, no LDAP or SMTP binding, no mainframe bridge, no message-format adapter and no database link; a scan of every tracked file for `soap`, `xml`, `ldap`, `ftp`, `smtp` and `grpc` returns no match, and neither service performs file I/O of any kind.

The nearest thing to a legacy concern is a retired identifier scheme rather than an interface kept alive: the warehouse service previously issued sequential `SHP-<n>` identifiers and now issues `SHP-<uuid>`, and the change is recorded only as prose in `README.md` line 21 ("in place of the previous sequential `SHP-<n>` ids"). No compatibility shim, alias, redirect or dual-format acceptance exists — a caller that stored or parsed the old format has no migration path inside either service.

#### 6.3.4.3 API Gateway Configuration

No gateway, reverse proxy, ingress or service mesh is configured anywhere in the repository: there is no `nginx`, Envoy, Kong, Apigee or cloud-ingress definition, no virtual host, no upstream block, no route rewrite rule and no trusted-proxy setting (Express's `trust proxy` is never set in `src/server.js`). Each service is a directly addressed listener: the customer service on the loopback address named in its README (`README.md` line 7), the warehouse service on every interface at `PORT` or `3000` (`src/index.js` line 2).

Any gateway therefore has to be supplied entirely by the operator, and four properties of these services constrain how it may be inserted.

| Gateway responsibility | Constraint imposed by the services | Evidence |
| --- | --- | --- |
| TLS termination | Must be supplied outside the code; neither listener is configured for TLS and both speak cleartext HTTP/1.1 | Probed `http_version=1.1`; `src/index.js` line 3; `README.md` line 7 |
| Credential forwarding | Must forward `Authorization` byte-for-byte and must not add a second credential field, because the middleware refuses anything but exactly one | `src/server.js` lines 39–45 |
| Path handling | Must preserve the path segment exactly; encoded forms (`%2D`) and a trailing slash match the route, an extra segment does not | `test/security.test.js` lines 263–293 |
| Caller-address interpretation | Cannot be used for quotas or audit today: no forwarded-address header is read and no `trust proxy` is configured | `src/server.js` whole file; no `trust proxy` call |

One deployment defect compounds this. The package's documented start command is `node src/server.js` (`package.json` line 5), but that module only exports the Express app (`src/server.js` line 130) and never calls `listen`, so `npm start` prints the npm banner, binds no port and exits 0 — verified by running it. The working entry point is `src/index.js` line 3, and the end-to-end test spawns exactly that file (`test/e2e/shipment-flow.test.js` lines 41–45). A gateway or probe pointed at the documented command would find no listener at all.

#### 6.3.4.4 External Service Contracts

Only one interface has a written caller contract, and it is the warehouse shipment surface as specified in `README.md` lines 12–21. The customer service's contract is what its generated schema says plus the run instructions in its README; neither document is versioned, signed or accompanied by a service-level agreement.

| Contract term | Specification | Enforced by |
| --- | --- | --- |
| Credential registry | `WAREHOUSE_API_KEYS` holds comma-separated `callerId:token` pairs, supplied by the operator at process start | `parseApiKeys`, `src/server.js` lines 12–28 |
| Credential presentation | `Authorization: Bearer <token>`; exactly one well-formed credential; token contains no whitespace or comma | `BEARER_PATTERN` and the raw-header count, lines 32–45 |
| Protected operations | `POST /shipments`, `GET /shipments/:id`, `POST /shipments/:id/dispatch`; health and inventory stay open | `authenticate` applied at lines 92, 107, 117 |
| Refusal contract | Missing, malformed or unknown credential → `401 {"error":"unauthorized"}` | lines 42, 45, 58 |
| Non-disclosure contract | Unknown identifier and foreign shipment both → `404 {"error":"shipment not found"}` | lines 111–113, 121–123 |
| Response projection | `id`, `sku`, `quantity`, `destination`, `status`, plus `carrier` after dispatch; `owner` never emitted | `publicShipment`, lines 65–75 |
| Fail-closed rule | Unset, empty or malformed registry → every shipment operation refused with 401 | lines 13–14, 53–58; `README.md` line 19 |
| Identifier format | `SHP-` followed by a v4 UUID | line 101; `test/security.test.js` line 15 |

| Contract dimension | Warehouse Catalogue API | Customer Orders API |
| --- | --- | --- |
| Machine-readable description | None (no `/openapi.json`) | OpenAPI 3.1.0 at `/openapi.json` |
| Authentication terms | Documented in README lines 12–19 and enforced | Undocumented and unenforced; `/login` token is never consumed |
| Response schemas | Not published; shape fixed by the README and by `publicShipment` | Not published; no `response_model` on any handler |
| Availability, latency, timeout, retry terms | None declared | None declared |

What no contract in the repository states is equally relevant to an integrator: there is no service-level objective for latency or availability, no timeout budget, no maximum request rate, no pagination or result-size guarantee, no idempotency guarantee, no deprecation window and no support channel. The only bounded waits anywhere in the checkout belong to the test harness — a 10 s readiness deadline, 2 s per readiness attempt, 5 s per request and a 60 s test ceiling in `test/e2e/shipment-flow.test.js` lines 12–21 — and those describe the tests' own client behaviour, not the services' obligations.


### 6.3.5 Integration Diagrams

Four views follow: the runtime integration edges that exist, the internal API architecture of each service, the message flow of a single request including every refusal branch, and sequence diagrams for the three key exchanges.

#### 6.3.5.1 Integration Flow Diagram

Figure 6.3-1 shows every edge that exists at runtime. The absent fabric is drawn as unconnected nodes because it has no edges: no request, event or job ever crosses between the two services, and no gateway or broker sits in front of either of them.

```mermaid
flowchart LR
  subgraph Callers["External integrators (outside the checkout)"]
    Client["Generic HTTP client"]
    Browser["Browser reading /docs or /redoc"]
    Operator["Operator shell"]
  end
  subgraph Orders["Customer Orders API process"]
    OApp["FastAPI app: 7 operations"]
    ODicts[("users / products / orders dicts")]
  end
  subgraph Warehouse["Warehouse Catalogue API process"]
    WApp["Express app: 6 operations"]
    WMaps[("inventory / shipments Maps")]
    WRegistry["caller registry from WAREHOUSE_API_KEYS"]
  end
  subgraph AbsentFabric["Not present in this repository"]
    NoBroker["No broker, queue or topic"]
    NoGateway["No API gateway or proxy"]
    NoPeerCall["No service-to-service call"]
  end
  Client -->|"HTTP/1.1 JSON"| OApp
  Client -->|"HTTP/1.1 JSON and Bearer token"| WApp
  Browser -->|"GET /openapi.json, /docs, /redoc"| OApp
  Browser -.->|"UI assets"| CDN["Public CDNs: jsdelivr, Google Fonts"]
  Operator -->|"uvicorn app.main:app"| OApp
  Operator -->|"node src/index.js"| WApp
  OApp --> ODicts
  WApp --> WMaps
  WApp --> WRegistry
```

#### 6.3.5.2 API Architecture Diagram

Figure 6.3-2 contrasts the two request pipelines. The customer pipeline has no credential stage at all; the warehouse pipeline interposes `authenticate` on exactly the three shipment routes, and both pipelines terminate in a process-local collection.

```mermaid
flowchart TB
  subgraph Edge["Supplied by the operator, not by this repository"]
    GW["TLS termination, quota and routing"]
  end
  subgraph Cust["Customer Orders API process"]
    Uvicorn["uvicorn HTTP/1.1 server"]
    Router1["FastAPI router"]
    Models["Pydantic request models"]
    Handlers1["7 handlers"]
    Dicts[("users / products / orders")]
  end
  subgraph Whs["Warehouse Catalogue API process"]
    NodeHttp["Node http.Server"]
    JsonParser["express.json with 100 KB limit"]
    Router2["Express router"]
    Authenticate["authenticate middleware"]
    Registry["parseApiKeys from WAREHOUSE_API_KEYS"]
    Handlers2["6 handlers"]
    Maps[("inventory / shipments")]
  end
  GW --> Uvicorn
  Uvicorn --> Router1
  Router1 --> Models
  Models --> Handlers1
  Handlers1 --> Dicts
  GW --> NodeHttp
  NodeHttp --> JsonParser
  JsonParser --> Router2
  Router2 -->|"3 shipment routes"| Authenticate
  Authenticate --> Registry
  Authenticate --> Handlers2
  Router2 -->|"health and inventory routes"| Handlers2
  Handlers2 --> Maps
```

#### 6.3.5.3 Message Flow Diagram

Figure 6.3-3 traces one warehouse request from bytes to response, with every refusal branch that the code implements. The customer service follows the same shape without the credential and ownership decisions.

```mermaid
flowchart TD
  A["Request: method, path, headers, JSON body"] --> B["express.json parses body or answers 413"]
  B --> C{"Route matched?"}
  C -->|"no"| D["Express default 404, HTML body"]
  C -->|"yes"| E{"Route guarded?"}
  E -->|"health, inventory"| F["Handler runs"]
  E -->|"shipment routes"| G{"Exactly one Authorization field?"}
  G -->|"no"| H["401 unauthorized"]
  G -->|"yes"| I{"Bearer pattern matches?"}
  I -->|"no"| H
  I -->|"yes"| J{"timingSafeEqual match in registry?"}
  J -->|"no"| H
  J -->|"yes"| K["req.caller set from registry entry"]
  K --> L{"Record absent or owned by another caller?"}
  L -->|"yes"| M["404 shipment not found"]
  L -->|"no"| N{"Business guard fails?"}
  N -->|"yes"| O["400, 404 or 409 with error envelope"]
  N -->|"no"| P["State mutated in the process-local Map"]
  F --> Q["JSON response 200 or 201"]
  P --> Q
```

#### 6.3.5.4 Sequence Diagrams for Key Flows

Figure 6.3-4 is the customer purchase journey: registration, login, catalogue authoring, order placement and read-back, with no credential presented at any step.

```mermaid
sequenceDiagram
  autonumber
  participant C as External client
  participant O as Customer Orders API
  participant S as dict stores
  C->>O: POST /users with email and password
  O->>S: store user keyed by email
  O-->>C: 201 id and email
  C->>O: POST /login with email and password
  O->>S: read user, compare password string
  O-->>C: 200 user_id and token
  C->>O: POST /products with name, price, stock
  O->>S: store product under a new UUID
  O-->>C: 201 product with generated id
  C->>O: POST /orders with product_id and quantity
  O->>S: read product, check stock, decrement in place
  O-->>C: 201 order with computed total
  C->>O: GET /orders/{order_id}
  O->>S: read order
  O-->>C: 200 order
  Note over C,O: The login token is never presented or verified
```

Figure 6.3-5 is the warehouse journey with two callers: caller A creates and dispatches, caller B is refused with the same body an unknown identifier produces.

```mermaid
sequenceDiagram
  autonumber
  participant A as Caller A with token-a
  participant B as Caller B with token-b
  participant W as Warehouse Catalogue API
  participant R as Caller registry
  participant M as inventory and shipments Maps
  A->>W: POST /inventory, anonymous
  W->>M: store SKU with quantity
  W-->>A: 201 item
  A->>W: POST /shipments with Bearer token-a
  W->>R: parse WAREHOUSE_API_KEYS per request
  R-->>W: caller A
  W->>M: decrement stock, store shipment with owner caller A
  W-->>A: 201 shipment without owner
  B->>W: GET /shipments/{id} with Bearer token-b
  W-->>B: 404 shipment not found
  A->>W: POST /shipments/{id}/dispatch with Bearer token-a
  W->>M: status dispatched, carrier standard
  W-->>A: 200 shipment with carrier
  B->>W: POST /shipments/{id}/dispatch with Bearer token-b
  W-->>B: 404 shipment not found before the state guard
```

Figure 6.3-6 is the documentation flow, which is the only exchange with a third-party dependency: the schema comes from the service, the renderer comes from public CDNs.

```mermaid
sequenceDiagram
  autonumber
  participant Br as Browser
  participant O as Customer Orders API
  participant CDN as Public CDNs
  Br->>O: GET /docs
  O-->>Br: Swagger UI HTML page
  Br->>CDN: fetch swagger-ui-bundle.js and swagger-ui.css
  CDN-->>Br: UI assets
  Br->>O: GET /openapi.json
  O-->>Br: OpenAPI 3.1.0 document
  Note over Br,CDN: Without egress to the CDNs the page renders empty
```


### 6.3.6 References

**Repository files and folders.**

- `services/customer-orders-api/app/main.py` — the entire customer HTTP surface: seven routes, three Pydantic request models, the three module-level dicts, and the `token-<user_id>` value minted at line 38 and never verified.
- `services/customer-orders-api/requirements.txt` — the four exact pins that fix FastAPI 0.115.6, uvicorn 0.34.0, pytest 8.3.4 and httpx 0.28.1, and the evidence that `httpx` is a test transport rather than a runtime client.
- `services/customer-orders-api/README.md` — the documented `127.0.0.1:8000` invocation (line 7) and the declared analysis gaps (lines 12–13).
- `services/customer-orders-api/tests/test_routes.py` — the `TestClient` harness that establishes httpx's role as a test-only HTTP client.
- `services/warehouse-catalogue-api/src/server.js` — `express.json()`, the two Maps, `parseApiKeys` (lines 12–28), `BEARER_PATTERN` (line 32), `authenticate` (lines 34–61), `publicShipment` (lines 65–75) and all six handlers (lines 77–128).
- `services/warehouse-catalogue-api/src/index.js` — the real entry point: `PORT` default `3000` and the only `listen` call in the checkout.
- `services/warehouse-catalogue-api/package.json` — `express` 4.21.2, the `start` script that binds no listener, and the `test` script.
- `services/warehouse-catalogue-api/README.md` — the external caller contract: registry format, single-credential rule, guarded and open routes, 401 and 404 envelopes, fail-closed rule and `SHP-<uuid>` identifiers (lines 12–21).
- `services/warehouse-catalogue-api/test/security.test.js` — the executable specification: ten cases covering credential refusals, non-disclosure, response projection, identifier shape, path-shape handling and the emptied-registry case.
- `services/warehouse-catalogue-api/test/e2e/shipment-flow.test.js` — the process-level journey, the harness timeouts (lines 12–21), and the spawn of `src/index.js` with `PORT` and `WAREHOUSE_API_KEYS`.
- `services/warehouse-catalogue-api/test/routes.test.js` — the in-process health probe that shows `app` is importable without a listener.
- `services/` — the folder that holds both deployables and no shared code, configuration or orchestration.
- `services/customer-orders-api/`, `services/warehouse-catalogue-api/` — the two single-service deployable units and their complete file inventories.
- `.gitmodules` — the two submodule paths and their HTTPS remotes; the only integration metadata the parent owns.
- `README.md` — the statement that the parent is intentionally metadata-only with no application source or tests of its own.
- `blitzy/documentation/Technical Specifications.md` — the previously drafted specification; §5.1.4 and §5.3.2 were read for terminology alignment, and its warehouse statements were found stale against the pinned code (it records sequential `SHP-<n>` identifiers and an older warehouse pin).

**Runtime observations used as evidence.**

- Both services started locally and exercised with `curl`: HTTP version, response headers, `ETag`/`304` behaviour, 100 KB body limit (413) and 300 KB acceptance, malformed-JSON, wrong-method, unknown-route, repeated-`Authorization` and empty-registry responses, and the OpenAPI document contents.
- `git ls-tree HEAD services/` and `git submodule status` — the pinned commits `04259f8` (customer) and `5b36be8` (warehouse).
- `npm start` in the warehouse service — the documented command binds nothing and exits 0.

**Web sources.**

- [web] `cdn.jsdelivr.net` — observed in the HTML served at `/docs` and `/redoc` as the origin of `swagger-ui-dist@5` and `redoc@next` bundles, establishing the documentation interface's third-party dependency.
- [web] `fonts.googleapis.com` — observed in the served ReDoc HTML as the origin of the Montserrat/Roboto stylesheet.
- [web] `fastapi.tiangolo.com` — observed in both served documentation pages as the favicon origin.


## 6.4 Security Architecture

### 6.4.1 Applicability Determination

**Determination.** A detailed Security Architecture applies to this system and is specified in full below; the "not applicable, standard practices suffice" determination is not available. Two inspected facts decide it. The warehouse service authenticates callers with an operator-supplied bearer registry and scopes every shipment to the caller that created it (`services/warehouse-catalogue-api/src/server.js` lines 34–61, 102, 111, 121), and the order service accepts and retains an e-mail address and a password in clear (`services/customer-orders-api/app/main.py` lines 25–31). A system that holds credential material and grants per-caller entitlements has a security architecture whether or not one was designed; this section documents the one that exists, control by control, and names every absent control with the evidence of its absence.

| Security surface | Authentication | Authorization | Sensitive data held |
| --- | --- | --- | --- |
| Order service — 7 operations (`app/main.py` lines 21–73) | None: no route reads a header, token or session | None: the `token-<user_id>` minted at line 38 is consumed by nothing | E-mail address (dictionary key) and password, stored verbatim (line 30) |
| Warehouse shipment operations — 3 (`server.js` lines 92, 107, 117) | Bearer token in exactly one `Authorization` field, verified against `WAREHOUSE_API_KEYS` | Per-caller ownership: `shipment.owner` must equal `req.caller` | Shipment `destination` as free text; the owning caller id, stored but never emitted |
| Warehouse health and inventory — 3 (`server.js` lines 77, 79, 90) | None | None | SKU, item name, stock quantity and reorder level |

**What is enforced, and where.** Three of the thirteen operations carry a credential decision; the other ten are anonymous to any peer that can reach the socket. The enforced set is uniform — one Express route-level middleware (`authenticate`) mounted on the three shipment routes — and it is the only admission control in the checkout. Every other guard in either service inspects the payload rather than the caller: the fourteen guard clauses catalogued as DP-01 to DP-14 in §5.4.3 bound what a request may contain, never who may send it. The nine security items registered in §5.3.5 and §5.4.4 (SI-001 to SI-009) are exactly the properties of that one middleware and the projection that follows it.

| Trust boundary | Control at the crossing | Evidence |
| --- | --- | --- |
| Caller to the order listener | None: no credential, header or session is consulted on any route | `app/main.py` lines 21–73 |
| Caller to the warehouse shipment routes | Bearer credential, then ownership of the addressed record | `src/server.js` lines 34–61, 111–123 |
| Caller to the warehouse health and inventory routes | None, by design | `src/server.js` lines 77–90 |
| Process to its in-process store | None: handlers address the collections directly in the same trust domain | `app/main.py` line 6; `src/server.js` lines 6–7 |
| Process to the operator environment | The credential registry is read per request and never logged | `src/server.js` line 53; `src/index.js` line 3 |
| Repository to the package supply chain | Exact pins for direct dependencies only; no lockfile, hash list or scanning gate | `requirements.txt` lines 1–4; `package.json` line 6 |
| Parent repository to child source | Gitlink pin at an exact commit, cloned over HTTPS | `.gitmodules` lines 1–6; pins `04259f8`, `5b36be8` |

**Evidence basis.** Every statement below rests on the complete checkout — 3 files at the root, 5 in the order service and 7 in the warehouse service — plus execution at the pinned commits: the warehouse suite (`node --test`) runs 12 cases and all pass, 10 of them in `test/security.test.js` (T1–T10) specifying the credential and ownership contract, and the remaining statements about "absent" were confirmed by header, status and body probes described in §6.3.2 and §6.3.4. No container, proxy, ingress, CI pipeline, certificate, key file or `.env` file exists anywhere in the tree, so no control can be inherited from an artefact this repository does not contain.

**A documentation conflict worth stating plainly.** The tracked specification in `blitzy/documentation/Technical Specifications.md` (identical to the untracked working copy `tech_spec.md`) describes the warehouse service at an earlier pin: its §6.4 reports no authentication, sequential `SHP-<n>` identifiers and a shipment record without an actor. That was true of submodule commit `f9f72d1`; the checked-out commit is `5b36be8`, adopted by parent commit `2f834d2` ("Update the warehouse catalogue service shipment authorization contract"), which introduced the bearer credential, the constant-time comparison, the fail-closed registry, per-caller ownership and `SHP-<uuid>` identifiers. This section documents the code at the pin the parent currently names, and the service's own `README.md` lines 12–21 agrees with that code. Anything read from the older §6.4 about warehouse authorization is superseded.

**Scope of this section.** The wire-level credential exchange and the per-route access rules are specified in §6.3.2.2 and §6.3.2.3; the cross-cutting inventory of the same facts is in §5.4.4; the security decisions and the alternatives rejected are in §5.3.5 and ADR-05 to ADR-11. This section owns the control design itself: identity, second factors, sessions, token handling, password policy, the authorization model and its enforcement points, audit logging, cryptographic protection and key custody, security zoning, and the control matrix that dispositions each control as Present, Partial or Absent.


### 6.4.2 Authentication Framework

The checkout contains two authentication mechanisms that share nothing: an operative machine-to-machine credential on the warehouse shipment routes, and a password check on the order service whose issued token no route consumes. The sub-sections below specify each element of both — identity, second factors, sessions, token handling and password rules — and record the elements that are absent with the evidence of their absence.

#### 6.4.2.1 Identity Management

A warehouse caller identity is a bare string — the `callerId` half of an operator-supplied `callerId:token` pair — with no record behind it. There is no user object, attribute store, directory, identity provider or federation protocol anywhere in the checkout: no OAuth, OIDC, SAML or LDAP client appears in either manifest, and `callerId` is used for exactly two things, comparison during authentication and the value stamped into a shipment's `owner` field (`src/server.js` lines 53–59, 102). An order-service identity is a `uuid4` plus the submitted password, stored in the module-level `users` dictionary under the submitted e-mail address used verbatim (`app/main.py` lines 27–31); `pydantic.EmailStr` is imported at line 2 but never applied to `RegisterRequest.email` (line 9), which is declared as plain `str`, so no format is checked and `Ann@Example.com` and `ann@example.com` are two distinct identities.

| Lifecycle stage | Order service (e-mail identity) | Warehouse service (caller identity) | Evidence |
| --- | --- | --- | --- |
| Provisioning | `POST /users` mints a `uuid4` and stores `{id, password}` | An operator writes a `callerId:token` pair into `WAREHOUSE_API_KEYS` before start | `app/main.py` lines 25–31; `README.md` line 13 |
| Uniqueness | Exact string match on the e-mail key; a collision answers 409 | A repeated caller id keeps only its last token (probed: `a:t1,a:t2` refuses `Bearer t1`, admits `Bearer t2`) | `app/main.py` lines 27–28; `src/server.js` lines 15–26 |
| Ownership proof | None — no confirmation mail, token or callback exists | None — a caller exists because an operator typed it | Neither manifest declares a mail or directory client |
| Attribute or credential change | None — no `PUT`, `PATCH` or reset route among the 13 operations | None — editing the pair requires a new process environment | `app/main.py` lines 21–73; `src/index.js` lines 2–3 |
| Deprovisioning | None — no delete route; an identity ends when the process exits | Remove the pair and restart; no revocation inside a process lifetime | `app/main.py` line 6; `src/index.js` line 2 |

The caller id is the system's only durable attribution key and it is deliberately withheld from responses: it is written into `owner` at creation (`src/server.js` line 102) and `publicShipment` (lines 65–75) never emits it, which is what T4 and T10 assert. The order-service user id is the opposite — disclosed to the registrant at creation and again at login (`app/main.py` lines 31, 38) — and it is the value the login token is built from.

#### 6.4.2.2 Multi-Factor Authentication

Multi-factor authentication is absent in both services. Each accepts exactly one proof: a static shared secret on the warehouse shipment routes, a password on `POST /login`. No OTP, TOTP, push, WebAuthn, hardware-key, device-binding or out-of-band challenge mechanism exists, and no dependency capable of one is declared — four pinned packages in `requirements.txt` and `express` alone in `package.json`.

| Factor class | Supported | Evidence |
| --- | --- | --- |
| Something known (password, static token) | Yes, and it is the only class | `src/server.js` lines 53–58; `app/main.py` line 36 |
| Something held (OTP device, hardware key) | No | No route field, dependency or configuration for it |
| Something inherent (biometric, device attestation) | No | Same |
| Possession of the order-service login token | No — the token is never presented or verified | `grep -rIn token` over the order service returns the issuance line at `main.py` line 38 only |

A stolen registry token grants the full entitlement of that caller with no second proof and no way to detect the substitution, because refusals and successes are not logged (§6.4.3.5). The order service's login token is not a second factor and not even an authenticator: it is derived from the first factor's success and adds no independent evidence.

#### 6.4.2.3 Session Management

There are no sessions in either service. No handler sets or reads a cookie, no session identifier is minted, no server-side session store exists, and no idle or absolute timeout is enforced; the only middleware either service mounts is `express.json()` (`src/server.js` line 4). Every request is therefore authenticated from scratch — or not at all — and no request can be attributed to an earlier one.

| Session element | State | Evidence |
| --- | --- | --- |
| Session creation on authentication | Absent — login answers `{user_id, token}` with no `Set-Cookie`; the warehouse answers no session artefact at all | `app/main.py` line 38; `src/server.js` lines 53–60 |
| Session store (memory, cache, table) | Absent — the only stores are the five entity collections | `app/main.py` line 6; `src/server.js` lines 6–7 |
| Idle or absolute timeout | Absent — no timer, TTL or expiry field in any file | Full-tree reading of both services |
| Logout and server-side invalidation | Absent — no logout route exists among the 13 operations | `app/main.py` lines 21–73; `src/server.js` lines 77–128 |
| Cookie attributes (`HttpOnly`, `Secure`, `SameSite`) | Not applicable — no cookie is ever written | No `Set-Cookie` header in either source tree |
| CSRF defence | Not applicable and absent — no token, no `Origin` or `Referer` check | No handler reads any header outside the warehouse `Authorization` field |

The consequence for the operative mechanism is that revocation is a deployment action rather than a request: a bearer credential remains valid until the process environment changes, and the running process cannot change its own environment (§6.4.2.4). The consequence for the order service is that "logged in" is not a state it can have.

#### 6.4.2.4 Token Handling

The warehouse token is a static operator-chosen string, compared byte-for-byte against a registry re-parsed from the environment on every authenticated request (`src/server.js` lines 12–28, 53). Five properties of that parse are load-bearing: each entry is split at the **first** colon so a token may itself contain one (probed: `a:to:ken` accepts `Bearer to:ken`); surrounding whitespace is trimmed; blank entries and entries missing an identifier or a token are dropped; a repeated caller id keeps only its last token; and a non-string value yields an empty registry. Presentation is equally strict — exactly one `Authorization` field is counted over `req.rawHeaders` (lines 39–42), the value must match the anchored `/^Bearer +([^\s,]+)$/i` pattern (line 32), and a joined value such as `Bearer a, Bearer b` is refused rather than parsed down to its first credential.

| Token property | Warehouse bearer token | Order-service login token | Evidence |
| --- | --- | --- | --- |
| Format | Opaque operator string, colon allowed, whitespace and comma excluded | Literal `token-` plus the stored user UUID | `src/server.js` lines 20–25, 32; `app/main.py` line 38 |
| Integrity protection | None applied to the value; authenticity rests on registry membership | None — a deterministic function of a disclosed user id | `app/main.py` line 38; no crypto import |
| Lifetime and expiry | None — valid while the pair remains in the process environment | None — no issue time or expiry exists | `src/server.js` line 53 |
| Revocation | Change the environment and restart; no API, blocklist or version counter | None | `src/index.js` line 2; `README.md` line 19 |
| Presentation | Exactly one `Authorization: Bearer <token>` field | Never presented anywhere | `src/server.js` lines 38–45 |
| Verification | Byte-length gate, then `crypto.timingSafeEqual` against every entry, match remembered rather than returned early | Never verified | `src/server.js` lines 46–58 |
| Disclosure in logs | Never logged; the only log statement prints the port | Returned in the login response body | `src/index.js` line 3; `app/main.py` line 38 |

**Residual properties, stated precisely.** The per-entry byte-length comparison is the one remaining signal and it discloses only how many registry tokens share the presented value's length — the reasoning is recorded in the source at lines 48–52 and is why the code compares lengths before calling `timingSafeEqual`, which throws on unequal lengths and would otherwise answer 500. Because the loop records rather than returns, the cost of a refusal equals the cost of a success, and because it overwrites `caller` on each match, two caller ids sharing one token resolve to the later entry. Verification also costs one comparison per equal-length registry entry on every authenticated call (PR-007). Finally, body parsing precedes authentication: `express.json()` is mounted at line 4, so an unauthenticated caller can still elicit a 400 parse error (with the framework's stack page) or a 413 before any credential is examined.

#### 6.4.2.5 Password Policies

No password policy is declared or enforced. The only rules applied to a password are that the field is present and that it is a string.

| Policy dimension | Enforced | Evidence |
| --- | --- | --- |
| Minimum length, complexity, blocklist | No — the project's own test registers the two-character value `"pw"` | `tests/test_routes.py` line 15; `app/main.py` lines 8–10 |
| Maximum length, character set, encoding rule | No — no `Field` constraint and no custom validator on `RegisterRequest` | `app/main.py` lines 8–10 |
| Storage protection (hash, salt, work factor) | No — the value is stored verbatim in the `users` record | `app/main.py` line 30 |
| Verification method | Plain Python `!=`, which short-circuits and is not constant-time | `app/main.py` line 36 |
| Rotation, expiry, reuse history | No — no change-password route and no history field | Route table, `app/main.py` lines 21–73 |
| Brute-force resistance (lockout, backoff, rate limit) | No — no attempt counter, delay or limiter on `/login` or any other route | `app/main.py` lines 33–38; no limiter in either manifest |
| Hashing capability available to remediate | None pinned — no `passlib`, `bcrypt`, `argon2` or `cryptography`; `hashlib` is not imported | `requirements.txt` lines 1–4; `app/main.py` lines 1–3 |

Two behaviours deserve recording alongside the gaps. Login is **not** a user-enumeration oracle: an unknown e-mail and a wrong password both answer 401 `invalid credentials` (`app/main.py` lines 35–37). Registration **is** one, by contract: a duplicate e-mail answers 409 `email already registered` (lines 27–28), which discloses that an address is registered. A conforming password control therefore needs three changes that the data model does not obstruct — a hashing dependency pinned in `requirements.txt` and applied at line 30, a hash comparison at line 36, and a length constraint on `RegisterRequest` — and none of them requires a migration, because a restart already discards every record.


### 6.4.3 Authorization System

Authorization exists in one form only: per-record ownership scoped to the caller identifier resolved from a verified credential, on the three warehouse shipment operations. There is no role, permission, scope, tenant, group or policy construct in any file, and the order service has no authorization decision at all. The five sub-sections record that position element by element, and the last records the audit trail that would evidence it, which is also absent.

#### 6.4.3.1 Role-Based Access Control

Role-based access control is not implemented and nothing in the code is a precursor to it: a case-insensitive scan of every file for `role`, `permission`, `scope`, `acl`, `tenant`, `admin`, `grant` and `privilege` returns no match in source, manifests or configuration. There is no role catalogue, no assignment of a role to an identity, no hierarchy and no route-to-role table; the caller id from the registry carries no attributes beyond itself.

| RBAC element | Present | Evidence |
| --- | --- | --- |
| Role catalogue and role meaning | No | Full-tree scan returns no role term |
| Role assignment to an identity | No — a registry entry is a `callerId:token` pair and nothing more | `src/server.js` lines 12–28 |
| Role or scope carried in a credential | No — the bearer token is an opaque string with no claims | `src/server.js` lines 53–58 |
| Route-to-role authorization table | No — the only route rule is "guarded or open" | `src/server.js` lines 77–128 |
| Enforcement of a role at request time | No — `req.caller` is the only authority attribute consulted | `src/server.js` lines 111, 121 |

Three implicit roles exist in practice, none of them expressible in code: an **anonymous caller**, who may reach all 10 unguarded operations; a **registered caller**, identified by a registry token and confined by ownership to its own shipments; and the **operator**, who alone can add or remove a registry pair and whose authority lives outside the HTTP surface entirely. Collapsing the first two into one flat class of "callers who can reach the socket" is exactly the gap ADR-11 records (§5.3.6), and narrowing it further requires a role attribute the data model does not have.

#### 6.4.3.2 Permission Management

There is no permission model to manage: no permission catalogue, no grant or revoke operation, no administrative route and no user-management surface. The 13 operations include no `GET /users`, no `PUT`, `PATCH` or `DELETE` of any resource, and no route that alters another identity.

| Management capability | Present | Evidence |
| --- | --- | --- |
| Enumerate permissions, roles or callers | No — the registry cannot be read through the API, and `users` cannot be listed | `src/server.js` lines 77–128; `app/main.py` lines 21–73 |
| Grant or revoke access at runtime | No — the only grant path is an operator editing `WAREHOUSE_API_KEYS` before start | `README.md` line 13, line 19 |
| Administrative or privileged interface | No — no privileged identity class exists in either service | Identity shapes at `main.py` line 30, `server.js` lines 12–28 |
| Separation of duties | Not expressible — one undifferentiated class of caller per service | Route tables above |
| Per-tenant or per-organisation partitioning | No — no tenant field on any record | `app/main.py` lines 61–66; `src/server.js` line 102 |

The nearest thing to a permission decision in the checkout is the duplicate-e-mail check at `app/main.py` line 27, which decides whether a key is free, and the duplicate-SKU check at `src/server.js` line 84, which decides whether an inventory key is taken. Neither asks who is calling.

#### 6.4.3.3 Resource Authorization

| Resource | Operations | Rule the code enforces | Evidence |
| --- | --- | --- | --- |
| Shipments | `POST /shipments`, `GET /shipments/:id`, `POST /shipments/:id/dispatch` | Ownership: `owner` is stamped from the verified caller and compared before any state guard; a foreign record answers exactly what an unknown identifier answers | `src/server.js` lines 102, 107–115, 117–123 |
| Inventory | `POST /inventory`, `GET /inventory` | None — any anonymous caller may create stock and read the whole collection | `src/server.js` lines 79–90 |
| Products | `POST /products`, `GET /products` | None — any caller may author or read the catalogue | `app/main.py` lines 40–48 |
| Orders and users | `POST /orders`, `GET /orders/{order_id}`, `POST /users`, `POST /login` | Existence, key uniqueness and credential equality only; order records carry no owner field | `app/main.py` lines 25–38, 50–73 |

The shipment rule is the whole authorization model, and three properties make it more than a field comparison. `owner` is taken from `req.caller` and never from the request body or a caller-named header, which T10 asserts by submitting `owner` and `x-caller` fields naming another caller. Ownership is decided **before** the dispatch state guard (lines 119–124), so a non-owner cannot learn a record's state from a 409 — T7 asserts the refusals stay 404. And the foreign and unknown answers are byte-identical, `404 {"error":"shipment not found"}`, in both lifecycle states (T3, lines 121–155), so neither route works as an existence oracle.

Order records are the counter-example that shows how much of the model is missing: an order stores `id`, `product_id`, `quantity` and `total` with no reference to the user who placed it (`app/main.py` lines 61–66), so `GET /orders/{order_id}` (lines 69–73) returns any order to any caller holding its UUID. Identifier opacity compensates but does not authorize: shipments use `SHP-` plus a v4 UUID (`src/server.js` line 101) and orders and products use `uuid4`, so identifiers cannot be walked (T5), yet opacity is a guessing-cost control, not a decision about who may read a record. The open inventory write path deserves the same care: because `POST /inventory` is anonymous, the stock that a shipment reserves can be created by any peer, so the reservation guarantee is only as strong as an open write path.

#### 6.4.3.4 Policy Enforcement Points

A policy enforcement point is a place in the pipeline where a decision is taken before the handler's effect. The system has exactly one occupied point — the `authenticate` middleware — and it covers three of the thirteen operations.

| Candidate enforcement point | State | Evidence |
| --- | --- | --- |
| Express route-level middleware | **Occupied** on the three shipment routes, and nowhere else | `authenticate` applied at `src/server.js` lines 92, 107, 117 |
| Express app-level middleware | Empty slot — only `express.json()` is mounted before the routes | `src/server.js` line 4 |
| FastAPI dependency injection (`Depends`, `Security`) | Empty — no dependency is declared on any route | `app/main.py` lines 21–73; no `Depends` in the file |
| ASGI/Starlette middleware (`add_middleware`) | Empty — the app is constructed and never extended | `app/main.py` line 5 |
| In-handler guard clauses | Occupied for payload validity only: 14 guards (DP-01 to DP-14) that never inspect the caller | `main.py` lines 27, 36, 53–58, 71; `server.js` lines 81–84, 94–99, 111, 121–124 |
| Fronting proxy, gateway or ingress | Absent from the repository — no proxy, container or IaC artefact exists | Full file inventory; §6.3.4.3 |

Order within the pipeline is part of the design and was verified by probe: `express.json()` parses the body (answering 400 on malformed JSON or 413 above 100 kb) **before** `authenticate` runs, which then decides the caller, which then decides ownership, which then decides state. Two consequences follow. An unauthenticated caller can still force body parsing and elicit a framework stack page before any credential is examined. And credential failure is decided before the path identifier is interpreted at all — T8 asserts that percent-encoded and prefixed identifier shapes are refused with 401 rather than reaching the router's parameter handling.

For anyone extending this system, the warehouse service offers a single insertion point: an app-level `app.use(...)` at line 4 would cover all six routes uniformly, and the strictness of the existing middleware (one credential field, anchored pattern, whole-registry timing-safe loop) should be reused rather than reimplemented. The order service has no equivalent slot in use, so a control must arrive either as a global dependency on the `FastAPI(...)` constructor at line 5 or as middleware mounted after construction — both apply to `/health` and the documentation routes unless explicitly excluded.

#### 6.4.3.5 Audit Logging

No audit logging exists. Across the entire checkout there is exactly one application log statement — the warehouse startup banner, which prints the port and nothing else (`src/index.js` line 3) — and it deliberately does not print caller ids, a change recorded in parent commit `2f834d2`. No security-relevant event is written anywhere on either service, and nothing in either service imports a logging library, defines a level or configures a sink.

| Audit event class | Recorded | Evidence |
| --- | --- | --- |
| Authentication success or failure | No — the middleware answers 401 without recording the caller, the reason or the source | `src/server.js` lines 42–58 |
| Credential registry change | No — the registry is re-read silently and is unreadable through the API | `src/server.js` line 53 |
| Authorization denials | No — a foreign read or dispatch produces the same 404 as an unknown id, silently | `src/server.js` lines 111–113, 121–123 |
| State mutation (who, what, before, after) | No — mutations are in-place assignments; the shipment `owner` records attribution but is not an event log | `src/server.js` lines 100, 102, 125–126; `main.py` line 59 |
| Request-level access records | Warehouse: none. Order service: only uvicorn's default access output, not an application decision | `src/index.js` line 3; `README.md` line 7 |
| Framework-level error output | Partial — Express's default handler writes parser stacks to stderr and returns them in HTML | Probed on malformed JSON and oversized bodies |

The gap is structural rather than a missing statement. No record carries a timestamp (neither service imports a date or time module), order and inventory records carry no actor, and every mutation overwrites the prior value in place, so previous state is unrecoverable. An audit trail capable of answering "who dispatched this shipment" therefore requires, in order: request identity (already present on three routes, absent on the other ten), an actor and timestamp on each record or an append-only event per mutation, and only then structured security events with outcome and source. Until the second step exists, any added log line would record an anonymous peer address and a payload.


### 6.4.4 Data Protection

Data protection in this system is limited to two field-omission rules: the password is never returned, and a shipment's `owner` is never emitted. No encryption is applied in transit or at rest, one secret exists and is held in the process environment, and no compliance control is declared or implemented. Each position is recorded below with the evidence that establishes it.

#### 6.4.4.1 Encryption Standards

No encryption standard is adopted anywhere in the checkout. Neither service declares a cipher, key length, TLS version, KDF, salt scheme or digest: the order service imports only `fastapi`, `pydantic` and `uuid` (`app/main.py` lines 1–3), and the warehouse service requires only `node:crypto` and `express` (`src/server.js` lines 1–2). The only cryptographic operations performed anywhere are a constant-time byte comparison and a v4 UUID generation.

| Data class | In transit | At rest | Evidence |
| --- | --- | --- | --- |
| Warehouse bearer token | Cleartext HTTP/1.1 header; readable by any peer on the path | Plaintext in the process environment | `src/server.js` line 53; `src/index.js` line 3 |
| Order-service password | Cleartext HTTP/1.1 JSON body, and never hashed | Plaintext in the `users` dictionary | `app/main.py` lines 30, 36 |
| E-mail address (identity key) | Cleartext | Plaintext dictionary key | `app/main.py` lines 27, 30 |
| Shipment `destination` and `owner` | Cleartext | Plaintext `Map` entry | `src/server.js` lines 102–103 |
| Inventory, product and order records | Cleartext | Plaintext `dict`/`Map` entries | `app/main.py` line 6; `src/server.js` lines 6–7 |

**In transit.** Both listeners serve plain HTTP/1.1. The order service is started by the documented command `uvicorn app.main:app --host 127.0.0.1 --port 8000` (`services/customer-orders-api/README.md` line 7), which passes no `--ssl-keyfile` or `--ssl-certfile`, so uvicorn builds no TLS context. The warehouse service calls `app.listen(port)` with no host and no `https` module (`src/index.js` lines 2–3). No terminator, ingress or proxy exists in the repository to compensate (§6.3.4.3), and the wire was observed as HTTP/1.1 without TLS in §6.3.2.1.

**At rest.** There is no at-rest encryption because there is no at-rest storage: all five collections are module-level objects and nothing is written to disk. The property this creates is not confidentiality but its absence in a different direction — any process that can read the heap reads every password and every registry token in clear, and a core dump or debugger session discloses the full credential set. Password storage in particular sits below every recognised standard: verbatim, unsalted, with no work factor (`app/main.py` line 30).

| Implemented cryptographic operation | Purpose, and what it is not | Evidence |
| --- | --- | --- |
| `crypto.timingSafeEqual` over a length-gated candidate | Equalises refusal and success cost; it is a comparison, not encryption or hashing | `src/server.js` lines 53–57 |
| `crypto.randomUUID()` and `uuid.uuid4()` | Opaque, unguessable identifiers; they protect against enumeration, not disclosure | `src/server.js` line 101; `app/main.py` lines 29, 42, 60 |

**Derived minimum standard, not implemented.** TLS 1.2 or 1.3 terminated in front of both listeners, and password storage through a memory-hard KDF (Argon2id) or bcrypt at an industry cost. The first is a deployment artefact the repository does not contain; the second requires one new pinned dependency in `requirements.txt` and a change at `app/main.py` line 30.

#### 6.4.4.2 Key Management

No key-management function exists, and the system holds exactly one secret. There is no TLS certificate or private key, no token-signing key, no HMAC secret, no password pepper, no field-encryption key and no data-store credential, so there is nothing to generate, distribute, rotate or destroy beyond one operator-supplied registry value. No KMS, HSM, secrets manager or vault client appears in either manifest.

| Lifecycle stage | State | Evidence |
| --- | --- | --- |
| Generation | Manual — the operator chooses each token; the run book asks for a high-entropy secret | `README.md` line 13 |
| Custody | The process environment variable `WAREHOUSE_API_KEYS`, readable by anything that can read the process environment or its launch configuration | `src/server.js` line 53; `src/index.js` line 2 |
| Distribution | Out of band at spawn time; the repository defines no distribution mechanism | `.gitmodules`, manifests and source contain no secret material |
| Use | Re-parsed and compared per authenticated request; never logged, never hashed, never emitted | `src/server.js` lines 53–58; `src/index.js` line 3 |
| Rotation and revocation | Environment change plus process restart; no API, version counter or overlap window | `src/index.js` lines 2–3; `README.md` line 19 |
| Destruction | Process exit; no wipe and no revocation list | `src/server.js` whole file |
| Access audit | None — no record that a secret was read, changed or used | `src/index.js` line 3 |

**Repository hygiene is unprepared for the first real secret.** The root `.gitignore` holds exactly one entry, `.DS_Store`; it does not exclude `.env`, `*.pem`, `*.key`, `*.p12`, `id_rsa` or registry credential files. No production credential is present in the tree today — the only token literals anywhere are the throwaway fixtures `token-a` and `token-b` in `test/security.test.js` line 8 and `test/e2e/shipment-flow.test.js` line 25, and the end-to-end harness passes its registry through the child's environment (`test/e2e/shipment-flow.test.js` line 43) rather than through a file. That is the cheapest control to add and the one most likely to be needed first.

#### 6.4.4.3 Data Masking Rules

| Data element | Rule implemented | Where it can still surface | Evidence |
| --- | --- | --- | --- |
| Order-service password | Omitted from every response; registration answers `{id, email}`, login answers `{user_id, token}` | Process memory; a 422 validation body echoes the offending submitted value | `app/main.py` lines 30–31, 38 |
| Shipment `owner` (caller id) | Never emitted; every shipment body is built by one projection function | The stored record, via the store only | `src/server.js` lines 65–75; T4 at `test/security.test.js` lines 157–174 |
| E-mail address | None — echoed to the registrant | A duplicate registration answers 409, disclosing that the address exists | `app/main.py` lines 27–31 |
| Shipment `destination` (personal data) | None — returned verbatim by create, read and dispatch | Every shipment response | `src/server.js` lines 65–75, 104, 114, 127 |
| Orders, products and inventory | None — returned in full, unpaged | Listing routes return whole collections | `app/main.py` lines 46–48; `src/server.js` line 90 |

The single projection function is the strongest of these rules because it is the only construction site for a shipment body: a future field stays hidden until it is explicitly added, which is why ADR-09 records it as a decision rather than a habit (§5.3.6). Two framework-default disclosure paths sit outside the handlers' control and were confirmed by probe. Express's default error handler renders an HTML page carrying the error message and a full stack trace with absolute filesystem paths, because `NODE_ENV` is never set anywhere in the checkout — this fires on malformed JSON (400) and oversized bodies (413), and the same stack is written to stderr. Every response also carries `X-Powered-By: Express`. On the order service, FastAPI's default validation error reports the offending field together with its submitted value, so a malformed login body can echo the password value back. Suppressing these requires a FastAPI validation handler and an Express error middleware plus `NODE_ENV=production` — configuration and two registrations, not a rewrite.

#### 6.4.4.4 Secure Communication

Beyond the absence of transport encryption, no communication-hardening control is configured on either service.

| Control | State | Evidence |
| --- | --- | --- |
| TLS, HSTS, response security headers (CSP, `X-Frame-Options`, `X-Content-Type-Options`) | Absent — no header middleware exists and no `helmet` dependency is declared; responses carry `X-Powered-By` instead | `src/server.js` line 4; `app/main.py` line 5; probe of response headers |
| CORS policy | Absent — no `CORSMiddleware` on FastAPI and no `cors` package on Express, so no `Access-Control-Allow-*` header is emitted | Dependency manifests; middleware registration |
| Request body bound | Warehouse only — `express.json()`'s 100 kb default answers 413 before the handler; the order service imposes no limit | `src/server.js` line 4; express 4.21.2 / body-parser 1.20.3 |
| Rate limiting, lockout and brute-force throttling | Absent on all 13 operations, including `POST /login` and the bearer comparison loop | No limiter dependency, counter or 429 response anywhere |
| Request timeouts, concurrency ceilings | Absent — no timeout, deadline or connection cap is configured | `src/index.js` line 3; documented uvicorn invocation |
| API-surface disclosure | Order service serves `/docs`, `/redoc` and `/openapi.json` unauthenticated; the warehouse service serves none of them | `app/main.py` line 5 (no URL overrides); §6.3.2.6 |

**Reachability is the only exposure control, and it differs between services.** As documented, the order service binds loopback (`127.0.0.1:8000`, `README.md` line 7) — a real restriction, though it lives in a README rather than in code and disappears the moment an operator adds `--host 0.0.0.0`. The warehouse service has no such restriction: `app.listen(port)` with no host argument binds the unspecified IPv6 address `::`, observed as `{"address":"::","family":"IPv6"}` on a host-less listen, which is dual-stack and therefore reachable on every interface. On a shared host, any peer that can reach that port can create inventory, read the full stock list and, with a valid token, act as its caller.

#### 6.4.4.5 Compliance Controls

No compliance control is declared in code, manifest or documentation, and several are foreclosed by the data model rather than by a missing configuration value.

| Control objective | State | Evidence |
| --- | --- | --- |
| Data classification and inventory | Absent — no field, comment or document classifies any element as personal or sensitive | Record shapes at `app/main.py` line 30 and `src/server.js` lines 102–103 |
| Retention, expiry and legal hold | Absent — no TTL, retention period or purge route; records live until the process exits | No timer or `DELETE` operation in either service |
| Erasure and data-subject access | Absent — no delete route, no export, and `users` cannot be listed at all | Route tables, `app/main.py` lines 21–73 |
| Consent and privacy notice | Absent — no text, flag, field or artefact records consent | Full file inventory |
| Access control and audit of access | Partial — ownership on three warehouse operations; no access log on either service | §6.4.3; `src/index.js` line 3 |
| Encryption in transit and at rest | Absent | §6.4.4.1 |
| Breach detection and security-event alerting | Absent — no metrics, alert rule or security event exists | §6.4.3.5; §5.4.1 |

Two incidental strengths are worth stating fairly alongside that table: nothing is persisted, so a restart leaves no residual copy to breach or to retain beyond policy; and the password is omitted from every response. Neither is a control — both disappear with the introduction of a persistence tier or the first added log statement — and neither compensates for the absent access log. Personal data does exist (an e-mail address on the order service, a free-text `destination` and the caller id on the warehouse service), so any deployment handling real accounts or real consignees must treat the objectives above as unmet requirements rather than as documentation gaps.


### 6.4.5 Security Diagrams

Three views follow: the two credential paths that exist, the single authorization decision and the operations that have none, and the zoning of the whole checkout showing which boundary each control sits on. All three are drawn from the pinned code; the absent controls are drawn as the paths that have no decision point rather than omitted.

#### 6.4.5.1 Authentication Flow

The warehouse path is the only path in the system that admits or refuses a caller, and every branch that can refuse answers the identical body `{"error":"unauthorized"}` — T1 and T2 assert seven malformed or unknown credential shapes all produce it. The order-service path verifies a password and then mints a value that no subsequent request presents, which is why it terminates in an unused artefact rather than in an authenticated state.

```mermaid
flowchart TD
  subgraph WarehouseAuth["Warehouse shipment request"]
    A1["Request arrives on POST /shipments, GET /shipments/:id or dispatch"] --> A2{"Exactly one authorization field in raw headers?"}
    A2 -- "No: absent, repeated or joined" --> R1["401 unauthorized, store untouched"]
    A2 -- "Yes" --> A3{"Value matches the anchored Bearer pattern?"}
    A3 -- "No: wrong scheme, empty token, comma or whitespace" --> R1
    A3 -- "Yes" --> A4["Registry re-parsed from WAREHOUSE_API_KEYS per request"]
    A4 --> A5["Each entry length-gated, then timingSafeEqual over every entry"]
    A5 --> A6{"Any entry matched?"}
    A6 -- "No: including an empty registry" --> R1
    A6 -- "Yes, last match wins" --> A7["req.caller set from the matching callerId"]
    A7 --> A8["Handler runs with the caller established"]
  end
  subgraph OrderAuth["Order service credential check"]
    B1["POST /login with email and password"] --> B2{"Email present in the users dictionary?"}
    B2 -- "No" --> B3["401 invalid credentials"]
    B2 -- "Yes" --> B4{"Stored password equals the submitted string?"}
    B4 -- "No" --> B3
    B4 -- "Yes" --> B5["200 with user_id and token plus user id"]
    B5 --> B6["Token is returned to the client and never presented to any route"]
  end
```

#### 6.4.5.2 Authorization Flow

Only the shipment routes reach an authorization decision, and the decision order matters: existence, then ownership, then state. Both refusal branches before the state guard answer the same 404, so a non-owner learns neither that the record exists nor what state it is in — T3 and T7 assert the equality in both lifecycle states.

```mermaid
flowchart TD
  S1["Request authenticated: req.caller is a registry caller id"] --> S2{"A shipment with this id exists?"}
  S2 -- "No" --> D404["404 shipment not found"]
  S2 -- "Yes" --> S3{"shipment.owner equals req.caller?"}
  S3 -- "No" --> D404
  S3 -- "Yes" --> S4{"Operation is dispatch?"}
  S4 -- "No: read" --> OK["200 projected shipment: id, sku, quantity, destination, status, plus carrier when set"]
  S4 -- "Yes" --> S5{"status is created?"}
  S5 -- "No" --> D409["409 shipment cannot be dispatched"]
  S5 -- "Yes" --> S6["status set to dispatched, carrier recorded"] --> OK
  subgraph Unguarded["Operations with no authorization decision"]
    U1["GET /health, POST /inventory, GET /inventory"] --> U2["Handler effect applies to any caller that reaches the socket"]
    U3["All 7 order-service operations, including order placement and order read"] --> U2
  end
```

#### 6.4.5.3 Security Zones

The checkout resolves into five zones with exactly one boundary guarded by a control inside the code: the shipment credential and ownership decision on Zone 1 to Zone 2. Zone 2 is flat — both listeners share it, no TLS sub-zone exists inside it, and neither service calls the other, so there is no internal segmentation to defend. Zone 3 is reachable only from its own process, which makes the credential store and the plaintext passwords as exposed as the process is. Zone 4 is the operator's: the registry and the bind address are decided there, and neither is protected by anything in the repository. Zone 5 is install-time, pinned exactly for direct dependencies and otherwise unverified.

```mermaid
flowchart LR
  subgraph Z1["Zone 1: untrusted callers"]
    C1["Client presenting a registry token"]
    C2["Client with no credential"]
    C3["Browser reading docs on the order service"]
  end
  subgraph Z2["Zone 2: service listeners, cleartext HTTP/1.1"]
    W1["Warehouse shipment middleware and handlers"]
    W2["Warehouse health and inventory handlers"]
    O1["Order service handlers, no credential stage"]
  end
  subgraph Z3["Zone 3: process-private memory"]
    M1[("inventory and shipments Maps, caller registry")]
    M2[("users, products and orders dicts")]
  end
  subgraph Z4["Zone 4: operator environment"]
    E1["WAREHOUSE_API_KEYS registry"]
    E2["PORT and the documented uvicorn bind"]
  end
  subgraph Z5["Zone 5: install-time supply chain"]
    S1["PyPI: four exact pins, no lockfile"]
    S2["npm: express 4.21.2, no lockfile"]
  end
  C1 -- "bearer token, then ownership" --> W1
  C1 -- "no control" --> W2
  C2 -- "no control" --> W2
  C2 -- "no control" --> O1
  C3 -- "no control" --> O1
  W1 --> M1
  W2 --> M1
  O1 --> M2
  E1 -- "read per request, never logged" --> W1
  E2 -- "decides exposure" --> W2
  E2 -- "decides exposure" --> O1
  S1 -- "becomes runtime code" --> O1
  S2 -- "becomes runtime code" --> W1
```

Two readings follow from the diagram. The first is that the guarded boundary is narrow: one edge out of six into Zone 2 carries a control, and the three edges that reach `O1` and `W2` carry none. The second is that every remaining control is a deployment obligation — TLS termination, header injection, rate limiting and network restriction all sit in front of Zone 2 or in Zone 4, and none of them exists in the repository.


### 6.4.6 Security Control Matrix and Compliance Requirements

The policies below are the rules the code actually applies, stated so they can be enforced by a reviewer rather than inferred from behaviour. The control matrix then dispositions every control this section has examined, and the compliance sub-section records what may and may not be claimed.

#### 6.4.6.1 Security Policies

| Policy | Rule as implemented | Enforcement point |
| --- | --- | --- |
| Credential presentation | Shipment operations require exactly one `Authorization: Bearer <token>` field; a joined, repeated, empty, wrong-scheme or unparseable credential is refused | `authenticate`, `src/server.js` lines 34–45 |
| Fail-closed registry | An unset, empty or malformed `WAREHOUSE_API_KEYS` yields an empty registry, and every shipment request is then refused with 401 | `parseApiKeys`, lines 12–28; `README.md` line 19 |
| Per-caller record access | A shipment is reachable only by the caller that created it, and a foreign record is answered exactly as an unknown identifier | Lines 107–115, 117–123; T3, T7 |
| Response projection | Every shipment body is built by one function that emits `id`, `sku`, `quantity`, `destination`, `status` and, after dispatch, `carrier` — never `owner` | `publicShipment`, lines 65–75; T4, T10 |
| Identifier opacity | Identifiers are v4 UUIDs (`SHP-`-prefixed for shipments), never counters or timestamps | Lines 101; `app/main.py` lines 29, 42, 60; T5 |
| Credential confidentiality | Credentials and caller ids are never logged; the only log statement prints the port | `src/index.js` line 3 |
| Anonymous surface | Health and inventory operations, and all seven order-service operations, are open to any caller that can reach the socket | `src/server.js` lines 77–90; `app/main.py` lines 21–73 |
| Transport | Plain HTTP on both listeners; TLS, headers, quotas and network restriction are deployment obligations, not code paths | §6.4.4.4 |

#### 6.4.6.2 Security Control Matrix

Status values are **Present** (implemented and asserted by a test or a probe), **Partial** (implemented on part of the surface) and **Absent** (verified missing). Identifiers `SEC-nn` are introduced in this sub-section; `SI-nn`, `TC-nn` and `ADR-nn` refer to the registers in §5.3 and §5.4.

| ID | Control | Status | Evidence |
| --- | --- | --- | --- |
| SEC-01 | Caller authentication on the three shipment operations | Present | `authenticate` at `src/server.js` lines 92, 107, 117; T1, T2, T6 |
| SEC-02 | Timing-resistant credential comparison | Present | Length gate plus `crypto.timingSafeEqual` over every entry, lines 46–58 (SI-002) |
| SEC-03 | Fail-closed behaviour with no configured registry | Present | Empty registry refuses every shipment request; T9 |
| SEC-04 | Exactly one well-formed credential per request | Present | `rawHeaders` count plus anchored pattern; T2 refuses joined credentials; repeated fields probed 401 |
| SEC-05 | Caller authentication on the order service | Absent | No route reads a credential; `token-<user_id>` minted at `main.py` line 38 and consumed nowhere (TC-005) |
| SEC-06 | Authentication on warehouse health and inventory | Absent | `src/server.js` lines 77–90, deliberately open (ADR-11) |
| SEC-07 | Multi-factor authentication | Absent | Single static secret or single password; no MFA dependency |
| SEC-08 | Session lifecycle: timeout, logout, invalidation | Absent | No cookie, session store, TTL or logout operation |
| SEC-09 | Token expiry, claims, scopes and signed integrity | Absent | Static shared secret; `token-<uuid>` is unsigned and deterministic |
| SEC-10 | Credential rotation without restarting the process | Absent | Environment change plus restart only (TC-006) |
| SEC-11 | Password storage with salt and a memory-hard hash | Absent | Verbatim storage at `main.py` line 30; no hashing dependency pinned |
| SEC-12 | Password strength policy | Absent | `"pw"` accepted by `tests/test_routes.py` line 15; no constraint on `RegisterRequest` |
| SEC-13 | Brute-force resistance on credential verification | Absent | No limiter, attempt counter or lockout on `/login` or the bearer loop |
| SEC-14 | Role-based access control | Absent | No role, scope or permission construct in any file |
| SEC-15 | Per-object authorization for shipments | Present | `owner` from `req.caller`, compared before the state guard; T3, T7, T10 (ADR-07) |
| SEC-16 | Per-object authorization for orders | Absent | Order records carry no owner; `GET /orders/{order_id}` serves any holder |
| SEC-17 | Authorization on inventory write and read | Absent | `POST /inventory` and `GET /inventory` anonymous, so reserved stock can be authored by any peer |
| SEC-18 | Credential and authorization decision before body parsing | Absent | `express.json()` at line 4 precedes `authenticate`; probed 400 and 413 before any 401 |
| SEC-19 | Identifier opacity | Present | `uuid4` and `SHP-<uuid>`; T5 rejects walkable identifier shapes (ADR-08) |
| SEC-20 | Response minimization of credential and ownership fields | Present | Password omitted at `main.py` lines 31, 38; `owner` never emitted by `publicShipment` (ADR-09) |
| SEC-21 | Non-disclosing refusals | Partial | Shipment refusals are constant, but registration answers 409 on a duplicate e-mail and validation errors echo submitted input |
| SEC-22 | Error responses free of stacks and framework fingerprints | Absent | Express default HTML stack pages with absolute paths; `X-Powered-By: Express`; `NODE_ENV` never set |
| SEC-23 | Encryption in transit | Absent | Cleartext HTTP/1.1 on both listeners; no terminator in the tree |
| SEC-24 | Encryption at rest and protected secret custody | Absent | All state in process memory; the one secret lives in the process environment (SI-009) |
| SEC-25 | Security response headers and explicit CORS policy | Absent | No header middleware, no `helmet`, no `CORSMiddleware`, no `cors` dependency |
| SEC-26 | Request body size bound | Partial | `express.json()` 100 kb default answers 413; the order service has no bound (TC-009) |
| SEC-27 | Rate limiting, timeouts and concurrency ceilings | Absent | No limiter, quota, request timeout or connection cap anywhere |
| SEC-28 | Restricted API documentation surface | Absent | `/docs`, `/redoc` and `/openapi.json` served unauthenticated by the order service |
| SEC-29 | Security-event audit trail with actor and timestamp | Absent | One startup banner; no event, actor or timestamp on any record |
| SEC-30 | Secret kept out of version control and out of logs | Partial | No secret in the tree and caller ids are not logged, but `.gitignore` excludes no secret pattern |
| SEC-31 | Supply-chain integrity beyond exact direct pins | Partial | Four and one exact pins; no lockfile, hash list, SCA scan or CI gate |
| SEC-32 | Retention, erasure and data-subject access | Absent | No `DELETE`, no export and no retention rule in either service |

#### 6.4.6.3 Remediation Ordering

The order below follows dependency rather than severity alone: identity must exist before it can be audited, and transport must be fixed before any credential is worth protecting.

| Priority | Controls | Action required |
| --- | --- | --- |
| P0 | SEC-23, SEC-24 | Terminate TLS in front of both listeners and bind the warehouse service to a private interface; deployment-only, no code change |
| P1 | SEC-05, SEC-09, SEC-10 | Introduce a validated credential on the order service and replace the deterministic token with an expiring, verifiable one carrying a subject |
| P2 | SEC-11, SEC-12, SEC-13 | Pin a hashing dependency and apply it at `main.py` line 30, add a length constraint to `RegisterRequest`, add a limiter to `/login` |
| P3 | SEC-14, SEC-16, SEC-17 | Add roles and a customer reference to order and inventory records, then compare them in the handlers |
| P4 | SEC-18, SEC-22, SEC-25, SEC-26, SEC-27, SEC-28 | Reorder the middleware so authentication precedes parsing; set `NODE_ENV=production`; add header and CORS middleware; bound the order-service body; add quotas; restrict or disable the documentation routes |
| P5 | SEC-29, SEC-30, SEC-31, SEC-32 | Emit structured security events with actor and timestamp; add secret patterns to `.gitignore`; add a lockfile and an SCA gate; define retention and erasure |

#### 6.4.6.4 Compliance Requirements

No compliance control is declared, and no attestation, certification or contractual security commitment can be supported by this code as delivered. The dispositions below distinguish what is out of scope by data class from what is in scope and unmet.

| Standard or framework | Applicability to this system | Disposition |
| --- | --- | --- |
| PCI DSS | Not applicable — no cardholder data, payment flow or PAN field exists in either service | Out of scope by data class |
| HIPAA / PHI controls | Not applicable — no health information is collected or stored | Out of scope by data class |
| GDPR / UK GDPR | In scope — an e-mail address, a password and consignee `destination` text are personal data | Unmet: no lawful-basis record, no erasure or subject-access route (SEC-32), no access log (SEC-29), no encryption (SEC-23), no retention rule |
| SOC 2 (CC6 logical access, CC7 monitoring) | In scope for any deployment handling real accounts | Unmet: authentication absent on ten of thirteen operations (SEC-05, SEC-06), authorization partial (SEC-15 only), no security monitoring (SEC-29, SEC-27) |
| ISO/IEC 27001 (A.9 access control, A.12 operations, A.14 acquisition) | In scope where the operator holds certification | Unmet across access control, logging and secure development gates (SEC-31) |
| OWASP ASVS 4.0 baseline | In scope for the order service, which holds credentials | Authentication (V2), stored cryptography (V6) and communications (V9) fail; access control (V4) passes for shipments only; configuration (V14) partially met by the 100 kb body limit (SEC-26) |

Read against the repository's own framing, the omissions are coherent rather than accidental: the parent README states the checkout is intentionally metadata-only, both child runbooks close with a `## Deliberate analysis gaps` section, and the warehouse service's credential work was introduced as a contract change in parent commit `2f834d2`. Any deployment that handles real credentials or real personal data must therefore treat SEC-01 to SEC-32 as requirements to be met — in the order given in §6.4.6.3 — rather than as documentation to be completed.


### 6.4.7 References

**Repository files and folders.**

- `services/warehouse-catalogue-api/src/server.js` — the entire warehouse security surface: `parseApiKeys` (lines 12–28), the anchored `BEARER_PATTERN` (line 32), `authenticate` with the raw-header count, length gate and `crypto.timingSafeEqual` loop (lines 34–61), `publicShipment` (lines 65–75), the three open routes (lines 77–90) and the three guarded routes with the ownership-before-state ordering (lines 92–128).
- `services/warehouse-catalogue-api/src/index.js` — the only `listen` call (line 3) and the only log statement in the checkout; establishes the host-less bind and the port-only banner.
- `services/warehouse-catalogue-api/README.md` — the written credential contract: registry format (line 13), single-credential rule and guarded/open routes (line 15), 401 and 404 envelopes (line 17), fail-closed rule (line 19) and `SHP-<uuid>` identifiers (line 21).
- `services/warehouse-catalogue-api/test/security.test.js` — the executable specification: T1 to T10 covering missing credentials, every malformed shape, non-disclosure in both lifecycle states, response projection, identifier opacity, dispatch authorization, path shapes, an emptied registry and caller identity taken from the credential rather than the body.
- `services/warehouse-catalogue-api/test/e2e/shipment-flow.test.js` — the process-level harness; supplies `PORT` and `WAREHOUSE_API_KEYS` through the child environment (line 43) and presents a bearer token on the shipment calls (line 26), showing the credential is exercised against a real listener.
- `services/warehouse-catalogue-api/test/routes.test.js` — the in-process health probe, evidence that the app object is importable without a listener.
- `services/warehouse-catalogue-api/package.json` — the single runtime dependency `express` 4.21.2 and the `test` script.
- `services/warehouse-catalogue-api/` — the folder inventory establishing that no container, proxy, CI, certificate or key artefact exists in the service.
- `services/customer-orders-api/app/main.py` — the whole order-service surface: registration storing the password verbatim (line 30), the `!=` comparison and unused token (lines 36, 38), ownerless orders (lines 61–66) and the open `GET /orders/{order_id}` (lines 69–73).
- `services/customer-orders-api/tests/test_routes.py` — the `"pw"` registration fixture (line 15) that demonstrates the absence of a password policy.
- `services/customer-orders-api/README.md` — the documented `127.0.0.1:8000` invocation with no TLS options (line 7), the only reachability restriction the service has.
- `services/customer-orders-api/requirements.txt` — the four exact pins, and the evidence that no hashing, cryptography or limiter package is available.
- `services/customer-orders-api/` — the folder inventory establishing the absence of middleware, configuration and deployment artefacts.
- `services/` — the folder holding two deployables and no shared security component, configuration or orchestration.
- `.gitmodules` — the two submodule paths, their HTTPS clone URLs and the absence of a pinned branch.
- `.gitignore` — the single `.DS_Store` entry, the evidence that no secret pattern is excluded.
- `README.md` — the statement that the parent is intentionally metadata-only with no application source or tests of its own.
- `blitzy/documentation/Technical Specifications.md` — the previously drafted specification; its §6.4 was read and found to describe the warehouse service at submodule commit `f9f72d1`, before the bearer credential and ownership checks were introduced.

**Runtime observations used as evidence.** All statements marked "probed" or "verified" were observed against the checked-out code, not inferred.

- `npm test` in `services/warehouse-catalogue-api` — 12 cases pass, comprising the health contract, T1 to T10 and the end-to-end journey.
- Live probes against `src/server.js` — `X-Powered-By: Express` with no HSTS, CSP or `X-Frame-Options`; malformed JSON answering 400 with a stack page containing absolute filesystem paths; a 200 KB body answering 413; a non-JSON body answering 400 `invalid inventory payload`; two `Authorization` fields answering 401; an unknown route answering an HTML 404; malformed JSON with no credential answering 400 rather than 401, which establishes that parsing precedes authentication.
- Registry edge cases — a repeated caller id keeping only its last token (`a:t1,a:t2` refuses `Bearer t1`, admits `Bearer t2`); a colon-bearing token accepted (`a:to:ken` with `Bearer to:ken`); surrounding whitespace trimmed; an unset variable, a colon-less entry and an empty caller id each answering 401.
- `node -e` bind observation — a host-less `http.listen` reports `{"address":"::","family":"IPv6"}`, establishing that the warehouse service listens on all interfaces.
- `git submodule status` and `git show 2f834d2` — the pins `04259f8` (order service) and `5b36be8` (warehouse service), and the parent commit that moved the warehouse pin and introduced the shipment authorization contract.

**Web sources.** No external web source was consulted for this section. The framework defaults relied on — FastAPI's documentation routes, Express's 100 kb JSON body limit and its default error page — were confirmed by the runtime probes recorded above and in §6.3.2.6 and §6.3.4.3.


## 6.5 Monitoring and Observability

### 6.5.1 Applicability Determination

**Determination: Detailed Monitoring Architecture is not applicable for this system.** Two independent facts establish it, and either would be sufficient.

*No monitoring artefact exists.* A text sweep of every file in both service trees for the telemetry vocabulary — `prometheus`, `opentelemetry`, `jaeger`, `zipkin`, `sentry`, `datadog`, `newrelic`, `statsd`, `morgan`, `winston`, `pino`, `bunyan`, `trace_id`, `import logging`, `metrics`, `readiness`, `liveness`, `grafana`, `dashboard`, `alert`, `apm`, `instrument` — returns zero hits. The monitoring-adjacent artefacts that do exist are the two liveness routes (`services/customer-orders-api/app/main.py` lines 21–23; `services/warehouse-catalogue-api/src/server.js` line 77), their three test assertions (`tests/test_routes.py` line 12; `test/routes.test.js` lines 7–17; `test/e2e/shipment-flow.test.js` lines 88–108), one startup `console.log` (`src/index.js` line 3) and test-only `AbortSignal.timeout` bounds (`test/e2e/shipment-flow.test.js` lines 12–21).

*Nothing in the checkout is capable of carrying one.* Neither manifest admits a telemetry dependency: `requirements.txt` pins four packages (`fastapi==0.115.6`, `uvicorn==0.34.0`, `pytest==8.3.4`, `httpx==0.28.1`) and `package.json` line 6 declares `express` 4.21.2 as its only runtime dependency with an empty `devDependencies` on line 7. There is no Dockerfile, compose file, orchestrator manifest, service unit, CI workflow or lockfile anywhere in the tree, so no probe interval, scrape target, retention rule or notification route has a file to live in. The parent repository holds `.gitmodules` (six lines), `README.md` (ten lines) and a `.gitignore` containing only `.DS_Store`; the two service folders hold, between them, two manifests, three READMEs, two application modules, one bootstrap module and three test modules.

**Capability inventory.** The system delivers exactly three operational signals, and each is stated here with the artefact that produces it.

| Capability | Delivered form | Evidence |
| --- | --- | --- |
| Liveness signal | `GET /health` → 200 with the constant body `{"status": "ok"}`, unauthenticated on both services | `app/main.py` lines 21–23; `src/server.js` line 77 |
| Startup record | One unstructured line at listen time, Node service only | `src/index.js` line 3 |
| Request record | uvicorn 0.34.0's default access and startup output on the Python service; nothing per request on the Node service | Verified at runtime against the pinned versions |

**Basic monitoring practices followed instead.** Five practices apply, each resting on an artefact that exists rather than on a component that would have to be added. All five are operator-side.

| Practice | Mechanism as delivered | What it detects | What it cannot detect |
| --- | --- | --- | --- |
| Liveness polling | Periodic `GET /health` against each listener; any non-200, timeout or connection refusal means down | Process stopped, listener unbound, thread pool or event loop wedged | Internal corruption — the handler is a constant and reads no store |
| Process supervision with restart | Run `uvicorn app.main:app --host 127.0.0.1 --port 8000` and `node src/index.js` under a supervisor; the repository declares no restart policy | Process termination | A hung-but-listening process, and the dataset each restart destroys |
| Console capture | Retain each process's stdout and stderr to a durable target | On Python: per-request method, path and status. On Node: the banner and any framework stack | Anything on the Node request path, which emits no line |
| Startup verification | Confirm `Application startup complete.` plus `Uvicorn running on …` on Python and `warehouse API listening on <port>` on Node within a fixed window after launch | Failed deployment, missing dependency, occupied port | Degraded-but-running states |
| Health assertion as a pre-merge gate | `test_health_probe` (`tests/test_routes.py` lines 11–12) and the `node:test` health case (`test/routes.test.js` lines 7–17) | A regression that removes or breaks the health route | Everything else |

**Why these signals are weak.** The statement above reports what the repository supports; it is not a claim that the services are safe to run unobserved. Four properties bound the substitute practices.

- **The liveness signal reads no state.** `main.py` lines 21–23 and `server.js` line 77 return literals, so a process that has lost every record answers 200 exactly as a healthy one does.
- **Nothing carries a timestamp.** Product code in both services reads no clock: no `Date.now`, `new Date`, `datetime` or `time.time` call exists outside the end-to-end harness (`test/e2e/shipment-flow.test.js` lines 71–94). No record holds an issue or update time and no counter is incremented anywhere, so no series exists to trend.
- **The Node service emits no request evidence.** Verified against a running instance: `PORT=3998 node src/index.js` printed `warehouse API listening on 3998` and then nothing further across five requests (four successful, one refused with 401). The only per-request output it can ever produce is a framework stack trace on stderr, observed for a malformed JSON body.
- **The most consequential event is the least observable.** Both datasets live in module-level containers (`main.py` line 6; `server.js` lines 6–7) with no export route for orders or shipments, so a restart is simultaneously the largest data-loss event and the one that leaves no record behind.

**When the determination lapses.** Detailed monitoring becomes applicable the moment any of four conditions holds: a persistence tier is introduced, a second replica is deployed, an external consumer depends on either contract, or any availability or latency commitment is made. Each creates state worth alerting on that the current signals cannot express.

**Scope of this section.** The sub-sections that follow document all three required areas — monitoring infrastructure, observability patterns and incident response — in one shape: what is delivered, the minimum practice that substitutes for it, and the instrumentation that would leave the fixture boundary. Every item marked *derived* is a requirement this section states, not a capability the repository contains. The cross-cutting inventory of the same facts is in §5.4.1 and §5.4.2, the security-facing consequences in §6.4, and the host, cost and compliance viewpoint in §8.6; this section owns the operational design, the metric and threshold definitions, and the response procedures.


### 6.5.2 Monitoring Infrastructure

No monitoring infrastructure is deployed, and none can be configured from this repository. The five areas the specification requires share one root cause: neither service emits a machine-readable signal, so there is nothing for a collector, aggregator, tracer, rule evaluator or dashboard to consume. There is no agent, sidecar, exporter or scrape endpoint; no log shipper or collector configuration; no tracer or propagation library; no rule file, notification channel or on-call integration; and no dashboard definition.

#### 6.5.2.1 Metrics Collection

No metrics instrumentation exists. No counter, gauge, histogram or timer is created; no instrumentation decorator, middleware or hook is applied; and no library capable of producing a metric is declared. Consequently no `/metrics` route appears among the seven Python operations (`app/main.py` lines 21, 25, 33, 40, 46, 50, 69) or the six Node operations (`src/server.js` lines 77, 79, 90, 92, 107, 117), and no process exposes a scrape target, push-gateway client or OTLP exporter.

What can be measured today is limited to parsing a text stream or re-reading memory.

| Signal class | Available today | Source and limits |
| --- | --- | --- |
| Request count by status, Python service | Yes, indirectly | One line per request on stdout in uvicorn's fixed format; count only, no duration, no body |
| Request count by status, Node service | No | Verified silent across five requests; the process emits one line per lifetime |
| Request latency | No | No timer is taken; the access line carries no duration field and product code reads no clock |
| Resource use — CPU, memory, event-loop lag | No | No `process.memoryUsage`, `process.pid` or `os.getpid` call exists in either service |
| Store size | Partly | `GET /products` returns the whole catalogue (`main.py` lines 46–48) and `GET /inventory` the whole inventory (`server.js` line 90); orders and shipments have no listing route |
| Threshold state | No | `reorderLevel` is stored (`server.js` lines 80, 85) and never compared with `quantity` by any code path |

The derived set below is the minimum that would make the existing surface observable. It is stated as requirements, not as delivered behaviour: the repository has made no choice between pull scraping and push export, so introducing either costs one dependency per service plus a route and a registry.

| Metric (derived) | Type | Required labels | Instrumentation needed |
| --- | --- | --- | --- |
| `http_requests_total` | Counter | `service`, `method`, `route`, `status` | One ASGI middleware in `app/main.py`; one `app.use` in `src/server.js` |
| `http_request_duration_seconds` | Histogram | `service`, `route`, `status` | The same two points, timing the handler |
| `app_info` | Gauge, constant `1` | `service`, `version` | A constant series beside app construction (`main.py` line 5; `server.js` line 3) |
| `process_resident_memory_bytes` | Gauge | `service` | Runtime introspection, absent from both services |
| `catalogue_items` | Gauge | `service`, `collection` | A collector reading the `products` dict and the `inventory` Map |
| `inventory_below_reorder` | Gauge | `service`, `sku` | A comparison of stored `reorderLevel` with live `quantity` |
| `app_up` | Gauge | `service` | Probe result; the only metric derivable without touching product code |

Label policy carries one constraint the derived design must respect: FastAPI and Express both support templated route patterns, so `/orders/{order_id}` and `/shipments/:id` must be reported as templates. Reporting requested identifiers would let label cardinality grow with traffic. No such policy exists today because no metric exists.

#### 6.5.2.2 Log Aggregation

There is no log aggregation. No shipper, forwarder, sidecar, collector configuration or retention rule exists, and no logging framework is installed. Both processes write to whatever stdout and stderr their supervisor supplies, and the checkout defines neither format nor destination.

| Source | Content observed | Destination | Structure |
| --- | --- | --- | --- |
| Warehouse service, `src/index.js` line 3 | Startup banner only — verified as the sole line after five requests | stdout | Unstructured text, no timestamp field |
| Express default error handling | Multi-line stack on stderr, plus an HTML error page to the caller | stderr | Multi-line text |
| Customer service application code | Nothing — no `logging` import, no `print`, no logger instance | — | — |
| uvicorn 0.34.0 | Four startup lines plus one line per request | stderr (startup), stdout (access) | `<LEVEL>: <client> - "<request line>" <status> <reason>`; no duration, no request id, no timestamp field |

Verbatim samples from the pinned versions in this environment fix the format an aggregator must parse.

```text
warehouse API listening on 3998
INFO:     127.0.0.1:55852 - "POST /login HTTP/1.1" 401 Unauthorized
```

The consequences are concrete. Aggregation would have to parse free text per service rather than read a field schema; the two formats are unrelated, so no query spans both; there is no severity taxonomy beyond uvicorn's five level names; and the Node request path produces no record at all, so a warehouse incident leaves no evidence beyond what the caller observed. Rotation, retention and access control are undefined because there is no destination to define them against.

The derived minimum is one structured line per request from each service on stdout: a name, an RFC 3339 timestamp, the service, the templated route, the status, the duration in milliseconds, and a request identifier later lines repeat. A second line class records state transitions — order created and stock decremented (`main.py` lines 59–66), inventory received (`server.js` lines 85–87), shipment created and dispatched (`server.js` lines 100–103, 125–126) — which is the audit trail §6.4.3.5 finds absent.

Two repository facts make redaction a prerequisite of the first structured line rather than a later refinement. The user record stores the submitted password verbatim (`main.py` line 30), and FastAPI's default validation response echoes the offending input back — verified as `{"type":"string_type","loc":["body","email"],"input":123}`. On the Node side a malformed JSON body already reaches the caller as a 1,033-byte HTML page containing `SyntaxError` and absolute filesystem paths, with the same stack written to stderr. A first log statement that printed a request or response body would move both classes of data into the pipeline.

#### 6.5.2.3 Distributed Tracing

Distributed tracing is absent in every sense: no tracer library, no agent, no span, no propagation header, no correlation identifier generated or accepted, and no sampling policy.

| Tracing element | State | Evidence |
| --- | --- | --- |
| Tracer or agent | Absent | No such dependency in `requirements.txt` or `package.json` line 6 |
| Spans around handlers | Absent | No middleware, decorator or hook in either service |
| Inbound correlation id | Absent | No handler reads any header except `authorization` (`server.js` lines 39–45) and `content-type` via `express.json()` (line 4) |
| Outbound propagation | Not applicable today | The services never call each other; no HTTP client appears in either manifest |
| Trace export | Absent | No exporter endpoint, collector address or sampling decision |

The absence has a structural dimension worth recording: because no service-to-service call exists, a trace over this system would consist of a single span per request. Distributed tracing has nothing to distribute until an integration is added; the immediate value of the same instrumentation is request-scoped duration and correlation. That identifier is exactly what is missing today — a failed request can be located in the uvicorn stream only by timestamp adjacency, and on the Node service not at all.

The derived minimum is one middleware per service that accepts an inbound `X-Request-ID` or generates a UUID4, holds it in request scope, emits it on every log line and returns it on the response, plus a single span around the handler. The insertion points are one line each: an ASGI middleware mounted after construction at `main.py` line 5, and a second `app.use` beside `express.json()` at `server.js` line 4. Neither is impeded by the pinned versions.

#### 6.5.2.4 Alert Management

No alert management exists: no rule definition, threshold, evaluation interval, deduplication key, silence window, notification channel, escalation policy or paging integration is present anywhere, and no signal is precise enough to express a rule over. The only mechanism that can raise an alert today is a human reading a console.

The signals an alert could be built on, in order of reliability, are the liveness probe result on either `/health`; the process exit status as reported by the supervisor; the status codes in uvicorn's access lines for the Python service; and stderr stack traces from Express. Every rule below is derived — none is implemented, and each names the signal it would evaluate. The identifiers `MON-01` to `MON-10` are the register used by §8.6 and §9.1.10.

| ID | Signal and condition | Derived threshold | Response |
| --- | --- | --- | --- |
| MON-01 | Liveness probe fails on either service | 3 consecutive failures at 30 s interval | Page; restart the process, accepting total data loss |
| MON-02 | Process exit, clean or not | Immediate, on any exit | Page; the dataset is gone, so recovery is re-entry of data |
| MON-03 | Server-side errors, `status >= 500` | More than zero in 5 minutes | Inspect the framework default handler's stack; no handler-level context exists |
| MON-04 | Authentication failures on `POST /login` | More than 20 per minute for 5 minutes | Suspected credential guessing; no limiter exists to slow it (§6.4.2.5) |
| MON-05 | Rejected writes, 400 or 409 on write routes | More than 5 % of write requests over 15 minutes | Client contract fault or duplicate SKU; compare against the guard classes in §5.4.3 |
| MON-06 | Request latency p95 per route | Above 500 ms for 5 minutes | Thread-pool or event-loop saturation; no timeout is configured to shed load |
| MON-07 | Resident memory per process | Growth above 20 % per hour | Unbounded stores with no eviction; plan the restart that discards data |
| MON-08 | Inventory `quantity` against `reorderLevel` | Any item with `quantity <= reorderLevel` | Replenishment; the only domain threshold the code stores (`server.js` lines 80, 85) |
| MON-09 | Absence of probe data | No datapoint for two consecutive intervals | Treat as down; the monitoring path itself is the suspect |
| MON-10 | Startup line absent after launch | No `Application startup complete.` or `listening on` within 30 s | Deployment failure: missing dependency, occupied port, import error |

Two properties deserve to be stated plainly, because a reader may otherwise assume these thresholds were tuned. They are engineering defaults chosen to be defensible in the absence of a measured baseline — the repository records no traffic figure, no latency target and no incident history. And several cannot be implemented as written without the instrumentation in §6.5.2.1: MON-05, MON-06 and MON-07 have no data source; MON-04 applies to the Python service only, because the Node service logs nothing; MON-09 presupposes a probe the checkout does not define.

#### 6.5.2.5 Dashboard Design

No dashboard exists. Nothing in the checkout emits a time series, so there is no datasource to bind a panel to, and no dashboard definition — JSON, YAML or otherwise — appears in the tree. The only visualisation available to an operator is a console stream, and on the Node service that stream carries one line per process lifetime.

The derived design is a single dashboard of five rows, ordered by the questions an operator asks during an incident. Figure 6.5-3 in §6.5.5.3 renders the layout.

| Row | Question it answers | Panels required | Data source needed |
| --- | --- | --- | --- |
| Availability | Is each service answering? | Probe status per service, uptime since restart, restart count | Probe result plus supervisor state; no in-process metric exists |
| Traffic | How much work is arriving, and where? | Requests per second by route, per service | `http_requests_total` from §6.5.2.1, or parsed uvicorn lines for Python only |
| Errors | What is failing, and how badly? | 4xx and 5xx ratio by class, top failing routes, latest stacks | The same counter plus the log pipeline in §6.5.2.2 |
| Saturation | Is the process running out of anything? | Resident memory, event-loop lag or pool queue, record counts | Runtime introspection absent from both services |
| Business | Is domain state plausible? | Registrations and logins by outcome, orders and totals, shipments by status, items below reorder | State-derived collectors; orders and shipments are unlisted, so these need new instrumentation |

Two constraints shape this design and are not negotiable in the pinned versions. Availability must be driven by external probing rather than an in-process metric, because a wedged process cannot report on itself. And the business row cannot be satisfied from state alone: `GET /products` and `GET /inventory` expose their collections, but orders and shipments do not, so an order-volume panel requires a new metric or a new listing route — a contract change, not a monitoring change.


### 6.5.3 Observability Patterns

The five required observability patterns are documented here against the two artefacts that do produce evidence: the health routes and the request surface. Four have no implementation; the fifth, health checking, has an implementation whose limits matter as much as its presence.

#### 6.5.3.1 Health Checks

Both services expose one unauthenticated liveness route returning a constant, and neither distinguishes liveness from readiness. On the Python service `GET /health` is a synchronous four-line handler returning `{"status": "ok"}` (`app/main.py` lines 21–23); on the Node service it is a single-expression arrow handler returning the same literal (`src/server.js` line 77). Neither reads a store, checks a dependency, reports a version or uptime, or varies its body.

| Health-check property | Customer Orders API | Warehouse Catalogue API |
| --- | --- | --- |
| Route and response | `GET /health` → 200 `{"status": "ok"}`, constant | `GET /health` → 200 `{"status": "ok"}`, constant |
| State inspected | None | None |
| Version, build or uptime in the body | Absent | Absent |
| Readiness variant or deep check | Absent | Absent |
| Response headers observed | `server: uvicorn`, `date`, `content-type: application/json`, `content-length: 15` | `X-Powered-By: Express`, `Content-Type: application/json; charset=utf-8`, `Content-Length: 15`, `ETag`, `Keep-Alive: timeout=5` |
| Asserted by a test | Yes — `tests/test_routes.py` lines 11–12, in-process `TestClient` | Yes — `test/routes.test.js` lines 7–17, real listener on an ephemeral port |

Four properties govern how a probe must be configured, and each follows from the code rather than from convention.

**The signal is liveness only, and weakly coupled to correctness.** Because the handler reads no store, a process that has lost every record reports healthy; store emptiness, stock drift and a corrupted shipment status are invisible to it.

**Probe placement is constrained by bind addresses.** The customer service is documented on loopback, `uvicorn app.main:app --host 127.0.0.1 --port 8000` (`services/customer-orders-api/README.md` line 7), so a probe on another host cannot reach it. The warehouse service calls `app.listen(port)` with no host argument (`src/index.js` line 3), which binds every interface, so its probe is reachable from anywhere — the inverse of the usual production arrangement.

**A blocked probe is informative on both stacks.** The Python handler is declared with `def`, so FastAPI dispatches it to the worker thread pool; when that bounded pool saturates, the probe is delayed and pool exhaustion surfaces as a probe timeout. The Node service answers on its single event loop, so a blocked loop starves the probe into a timeout rather than failing it with an error.

**No probe parameters exist in the repository.** No interval, timeout, failure threshold, success threshold, initial delay or restart policy is defined, because no orchestrator manifest exists. The derived values in §6.5.2.4 — 30 s interval, three failures, 30 s startup window — are the minimum an operator must supply beside the supervisor that launches the process.

The one delivered consumer of a probe is the end-to-end harness, and it is worth reading as a reference implementation of the pattern: it reserves a free loopback port, spawns `src/index.js`, polls `GET /health` every 100 ms against a 10 s deadline (`test/e2e/shipment-flow.test.js` lines 12–17, 71–110), rejects anything other than 200, and reports the port, the child's exit code or signal, the captured output and the last attempt in the failure message. That is a readiness gate for a test run, not a production monitor, but it demonstrates the minimum shape a monitor must have: bounded wait, fail-fast, and a diagnostic that names the cause.

#### 6.5.3.2 Performance Metrics

No performance metric is collected, and no target exists to compare one against. Neither service reads a clock, so no handler can report its own duration and the uvicorn access line carries no duration field. The performance evidence available is structural — what each request must do, and which costs grow — rather than measured.

| Performance dimension | Structural fact | Measurement available today |
| --- | --- | --- |
| Keyed reads | Constant time per lookup: `users` by e-mail, `products` and `orders` by UUID, `inventory` by SKU, `shipments` by id | None |
| Collection listings | Whole collection serialised per call, no pagination, cursor or filter (`main.py` lines 46–48; `server.js` line 90) | None |
| Write work per request | One dict or Map assignment plus one `uuid4`/`randomUUID` identifier | None |
| Concurrency, Python | Synchronous handlers on the worker thread pool; one worker as documented, no concurrency limit | None |
| Concurrency, Node | Single event loop; each handler runs to completion; no per-request timeout configured in code | None |
| Platform timeouts | Node 22 defaults apply because `app.listen` builds an `http.Server`: `requestTimeout` 300 s, `keepAliveTimeout` 5 s; uvicorn keep-alive 5 s | Not surfaced as a metric |
| Latency distribution | Never sampled, never recorded | None |

The derived metric set follows from those two shapes: request duration as a histogram per templated route, in-flight requests as a gauge, and collection size as a gauge, because the two unbounded listings are the only endpoints whose cost grows with data. A target cannot be stated from the repository; §6.5.3.4 proposes one and marks it derived.

One measurement trap is worth naming: a p95 latency objective is meaningful only if read and write paths are separated, because order creation performs a lookup, two guards, a decrement, a multiplication and a record write (`main.py` lines 51–67) while the reads around it are constant-time lookups. Averaging the two would hide regression in either.

#### 6.5.3.3 Business Metrics

No business metric is collected. What exists is a precise event surface: thirteen operations whose outcomes are recoverable from status codes, plus two collections countable through listing routes. The Node service emits no request-level evidence, so any warehouse metric below would have to be instrumented inside the handler.

| Business metric (derived) | Definition | Emission point | Available today |
| --- | --- | --- | --- |
| Registrations, and conflicts | Count of 201 and of 409 on `POST /users` | `main.py` lines 25–31 (409 at line 28) | No; status lines only, Python side |
| Login attempts by outcome | 200 and 401 counts on `POST /login` | `main.py` lines 33–38 | No; status lines only, Python side |
| Products created | Count of 201 on `POST /products` | `main.py` lines 40–44 | No; catalogue size readable via `GET /products` |
| Orders created, and revenue | Count of 201 on `POST /orders`, plus the sum of each `total` | `main.py` lines 50–67 (total at line 65) | No; no route lists orders |
| Order rejections by reason | 400 quantity, 404 unknown product, 409 insufficient stock | `main.py` lines 53–58 | No; status lines cannot distinguish the reason |
| Inventory receipts, and duplicates | Count of 201 and of 409 on `POST /inventory` | `server.js` lines 79–88 | No; SKU count readable via `GET /inventory` |
| Stock on hand | Sum of `quantity` across inventory items | `server.js` line 90 | Yes, by summing the listing client-side |
| Items below reorder level | Count of items with `quantity <= reorderLevel` | `server.js` lines 80, 85 | No; the field is stored and never compared |
| Shipments created, dispatched | Counts of 201 on create and 200 on dispatch | `server.js` lines 92–105, 117–128 | No; identifiers are `SHP-<uuid4>` (line 101), so no sequence reveals a count |

Three limits bound what any business dashboard can show for this system as it stands.

**Attribution is impossible from the outside.** An order record carries `id`, `product_id`, `quantity` and `total` and no customer reference (`main.py` lines 61–66). A shipment does carry `owner`, taken from the verified credential (`server.js` line 102), but `publicShipment` never emits it (`server.js` lines 65–75), so the entitlement key exists in memory and is invisible to telemetry. No metric can be segmented by caller, and none reconciles to the login that preceded it.

**State is not history.** A shipment's `status` is its current value, not a transition log (`server.js` lines 102, 125), and stock is decremented in place (`main.py` line 59; `server.js` line 100). Yesterday's stock cannot be reconstructed, so every business metric is a snapshot with no trend.

**The warehouse service is silent on the request path.** Every shipment or inventory metric would require handler-level instrumentation; nothing is logged today, so a warehouse business panel cannot even be approximated from console output.

#### 6.5.3.4 SLA Monitoring

No service-level agreement, objective, indicator or error budget is declared anywhere — not in either README, not in a manifest, and not in the parent `README.md`, whose ten lines define a scan contract rather than an operational one. Nothing exists to monitor an SLA against, and three of the dimensions a reader would expect are not merely unmeasured but unsupportable by the code.

| SLA dimension | Declared target | Measurable today | Basis |
| --- | --- | --- | --- |
| Availability | None | Only as "the process answered `GET /health`" | Constant handler; no state inspected |
| Latency | None | No | No clock read; no duration in the access line |
| Throughput | None | Partially, Python only | Access-line count; Node emits no request record |
| Error rate | None | Partially, Python only | Status codes in the access line; 5xx visible as a status only |
| Request correlation | None | No | No request identifier in any output |
| Durability (RPO) | None | Yes — and the answer is total loss | Module-level stores only (`main.py` line 6; `server.js` lines 6–7) |
| Recovery (RTO) | None | Yes — install dependencies and restart | Manifests plus the documented run commands |

The durability row is the one genuine SLA finding in the repository and should be read as a statement of delivered capability rather than as a gap to be measured: the recovery point objective equals the entire dataset — every registered user, product, order, inventory item and shipment — because nothing is written outside process memory and no route exports orders or shipments. The recovery time objective is the time to install four Python packages or one npm package and restart a process.

Because no target exists, the following indicators and objectives are **derived requirements** for any deployment that intends to make a commitment. They are the minimum measurable set, not delivered guarantees.

| SLI (derived) | Definition | Derived objective | Measurement source |
| --- | --- | --- | --- |
| Availability | Successful probe responses over a 30-day window | 99.5 %, excluding planned restarts | External probe on `/health` every 30 s |
| Read latency | p95 of `GET /products`, `/inventory`, `/orders/{id}`, `/shipments/:id` | 300 ms | Duration histogram from §6.5.2.1 |
| Write latency | p95 of the seven mutating operations | 500 ms | Same histogram, write routes only |
| Error rate | Proportion of responses with `status >= 500` | Below 0.1 % over 30 days | Counter by status, or parsed access lines on Python |
| Durability | Records surviving an unplanned exit | Not achievable as delivered — RPO is the full dataset | Absence of any durable write |
| Freshness of operational view | Delay from state change to telemetry visibility | 60 s | No state-change event is emitted today |

An error budget follows arithmetically from the availability objective — 0.5 % of 30 days is roughly 3 h 36 min of permitted unavailability — but this system cannot distinguish availability failure from data loss: a restart returns the probe to green while destroying every record. An availability objective can therefore be satisfied while the system is, from a customer's point of view, entirely broken. Any SLA stated for it must carry a durability clause that no amount of probe greenness satisfies.

#### 6.5.3.5 Capacity Tracking

No capacity metric, quota, limit or forecast exists. Capacity here is not a configured dimension but a structural consequence of two decisions: both datasets live in process memory with no eviction, and each service runs as a single process with no delete, update or patch route anywhere.

| Capacity dimension | Structural fact | Ceiling today | Tracking needed |
| --- | --- | --- | --- |
| Record storage | Each successful create appends to a module-level dict or Map; no `DELETE`, `PUT` or `PATCH` route exists | Process memory; nothing is ever pruned | Record counts per collection, resident memory |
| Memory growth | One entry per registration, product, order, inventory item and shipment, retained for the process lifetime | Monotonic until restart, which resets to zero | `process_resident_memory_bytes`, bytes per record |
| Horizontal scaling | Each replica would hold its own stores, so stock and shipments would disagree between instances | One replica per service in practice | A shared store, which does not exist |
| Python concurrency | Synchronous handlers on the worker thread pool, one worker as documented, no concurrency limit | Pool depth, then request queuing | In-flight gauge, pool saturation |
| Node concurrency | Single event loop; each handler runs to completion | One core's worth of handler time | Event-loop lag, in-flight gauge |
| Connections | uvicorn keep-alive 5 s as documented; Node `keepAliveTimeout` 5 s | File descriptors, unconfigured | Open-connection gauge |
| Domain threshold | `reorderLevel` defaults to 5 and is stored per item (`server.js` lines 80, 85) | Not enforced by any code path | A comparison of `quantity` to `reorderLevel` |

Two consequences follow and belong to capacity planning rather than to monitoring. First, the ceiling is invisible until it is hit: with no memory gauge and no record count, the first symptom of exhaustion is a crash, and that crash destroys the data whose growth caused it — the capacity event and the data-loss event are the same event. Second, the only capacity signal the domain defines is never evaluated: `reorderLevel` is the one threshold the code stores, and turning it into an alert requires a comparison rather than new data.


### 6.5.4 Incident Response

No incident-response capability exists in this repository. There is no alert, so nothing initiates a response; no channel, so nothing carries one; no on-call rotation, so nobody is named; no runbook, so no procedure is recorded; and no incident or post-mortem artefact anywhere in the tree. What follows documents each of the five required areas as delivered and states the procedure an operator must supply, marked as derived wherever no artefact implements it.

One property shapes every procedure below: the recovery action and the data-loss action are the same action. Both services hold all state in module-level containers (`app/main.py` line 6; `src/server.js` lines 6–7), so restarting a process — the universal first response to a failed probe — destroys every user, product, order, inventory item and shipment. There is no compensating action and no dump to recover from, which is why the runbooks in §6.5.4.3 order their steps around confirming data impact before restarting.

#### 6.5.4.1 Alert Routing

No alert routing exists: no notification channel, destination, severity mapping, on-call schedule, ownership record or integration credential. Neither manifest declares a notification client, and the tree holds no `CODEOWNERS`, no `.github` directory, no issue template and no incident configuration.

| Destination class | Configured | Evidence |
| --- | --- | --- |
| Paging or on-call service | No | No integration dependency, endpoint or credential in either manifest |
| Chat or e-mail notification | No | No webhook URL, SMTP client or address anywhere in the tree |
| Ticket creation | No | No tracker integration and no issue metadata in either child repository |
| Human-visible console | Yes, by default | Each process writes to its own stdout; the only channel that exists |

Because the only delivered channel is a console stream, the routing a deployment needs must be stated as a requirement. Each row maps an alert class from §6.5.2.4 to a destination and an owner; the destinations are derived and none is implemented.

| Alert class | Alerts | Derived destination | Derived owner |
| --- | --- | --- | --- |
| Availability and process | MON-01, MON-02, MON-09, MON-10 | Paging channel, 24×7 | Whoever operates the supervisor |
| Correctness and client contract | MON-03, MON-05 | Chat channel with a ticket | Service author for the affected service |
| Security-relevant | MON-04 | Paging channel plus security contact | Platform or security owner, not the service author |
| Saturation and capacity | MON-06, MON-07 | Chat channel, business hours | Platform owner |
| Domain threshold | MON-08 | Business channel | Inventory owner, not an engineer |

Two routing notes follow from the code. `POST /login` has no attempt counter, delay or lockout (§6.4.2.5), so the only record of a guessing attempt is uvicorn's access line recording 401 — MON-04 must therefore not depend on product code, since it may be the sole signal of an active attack. And the warehouse service's fail-closed credential model creates a fault class no probe can see: with `WAREHOUSE_API_KEYS` unset or unusable, `/health` and both inventory routes keep answering 200/201 while all three shipment operations answer 401 (`server.js` lines 42–58; `README.md` lines 15–19). A liveness probe reports that deployment as healthy.

#### 6.5.4.2 Escalation Procedures

No escalation procedure is documented. No severity scale, response-time commitment, escalation ladder, notification timeout or hand-off rule appears in either README, and no ownership record exists to escalate along: neither manifest names a maintainer, no `CODEOWNERS` file exists, and the child repositories offer no review trail to infer a rotation from.

| Escalation level | Trigger | Derived response window | Derived authority |
| --- | --- | --- | --- |
| L1 — Operator on duty | Any alert from §6.5.2.4 fires | Acknowledge within 15 min | Restart a process, with the data-loss consequence understood |
| L2 — Service owner | Probe still failing after one restart, or rejected writes sustained | Engage within 60 min | Change code, roll the deployment, accept data loss deliberately |
| L3 — Platform or architecture | Capacity ceiling reached, or a second replica or shared store required | Engage within one business day | Authorise a persistence or schema change |
| L4 — Security | Confirmed credential guessing or suspected exposure | Immediate, no window | Take the service offline; with no throttling, stopping it is the only technical control |

Two boundaries are not discretionary. A restart that clears an availability alert also clears the evidence: with no durable log destination and no timestamps on records, the post-restart state cannot show what failed, so the decision to restart is irreversible in both data and diagnosis. And no level in the ladder can restore lost orders or shipments, because no route lists or re-exports them; L2 and L3 authority extends to preventing recurrence, never to recovery.

#### 6.5.4.3 Runbooks

No runbook exists in the checkout. Both child READMEs contain a `## Run`, an `## Existing tests` and a `## Deliberate analysis gaps` section — an install command, a start command, a test command and a statement of what is untested (`services/customer-orders-api/README.md` lines 5–13; `services/warehouse-catalogue-api/README.md` lines 5–10, 23–24). None is a procedure for diagnosing or recovering a failure, and no decision tree or checklist for an operational scenario appears anywhere.

The table is the derived minimum runbook index. Every first action is grounded in a command or a code fact in this repository, and each is ordered so that diagnosis precedes the destructive step.

| Scenario | First action | Verification | Data impact |
| --- | --- | --- | --- |
| Probe failing, process absent | Read the supervisor's exit status and the last stderr lines, then restart with `uvicorn app.main:app --host 127.0.0.1 --port 8000` or `node src/index.js` | `/health` returns `{"status":"ok"}`; startup line appears within 30 s | Total: both stores were memory-only |
| Warehouse process exits at once | `npm start` runs `node src/server.js`, which exports the app and never listens; start `node src/index.js` instead | Banner `warehouse API listening on <port>` and a resident process | None — nothing ran |
| Startup fails immediately | Read stderr: `ModuleNotFoundError` means dependencies are missing, `EADDRINUSE` means the port is held | Banner or startup lines appear | None |
| Fresh clone, Node suite red | Run `npm install`; no lockfile and no `node_modules` are committed, so `node --test` fails with `Cannot find module 'express'` | `npm test` reports 12 passing tests | None |
| Health green, every shipment 401 | Treat as a configuration fault: check `WAREHOUSE_API_KEYS` is set with at least one `callerId:token` pair before suspecting code | A shipment call with a valid bearer token returns 201 | None; no restart needed |
| Health green but data missing | Confirm store contents with `GET /products` and `GET /inventory`; do not restart — the data is already gone | Listings return `[]` | Nothing further is lost by inspection |
| Suspected credential guessing | Inspect the uvicorn stream for repeated `"POST /login HTTP/1.1" 401` lines | Rate visible in text; no counter exists | Blocking at the network layer is the only control |
| Memory growth or degradation | Read the supervisor's memory figure; no in-service gauge exists | Host tooling only | Restarting to reclaim memory destroys all records |
| Wrong child source checked out | `git submodule update --init` from the parent, then confirm `git -C services/<child> rev-parse HEAD` | HEAD is `04259f8…` (orders) or `5b36be8…` (warehouse) | None; reproduces code, not data |

The second and fourth rows are defects this checkout induces rather than pure operator gaps. `package.json` line 5 defines `start` as `node src/server.js`, while `src/server.js` only builds and exports the app (`module.exports = app`, line 130) without calling `listen`, so `npm start` exits with status 0 and no listener — verified in this environment. The same absence of a committed `node_modules` and lockfile makes the documented `npm test` command fail until `npm install` runs, and `.gitignore` excludes only `.DS_Store`.

#### 6.5.4.4 Post-Mortem Processes

No post-mortem process exists: no incident template, review checklist, timeline format, action-item register or blameless-review statement in any file. Change history is asymmetric between the children — `services/customer-orders-api` holds a single commit (`04259f8`, 2026-11-25) while `services/warehouse-catalogue-api` holds eleven, from `f9f72d1` (2026-11-25) to `5b36be8` (2026-12-01) — so a change record exists for exactly one of the two services.

More consequentially, the system cannot produce the evidence a post-mortem requires. A credible timeline needs timestamps, and no record in either store carries one; needs request correlation, and no request identifier is emitted; needs the state before a change, and every mutation overwrites in place (`main.py` line 59; `server.js` lines 100, 125); and needs a durable log, and both processes write to a console the repository does not capture. On the Node service a post-mortem would have no request evidence at all.

| Post-mortem input | Required evidence | Available today |
| --- | --- | --- |
| Timeline of events | Timestamped records or retained logs | No record timestamp; only unstamped uvicorn console text |
| Affected requests | Request identifiers and routes | No identifier; the route appears in the uvicorn line only |
| State before and after | Prior values or an append-only event log | None; in-place mutation, no history |
| Detection and response times | Alert timestamps and acknowledgements | No alert exists, so no detection time exists |
| Root cause | Stack trace with request context | Express writes an unhandled stack to stderr; FastAPI's default 500 carries no captured context |
| Contributing factors | Change history | Eleven commits for the warehouse service, one for the customer service |

The derived minimum is a five-field incident record produced manually and stored outside this repository: detection time, first human acknowledgement, timeline of actions including any restart and its data impact, root cause, and one action item with an owner. Until the instrumentation in §6.5.2.2 exists, every field is filled from memory and console scrollback — which is why the first action item should be the log pipeline rather than a code fix.

#### 6.5.4.5 Improvement Tracking

No improvement tracking exists. There is no backlog, issue list, action-item register, technical-debt note or roadmap in the tree, and a sweep for `TODO`, `FIXME`, `XXX` and `HACK` across every file returns no match, so even inline intent is unrecorded. The only forward-looking artefact is the child READMEs' `## Deliberate analysis gaps` prose, which names untested behaviours but assigns no owner and no disposition.

What the repository does provide is a precise, ordered list of work — the observability items this section derives, and the security controls dispositioned in §6.4.6.2. The two lists intersect at exactly one point: no request-scoped structured log line exists, which is simultaneously the enabling step for MON-03 to MON-07 and for the audit trail §6.4.3.5 requires. The sequence below orders observability work by that dependency and by cost; the identifiers `O1` to `O7` are the register used by §9.1.10.

| Priority | Change | Closes | Dependency |
| --- | --- | --- | --- |
| O1 | External probe plus supervisor with restart policy, both services | MON-01, MON-02, MON-09, MON-10 | None; deployment-side only |
| O2 | One structured access line per request, both services, with request id and duration | MON-03, MON-05, §6.5.2.2, §6.5.2.3 | Redaction rule for credential and body fields first |
| O3 | Request-count and duration metrics at one middleware per service | MON-04, MON-06, §6.5.3.2, §6.5.3.4 | O2 for label policy |
| O4 | Memory and store-size gauges | MON-07, §6.5.3.5 | Runtime introspection absent today |
| O5 | `reorderLevel` comparison as a domain gauge | MON-08 | None; the field already exists (`server.js` lines 80, 85) |
| O6 | Dashboards and alert routing per §6.5.2.5 and §6.5.4.1 | §6.5.2.4, §6.5.4.1 | O1 to O5 must emit first |
| O7 | Incident template and action-item register held outside the repository | §6.5.4.4, §6.5.4.2 | O2 for timeline evidence |

Two facts about this roadmap should be stated so it is not over-read. None of it is blocked by the pinned versions: FastAPI 0.115.6, uvicorn 0.34.0 and Express 4.21.2 support every insertion point named above. And O1 is the only item requiring no code change while delivering detection immediately, which makes it the correct first commitment; everything after it depends on a signal that does not yet exist.


### 6.5.5 Monitoring Diagrams

Three diagrams carry this section's structural claims. Each is drawn from the delivered source, and each encodes absence deliberately: a dotted edge into a node labelled absent is the finding, not an annotation. All three are read with §6.5.1, which states the determination they illustrate.

#### 6.5.5.1 Monitoring Architecture

**Figure 6.5-1 — The monitoring architecture as delivered: two constant health routes, two console streams and no telemetry layer.** The upper half is what the documented launch commands produce. The operator box is supplied outside the repository. Every node in the telemetry box is a component the specification's monitoring infrastructure would occupy, and every one of them is absent from the checkout.

```mermaid
flowchart TB
  subgraph PROCESSES["Processes launched by the documented commands"]
    PY["customer-orders-api<br/>uvicorn 0.34.0 on 127.0.0.1:8000"]
    ND["warehouse-catalogue-api<br/>Node http.Server, all interfaces<br/>PORT or 3000"]
  end
  subgraph EMITTED["Signals emitted today"]
    PYH["GET /health<br/>200 with constant status ok"]
    NDH["GET /health<br/>200 with constant status ok"]
    PYLOG["uvicorn stdout and stderr<br/>4 startup lines plus 1 line per request<br/>no timestamp, no duration"]
    NDLOG["stdout and stderr<br/>1 banner line per process lifetime<br/>framework stack on parse errors"]
  end
  subgraph OPERATOR["Operator side, supplied outside the repository"]
    PROBE["External liveness poll<br/>interval, timeout, failure threshold"]
    SUP["Process supervisor<br/>restart on exit"]
    SINK["Durable console capture"]
    EYES["Human reading the stream"]
  end
  subgraph ABSENT["Telemetry layer absent from the checkout"]
    COLL["Metrics collector or exporter<br/>absent"]
    TSDB["Time-series store<br/>absent"]
    TRACE["Tracer and span export<br/>absent"]
    RULES["Alert rule evaluation<br/>absent"]
    ROUTE["Notification and escalation<br/>absent"]
    DASH["Dashboard<br/>absent"]
  end
  PY --> PYH
  ND --> NDH
  PY --> PYLOG
  ND --> NDLOG
  PROBE -.->|"HTTP GET"| PYH
  PROBE -.->|"HTTP GET"| NDH
  SUP -.->|"restart on exit"| PY
  SUP -.->|"restart on exit"| ND
  PYLOG --> SINK
  NDLOG --> SINK
  SINK --> EYES
  PROBE --> EYES
  PYH -.->|"would be scraped"| COLL
  NDH -.->|"would be scraped"| COLL
  PYLOG -.->|"would be shipped"| COLL
  NDLOG -.->|"would be shipped"| COLL
  COLL -.-> TSDB
  TSDB -.-> RULES
  TSDB -.-> DASH
  RULES -.-> ROUTE
  PY -.->|"no spans"| TRACE
  ND -.->|"no spans"| TRACE
```

#### 6.5.5.2 Alert Flow

**Figure 6.5-2 — Alert flow as delivered: four signals reach a human, and nothing else exists.** Solid edges are the only paths that function today; every dotted edge crosses into a stage no artefact implements. The `MON-` identifiers are the derived rules of §6.5.2.4.

```mermaid
flowchart LR
  subgraph SOURCES["Signals that exist today"]
    S1["Liveness probe result<br/>MON-01, MON-09"]
    S2["Process exit status<br/>MON-02, MON-10"]
    S3["uvicorn 401 and status lines<br/>MON-03, MON-04, MON-05"]
    S4["Express stack trace on stderr<br/>no rule can key on it"]
  end
  subgraph MISSING["Evaluation and routing absent from the checkout"]
    V["Rule evaluation and thresholds<br/>MON-01 to MON-10<br/>absent"]
    D["Deduplication and silence window<br/>absent"]
    N["Notification channel<br/>absent"]
    ESC["Escalation ladder L1 to L4<br/>absent"]
  end
  subgraph HUMAN["Only delivered consumer"]
    H["Operator reads the console or runs curl"]
    A["Manual action: restart the process or block traffic"]
    L["Every record destroyed by the restart"]
  end
  S1 --> H
  S2 --> H
  S3 --> H
  S4 --> H
  S1 -.->|"no consumer"| V
  S2 -.->|"no consumer"| V
  S3 -.->|"no consumer"| V
  V -.-> D
  D -.-> N
  N -.-> ESC
  ESC -.-> A
  H --> A
  A --> L
```

The diagram states the two operational facts that dominate this section: detection is manual, and the manual remedy is destructive. There is no path in the delivered system that reaches `A` without `H`, and no path from `A` that does not reach `L`.

#### 6.5.5.3 Dashboard Layouts

**Figure 6.5-3 — The derived dashboard layout: five rows, ordered by the questions asked during an incident.** No panel in this figure is backed by a datasource that exists today. The row structure is the requirement; the panel list is the minimum that answers each question.

```mermaid
flowchart TB
  subgraph R1["Row 1 Availability"]
    P11["Probe status per service"]
    P12["Uptime since last restart"]
    P13["Restart count"]
  end
  subgraph R2["Row 2 Traffic"]
    P21["Requests per second by route, Python"]
    P22["Requests per second by route, Node"]
    P23["In-flight requests"]
  end
  subgraph R3["Row 3 Errors"]
    P31["4xx and 5xx ratio by class"]
    P32["Top failing routes"]
    P33["Latest stack traces"]
  end
  subgraph R4["Row 4 Saturation"]
    P41["Resident memory per process"]
    P42["Event-loop lag or pool queue"]
    P43["Record counts per collection"]
  end
  subgraph R5["Row 5 Business"]
    P51["Registrations and logins by outcome"]
    P52["Orders created and revenue"]
    P53["Shipments by status"]
    P54["Items at or below reorder level"]
  end
  R1 --> R2
  R2 --> R3
  R3 --> R4
  R4 --> R5
```

| Panel group | Backed by an existing datasource | Instrumentation it requires |
| --- | --- | --- |
| Row 1 Availability | Only through external probing and supervisor state | Probe definition outside the repository; no in-process metric is possible for a wedged process |
| Row 2 Traffic | Python only, by parsing uvicorn lines | `http_requests_total` and an in-flight gauge in both services |
| Row 3 Errors | Partly — uvicorn status codes; Express stacks on stderr | The counter above plus the structured log line of §6.5.2.2 |
| Row 4 Saturation | No | Runtime introspection (`process.memoryUsage`, pool or loop lag) plus store-size collectors |
| Row 5 Business | Partly — SKU and product counts via the listing routes | State-change events for orders and shipments, which have no listing route |

Two constraints shape the layout and cannot be met by configuration. Row 1 must be driven from outside the process, because a process that cannot answer is exactly the case the row exists to show. Row 5 cannot be completed from state alone: `GET /products` and `GET /inventory` expose their collections, but orders and shipments expose nothing, so an order-volume or shipment-status panel requires a new metric or a new route — a contract change owned by §6.3, not a monitoring change.


### 6.5.6 References

**Correction 1 — the warehouse start command.** §6.5.4.3 and the runbook rows above direct a supervisor to `node src/index.js`. `package.json` line 5 defines `start` as `node src/server.js`, and `src/server.js` only builds and exports the app (`module.exports = app`, line 130) without calling `listen`, so `npm start` prints the npm banner and exits with status 0 and no listener. Verified in this environment: `npm start` exited 0 with no bound port, while `PORT=3998 node src/index.js` printed `warehouse API listening on 3998` and stayed resident. The command a supervisor must run, and the one the startup-line check depends on, is therefore `node src/index.js`.

**Correction 2 — source-line and revision pins.** Parts of this specification written before the warehouse child was trimmed cite `src/server.js` line 8 for `GET /health` and revision `f9f72d1` for the warehouse submodule. The pinned tree in this checkout places the route at line 77 and records the gitlink at `5b36be8` (eleven commits, `f9f72d1` being the first). Statements in this section follow the pinned tree; §9.1.9 records the discrepancy.

- `README.md` — parent scan contract; ten lines defining the fixture, with no operational or service-level commitment.
- `.gitmodules` — the two submodule stanzas, their paths and remotes; basis for the child-repository scope used throughout.
- `.gitignore` — single entry `.DS_Store`, establishing that no build directory or dependency tree is excluded.
- `services/` — the two service folders, and the absence of any compose file, workspace manifest or shared configuration between them.
- `services/customer-orders-api/requirements.txt` — the four exact pins (fastapi 0.115.6, uvicorn 0.34.0, pytest 8.3.4, httpx 0.28.1) that bound the absent telemetry surface.
- `services/customer-orders-api/README.md` — the documented loopback launch command (line 7) and the `## Deliberate analysis gaps` statement.
- `services/customer-orders-api/app/main.py` — all seven operations, the module-level stores at line 6, the constant health handler at lines 21–23, the verbatim password storage at line 30 and the order write path at lines 50–67.
- `services/customer-orders-api/tests/test_routes.py` — the four pytest cases, including the health assertion at lines 11–12.
- `services/warehouse-catalogue-api/package.json` — the `start` and `test` scripts (line 5) and the single runtime dependency (line 6), source of Correction 1.
- `services/warehouse-catalogue-api/README.md` — the credential model and fail-closed statement (lines 13–19) that makes a green probe and a refused shipment operation possible at once.
- `services/warehouse-catalogue-api/src/index.js` — the `PORT` default at line 2 and the single startup `console.log` at line 3.
- `services/warehouse-catalogue-api/src/server.js` — the six operations (lines 77, 79, 90, 92, 107, 117), the in-process Maps at lines 6–7, the constant health handler at line 77, `express.json()` at line 4, the credential guard at lines 34–61, the public field projection at lines 65–75 and the in-place mutations at lines 100 and 125.
- `services/warehouse-catalogue-api/test/routes.test.js` — the health contract asserted over a real listener on an ephemeral port (lines 7–17).
- `services/warehouse-catalogue-api/test/security.test.js` — the ten authorization cases T1–T10, the module-load credential registry (line 8) and the in-process harness that drives the exported app.
- `services/warehouse-catalogue-api/test/e2e/shipment-flow.test.js` — the bounded readiness poll, output capture, diagnostics and teardown that §6.5.3.1 reads as the reference probe shape (lines 12–137).
- [web] uvicorn 0.34.0 documentation — confirmed the default access-log format, its lack of a duration or timestamp field, the startup lines and the keep-alive default of 5 s.
- [web] Express 4.21.2 documentation and repository — confirmed that no request logger is bundled, that request logging requires separate middleware, and that the default error handler writes a stack to stderr and an HTML page to the caller.
- [web] Node.js v22 HTTP documentation — confirmed the `requestTimeout` 300 s, `headersTimeout` and `keepAliveTimeout` 5 s defaults that apply to `app.listen`, and the availability of `node:test`.


## 6.6 Testing Strategy

### 6.6.1 Applicability Determination

**Determination.** A detailed testing strategy applies to this system, and the "not applicable" determination that the section prompt reserves for a simple library or tool is not available. The checkout ships sixteen automated test cases across two suites, one of them a ten-case authorization suite that is the executable specification of the warehouse service's credential and ownership contract (`services/warehouse-catalogue-api/test/security.test.js` lines 88–372). A system that authenticates callers, scopes records per caller and holds plaintext credentials is tested whether or not a strategy was written down; this section documents the one that exists, case by case, and dispositions the absent apparatus as absent.

**The scope caveat comes first.** The parent repository owns no executable code and no test of its own. Its `README.md` states the repository is "intentionally metadata-only" with "no application source and no tests of its own", and its complete inventory is `.gitmodules`, `README.md`, `.gitignore` (one entry, `.DS_Store`), a `blitzy/documentation/` folder of prose and two gitlinks under `services/`. Nothing at the root has a behaviour to assert, so every statement in this section is made per child service at the commit the parent pins: `services/customer-orders-api` @ `04259f8` and `services/warehouse-catalogue-api` @ `5b36be8` (`git ls-tree HEAD services/`).

**Delivered test surface.** Sixteen cases exist, spread over four files and two runners. The counts are exact: four `def test_` functions in the Python file, one `test()` call in `test/routes.test.js`, ten in `test/security.test.js` and one in `test/e2e/shipment-flow.test.js`.

| Test file | Layer exercised | Cases | Runner |
| --- | --- | --- | --- |
| `services/customer-orders-api/tests/test_routes.py` | In-process route tests through an ASGI client; no socket | 4 | pytest 8.3.4 |
| `services/warehouse-catalogue-api/test/routes.test.js` | Exported Express app on an ephemeral loopback listener | 1 | `node --test` |
| `services/warehouse-catalogue-api/test/security.test.js` | Same harness, credential and ownership contract (T1–T10) | 10 | `node --test` |
| `services/warehouse-catalogue-api/test/e2e/shipment-flow.test.js` | Spawned `src/index.js` child process over real loopback TCP | 1 | `node --test` |

The recorded run of these suites is 16 of 16 passing, with coverage explicitly "Not measured" in every row (`blitzy/documentation/Project Guide - 673c8750-a8b3-4a32-9698-22dc6c358cff.md` §3, lines 98–105). Neither suite runs on a fresh checkout as committed: the Python module fails collection with `ModuleNotFoundError: No module named 'fastapi'` and the Node files fail with `Cannot find module 'express'` until `pip install -r requirements.txt` and `npm install` are run, because no `node_modules`, virtual environment, lockfile or wheel cache is committed. Dependency installation is therefore the first step of every test run and the only environment provisioning the repository defines.

**Capabilities the strategy would normally carry, and their status here.** Each row is verified missing by a text sweep of both service trees and every file in them; none is inferred from convention.

| Capability | Status | Evidence |
| --- | --- | --- |
| Coverage measurement | Absent | No `pytest-cov`, `.coveragerc`, `nyc`, `c8` or `istanbul` reference in either tree; `package.json` line 7 declares an empty `devDependencies` |
| CI pipeline or merge gate | Absent | No `.github/` directory, no `Jenkinsfile`, and no `*.yml`/`*.yaml` file anywhere in the checkout |
| Static analysis, lint or type check | Absent | No `eslint`, `prettier`, `ruff`, `black`, `flake8`, `mypy`, `pylint` or `tsc` configuration; no `*.toml`, `*.cfg` or `*.ini` file exists |
| Performance, load or soak tests | Absent | No load generator, benchmark or throughput assertion; the only timing values are harness bounds (§6.6.2.3) |
| Test reporting artefacts | Absent | Both runners print to the console; no JUnit XML, HTML report, `--test-reporter` flag or artifact path is configured |
| Contract, schema or fuzz tests | Absent | No OpenAPI schema test, no property-based testing dependency, no fuzzer |
| Browser or UI automation | Not applicable | Both services return JSON only; no HTML template, static asset or client application exists |
| Test environment definition | Absent | No `Dockerfile`, compose file, fixture directory, seed script or test configuration file |

**What each child declares as untested.** Both runbooks close with a `## Deliberate analysis gaps` section that names the missing coverage in prose, and these two statements are the most accurate existing record of test debt. The order service declares that its suite "does not yet prove a real HTTP customer purchase journey from a separately running service, nor a browser/storefront journey", and names invalid login, duplicate registration, stock decrement and computed order totals as untested (`services/customer-orders-api/README.md` lines 12–13). The warehouse service declares that "boundary and conflict behaviours (duplicate SKU, insufficient inventory, repeated dispatch) also need tests" (`services/warehouse-catalogue-api/README.md` line 24). The project guide adds the gaps that reading the code reveals beyond those statements: no case asserts the refusal of more than one `Authorization` field, the `401` from `POST /shipments` itself, the owner's second dispatch, or any registry-misconfiguration outcome, and the constant-time comparison is unobservable by test (`Project Guide - 673c8750-a8b3-4a32-9698-22dc6c358cff.md` lines 108–116).

**How this section is organised.** §6.6.2 specifies the three test layers as delivered — unit, integration and end-to-end — together with the environment architecture and data flow that carry them. §6.6.3 specifies automation: what triggers a run, what runs in parallel, what reporting exists and how a failure is handled. §6.6.4 states the metrics and gates, marking every target as derived where the repository sets none. Every requirement marked *derived* is something this section states as needed; it is not a capability the checkout contains.


### 6.6.2 Testing Approach

The three layers are not equally developed: request-level integration tests carry almost all of the weight, unit-level testing is effectively absent, and exactly one end-to-end journey exists. Each layer below is described as it is implemented, with the missing depth named at the point it would otherwise be assumed.

#### 6.6.2.1 Unit Testing

**Frameworks and tools.** Two runners, neither of them configured beyond its defaults.

| Tool | Service | Version and pin | Role |
| --- | --- | --- | --- |
| pytest | Customer Orders API | `pytest==8.3.4`, `requirements.txt` line 3 | Discovery, execution, assertion rewriting, failure reporting |
| `fastapi.testclient.TestClient` | Customer Orders API | Ships with `fastapi==0.115.6`; client transport is `httpx==0.28.1` | In-process ASGI driver; no socket is bound |
| `node:test` | Warehouse Catalogue API | Node.js built-in runner, invoked as `node --test` (`package.json` line 5) | Discovery, execution, per-file process isolation |
| `node:assert/strict` | Warehouse Catalogue API | Node.js built-in | Assertions in all three Node files |

`requirements.txt` mixes runtime and test dependencies in one flat, fully pinned list (`fastapi`, `uvicorn`, `pytest`, `httpx`) with no `requirements-dev.txt` and no lockfile, so `starlette`, `pydantic` and `anyio` resolve at install time. The Node service declares `express` 4.21.2 as its only dependency and an empty `devDependencies` (`package.json` lines 6–7): no Jest, Mocha, Chai, Sinon or supertest is present, and the test harness is assembled from Node built-ins — `fetch` for requests, `node:net` to reserve a port, `node:child_process` to spawn the service (`test/e2e/shipment-flow.test.js` lines 3–5).

**There is no unit test in either suite.** No case imports a function and calls it directly: `parseApiKeys`, `publicShipment`, `authenticate` and the Python handlers are all reached only through an HTTP request, and no module exposes a unit-testable seam independently of the transport. The nearest approximations are assertions about a single response — the order-rejection case (`tests/test_routes.py` lines 24–26) and the identifier-shape case T5 (`test/security.test.js` lines 176–204) — and both still go through a live app. Coverage at unit granularity is therefore zero by measurement and zero by construction; adding it requires either extracting pure helpers or accepting that route tests are the unit of design.

**Test organisation structure.** Each service keeps its tests beside its source, with no shared or cross-service test folder.

| Convention | Customer Orders API | Warehouse Catalogue API |
| --- | --- | --- |
| Location | `tests/` sibling of `app/` at the service root | `test/` at the service root, with `test/e2e/` nested for process-level cases |
| Files | One module, `tests/test_routes.py` (27 lines) | Three modules: `routes.test.js` (17 lines), `security.test.js` (373 lines), `e2e/shipment-flow.test.js` (253 lines) |
| Discovery | pytest default `test_*.py` under the rootdir; no `pytest.ini`, `pyproject.toml` or `setup.cfg` to alter it | `node --test` with no arguments discovers `*.test.js` recursively; observed as three file-level subtests |
| Shared scaffolding | None — no `conftest.py`, no `tests/__init__.py`, no fixtures, no markers, no classes | Helpers are file-local functions (`withServer`, `createShipment`, `auth`, `assertRefusedLikeUnknown`); nothing is exported between files |

**Mocking strategy.** No mocking library and no mock object is used anywhere: `unittest.mock`, `monkeypatch`, `sinon` and `jest.mock` appear in neither service. The strategy is substitution by construction rather than by stub, because the system has almost no external surface to substitute.

| Boundary a test would normally stub | Actual handling | Evidence |
| --- | --- | --- |
| HTTP transport (Python) | Replaced by an in-process ASGI client; the framework and handlers run for real | `tests/test_routes.py` line 1, line 4 |
| HTTP transport (Node) | Not stubbed: the real exported app is bound to an ephemeral loopback port and called with `fetch` | `test/routes.test.js` lines 8–16; `test/security.test.js` lines 26–34 |
| Process environment | Mutated directly in the test process; the registry is re-parsed on every authenticated request, which is what makes this safe | `test/security.test.js` line 8; restore-and-reassert pattern at lines 295–311 |
| Service process | Not stubbed at the end-to-end layer: a real child is spawned from `src/index.js` | `test/e2e/shipment-flow.test.js` lines 41–45 |
| Clock and timers | Real time only; no fake timers and no sleep-based ordering | Readiness poll at lines 71–110 |
| Database, cache, message broker, third-party API | None exists in either service, so there is nothing to substitute | Module-level `dict`/`Map` only: `app/main.py` line 6; `src/server.js` lines 6–7 |

**Code coverage requirements.** None are defined, and none could be enforced as configured: no coverage tool is installed or pinned, `package.json` holds no coverage script, and the project guide records "Not measured — no coverage tooling is configured" against every suite (`Project Guide - 673c8750-a8b3-4a32-9698-22dc6c358cff.md` lines 100–105). Route-level coverage can still be read off the code, and the gaps are specific.

| Service | Operations | Touched by a case | Untouched or unasserted |
| --- | --- | --- | --- |
| Customer Orders API | 7 | `GET /health`, `POST /users`, `POST /products`, `POST /orders` (rejection only) | `POST /login`, `GET /products`, `GET /orders/{id}`; successful order creation; the 409 duplicate-e-mail, 400 quantity and 409 stock guards |
| Warehouse Catalogue API | 6 | `GET /health`, `POST /inventory`, `GET /inventory`, `POST /shipments`, `GET /shipments/:id`, `POST /shipments/:id/dispatch` | The duplicate-SKU 409, insufficient-inventory 409, positive-quantity 400 and repeat-dispatch 409 branches; the multi-`Authorization`-field refusal is proven only by probing |

**Test naming conventions.** Two conventions coexist, both descriptive and both greppable. Python uses `test_<subject>_<expected behaviour>`: `test_health_probe`, `test_register_route_creates_user`, `test_product_route_creates_product`, `test_order_rejects_unknown_product` (`tests/test_routes.py` lines 11–24). Node uses sentence-form names in `routes.test.js` and the e2e file (`'health route responds'`, `'operator receives stock, reserves it in a shipment, dispatches it and reads both back'`), and a numbered register in `security.test.js` — `T1` to `T10`, each a verb phrase such as `T7 refuses a non-owner dispatch of a dispatched record as 404 rather than 409`. The `Tn` identifiers are stable references that §6.4 and the project guide cite by number, so they act as requirement identifiers as much as test names. Assertion messages carry their own context where a case iterates — `assert.equal(response.status, 401, label)` over seven malformed credential shapes (`test/security.test.js` lines 113–117).

**Test data management.** All test data is literal and created inside the case; no fixture file, factory, Faker-style generator or seed script exists.

| Data concern | Mechanism | Evidence |
| --- | --- | --- |
| Isolation between Python cases | `setup_function` clears `users`, `products` and `orders` before every test, so each case starts empty | `tests/test_routes.py` lines 6–9 |
| Isolation between Node cases | None at the store level: the app is required once, so `inventory` and `shipments` are shared by every case in the file. Each case creates what it needs and namespaces its SKU with `SKU-${process.pid}-${counter}` | `test/security.test.js` lines 36–48 |
| Credentials | Throwaway literals only — `token-a` and `token-b` for callers `warehouse-a` and `warehouse-b`; set in-process at module load and passed to the child's environment by the e2e harness | `test/security.test.js` line 8; `test/e2e/shipment-flow.test.js` lines 25–26, 43 |
| Absent identifiers | A syntactically valid, never-issued constant stands in for a record that does not exist, so refusal parity can be compared | `test/security.test.js` line 14 |
| Environment leakage | The one test that empties the registry restores the previous value in a `finally` and then asserts the restoration | `test/security.test.js` lines 295–311 |
| Fixed literals | The e2e journey uses `SKU-1`, `Widget`, quantity 10, destination `Berlin`, quantity 4; safe because the child process starts with empty stores | `test/e2e/shipment-flow.test.js` lines 145–174 |

A representative pattern, taken from the warehouse suite, shows the shape every case follows — build a helper, drive the real app on an ephemeral port, assert status and body, release the listener in `finally`:

```js
async function withServer(body) { const server = app.listen(0); /* ... */ }
test('T1 refuses a read with no credential', async () => { await withServer(async (baseUrl) => { /* 401 */ }); });
```

#### 6.6.2.2 Integration Testing

**Service integration test approach.** Neither service calls the other: no HTTP client appears in either manifest, no shared store exists, and the two processes never exchange a message. There is therefore no service-to-service integration test, and none can be written without first building an integration that does not exist. What the suites integrate is a service with its own transport (a real listener for the Node cases, the ASGI stack for the Python cases) and, in the warehouse, with the credential registry supplied through the process environment — the one genuine external input either service has.

**API testing strategy.** Testing is organised by operation and by contract, not by module: each case names the route it exercises and asserts the status and the exact JSON body. Body equality is the dominant technique — `assert.deepEqual` on Node, `response.json() == {...}` on Python — because the contract is about field sets as much as values, and two cases assert absence explicitly with `Object.hasOwn(body, 'owner') === false` (`test/security.test.js` lines 146, 171, 235).

| Operation | Asserted by | Depth of assertion |
| --- | --- | --- |
| `POST /shipments` | `createShipment` helper in nine cases, plus the e2e journey | Status 201, `sku` echo, `SHP-<uuid>` shape, `status: created`, no `owner`; anonymous refusal only indirectly |
| `GET /shipments/:id` | T1, T2, T3, T4, T8, T9, T10, e2e | Exact five-field body for the owner; byte-identical 404 for non-owner and unknown id |
| `POST /shipments/:id/dispatch` | T6, T7, T8, T10, e2e | 401 without credential, 404 for non-owner in both states, 200 with `status: dispatched` and `carrier: standard` for the owner |
| `POST /inventory`, `GET /inventory` | Seeding in every security case; e2e read-back | 201 with default `reorderLevel: 5`; remaining quantity 6 after a reservation of 4 |
| `GET /health` | `test/routes.test.js`, e2e readiness gate, `test_health_probe` | 200 and the constant body `{"status":"ok"}` |
| All seven order-service operations | `tests/test_routes.py` (four cases) | Status and one identifying field per case; no full-body equality and no authentication, because none exists |

Two contract-level techniques are worth recording because they are the reason the suite detects real regressions. Refusal parity is asserted by comparing an unentitled caller's response against an unknown-identifier response for both status and body (`assertRefusedLikeUnknown`, `test/security.test.js` lines 79–86), which is what prevents the route from becoming an existence oracle. Identifier opacity is asserted by shape rather than by value: a v4 UUID pattern behind the `SHP-` prefix must match, a sequential pattern must not, and two successive identifiers must not form a one-step numeric progression (T5, lines 176–204). The project guide records the resulting discriminating power as a control-removal exercise: of fifteen probes that each removed or weakened a control against a copy of the service, fourteen were detected and one — replacing the constant-time comparison with `===` — was not, because a timing side channel is not observable over HTTP (`Project Guide - 673c8750-a8b3-4a32-9698-22dc6c358cff.md` lines 106, 114).

**Database integration testing.** Not applicable: neither service has a database, a schema, a migration or a file store. State is held in module-level containers created at import (`app/main.py` line 6; `src/server.js` lines 6–7), is visible only to the process that created it, and is discarded on exit. There is consequently no disposable-database setup, no transaction rollback, no cleanup script and no test data isolation problem beyond clearing dictionaries. The derived requirement, should persistence be introduced, is a per-run disposable instance plus a truncate-or-transaction per case; nothing in the current suites would survive the change, because the shared-store assumption in `test/security.test.js` (line 38, comment on shared stores) and the empty-store assumption in the e2e journey would both break.

**External service mocking.** None is required, and none is performed. The only external inputs are the process environment and the operating system's socket layer.

| External dependency | Present | How tests handle it |
| --- | --- | --- |
| Database, cache, broker | No | Nothing to stub |
| Third-party HTTP API, identity provider, payment or mail service | No | Nothing to stub; no client dependency is pinned in either manifest |
| Credential registry (`WAREHOUSE_API_KEYS`) | Yes — the only external input | Supplied literally in the test process, and through the child's environment for the e2e journey |
| Loopback network stack | Yes | Real sockets on ephemeral ports; no network interception |
| Filesystem, clock, entropy | Yes | Used as-is; `uuid4`/`randomUUID` output is asserted by shape, never by value |

**Test environment management.** Two environment shapes exist, and the choice between them is the main design decision in the suites. `requirements.txt` line 4 pins `httpx` because `TestClient` needs it, and the Python service reads no environment variable at all, so its environment is simply an interpreter with the four pins installed. The Node service's in-process tests bind `app.listen(0)` and close the listener in a `finally`, which keeps port allocation to the kernel and allows cases to run independently; the e2e file cannot do that, because `src/index.js` logs the port it read rather than the port it bound, so `PORT=0` would make the ephemeral port unknowable — the harness therefore reserves a free port by binding a probe socket, closing it, and handing the number to the child (`test/e2e/shipment-flow.test.js` lines 29–43), a window the source comment acknowledges.

| Environment concern | As delivered | Consequence |
| --- | --- | --- |
| Provisioning | `pip install -r requirements.txt` and `npm install`; no lockfile, no virtual environment, no container | A fresh clone fails both suites until dependencies are installed |
| Port selection | Kernel-assigned ephemeral port for in-process cases; probe-reserved port for the spawned child | No fixed-port collision, but a narrow reserve-then-spawn race |
| Bind address | `127.0.0.1` only, in both harnesses | Tests cannot accidentally expose the service, and cannot test remote reachability or TLS |
| Per-test configuration | `PORT` and `WAREHOUSE_API_KEYS` for the child; `WAREHOUSE_API_KEYS` in-process at module load; nothing for the Python service | Registry-dependent behaviour is configurable per run without any config file |
| Teardown | `server.close()` in `finally`; child stopped with `SIGTERM` then `SIGKILL` after 5 s | No orphaned listener is intended; no global teardown hook exists if a child does survive |
| Isolation between files | `node --test` runs each file in its own child process, so the three Node files do not share maps | Files are independent; cases within a file are not |

**A run-book defect the tests are exposed to.** `npm start` is defined as `node src/server.js` (`package.json` line 5), and that module builds and exports the app without ever calling `listen` (`module.exports = app`, line 130), so the process exits without serving traffic. Any test that needed a listener from the documented start command would hang or fail; both Node layers avoid the defect by not using `npm start` at all — the in-process files call `listen` themselves, and the e2e file spawns `src/index.js` directly (`test/e2e/shipment-flow.test.js` line 11).

#### 6.6.2.3 End-to-End Testing

**E2E scenarios.** Exactly one journey exists, and it is the only test in the repository that crosses a process boundary. It runs as a single `node:test` case with a 60-second backstop and asserts a complete warehouse lifecycle through a real listener: anonymous inventory intake returns 201 with the default `reorderLevel` of 5; an authenticated reservation returns 201 with an `SHP-<uuid>` identifier, `status: created` and no `owner` field; dispatch returns 200 with `status: dispatched` and `carrier: standard`; the read-back returns both fields; and `GET /inventory` then reports one item with quantity 6, proving the reservation decremented stock exactly once (`test/e2e/shipment-flow.test.js` lines 139–248).

| Scenario | Service | What it proves | Status |
| --- | --- | --- | --- |
| Operator receives stock, reserves it in an authenticated shipment, dispatches it and reads both back | Warehouse Catalogue API | The three guarded operations compose against a real process, and stock arithmetic is correct end to end | Implemented, 253 lines |
| Customer purchase journey across a separately running service | Customer Orders API | Nothing equivalent exists; the service's README states it does not prove a real HTTP purchase journey | Absent, declared at `services/customer-orders-api/README.md` line 13 |
| Cross-service journey (order placed, stock reserved in the warehouse) | Both | No such integration exists, so no test can exercise it | Absent by construction |
| Restart and recovery | Warehouse Catalogue API | That a restart empties both stores was established by manual probing, not by a case | Absent as a test |
| Browser or storefront journey | Neither | No UI exists | Not applicable |

**UI automation approach.** Not applicable, and stated plainly rather than deferred: both services return JSON, there is no HTML template, static asset, client bundle or JavaScript framework in either tree, and the only HTML either process can emit is the framework default error page. There is no Selenium, Playwright, Cypress or Puppeteer dependency, and nothing to drive. Browser-level automation becomes applicable only when a consumer application is added.

**Cross-browser testing strategy.** Not applicable for the same reason: the tested surface is an HTTP contract consumed by scripts, not a rendered page. The compatibility surface that does matter is the runtime, and it is constrained by the e2e harness rather than by a browser matrix — `AbortSignal.any` and `AbortSignal.timeout` are used at lines 91–96, which excludes Node.js releases before 18.17; the analysis environment ran Node v22.23.5 and Python 3.12.3. A derived requirement is to pin that minimum in `engines`, which `package.json` does not declare.

**Test data setup and teardown.** The harness is structured so that every failure is diagnosable and every exit path releases the port.

| Stage | Mechanism | Evidence |
| --- | --- | --- |
| Port reservation | Bind a probe server to port 0, read the assigned port, close the probe before spawning | Lines 32–39 |
| Provisioning | `spawn(process.execPath, [ENTRY], { cwd: SERVICE_ROOT, env: {...process.env, PORT, WAREHOUSE_API_KEYS} })` | Lines 41–45 |
| Output capture | `stdout` and `stderr` drained into one buffer so a full pipe cannot block the child and a failed start becomes a message rather than a timeout | Lines 49–57 |
| Readiness | Poll `GET /health` every 100 ms against a 10 s deadline, each attempt bounded by its own 2 s timeout; a spawn error or early exit aborts the wait with the captured output | Lines 60–110 |
| Seed data | Literal payloads sent over HTTP — no direct store access, so the test cannot bypass the routes it is testing | Lines 145–174 |
| Request bounds | Each request carries a 5 s `AbortSignal.timeout` and wraps a transport failure with the route that failed | Lines 18, 149–152 |
| Teardown | `stopService` sends `SIGTERM`, waits for `exit`, escalates to `SIGKILL` after 5 s, and handles the already-exited race | Lines 119–137, 249–251 |

**Performance testing requirements.** No performance, load, soak or stress test exists, and no throughput or latency assertion is made anywhere. The timing values in the e2e harness are failure guards, not targets, and the source says so explicitly (lines 15–21).

| Bound | Value | Purpose |
| --- | --- | --- |
| Readiness deadline | 10 s, polled every 100 ms | Fail a start that never becomes healthy |
| Per-attempt timeout | 2 s, capped by the remaining readiness budget | Prevent a connected-but-silent socket from consuming the deadline |
| Per-request timeout | 5 s | Bound each of the five journey requests |
| Teardown escalation | 5 s between `SIGTERM` and `SIGKILL` | Guarantee the child cannot outlive the test |
| Whole-case backstop | 60 s | Sit above the internal worst case so a bounded failure reports its own cause first |

A derived requirement follows from §6.5.3.4, which proposes read latency p95 of 300 ms and write latency p95 of 500 ms: asserting those would need a load generator that does not exist, and separating read from write paths, because order creation performs a lookup, three guards, a decrement and a record write while the reads around it are constant-time lookups.

#### 6.6.2.4 Test Environment Architecture

**Figure 6.6-1 — The two test environments as delivered.** The upper half is a single process with no socket; the lower half is the Node runner's three file-level child processes, two of which bind a listener in-process and one of which spawns the service as a grandchild. The process environment on the right is the only external input either suite controls.

```mermaid
flowchart TB
  subgraph PYRUN["pytest -q in services/customer-orders-api"]
    PYRUNNER["pytest 8.3.4<br/>one process, cases run serially"]
    PYCLIENT["TestClient(app) built at module import<br/>ASGI call, no socket"]
    PYAPP["app.main:app in the same process"]
    PYSTORE[("users, products, orders dicts")]
  end
  subgraph NDRUN["npm test node --test in services/warehouse-catalogue-api"]
    NDRUNNER["node 22 built-in runner<br/>one child process per test file"]
    subgraph INPROC["In-process files: routes.test.js, security.test.js"]
      NDAPP["require ../src/server<br/>exported Express app"]
      NDLISTEN["app.listen(0) on 127.0.0.1<br/>ephemeral port, closed in finally"]
      NDMAPS[("inventory and shipments Maps<br/>shared by every case in the file")]
    end
    subgraph PROCLVL["Process-level file: e2e/shipment-flow.test.js"]
      NDPARENT["Harness reserves a free port<br/>probe bind then close"]
      NDCHILD["spawn node src/index.js<br/>own process, loopback only"]
      NDPOLL["GET /health poll<br/>100 ms interval, 10 s deadline"]
    end
  end
  ENVV["Process environment<br/>PORT, WAREHOUSE_API_KEYS holding token-a and token-b"]
  PYRUNNER --> PYCLIENT
  PYCLIENT --> PYAPP
  PYAPP --> PYSTORE
  NDRUNNER --> NDAPP
  NDAPP --> NDLISTEN
  NDAPP --> NDMAPS
  NDRUNNER --> NDPARENT
  NDPARENT --> NDCHILD
  NDCHILD --> NDPOLL
  ENVV --> NDAPP
  ENVV --> NDCHILD
```

Three properties of this architecture decide what the suites can and cannot catch. No test environment is defined outside the host, so any machine difference in Python, Node.js or dependency resolution is a test result difference. The in-process files assert the exported app, which is why the export at `src/server.js` line 130 is a load-bearing contract. And because Python cases share one process and Node cases share one process per file, isolation is per case in Python and per file in Node — the asymmetry that the data reset in `setup_function` and the unique-SKU convention in `test/security.test.js` exist to absorb.

#### 6.6.2.5 Test Data Flow

**Figure 6.6-2 — How test data enters, lives and leaves the system under test.** Every input is a literal written in the case; every output is an assertion on a response or on a listing route. Nothing is read from a fixture file, and nothing persists past the process.

```mermaid
flowchart LR
  subgraph INPUTS["Inputs written into the cases"]
    F1["Literal payloads<br/>a@example.com and pw, Keyboard 25 and 8"]
    F2["Throwaway registry<br/>warehouse-a token-a, warehouse-b token-b"]
    F3["Absent-identifier constant and shape patterns<br/>SHP v4 uuid, sequential SHP digits"]
    F4["Unique SKU per case<br/>SKU pid and counter"]
  end
  subgraph SUT["System under test, process memory only"]
    S1[("users, products, orders")]
    S2[("inventory, shipments<br/>owner stamped from the verified credential")]
  end
  subgraph OUT["Assertions on the way out"]
    A1["Status code and exact JSON body via deepEqual"]
    A2["Field-set equality and owner absent"]
    A3["Identifier shape and non-consecutiveness"]
    A4["Store read-back through GET /inventory"]
  end
  RESET["setup_function clears the three dicts before each Python case"]
  TEARDOWN["finally: server.close, or SIGTERM then SIGKILL"]
  F1 --> S1
  F2 --> S2
  F4 --> S2
  F3 --> A3
  F1 --> A1
  S1 --> A1
  S2 --> A1
  S2 --> A2
  S2 --> A4
  RESET --> S1
  TEARDOWN -.-> S2
```

The flow has one deliberately asymmetric property: data enters the warehouse store only through `POST /inventory` and `POST /shipments` (`test/security.test.js` lines 50–62; `test/e2e/shipment-flow.test.js` lines 145–174), never by writing to the Maps directly, even though the exported app makes the Maps unreachable. That keeps the tested paths identical to the production paths. The Python suite is the opposite in one respect: it imports the stores themselves (`from app.main import app, products, orders, users`, `tests/test_routes.py` line 2) so that it can clear them between cases — a coupling that would break if the handlers were refactored to encapsulate state, and the reason the reset is the suite's most fragile five lines.


### 6.6.3 Test Automation

Test automation in this checkout means two runner commands and nothing around them. There is no pipeline, no trigger, no report artefact and no automated response to a failure; the suites are fully automated in the narrow sense that they need no manual step once started, and entirely unautomated in the sense the section prompt asks about.

**Figure 6.6-3 — Test execution flow as delivered.** The left column is the only path that exists: a human runs two commands in two folders. The pipeline box is drawn as absent because nothing in the checkout provides it, and no dotted edge leaves it.

```mermaid
flowchart TD
  subgraph MANUAL["Trigger: human, manual, no pipeline"]
    M1["Clone parent with --recurse-submodules<br/>or git submodule update --init"]
    M2["pip install -r requirements.txt<br/>in the orders service"]
    M3["npm install<br/>in the warehouse service"]
    M4["pytest -q"]
    M5["npm test, defined as node --test"]
  end
  subgraph PYEXEC["Python execution, one process, serial"]
    P1["pytest collects tests/test_routes.py, 4 cases"]
    P2["setup_function clears users, products, orders"]
    P3["TestClient drives the ASGI app, no socket"]
    P4["Assert status and JSON body"]
  end
  subgraph NODEEXEC["Node execution, one child process per file"]
    N1["node --test discovers 3 test files"]
    N2["routes and security files bind app.listen 0"]
    N3["e2e file reserves a port and spawns src/index.js"]
    N4["Assert, then server.close or SIGTERM then SIGKILL"]
  end
  subgraph OUTCOME["Outcome"]
    R1["Console text only: counts, case names, stack on failure"]
    R2{"Runner exit status"}
    R3["Non-zero: a human reads the console and decides"]
    R4["Zero: no gate consumes the result"]
  end
  ABSENT["Absent: pipeline, artifact upload,<br/>report aggregation, retry, quarantine, notification"]
  M1 --> M2
  M1 --> M3
  M2 --> M4
  M3 --> M5
  M4 --> P1
  P1 --> P2
  P2 --> P3
  P3 --> P4
  M5 --> N1
  N1 --> N2
  N1 --> N3
  N2 --> N4
  N3 --> N4
  P4 --> R1
  N4 --> R1
  R1 --> R2
  R2 --> R3
  R2 --> R4
  R2 -.-> ABSENT
```

#### 6.6.3.1 CI/CD Integration

There is no CI/CD integration. No `.github/` directory, workflow file, `Jenkinsfile`, `.gitlab-ci.yml`, `azure-pipelines` or `*.yaml` file of any kind exists in the parent or either child, so no service in the repository runs its tests on a server. The only recorded executions are the manual ones documented in the project guide: `CI=true npm test` in `services/warehouse-catalogue-api` and `.venv/bin/python -m pytest -q` in `services/customer-orders-api` (`Project Guide - 673c8750-a8b3-4a32-9698-22dc6c358cff.md` line 98). The `CI=true` prefix deserves a precision: no file in either service reads `process.env.CI` or `NODE_ENV`, so the variable changes only the runner's output styling; it is not a switch the project honours.

| Pipeline stage a CI system would own | Status | Evidence |
| --- | --- | --- |
| Checkout with submodule pinning | Absent from automation | `.gitmodules` defines the pins; nothing in the tree checks them out |
| Dependency installation | Manual | `pip install -r requirements.txt` and `npm install` appear only in the two runbooks |
| Test execution | Manual | `pytest -q` (`services/customer-orders-api/README.md` line 10), `npm test` (`services/warehouse-catalogue-api/README.md` line 10) |
| Result publication or gate | Absent | No reporter flag, artifact path, coverage upload or status check anywhere |

The consequence is stated in §3.6.4 and holds here without qualification: nothing gates a merge, so the sixteen cases are advisory. A pull request that deletes `test/security.test.js` passes every automated check the repository defines, because it defines none.

#### 6.6.3.2 Automated Test Triggers

No automated trigger exists. Git's hooks directory contains only the default `*.sample` files, no `core.hooksPath` is configured, and neither service declares a `precommit`, `prepush` or `lint-staged` entry — `package.json` holds exactly two scripts, `start` and `test` (line 5). There is no file watcher, no `--watch` invocation, no scheduled job and no push-triggered run.

| Trigger a test strategy would define | As delivered | Derived minimum |
| --- | --- | --- |
| Pre-commit smoke | Absent | Not recommended — the Node suite spawns a process and would slow every commit |
| Pull-request gate | Absent | Both suites, required to pass before merge |
| Pre-merge on the pinned submodule commits | Absent | Run against `04259f8` and `5b36be8`, the commits the parent names |
| Nightly regression | Absent | Optional; the suites are deterministic enough that a nightly adds little today |

#### 6.6.3.3 Parallel Test Execution

Parallelism exists at file granularity on the Node side and nowhere else.

| Execution unit | Isolation | Concurrency |
| --- | --- | --- |
| `node --test` file | One child process per file, with its own module instance and its own Maps | Files are scheduled concurrently, bounded by the runner's default concurrency; observed as three file-level subtests |
| `node:test` case | None — cases inside a file share module state by design | Serial within a file |
| pytest case | Store state reset by `setup_function`; the app object and `TestClient` are shared | Serial in one process; `pytest-xdist` is not installed |

The asymmetry is deliberate on the Node side and load-bearing: `test/security.test.js` documents that the app is required once and that each case therefore seeds its own SKU (lines 36–48). It also means the three Node files can be sharded safely but the ten security cases cannot, and that adding `--test-concurrency=1` changes runtime, not correctness. On the Python side the four cases share a module-level `TestClient` and three global dictionaries; parallelising them without per-case app instances would produce interference, so the derived requirement is to construct the app per test rather than to add a parallelism plugin.

#### 6.6.3.4 Test Reporting Requirements

Reporting is whatever the runner prints. Neither service configures a reporter, a result file or an artifact.

| Runner | Output shape | Machine-consumable | Retained |
| --- | --- | --- | --- |
| `node --test` | Default reporter: a `# Subtest:` block per file, `ok`/`not ok` per case, and a TAP-style tail with `1..3`, `# tests`, `# pass`, `# fail`, `# duration_ms` | Text only — no `--test-reporter=junit` is used, so no XML is produced | Only as far as the terminal scrollback or a shell's captured log |
| `pytest -q` | A dot per case or an `E` for a collection error, then a summary line with counts and elapsed time | Text only — no `--junitxml`, `--html` or `--cov-report` argument | Same |

The failure detail the runners do produce is genuinely useful and should be preserved by any derived pipeline: `node --test` prints the captured child output on a failing file-level subtest, so a spawn failure in the e2e case arrives with the service's own stdout and stderr, and the harness itself embeds the port, the exit code or signal, the last health attempt and the buffer in its error message (`test/e2e/shipment-flow.test.js` lines 112–116). A derived requirement is therefore modest — add `--test-reporter=junit --test-reporter-destination` for Node and `--junitxml` for pytest, and upload both — because the diagnostics already exist and only the serialisation is missing.

#### 6.6.3.5 Failed Test Handling

Nothing responds to a failure apart from the runner's exit status and whatever a human does next. There is no retry, no rerun of failed cases, no bail flag, no triage automation, no issue creation and no notification.

| Failure class | What the runner does | What happens next |
| --- | --- | --- |
| Collection or import error (Python) | Interrupts the session with exit status 2 — observed as `Interrupted: 1 error during collection` when `fastapi` is absent | A human installs dependencies |
| Module load failure (Node) | Fails the file-level subtest with `ERR_TEST_FAILURE` and prints the `MODULE_NOT_FOUND` stack — observed for `express` | A human runs `npm install` |
| Assertion failure in a case | Records `not ok`, continues to the remaining cases in the file, exits non-zero | A human reads the message and the stack |
| Spawn or readiness failure (e2e) | Throws with the port, exit status or signal, last attempt and captured output; teardown still runs | A human diagnoses from the embedded output |

Two derived requirements follow directly. Failures must be surfaced before merge, which is the CI gate §6.6.3.1 records as absent. And the e2e failure path should keep capturing child output after `SIGKILL`, since that buffer is the only evidence a spawned-service failure leaves.

#### 6.6.3.6 Flaky Test Management

No retry or quarantine mechanism exists, and it is a fair reading that none is needed yet: flakiness is managed structurally, by removing its usual causes rather than by re-running failures. The controls below are all present in the code and can be cited individually.

| Flake source it removes | Control as implemented | Evidence |
| --- | --- | --- |
| Fixed-port collisions | Kernel-assigned ephemeral port for in-process cases; probe-reserved port handed to the spawned child | `test/routes.test.js` line 8; `test/e2e/shipment-flow.test.js` lines 32–39 |
| Unbounded waits | Every wait is a deadline with a per-attempt abort signal, so a wedged socket cannot hang the suite | Lines 88–110 |
| Leaked processes | `SIGTERM`, then `SIGKILL` after 5 s, with the already-exited race handled | Lines 119–137 |
| Leaked listeners | `server.close()` in a `finally` on every case | `test/security.test.js` lines 26–34 |
| Cross-case data interference | Per-case SKU namespacing on Node; store clearing before every Python case | `test/security.test.js` line 47; `tests/test_routes.py` lines 6–9 |
| Environment contamination | Save, clear, exercise, restore in a `finally`, then re-assert the restoration | `test/security.test.js` lines 295–311 |
| Randomness in assertions | Identifiers asserted by shape and distinctness, never by value | Lines 176–204 |
| Wall-clock or ordering assertions | None: no case asserts a timestamp, a duration or an ordering between records | All four test files |
| External network dependence | None: loopback only; no third-party service, no DNS, no proxy | Both services' manifests |

Three residual risks remain and are worth naming rather than papering over. The e2e harness reserves a port by closing its probe before spawning the child, so another process on a busy host could take the port in the window — the source comment on lines 29–31 acknowledges it, and the failure mode is a diagnosable readiness timeout rather than a hang. The 10-second readiness deadline is generous relative to a cold Node start but is still a timing assumption on a loaded machine. And the shared-store design of `test/security.test.js` makes its cases order-sensitive in principle; they pass today because each seeds its own SKU, but a case that asserted collection counts would break under reordering.


### 6.6.4 Quality Metrics

The repository sets no numeric quality target of any kind: no coverage threshold, no pass-rate requirement, no latency budget and no gate definition exists in either service or at the root. Every figure in this sub-section is therefore either an observation of a recorded run or a requirement marked *derived*; the distinction is kept explicit because a reader could otherwise mistake the derived numbers for commitments the system makes.

#### 6.6.4.1 Test Strategy Matrix

| Test layer | Customer Orders API | Warehouse Catalogue API |
| --- | --- | --- |
| Function-level unit test | None — no helper is called directly | None — `parseApiKeys` and `publicShipment` are exercised only through routes |
| Route test, in-process | 4 cases via `TestClient` (`tests/test_routes.py`) | 1 case via `app.listen(0)` (`test/routes.test.js`) |
| Contract and authorization test | Not applicable — the service has no authentication or authorization to assert | 10 cases, T1–T10 (`test/security.test.js`) |
| End-to-end, real process | None | 1 journey against a spawned `src/index.js` |
| Performance, load or soak | None | None |
| Browser or UI | Not applicable — JSON only | Not applicable — JSON only |
| Coverage measurement | None | None |

Read across the matrix, the two services are tested asymmetrically and for a defensible reason: the warehouse service holds the only credential decision and per-record authorization in the system, so it carries thirteen of the sixteen cases, while the order service carries four route assertions and no security contract because it has no security control to contract.

#### 6.6.4.2 Security Testing Requirements

Security is the one area where the repository has real, named requirements and real, executable evidence: §6.4.6.2 dispositions thirty-two controls, and ten of them are asserted by cases. The mapping below is the security test requirement set as it stands; the last rows are the properties that are implemented but unasserted, and they are the ones a reviewer should treat as risk rather than as coverage.

| Security property | Asserting case | Status |
| --- | --- | --- |
| Shipment operations refuse a request with no credential | T1 (`test/security.test.js` lines 88–97) | Asserted |
| Every malformed or unknown credential shape is refused, including a joined one | T2, seven shapes (lines 99–119) | Asserted |
| A non-owner is answered exactly as an unknown identifier, in both lifecycle states | T3, T7 (lines 121–155, 239–261) | Asserted |
| The response projection never emits `owner` | T4, T10, e2e (lines 157–174, 313–372) | Asserted |
| Identifiers are unwalkable v4 UUIDs behind the `SHP-` prefix | T5 (lines 176–204) | Asserted |
| Dispatch is protected by the same credential and ownership decision as the read | T6 (lines 206–237) | Asserted |
| Shaped path identifiers stay behind the credential check | T8 (lines 263–293) | Asserted |
| An empty or absent registry fails closed | T9 (lines 295–311) | Asserted |
| Ownership comes from the verified credential, not the body or a caller-named header | T10 (lines 313–372) | Asserted |
| Refusal of more than one `Authorization` field (`src/server.js` lines 38–42) | None | Proven by probe only; no case |
| Timing-resistant comparison (`crypto.timingSafeEqual`) | None possible over HTTP | Unasserted; a `===` substitution leaves all twelve Node cases green |
| Registry misconfiguration outcomes — truncated token, duplicate caller id, shared token, non-ASCII token | None | Unasserted; the parser accepts them silently |
| Owner's second dispatch returns 409 with its body | None | Asserted only negatively, by T7 |
| Password storage, policy, and brute-force resistance | None | Unasserted; the Python suite registers the two-character password `"pw"` (`tests/test_routes.py` line 15), documenting the absence |
| Transport security, security headers, CORS, rate limiting | None | Not addressable in-process; deployment obligation (§6.4.4) |

The derived security test requirement follows from that table rather than from a standard: add a case for the multi-`Authorization`-field refusal, a table-driven case for each registry misconfiguration the parser is designed to survive, a positive 409 assertion for the owner's repeat dispatch, and — once §6.4.6.3 priority P2 is implemented — a case that asserts the stored password is not the submitted string. The constant-time comparison should be recorded as a code-review item, not a test item, because its property is not observable through an HTTP client.

#### 6.6.4.3 Code Coverage Targets

No coverage figure is produced, published or required. There is no coverage dependency in either manifest, no coverage script in `package.json`, no `--cov` argument in either README, and the project guide records "Not measured — no coverage tooling is configured" for every suite it reports (`Project Guide - 673c8750-a8b3-4a32-9698-22dc6c358cff.md` lines 100–105). The only coverage statement the repository does make is negative and precise: the Node service's `README.md` line 24 names the boundary behaviours that lack cases.

| Area | Measured coverage | Derived target | Rationale |
| --- | --- | --- | --- |
| `src/server.js` all routes and guard clauses | None | 100 % of the six route handlers and every 400/404/409 branch | Six handlers and four guards is a small surface, and each guard is a contract |
| `app/main.py` all seven operations | None | 100 % of routes, including the successful order path | Four of seven routes are untouched today, and the order total is computed nowhere in a test |
| `authenticate` and `parseApiKeys` | None | Every branch, including the empty-registry and length-mismatch paths | This is the only admission control in the system |
| Repositories as a whole | None | No platform-wide target | The root has no code; a single number across two languages means nothing |

Two prerequisites precede any target becoming enforceable: pin a coverage tool (`pytest-cov` for Python, `c8` or `nyc` for Node) and run it from a CI job, since a local threshold a developer can skip measures nothing.

#### 6.6.4.4 Test Success Rate Requirements

No pass-rate requirement is declared. The recorded run passes sixteen of sixteen with zero failures across the four files, and the project guide additionally reports fifteen control-removal probes of which fourteen were detected, the undetected one being the constant-time comparison (`Project Guide - 673c8750-a8b3-4a32-9698-22dc6c358cff.md` lines 100–106).

| Requirement (derived) | Threshold | Enforcement that exists today |
| --- | --- | --- |
| Both suites pass on the pinned submodule commits | 16 of 16 | None; the commands are documented (`README.md` lines 10 in each child) |
| No known-failing or skipped case is committed | Zero | None — no skip marker or `xfail` exists in either suite, so the risk is latent rather than present |
| A failure blocks the change that caused it | Hard block | None; no CI, no hook, no gate |
| Flaky cases are quarantined with an owner | Zero long-lived quarantine entries | None; no retry or quarantine mechanism exists (§6.6.3.6) |

The success-rate requirement is therefore fully specified and entirely unenforced, which is the accurate description rather than a contradiction: a run that a human must remember to start cannot be a gate.

#### 6.6.4.5 Performance Test Thresholds

No performance threshold is asserted by any test. The only numbers in the suites are the e2e harness's failure guards, listed in §6.6.2.3 — a 10 s readiness deadline, a 2 s per-attempt bound, a 5 s per-request bound, a 5 s teardown escalation and a 60 s case backstop. Those bound a hang; they say nothing about latency, throughput or resource use, and no case measures elapsed time, because neither service reads a clock.

| Threshold class | Declared | Derived equivalent | Source of the derived figure |
| --- | --- | --- | --- |
| Read latency | None | p95 of 300 ms for `GET /products`, `/inventory`, `/orders/{id}`, `/shipments/:id` | §6.5.3.4 derived objective |
| Write latency | None | p95 of 500 ms for the seven mutating operations | §6.5.3.4 derived objective |
| Error rate | None | Below 0.1 % of responses with status ≥ 500 over 30 days | §6.5.3.4 derived objective |
| Harness bounds | 10 s readiness, 5 s per request | Keep as-is; treat a breach as a failure signal, not a performance result | `test/e2e/shipment-flow.test.js` lines 12–21 |

The derived thresholds cannot be tested as written without two things the repository lacks: a load generator, and the duration metric that §6.5.2.1 records as absent, since no request is timed anywhere. Separating read from write paths matters for the same reason §6.5.3.2 gives — order creation performs a lookup, three guards, a decrement and a write, while the reads beside it are constant-time lookups.

#### 6.6.4.6 Quality Gates

The gates below are what a reviewer would need before merging. Their current status is uniform: none is enforced, because the only mechanism that could enforce one is absent.

| Gate (derived) | Pass criterion | Status today |
| --- | --- | --- |
| Dependencies installed from the pins | `pip install -r requirements.txt` and `npm install` succeed | Manual; a fresh clone fails both suites until it is done |
| Both suites green | 16 of 16 | Manual; no CI, no hook |
| Security contract intact | T1–T10 all pass, no case renamed or removed | Manual; the `Tn` identifiers are the only stable reference |
| No new guard without a case | Every 400/404/409 branch has an asserting case | Not enforced; the four untested warehouse branches and four untested order-service routes show it |
| Coverage threshold | Derived per-area targets of §6.6.4.3 | Not measurable today |
| Suite discriminating power | A control-removal probe per security control | Performed once, by hand: 14 of 15 detected (project guide line 106) |
| Submodule pin verified | `git -C services/<child> rev-parse HEAD` matches `04259f8` / `5b36be8` | Not enforced; §6.4 records a specification drafted at an older warehouse pin |

Two of these deserve emphasis. The security contract gate is the one with real consequence: because §6.4's control matrix is evidenced by the `Tn` cases, deleting or weakening a case silently deletes evidence for a security claim. And the discriminating-power gate is the cheapest available substitute for coverage — the fifteen-probe exercise demonstrated that removing authentication, removing the ownership comparison, restoring counter identifiers, answering 403 instead of 404, dropping the projection, reordering the state guard ahead of ownership, unanchoring the bearer pattern or taking the caller from the body each fails at least one case, which is a stronger statement than any line percentage.

#### 6.6.4.7 Documentation Requirements

Test documentation consists of three artefacts and no others: the run and test commands in each child `README.md` (`pip install -r requirements.txt` and `pytest -q` at lines 6–10 of the orders service; `npm install`, `npm start` and `npm test` at lines 6–10 of the warehouse service), the `## Deliberate analysis gaps` sections that state what is untested (`services/customer-orders-api/README.md` lines 12–13; `services/warehouse-catalogue-api/README.md` line 24), and the `Tn` identifiers that let the specification cite an individual case (`test/security.test.js` lines 88–372, cited by §6.4.6.2).

| Documentation requirement (derived) | Current state |
| --- | --- |
| Every service documents how to install, run and test it | Present in both runbooks |
| Every known gap in coverage is written down with the behaviour it leaves unasserted | Present for both services, at the granularity of a sentence rather than a case list |
| A test can be cited by identifier from the specification | Present for the warehouse contract (`T1`–`T10`); the Python cases have no identifiers |
| The test environment's runtime minima are stated | Absent — the `AbortSignal.any` requirement that the e2e harness imposes is recorded only in this specification (§3.6.3) |
| A gap is closed by a case and struck from the runbook | Not enforced; both gap sections still list work that a case could close |
| Case names describe behaviour, not implementation | Present throughout — for example `T7 refuses a non-owner dispatch of a dispatched record as 404 rather than 409` |

The naming convention is the strongest part of this picture and worth preserving as a rule: a case name that states the contract both documents the behaviour and fails loudly when the behaviour changes. The weakest part is the absence of a stable identifier for the four Python cases, which is why §6.6.2.1 has to cite them by line number rather than by name.


### 6.6.5 References

**Repository files and folders.**

- `services/customer-orders-api/tests/test_routes.py` — the entire Python suite: module-level `TestClient` construction (line 4), store reset in `setup_function` (lines 6–9) and the four cases at lines 11, 14, 19 and 24; establishes the absence of `conftest.py`, fixtures, parametrisation, mocking and coverage configuration.
- `services/customer-orders-api/app/main.py` — the seven operations under test, the module-level `users`, `products`, `orders` dictionaries (line 6) that the suite clears, and the guard branches (lines 27–28, 53–58, 71) that no case reaches.
- `services/customer-orders-api/requirements.txt` — the four exact pins, including `pytest==8.3.4` (line 3) and `httpx==0.28.1` (line 4), in one flat list with no development variant and no lockfile.
- `services/customer-orders-api/README.md` — the documented `pytest -q` command (line 10) and the `## Deliberate analysis gaps` statement of untested behaviour (lines 12–13).
- `services/customer-orders-api/` — the folder inventory showing tests beside source with no fixture, configuration or environment artefact.
- `services/warehouse-catalogue-api/test/security.test.js` — the ten-case authorization suite T1–T10, the module-load registry fixture (line 8), the `withServer` and `createShipment` helpers (lines 26–66), the absent-identifier constant (line 14), the refusal-parity helper (lines 79–86) and the save-clear-restore pattern (lines 295–311).
- `services/warehouse-catalogue-api/test/e2e/shipment-flow.test.js` — the single end-to-end journey and the harness around it: reserved port (lines 32–39), spawn with `PORT` and `WAREHOUSE_API_KEYS` (lines 41–45), output capture (lines 49–57), readiness poll with abort bounds (lines 88–110), `SIGTERM`/`SIGKILL` teardown (lines 119–137) and the asserted journey (lines 139–248).
- `services/warehouse-catalogue-api/test/routes.test.js` — the in-process health contract over `app.listen(0)` (lines 7–17), the pattern the security suite reuses.
- `services/warehouse-catalogue-api/src/server.js` — the six operations and their branches under test, the `authenticate` middleware (lines 34–61), the `publicShipment` projection (lines 65–75) and the exported-app contract (line 130).
- `services/warehouse-catalogue-api/src/index.js` — the `PORT` default and the single startup log line (lines 2–3), and the reason the e2e harness reserves a port rather than passing `PORT=0`.
- `services/warehouse-catalogue-api/package.json` — the `test` script `node --test` and `start` script `node src/server.js` (line 5), the single `express` 4.21.2 dependency (line 6) and the empty `devDependencies` (line 7).
- `services/warehouse-catalogue-api/README.md` — the documented `npm test` command (line 10) and the named boundary-behaviour test gaps (line 24).
- `services/warehouse-catalogue-api/` — the folder inventory showing `test/` with a nested `e2e/` and no fixture, mock or reporter configuration.
- `services/` — the two service folders and the absence of any shared test harness, workspace manifest or orchestration between them.
- `README.md` — the parent's statement that it is intentionally metadata-only, with no application source and no tests of its own.
- `.gitmodules` — the two submodule stanzas and remotes; basis for analysing each child separately at its pinned commit.
- `.gitignore` — the single `.DS_Store` entry, confirming that no dependency tree, build output or test artefact is excluded.
- `blitzy/documentation/Project Guide - 673c8750-a8b3-4a32-9698-22dc6c358cff.md` — the recorded suite run and results (§3, lines 96–116): 16 of 16 passing under `CI=true npm test` and `.venv/bin/python -m pytest -q`, coverage "Not measured", the fifteen control-removal probes with fourteen detected, the enumerated unasserted behaviours, and the manual restart probe that confirms a restart empties both stores (line 126).

**Runtime observations used as evidence.** All statements marked observed were verified against the checked-out code in this environment, not inferred.

- `node --test` in `services/warehouse-catalogue-api` — the runner discovers exactly three test files and reports them as three file-level subtests in its TAP-style tail (`1..3`, `# tests 3`, `# fail 3`), establishing file-level process isolation and recursive discovery without a `--test-reporter` argument.
- `npm test` on a checkout without `node_modules` — all three files fail with `MODULE_NOT_FOUND` for `express` required from `src/server.js`, establishing that dependency installation precedes any test run.
- `python3 -m pytest -q` in `services/customer-orders-api` — collection is interrupted with `ModuleNotFoundError: No module named 'fastapi'` and exit status 2, establishing the same prerequisite on the Python side and the collection-error failure mode.
- Text sweeps over both service trees — zero hits for `coverage`, `nyc`, `c8`, `istanbul`, `pytest-cov`, `xdist`, `jest`, `mocha`, `supertest`, `sinon`, `eslint`, `prettier`, `ruff`, `black`, `flake8`, `mypy` and `pylint`; no `*.yml`, `*.yaml`, `*.toml`, `*.cfg` or `*.ini` file anywhere; no `conftest.py` or `tests/__init__.py`; no `process.env.CI` or `NODE_ENV` reference in either service; no `TODO` or `FIXME` comment in any source or readme.
- `ls .git/hooks` and `git config core.hooksPath` — only the default `*.sample` files and no configured hooks path, establishing that no commit, push or merge trigger exists.
- `git ls-tree HEAD services/` and `git -C services/<child> log` — the pins `04259f82d5a8f87ff9d81d5fdd1dfdefaee4e564` (orders) and `5b36be8fb3781824eb88faa15f934199c2178704` (warehouse), the latter being the commit whose single added feature is the contract T1–T10 asserts.
- Toolchain versions — Node.js v22.23.5, npm 11.21.3, Python 3.12.3 and pytest 9.2.0 installed, against the pinned `pytest==8.3.4`; the difference is a reminder that no lockfile or environment definition fixes the installed test runtime.

**Cross-referenced sections of this specification.** §3.6 supplies the toolchain and command inventory this section builds on; §6.4 owns the security controls that T1–T10 assert and the `SEC-nn` register cited in §6.6.4.2; §6.5 supplies the derived latency objectives quoted in §6.6.4.5 and the e2e readiness poll read as a reference probe shape.

**Web sources.** No external web source was consulted for this section. Every framework behaviour relied on — `node --test` discovery and reporting, pytest collection semantics, `TestClient`'s in-process transport, and the `AbortSignal` APIs the harness uses — was confirmed by running the pinned tools in this environment, as recorded above.


# 7. User Interface Design

## 7.1 UI Determination

**No user interface required.**

The repository defines no application user interface. It ships two headless JSON/REST services — `services/customer-orders-api` (FastAPI 0.115.6) and `services/warehouse-catalogue-api` (Express 4.21.2) — and contains no browser-facing client, view layer, stylesheet, design asset or client-side script. The parent repository root is deliberately metadata-only (`.gitmodules`, `README.md`) and its `README.md` line 3 states that it "contains no application source"; all application code lives in the two submodules under `services/`.

The determination is exhaustive rather than sampled: the complete working tree beneath `services/` holds 11 source files, and their extensions are `js` (5), `py` (3), `md` (3), `txt` (1) and `json` (1).

| Determination test | Result | Evidence |
| --- | --- | --- |
| UI file types (`.html`, `.htm`, `.jinja`, `.j2`, `.ejs`, `.hbs`, `.pug`, `.jsx`, `.tsx`, `.vue`, `.svelte`, `.css`, `.scss`, images, fonts) | 0 files | Full-tree listing of `services/` — the only extensions present are `js`, `py`, `md`, `txt`, `json` |
| UI folders (`templates`, `static`, `public`, `assets`, `views`, `frontend`, `client`, `components`, `pages`, `styles`) | 0 folders | `services/` holds exactly two folders; their children are `app/`, `tests/`, `src/`, `test/` only |
| Renderer, view engine or static mount in code | none | `services/customer-orders-api/app/main.py` lines 1–3 import only `FastAPI`, `HTTPException`, `BaseModel`, `EmailStr` and `uuid4`; `services/warehouse-catalogue-api/src/server.js` lines 1–2 require only `node:crypto` and `express`, and line 4 applies `express.json()` as the sole middleware |
| UI framework, bundler or CSS toolchain in a manifest | none | `services/customer-orders-api/requirements.txt` is four `==` pins (`fastapi`, `uvicorn`, `pytest`, `httpx`); `services/warehouse-catalogue-api/package.json` declares `dependencies: {"express": "4.21.2"}`, an empty `devDependencies` and only `start`/`test` scripts |
| Route that returns a screen | none | All 13 registered operations answer with a returned `dict`/`list` that FastAPI serializes to JSON, or with an explicit `res.json(...)`: seven `@app.<verb>` decorators in `app/main.py` (lines 21, 25, 33, 40, 46, 50, 69) and six `app.<verb>` registrations in `src/server.js` (lines 77, 79, 90, 92, 107, 117) |
| Browser-based consumer in the repository | none | The only clients are test harnesses: `fastapi.testclient.TestClient` (`services/customer-orders-api/tests/test_routes.py` line 4), the in-process `fetch` harnesses (`test/routes.test.js` line 11, `test/security.test.js` lines 26–34) and the child-process e2e harness (`test/e2e/shipment-flow.test.js` lines 41–45) |

**Two HTML surfaces exist by framework default, and neither is application UI.**

| Surface | How it is produced | Nature |
| --- | --- | --- |
| Swagger UI at `/docs`, ReDoc at `/redoc`, schema at `/openapi.json` | `app = FastAPI(title="Customer Orders API")` at `services/customer-orders-api/app/main.py` line 5 passes only `title`, so FastAPI's default `docs_url`, `redoc_url` and `openapi_url` apply | A generic API console generated by the framework from the derived OpenAPI document. It contains no authored markup or style, and the project owns no HTML for it. Its content is the contract recorded in 7.5 |
| Unmatched-path 404 page | Express 4's built-in final handler, reached when no route matches `warehouse-catalogue-api` | An error page with an HTML body rather than the service's JSON `{"error": ...}` envelope; `test/security.test.js` lines 286–291 assert only the status for this reason |

The Express service exposes no documentation route of its own; its six registrations plus the `express.json()` middleware at line 4 are the whole of its HTTP surface. Both upload-free, renderer-free service stacks confirm the absence above at the source level rather than by inference from file names.

Because no UI is defined, 7.2 through 7.8 record the absence of each required UI dimension and, where it is useful, the exact interface contract a future client would have to bind to. That contract is complete enough in the code to specify: 13 operations, two distinct error envelopes, one bearer-credential boundary, and no cross-origin, cookie or session support.


## 7.2 Core UI Technologies

No UI technology is used. The application stack is server-side HTTP only, and the boundary between what exists in the repository and what a UI would need is sharp.

| Technology layer | Present in repository | Evidence |
| --- | --- | --- |
| Component framework (React, Vue, Angular, Svelte) | None | `services/warehouse-catalogue-api/package.json` declares one runtime dependency, `express`, and an empty `devDependencies`; `services/customer-orders-api/requirements.txt` pins four Python packages, none client-side |
| Templating or view engine (Jinja2, EJS, Pug, Handlebars) | None | No template files exist; neither `Jinja2Templates` nor `res.render` appears in `app/main.py` or `src/server.js`, and no view-engine configuration exists |
| Static asset hosting | None | No `StaticFiles` mount or `app.mount` in `app/main.py`; no `express.static` in `src/server.js`, whose only middleware is `express.json()` at line 4 |
| Stylesheet system (CSS, SCSS, Tailwind, Bootstrap, CSS-in-JS) | None | No stylesheet file and no CSS dependency anywhere in the tree |
| Client state or data-fetching library (Redux, TanStack Query, axios, SWR) | None | No client bundle exists; the only `fetch` calls live in the Node test harnesses |
| Build tooling (Vite, Webpack, esbuild, Babel, PostCSS) | None | `package.json` scripts are `start: node src/server.js` and `test: node --test`; there is no bundler config, transpiler, lockfile or `"type"` field, so every `.js` file is plain CommonJS |
| HTTP framework and server that back the API | FastAPI `0.115.6` on uvicorn `0.34.0` (documented bind `127.0.0.1:8000`); Express `4.21.2` on Node.js with `PORT` defaulted to `3000` | `services/customer-orders-api/requirements.txt` lines 1–2 and `README.md` line 7; `services/warehouse-catalogue-api/package.json` line 6 and `src/index.js` line 2 |
| Data serialization on the wire | JSON only, via FastAPI's response serialization and `res.json()` | All 13 operations; request bodies parsed by Pydantic models and by `express.json()` |

**The only rendering surfaces are framework-supplied.** FastAPI's constructor at `app/main.py` line 5 supplies `title` alone, so the framework's default Swagger UI (`/docs`), ReDoc (`/redoc`) and OpenAPI document (`/openapi.json`) are available on the customer-orders service; the warehouse service adds none. Express answers unmatched paths with its built-in HTML error page. Neither surface carries project-authored markup, styling or behaviour, and neither is reachable from the other service: the two stacks share no code, no template and no asset pipeline, only JSON bodies and a `GET /health` route.

A client for these services therefore has to be supplied entirely from outside the repository: nothing in either submodule contributes a component model, a templating layer, a style system, a bundle or a build step. The interaction boundary such a client would cross is specified next in 7.4, and the payloads it would render in 7.5.


## 7.3 UI Use Cases

No UI use case is implemented: there is no screen, form, navigation path or client session through which any actor can complete a task. What the repository does define is the set of HTTP journeys a client would drive. They are recorded here because they are the only specified candidate use cases, and because their gaps decide what a UI could and could not offer today.

| Use case | Actor | Backing operations | Evidence |
| --- | --- | --- | --- |
| Account registration | Customer | `POST /users` → 201 `{id, email}`, 409 on duplicate e-mail | `services/customer-orders-api/app/main.py` lines 25–31 |
| Sign in | Customer | `POST /login` → 200 `{user_id, token}`, 401 on bad credentials | `app/main.py` lines 33–38 |
| Browse catalogue | Customer | `GET /products` → array of `{id, name, price, stock}` | `app/main.py` lines 46–48 |
| Maintain catalogue | Operator or admin | `POST /products` → 201 `{id, name, price, stock}` | `app/main.py` lines 40–44 |
| Place an order | Customer | `POST /orders` → 201 `{id, product_id, quantity, total}`; 404 unknown product, 400 non-positive quantity, 409 insufficient stock | `app/main.py` lines 50–67 |
| Track an order | Customer | `GET /orders/{order_id}` → the order, or 404 | `app/main.py` lines 69–73 |
| Record stock intake | Warehouse operator | `POST /inventory` → 201 `{sku, name, quantity, reorderLevel}`; 400 invalid payload, 409 duplicate SKU | `services/warehouse-catalogue-api/src/server.js` lines 79–88 |
| Review stock levels | Warehouse operator | `GET /inventory` → array of stored items | `src/server.js` line 90 |
| Reserve stock as a shipment | Warehouse operator (bearer credential) | `POST /shipments` → 201 public shipment; 404 unknown SKU, 400 non-positive quantity, 409 insufficient inventory | `src/server.js` lines 92–105 |
| Track a shipment | Warehouse operator (bearer credential, owner only) | `GET /shipments/:id` → public shipment, or an indistinguishable 404 | `src/server.js` lines 107–115 |
| Dispatch a shipment | Warehouse operator (bearer credential, owner only) | `POST /shipments/:id/dispatch` → public shipment with `status: dispatched` and `carrier` | `src/server.js` lines 117–128 |

**Only one journey is proven end to end, and it is an API journey, not a screen flow.** `services/warehouse-catalogue-api/test/e2e/shipment-flow.test.js` line 139 names it "operator receives stock, reserves it in a shipment, dispatches it and reads both back" and drives intake → shipment → dispatch → read-back → stock read-back (quantity `10` → `6`, lines 148 and 248) over real loopback HTTP against a spawned process. The customer journey exists only at route level: `services/customer-orders-api/tests/test_routes.py` exercises `/health`, user creation, product creation and one order rejection, and the service's `README.md` line 13 records that the suite proves neither a real HTTP purchase journey nor a "browser/storefront journey".

**Use cases a UI could not support from the current contract.** The absence of screens is not the only limit; several operations a UI would need are simply not registered:

- No order history or listing — only `GET /orders/{order_id}` exists (`app/main.py` lines 69–73), and order records carry no customer identity, so no endpoint can answer "my orders".
- No product update or delete, no stock adjustment route on the catalogue, and no user listing or profile read.
- No pagination, filtering or sorting on `GET /products` or `GET /inventory`; both return the full in-memory collection.
- No cancellation, refund, shipment listing or shipment retrieval by SKU.
- No logout, token refresh or credential-management operation on either service.

Consequently the UI use-case inventory for this repository is empty, and the table above is a contract inventory rather than a design. Any future interface would inherit exactly these eleven journeys and no others.


## 7.4 UI / Backend Interaction Boundaries

Because no client exists, the "UI / backend" boundary in this repository is only a backend contract: HTTP over loopback with JSON bodies, no negotiation, no browser transport concessions. The services are two independent processes that never call each other; a client would be the only integrator.

```mermaid
flowchart LR
    subgraph AbsentClient["Absent: application client"]
        NoClient["No HTML, CSS or JS bundle<br/>anywhere in the repository"]
    end
    subgraph ExistingConsumers["Existing consumers (test harnesses only)"]
        PytestClient["TestClient<br/>tests/test_routes.py"]
        InProcFetch["in-process fetch<br/>routes.test.js, security.test.js"]
        E2EHarness["spawned process + fetch<br/>test/e2e/shipment-flow.test.js"]
    end
    subgraph OrdersService["customer-orders-api (documented bind 127.0.0.1:8000)"]
        OrdersRoutes["7 JSON routes<br/>no authorization on any route"]
        OrdersState["users / products / orders dicts<br/>process memory"]
    end
    subgraph WarehouseService["warehouse-catalogue-api (PORT, default 3000)"]
        WarehouseRoutes["6 JSON routes"]
        Guard["authenticate()<br/>exactly one Bearer credential"]
        WarehouseState["inventory / shipments Maps<br/>process memory"]
    end
    PytestClient --> OrdersRoutes
    InProcFetch --> WarehouseRoutes
    E2EHarness --> WarehouseRoutes
    NoClient -.->|"would cross this boundary"| OrdersRoutes
    NoClient -.->|"would cross this boundary"| WarehouseRoutes
    OrdersRoutes --> OrdersState
    WarehouseRoutes -->|"3 shipment routes"| Guard
    Guard --> WarehouseState
```

**Transport and origin rules.**

| Rule | Observation | Evidence |
| --- | --- | --- |
| Payload format | JSON requests and JSON responses only | Request bodies parsed by Pydantic models (`app/main.py` lines 8–19) and by `express.json()` (`src/server.js` line 4); every handler returns a dict/list or calls `res.json` |
| Cross-origin access | Not configured. No CORS middleware, `allow_origins`, `Access-Control-*` header or `OPTIONS` route exists in either service, so a browser page served from any other origin could send requests but could not read the responses | Grep of every `.py`, `.js`, `.json` and `.txt` file under `services/` returns no CORS or `allow_origins` reference; the only middleware is `express.json()` at `src/server.js` line 4, and `app/main.py` registers no middleware at all |
| Cookie or session transport | None. No `Set-Cookie`, cookie parser, session store or CSRF token exists | Same grep; `src/server.js` reads only `authorization`, `content-type` and path parameters |
| Credential model | One bearer token per request on exactly three operations; the token is supplied out of band by the operator, because the warehouse service has no login route | `src/server.js` lines 34–61 guard `POST /shipments` (92), `GET /shipments/:id` (107) and `POST /shipments/:id/dispatch` (117); the registry comes from `WAREHOUSE_API_KEYS` (lines 12–28) and is re-parsed per request |
| Customer-service authorization | None. `POST /login` mints `token-<user_id>` (`app/main.py` line 38) but no route reads an `Authorization` header, so the token gates nothing and every customer operation is callable anonymously | `app/main.py` lines 21–73 |
| Error envelope (customer service) | `{"detail": "<message>"}`, with FastAPI's `422` validation array for schema failures | `HTTPException(409, ...)`, `(401, ...)`, `(404, ...)`, `(400, ...)` at `app/main.py` lines 28, 37, 54, 56, 58, 72 |
| Error envelope (warehouse service) | `{"error": "<message>"}` — a different shape from the customer service | `res.status(...).json({ error: ... })` at `src/server.js` lines 42, 45, 58, 82, 84, 95, 97, 99, 112, 122, 124 |
| Unmatched paths | Fall through to Express's default handler, which answers with an HTML error page instead of the JSON envelope | `test/security.test.js` lines 286–291 assert the status only, because "the router's own 404 carries an HTML body" |
| Batching, pagination, caching, ETags | None. Collection responses are unpaginated arrays; no cache-control or conditional-request handling is registered | `GET /products` (`app/main.py` lines 46–48), `GET /inventory` (`src/server.js` line 90) |
| Durability across the boundary | All state is process-local, so any client-visible resource disappears on restart and is not shared between workers | `app/main.py` line 6; `src/server.js` lines 6–7 |

**Status-code vocabulary a client must handle.** `200` for reads, successful login and dispatch; `201` for creation (`POST /users`, `/products`, `/orders`, `/inventory`, `/shipments`); `400` for a non-positive quantity or invalid inventory payload; `401` for a missing, malformed, duplicated or unrecognised credential; `404` for an unknown product, order, SKU, shipment, or a shipment owned by another caller; `409` for duplicate e-mail or SKU, insufficient stock or inventory, and a second dispatch; `422` for FastAPI schema validation. The `401`/`404` behaviour is deliberate: an unknown shipment identifier and another caller's shipment answer identically (`src/server.js` lines 107–115), which `test/security.test.js` enforces through `assertRefusedLikeUnknown` (lines 79–86).

**Where a client would sit.** Neither service knows the other: the customer service never calls inventory, and no identifier is shared between their records. A UI would therefore have to compose two unrelated origins, which the absent CORS layer currently prevents it from doing from a browser. The only in-repository precedents for crossing the boundary are the e2e harness, which spawns the warehouse service with `PORT` and `WAREHOUSE_API_KEYS` in its environment (`test/e2e/shipment-flow.test.js` lines 41–45), and the pytest client, which mounts the FastAPI app in-process (`tests/test_routes.py` line 4).


## 7.5 UI Schemas

No UI schema exists: no view model, form definition, DTO module, validation schema or client-side type declaration appears anywhere in the tree. The nearest artifacts are the server-side contracts a client must bind to — three Pydantic request models on the customer service, ad-hoc destructured bodies on the warehouse service, and the response bodies both produce.

**Request schemas (what a client would send).**

| Operation | Schema | Fields | Validation actually enforced | Evidence |
| --- | --- | --- | --- | --- |
| `POST /users`, `POST /login` | `RegisterRequest` | `email: str`, `password: str` (both required) | Type coercion only — no e-mail format, length or strength rule; `EmailStr` is imported but unused, and no custom validator exists | `app/main.py` lines 8–10, 2 |
| `POST /products` | `ProductRequest` | `name: str`, `price: float`, `stock: int` (all required) | Type coercion only — negative `price` or `stock` is accepted and persisted by `model_dump()` | `app/main.py` lines 12–15, 43 |
| `POST /orders` | `OrderRequest` | `product_id: str`, `quantity: int` (both required) | `quantity <= 0` rejected with 400 only after the product lookup | `app/main.py` lines 17–19, 55–56 |
| `POST /inventory` | destructured body | `sku: string`, `name: string`, `quantity: integer >= 0`, `reorderLevel: integer = 5` | Truthiness of `sku`/`name`, `Number.isInteger(quantity)` and `quantity < 0` all rejected with 400; `reorderLevel` is not type-checked | `src/server.js` lines 80–83 |
| `POST /shipments` | destructured body | `sku: string`, `quantity: positive integer`, `destination` (unvalidated) | 404 when the SKU is unknown, 400 unless `Number.isInteger(quantity) && quantity > 0`, 409 when quantity exceeds stock | `src/server.js` lines 93–99 |
| `POST /shipments/:id/dispatch` | destructured body | `carrier?: string` | Unvalidated; falsy values fall back to `'standard'` | `src/server.js` lines 117–127 |

**Response schemas (what a client would render).**

| Operation | Body | Notes |
| --- | --- | --- |
| `GET /health` (both services) | `{"status": "ok"}` | Constant; identical on both services |
| `POST /users` | `{"id": "<uuid4>", "email": "<email>"}` | 201; the password is never echoed |
| `POST /login` | `{"user_id": "<uuid4>", "token": "token-<uuid4>"}` | Token is a literal prefix plus the user id — unsigned, unexpiring, stored nowhere and read by no route |
| `POST /products` | `{"id": "<uuid4>", "name": str, "price": float, "stock": int}` | 201 |
| `GET /products` | `[{"id", "name", "price", "stock"}, ...]` | Unpaginated; `id` is injected as a key, not stored on the record |
| `POST /orders`, `GET /orders/{order_id}` | `{"id": "<uuid4>", "product_id": str, "quantity": int, "total": float}` | `total = round(price * quantity, 2)`; no customer identity, timestamp or status field |
| `POST /inventory`, `GET /inventory` | `{"sku": str, "name": str, "quantity": int, "reorderLevel": int}` (or an array of them) | The item is echoed exactly as stored |
| `POST /shipments`, `GET /shipments/:id`, `POST /shipments/:id/dispatch` | `{"id": "SHP-<uuid4>", "sku": str, "quantity": int, "destination": str, "status": "created" \| "dispatched", "carrier"?: str}` | `publicShipment` is the sole construction site: `carrier` appears only once set, and `owner` is never emitted (`src/server.js` lines 65–75; asserted in `test/security.test.js` lines 164–172) |

**Schema properties that matter to a client author.**

- **Two mutually incompatible error shapes**, `{"detail": ...}` (FastAPI, including the `422` array for body validation) and `{"error": ...}` (Express). A client cannot use one error handler for both services.
- **No machine-readable contract for the warehouse service.** FastAPI derives an OpenAPI document at `/openapi.json` from the models above, so the customer service's schema is discoverable at runtime; the Express service has no equivalent, and its six operations exist only as the source at `src/server.js` lines 77–128.
- **No enumerations, formats, patterns or bounds are declared.** `status` is a bare string literal set at lines 102 and 125; identifiers are UUID strings validated by no schema; money is a float, with the total rounded to two decimals only at `app/main.py` line 65.
- **Validation asymmetry between services.** The warehouse service rejects a negative stock quantity at intake (`src/server.js` line 81), while the customer service accepts a negative `stock` or `price` on `POST /products` (`app/main.py` lines 12–15). A UI form would therefore have to invent input constraints the backend does not publish, and those constraints would differ per service.
- **No versioning or concurrency fields.** No schema version, ETag, `updatedAt` or revision field exists on any body, so a client cannot detect a stale read.


## 7.6 Screens Required

No screens are required, because no screen exists. Every candidate screen implied by the eleven operations in 7.3 is unimplemented, and no layout, navigation frame, routing table, empty state, loading state or error page is defined in either service.

| Candidate screen | Would be backed by | Status in repository |
| --- | --- | --- |
| Registration form | `POST /users` (`app/main.py` lines 25–31) | Absent |
| Sign-in form | `POST /login` (`app/main.py` lines 33–38) | Absent |
| Product catalogue view | `GET /products` (`app/main.py` lines 46–48) | Absent |
| Product creation form | `POST /products` (`app/main.py` lines 40–44) | Absent |
| Order placement form | `POST /orders` (`app/main.py` lines 50–67) | Absent |
| Order confirmation or receipt | `POST /orders` response, `GET /orders/{order_id}` (lines 67, 69–73) | Absent |
| Stock intake form | `POST /inventory` (`src/server.js` lines 79–88) | Absent |
| Stock level table | `GET /inventory` (`src/server.js` line 90) | Absent |
| Shipment creation form | `POST /shipments` (`src/server.js` lines 92–105) | Absent |
| Shipment tracking view | `GET /shipments/:id` (`src/server.js` lines 107–115) | Absent |
| Dispatch action view | `POST /shipments/:id/dispatch` (`src/server.js` lines 117–128) | Absent |

**The only pages either service can return are framework-generated, and neither is served for a task.**

| Page | Service | Content | Why it is not a project screen |
| --- | --- | --- | --- |
| `/docs` (Swagger UI), `/redoc`, `/openapi.json` | `customer-orders-api` | A generated, interactive listing of the seven operations derived from the Pydantic models; it renders the contract described in 7.5 and offers no business workflow | Produced entirely by FastAPI's defaults from `FastAPI(title="Customer Orders API")` at `app/main.py` line 5; the repository contains no markup, style or client code for it, and the warehouse service — the half of the system where authentication exists — has no such page |
| Express default 404 | `warehouse-catalogue-api` | An HTML error body rendered by Express 4's final handler for any unmatched path | A framework fallback, not an application page; the project's own error responses are JSON (`{"error": ...}`) and the HTML body is acknowledged only by status in `test/security.test.js` lines 286–291 |

Two further screen-level absences follow from the contract rather than from styling: there is no screen on which a warehouse operator could enter a credential, because the token is supplied through the `WAREHOUSE_API_KEYS` environment variable at process start (`src/server.js` lines 12–28; `README.md` line 13), and there is no screen listing shipments or orders, because neither service registers a collection read for them.


## 7.7 User Interactions

No user interaction exists in the repository in the UI sense: there is no form control, button, link, event handler, focus order, keyboard shortcut or client-side validation anywhere, because there is no client. What is defined is the request/response interaction a client would perform and the feedback it would receive — all of which arrives as a status code plus one of fourteen fixed message literals.

| Interaction | Request a client would issue | Success feedback | Failure feedback a client would have to render |
| --- | --- | --- | --- |
| Register | `POST /users` `{email, password}` | `201 {id, email}` | `409 "email already registered"`; `422` on a malformed body |
| Sign in | `POST /login` `{email, password}` | `200 {user_id, token}` | `401 "invalid credentials"` — identical for an unknown account and a wrong password (`app/main.py` lines 35–37) |
| Create product | `POST /products` `{name, price, stock}` | `201 {id, name, price, stock}` | `422` only; negative price or stock is accepted |
| List products | `GET /products` | `200 [ ... ]` | None registered |
| Place order | `POST /orders` `{product_id, quantity}` | `201 {id, product_id, quantity, total}` | `404 "product not found"`, `400 "quantity must be positive"`, `409 "insufficient stock"` |
| Read order | `GET /orders/{order_id}` | `200` order | `404 "order not found"` |
| Stock intake | `POST /inventory` `{sku, name, quantity, reorderLevel?}` | `201` stored item | `400 "invalid inventory payload"`, `409 "duplicate sku"` |
| Read stock | `GET /inventory` | `200 [ ... ]` | None registered |
| Create shipment | `POST /shipments` `{sku, quantity, destination}` + credential | `201` public shipment | `401 "unauthorized"`, `404 "sku not found"`, `400 "quantity must be positive"`, `409 "insufficient inventory"` |
| Read shipment | `GET /shipments/:id` + credential | `200` public shipment | `404 "shipment not found"` — the same answer for an unknown id and another caller's record |
| Dispatch shipment | `POST /shipments/:id/dispatch` `{carrier?}` + credential | `200` shipment with `status: "dispatched"` and `carrier` | `404 "shipment not found"`, `409 "shipment cannot be dispatched"` |

**Interaction semantics with direct UX consequences.**

- **Only one state transition exists, and it is irreversible.** `status` moves from `created` to `dispatched` once (`src/server.js` lines 124–125); no route reverses it, and a second attempt answers `409`. A client therefore cannot offer undo, cancellation or re-dispatch.
- **Refusals are deliberately indistinguishable.** An unentitled read, a non-owner dispatch and an unknown identifier all answer `404 {"error": "shipment not found"}` (`src/server.js` lines 111–113, 121–123; `test/security.test.js` `assertRefusedLikeUnknown`, lines 79–86), so a UI cannot show "not yours" separately from "does not exist".
- **Credential handling is all-or-nothing.** Exactly one well-formed `Authorization` field is accepted; two credentials — joined in one header or spread over two fields — are refused with `401` before identity is considered (`src/server.js` lines 34–45). A client that adds its own credential header alongside a user-supplied one would break every shipment request.
- **No redirect, cookie or session feedback.** No `3xx` response, `Set-Cookie` header or session is produced by either service, so post-submit navigation and persistent sign-in state are entirely the client's responsibility.
- **No confirmations, notifications or asynchronous outcomes.** Every interaction is a single synchronous request; there is no callback, webhook, job handle or polling token in either contract.
- **Message copy is backend-owned and terse.** The fourteen literals listed above are the only user-facing strings the services emit; a client must either render them verbatim or map them to its own wording.


## 7.8 Visual Design Considerations

No visual design system exists. There is no design token, colour palette, typography scale, spacing rule, layout grid, icon set, illustration, logo or brand asset in the repository, and no stylesheet file of any kind. The only styled surfaces are the two framework-owned HTML pages: Swagger UI at `/docs`, which brings its own bundled CSS and JavaScript, and Express's default error page. Both belong to their frameworks, are never themed by the project, and contain no project-specific visual decision.

| Visual dimension | Status | Evidence |
| --- | --- | --- |
| Colour, typography, spacing, tokens | None | No `.css`/`.scss` file, no design-token file and no style dependency anywhere in the tree |
| Layout, grid, navigation, responsive breakpoints | None | No markup exists to lay out; no viewport, media-query or component definition is present |
| Imagery, iconography, branding | None | No image, font, SVG or logo file; no asset directory |
| Internationalisation and localisation | None | No locale negotiation, no `Accept-Language` handling; the fourteen message literals are fixed English strings in `app/main.py` and `src/server.js` |
| Accessibility | Not applicable — nothing to audit | No markup, ARIA attribute, focus order or semantic structure is authored by the project; the framework pages are outside project control |
| Client-side formatting rules | Undefined | No currency field, date field, number format or unit accompanies any payload (see the response schemas in 7.5) |

**Presentation constraints a future visual layer would inherit from the contract.**

- **Money is an unqualified float.** `price` is a `float` and `total` is `round(price * quantity, 2)` (`app/main.py` lines 14, 65); there is no currency code, so symbol, separators and rounding policy would be invented by the client.
- **There are no dates or times to display.** No payload carries a timestamp, so no timeline, sort-by-recent or "created 3 hours ago" affordance can be built from the current contract.
- **Identifiers are long and opaque.** Order and product ids are bare UUID4 strings, and shipment ids are `SHP-<uuid4>` (`src/server.js` line 101; shape asserted in `test/security.test.js` line 15) — 36 and 40 characters respectively, which sets a hard layout constraint on any tabular or mobile presentation.
- **Two status values are all that can be expressed.** A shipment is either `created` or `dispatched`; there is no in-transit, delivered, cancelled or failed state, so the only status affordance the contract supports is a two-state indicator.
- **Free-text fields are unbounded.** `destination` (`src/server.js` line 93) and `name` (`app/main.py` lines 12–15) carry no length limit or pattern, leaving truncation and overflow handling to the client.
- **One derivable data point is unused by the backend.** `reorderLevel` is stored, defaulted to `5` and echoed (`src/server.js` lines 80, 85), but no route consumes it, so a "below reorder level" indicator could only be computed client-side by comparing `quantity` with `reorderLevel`.
- **Error presentation is constrained by security design, not by copywriting.** Because a non-owner's refusal and an unknown identifier's refusal are identical (`src/server.js` lines 111–113), a UI must present one neutral message for both and cannot offer differentiated guidance.

If a client is ever built, its visual language would start from zero and would have to be reconciled with the boundary limits in 7.4 — most sharply, the absence of any CORS configuration, which currently blocks a browser page on another origin from reading responses from either service.


## 7.9 References

- `README.md` — parent repository self-description: metadata-only, "contains no application source and no tests of its own", application code confined to the two submodules.
- `.gitmodules` — the two submodule mounts (`services/customer-orders-api`, `services/warehouse-catalogue-api`) that place all application code under `services/`.
- `services/` — folder-level inventory establishing the absence evidence: 11 source files, extensions `js`/`py`/`md`/`txt`/`json` only, no template, static, asset or style folder.
- `services/customer-orders-api/requirements.txt` — four `==` pins (`fastapi==0.115.6`, `uvicorn==0.34.0`, `pytest==8.3.4`, `httpx==0.28.1`); no client-side, templating or CSS dependency.
- `services/customer-orders-api/README.md` — documented run command and bind (`uvicorn app.main:app --host 127.0.0.1 --port 8000`), service scope, and the explicit statement that no real purchase journey or browser/storefront journey is proven.
- `services/customer-orders-api/app/__init__.py` — empty package initializer; confirms the package holds no view or static module.
- `services/customer-orders-api/app/main.py` — the entire customer HTTP surface: `FastAPI(title="Customer Orders API")` at line 5 (framework-default `/docs`, `/redoc`, `/openapi.json`), the three Pydantic models (lines 8–19), the seven routes (lines 21–73), the unauthorised-by-design token at line 38, and the six `{"detail": ...}` error literals.
- `services/customer-orders-api/tests/test_routes.py` — the only in-repository client of the customer service (`TestClient` at line 4) and the four route-level tests.
- `services/warehouse-catalogue-api/package.json` — single runtime dependency `express@4.21.2`, empty `devDependencies`, scripts limited to `start`/`test`; no bundler, view engine or CSS toolchain.
- `services/warehouse-catalogue-api/README.md` — bearer-credential model, `WAREHOUSE_API_KEYS` provisioning, per-route protection list, fail-closed behaviour, response field set and the `SHP-<uuid>` identifier format.
- `services/warehouse-catalogue-api/src/index.js` — three-line listener bootstrap (`process.env.PORT || 3000`), confirming the service has no request pipeline beyond Express.
- `services/warehouse-catalogue-api/src/server.js` — `express.json()` as sole middleware (line 4), in-memory `inventory`/`shipments` Maps (lines 6–7), credential registry and `authenticate` (lines 12–61), `publicShipment` projection (lines 65–75), the six routes (lines 77–128) and the eight `{"error": ...}` literals.
- `services/warehouse-catalogue-api/test/routes.test.js` — the `/health` contract test and the loopback `fetch` harness that stands in for a client.
- `services/warehouse-catalogue-api/test/security.test.js` — the ten-case T1–T10 black-box oracle: `401`/`404` refusal equivalence (`assertRefusedLikeUnknown`, lines 79–86), the five-field public shipment assertion (lines 164–172), the UUID-v4 identifier shape (line 15), and the acknowledgement that Express's unmatched-path 404 carries an HTML body (lines 286–291).
- `services/warehouse-catalogue-api/test/e2e/shipment-flow.test.js` — the only end-to-end journey in the repository (intake → shipment → dispatch → read-back → stock read-back), the spawned-process harness and its environment provisioning (lines 41–45), and the stock transition from 10 to 6 (lines 148, 248).


# 8. Infrastructure

## 8.1 Deployment Environment


**Determination: detailed Infrastructure Architecture is not applicable for this system.** The repository composes two small HTTP services but defines no infrastructure for either of them, and four inspected facts establish the determination.

- **No infrastructure artefact exists.** A sweep of the whole checkout for `Dockerfile*`, `docker-compose*`, `*.tf`, `*.tfvars`, Helm or Kubernetes manifests, `*.service`, `Procfile`, `*.yml`, `*.yaml`, `*.toml`, `*.ini`, `*.cfg`, `Makefile` and `*.sh` returns no file at all. The tracked tree is three root files, three generated documents under `blitzy/documentation/` and two gitlinks; the two service trees hold five and seven files respectively (`git ls-files`, both children).
- **No cloud, managed service or data tier is consumed.** Zero hits for `aws|gcp|azure|s3|lambda|kube|helm|terraform` anywhere under `services/`, and neither manifest declares a provider SDK: `services/customer-orders-api/requirements.txt` pins four packages and `services/warehouse-catalogue-api/package.json` line 6 pins `express` 4.21.2. All state lives in module-level containers (`services/customer-orders-api/app/main.py` line 6; `services/warehouse-catalogue-api/src/server.js` lines 6–7), so there is no database, cache, queue, object store or volume to provision.
- **The deployment unit is one OS process per service with one listening socket.** There is nothing to place, replicate, route between or scale: two documented launch commands produce the entire running system (`services/customer-orders-api/README.md` line 7 for the order service; the working warehouse launch path is `node src/index.js`, exercised at `services/warehouse-catalogue-api/test/e2e/shipment-flow.test.js` line 11).
- **No operational commitment is stated.** Neither the parent `README.md` (lines 1–10) nor either child runbook declares an availability, latency, recovery, region, residency or retention target, so no infrastructure requirement can be derived from a stated objective.

What the repository does define is the *environment the code requires*, and that is measurable from the pinned tree. The remaining sub-sections record that environment, the minimum needed to build and distribute the two services, and the operator-supplied guidance a deployment needs. Every statement marked *derived* is a requirement this section states; no artefact in the repository implements it. The toolchain-level view of the same facts belongs to §3.6.3, the security consequences to §6.4, and the operational monitoring design to §6.5.

### 8.1.1 Target Environment Assessment

**Environment type.** Self-managed. Each service is a long-running foreground process that binds a TCP port and serves cleartext HTTP/1.1; nothing in the checkout targets a managed runtime, a serverless platform or an orchestrator.

| Attribute | Delivered position | Evidence |
| --- | --- | --- |
| Environment model | Self-managed host or single VM; no managed runtime, no PaaS descriptor, no cluster | No provider SDK in either manifest; zero provider terms in the tree |
| Hosting unit | One process per service, one listening socket each | `services/warehouse-catalogue-api/src/index.js` line 3; `services/customer-orders-api/README.md` line 7 |
| Runtime floor | Python ≥ 3.10 and Node.js ≥ 18.17/20.3; git at install time | `pydantic` 2.14.4 and `anyio` 4.16.0 declare `Requires-Python >=3.10`; `AbortSignal.any` used at `test/e2e/shipment-flow.test.js` lines 91–96 |
| External reachability | Install-time only: PyPI, the npm registry and two GitHub HTTPS remotes | `requirements.txt`; `package.json` line 6; `.gitmodules` lines 1–6 |

Neither service calls the other, so the two processes have no runtime coupling and can be started in any order. The Python manifest's only HTTP client, `httpx==0.28.1`, is the transport behind FastAPI's `TestClient` (`services/customer-orders-api/tests/test_routes.py` line 1) and is never used to reach another service; the Node service declares no client at all.

**Geographic distribution.** There is none, and none can be expressed. No region, zone, replica, replica count or data-residency setting exists in the checkout, no CDN, ingress or proxy fronts either listener, and both services hold state only in their own process memory (`app/main.py` line 6; `src/server.js` lines 6–7), so a second instance in a second location would hold a divergent dataset rather than a replica. The documented order-service command binds loopback (`127.0.0.1:8000`, `services/customer-orders-api/README.md` line 7), which confines it to the host; the warehouse service binds every interface because `app.listen(port)` passes no host (`src/index.js` line 3), observed as `:::<port>` on a live run.

**Resource requirements.** Measured against the pinned versions, with dependencies installed from the two manifests and each service started by its documented command.

| Service | Resident set | Threads | Startup to first 200 on `/health` |
| --- | --- | --- | --- |
| Customer Orders API (uvicorn 0.34.0, one worker) | 42 MB (42,204 KB) | 1 | 245 ms |
| Warehouse Catalogue API (Node.js v22, Express 4.21.2) | 63 MB (63,388 KB) | 7 | 127 ms |

| Footprint | Measured | Notes |
| --- | --- | --- |
| Python install tree | 35 MB, 22 distributions | Four direct pins plus 18 transitive (starlette 0.41.3, pydantic 2.14.4, anyio 4.16.0) |
| Node install tree | 4.3 MB, 67 packages | One direct dependency, `express` 4.21.2 |
| Source and configuration | 10,303 B and 36,704 B | Nine and eleven files incl. tests and README |
| Loopback `/health` latency | 13.8 ms (Python), 5.5 ms (Node) | Single request, cold process, curl overhead included |

CPU has no direct measurement because neither service emits a metric (§8.6), and both are single-threaded at the application level: uvicorn runs one worker as documented and the Node service runs one event loop. **Resource sizing guidelines (derived).** Sized from the measured baseline plus headroom for the two unbounded in-memory collections, which grow for the process lifetime with no eviction:

| Component | Derived CPU | Derived memory limit | Basis |
| --- | --- | --- | --- |
| Customer Orders API | 0.25–1 vCPU | 256 MB | 42 MB baseline; one worker; thread pool serves all handlers |
| Warehouse Catalogue API | 0.25–1 vCPU | 384 MB | 63 MB baseline; V8 heap grows with the `inventory` and `shipments` Maps |
| TLS terminator, if added | 0.1 vCPU | 64 MB | Cleartext listeners today; termination is the missing control in §6.4.4.4 |
| Host total | 1–2 vCPU | 1–2 GB | Both services (105 MB measured) plus proxy, package caches and OS |

Storage beyond the install trees is needed only for retained console output, because nothing is written to disk. The measured test suites bound a build host modestly: `pytest -q` runs four cases in 0.18 s (0.51 s wall including interpreter start) and `node --test` runs twelve in 278.7 ms (0.31 s wall).

**Compliance and regulatory requirements.** The repository declares no compliance control, and the disposition of each framework is fixed in §6.4.6.4: PCI DSS and HIPAA are out of scope by data class, while GDPR/UK GDPR, SOC 2, ISO/IEC 27001 and OWASP ASVS are in scope and unmet. Three infrastructure facts decide that outcome and none can be remedied by configuration the repository already contains: there is no transport encryption (both listeners serve cleartext HTTP/1.1, `src/index.js` lines 2–3 and the documented uvicorn command with no TLS flags), no at-rest protection (nothing is written to disk, and the plaintext password held at `app/main.py` line 30 and the caller id at `src/server.js` line 102 live in process memory only), and no audit trail (§6.4.3.5). Any deployment that handles real accounts or real consignees must therefore treat data residency, encryption in transit, retention and access auditing as unmet requirements supplied outside this repository. The only jurisdiction-relevant artefacts the checkout records are the two GitHub remotes in `.gitmodules`, which are source-hosting locations rather than data-processing locations.

### 8.1.2 Environment Management

| Management area | Delivered position | Evidence | Consequence for an operator |
| --- | --- | --- | --- |
| Infrastructure as Code | Absent — no declarative definition of any kind | Zero `*.tf`, Pulumi, CloudFormation, Ansible, Helm or compose files | No environment is reproducible from the repository |
| Configuration management | Two environment values on one service, command-line flags on the other | `src/index.js` line 2; `src/server.js` line 53; `services/customer-orders-api/README.md` line 7 | Configuration is per-launch and unaudited |
| Promotion strategy | Absent — no dev/staging/prod definition or profile | No environment-specific file exists | Environments differ only in variables an operator types |
| Backup and disaster recovery | Absent, and structurally impossible | In-memory stores only; no export route for orders or shipments | A restart is unrecoverable data loss |

**Infrastructure as Code.** Nothing declares infrastructure. The only reproducibility the checkout offers is source-level: the parent tree pins each child at an exact commit through the gitlinks `04259f82d5a8f87ff9d81d5fdd1dfdefaee4e564` (`services/customer-orders-api`) and `5b36be8fb3781824eb88faa15f934199c2178704` (`services/warehouse-catalogue-api`), so `git clone --recurse-submodules` reconstructs the code that runs and nothing about the host it runs on. **Derived minimum:** a two-unit process definition (a compose file, two systemd units, or two supervisor entries) plus a TLS terminator in front of each port; none of these exists.

**Configuration management.** The complete configuration surface is four inputs, and only one of them lives in code as a default.

| Input | Service | Default | Effect observed |
| --- | --- | --- | --- |
| `PORT` | Warehouse | `3000` (`src/index.js` line 2) | Passed to `app.listen` unvalidated; a non-numeric value is treated as a socket path, printed as `listening on abc` |
| `WAREHOUSE_API_KEYS` | Warehouse | Unset → empty registry → every shipment request 401 | Re-parsed per request (`src/server.js` line 53); rotation requires a restart |
| `--host` / `--port` | Orders | uvicorn defaults, documented as `127.0.0.1:8000` | Command-line only; `app/main.py` reads no environment value |
| Bind host | Warehouse | Unspecified, so all interfaces | Measured `:::<port>`, dual-stack; exposure is set by the host firewall, not the code |

No `.env` loader exists in either service, no configuration file is read, and the root `.gitignore` contains only `.DS_Store`, so no secret pattern is excluded from version control. The service's own run book states the credential contract instead: `WAREHOUSE_API_KEYS` holds comma-separated `callerId:token` pairs supplied by the operator at process start, and an unset or unusable value is fail-closed behaviour rather than a fault (`services/warehouse-catalogue-api/README.md` lines 13–19). **Derived minimum:** the registry must be injected from the host environment or a supervisor-owned environment file outside the repository, and the `.gitignore` must exclude `.env`, `*.pem` and `*.key` before the first real secret exists.

**Environment promotion strategy.** There are no environments to promote between. No development, staging or production profile exists, no per-environment configuration file exists, and no artefact is produced that could differ between them (§8.5.1). The single promotion lever is the gitlink pin: advancing a child service is a parent commit that rewrites the gitlink, exactly as parent commit `2f834d2` did when it moved the warehouse pin to introduce the shipment authorization contract. Because the same source runs everywhere and only environment variables change, two deployments of the same pin cannot be distinguished from anything the repository records; the WAREHOUSE_API_KEYS registry is the one input that materially changes behaviour, and it is invisible to any artefact.

**Backup and disaster recovery.** No backup mechanism exists and none can be added without a persistence tier.

| DR parameter | Delivered reality | Evidence |
| --- | --- | --- |
| Backup artefact | None — no dump, snapshot, export or replication route | No `DELETE`, no order listing and no shipment listing route; `src/server.js` lines 77–128; `app/main.py` lines 21–73 |
| Recovery point objective | The entire dataset: every user, product, order, inventory item and shipment | Module-level `users`, `products`, `orders` (`app/main.py` line 6) and `inventory`, `shipments` (`src/server.js` lines 6–7) |
| Recovery time objective | Install dependencies and restart; ready in 245 ms / 127 ms once installed | Measured against the pinned versions |
| Restore procedure | Re-entry of data by hand | No route re-imports a record |

One partial salvage path exists and is worth naming because it is the only one: `GET /products` returns the whole catalogue (`app/main.py` lines 46–48) and `GET /inventory` returns the whole inventory (`src/server.js` line 90), so those two collections can be captured before a restart and re-posted afterwards. Users, orders and shipments have no listing route at all, so they cannot be salvaged by any means the API exposes. A textual sweep for `backup|snapshot|replica|failover|restore|disaster|retention|persist` across both service trees returns no hit.


## 8.2 Cloud Services


**No cloud service is used, and none is referenced.** Both services are self-contained processes whose only runtime needs are a language interpreter, an installed dependency tree and a TCP port; neither authenticates to a provider, resolves a managed endpoint or holds a provider credential.

| Cloud capability class | Used | Evidence |
| --- | --- | --- |
| Compute runtime, containers or serverless | No | No descriptor for any provider; no `Dockerfile`, workflow or manifest to submit one |
| Managed database, cache or queue | No | No database driver in either manifest; state is module-level dictionaries and Maps |
| Object storage, DNS, CDN or ingress | No | No client library, no hostname, no certificate, no proxy configuration in the tree |
| Secrets manager, KMS or identity provider | No | The one credential is `WAREHOUSE_API_KEYS` in the process environment (`src/server.js` line 53) |
| Observability, CI or logging SaaS | No | No telemetry or CI integration dependency; no workflow file exists |

Two facts justify skipping the mandatory cloud content rather than deferring it. First, the dependency surface is entirely libraries: four exact Python pins (`fastapi==0.115.6`, `uvicorn==0.34.0`, `pytest==8.3.4`, `httpx==0.28.1`) and one Node dependency (`express` 4.21.2 per `package.json` line 6), with no client for any provider service among them. Second, a textual sweep of both service trees for `aws|gcp|azure|s3|lambda|kube|helm|terraform` returns zero hits, so no region, credential shape, bucket name or endpoint can be inferred. There is accordingly no provider selection to justify, no core-service inventory to version, no high-availability design, no cost-optimisation strategy grounded in a bill and no provider-specific compliance control to describe. Cost itself is covered as a derived planning model in §8.6, because the repository has no billing artefact of any kind.

**Derived constraints if a provider is introduced.** The workload shape fixes what may be chosen, and four of its properties rule out common managed options. Each service must run as a long-lived process on a mutable port binding (`src/index.js` lines 2–3; documented uvicorn invocation), so a platform that suspends or scales to zero would reset the in-memory dataset on every cold start. Each instance must be a single replica, because a second replica would hold its own divergent stock and shipment Maps (`src/server.js` lines 6–7). No persistent volume is required for the code to work, but one becomes mandatory for any durability objective, since no state survives a restart today. And because neither service calls the other, no private network peering, service mesh or discovery layer is needed between them; the only network dependencies are the two package registries and the GitHub remotes at install time (`.gitmodules` lines 1–6).


## 8.3 Containerization


**No containerization is used.** The checkout contains no `Dockerfile`, `.dockerignore`, `docker-compose*` file, image reference, registry hostname or base-image pin, and no build step that could produce an image: `package.json` declares only `start` and `test` scripts (line 5), and the Python side has no `setup.py`, `pyproject.toml` or `MANIFEST.in`.

The reason is that there is nothing to package beyond source. Both services execute directly from the checked-out files — plain CommonJS under `services/warehouse-catalogue-api/src/` and a plain `app` package under `services/customer-orders-api/app/` — and each install manifest is the complete definition of its dependency tree. With no compiled artefact, no generated code and no configuration file to bake in, an image would add a distribution channel without changing what runs. Container-specific requirements such as platform selection, base-image strategy, image versioning, layer optimisation and registry scanning therefore have no delivered counterpart to document; §3.6.4 records the same absence from the toolchain viewpoint.

Two measured properties bound any future packaging effort, and both are stated as facts rather than as design. The Python install tree is 35 MB across 22 distributions and includes one compiled extension, so the base image must carry a `pydantic_core` wheel matching the interpreter ABI (observed as a CPython 3.12 x86-64 build); the Node install tree is 4.3 MB across 67 packages, so a Node base image needs only to be new enough for `AbortSignal.any`, which affects the test suite rather than the server. Image identity would have to be keyed to the gitlink pins (`04259f8…`, `5b36be8…`), because those are the only version markers the repository maintains: `package.json` line 3 states a static `1.0.0` and no Python version is declared anywhere. Container image scanning, signature verification and registry policy are absent along with every other supply-chain control (§6.4.6.2, SEC-31).


## 8.4 Orchestration


**No orchestration is required, and none is configured.** There is no cluster to describe: no Kubernetes manifest, Helm chart, ECS task definition, Nomad job or compose file exists, and a sweep of the tree for `kube|helm|ecs` returns no hit. Each service is a single foreground process started by one command, and the two are independent — neither calls the other, so there is no service discovery requirement, no ordering constraint and no east-west traffic to route.

| Orchestration concern | Delivered position | Why it does not apply |
| --- | --- | --- |
| Cluster architecture, nodes, namespaces | None | Two processes; no scheduler, no node pool, no control plane |
| Service deployment strategy | None | Deployment is stop-then-start of one process (§8.5.2) |
| Auto-scaling and replica policy | None, and invalid as designed | Each replica would hold its own `inventory`, `shipments`, `users`, `products` and `orders` containers (`src/server.js` lines 6–7; `app/main.py` line 6), so replicas would disagree instead of sharing load |
| Resource allocation, limits, quotas | None | No manifest exists to carry a request, limit or quota |
| Health-probe wiring | None, though the endpoints exist | `GET /health` on each service returns a constant 200 (`app/main.py` lines 21–23; `src/server.js` line 77); no orchestrator consumes it |
| Graceful termination | Absent | No signal handler, no `server.close`, no drain logic in either service; the end-to-end harness relies on SIGTERM ending the child immediately (`test/e2e/shipment-flow.test.js` lines 119–137) |

Because termination is immediate, in-flight requests are dropped at restart and nothing flushes; that is harmless only because nothing is durable to flush. **Derived minimum for any orchestrator:** one replica per service, no horizontal scaling, a liveness probe on `GET /health` with a startup grace longer than the measured 245 ms / 127 ms ready time, a termination grace period short enough to accept instant loss of state, and an externally injected `WAREHOUSE_API_KEYS` value whose change requires a restart rather than a rollout (§6.4.2.4). Any of these settings lives outside the repository; none exists in it.


## 8.5 CI/CD Pipeline


No pipeline exists. The checkout holds no CI configuration of any kind — no `.github/` directory, no GitLab, Jenkins, CircleCI or Azure Pipelines file, and not a single `*.yml` or `*.yaml` file anywhere in the three trees — so build and deployment are both performed by hand on the operator's workstation. The sub-sections below record what the two manual stages consist of, the toolchain and dependency inputs they consume, and the derived minimum a pipeline would need in order to reproduce them.

### 8.5.1 Build Pipeline

**Source control triggers.** There are none. No push, tag, merge-request or schedule hook is wired to anything: the only trigger is a human running `git clone --recurse-submodules` (or `git submodule update --init` in an existing checkout), which materialises each child at the commit its gitlink names. The parent history shows merges arriving with no gate at all — `a71aaaf` is a pull-request merge in a tree that contains no workflow — and `.gitmodules` lines 1–6 pin no branch, so a clone reproduces source but nothing checks it.

**Build environment requirements.** No compilation stage exists on either side: there is no `build` script in `package.json` line 5, no TypeScript, bundler or minifier configuration, and no Python packaging metadata, so the "build" is dependency installation plus the two test suites.

| Requirement | Version needed | Version observed | Basis |
| --- | --- | --- | --- |
| Python interpreter | ≥ 3.10 | 3.12.3 | `pydantic` 2.14.4 and `anyio` 4.16.0 declare `Requires-Python >=3.10`; `pydantic_core` ships a compiled wheel |
| Node.js runtime | ≥ 18.17 or ≥ 20.3 | v22.23.5 | The suite uses `AbortSignal.any` (`test/e2e/shipment-flow.test.js` lines 91–96); no `engines` field constrains it |
| npm | Any version bundled with the runtime | 11.21.3 | No npm version is pinned anywhere |
| pip and venv | Any current pip | pip 25.3 | `requirements.txt` carries no options, hashes or `-r` includes |
| git | Any version supporting submodules | 2.43.0 | `.gitmodules` composition; `--recurse-submodules` is required for a complete tree |

**Dependency management.** Every direct dependency is exact-pinned, and nothing else about resolution is fixed.

| Dependency | Version | Declared in | Resolution notes |
| --- | --- | --- | --- |
| `fastapi` | 0.115.6 | `requirements.txt` line 1 | Runtime and test pins share one flat file |
| `uvicorn` | 0.34.0 | `requirements.txt` line 2 | ASGI server; single worker as documented |
| `pytest` | 8.3.4 | `requirements.txt` line 3 | Test runner only; no `pytest.ini` or `conftest.py` |
| `httpx` | 0.28.1 | `requirements.txt` line 4 | Transport for FastAPI's `TestClient` (`tests/test_routes.py` line 1) |
| `express` | 4.21.2 | `package.json` line 6 | Sole runtime dependency; `devDependencies` empty (line 7) |
| Transitive, Python | 18 distributions | Resolved at install time | Includes starlette 0.41.3, pydantic 2.14.4, anyio 4.16.0, pydantic_core 2.50.2 |
| Transitive, Node | 67 packages | Resolved at install time | No lockfile in the tree; `npm install` writes an untracked `package-lock.json` |
| Submodule remotes | Two HTTPS URLs | `.gitmodules` lines 1–6 | `github.com/lakshya-blitzy`, plus the parent repository itself |

Two properties make these installs non-reproducible. No lockfile, hash list or constraint file is committed, so transitive versions float between builds; and the pins mix runtime and test dependencies in one Python file, so a production install can select neither a narrower nor a wider set without editing `requirements.txt`. Both installs were measured: 22 pip entries in a 35 MB virtual environment and 67 npm packages in 4.3 MB of `node_modules`.

**Artifact generation and storage.** No artefact is produced or stored. What executes is the checked-out source, so there is no package, wheel, tarball, image or checksum to publish, and no registry, bucket or artefact repository is configured. The only build outputs are local and untracked: the Python virtual environment, `node_modules/`, `__pycache__/` and `.pytest_cache/` — and the root `.gitignore` excludes only `.DS_Store`, which is why an untracked `tests/__pycache__/` directory is visible in the order service's working tree.

**Quality gates.** The only executable verification in the repository is the two test suites, and neither is wired to a merge, a tag or a release:

| Suite | Command | Measured result | Coverage of the API |
| --- | --- | --- | --- |
| Customer Orders API | `pytest -q` | 4 passed in 0.18 s (0.51 s wall) | 4 of 7 operations; no test of order creation success, login success or the `GET /products` listing |
| Warehouse Catalogue API | `npm test` (`node --test`) | 12 passed, 278.7 ms | All 6 operations, incl. the credential suite T1–T10 and a spawned-process end-to-end journey |

No linter, formatter, type checker, static-analysis scanner, dependency-vulnerability scan, secret scan or coverage threshold is declared or configured, so a change that breaks every untested behaviour passes every gate that exists. **Derived minimum build pipeline:** one job per service on a Node 22 and Python 3.12 image, running `pip install -r requirements.txt` then `pytest -q`, and `npm install` then `npm test`, with a lockfile generated and committed as a prerequisite step; each job's measured runtime is under a second once dependencies are cached, so cost is dominated by dependency download rather than test execution.

### 8.5.2 Deployment Pipeline

**Deployment strategy.** None is implemented, and the only strategy the system can support is stop-then-start of a single process per service.

| Strategy | Delivered | Why it is out of reach as designed |
| --- | --- | --- |
| Blue-green | No | A second environment would start with empty stores, so cutting over discards every record created since the first instance started |
| Canary or weighted traffic split | No | No proxy, ingress or traffic manager exists to split traffic, and the two instances could not agree on stock |
| Rolling update | No | No orchestrator, no replica set, no readiness gate to sequence pods or instances |
| Recreate (stop, start) | The only workable pattern | Two launch commands; measured ready 245 ms and 127 ms after start |

**Environment promotion workflow.** There is no workflow, because there are no environments (§8.1.2). The closest delivered mechanism is pin promotion: a child service at a newer commit is adopted by committing the new gitlink in the parent and running `git submodule update --init` on each host, which is exactly how the warehouse service's authorization contract reached the parent (`2f834d2`). Nothing in that mechanism distinguishes development from production, validates the pin before adoption, or records which pin a running host carries.

**Rollback procedures.** Rollback is a source operation followed by a restart, and it cannot restore data.

| Failure | Rollback action | What it restores | What it cannot restore |
| --- | --- | --- | --- |
| A child commit is bad | `git -C services/<child> checkout <previous-sha>` or reset the parent and `git submodule update --init` | The previous source tree | Any record created since the restart |
| Dependencies resolve badly | Delete the virtual environment or `node_modules` and reinstall from the manifests | A working install tree | — (floating transitives mean the reinstall may differ again) |
| The wrong pin is deployed | `git submodule update --init` from the pinned parent, then `git rev-parse HEAD` in the child to confirm | Reproducible source | — |
| State is lost | No action exists | Nothing | Users, products, orders, inventory and shipments, unrecoverably (§8.1.2) |

**Post-deployment validation.** Three checks are available, all of them manual, and one of them is materially weaker than it appears.

- **Liveness:** `GET /health` returns 200 `{"status": "ok"}` on both services. The handler reads no store (`app/main.py` lines 21–23; `src/server.js` line 77), so a green probe proves the process is listening, not that it is configured.
- **Startup evidence:** the Python service prints `Application startup complete.` and `Uvicorn running on http://<host>:<port>`; the warehouse service prints `warehouse API listening on <port>` (`src/index.js` line 3). Absence of these lines within a fixed window is the only reliable startup-failure signal.
- **Smoke calls:** anonymous `GET /inventory` must answer 200, and `GET /shipments/anything` must answer 401 without a credential (`src/server.js` lines 90, 107). The 401 is the check that catches the warehouse fault no probe can see: with `WAREHOUSE_API_KEYS` unset or unusable, `/health` and both inventory routes keep answering while all three shipment operations refuse every caller (`README.md` line 19).

**Release management process.** There is no release process: no tags, no changelog, no release notes, no version bump practice and no artefact to sign. The only version markers are `package.json` line 3 (`"version": "1.0.0"`, unchanged across the warehouse service's eleven commits) and the gitlink pins; the order service has no version field at all and a single-commit history (`04259f8`).

One defect must be corrected in any deployment procedure before a pipeline can be trusted: `package.json` line 5 defines `start` as `node src/server.js`, and that module only builds and exports the Express app (`module.exports = app`, `src/server.js` line 130) without calling `listen`. Verified in this environment, `npm start` prints the npm banner and exits with status 0 and no bound port, while `PORT=<port> node src/index.js` prints `warehouse API listening on <port>` and stays resident. A pipeline that launches the service through `npm start` deploys a process that never serves traffic and whose health check can never pass.


## 8.6 Infrastructure Monitoring


The system emits three operational signals and no monitoring infrastructure consumes any of them; the operational design, metric definitions, alert rules `MON-01`–`MON-10` and incident procedures belong to §6.5. This sub-section owns the host-side view those procedures depend on: which resource, performance, cost, security and audit signals exist at the infrastructure layer, and what an operator must add because nothing in the repository carries them.

**Resource monitoring.** No agent, exporter, sidecar, scrape endpoint or dashboard definition exists, so resource state is visible only through the host's own tooling.

| Signal | Delivered form | Evidence |
| --- | --- | --- |
| Liveness | `GET /health` → 200 with the constant body `{"status": "ok"}` on both listeners | `app/main.py` lines 21–23; `src/server.js` line 77 |
| Startup record | One unstructured line, warehouse service only | `src/index.js` line 3 |
| Request record | uvicorn 0.34.0 default access and startup lines; nothing per request on the Node service | Verified against the pinned versions |
| CPU, memory, file descriptors, event-loop lag | None — no runtime introspection call exists in either service | No `process.memoryUsage`, `os.getpid` or equivalent in either tree |
| Process supervision state | None — no unit file, `Procfile` or supervisor configuration in the tree | Full-tree inventory |

**Performance metrics collection.** The services cannot report their own duration, because neither reads a clock and the access line carries no duration field. The numbers below were measured for this specification against the pinned versions and are the only baseline that exists; the running system emits none of them.

| Measurement | Customer Orders API | Warehouse Catalogue API | Basis |
| --- | --- | --- | --- |
| Resident memory | 42 MB, 1 thread | 63 MB, 7 threads | Single process each, idle |
| Time to first 200 on `/health` | 245 ms | 127 ms | From process spawn, 50 ms poll granularity |
| `/health` latency | 13.8 ms | 5.5 ms | One loopback request against an idle process |
| Test-suite duration | 0.18 s in-suite, 0.51 s wall | 278.7 ms in-suite, 0.31 s wall | 4 and 12 cases |

Because both datasets grow for the process lifetime with no eviction and no listing route for orders or shipments, the resource signal that matters most — record count and resident-set growth — is the one the code cannot produce (§6.5.3.5). **Derived minimum:** an external liveness poll per service, host-level CPU and memory collection, and a supervisor that records exit status; all three live outside the repository and none requires a code change.

**Cost monitoring and optimisation.** No billing integration, budget, quota or tagging convention exists; cost is therefore unobservable from the system and must be modelled. The estimate below is **derived** from the measured footprint and stated as a planning range with its assumptions exposed, not as a vendor quotation; unit prices move, so any figure must be re-confirmed against a current price list before it is committed to.

| Cost item | Derived quantity | Planning assumption | Monthly range (USD) |
| --- | --- | --- | --- |
| Compute for both services | 1–2 vCPU, 1–2 GB, 730 h | Shared small instance at 0.02–0.05 per vCPU-hour | 15–37 |
| TLS termination and DNS | One certificate, one zone | ACME certificate, minimal hosted zone | 0–2 |
| External liveness probing | 2 targets at 30 s interval | Entry-tier uptime service, or free on the same host | 0–5 |
| Retained console output | Under 1 GB per month | Two low-traffic services, 30-day retention | 0–5 |
| CI execution | Under 1 minute per pipeline run | Both suites finish in under a second once dependencies are cached | 0 |
| Image storage, if containerised | Two images in the low hundreds of MB | Derived from the 35 MB and 4.3 MB install trees | 0–1 |

Three optimisation levers follow from the measurements rather than from a bill. Consolidating both services on one host costs almost nothing in memory — 105 MB combined — and removes a network hop between them. There is no data tier, cache, queue or CDN to right-size, so the recurring bill is essentially compute and nothing else. And the fixed costs that dominate small deployments (a load balancer, a managed database, an observability stack) are all avoidable here precisely because the system has no persistence, no replica and no metric surface to operate; the same absences are why the availability and durability objectives in §6.5.3.4 cannot be met.

**Security monitoring.** None exists at the infrastructure layer, and the surfaces that would feed it are absent rather than misconfigured: no authentication or authorization denial is recorded (`src/server.js` lines 42–58, 111–123 write nothing), no access log exists on the Node service, no rate limiter or WAF is configured, and no transport encryption means no TLS handshake or cipher evidence exists either. Exposure is decided entirely by the bind address and the host firewall, and the two services differ: the order service is documented on `127.0.0.1:8000` (`services/customer-orders-api/README.md` line 7) and observed bound to IPv4 loopback, while the warehouse service binds the unspecified IPv6 address `::` on every interface because `app.listen(port)` passes no host (`src/index.js` line 3) — observed as `:::<port>`. On a shared host that makes the warehouse inventory routes, which are deliberately anonymous, reachable by any peer that can reach the port. Security monitoring requirements and their control dispositions are itemised in §6.4.6.2 (`SEC-27`, `SEC-29`, `SEC-30`).

**Compliance auditing.** No audit trail, retention rule, access record or record timestamp exists in either service, so no compliance question about who did what, when, can be answered from the system's own output (§6.4.3.5). The infrastructure-level consequence is narrower and actionable: the first audit-capable artefact is durable capture of each process's stdout and stderr with a retention period, which requires a supervisor-managed log destination — a host configuration the repository does not define. Until that exists, the only evidence a deployment can produce is console scrollback, and it disappears with the host.


## 8.7 Infrastructure Diagrams


Four views follow. Each is drawn from the delivered tree and the measurements in §8.1.1; a dotted edge into a node labelled absent is the finding, not an annotation, and every derived element is marked as such in the prose that precedes it.

**Figure 8.7-1 — Infrastructure architecture as delivered.** Solid boxes are the only components that exist: two processes, each holding its state in process memory, configured by an operator-supplied environment. The absent block is the entire infrastructure layer the specification's remaining areas would describe.

```mermaid
flowchart TB
  subgraph OPERATOR["Operator-supplied environment, outside the repository"]
    HOST["Single host or VM<br/>Python 3.10+ and Node.js 18.17+ and git"]
    ENVV["WAREHOUSE_API_KEYS registry and PORT"]
    FW["Host firewall and TLS terminator<br/>no artefact in the repository"]
  end
  subgraph DELIVERED["Processes the repository defines"]
    PY["customer-orders-api<br/>uvicorn 0.34.0, one worker<br/>127.0.0.1:8000 as documented"]
    ND["warehouse-catalogue-api<br/>node src/index.js<br/>PORT or 3000, all interfaces"]
    PYM[("users, products, orders dicts<br/>process memory only")]
    NDM[("inventory and shipments Maps<br/>process memory only")]
  end
  subgraph ABSENT["Absent from the checkout"]
    IAC["Infrastructure as code"]
    REG["Image registry and images"]
    PIPE["CI and CD pipeline"]
    MON["Metrics, log shipping, alerts"]
    DATA["Database, backup, replica"]
  end
  PY --> PYM
  ND --> NDM
  ENVV -.->|"read per request"| ND
  FW -.->|"no control in code"| PY
  FW -.->|"no control in code"| ND
  IAC -.->|"would provision"| HOST
  REG -.->|"would package"| PY
  REG -.->|"would package"| ND
  PIPE -.->|"would gate"| HOST
  MON -.->|"would observe"| PY
  MON -.->|"would observe"| ND
  DATA -.->|"would persist"| PYM
  DATA -.->|"would persist"| NDM
```

**Figure 8.7-2 — Deployment workflow as delivered.** The whole path is manual: clone the superproject with its two pins, install twice, run both suites by hand, start each process with its documented command, then verify. Durations are measured. The dotted branch records the one command that must not be used, because it exits without serving.

```mermaid
flowchart LR
  C["git clone --recurse-submodules<br/>pins 04259f8 and 5b36be8"] --> I1["pip install -r requirements.txt<br/>35 MB, 22 distributions"]
  C --> I2["npm install<br/>4.3 MB, 67 packages, no lockfile"]
  I1 --> T1["pytest -q<br/>4 cases, 0.18 s"]
  I2 --> T2["npm test<br/>12 cases, 278.7 ms"]
  I1 --> S1["uvicorn app.main:app --host 127.0.0.1 --port 8000<br/>ready in 245 ms"]
  I2 --> S2["set PORT and WAREHOUSE_API_KEYS, then node src/index.js<br/>ready in 127 ms"]
  T1 --> G["Gate: manual only<br/>nothing blocks a merge"]
  T2 --> G
  S1 --> H["GET /health expects 200 status ok"]
  S2 --> H
  H --> SM["Smoke: GET /inventory 200, GET /shipments/x 401"]
  SM --> LIVE["Serving: one instance per service, state in memory"]
  NPMS["npm start, package.json line 5"] -.->|"runs node src/server.js"| DEFECT["Exits 0 with no listener bound"]
```

**Figure 8.7-3 — Environment promotion flow (derived).** No environment profile, artefact or approval gate exists, so the only delivered lever is the gitlink pin; the dotted nodes are the promotion machinery a deployment must supply.

```mermaid
flowchart LR
  subgraph DEV["Development: local working copy"]
    D1["Edit a child service"]
    D2["pytest -q or npm test by hand"]
  end
  subgraph PIN["Promotion lever: the gitlink pin"]
    P1["Parent commit rewrites the gitlink<br/>example: 2f834d2 moved the warehouse pin"]
    P2["git submodule update --init on each host"]
  end
  subgraph STG["Staging: same source, different variables"]
    S1["PORT and WAREHOUSE_API_KEYS typed by the operator"]
    S2["No profile or config file distinguishes the environment"]
  end
  subgraph PRD["Production: same source, same pin"]
    R1["Stop then start the process"]
    R2["Rollback: previous gitlink plus restart<br/>no artefact and no data to restore"]
  end
  D1 --> D2
  D2 --> P1
  P1 --> P2
  P2 --> S1
  S1 --> S2
  S2 --> R1
  R1 --> R2
  ART["Immutable artefact promotion"] -.->|"absent"| P2
  GATE["Automated approval gate"] -.->|"absent"| R1
```

**Figure 8.7-4 — Network architecture as delivered.** The two listeners differ in exposure, and no terminator, proxy or header control stands in front of either. Install-time egress to two registries and two GitHub remotes is the only outbound traffic the system needs.

```mermaid
flowchart LR
  subgraph NET["Network as delivered"]
    CL["Any peer that can reach the host"]
    LB["TLS terminator, ingress or WAF<br/>absent"]
    PYPORT["127.0.0.1:8000<br/>IPv4 loopback only"]
    NDPORT[":::3000 by default<br/>unspecified IPv6, all interfaces"]
  end
  subgraph SVC["Listeners"]
    PYS["Customer Orders API<br/>7 routes, no credential on any"]
    NDS["Warehouse Catalogue API<br/>6 routes, 3 behind a bearer check"]
  end
  subgraph EXT["Install-time egress only"]
    PYPI["PyPI: four exact pins"]
    NPM["npm registry: express 4.21.2"]
    GH["GitHub over HTTPS: two submodule remotes"]
  end
  CL -->|"reachable, cleartext HTTP"| NDPORT
  CL -.->|"blocked by loopback binding"| PYPORT
  CL -.->|"nothing to pass through"| LB
  LB -.-> PYPORT
  LB -.-> NDPORT
  PYPORT --> PYS
  NDPORT --> NDS
  PYPI -.->|"install time"| PYS
  NPM -.->|"install time"| NDS
  GH -.->|"clone time"| PYS
```

The four figures say one thing together: the repository fully defines two programs and nothing about the hosts they run on, so every box in the absent blocks — provisioning, packaging, gating, observing and persisting — is work a deployment must supply, in the order §8.5.1 and §8.6 set out.


## 8.8 References


**Repository files and folders.**

- `README.md` — the parent scan contract, stating the repository is intentionally metadata-only with no application source or tests of its own; the basis for the "no infrastructure of its own" determination and for the absence of any stated operational target.
- `.gitmodules` — the two submodule stanzas, their paths and the two HTTPS GitHub remotes in the `lakshya-blitzy` organisation; the only external network dependencies the system has.
- `.gitignore` — the single `.DS_Store` entry, establishing that no secret pattern, dependency tree or build output is excluded.
- `services/` — the folder holding two deployables and no compose file, workspace manifest, shared configuration or orchestration artefact.
- `services/customer-orders-api/` — five tracked files: the app package, one test module, the manifest and the run book; the inventory that establishes the absence of a Dockerfile, configuration file, service unit or pipeline.
- `services/customer-orders-api/requirements.txt` — the four exact pins (`fastapi==0.115.6`, `uvicorn==0.34.0`, `pytest==8.3.4`, `httpx==0.28.1`) with no lockfile, hashes or dev/prod split.
- `services/customer-orders-api/README.md` — the documented launch command binding loopback port 8000 (line 7), the documented test command, and the `## Deliberate analysis gaps` statement.
- `services/customer-orders-api/app/main.py` — the module-level `users`, `products`, `orders` stores (line 6), the constant `/health` handler (lines 21–23), the plaintext password storage (line 30), the unauthenticated status surface and the in-place stock decrement (line 59); source of the resource, DR and exposure findings.
- `services/customer-orders-api/tests/test_routes.py` — the four pytest cases, the `httpx`-backed `TestClient` import (line 1) and the health assertion (lines 11–12).
- `services/warehouse-catalogue-api/` — seven tracked files including the source, the three test modules, the manifest and the run book.
- `services/warehouse-catalogue-api/package.json` — `private: true`, version `1.0.0` (line 3), the `start` and `test` scripts (line 5) and the single runtime dependency (`express` 4.21.2, line 6) with empty `devDependencies` (line 7); source of the `npm start` defect.
- `services/warehouse-catalogue-api/README.md` — the credential contract and fail-closed behaviour (lines 13–19), which makes a green health probe compatible with a refused shipment operation.
- `services/warehouse-catalogue-api/src/index.js` — the `PORT` default of 3000 (line 2), the host-less `app.listen` call and the single `console.log` startup banner (line 3).
- `services/warehouse-catalogue-api/src/server.js` — the module-level `inventory` and `shipments` Maps (lines 6–7), the per-request registry parse from the process environment (lines 12–28, 53), the constant `/health` handler (line 77), the guard clauses, and `module.exports = app` (line 130) with no `listen` call.
- `services/warehouse-catalogue-api/test/routes.test.js` — the in-process health contract on an ephemeral port (lines 7–17), evidence the app object is importable without a listener.
- `services/warehouse-catalogue-api/test/security.test.js` — the ten credential and ownership cases T1–T10 and the module-load registry fixture (line 8), evidence that the authorization contract is exercised rather than assumed.
- `services/warehouse-catalogue-api/test/e2e/shipment-flow.test.js` — the spawned-process journey: the reserved port, the child environment carrying `PORT` and `WAREHOUSE_API_KEYS` (lines 43), the bounded readiness poll (lines 71–110) and the signal-based teardown (lines 119–137); source of the launch path, the ready-time shape and the interrupt-handling finding.
- `blitzy/documentation/Project Guide - 673c8750-a8b3-4a32-9698-22dc6c358cff.md` — the in-repository development guide: system prerequisites (Node 22.x/npm 11.x, Python 3.13 venv, git with submodules), the `node src/index.js` launch instead of `npm start`, the `WAREHOUSE_API_KEYS` configuration step and the post-deployment smoke checks.
- `blitzy/documentation/Technical Specifications.md` — the previously drafted specification, which documents the warehouse service at the earlier pin `f9f72d1` with a 53-line `src/server.js`; the statements in this section follow the pinned tree (`5b36be8`, 130 lines), consistent with §6.4 and §6.5.

**Runtime evidence gathered against the pinned versions.** All measured values in this section were observed, not inferred: dependency trees installed from the two manifests in a scratch copy outside the repository (22 pip distributions in a 35 MB virtual environment; 67 npm packages in 4.3 MB); resident set, thread count, time to first successful `GET /health` and loopback health latency sampled from the running processes; listener addresses read from `/proc/net/tcp` and `/proc/net/tcp6` (IPv4 loopback for the order service, the unspecified IPv6 address for the warehouse service); the startup banners captured verbatim; `npm start` observed exiting with status 0 and no bound port; `PORT=abc node src/index.js` observed printing `listening on abc`; and both suites run (`pytest -q`: 4 passed in 0.18 s; `node --test`: 12 passed in 278.7 ms).

**Web sources.** No external web source was used for this section. Framework and runtime behaviour was confirmed by running the pinned versions rather than by consulting documentation, and the cost figures in §8.6 are derived planning estimates with their unit assumptions stated, not vendor quotations.


# 9. Appendices

## 9.1 Additional Technical Information

The inputs for this specification carried no narrative context and no attachments; the only user-supplied material is the two project guides and the earlier specification draft that sit inside the repository under `blitzy/documentation/`. Everything below is therefore repository-derived detail that sections 1 to 8 state in argument form but never consolidate into lookup form: the artefact inventory, the exact analysis coordinates, the verbatim wire literals a client must match, the stored record shapes with their optional keys, the measurements taken during verification, the command set that reproduces them, the places where delivered artefacts contradict each other, the specification's own identifier prefixes, and the complete configuration surface. Every value traces to a tracked file or to a verification run of the pinned commits.

Two properties hold for the whole appendix. No new behaviour is asserted: each value is either read from a tracked file or measured against the pinned commits. And no value is normative unless the section that owns the subject says so — these are reference registers, not additional requirements.

### 9.1.1 Register Index and Scope

| Register | What it consolidates | Owning discussion |
| --- | --- | --- |
| 9.1.2 Artefact manifest | All 15 tracked files with byte and line counts, plus the two gitlinks and three documentation artefacts | §1.2.2 |
| 9.1.3 Analysis coordinates | The commits, branches and remotes every claim is bounded to | §2.4.6 (MR-003), §2.4.7 (AS-001) |
| 9.1.4 Wire literals | Every response body a client can receive, verbatim, with status and byte length | §4.4.2 |
| 9.1.5 Record shapes | Stored fields, response projections and which keys are conditional | §4.4.1, §6.2 |
| 9.1.6 Verified measurements | Install, suite and startup quantities from runs of the pinned commits | §3.3, §6.6 |
| 9.1.7 Reproduction set | The command sequence that produced §9.1.6, with its observed outcome per step | §3.6, §8.5 |
| 9.1.8 Discrepancy register | Where two delivered artefacts disagree, with the resolution | §2.4.6, §9.1.2 |
| 9.1.9 Identifier register | The specification's own ID prefixes and what each names | §2.4.1, §2.5 |
| 9.1.10 Configuration surface | Every input a running process reads, its default and its failure mode | §8.1, §8.2 |

### 9.1.2 Repository Artefact Manifest

The codebase is 15 tracked files holding 41,473 bytes and 939 newline-terminated lines, mounted as two gitlinks, plus three tracked documentation artefacts. Nothing else is tracked; the `.pytest_cache/` directory and `tests/__pycache__/` in the working copy are untracked residue of in-place test runs.

| Path | Bytes | Lines | Role |
| --- | --- | --- | --- |
| `.gitignore` | 10 | 1 | Parent: the single `.DS_Store` entry |
| `.gitmodules` | 332 | 6 | Parent: two submodule stanzas, path and URL only |
| `README.md` | 632 | 10 | Parent: the "Submodule Scan Fixture" statement of intent |
| `services/customer-orders-api/README.md` | 636 | 13 | Order service: run, test and analysis-gap notes |
| `services/customer-orders-api/requirements.txt` | 61 | 4 | Order service: four exact pip pins |
| `services/customer-orders-api/app/__init__.py` | 0 | 0 | Order service: package marker, no code |
| `services/customer-orders-api/app/main.py` | 2,260 | 73 | Order service: the entire HTTP surface |
| `services/customer-orders-api/tests/test_routes.py` | 898 | 26 | Order service: four route cases |
| `services/warehouse-catalogue-api/README.md` | 2,162 | 24 | Warehouse: run book, credential contract, gaps |
| `services/warehouse-catalogue-api/package.json` | 216 | 8 | Warehouse: manifest, two scripts, one pin |
| `services/warehouse-catalogue-api/src/index.js` | 147 | 3 | Warehouse: bootstrap and the only `listen` call |
| `services/warehouse-catalogue-api/src/server.js` | 5,841 | 130 | Warehouse: Express app, credential middleware, projection |
| `services/warehouse-catalogue-api/test/routes.test.js` | 614 | 17 | Warehouse: in-process health contract |
| `services/warehouse-catalogue-api/test/security.test.js` | 16,937 | 372 | Warehouse: ten-case authorization oracle |
| `services/warehouse-catalogue-api/test/e2e/shipment-flow.test.js` | 10,727 | 252 | Warehouse: spawned-process journey |

The remaining tracked entries are two gitlinks and three documents: `services/customer-orders-api` and `services/warehouse-catalogue-api` (mode `160000`), `blitzy/documentation/Project Guide - 20e74bb0-….md` (46,581 bytes, 465 lines), `blitzy/documentation/Project Guide - 673c8750-….md` (46,536 bytes, 450 lines) and `blitzy/documentation/Technical Specifications.md` (878,312 bytes, 8,390 lines). The parent tracks 8 entries in total, the order child 5 files and the warehouse child 7 files.

### 9.1.3 Analysis Coordinates

| Item | Value | Source |
| --- | --- | --- |
| Parent `HEAD` | `a71aaaf3b7bb930b2f12b3e7c1313712b62ad658` ("Merge pull request #6") | `git rev-parse HEAD` |
| Order-service gitlink | `04259f8` — `04259f82d5a8f87ff9d81d5fdd1dfdefaee4e564`, single-commit history | `git ls-tree HEAD services/` |
| Warehouse-service gitlink | `5b36be8` — `5b36be8fb3781824eb88faa15f934199c2178704`, 11 commits on branch `2511_01` | `git ls-tree HEAD services/` |
| Clone URLs | `child_one_repo_of_submodule_ABK_7598.git`, `child_two_repo_of_submodule_ABK_7598.git`, both HTTPS, `lakshya-blitzy` organisation | `.gitmodules` lines 1-6 |
| Declared submodule keys | `path` and `url` only — no `branch`, `update`, `shallow`, `fetchRecurseSubmodules` or `clone-depth` | `.gitmodules` |
| Pins recorded by name in the specification | `04259f8` (order), `5b36be8` (warehouse) | §1.2.1, §2.4.7 (AS-001) |
| Historical commit referenced by the repository's own draft | `f9f72d1` — a 53-line, unauthenticated `src/server.js` | `blitzy/documentation/Technical Specifications.md`; §2.4.6 (MR-003) |

Materialisation is `git submodule update --init` or `git clone --recurse-submodules`; the pinned commit, not the child branch tip, defines the system described here. The child branch carries 11 commits, so a branch-head reading describes a different service from the one the parent pins.

### 9.1.4 Wire Literal Register

Every string below was observed in a response from the pinned code, with its byte length measured on the body. A client that matches on a body should match the full literal, not a prefix. Express answers with `application/json; charset=utf-8` on every route-level response and sets a weak `ETag`; the order service answers `application/json` with no charset parameter.

**Order service refusals and successes.** Error bodies carry FastAPI's `detail` key rather than `error`.

| Condition | Status | Body | Bytes |
| --- | --- | --- | --- |
| Liveness | 200 | `{"status":"ok"}` | 15 |
| E-mail already a key of `users` | 409 | `{"detail":"email already registered"}` | 37 |
| Wrong password, or unknown e-mail at login | 401 | `{"detail":"invalid credentials"}` | 32 |
| `quantity <= 0` on order placement | 400 | `{"detail":"quantity must be positive"}` | 38 |
| `stock < quantity` on order placement | 409 | `{"detail":"insufficient stock"}` | 31 |
| Unknown `product_id` | 404 | `{"detail":"product not found"}` | 30 |
| Unknown `order_id` | 404 | `{"detail":"order not found"}` | 28 |
| No route matched | 404 | `{"detail":"Not Found"}` | 22 |
| Body missing a field, or field of the wrong type | 422 | `{"detail":[{"type":"missing","loc":["body","quantity"],"msg":"Field required","input":{…}}]}` | 142 / 155 |

**Warehouse service refusals and successes.** Error bodies carry Express's `error` key; the six credential-refusal causes share one body.

| Condition | Status | Body | Bytes |
| --- | --- | --- | --- |
| Liveness | 200 | `{"status":"ok"}` | 15 |
| Zero, two or more `Authorization` fields; empty value; bare scheme; wrong scheme; joined credentials; unregistered token; empty registry | 401 | `{"error":"unauthorized"}` | 24 |
| `sku`, `name` falsy or `quantity` not a non-negative integer | 400 | `{"error":"invalid inventory payload"}` | 37 |
| SKU already present in `inventory` | 409 | `{"error":"duplicate sku"}` | 25 |
| `sku` not present in `inventory` | 404 | `{"error":"sku not found"}` | 25 |
| `quantity` not a positive integer | 400 | `{"error":"quantity must be positive"}` | 37 |
| `quantity` exceeds the stored balance | 409 | `{"error":"insufficient inventory"}` | 34 |
| Unknown identifier, or a record owned by another caller, on read and on dispatch | 404 | `{"error":"shipment not found"}` | 30 |
| Owner repeats a dispatch | 409 | `{"error":"shipment cannot be dispatched"}` | 41 |
| Creation and read (projection, five or six fields) | 201 / 200 | `{"id":"SHP-<uuid>","sku":…,"quantity":…,"destination":…,"status":"created"}` | 118 |
| Dispatch (projection with `carrier`) | 200 | `{"id":"SHP-<uuid>","sku":…,"quantity":…,"destination":…,"status":"dispatched","carrier":"standard"}` | 142 |

**Framework-level responses outside the service's own envelope.** These are produced by Express before any handler runs, and their byte length depends on the installation path length, so only the shape is stable.

| Condition | Status | Body | Observed size |
| --- | --- | --- | --- |
| Malformed JSON body | 400 | HTML page carrying the `SyntaxError` message, a parse stack and absolute `node_modules` paths | 1,069 bytes |
| Body above `express.json()`'s 100 kb default | 413 | HTML page carrying `PayloadTooLargeError` and the same path disclosure | 1,328 bytes |
| No route matched | 404 | `Cannot GET /<path>` in an HTML page | 143-195 bytes |
| Non-JSON content type on a body route | — | Body left empty, so the handler's own guard answers 400 `{"error":"invalid inventory payload"}` | 37 bytes |

### 9.1.5 Stored Record Shapes and Response Projections

Five collections hold all state, created at import or `require` time. No field is indexed, validated for length or content, or protected by a schema; the shape below is what the handlers write.

| Record | Store and key | Fields as stored | Values and constraints observed |
| --- | --- | --- | --- |
| User | `users`, keyed by e-mail | `id`, `password` | `id` is a `uuid4` string; `password` is the submitted string verbatim, unvalidated and unhashed |
| Product | `products`, keyed by `uuid4` | `name`, `price`, `stock` | `price` is a float and serialises as `25.0`; negative `price` and `stock` are accepted |
| Order | `orders`, keyed by `uuid4` | `id`, `product_id`, `quantity`, `total` | `total` is `round(price × quantity, 2)`; the record is immutable after insertion |
| Inventory item | `inventory`, keyed by `sku` | `sku`, `name`, `quantity`, `reorderLevel` | `reorderLevel` defaults to `5` and is stored unvalidated; `quantity` falls in place and is never restored |
| Shipment | `shipments`, keyed by `SHP-<uuid4>` | `id`, `sku`, `quantity`, `destination`, `status`, `owner`, `carrier` | `status` is `created` then `dispatched`; `owner` is the registry caller id and is never emitted; `carrier` and `destination` can be `undefined` |

| Response | Fields emitted | Conditional keys |
| --- | --- | --- |
| Registration | `id`, `email` | None |
| Login | `user_id`, `token` | None; `token` is the literal `token-<user_id>` and is consumed by no route |
| Product creation and listing | `id`, plus `name`, `price`, `stock` | None |
| Order creation and read | `id`, `product_id`, `quantity`, `total` | None |
| Inventory creation and listing | `sku`, `name`, `quantity`, `reorderLevel` | None |
| Shipment projection | `id`, `sku`, `quantity`, `status` | `destination` only when the stored value is not `undefined`; `carrier` only once set by dispatch; `owner` never |

Because `destination` is never validated, a creation that omits it stores `undefined` and the projection then carries four fields plus `carrier` after dispatch rather than the five the run book describes — see DG-5 in §9.1.8.

### 9.1.6 Verified Measurements

Every figure was produced by a run against the pinned commits on Node.js v22.23.5, npm 11.21.3 and CPython 3.12.3; the resolved transitive versions themselves are listed in §3.3.1 and §3.3.2 and are not repeated here.

| Measurement | Observed value | How it was obtained |
| --- | --- | --- |
| Direct dependency pins | 5 (4 pip, 1 npm) | `requirements.txt`; `package.json` |
| Python distributions resolved | 19 in total — the 4 pins plus 15 transitive | `pip list --format=freeze` after installing the pins into a fresh venv |
| Python install footprint | 35 MB of `site-packages` | `du -sh` on the site-packages directory |
| npm packages resolved | 69 packages in 67 top-level `node_modules` directories, 4.3 MB | `npm install --no-package-lock` output, `du -sh`, directory count |
| Lockfile written | None | `package-lock.json` still absent after the install, as `--no-package-lock` requires |
| Node suite | 12 tests, 12 passed, 0 failed, 286.086 ms (0.42 s wall) | `CI=true npm test`, TAP summary |
| Python suite | 4 passed, 0.19 s, one `DeprecationWarning` from `starlette/testclient.py` | `pytest -q` in the venv |
| Warehouse start-to-ready | 89 ms from `spawn` to the first 200 on `GET /health` | Harness-equivalent probe on a reserved port |
| Warehouse health latency | 3 ms on loopback | Same probe, timed request |
| Order service start-to-ready | 281.7 ms from `uvicorn` launch to the first 200 on `GET /health` | Uvicorn launched on `127.0.0.1:8123` and polled |
| Documented start command | `npm start` exits 0 with no listener on port 3000 | Process exit status plus a refused connection on 3000 |
| Non-numeric port | `PORT=abc` logs `warehouse API listening on abc` and creates a Unix socket file named `abc` | Process left running, socket file present in the working directory |
| Startup banner | Echoes the requested value, e.g. `warehouse API listening on 35731` | Stdout captured from the spawned child |
| Test-case count by file | 1 health, 10 authorization, 1 journey (Node); 4 plus one `setup_function` hook (Python) | `node --test` and `pytest` collection |

### 9.1.7 Reproduction Command Set

All commands run from the repository root unless stated otherwise. Installation and execution were performed in a scratch copy outside the checkout so the repository kept no `node_modules`, `package-lock.json` or virtual environment.

```bash
git submodule update --init        # materialises 04259f8 and 5b36be8
cd services/customer-orders-api && python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
cd services/warehouse-catalogue-api && npm install --no-package-lock --no-audit --no-fund
```

| Step | Command | Observed outcome |
| --- | --- | --- |
| Order suite | `.venv/bin/python -m pytest -q` | `4 passed` in 0.19 s, exit 0 |
| Warehouse suite | `CI=true npm test` | `# tests 12 / # pass 12 / # fail 0`, 286 ms, exit 0 |
| Serve the warehouse service | `PORT=<port> WAREHOUSE_API_KEYS='warehouse-a:<token>' node src/index.js` | Banner printed; `GET /health` 200 within 89 ms |
| Serve the order service | `uvicorn app.main:app --host 127.0.0.1 --port 8000` | Ready in 281.7 ms; `/docs` and `/openapi.json` served |
| Documented warehouse start | `npm start` | Exit 0, no listener — see DG-1 |
| Listener inventory | `ss -ltnp` / refused connection probe | One listener per started process; none after `SIGTERM` |
| Interface document | `GET /docs`, `GET /openapi.json` | Swagger UI HTML 943 bytes loading `swagger-ui-dist@5` from `cdn.jsdelivr.net`; OpenAPI `3.1.0`, title `Customer Orders API`, version `0.1.0` |

### 9.1.8 Discrepancy Register

Where two delivered artefacts describe the same thing differently, both are reported with their sources and a resolution. The repository's pinned code governs unless the row says otherwise.

| ID | One artefact says | The other shows | Resolution |
| --- | --- | --- | --- |
| DG-1 | `warehouse-catalogue-api/README.md` lines 5-7 and `package.json` line 5 (`start`: `node src/server.js`) imply `npm start` serves the API | `src/server.js` line 130 exports the app and never calls `listen`; verified `npm start` exits 0 with port 3000 refused | `node src/index.js` is the only serving command (§2.4.6 MR-002) |
| DG-2 | `blitzy/documentation/Technical Specifications.md` describes a 53-line, unauthenticated `src/server.js` at `f9f72d1` | The pinned `5b36be8` tree carries 130 lines with a credential middleware and per-record ownership | The tracked draft is historical; the pinned commit governs (§2.4.6 MR-003) |
| DG-3 | `Project Guide - 20e74bb0` reports 2 Node tests, shipments identified as `SHP-1`, and 45.28% line coverage of `src/server.js` | The pinned tree yields 12 Node tests, `SHP-<uuid>` identifiers, and no coverage tooling or threshold in `package.json` | The guide describes the tree before `5b36be8`; its suite count and identifier format are superseded (§9.1.3) |
| DG-4 | The same guide reports 22 pip distributions and 67 npm packages | The pinned installs resolved 19 Python distributions (4 pins plus 15 transitive) and 69 npm packages in 67 top-level directories | The install figures here and in §3.3.1-§3.3.2 govern; the guide's Python count is a typographical drift |
| DG-5 | `warehouse-catalogue-api/README.md` line 17 promises a shipment body of `id`, `sku`, `quantity`, `destination` and `status` | `destination` is never validated (`src/server.js` line 93), so a creation that omits it stores `undefined` and the projection omits the key — verified response carried four business fields plus `carrier` | The projection rule in §9.1.5 governs; the run book describes the intended shape |
| DG-6 | The guides quote 1,693-byte (400) and 2,538-byte (413) framework error pages | This environment produced 1,069-byte and 1,328-byte pages for the same conditions | Both are correct observations of the same behaviour: the page embeds absolute installation paths, so only its shape is stable (§9.1.4) |
| DG-7 | `RegisterRequest` imports `pydantic.EmailStr` (`app/main.py` line 2) and `ProductRequest` declares `stock: int`, suggesting format and non-negativity checks | `not-an-email` registered 201; `price: -5` with `stock: -2` was accepted 201 | No validator runs; the declarations are types only, as §2.4.5 (SI-007) and §3.3.4 record |
| DG-8 | No manifest declares an external service, and §3.4 finds no third-party dependency at runtime | The generated `/docs` page loads `swagger-ui-dist@5` stylesheets and scripts from `cdn.jsdelivr.net` at page load | The CDN is a property of FastAPI's bundled docs route, not of the service's code; it is the only outbound reference either service makes |

### 9.1.9 Specification Identifier Register

| Prefix or label | Names | Defined or used in |
| --- | --- | --- |
| `F-###` | A feature, `F-001` to `F-017` | §2.1, §2.4.1 |
| `F-###-RQ-###` | One functional requirement of a feature | §2.2, §2.4.6 (MR-005) |
| `TC-###` | A technical constraint | §2.4.2 |
| `PR-###` | A performance requirement | §2.4.3 |
| `SC-###` | A scalability consideration | §2.4.4 |
| `SI-###` | A security implication | §2.4.5 |
| `MR-###` | A maintenance requirement | §2.4.6 |
| `AS-###` | An assumption | §2.4.7 |
| `D-##`, `R-##` | Decision and retrieval-guard labels inside the flow diagrams | §4 |
| `T1`-`T10` | Test case labels of the warehouse authorization suite | `test/security.test.js` |
| `DG-##` | Discrepancy rows of this appendix | §9.1.8 |
| `§` | A reference to another section of this specification | Throughout |

### 9.1.10 Configuration Surface

Two environment variables, one command-line pair and no configuration file make up the entire input surface. Neither manifest declares any other variable, and no `.env`, YAML, TOML or INI file exists in the checkout.

| Input | Default | Effect | Failure mode |
| --- | --- | --- | --- |
| `PORT` (warehouse) | `3000` | Passed to `app.listen` unchanged | A non-numeric value is treated as a socket path, not a port; `PORT=0` leaves the ephemeral port unknowable because the banner echoes the requested value |
| `WAREHOUSE_API_KEYS` (warehouse) | absent | Comma-separated `callerId:token` pairs, re-parsed on every authenticated request | Unset, blank or entry-less yields an empty registry, so all three shipment routes answer 401 while health and inventory keep serving |
| `--host` / `--port` (order service) | uvicorn's own defaults | Address the ASGI server binds; the run book names `127.0.0.1:8000` | A wrong port leaves the process listening where no client looks; nothing in the code reads either value |
| `NODE_ENV` (warehouse) | unset | Selects Express's error-page rendering | Unset selects the development page, which discloses the parser stack and absolute paths (DG-6) |

```mermaid
flowchart LR
    subgraph Inputs["Process inputs"]
        EnvPort["PORT<br/>default 3000"]
        EnvKeys["WAREHOUSE_API_KEYS<br/>callerId:token list"]
        EnvNode["NODE_ENV<br/>unset by default"]
        Cli["uvicorn --host --port<br/>127.0.0.1:8000 named in the run book"]
    end

    subgraph Warehouse["warehouse-catalogue-api"]
        Bootstrap["src/index.js — app.listen"]
        Registry["src/server.js — parseApiKeys, per request"]
        Guard["authenticate — three shipment routes"]
        ErrorPage["Express default error handler"]
    end

    subgraph OrderSvc["customer-orders-api"]
        Asgi["ASGI server serving app.main:app"]
    end

    EnvPort --> Bootstrap
    EnvKeys --> Registry
    Registry --> Guard
    EnvNode --> ErrorPage
    Cli --> Asgi
    Bootstrap -->|"numeric value"| TcpBound["TCP port bound"]
    Bootstrap -->|"non-numeric value"| UnixBound["Unix socket path bound<br/>banner echoes the value"]
    Registry -->|"no usable entry"| FailClosed["Empty registry — every shipment call 401"]
    Guard -->|"entry matched"| Owner["req.caller set from the registry key"]
```

## 9.2 Glossary

Terms are defined as this system uses them, not in general. Where a term names a mechanism, the third column gives the artefact in which its behaviour can be observed.

| Term | Meaning in this system | Where it is observable |
| --- | --- | --- |
| ASGI application | The order service's callable object, `app.main:app`, served by uvicorn; the interface boundary between the service and its process | `services/customer-orders-api/app/main.py` line 5; the run book's `uvicorn` command |
| Bearer credential | The single supported authentication form, `Authorization: Bearer <token>`; no cookie, query parameter, body field or other header is read | `src/server.js` lines 32-61; `test/security.test.js` T10 |
| Byte-length gate | The length comparison performed before `crypto.timingSafeEqual`, because that function throws on unequal lengths; it prevents a 500 that would disclose the expected token length | `src/server.js` lines 53-57; §2.4.5 (SI-002) |
| Caller registry | The in-memory map of caller id to token, rebuilt from `WAREHOUSE_API_KEYS` on every authenticated request rather than cached | `src/server.js` lines 12-28, 53 |
| Carrier | Free-text attribute written once at dispatch, defaulting to `standard` when the body omits it or sends a falsy value | `src/server.js` line 126 |
| Constant-time comparison | `node:crypto`'s `timingSafeEqual`, used so a refusal costs the same work as a match; the loop deliberately does not exit early | `src/server.js` lines 53-57 |
| Direct pin, transitive resolution | A version fixed in a manifest; a version chosen at install time by the resolver. Five direct pins expand to 19 Python distributions and 69 npm packages | `requirements.txt`; `package.json`; §3.3, §9.1.6 |
| Dispatch | The one-way state transition of a shipment from `created` to `dispatched`, available to its owner exactly once | `src/server.js` lines 117-128 |
| Distribution | An installed Python package artifact, as distinct from the four declared requirements; 19 resolve from the four pins | §3.3.1, §9.1.6 |
| Ephemeral port | A free port reserved by the operating system (`listen(0)`) and then handed to the service under test | `test/routes.test.js` line 8; `test/e2e/shipment-flow.test.js` lines 33-41 |
| Error envelope | The shape a refusal is wrapped in: `{"error": …}` from Express and `{"detail": …}` from FastAPI; the two services do not agree | `src/server.js`; `app/main.py`; §9.1.4 |
| Existence oracle | A route whose answers let a caller learn whether a record exists; this system avoids one by answering a foreign record exactly as an unknown identifier | `src/server.js` lines 111-113, 121-123; T3, T7 |
| Fail-closed | The credential default: an unusable registry denies every shipment operation instead of permitting it | `src/server.js` lines 12-28; T9; the run book's "fail-closed behaviour, not a fault" |
| Fixture | A deliberately small, deterministic repository whose behaviour can be verified line by line; the parent calls itself a "Submodule Scan Fixture" | `README.md` lines 1-10 |
| Gitlink | A tree entry of mode `160000` that pins a submodule at one commit; the two entries here pin `04259f8` and `5b36be8` | `git ls-tree HEAD services/` |
| In-process test | A test that imports the application object and binds it inside the runner's own process, so no bootstrap is exercised | `test/routes.test.js`; `tests/test_routes.py` (`TestClient`) |
| Lockfile | A file recording the resolved dependency graph; none is committed on either side, so two installs of one commit need not match | Both manifests; §3.3.3 |
| Loopback | The `127.0.0.1` interface, which the run books and the end-to-end harness use | order-service run book line 7; the harness's `baseUrl` |
| Module-level store | A dictionary or `Map` created when the module is imported, holding all of a service's state; the unit of durability is the life of the process | `app/main.py` line 6; `src/server.js` lines 6-7 |
| Non-strict routing | Express's default path matching, in which a trailing slash and a percent-encoded character still match the declared route | T8; §2.4.5; the encoded-identifier probe in §9.1.4 |
| Ownership | The per-record entitlement decided against the `owner` value the server wrote at creation, never against anything the caller supplies | `src/server.js` lines 102, 111, 121; T10 |
| Percent-encoding | Encoding a character as `%XX` in a path; `%2D` for `-` still resolves to the same route parameter, which is why the credential check precedes identifier interpretation | T8 (lines 269-275) |
| Pin | The specific commit a submodule is mounted at, as opposed to its branch tip | `.gitmodules`; `git ls-tree`; §9.1.3 |
| Projection | The single function that builds every shipment body from an allowlist of fields, so internal attribution cannot leak through a handler that forgets to strip it | `publicShipment`, `src/server.js` lines 65-75 |
| Readiness probe | The `GET /health` poll that decides whether a spawned service may be addressed: every 100 ms, each attempt bounded at 2 s, to a 10 s deadline | `test/e2e/shipment-flow.test.js` lines 12-21, 71-110 |
| Reservation | The stock decrement performed when a shipment is created — not when it is dispatched — so an abandoned shipment holds its units until the process restarts | `src/server.js` lines 99-103; §4.4.1 |
| `reorderLevel` | An inventory attribute defaulting to `5`; stored, echoed and read by no logic | `src/server.js` line 80 |
| Side-effect-free refusal | Every guard runs before the first write, so a refused request leaves both stores unchanged and may be resent safely | §4.4.2; the T-series assertions |
| `SIGTERM` escalation | The harness's teardown: ask the child to end with `SIGTERM`, then force it with `SIGKILL` after 5 s | `test/e2e/shipment-flow.test.js` lines 119-137 |
| SKU | Stock-keeping unit: the caller-supplied string that keys the warehouse inventory ledger, and the only key that links a shipment to stock | `src/server.js` lines 80-90 |
| Spawned-process test | A test that starts the service through its own entry point as a child process and addresses it over TCP, so bootstrap, signals and the socket are all exercised | `test/e2e/shipment-flow.test.js` |
| Submodule, superproject | The children are independent repositories mounted at a commit inside a parent that tracks only metadata; the parent is the superproject | `.gitmodules`; `README.md` |
| TAP | The line-oriented test output format `node --test` emits by default (`ok 1 - …`, `# pass 12`) | `npm test` output; §9.1.6 |
| `TestClient` | Starlette's in-process client, backed by `httpx`, which drives an ASGI application without opening a socket | `tests/test_routes.py` line 1; `requirements.txt` |
| Timing residual | The one signal the constant-time comparison leaves: how many registry tokens share the presented token's byte length, and nothing more | `src/server.js` lines 46-57; SI-002 |
| `venv`, `site-packages`, wheel | A Python virtual environment, the directory its packages install into (35 MB here), and the pre-built binary form a compiled dependency such as `pydantic_core` requires | §9.1.6; §3.3.4 |
| Weak `ETag` | The validator Express adds to JSON responses by default; no handler implements a 304 path or a cache policy, so it cannot be relied on for freshness | §4.4.1 |
| Write-once record | A user, product, order or inventory item that no route updates after insertion; only stock balances and shipment status change | `app/main.py`; `src/server.js`; §4.4.1 |
| 422 gate | Pydantic body validation that answers `{"detail":[…]}` before a handler runs, so a missing or ill-typed field never reaches the business guards | `app/main.py` lines 8-19; §9.1.4 |

## 9.3 Acronyms

Each acronym is expanded as this specification uses it, with the sense it carries here. Acronyms that name a capability the system does not have are marked so a reader does not infer the capability from the abbreviation.

| Acronym | Expansion | Use in this document |
| --- | --- | --- |
| ADR | Architecture Decision Record | The decision records of §5.3 |
| API | Application Programming Interface | Both services' HTTP route surfaces and their JSON contracts |
| ASGI | Asynchronous Server Gateway Interface | The interface uvicorn serves `app.main:app` through |
| CDN | Content Delivery Network | The `cdn.jsdelivr.net` origin the generated `/docs` page loads Swagger UI assets from |
| CI | Continuous Integration | The pipeline that does not exist; both suites are run by hand (§8.5) |
| CLI | Command-Line Interface | The `uvicorn`, `node`, `npm` and `pytest` invocations of §9.1.7 |
| CORS | Cross-Origin Resource Sharing | Absent from both services; no browser origin is granted access (§2.4.2 TC-011) |
| CPU | Central Processing Unit | Host capacity for the single-threaded runtime bound of §6.1.3 |
| CSRF | Cross-Site Request Forgery | Absent surface: no cookie or session exists, so no forgery vector does either |
| CWE | Common Weakness Enumeration | Reference taxonomy for the disclosures and authorization control of §6.4 |
| DR | Disaster Recovery | The recovery posture of §5.4.6 and §6.1.4: process restart is the only procedure |
| ETag | Entity Tag | The weak validator Express adds to JSON responses, with no 304 path behind it |
| HTML | HyperText Markup Language | The framework error pages and the Swagger UI page — the only HTML either service emits |
| HTTP | HyperText Transfer Protocol | The sole integration protocol; JSON over HTTP between client and service |
| HTTPS | HTTP Secure | The scheme of the two submodule clone URLs; no service terminates TLS |
| JSON | JavaScript Object Notation | Every request and response body, both manifests, and the OpenAPI document |
| JWT | JSON Web Token | Not used: the only token issued is the unsigned literal `token-<user_id>`, consumed by no route |
| KPI | Key Performance Indicator | The measurable objectives of §1.2.3 |
| npm | Node Package Manager | The warehouse service's package manager, registry and script runner |
| OpenAPI | OpenAPI Specification | The machine-readable description served at `/openapi.json`, version 3.1.0 |
| ORM | Object-Relational Mapper | Absent by design: there is no database, so no mapper stands between code and storage (§2.4.2 TC-003) |
| OWASP | Open Worldwide Application Security Project | Source of the API Top-10 category against which the ownership control is assessed (§6.4) |
| PII | Personally Identifiable Information | The e-mail addresses and plaintext passwords held in the `users` store (§6.2.4) |
| PyPI | Python Package Index | The registry the four Python pins resolve from |
| RBAC | Role-Based Access Control | Not used: authorization is a per-record ownership comparison, with no role model |
| REST | Representational State Transfer | The style both route surfaces follow, with resource paths and JSON bodies |
| RPO | Recovery Point Objective | The data-loss bound of §8.x: the whole in-memory state, because nothing is durable |
| RTO | Recovery Time Objective | The restore bound of §8.x: one process start, because recovery is a restart |
| SDK | Software Development Kit | Absent: clients integrate against raw HTTP, and neither service depends on a vendor SDK |
| SKU | Stock-Keeping Unit | The caller-supplied key of the warehouse inventory ledger |
| SLA | Service Level Agreement | Not declared anywhere; §2.4.3 states explicitly that no availability target exists |
| SLO | Service Level Objective | Not declared; the only quantified timings are the test harness's bounds |
| TCP | Transmission Control Protocol | The transport beneath every request, including the loopback sockets the tests use |
| TLS | Transport Layer Security | Absent: both listeners speak plain HTTP, so tokens travel in clear text (§6.4.4) |
| TTL | Time To Live | Absent: stored records never expire and no collection has a retention policy (SC-002) |
| UI | User Interface | Absent as a product surface; the only rendered page is FastAPI's Swagger UI (§7.1) |
| URL | Uniform Resource Locator | The two submodule clone URLs and the absolute paths embedded in framework error pages |
| UUID | Universally Unique Identifier | The `uuid4` and `crypto.randomUUID` values keying products, orders, users and shipments |
| WSGI | Web Server Gateway Interface | The synchronous Python server interface the order service does **not** use; it is ASGI |

## 9.4 References

**Repository files.**

- `README.md` — the parent's self-description as a metadata-only "Submodule Scan Fixture" with no application source or tests of its own; the basis for the fixture terminology in §9.2.
- `.gitmodules` — the two submodule stanzas, their paths and HTTPS remotes, and the absence of any `branch`, `update`, `shallow` or `fetchRecurseSubmodules` key (§9.1.3).
- `.gitignore` — the single `.DS_Store` entry, establishing that no dependency directory, build output or secret pattern is excluded.
- `services/` — the container of two independent deployables, with no workspace manifest, compose file, shared configuration or orchestration artefact.
- `services/customer-orders-api/README.md` — the `uvicorn app.main:app --host 127.0.0.1 --port 8000` launch command, the `pytest -q` command and the stated analysis gaps (invalid login, duplicate registration, stock decrement, computed totals).
- `services/customer-orders-api/requirements.txt` — the four exact pins (`fastapi==0.115.6`, `uvicorn==0.34.0`, `pytest==8.3.4`, `httpx==0.28.1`) with no lockfile, hashes or dev/prod split.
- `services/customer-orders-api/app/__init__.py` — the 0-byte package marker that makes `app.main` importable and holds no code.
- `services/customer-orders-api/app/main.py` — the `users`/`products`/`orders` dicts (line 6), the three request models (lines 8-19), the unused `EmailStr` import (line 2), plaintext password storage (line 30), the `token-<user_id>` issuance (line 38) and every guard whose `detail` literal appears in §9.1.4.
- `services/customer-orders-api/tests/test_routes.py` — the four cases, the `setup_function` store reset and the `TestClient` construction behind the in-process glossary entry and the four-case measurement.
- `services/warehouse-catalogue-api/README.md` — the credential contract, the fail-closed statement (line 19), the response field set (line 17, the source of DG-5), the `SHP-<uuid>` identifier note (line 21), the `npm install` / `npm start` run block (lines 5-7, the source of DG-1) and the deliberate analysis gaps (line 24).
- `services/warehouse-catalogue-api/package.json` — `private: true`, version `1.0.0`, the `start` and `test` scripts, the single `express` pin at `4.21.2` and the empty `devDependencies`.
- `services/warehouse-catalogue-api/src/index.js` — the `PORT` default of `3000`, the host-less `app.listen` call and the startup banner that echoes the requested value (§9.1.10).
- `services/warehouse-catalogue-api/src/server.js` — `parseApiKeys` and the registry semantics (lines 12-28), the anchored `BEARER_PATTERN` (line 32), the single-credential count (lines 38-42), the byte-length gate and constant-time loop (lines 53-57), `publicShipment` (lines 65-75), every guard and its literal, `SHP-${crypto.randomUUID()}` (line 101) and `module.exports = app` (line 130).
- `services/warehouse-catalogue-api/test/routes.test.js` — the in-process health contract on an ephemeral port.
- `services/warehouse-catalogue-api/test/security.test.js` — the T1-T10 cases, the module-load registry fixture (line 8) and the byte-identical refusal comparison that supports the existence-oracle entry in §9.2.
- `services/warehouse-catalogue-api/test/e2e/shipment-flow.test.js` — the reserved-port spawn, the bounded readiness poll (lines 12-21, 71-110), the per-request abort bounds and the `SIGTERM`→`SIGKILL` teardown.
- `blitzy/documentation/Project Guide - 20e74bb0-….md` — the runtime figures quoted in DG-3, DG-4 and DG-6 (2 Node tests, `SHP-1` identifiers, 45.28% line coverage, 1,693/2,538-byte parser pages, 22 pip distributions) and the prerequisite list naming Node 22.x and Python 3.13.
- `blitzy/documentation/Project Guide - 673c8750-….md` — the 12-of-12 suite result that corroborates §9.1.6, the credential and ownership contract narrative, the RFC 9110 `WWW-Authenticate` finding and the `npm audit` lockfile limitation.
- `blitzy/documentation/Technical Specifications.md` — the tracked earlier draft describing warehouse commit `f9f72d1` with a 53-line, unauthenticated `src/server.js`; the artefact behind DG-2 and the reason the pinned commit governs.

**Repository folders.**

- `services/customer-orders-api/` — the four-child deployable unit: manifest, run book, application package and one test module.
- `services/customer-orders-api/app/` — the entire order-service HTTP surface.
- `services/customer-orders-api/tests/` — the single route-level test module and its untracked `__pycache__` residue.
- `services/warehouse-catalogue-api/` — the four-child deployable unit: manifest, run book, source and a three-file test tree.
- `services/warehouse-catalogue-api/src/` — the Express application and its bootstrap.
- `services/warehouse-catalogue-api/test/` — the health contract, the authorization oracle and the `e2e/` journey.
- `blitzy/documentation/` — the three tracked documents that constitute the only user-supplied input to this specification.

**Verification runs.** No figure in this appendix is quoted from documentation alone. Dependency resolution, install footprints, suite counts and durations, startup timings, socket behaviour, every wire literal in §9.1.4 and every discrepancy in §9.1.8 were observed by running the pinned commits in a scratch copy outside the checkout — Python pins in a virtual environment, npm without a lockfile, both suites under their own runners, and both services driven over loopback HTTP under Node.js v22.23.5, npm 11.21.3 and CPython 3.12.3. Nothing was written into the repository by those runs.

**Web sources.** No external web source was consulted for this section. The one outbound network reference observed — the `cdn.jsdelivr.net` origin serving Swagger UI assets to `/docs` — was recorded from the response the service itself produced (DG-8), not from vendor documentation.

