# Cursor Instructions — URL Shortener Assignment (Agentic)

## Objective

Build a production-oriented URL shortener that can reasonably score at least **4.5 out of 5** against the provided AI-Proficient Software Developer rubric.

This solution includes an **agentic URL-safety loop** on the create path (plan → act → observe → decide over deterministic tools), plus production-readiness controls: API key auth, rate limiting, audit logging, OpenAPI, JSON structured logs, HTTP analytics, and bulk create.

Cursor may implement the project automatically in phases, but the human developer remains responsible for all engineering decisions, validation, and final submission.

The final deliverable is a runnable JAR. The repository should also contain enough documentation and tests to support the interview discussion.

---

# 1. Non-Negotiable Rules

## 1.1 Git safety

Cursor must never perform Git write operations.

Cursor may use read-only commands such as:

```text
git status
git diff
git diff --stat
git log
git show
git branch --show-current
git ls-files
```

Cursor must never run:

```text
git add
git commit
git commit --amend
git push
git pull
git merge
git rebase
git cherry-pick
git reset
git restore
git checkout
git switch
git stash
git clean
git tag
git rm
git mv
git update-index
git update-ref
```

Cursor must also never:

- modify anything under `.git`
- alter Git configuration
- create branches or tags
- stage files
- rewrite history
- change author or commit timestamps
- use `--no-verify`
- create scripts or workflows that auto-commit
- claim that a commit was made
- claim that human review occurred

The human developer performs all staging, commits, and pushes manually.

At the end of each phase, Cursor may suggest one commit message, but must not execute it.

---

## 1.2 Honesty and evidence

Cursor must not fabricate:

- test results
- performance results
- build results
- security findings
- AI interactions
- rejected AI suggestions
- development duration
- manual review
- commit activity
- production readiness
- deployment success

Only report what was actually executed or verified.

If a command cannot run, explain why and document the limitation.

---

## 1.3 Automatic coding behavior

Cursor should work automatically through the phases in this file.

For each phase:

1. Inspect the current repository.
2. Identify what already exists.
3. Plan the smallest coherent change.
4. Implement the change.
5. Run focused tests.
6. Fix failures.
7. Run the broader test suite.
8. Update relevant documentation.
9. Report results.
10. Continue to the next phase unless:
   - a blocking requirement is genuinely ambiguous
   - required infrastructure is unavailable
   - the decision would materially change the public API
   - the decision introduces a major security or data model change

Do not artificially delay work.

Do not generate the entire application in one uncontrolled pass.

---

## 1.4 Human ownership

The implementation and documentation must make it clear that AI was used as an accelerator, not as the source of truth.

Cursor should:

- explain major decisions
- identify risks
- identify assumptions
- highlight AI suggestions that required review
- add tests that validate generated code
- document real examples of accepted, changed, or rejected AI recommendations

Cursor must not make the work look falsely non-AI-generated.

The correct goal is transparent, disciplined, human-owned AI-assisted development.

---

# 2. Rubric Target

The assignment is evaluated across these categories:

| Category | Weight | Target |
|---|---:|---:|
| Problem Understanding and Reasoning | 15% | 4.5–5 |
| Software Design and Architecture | 20% | 4.5–5 |
| AI-Assisted Development | 20% | 5 |
| Code Quality | 15% | 4.5 |
| Testing and Reliability | 10% | 4.5 |
| Security and Production Readiness | 10% | 4–4.5 |
| Observability | 5% | 4 |
| Communication and Ownership | 5% | 5 |

Every implementation phase must add real evidence for one or more rubric categories.

---

# 3. Technology Stack

Use the existing project configuration when present.

Preferred stack:

- Java 21
- Spring Boot 3.4
- Maven Wrapper
- PostgreSQL
- Flyway
- Redis
- Spring Security (API key filter — not OAuth/OIDC for MVP)
- springdoc OpenAPI
- Logback + Logstash JSON encoder
- JUnit 5
- Mockito
- Testcontainers
- Spring Boot Actuator
- Micrometer
- Docker Compose
- GitHub Actions

Do not add the following unless the core application is complete and there is a clear reason:

- Kafka
- Kubernetes
- cloud-specific infrastructure
- database sharding
- multi-region deployment
- service mesh
- event streaming platforms
- OAuth2 / OIDC / complex identity platforms
- External LLM APIs for the safety agent (keep the MVP agent deterministic and hermetic)

The assignment should favor a complete, tested solution over unnecessary infrastructure.

Agentic design constraint: the URL safety agent must not fetch destinations (SSRF-safe). Prefer tool interfaces that can later wrap an LLM planner without changing the create-path contract.

---

# 4. Product Requirements

The system must support:

1. Creating a short URL from a destination URL
2. Returning HTTP 201 for successful creation
3. Resolving a short code
4. Returning HTTP 302 with a `Location` header
5. Validating destination URLs
6. Generating unique Base62-style short codes
7. Safely handling short-code collisions
8. Optional expiration dates
9. Disabled links
10. Consistent error responses
11. PostgreSQL persistence
12. Redis cache-aside behavior
13. Database fallback when Redis is unavailable
14. Asynchronous or replaceable analytics event publishing
15. HTTP analytics read API (`GET /api/v1/analytics/{shortCode}`)
16. Bulk create API with per-item partial success
17. Agentic URL safety assessment on create (deterministic multi-tool agent)
18. API key authentication on create, bulk, disable, and analytics
19. Write-path rate limiting
20. Privacy-safe audit logging for management actions
21. Structured JSON logs (ELK/Loki-ready)
22. OpenAPI / Swagger documentation
23. Health endpoints
24. Metrics
25. Automated tests
26. Docker-based local execution
27. A final executable JAR

---

# 5. Assumptions

Document these in `docs/assumptions.md`:

- Redirect traffic is significantly higher than URL-creation traffic (document quantified NFR targets).
- PostgreSQL is the source of truth.
- Redis is only a cache.
- Only HTTP and HTTPS destination URLs are accepted.
- Analytics may be eventually consistent; counters may lag under publisher timeout.
- Redirects must not fail solely because analytics is unavailable.
- The MVP is single-region.
- Management APIs use a shared `X-API-Key` for the interview MVP; redirects remain public.
- OAuth/OIDC is a later upgrade for multi-tenant brokerage identity.
- Multi-region deployment and sharding are future improvements.
- Remote malware/phishing reputation APIs are future improvements (agentic tools are heuristic / SSRF-safe only).
- Local performance testing does not represent production capacity.
- The MVP safety agent is deterministic (no external LLM) so tests stay hermetic.

---

# 6. Architecture Principles

## 6.1 Creation path

```text
Client
  |
API key + rate limit filters
  |
Creation Controller
  |
Request Validation (DestinationUrlValidator)
  |
UrlSafetyAgent (plan → tools → observe → decide)
  |
Short-Code Generator
  |
Creation Service
  |
PostgreSQL
  |
AuditLogger
```

## 6.2 Redirect path

```text
Client
  |
Redirect Controller   (public — no API key)
  |
Redirect Service
  |
Redis Cache
  |
PostgreSQL on cache miss
  |
302 response
  |
Best-effort RedirectEventPublisher
```

## 6.3 Analytics path

```text
Redirect Service
  |
Best-effort Event Publisher
  |
log sink + redirect_analytics aggregates

Client + API key
  |
GET /api/v1/analytics/{shortCode}
  |
AnalyticsQueryService
```

Redirect success must not depend on analytics availability.

## 6.4 Agentic safety path

```text
UrlCreationService
  |
UrlSafetyAgent
  |
  +--> SchemeSafetyTool
  +--> HostRiskTool      (no DNS fetch of hostnames; literal IP / hostname heuristics)
  +--> LengthRiskTool
  |
UrlSafetyAssessment (ALLOW | BLOCK + reasoning trace)
```

Document the agent in `docs/agentic.md`.

## 6.5 Component boundaries

Use clear separation:

- controllers: HTTP concerns
- services: business logic
- repositories: persistence
- validators: input validation
- generators: short-code generation
- cache adapters: Redis behavior
- event publishers: analytics delivery
- agentic tools / agent: destination safety orchestration
- security filters: API key and rate limiting
- audit: privacy-safe management action trail
- exception handlers: API error mapping
- configuration: environment and infrastructure settings
- metrics components: telemetry

Do not place business logic in controllers.

---

# 7. Coding Standards

Use:

- constructor injection
- focused methods
- descriptive names
- immutable DTOs where practical
- UTC timestamps
- `Clock` injection for time-based logic where practical
- configuration properties
- environment variables
- minimal dependencies
- centralized error handling

Avoid:

- field injection
- mutable static state
- unnecessary inheritance
- generic utility classes
- premature abstraction
- comments that repeat the code
- large controllers
- oversized services
- hardcoded credentials
- hardcoded environment URLs
- placeholder methods
- unimplemented TODOs
- fake production behavior
- unused dependencies
- dead code

Comments should explain reasoning, not syntax.

---

# 8. Security Standards

## 8.1 URL validation

Accept only:

```text
http
https
```

Require:

- non-blank input
- valid URI structure
- supported scheme
- valid host
- reasonable maximum length
- no control characters

Reject:

```text
javascript:
file:
data:
ftp:
```

Do not connect to the submitted URL during normal validation.

Do not fetch submitted URLs from the main application.

If reputation scanning is later added, isolate it behind a restricted component with:

- private-address blocking
- loopback blocking
- cloud metadata blocking
- DNS revalidation
- redirect limits
- strict timeouts
- response-size limits
- controlled network egress

## 8.2 Persistence

Use Spring Data repositories or parameterized SQL.

The database uniqueness constraint must be the final uniqueness guarantee.

Do not rely only on:

```java
repository.existsById(code)
```

That check is subject to a race condition.

## 8.3 Logging

Do not log:

- full destination URLs
- query parameters that may contain tokens
- authorization headers
- passwords
- API keys
- database credentials
- raw request bodies
- personal information

## 8.4 Secrets

Read secrets from environment variables.

Do not commit:

- real `.env` files
- passwords
- private keys
- certificates
- access tokens

## 8.5 Required MVP security controls

Implement and document:

- `X-API-Key` authentication for create, bulk, disable, and analytics
- write-path rate limiting (in-memory is acceptable for single-instance MVP)
- privacy-safe audit logging for create/disable/bulk
- agentic HIGH-risk blocking for restricted hosts / private literal IPs / bad schemes
- structural destination validation with no destination fetch

## 8.6 Production gaps (still deferred)

Document deferred controls honestly:

- OAuth/OIDC / fine-grained RBAC
- distributed (Redis-backed) rate limiting for multi-instance deployments
- remote malware / phishing reputation scanning
- CAPTCHA / bot detection
- data retention / erasure workflows
- mTLS / private networking assumptions

Do not claim that deferred controls are implemented.

---

# 9. Database Design

Use Flyway.

The main mapping table should contain fields equivalent to:

```text
short_code
destination_url
status
created_at
updated_at
expires_at
version
```

Requirements:

- `short_code` is the primary key or uniquely constrained
- `destination_url` is required
- `status` is required
- timestamps are required
- expiration is optional
- optimistic versioning may be used
- analytics data is stored separately (for example `redirect_analytics`)
- no synchronously updated click counter in the mapping row

Add indexes only for actual query or cleanup needs.

Document every non-trivial index.

Analytics aggregate table (or equivalent) must support `GET /api/v1/analytics/{shortCode}` without joining click events into `short_urls` synchronously on redirect.

---

# 10. Short-Code Generation

Create:

```java
ShortCodeGenerator
```

Default implementation:

- `SecureRandom`
- Base62 character set

```text
0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ
```

- configurable length
- default length: 7
- startup validation for invalid configuration

Collision behavior:

1. Generate code.
2. Attempt insert.
3. Allow the database constraint to detect collision.
4. Retry only for system-generated codes.
5. Use a configurable maximum retry count.
6. Return a controlled error if exhausted.

Do not claim that random generation guarantees uniqueness.

---

# 11. HTTP API

Protected management APIs require:

```http
X-API-Key: <APP_API_KEY>
```

Public: redirects, Actuator health/info (as configured), OpenAPI/Swagger UI.

## 11.1 Create URL

```http
POST /api/v1/urls
X-API-Key: <APP_API_KEY>
```

Example request:

```json
{
  "destinationUrl": "https://example.com/products/123",
  "expiresAt": "2027-01-01T00:00:00Z"
}
```

Example response:

```json
{
  "shortCode": "aB7xK9P",
  "shortUrl": "http://localhost:8080/aB7xK9P",
  "destinationUrl": "https://example.com/products/123",
  "createdAt": "2026-07-16T20:00:00Z",
  "expiresAt": "2027-01-01T00:00:00Z",
  "status": "ACTIVE"
}
```

Use:

```text
201 Created
```

Validation:

- destination is required
- only HTTP/HTTPS
- expiration must be in the future
- agentic safety may return `URL_SAFETY_REJECTED` for HIGH risk
- missing/invalid API key returns `401 UNAUTHORIZED`
- custom alias rules when implemented

## 11.2 Bulk create

```http
POST /api/v1/urls/bulk
X-API-Key: <APP_API_KEY>
```

- Configurable max batch size (default 20)
- Per-item results with `CREATED` / `FAILED` (partial success)
- HTTP 200 with `results[]` — do not fail the entire batch for one bad URL

## 11.3 Redirect

```http
GET /{shortCode}
```

Behavior:

```text
302 Found       active and unexpired
404 Not Found   unknown code
410 Gone        expired
410 Gone        disabled
400 Bad Request malformed short code
```

Use HTTP 302 by default. No API key required.

## 11.4 Analytics

```http
GET /api/v1/analytics/{shortCode}
X-API-Key: <APP_API_KEY>
```

- Return aggregate counters for an existing short code
- Return 404 when the short code is unknown
- Counters may be eventually consistent with redirect publishing

## 11.5 Disable

```http
DELETE /api/v1/urls/{shortCode}
X-API-Key: <APP_API_KEY>
```

Behavior:

- soft-disable
- update modification timestamp
- invalidate Redis
- audit log
- return 204
- return 404 when not found

## 11.6 OpenAPI

Expose:

- Swagger UI (for example `/swagger-ui.html`)
- OpenAPI JSON (for example `/v3/api-docs`)

Document the API key security scheme.

---

# 12. Redis Behavior

Add Redis only after PostgreSQL creation and redirect flows are stable.

Use cache-aside behavior.

Requirements:

- PostgreSQL remains authoritative
- cache active mappings
- do not cache beyond URL expiration
- optionally use short negative caching
- invalidate on status or destination changes
- fall back to PostgreSQL during Redis failure
- record cache hit, miss, and failure metrics
- avoid distributed locks unless tests prove the need
- use TTL jitter only when justified

Redis failure must not make valid links unavailable while PostgreSQL is healthy.

---

# 13. Analytics Behavior

Do not synchronously update click counts on the `short_urls` mapping row during redirect.

Use a replaceable interface such as:

```java
RedirectEventPublisher
```

Requirements:

- strict publish timeout
- redirect continues if publishing fails
- failure metric
- minimal event fields
- no raw IP unless explicitly required
- clear retry or event-loss behavior
- duplicate-event strategy documented
- persist aggregate counters for the HTTP analytics API when practical
- expose `GET /api/v1/analytics/{shortCode}` behind API key auth

Kafka is optional and should not be added unless justified.

An in-process adapter or lightweight event implementation is acceptable if the interface and failure behavior are clean.

---

# 14. Error Handling

Use centralized exception handling.

Return a stable error structure containing:

```text
timestamp
status
errorCode
message
path
requestId
```

Do not expose:

- stack traces
- SQL details
- database names
- class names
- internal exception messages
- credentials

Create controlled exceptions for:

- invalid destination
- invalid short code
- unknown short code
- expired short code
- disabled short code
- duplicate custom alias
- generation retry exhaustion
- unauthorized (missing/invalid API key)
- rate limit exceeded
- URL safety rejected (agentic HIGH risk)
- bulk limit exceeded

---

# 15. Testing Strategy

## 15.1 Unit tests

Cover:

- Base62 generator
- valid and invalid URLs
- expiration
- disabled state
- collision retry
- retry exhaustion
- exception mapping
- cache behavior
- analytics failure behavior
- UrlSafetyAgent ALLOW / BLOCK decisions
- bulk create partial success and batch-size rejection

## 15.2 Controller tests

Cover:

- status codes
- response body
- validation errors
- error schema
- redirect `Location` header

## 15.3 Integration tests

Use PostgreSQL Testcontainers.

Do not rely only on H2.

Cover:

1. Flyway migration (including analytics schema when present)
2. Create URL through HTTP with API key
3. Reject create without API key (`401`)
4. Verify persistence
5. Resolve short code through HTTP
6. Verify 302 and Location
7. Analytics endpoint after redirects
8. Bulk create partial success
9. Unknown code
10. Expired code
11. Disabled code
12. Collision handling where practical

## 15.4 Redis tests

Cover:

- cache hit
- cache miss
- cache invalidation
- expiration-aware TTL
- negative caching
- Redis unavailable
- PostgreSQL fallback

## 15.5 Reliability tests

Cover:

- Redis failure
- analytics failure
- database failure
- retry exhaustion
- concurrent alias requests
- bounded timeout behavior

## 15.6 Test execution

For every phase:

1. Run the focused test.
2. Fix the smallest root cause.
3. Rerun the failed test.
4. Run the broader suite.
5. Report the exact command.
6. Report the actual result.

Never disable failing tests to make the build green.

---

# 16. Observability

## 16.1 Health

Use Spring Boot Actuator.

Expose only appropriate health information.

Document production restrictions for sensitive actuator endpoints.

## 16.2 Metrics

Add:

- URL creation count
- redirect count
- creation latency
- redirect latency
- cache hits
- cache misses
- cache failures
- unknown-code count
- expired-code count
- disabled-code count
- collision retry count
- analytics publication failures

## 16.3 Structured logs

Ship JSON console logging suitable for ELK/Loki (for example `logback-spring.xml` + Logstash encoder). Optional human-readable profile is fine for local demos.

Include useful fields:

```text
timestamp
service
environment
requestId
traceId
operation
status
latency
cacheResult
errorCode
```

Do not log full destinations, API keys, or secrets.

## 16.4 Targets

Targets may be documented.

Do not present targets as measured results.

Example targets:

```text
99.99% redirect availability
99% cached redirect latency under an agreed threshold
bounded creation error rate
```

## 16.5 OpenAPI

Publish OpenAPI for client generation and contract review. Keep annotations/security scheme aligned with the real API key header.

---

# 17. Required Documentation

Maintain:

```text
README.md
docs/requirements.md
docs/assumptions.md
docs/architecture.md
docs/tradeoffs.md
docs/agentic.md
docs/ai-usage-log.md
docs/test-strategy.md
docs/security.md
docs/operations.md
docs/interview-notes.md
docs/rubric-evidence.md
docs/data-model.md
```

## README must include

- project purpose
- architecture summary
- technology choices
- prerequisites
- setup
- environment variables (including `APP_API_KEY` and agentic toggles)
- startup
- shutdown
- tests
- API examples (create, bulk, redirect, analytics, disable) with API key where required
- OpenAPI / Swagger links
- health endpoint
- metrics endpoint
- security summary
- known limitations
- future improvements
- AI-assisted development summary
- JAR build and run instructions

## Architecture documentation

Explain:

- creation path (including agentic safety)
- redirect path
- cache behavior
- analytics behavior and HTTP analytics API
- database choice
- scaling path
- failure handling

## Agentic documentation (`docs/agentic.md`)

Explain:

- why an agent belongs on the create path
- plan → act → observe → decide loop
- tools and SSRF posture (no destination fetch)
- ALLOW / BLOCK configuration
- extension path toward an optional LLM planner

## Tradeoffs documentation

Cover:

- PostgreSQL versus distributed key-value databases
- random codes versus sequence-derived codes
- 302 versus 301/308
- cache-aside versus alternatives
- synchronous versus asynchronous analytics
- Testcontainers versus H2
- custom aliases versus generated codes
- strong versus eventual consistency
- bulk partial success versus all-or-nothing
- API key versus OAuth/OIDC
- deterministic agent tools versus external LLM planner

## Security documentation

Include:

- implemented controls (API key, rate limit, audit, agentic HIGH-risk block)
- deferred controls
- SSRF considerations
- secrets handling
- logging rules
- production gaps
- known risks

## Operations documentation

Include:

- startup
- shutdown
- health checks
- metrics
- OpenAPI endpoints
- JSON vs text logging profile
- common failures (including `401`, `429`, `URL_SAFETY_REJECTED`)
- Redis failure behavior
- database failure behavior
- analytics failure behavior
- suggested alerts
- SLO / NFR targets
- recovery notes

---

# 18. AI Usage Log

Maintain:

```text
docs/ai-usage-log.md
```

Each real entry should contain:

```markdown
## Task or decision

Date:

### Goal

### Context provided to Cursor

### Prompt summary

### Cursor recommendation

### My evaluation

### What I accepted

### What I changed or rejected

### Reason

### Validation performed

### Related files and tests
```

Good real examples include:

- Cursor suggested `existsById()` before insert; changed to database-constraint collision handling.
- Cursor suggested synchronous click-count updates; changed to asynchronous event publishing.
- Cursor suggested H2-only integration tests; changed to PostgreSQL Testcontainers.
- Cursor logged full URLs; changed to privacy-safe logging.
- Cursor accepted unsupported URL schemes; tests exposed the defect and validation was corrected.
- Cursor returned HTTP 200 for creation; changed to HTTP 201.
- Cursor suggested an external LLM safety agent; changed to a deterministic multi-tool agent for hermetic tests.
- Cursor suggested all-or-nothing bulk transactions; changed to per-item partial success.
- Cursor suggested OAuth2 for MVP; changed to shared API key with an OIDC upgrade path documented.

Only record examples that actually occurred.

---

# 19. Implementation Phases

Cursor should complete these phases automatically and sequentially.

---

## Phase 1 — Repository assessment and planning

Tasks:

- inspect repository
- identify current files and dependencies
- identify missing pieces
- create or update:
  - `docs/requirements.md`
  - `docs/assumptions.md`
  - `docs/architecture.md`
  - `docs/tradeoffs.md`
  - `docs/ai-usage-log.md`
  - `docs/rubric-evidence.md`

Do not write application code before understanding the repository.

Rubric evidence:

- problem reasoning
- architecture
- communication
- AI ownership

---

## Phase 2 — Project foundation

Tasks:

- configure Java 21
- configure Spring Boot
- configure Maven Wrapper
- add PostgreSQL
- add Flyway
- add Docker Compose
- add test configuration
- add startup test
- add environment-variable configuration

Do not implement the APIs yet.

Run:

```text
./mvnw clean test
```

or on Windows:

```text
mvnw.cmd clean test
```

---

## Phase 3 — Domain and persistence

Tasks:

- create `ShortUrl`
- create status enum
- create repository
- create Flyway migration
- add database constraints
- add focused persistence tests
- document data model

Do not add Redis yet.

---

## Phase 4 — Short-code generator

Tasks:

- create generator interface
- implement SecureRandom Base62 generator
- configure default length
- validate configuration
- add tests

Document that uniqueness is enforced by the database constraint.

---

## Phase 5 — URL validation

Tasks:

- create destination validator
- accept only HTTP/HTTPS
- reject malformed values
- reject missing hosts
- reject control characters
- reject oversized input
- add tests
- document SSRF reasoning

Do not make network requests.

---

## Phase 6 — Creation API

Tasks:

- implement `POST /api/v1/urls`
- return 201
- keep controller thin
- validate expiration
- implement collision retry
- use database constraint
- leave a clear hook for agentic safety (Phase 20) after structural validation
- add service tests
- add controller tests
- add integration tests

Do not add Redis yet.

---

## Phase 7 — Redirect API

Tasks:

- implement `GET /{shortCode}`
- return 302
- set `Location`
- return 404 for unknown
- return 410 for expired
- return 410 for disabled
- return 400 for malformed
- add service and HTTP tests

---

## Phase 8 — Central error handling

Tasks:

- add `@RestControllerAdvice`
- create stable error schema
- add request ID
- prevent internal detail leakage
- add tests for each public error

---

## Phase 9 — PostgreSQL Testcontainers

Tasks:

- add PostgreSQL Testcontainers
- verify Flyway
- test full create-and-redirect flow
- test unknown
- test expired
- test disabled
- test persistence behavior
- document actual test command and result

---

## Phase 10 — Optional custom alias and idempotency

Before implementing, review the existing API.

If the feature adds excessive scope, document it as deferred.

If implemented:

- validate alias characters
- enforce min/max length
- reserve system words
- return 409 on conflict
- do not retry custom aliases
- add concurrency tests
- define idempotency behavior clearly

---

## Phase 11 — Redis

Tasks:

- add cache-aside behavior
- preserve PostgreSQL authority
- add expiration-aware TTL
- add invalidation
- add negative caching if useful
- add database fallback
- add cache metrics
- add tests

Do not change public API behavior.

---

## Phase 12 — Disable operation

Tasks:

- implement soft-disable
- update timestamp
- invalidate cache
- return 204
- return 404 if missing
- protect with API key authentication
- add audit logging
- add tests

---

## Phase 13 — Analytics event publisher and HTTP API

Tasks:

- create replaceable event publisher
- use strict timeout
- do not block redirects
- add failure metrics
- minimize event data
- persist aggregate counters (Flyway migration)
- implement `GET /api/v1/analytics/{shortCode}` behind API key
- add publisher and integration tests
- document loss and retry behavior

Do not add Kafka unless justified.

---

## Phase 14 — Security and abuse controls

Implement:

- `X-API-Key` filter for create, bulk, disable, analytics
- write-path rate limiting
- privacy-safe audit logging
- OpenAPI security scheme documentation

Review:

- URL validation
- SSRF / agentic host heuristics
- SQL injection
- secret management
- logging
- alias enumeration
- dependency risks
- data retention
- actuator exposure

Update:

```text
docs/security.md
```

---

## Phase 15 — Observability and OpenAPI

Tasks:

- JSON structured logging (`logback-spring.xml`)
- request ID
- Actuator
- Micrometer
- creation metrics
- redirect metrics
- cache metrics
- failure metrics
- springdoc OpenAPI / Swagger UI
- operations documentation
- quantified NFR targets in requirements (as targets, not measured claims)

Do not claim unmeasured latency.

---

## Phase 16 — Reliability testing

Tasks:

- Redis failure
- analytics failure
- collision exhaustion
- database failure
- timeout behavior
- concurrent alias requests
- bounded retries

Document expected user-visible behavior.

---

## Phase 17 — Docker and CI

Tasks:

- multi-stage Dockerfile
- non-root user where practical
- external configuration
- health checks
- Docker Compose
- GitHub Actions
- compile
- unit tests
- integration tests
- package JAR

Do not skip tests.

---

## Phase 18 — Final code review

Review for:

- duplicate code
- large classes
- large methods
- unnecessary abstractions
- dead code
- unused dependencies
- leaked secrets
- sensitive logging
- race conditions
- missing timeouts
- unbounded retries
- placeholder behavior
- inaccurate documentation
- weak assertions

Apply the smallest corrections.

Run the full suite.

---

## Phase 19 — Final JAR validation

Build:

```text
mvnw.cmd clean verify
```

or:

```text
./mvnw clean verify
```

Identify the exact JAR intended for submission.

Run the exact JAR:

```text
java -jar target/<final-jar-name>.jar
```

Verify:

1. application starts
2. health endpoint works
3. create without API key returns 401
4. create with API key returns 201
5. redirect works
6. analytics endpoint returns counters
7. invalid URL is rejected
8. unknown code returns 404
9. expired or disabled link returns 410
10. OpenAPI docs are available
11. Redis failure falls back to PostgreSQL
12. metrics are available
13. no secrets are packaged

Inspect the JAR contents for:

```text
git.properties
build-info.properties
MANIFEST.MF
```

Document whether Git metadata is embedded.

Do not remove normal build metadata unless there is a reason.

---

## Phase 20 — Agentic URL safety

Tasks:

- implement `UrlSafetyAgent` with plan → act → observe → decide
- implement deterministic tools (scheme, host risk, length at minimum)
- never fetch the destination URL from tools
- block HIGH risk when configured
- wire into create path after structural validation
- add unit tests for ALLOW and BLOCK
- document in `docs/agentic.md`
- record accept/reject AI decisions in `docs/ai-usage-log.md`

Do not require an external LLM API for the MVP agent.

---

## Phase 21 — Bulk create

Tasks:

- implement `POST /api/v1/urls/bulk`
- enforce max batch size
- return per-item `CREATED` / `FAILED` results
- keep each item on the normal create path (validation + agent + persistence)
- protect with API key and rate limiting
- add unit and integration coverage
- document tradeoff versus all-or-nothing batches

---

# 20. Cursor Response Format

Before each phase:

```text
Phase:
Rubric categories addressed:
Current repository state:
Assumptions:
Affected components:
Risks:
Implementation plan:
Validation plan:
```

After each phase:

```text
Phase completed:
Files changed:
Important decisions:
Tests executed:
Actual results:
Rubric evidence added:
Remaining risks:
Human review items:
Suggested commit message:
```

Always end with:

```text
No files were staged, committed, pushed, tagged, or added to Git history.
```

---

# 21. Final Review Criteria

Do not declare completion until:

- the JAR builds
- the exact submitted JAR runs
- create flow is manually verified (with API key)
- create without API key returns 401
- redirect flow is manually verified
- analytics HTTP API is manually verified
- bulk create is covered by tests
- agentic HIGH-risk rejection is covered by tests
- OpenAPI endpoint responds
- the full automated test suite passes
- Flyway works on a clean database (including analytics migration)
- Redis fallback is tested
- analytics failure does not break redirects
- health and metrics are documented
- security limitations are documented honestly
- `docs/agentic.md` exists and matches the implementation
- README commands are accurate
- AI usage log contains only real interactions
- known limitations are listed
- interview notes are prepared (including agentic and API key answers)
- rubric evidence points to actual files and tests
- no Git write operation was performed by Cursor (unless the human explicitly requests Git writes)

---

# 22. Interview Preparation

Prepare concise answers for:

- How did you decompose the problem?
- What assumptions did you make?
- Why PostgreSQL?
- Why Redis?
- Why is Redis not authoritative?
- Why HTTP 302?
- How are collisions handled?
- What happens when Redis fails?
- What happens when analytics fails?
- How is SSRF avoided?
- How does the agentic safety loop work?
- Why a deterministic agent instead of an external LLM?
- Why API key instead of OAuth for the MVP?
- Why bulk partial success?
- Why Testcontainers?
- What AI tools were used?
- How were prompts structured?
- What AI output was changed or rejected?
- How were hallucinations detected?
- What is not production-ready?
- What would you improve with more time?
- How would the design scale?

The final explanation should demonstrate full ownership.

---

# 23. Current solution status

When the repository already contains the completed MVP + agentic gap-closure work:

1. Inspect against this file.
2. Do not rebuild from scratch.
3. Fix only real gaps versus these requirements.
4. Keep tests green.
5. Keep documentation accurate.
6. Prefer smallest coherent changes.

Primary evidence locations:

```text
docs/agentic.md
docs/security.md
docs/rubric-evidence.md
docs/ai-usage-log.md
src/main/java/com/example/urlshortener/agentic/
```

---

# 24. First Command to Cursor

When this file is added to the project root, start Cursor Auto mode with:

```text
@instructions.md

Follow this file as the controlling instruction for the repository.

This is the agentic URL shortener solution. Prefer inspecting existing work over rebuilding.

Work automatically through remaining incomplete phases (or gap-closure against sections 4–16 and 20–21).

Do not perform any Git write operation unless the human explicitly requests it.

For each phase or gap:
- inspect existing work
- implement the smallest coherent change
- run focused tests
- fix failures
- run the broader test suite
- update documentation
- report actual results
- continue automatically unless a genuinely blocking architectural or security decision requires human input

Do not fabricate results.
Do not claim human review.
Do not stage, commit, push, tag, or modify Git history unless explicitly asked.

The final goal is a tested executable JAR and complete rubric evidence for the agentic solution.
```
