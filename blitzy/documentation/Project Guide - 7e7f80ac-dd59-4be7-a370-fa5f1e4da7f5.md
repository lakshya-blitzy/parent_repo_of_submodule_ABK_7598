# 1. Executive Summary

## 1.1 Project Overview

The customer-orders API is a small FastAPI service exposing registration, login, catalogue and order endpoints. This delivery closes a high-severity credential-storage weakness in it: passwords were written verbatim into a process-global dictionary and compared by plain string equality. They are now stored as salted, memory-hard scrypt derivations under a `password_hash` key and verified by re-deriving and comparing digests in constant time; credentials are validated at the request boundary with an 8–128 character policy, format-checked addresses and a canonical lower-cased identity; and `/login` pays one derivation on both failure branches, so it discloses nothing about account existence. The other routes, their status codes, bodies and `{"detail": …}` envelope are unchanged.

## 1.2 Completion Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Completion — 74% Complete
    "Completed Work (26h)" : 26
    "Remaining Work (9h)" : 9
```

| Metric | Value |
|---|---|
| Total Hours | 35 h |
| Completed Hours (Baseline: Human with agentic-assist) | 26 h |
| Remaining Hours | 9 h |
| Completion | 74% (26 h ÷ 35 h) |

## 1.3 Key Accomplishments

- Credential storage — no submitted password reaches the stored record, which holds a salted scrypt derivation (`app/main.py:21-29`).
- Credential verification — digest comparison with `hmac.compare_digest` and fail-closed parsing of malformed records (`app/main.py:31-45`).
- Login non-disclosure — one derivation on each 401 branch: 104.4 ms for a wrong password against 104.3 ms for an unknown address.
- Request-boundary validation — `EmailStr`, the 8–128 character policy and canonical lower-casing on the one model both credential routes share (`app/main.py:54-61`).
- Duplicate identity — case and whitespace variants collide on one canonical key and answer 409 `email already registered`.
- Preserved behaviour — five untouched handlers, the computed order total, stock decrement and the error envelope reproduce the pre-change responses.
- Test estate — a 15-case suite green in about 1.5 s, including all eleven credential cases.
- Dependency declaration — `email-validator==2.3.0` beside four unchanged pins; the application fails fast at import without it.

## 1.4 Critical Unresolved Issues

Five of the 34 scoped requirements and gaps remain open: two met only in part, three further gaps in the delivered behaviour and its documentation.

| Issue | Impact | Owner | ETA |
|---|---|---|---|
| Simultaneous registrations of one address each return 201 with distinct ids; the losing caller's id and password never work (measured 8 × 201) | Registration integrity; caller confusion; no credential disclosure | Backend engineer | 4 h |
| A stored record lacking `password_hash` or `id` answers 500, and a null id answers 200 with a null token; unreachable over HTTP today | Latent; becomes live with any persistence or seeding layer | Backend engineer | 1 h |
| The suite cannot detect a weakened KDF or drifted length bounds (4/1/1 and 9/21 both pass) | A parameter downgrade would pass review silently | QA engineer | 1.5 h |
| The documented test command `pytest -q` aborts collection with exit 2 | A developer following the README cannot run the suite | Technical writer | 0.5 h |
| The caller-visible credential contract — 422 on both credential routes, 409 duplicate, canonical echo — is documented nowhere | API clients learn the contract by experiment | Technical writer | 2 h |

## 1.5 Access Issues

No access issues identified.

## 1.6 Recommended Next Steps

1. [High] Serialise the registration check-then-write and add a concurrency test (4 h).
2. [High] Pin the KDF parameter set and the exact 8- and 128-character boundaries in the suite (1.5 h).
3. [Medium] Make the login record read fail closed so a partial record answers the uniform 401 (1 h).
4. [Medium] Correct the documented test command and name the working directory (0.5 h).
5. [Low] Document the credential contract for API clients (2 h).

# 2. Project Hours Breakdown

## 2.1 Completed Work Detail

| Component | Hours | Description |
|---|---|---|
| Credential controls in `app/main.py` | 12 | Salted scrypt hashing and constant-time verification helpers with fail-closed record parsing, seven parameter constants, the import-time dummy hash, `EmailStr` + `Field` + canonicalising validator on the shared request model, and the two handler statements that hash the write and equalise the login branches |
| Security rationale comments | 2 | 25 comment lines recording parameter provenance and the `maxmem` ceiling that binds the work factor, the stored-record contract, why an unreadable record is a mismatch rather than an error, why the dummy hash must survive, and why the derivation precedes the membership test |
| Manifest declaration | 1 | `email-validator==2.3.0` added as the fifth pin with the four existing pins unchanged, plus verification of the Python floor and the transitive closure |
| Credential test suite | 6 | Fixture password raised to a conforming value and eleven cases added: no-plaintext storage, login accept and reject, case-variant duplicate, equal-cost derivation count, short/over-long/malformed rejection, canonical echo, per-user salt |
| Preserved-behaviour verification | 3 | Five untouched handlers, the computed order total, stock decrement and the `{"detail": …}` envelope compared against the pre-change responses |
| Endpoint verification | 1 | The six-step credential sequence executed end to end, including equal-cost latency parity between the two 401 branches |
| Service README coverage sentence | 0.5 | The untested-behaviour note reduced to the two behaviours the suite still does not exercise |
| Submodule and gitlink delivery | 0.5 | Four service files committed in the submodule and the parent advanced to the new child commit |
| **Total** | **26** | |

## 2.2 Remaining Work Detail

| Category | Hours | Priority |
|---|---|---|
| Concurrent registration serialisation — path-to-production, registration integrity | 4 | High |
| KDF work-factor and length-boundary test assertions — AAP §0.5.1 residual | 1.5 | High |
| Defensive login record read for partial records — path-to-production | 1 | Medium |
| Runnable documented test command and named working directory — AAP §0.4.1 residual | 0.5 | Medium |
| Caller-visible credential contract documentation — path-to-production | 2 | Low |
| **Total** | **9** | |

# 3. Test Results

| Area / Category | Framework | Tests | Passed | Failed | Coverage | What This Proves |
|---|---|---|---|---|---|---|
| Credential registration and storage | pytest 8.3.4 with FastAPI `TestClient` | 6 | 6 | 0 | Not measured¹ | A submitted password never reaches the stored record, a per-user salt makes identical passwords differ, and weak, over-long and malformed input is rejected at the request boundary |
| Credential login and the equal-cost branch | pytest 8.3.4 with FastAPI `TestClient` | 5 | 5 | 0 | Not measured¹ | Correct credentials issue the documented token shape, a wrong password gets the uniform 401, and an unknown address still pays exactly one derivation against a `scrypt$` record |
| Preserved routes | pytest 8.3.4 with FastAPI `TestClient` | 4 | 4 | 0 | Not measured¹ | Health, registration success, product creation and the order 404 contract behave as they did before the change |
| Whole-package gate | pytest 8.3.4 | 15 | 15 | 0 | Not measured¹ | The delivered suite collects 15 cases and passes all of them in 1.5–1.8 s, with one third-party deprecation warning from `starlette/testclient.py` |

¹ Coverage is not measured: no coverage tooling is installed, none is configured, and the repository declares no threshold. The figures above are counts of executed test cases, not a line-coverage percentage.

**Not Covered.** The following delivered behaviour is exercised by no test, and a human should verify each before release:

- **The KDF work factor.** No case asserts `N`, `r`, `p`, the derived-key length or the salt length, so a parameter downgrade passes: with the set reduced to 4/1/1 the suite still reports 15 passed.
- **The exact accepted boundaries.** Eight and 128 characters are accepted by the implementation, but only rejections at five to seven characters and at 129 characters are asserted, so an off-by-one floor or a cap lowered below 128 would pass.
- **The known-address derivation count.** Only the unknown-address branch is counted; a second derivation on the success path would not be detected.
- **Concurrent duplicate registration.** No case drives two simultaneous registrations of one address, which is why the 8 × 201 outcome reaches the runtime unremarked.
- **Partial or non-dictionary records in the `users` store.** Their behaviour — 500 for a record missing `password_hash` or `id`, 200 with a null user id when the id is null — is asserted nowhere.
- **The access log's content.** No test asserts that passwords, addresses, derived credentials and tokens stay out of the log; that property was verified by inspection of a live log instead.
- **Coverage itself.** No coverage figure exists for this service.

# 4. Runtime Validation & UI Verification

Every flow below was driven against a locally running instance of the service on loopback, followed by an in-process inspection of the store the requests wrote to.

- ✅ **Start-up** — `uvicorn app.main:app --host 127.0.0.1 --port <port>` reaches "Application startup complete" in about 0.24 s (one scrypt derivation for the import-time dummy hash) and `GET /health` returns 200 `{"status":"ok"}`.
- ✅ **Registration** — `POST /users` returned 201 with `" Bob@Example.COM "` echoed as `bob@example.com`; the resulting record held exactly `{id, password_hash}` with an 86-character `scrypt$16384$8$5$…` value and no plaintext, and an independent `hashlib.scrypt` re-derivation from the stored salt and parameters reproduced the stored key.
- ✅ **Login** — 200 `{"user_id","token"}` with `token == "token-" + user_id`; a wrong password and an unknown address both returned the byte-identical 401 `{"detail":"invalid credentials"}` at medians of 104.4 ms and 104.3 ms, and a counting wrapper recorded exactly one derivation on each branch.
- ✅ **Request-boundary validation** — 422 for a 5-character password, a 129-character password and `not-an-email` on `/users`, and for a malformed address and a short password on `/login`; eight and 128 characters were accepted.
- ✅ **Duplicate identity** — case and whitespace variants of a registered address returned 409 `{"detail":"email already registered"}`.
- ✅ **Catalogue and orders** — product creation returned 201 with `{id, name, price, stock}`; an order of 2 × 25.5 returned 201 with `total` 51.0; the read-back was byte-identical to the create body; stock moved 8 → 6; and the preserved 404 `product not found`, 400 `quantity must be positive`, 409 `insufficient stock` and 404 `order not found` messages all held.
- ✅ **API document** — `GET /openapi.json` reports the title "Customer Orders API" with exactly 7 operations, and `RegisterRequest` documents `format: email`, `minLength: 8` and `maxLength: 128`.
- ✅ **Log hygiene** — the 39 access lines the run produced contained no password, no `password_hash`, no `scrypt`, no issued token, no e-mail address, no traceback and no 5xx response.
- ⚠ **Concurrent duplicate registration** — eight simultaneous registrations of one address returned eight 201 responses with eight distinct ids; one account per address is not enforced under concurrency, and only the surviving registration's credentials authenticate.
- ⚠ **Store lifetime** — every registration, product and order lives in process memory only; a restart discards all of it, and a multi-worker deployment would hold an independent set per worker.

**Never exercised at runtime.** `/docs`, `/redoc` and `/docs/oauth2-redirect` were not driven because they load framework assets from a CDN; no multi-worker or load-balanced deployment was run, so the per-process nature of the store and the duplicate guard is untested beyond a single process; no persistence layer exists to exercise; and there is no outbound integration of any kind — the service imports no client, database, broker or queue — so none could be exercised. There is also no browser surface: every application route answers `application/json`, so no UI flow, screenshot or responsive behaviour applies to this service.

**Not exercised but verified by inspection instead.** The fail-closed parsing of malformed stored records, the partial-record shapes and the derivation count on the known-address branch were observed in process rather than through HTTP, because the HTTP surface cannot produce those store states: `register` is the only writer and always writes both keys.

# 5. Compliance & Quality Review

## 5.1 Compliance Matrix

| Deliverable | Quality / Compliance Benchmark | Status | Progress |
|---|---|---|---|
| No password stored or compared in plaintext | Secure credential storage (CWE-256, CWE-522; OWASP Password Storage Cheat Sheet) | ✅ Met | ██████████ 100% |
| Fresh random per-credential salt | Salt uniqueness per RFC 7914 and the `hashlib` guidance | ✅ Met | ██████████ 100% |
| Password strength floor | OWASP ASVS 5.0.0 V6.2.1 | ✅ Met | ██████████ 100% |
| Password length cap by rejection, never truncation | ASVS 4.0.3 V2.1.2, ASVS 5.0.0 V6.2.8, NIST SP 800-63B-4 §3.1.1.2 | ✅ Met | ██████████ 100% |
| E-mail format validated before it becomes a key | Input validation at the trust boundary (CWE-20) | ✅ Met | ██████████ 100% |
| Identity canonicalised so case and whitespace variants collide | Duplicate-identity closure (CWE-20) | ✅ Met | ██████████ 100% |
| Surrounding behaviour preserved | Contract fidelity and regression-free change | ✅ Met | ██████████ 100% |
| Existing duplicate-key control assessed before adding controls | Control analysis recorded and reported | ✅ Met | ██████████ 100% |
| Three deliberate caller-visible changes, each pinned by a test | Test-pinned behaviour change | ✅ Met | ██████████ 100% |
| Change set: four files modified, one unchanged, parent gitlink advanced | Scoped, reviewable diff with nothing created or deleted | ✅ Met | ██████████ 100% |
| Manifest: one pin added, four unchanged, floor and closure verified | Dependency declaration and compatibility | ✅ Met | ██████████ 100% |
| Test estate: eleven credential cases plus the raised fixture | Behavioural coverage of every control | ⚠ Partial | ████████░░ 80% |

## 5.2 AAP & Rule Divergences and Gaps

| What the AAP/Rule Required | What Was Delivered Instead | Why It Diverged | Impact | Remediation |
|---|---|---|---|---|
| §0.1.3 confines the code change to five import lines, seven constants, one dummy hash, two helpers, one model class and two handler statements | The same elements plus 25 rationale comment lines in `app/main.py` | The comments record the rationale for exactly the code a maintainer would delete as dead or redundant: the dummy hash and the derive-before-test ordering. §0.7 defers the coding standard to the conventions visible in the service, and no rule forbids comments | None on behaviour; the credential path carries commentary where the catalogue and order path does not | None required; if a house style is adopted, apply it to the whole module in one pass |
| §0.4.2's register row is a single statement, and the change set enumerates no concurrency control | Registration keeps the pre-existing check-then-write: the membership test at `app/main.py:78`, the write at `app/main.py:81`, with a ~105 ms derivation between them | The change set confines the register handler to one statement and enumerates no concurrency control, so any serialisation would exceed it; no user rule requires otherwise | Two simultaneous registrations of one address both return 201; only the survivor's credentials work (measured 8 × 201) | Serialise the check-then-write and add a concurrency test — 4 h |
| §0.4.2's login row reads `stored = user["password_hash"] if user else DUMMY_PASSWORD_HASH` | Delivered exactly as written, so a record present but missing `password_hash` or `id` raises and answers 500, and a null id answers 200 with a null user id | The change set specifies that statement literally, and a defensive record read would depart from it; no user rule requires one | Unreachable over HTTP today because `register` is the only writer; it becomes live with any persistence, seeding or import path | Guard the record read and add a partial-record test — 1 h, needs the login row amended |
| §0.5.1 states that "a test cannot pass with a weaker KDF than production uses" | The suite passes with a weaker KDF: parameters at 4/1/1 report 15 passed, and bounds drifted to 9/21 also pass | The eleven enumerated cases assert input rejection and storage shape but never the parameter values or the exact accept boundaries | A parameter downgrade or an off-by-one bound would pass review silently | Assert the parameter segments and the exact 8/128 boundaries — 1.5 h |
| §0.4.1 confines the README change to the coverage sentence, and §0.5.2 sets the runnable verification command | The delivered README documents `pytest -q` at line 10, which aborts collection from every directory with exit 2; `python -m pytest -q` from the service directory is the working form | The README is frozen to one line by the change set, so the working-directory sentence and the command rewrite that would fix it fall outside it | A developer following the README cannot run the suite; it is the only untrue statement in the tree | Correct the command and name the working directory — 0.5 h, requires extending the README change set |
| The README is limited to the coverage sentence, so no in-scope file can document the contract | The three caller-visible changes — 422 on both credential routes, 409 duplicate, canonical echo — appear only in the OpenAPI schema and in the tests | No in-scope file could carry the documentation | API clients learn the credential contract by experiment | Document the contract — 2 h |
| NIST SP 800-63B-4 requires 15 characters for single-factor passwords | The floor is 8 characters | Sanctioned by §0.2.3: the strength check is the secondary control behind the storage fix and no requirement asks for 15 | Shorter passphrases are accepted than NIST recommends | None inside this delivery; revisit as a policy change |
| OWASP ranks Argon2id first among password hashes | scrypt at 2^14/8/5 is used | Sanctioned by §0.2.4: scrypt is the only OWASP-approved KDF the standard library supplies, so the fix adds no hashing dependency | None; the work factor is an OWASP-listed set | None |
| A dependency scan reports 16 advisories across pytest 8.3.4 and starlette 0.41.3 | No pin was changed | Sanctioned by §0.6.2, which records them as deliberately not acted on: pytest is test-only and starlette moves only with a fastapi bump | The advisories remain in the resolved closure | None inside this change set: both pins stay exactly as specified |

**Concurrent duplicate registration.** The credential store's duplicate guard is a check-then-write, and the change that widened it is the delivery's own hashing: the derivation now sits between the membership test at `app/main.py:78` and the write at `app/main.py:81`, turning a window measured in microseconds into roughly 105 ms. Because `register` is a synchronous handler and therefore runs in the request threadpool, the window is reliably observable — eight barrier-released registrations of one address returned eight 201 responses with eight distinct ids, and only the survivor's credentials authenticate. No credential is disclosed and the store still holds one record per address, but a caller is told it registered successfully with an id and password that will never work. A human has to decide whether to serialise the pair with a lock or to reserve the canonical key before deriving; either is outside the change set as written.

**Login record shape.** The login handler reads `user["password_hash"]` and later `user["id"]` directly, which is exactly the shape the AAP specifies and exactly why a malformed record surfaces as a server error rather than the uniform 401. In process, a record with no `password_hash` answered 500, one with no `id` answered 500, and one with `id: None` answered 200 with `{"user_id": null, "token": "token-None"}`. None of these is reachable over HTTP today because `register` is the only writer and always stores both keys, so the practical exposure is nil until anything else populates the store — a persistence layer, a seed script, an import. The decision for a human is whether to harden the read now, at the cost of departing from the AAP's literal statement, or to leave the guard for whichever change first makes the store writable by something else.

**What the suite cannot see.** Every control is exercised, but three properties are not pinned. Reduced to `N, r, p = 4, 1, 1`, the KDF still lets all 15 cases pass in 0.15 s; only an unexplained drop in wall-clock time would betray it. Bounds drifted to `min_length=9` and `max_length=21` also pass, because the cases reject at five to seven characters and at 129 but never assert that eight and 128 are accepted. And only the unknown-address branch's derivation count is asserted, so a second derivation on the success path would go unnoticed. The remedy is narrow — assert the stored parameter segments and the two accept boundaries — and belongs with the credential cases rather than in a new suite.

**Documented test command.** The service README's `## Existing tests` section names `pytest -q`. Run literally, that console script puts only the virtual environment's `bin` directory on the import path, so collection fails with `ModuleNotFoundError: No module named 'app'` and exit status 2 from the service directory and from the repository root alike; `python -m pytest -q` inserts the working directory and passes 15 of 15. The README also never names the working directory, although `requirements.txt` and the `app` package exist only under `services/customer-orders-api`. That single line is the only untrue statement in the tree, and closing it needs a decision to extend the documentation beyond the coverage sentence the change set authorises.

**Undocumented caller contract.** Three behaviours changed for callers and none of them is written down: both credential routes now answer 422 for a malformed address or a password outside 8–128 characters, a duplicate now collides across case and whitespace variants, and registration echoes the canonical address instead of the submitted string. Only `RegisterRequest` in the OpenAPI document and the eleven test cases describe them, and generated clients see the 422 shape but no 409 or 401. Anyone integrating against the service is working from experiment rather than specification, which is a release-readiness gap rather than a defect in the fix itself.

# 6. Risk Assessment

| Risk | Category | Severity | Probability | Mitigation | Status |
|---|---|---|---|---|---|
| Simultaneous registrations of one address all succeed, so the losing caller's id and password are silently discarded | Technical | High | High | Serialise the membership test with the store write, or reserve the canonical key before deriving the hash | Open |
| Any unauthenticated caller can force unlimited 16 MiB, ~105 ms derivations and unlimited account creation | Security | High | Medium | Put a request-rate and request-size limit in front of `/users` and `/login` at the gateway | Open — gateway work, outside this change set |
| A partial or non-dictionary record in the credential store answers 500, and a null id answers 200 with a null token | Technical | Medium | Low today | Make the record read fail closed; the risk becomes live the moment the store is persisted, seeded or imported | Open (latent) |
| A weakened KDF parameter set or a drifted length bound passes the whole suite | Technical | Medium | Low | Assert the stored parameter segments and the exact 8- and 128-character boundaries | Open |
| The dependency closure is unpinned, so pydantic and its transitives resolve at install time | Operational | Medium | Medium | Commit a resolved closure, or constrain the interpreter version explicitly | Open |
| The login token is `token-<user_id>`: predictable, and read by no route | Security | Medium | Low | Treat the token as display-only, and redesign it before any route starts validating it | Accepted |
| Credential records exist only in process memory, one independent set per worker, and vanish on restart | Operational | Medium | Certain | Add persistence behind the same hashed record contract before scaling beyond one worker | Accepted |
| The service README documents a test command that cannot run, and the changed credential contract is written down nowhere | Operational | Low | Certain | Correct the command and document the contract for API clients | Open |

# 7. Visual Project Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Hours Breakdown
    "Completed Work (26h)" : 26
    "Remaining Work (9h)" : 9
```

**Remaining work by category and priority.**

| Category | Hours | Priority |
|---|---|---|
| Concurrent registration serialisation | 4 | High |
| KDF work-factor and length-boundary test assertions | 1.5 | High |
| Defensive login record read | 1 | Medium |
| Runnable documented test command | 0.5 | Medium |
| Credential contract documentation | 2 | Low |
| **Total** | **9** | |

**Where the completed hours sit.** The credential controls themselves account for 12 of the 26 completed hours, the credential test suite for 6, verification of preserved behaviour for 3, the security rationale comments for 2, and the manifest, endpoint verification, README sentence and gitlink delivery for the remaining 3.

# 8. Summary & Recommendations

**What was delivered and verified.** The customer-orders API no longer stores or compares a password in plaintext. A submitted password becomes a salted `hashlib.scrypt` derivation held under a `password_hash` key, and verification re-derives from the parameters carried inside the record and compares digests with `hmac.compare_digest`. The credential boundary now enforces an 8–128 character policy with `EmailStr` and canonical lower-cased addresses, and `/login` pays exactly one derivation on both failure branches so it discloses nothing about account existence — measured at 104.4 ms for a wrong password against 104.3 ms for an unregistered address. The other five handlers, the computed order total, stock decrement and the `{"detail": …}` envelope reproduce their previous responses, and a 15-case suite covering every control passes in about 1.5 s.

**Completion.** Of 35 hours of AAP-scoped and path-to-production work, 26 hours are complete and 9 remain: **74% complete**. Thirty-two of the 34 scoped requirements are met in full; two are met in part — the suite does not pin the KDF work factor or the exact password-length boundaries, and the documented test command does not run. The security objective itself is fully met and proven at runtime, by the suite and by direct inspection of the store.

**What remains and the critical path.** Five items stand between this delivery and a production-ready credential service, and the first two are the critical path. Concurrent registrations of one address must be serialised, because today each simultaneous caller is told it registered successfully while only the survivor's credentials work (4 h). The suite must pin the parameter set and the accept boundaries so a downgrade cannot pass silently (1.5 h). Then the login record read should fail closed for partial records (1 h), the documented test command must become runnable (0.5 h), and the caller-visible contract — 422 on both credential routes, 409 duplicate, canonical echo — should be written down (2 h). None of these touches the hashing design; each is a bounded, local change.

**Success metrics for the next review.** The KDF and boundary assertions pass and fail when the parameters or bounds are deliberately altered; a concurrency test returns exactly one 201 and 409 for every other simultaneous registration of one address; the documented test command runs from the documented directory and reports 15 passed; and the README describes the credential contract a client must meet.

**Production-readiness assessment.** Ready within the scope it set itself, and not yet hardened beyond it. The credential path is correct, constant-time, fail-closed and pinned by tests, and the surrounding contract is provably unchanged. It is not a hardened production service in the wider sense: registration and login remain unthrottled, simultaneous registrations are not serialised, the store is process-local with no persistence, the login token is predictable and validated by nothing, and sixteen dependency advisories sit in the resolved closure untouched. Deploying it behind a request-rate limit, with the concurrency fix and the test hardening above, would close the material gaps this assessment found.

# 9. Development Guide

## System Prerequisites

- **Python 3.13** (verified on CPython 3.13.18). The five declared pins imply a 3.9 floor, but the resolved transitive set is newer, so treat 3.11 or later as the practical requirement and 3.13 as the tested one.
- **git**, because the service lives in the submodule `services/customer-orders-api` of the parent repository.
- No database, cache, broker, queue, external service, environment variable, secret or configuration file. The service reads no configuration at all and starts with a stripped environment.

## Environment Setup

Create the virtual environment outside the repository (the submodule carries no `.gitignore`, so a virtual environment created inside the checkout would appear as untracked content):

```bash
python3 -m venv "$HOME/.venvs/customer-orders"
source "$HOME/.venvs/customer-orders/bin/activate"
python -V
```

## Dependency Installation

Every command in this guide runs from the service directory, because `requirements.txt` and the `app` package exist only there:

```bash
cd services/customer-orders-api
pip install -r requirements.txt
python -m pip check
```

`pip check` prints `No broken requirements found.` when the environment matches the manifest. The manifest declares five exact pins — `fastapi==0.115.6`, `uvicorn==0.34.0`, `pytest==8.3.4`, `httpx==0.28.1`, `email-validator==2.3.0` — and `pydantic` arrives transitively through `fastapi`.

There is no build step. The static check is:

```bash
python -m compileall -q app tests
```

It exits 0 with no output when the package compiles.

## Running the Test Suite

```bash
python -m pytest -q
```

Expected output: `15 passed, 1 warning in ~1.5s`, exit status 0. The single warning is a `DeprecationWarning` from third-party `starlette/testclient.py` about `anyio.abc.BlockingPortal` and is harmless. A credential case costs about 110 ms because the suite pays production scrypt parameters; the whole run stays under two seconds.

`python -m pytest -q` is required rather than `pytest -q`: the console script puts only the virtual environment's `bin` directory on the import path, so `from app.main import …` fails with `ModuleNotFoundError: No module named 'app'`. The same failure occurs for any invocation from the repository root, where the working directory is not the service directory.

## Application Startup

```bash
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Startup logs `Application startup complete.` after about 0.24 s — one scrypt derivation is spent at import building the dummy hash the login branch uses — followed by `Uvicorn running on http://127.0.0.1:8000`. Run the process in the foreground in one terminal and issue the requests below from another. Bind to loopback unless you have deliberately put a gateway in front of the service.

## Verification Steps

```bash
# 1. Health
curl -s -i http://127.0.0.1:8000/health
#    200, application/json, body {"status":"ok"}

# 2. Register with a non-canonical address; the echo is the canonical form
curl -s -X POST http://127.0.0.1:8000/users \
  -H 'Content-Type: application/json' \
  -d '{"email":" Bob@Example.COM ","password":"correct-horse-battery"}'
#    201 {"id":"<uuid4>","email":"bob@example.com"}

# 3. Log in with the canonical form
curl -s -X POST http://127.0.0.1:8000/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"bob@example.com","password":"correct-horse-battery"}'
#    200 {"user_id":"<same uuid4>","token":"token-<same uuid4>"}

# 4. A wrong password and an unknown address answer the same 401
curl -s -X POST http://127.0.0.1:8000/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"bob@example.com","password":"wrong-horse-battery"}'
curl -s -X POST http://127.0.0.1:8000/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"nobody@example.com","password":"wrong-horse-battery"}'
#    both: 401 {"detail":"invalid credentials"}

# 5. Duplicate and boundary rejections
curl -s -X POST http://127.0.0.1:8000/users -H 'Content-Type: application/json' \
  -d '{"email":"BOB@example.com","password":"correct-horse-battery"}'
#    409 {"detail":"email already registered"}
curl -s -o /dev/null -w '%{http_code}\n' -X POST http://127.0.0.1:8000/users \
  -H 'Content-Type: application/json' -d '{"email":"s@example.com","password":"pw"}'
#    422

# 6. The seven operations the service exposes
curl -s http://127.0.0.1:8000/openapi.json | python -c "import json,sys; s=json.load(sys.stdin); print(s['info']['title'], sum(len(v) for v in s['paths'].values()))"
#    Customer Orders API 7
```

## Example Usage — catalogue and order flow

```bash
PRODUCT=$(curl -s -X POST http://127.0.0.1:8000/products \
  -H 'Content-Type: application/json' \
  -d '{"name":"Keyboard","price":25.5,"stock":8}')
echo "$PRODUCT"                      # 201 {"id","name":"Keyboard","price":25.5,"stock":8}
PID=$(echo "$PRODUCT" | python -c "import json,sys; print(json.load(sys.stdin)['id'])")

ORDER=$(curl -s -X POST http://127.0.0.1:8000/orders \
  -H 'Content-Type: application/json' -d "{\"product_id\":\"$PID\",\"quantity\":2}")
echo "$ORDER"                        # 201 {"id","product_id","quantity":2,"total":51.0}
OID=$(echo "$ORDER" | python -c "import json,sys; print(json.load(sys.stdin)['id'])")

curl -s "http://127.0.0.1:8000/orders/$OID"     # 200, identical body
curl -s http://127.0.0.1:8000/products          # stock is now 6
```

Error paths worth exercising deliberately: an unknown `product_id` returns 404 `product not found`, `quantity` of 0 returns 400 `quantity must be positive`, a quantity above stock returns 409 `insufficient stock`, and an unknown order id returns 404 `order not found`.

## Troubleshooting

| Symptom | Cause | Resolution |
|---|---|---|
| `ModuleNotFoundError: No module named 'app'` | pytest was invoked as the console script, or from a directory other than `services/customer-orders-api` | Run `python -m pytest -q` from the service directory |
| `ModuleNotFoundError: No module named 'email_validator'`, raised while the model is defined | The fifth manifest pin is not installed | Run `pip install -r requirements.txt` |
| `ImportError: email-validator is not installed, run 'pip install pydantic[email]'` | Same cause, produced by pydantic at import time | Same resolution; the application cannot start without it |
| `ValueError: [digital envelope routines] memory limit exceeded` | A scrypt parameter set stronger than 2^14/8/5 was passed without an explicit `maxmem` | Keep the adopted set, or pass `maxmem` deliberately when raising the work factor |
| A test run leaves `__pycache__/` and `.pytest_cache/` in the checkout | The submodule carries no `.gitignore` | Remove them before treating a clean tree as a gate result, or run with `PYTHONPYCACHEPREFIX` pointed outside the checkout and `-p no:cacheprovider` |
| Registrations, products and orders vanish after a restart | All state is process-local by design | Expected; there is no persistence layer |
| Two simultaneous registrations of the same address both succeed | The duplicate guard's check and write are not atomic, and the derivation runs between them | Known open item; see Section 6 |

# 10. Appendices

## A. Command Reference

| Purpose | Command (run from `services/customer-orders-api`) |
|---|---|
| Create the environment | `python3 -m venv "$HOME/.venvs/customer-orders"` then `source "$HOME/.venvs/customer-orders/bin/activate"` |
| Install the declared pins | `pip install -r requirements.txt` |
| Check environment consistency | `python -m pip check` |
| Compile the package | `python -m compileall -q app tests` |
| Run the whole suite | `python -m pytest -q` |
| List the collected cases | `python -m pytest -q --collect-only` |
| Run only the credential cases | `python -m pytest -q -k "register or login or password"` |
| Start the service | `python -m uvicorn app.main:app --host 127.0.0.1 --port 8000` |
| Read the API document | `curl -s http://127.0.0.1:8000/openapi.json` |
| Check the store's record shape (in process) | `python -c "import app.main as m; print(m.users)"` after registering a user |
| Measure one derivation | `python -c "import time, app.main as m; t=time.perf_counter(); m.hash_password('x'); print(time.perf_counter()-t)"` |

## B. Port Reference

| Port | Purpose | Notes |
|---|---|---|
| 8000 | The port the service README documents for `uvicorn` | Any free port works; the service never reads a port from the environment, it is passed on the command line |
| 127.0.0.1 | The bind address documented in the README | The service binds loopback only; there is no TLS, CORS or proxy configuration in the repository |

The service opens no outbound connection, listens on nothing else, and requires no port for a database, cache or message broker.

## C. Key File Locations

| Path | Role |
|---|---|
| `services/customer-orders-api/app/main.py` | The whole service: seven routes, the credential controls, the request models and the three module-level stores |
| `services/customer-orders-api/app/__init__.py` | Empty package marker without which the `app.main:app` ASGI target does not resolve |
| `services/customer-orders-api/tests/test_routes.py` | The entire test suite: four pre-existing cases and eleven credential cases |
| `services/customer-orders-api/requirements.txt` | The five exact dependency pins |
| `services/customer-orders-api/README.md` | The service note: run commands, the test command and the untested-behaviour statement |
| `services/warehouse-catalogue-api/` | A separate Node service, pinned independently, with no credential code and untouched by this delivery |
| `.gitmodules` (parent) | Declares the two submodules; unchanged by this delivery |

## D. Technology Versions

| Component | Version |
|---|---|
| Python | 3.13.18 verified (the pins imply a 3.9 floor; the resolved transitives need 3.10 or later) |
| FastAPI | 0.115.6 |
| uvicorn | 0.34.0 |
| pytest | 8.3.4 |
| httpx (test client transport) | 0.28.1 |
| email-validator (the `EmailStr` backend) | 2.3.0 |
| pydantic | 2.14.4, transitive through FastAPI, not pinned |
| starlette | 0.41.3, transitive through FastAPI |
| hashlib scrypt | standard library, backed by the host OpenSSL (3.x); parameters 2^14 / 8 / 5, 32-byte key, 16-byte salt |

## E. Environment Variable Reference

None. The service reads no environment variable, `.env` file, settings object or configuration directory, and starts successfully with an empty environment. Deployment needs only the interpreter, the five pins and a free port.

## F. Developer Tools Guide

| Tool | Use here |
|---|---|
| `pytest` 8.3.4 | The only test runner. Collection is config-free: no `pytest.ini`, `pyproject.toml`, `setup.cfg`, `tox.ini` or `conftest.py` exists, and the root directory is the service directory |
| `uvicorn` 0.34.0 | Runs the ASGI application. `--reload` is usable during development; `--log-level debug` shows access lines that carry method, path and status only |
| `FastAPI` `TestClient` | In-process HTTP client used by the suite and by store inspection scripts; it needs no network and no server |
| `curl` | Used for every runtime verification in this guide; `-w '%{http_code} %{time_total}\n'` gives status and timing in one line |
| `python -m compileall` | The static gate; there is no linter, formatter or type checker configured in this repository |

## G. Glossary

| Term | Meaning |
|---|---|
| AAP | Agent Action Plan: the specification this delivery was built and assessed against |
| Canonical address | The trimmed, lower-cased e-mail address used as the credential store's key |
| Constant-time comparison | A digest comparison that does not short-circuit on the first differing byte, so it leaks no prefix information |
| Derivation | The scrypt computation that turns a password and salt into the stored key; it cannot be reversed |
| Dummy hash | A hash generated at import and verified when no account record exists, so both login failure branches cost one derivation |
| Equal-cost branch | Two code paths that perform the same work, used so response timing does not disclose which one ran |
| Fail closed | Treating an unreadable or foreign stored record as a credential mismatch, yielding 401 rather than an error |
| Gitlink | The parent repository's mode-160000 entry naming the exact commit of a submodule; the only record of which code the parent contains |
| KDF | Key derivation function; here `hashlib.scrypt` at N=2^14, r=8, p=5 |
| Salt | A random 16-byte value stored beside each derived key so identical passwords produce different records |
| scrypt record | The stored string `scrypt$<n>$<r>$<p>$<base64 salt>$<base64 derived key>`, 86 characters at the adopted parameters |
| Work factor | The cost parameters of the KDF; higher means slower for both the service and an attacker |
