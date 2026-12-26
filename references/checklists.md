# Dev Council checklists

Read only the sections that match what the change touches. These are the
standards a careful senior reviewer would hold. The project's own rules
(CLAUDE.md, AGENTS.md, lint and type config, existing patterns) take priority
where they differ.

Sections:
1. Security baseline (always applies)
2. Backend services and APIs
3. Data pipelines, CDC and streaming
4. Databases, SQL and migrations
5. Containers, Kubernetes and deployment
6. Frontend (React / Next.js)
7. LLM and agent code
8. Observability
9. Tests

---

## 1. Security baseline (always applies)

Anchors: OWASP Top 10 and OWASP ASVS.

- No secrets, tokens, passwords or connection strings with credentials in code,
  config committed to git, logs, error messages or test fixtures.
- Every input that crosses a trust boundary (HTTP request, message, file,
  database row from another system, LLM output) is validated before use.
- SQL is parameterised. No string-built queries with user or source data,
  including identifiers (table and column names need an allowlist).
- Authorisation is checked on the server for every resource access, not just
  hidden in the UI. Object IDs from the client are checked against the caller.
- Errors returned to callers do not leak stack traces, internal hostnames,
  credentials or SQL.
- New dependencies are pinned or bounded, come from the official registry, and
  are actually needed.
- Least privilege: service accounts, database users and Kubernetes roles get
  only the permissions this change needs.

## 2. Backend services and APIs

- Every outbound call (HTTP, DB, Kafka, REST to Connect, LLM) has a timeout.
  Retries use backoff with a cap, and only for operations safe to repeat.
- Errors are handled where something useful can be done, and otherwise
  propagated with context. No bare `except:` or `except Exception: pass`.
- Request and response models are typed and validated (e.g. Pydantic); the API
  contract change is backwards compatible or versioned.
- Correct status codes: 4xx for caller errors, 5xx for server faults; error
  bodies follow the project's existing shape.
- Resources are released: connections, files, cursors and clients are closed or
  used via context managers; no per-request client creation in hot paths.
- Configuration comes from the environment or config files (12-factor), with
  safe defaults and a clear error when required config is missing.
- Async code does not call blocking I/O on the event loop.
- Type hints are complete enough for the type checker to be useful on new code.

## 3. Data pipelines, CDC and streaming

- Delivery semantics are explicit: with at-least-once delivery (the usual for
  Kafka and Debezium), consumers are idempotent (upsert by key, dedupe by
  event ID or source position), so redelivery does not double-count.
- Ordering assumptions are justified: ordering holds only within a partition,
  so the partition key must match the entity whose order matters.
- Schema changes are compatible with existing consumers (additive fields,
  defaults for new fields); breaking changes are versioned and coordinated.
- Deletes, tombstones and updates to the primary key are handled, not only inserts.
- Type fidelity across systems: decimal/NUMBER precision and scale, timestamps
  and time zones, nulls vs empty strings, character sets.
- Snapshot vs streaming phases both work, and restarting mid-snapshot or
  mid-stream resumes from stored offsets without gaps or duplicates.
- Poison messages do not stall the pipeline: they are logged, counted and sent
  to a dead-letter path, with enough context to replay.
- Connector and job config is declarative and reviewable; secrets are injected
  from a secret store, not embedded in connector JSON.
- Backpressure and lag are observable (consumer lag, connector task status,
  checkpoint age), and someone would notice if they grew.
- Source-side impact is considered: extra load, supplemental or archive logging
  requirements, privileges the CDC user needs and why.

## 4. Databases, SQL and migrations

- Migrations are forward-only and safe to run on a live system: no long locks
  on large tables, backfills batched, new NOT NULL columns added with a default
  or in steps.
- There is a rollback story (a down migration, or a documented manual step).
- Queries on new access paths have supporting indexes; no N+1 query loops.
- Transactions wrap multi-step writes that must succeed or fail together, and
  are kept short.
- Dialect differences are handled when the code supports several databases
  (identifier quoting and case, limit/offset syntax, date functions, booleans).
- Connection pools are bounded and shared, not created per call.

## 5. Containers, Kubernetes and deployment

- Images are pinned to a version or digest, not `latest`; run as non-root; no
  secrets baked into layers.
- Pods have CPU and memory requests and limits, and readiness and liveness
  probes that reflect real health (readiness waits for dependencies it needs).
- Secrets come from Kubernetes Secrets or an external secret store, never from
  plain ConfigMaps or manifests in git.
- Startup ordering is handled with retries or init containers rather than
  assuming another service is already up.
- Rollout is safe: the new version works alongside the old one during a rolling
  update (compatible schemas and messages), and can be rolled back.
- Persistent data uses volumes with the right access mode and a backup story.
- Manifests for different environments differ only in values, not in structure.

## 6. Frontend (React / Next.js)

- Loading, empty and error states exist for every data fetch, and errors are
  shown in plain language with a way to recover.
- No secrets in client code or `NEXT_PUBLIC_*` variables; tokens are stored and
  sent the way the project's auth library intends.
- Server data is validated before use; nothing from an API or user is rendered
  as raw HTML without sanitising.
- Forms validate on the client for usability and on the server for safety.
- Accessibility basics: labels on inputs, keyboard reachable controls, sufficient
  contrast, meaningful button text.
- Effects have correct dependency arrays and clean up subscriptions and timers.
- The production build and lint pass, not just the dev server.

## 7. LLM and agent code

- LLM output is treated as untrusted input: parsed and validated against a
  schema before it drives tool calls, SQL, file writes or UI rendering.
- Tools exposed to an agent have the least privilege they need; destructive
  tools require confirmation or are not exposed.
- Prompts and tool descriptions do not include secrets or other tenants' data.
- Model calls have timeouts, retries with backoff, token limits and a fallback
  when the model or provider fails.
- Model names and parameters are config, not scattered literals.
- Behaviour that matters is covered by tests with the model mocked, plus at
  least a small evaluation for prompt changes.

## 8. Observability

- Failures are logged once, at the level they are handled, with enough context
  to act (IDs, operation, cause) and without secrets or personal data.
- Logs are structured if the project uses structured logging.
- New background jobs, consumers and connectors expose health and lag, or emit
  metrics the existing dashboards and alerts can use.
- A silent failure is the worst kind: if this code can fail without anyone
  noticing, say how it would be noticed.

## 9. Tests

- New behaviour has a test; a bug fix has a test that fails without the fix.
- At least one failure path is tested (bad input, dependency down, timeout).
- Assertions check outcomes (values, state, calls made), not just "no exception".
- Tests are deterministic: no reliance on wall-clock time, ordering of sets or
  dicts from other systems, network, or shared state between tests.
- External systems are faked at the boundary; the logic under test is real.
- Test names say what behaviour they protect.
