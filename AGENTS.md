# AGENTS.md

> **Start here:** [Canonical Git baseline and continuation contract](notes/06-CANONICAL-BASELINE-FREEZE.md). Verify its source anchor and current HEAD before changing code; historical test results are not fresh CI acceptance.

## Purpose

This repository is a Git Smart HTTP v2 server implemented on Cloudflare Workers with Durable Objects, R2, KV, React SSR, and a small amount of client-side hydration.

Write changes against the current source tree, not the docs alone. Some documentation is slightly behind the live layout.

## Rules from the user

- Reuse existing types/helpers/methods. Do not invent new types/helpers/method unnecessarily, especially do not use any or casting.
- Prefer clarity over cleverness. Favor explicit names and intermediate types over dense inline expressions. Small duplication is acceptable when it materially improves readability and maintenance.
- Comment the code, especially around nuanced behaviors and footguns. This is also not an excuse to be lean on comments.
- Prioritize lookup on `cloudflare-docs` mcp for up-to-date Cloudflare developer docs (if available). Fallback to searching the web if you cannot find the relevant information on this mcp

### Avoid transitive boundary crossings

- Try to keep cross-runtime boundaries to a single hop from the caller. Workers -> DO, Workers -> R2, or DO -> R2 are allowed, but do not chain boundaries transitively. In particular, Workers -> DO -> R2 is not allowed in most circumstances.
- Retain strict mutation boundaries between R2, Workers, and Durable Object: Durable Objects can hold a transaction against its object. Do not attempt to propose a design that resembles a distributed transaction (e.g. Workers reads a row, decide on resolutions, then invoke Durable Object RPC to mutate)
- If there needs to be resolution, Durable Object can resolve that conflict in a transaction and return a tagged union for Workers to decide
- If you need to reach for `blockConcurrencyWhile` in an Durable Object RPC, your design is probably wrong. Try again.
- In general: Workers stays stateless, no mutations; Durable Objects are stateful, transactional.

### Error handling

- Durable Objects do not throw. Use tagged union between Workers and Durable Objects to communicate outcome.
- Reserve `throw` in Durable Object for FUBAR

### No ad-hoc or duplicated types

- Before introducing a type, check whether a canonical one already exists. Key hubs:
  `src/worker/git/core/objects.ts` (GitObjectType), `src/worker/common/hex.ts` (OID helpers, zeroOid),
  `src/worker/git/object-store/support.ts` (typeCodeToObjectType), `src/worker/git/operations/limits.ts` (Limiter).
- Do not use `ReturnType<>`, `Awaited<ReturnType<>>`, or inline union literals when a named
  type already covers the shape. Extract a named type alias if one doesn't exist yet.
- Do not duplicate helpers. If you need `isZeroOid` or `typeCodeToObjectType`, import the
  existing one—don't redefine it locally.
- Watch for unused imports left behind after refactors; remove them.

### Keep comments in sync with code

- When modifying behavior, update every comment, JSDoc, and inline note that describes the
  old behavior in the same change. Outdated comments are worse than no comments.
- Review neighboring comments when editing a function—if the surrounding prose no longer
  matches the logic, fix it.

### Remove implementation-phase language

- Do not leave wording like "Phase 1/2/3", "TODO: next phase", "streaming-push WIP", or
  similar milestone markers in code, comments, or filenames once the feature is merged or
  the phase boundary is no longer meaningful. These create confusion for future readers.
- If a prior change left such references and you're editing the same area, clean them up.

### Visibility logging on new code paths

- Every non-trivial code path that touches R2, DO RPC, or background work must include
  structured logging using `createLogger` from `src/worker/common/logger.ts` (or the DO's
  `this.logger`).
- Follow the established conventions: kebab-case message identifiers scoped by component
  (e.g. `"receive:finalize-committed"`), appropriate log level (debug for flow, info for
  state changes, warn for recoverable errors, error for hard failures), and structured
  extra fields with relevant context (oid, packKey, counts, etc.).
- When adding a branch or error path to an existing function that already logs, add
  matching visibility for the new path—don't leave silent gaps.

### Limiter usage on platform-bound calls

- Every R2 read/write and outbound DO RPC in a request-scoped code path must go through
  the `Limiter` from `src/worker/git/operations/limits.ts` via `limiter.run(label, fn)`.
  Obtain the limiter with `getLimiter(cacheCtx)` or pass it through options.
- Use a descriptive label prefixed by target (e.g. `"r2:get-pack"`, `"do:get-object-compat"`).
- Respect the subrequest budget (`DEFAULT_SUBREQUEST_BUDGET = 900`). If the code path has
  its own budget (like `RECEIVE_SUBREQUEST_BUDGET`), use `countSubrequest()` to track it.
- Never bypass the limiter for "just one call"—the hard 1000-subrequest and
  6-concurrent-connection ceilings apply to the entire request, not individual call sites.

## Stack At A Glance

- Runtime: Cloudflare Workers with `nodejs_als`
- Language: TypeScript ESM, strict mode
- UI: React 19 SSR via `react-dom/server`, client islands, Tailwind CSS v4, Vite
- Storage: Durable Object storage, Durable Object SQLite via `drizzle-orm/durable-sqlite`, R2, KV
- Routing: `Hono`
- Path alias: `@/*` maps to `src/*`
- Formatting: Prettier only; no ESLint config is present

## First Files To Read

- `src/worker/index.ts`: top-level router registration and route ordering
- `src/worker/routes/git.ts`: Git Smart HTTP endpoints, upload-pack/receive-pack behavior
- `src/worker/routes/admin.ts`: owner-authenticated admin JSON endpoints
- `src/worker/routes/auth.ts`: auth UI and auth API endpoints
- `src/worker/do/repo/repoDO.ts`: repository Durable Object — metadata authority, receive leases, compaction, and background work
- `src/worker/do/repo/db/dal/`: the required access layer for SQLite-backed repo metadata
- `src/client/server/render.tsx` and `src/client/server/registry.tsx`: SSR view registration and rendering
- `wrangler.jsonc`: bindings, vars, assets handling, compatibility date

## Directory Map

- `src/worker/routes/`: HTTP route registration and route handlers
- `src/worker/do/repo/`: repository Durable Object, receive, compaction, idle cleanup, storage, DB
- `src/worker/auth/`: authentication, session and PAT logic; the former AuthDurableObject was removed by Wrangler migration v3
- `src/worker/git/core/`: low-level Git protocol parsing and object helpers
- `src/worker/git/operations/`: fetch, read-path logic, streaming upload-pack implementation
- `src/worker/git/pack/`: pack assembly, pack indexing, pack metadata helpers
- `src/client/pages/`: route-level React pages
- `src/client/components/`: shared SSR components
- `src/client/islands/`: client-only interactive modules
- `src/client/entries/`: Vite client entrypoints used by SSR pages
- `src/shared/web/`: browser-safe request parsing, formatting, MIME/JSON helpers
- `src/worker/common/`: Worker response, logging, compression, stubs, progress helpers
- `test/`: Vitest worker integration tests and Node unit tests
- `docs/`: architecture and API notes; useful, but verify against source before relying on path details

## Core Invariants

- Route order matters. `registerAuthRoutes(router)` must stay before `registerUiRoutes(router)` so `/auth` is not shadowed by `/:owner`.
- The Worker owns HTML routing. `wrangler.jsonc` sets `assets.html_handling` to `"none"`; do not move page ownership into the assets layer by accident.
- The repo Durable Object is the source of truth for a single repository. Keep refs/HEAD authority there.
- SQLite access for repo metadata must go through `src/worker/do/repo/db/dal/`. Do not add ad hoc raw Drizzle queries in unrelated files.
- `RepoDurableObject.fetch()` intentionally exposes only a small HTTP surface. Keep typed RPC methods as the default internal interface.
- Receive uses a lease model: one active receive lease at a time, acquired via `beginReceive()` and committed via `finalizeReceive()`. Concurrent pushes receive `503 Retry-After: 10`.
- Git fetch paths are streaming-sensitive. Avoid unnecessary buffering on upload-pack and pack assembly paths.
- Git pushes require a D1-backed PAT with `level = "push"`; HTTP Basic username must match the route namespace slug.
- UI rendering goes through `renderUiView()` and the view registry in `src/client/server/registry.tsx`. New pages should plug into that system rather than inventing a parallel renderer.


## Mandatory consolidated delivery and anti-loop contract

These owner-directed rules govern planning, implementation, CI, recovery, and handoff for every approved phase or step. They supplement the architecture rules below. An explicit current Scope Lock, release gate, or authorization boundary remains controlling; these rules never grant write access to protected paths or permission to waive security gates.

### Plan once, execute the approved scope to completion

- Read the latest verified baseline, active roadmap, execution ledger, actual-status report, open items, and relevant project-memory handoff before starting. Verify live repository, branch, HEAD, tree, tracked count, and existing CI/artifact identities. Resume from the latest verified state, not an older conversation or a guessed baseline.
- Before requesting implementation approval, perform one consolidated, evidence-backed investigation of all known related defects. Trace each defect across its actual owning modules, callers, shared helpers, configuration, generated types, tests, CI, and dependencies. Distinguish confirmed RCA from hypotheses. Record exact paths and conditional causal owners, protected paths, regression requirements, and acceptance criteria in the existing phase notes.
- Check prerequisite availability before freezing a plan: original fixtures and independent hashes, registry/peer constraints and supported alternatives, runner capacity, credentials/bindings, external environments, independent review, and approvals. Assign owners and classify each prerequisite as available, agent-resolvable, or externally blocked. Do not schedule a gate known to be impossible with available inputs.
- Deliver one consolidated plan, exact Scope Lock, and copyable approval command for the complete remaining work. Include a bounded recovery allowance for foreseeable causal defects and CI/harness corrections. Do not split one defect family into arbitrary micro-phases or approval cycles. An approved two-step plan stays two steps unless the owner explicitly changes it.
- Once approved, execute all feasible in-scope work in the same existing phase, including diagnosis, causal fix, focused regression, evidence and documentation. Do not stop after finding a fix already authorized or ask again for approval already granted. Continue independent work even when another gate is externally blocked.
- Never silently broaden scope. If a newly proven causal owner is protected, complete independent authorized work first, then consolidate every necessary additional exact path with code evidence and a single amendment request. No speculative additions, unrelated refactors, new branches/PRs, or new phases without owner authorization.

### CI discipline and minimum necessary qualification

- Use the approved hosted CI platform; personal PC/RDP is backup-only unless explicitly authorized. Preserve automatic CI on executable pushes when required by the current plan. Do not trigger builds for documentation-only updates or known-unavailable external inputs when the approved workflow permits a documentation-only skip.
- Before triggering CI, validate workflow YAML, event/branch filters, expressions, exact checkout/recovery parent and tree, pinned action and tool versions, shell/JS syntax, replacement-anchor uniqueness, script-size limits, artifact paths, required permissions, generated-type commands, and complete allowlist. Validate immutable candidate reconstruction and expected changed paths. Do not push a known-invalid workflow; record which preflight checks could not be performed.
- First reproduce a confirmed defect with focused red evidence where feasible; then implement the minimal causal patch and qualify with focused green evidence and actual runtime postconditions. Capture bounded credential-safe diagnostics, distinguish expected rejection from arbitrary failure, and keep independent checks and evidence export executable even when an unrelated assertion fails.
- Use one consolidated qualification run by default. A further targeted run requires a specific new causal correction, changed executable bytes, genuinely new external evidence, or documented transient runner failure. Record the reason, exact delta, and affected lanes before triggering it. Prefer failed-job or affected-subsystem qualification when valid; no blind retry, repeated full discovery, polling loop without purpose, or full CI rerun merely to reproduce already verified results.
- A repeated identical failure or unchanged rejected dependency graph is a stop condition for that branch of investigation. Reconcile its RCA, available supported alternatives, and missing inputs once; continue other feasible work. Do not ask the owner to resend an identical command with no new evidence.
- Preserve prior PASS evidence only when the relevant executable, test, config, dependency and environment identity is verified; label historical evidence separately from fresh results. Do not weaken/delete assertions, substitute synthetic evidence for mandatory original fixtures, hide failure with skip/continue-on-error, or present partial validation as final acceptance.

### Security, immutable evidence, and truthful closure

- Qualify complete exact dependency graphs, peer integrity, full/runtime audits, advisory applicability, supported toolchain compatibility and affected tests. Investigate official package renames and supported alternatives before repeated version probes. No speculative overrides, forced audit fixes, arbitrary downgrades, unofficial patched forks, or unapproved prereleases. Runtime-only zero findings does not waive a mandatory full-graph gate.
- No self-approval or risk waiver. Independent risk disposition, where the owner explicitly permits that route, must identify exact candidate/lock, advisories and reachability, compensating controls, responsible reviewer/owner, expiry and remediation trigger. Do not mark a gate passed unless its actual required acceptance or explicitly authorized independent disposition is recorded.
- Export one immutable consolidated candidate and credential-safe evidence, including exact trigger/parent/tree, binary full-index patch or equivalent postimages, all changed Git blob IDs, checksums, protected path/mode/blob parity, actual test counts and run/job/artifact IDs. Keep a recoverable copy in the authorized project memory/backup. Do not publish unqualified application code, merge main, release or deploy without separate authorization.
- Keep execution progress, actual implementation status and gate status distinct: IMPLEMENTED, VERIFIED, PARTIAL, BLOCKED, NOT RUN, ACCEPTED. Never manufacture a PASS, independent review, fixture provenance, completed work, or future background execution. A successful targeted run is not full production acceptance.
- Every terminal response must contain the actual completed changes, evidence and exact continuation baseline, known errors/limitations, remaining gate owners and concrete resolution, and a compact disposition. For any remaining implementation, include one consolidated scope-locked plan and copyable approval command if new authority is genuinely needed; otherwise provide a conditional resume command using existing approval and state the precise trigger. Never end with only a blocker report or an instruction to repeat an unchanged approval.
- On a genuine external block, preserve all feasible completed work and freeze a resumable handoff in the existing notes and authorized project memory. State the exact missing input or decision, owner, retrieval/delivery method, and acceptance test. Resume only when that prerequisite or other material evidence changes. Do not invent an additional phase to rename the same blocker.
- Final acceptance is a separate evidence-based decision: all mandatory gates must pass or receive their explicitly permitted independent disposition, protected parity must hold, and required review/staging/rollback evidence must exist. No phase-count, time-pressure, or owner frustration justifies bypassing a gate.

## Normal Workflow For Agents

1. Check repo state first with `git status --short`.
2. Read the smallest relevant slice of the codebase before editing.
3. Prefer narrow changes in the subsystem that owns the behavior.
4. Run the smallest useful validation commands before finishing.
5. Update tests when behavior changes.

Dirty worktrees are normal here. Do not overwrite or revert unrelated user changes.

## Commands

### Install and run

```bash
npm install
npm run dev
```

### Build and static validation

```bash
npm run build
npm run typecheck
npm run format:check
```

### Formatting

```bash
npm run format
```

### Tests

`npm run test` runs Node Vitest tests for non-worker units in `test/**/*.test.ts` excluding `*.worker.test.ts`.

`npm run test:workers` runs Vitest against Cloudflare worker integration tests.

`npm run test:auth` runs only `test/auth.worker.test.ts`.

The 42 MiB pack-indexer fixture test is opt-in. Use `PACK_INDEXER_FIXTURE=1 npx vitest run --config vitest.config.ts test/pack-indexer-fixture.worker.test.ts` when you intentionally want to run it.

Targeted commands:

```bash
npx vitest run --config vitest.unit.config.ts test/object-parse.test.ts
npx vitest run --config vitest.config.ts test/streaming-receive.worker.test.ts
npx vitest run --config vitest.config.ts test/auth.worker.test.ts
```

### Cloudflare and schema maintenance

```bash
npm run cf-typegen
npm run db:generate
```

Do not edit generated migrations under `drizzle/repo-do/` manually. Treat `src/worker/do/repo/db/schema.ts` as the source of truth: make the schema change there first, then run `npm run db:generate` to generate the migration.

## Validation By Change Type

- Git protocol, DO, pack, compaction, caching, or routing changes:
  run `npm run typecheck` and the relevant worker tests in `test/*.worker.test.ts`
- Auth changes:
  run `npm run test:auth`
- Pure parsing or helper changes:
  run the targeted Node Vitest test plus `npm run typecheck`
- UI-only SSR/component changes:
  run `npm run typecheck`; if route behavior changed, add relevant worker coverage
- SQLite schema or DAL changes:
  run `npm run db:generate`, `npm run typecheck`, and the worker tests that cover the affected flow

## UI Notes

- Design context (audience, brand personality, aesthetic direction, color/typography choices) lives in `PRODUCT.md` at the project root. Read it before making visual or UX decisions.
- SSR pages live in `src/client/pages/`.
- Shared shell/document logic lives in `src/client/server/`.
- Client interactivity should stay in focused islands under `src/client/islands/`.
- If a page needs client code, wire it through `src/client/entrypoints.ts` and `src/client/server/registry.tsx`.
- Shared CSS starts at `src/client/styles.css`, which imports `src/client/styles/app.css`.

## Testing Notes

- Worker Vitest uses `@cloudflare/vitest-pool-workers` and points at `src/worker/index.ts`.
- Node unit tests use `vitest.unit.config.ts`.
- The Vitest pool compatibility date should stay aligned with `wrangler.jsonc`.
- Stable test env vars are defined in `test/vitest.bindings.ts`.

## Good Change Patterns

- When adding a route, modify the owning module under `src/worker/routes/` and keep registration order safe.
- When adding repo metadata, decide whether it belongs in DO storage or SQLite; if SQLite, add schema and DAL changes together.
- When adding a new page, register it in `src/client/server/registry.tsx` and add a client entrypoint only if hydration is actually needed.
- When changing pack or fetch behavior, look for existing worker tests before writing new code; the repo already has strong coverage for those paths.

## Avoid

- Broad refactors across route, DO, and UI layers unless the task truly needs it
- Raw SQL/Drizzle access outside the repo DB DAL
- Accidental route shadowing with `/:owner` and `/:owner/:repo`
- Re-introducing loose objects as a correctness dependency
- Assuming README or docs reflect every current file path without checking the source tree
