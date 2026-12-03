# GITRA-FINAL-PRODUCTION-01 — Consolidated forensic discovery and implementation contract

Status: DISCOVERY PARTIAL / IMPLEMENTATION NOT AUTHORIZED / PRODUCTION NO-GO. This record is authoritative for the new consolidated closeout proposal; P01–P04 accepted evidence remains immutable. It consolidates QA-F03 and P05–P08 rather than reopening accepted phases. No assurance that all possible defects are discovered. All mandatory missing evidence remains open.

## 1. Exact identities and read-only discovery scope

- Canonical repository: https://github.com/vibtoolshq/Gitra; existing branch `qa/baseline-qa-01`; draft PR [#1](https://github.com/vibtoolshq/Gitra/pull/1), unmerged. Main `a14fa71f3b9a603a4e79fd76b08d666ecbebf114` unchanged.
- Approved frozen source and discovery checkout: `02849c8e0d69c610efd0c25148b707d859cb5d43`; tree `85617bced919d8aa22f251e47d59abf42de9579c`. 596 tracked blobs. Prior immutable P04 qualified commit `1e1904bfe7f8edc2235c3143b4575695ee4c4925` / `804e0c8faae0d36b299d607af077e7461d90b4da`; final baseline differs only in five documented evidence Markdown files.
- Prior accepted CI [46614732772](https://github.com/vibtoolshq/Gitra/actions/runs/46614732772), 7/7 PASS, 507 assertions PASS, real fixture BLOCKED/SKIP. Not a new regression run here.
- Authorized discovery trigger `e771e269cf59c88c0d0d30c66ebffa53dd0a621c` / `1f46961fe98ffe8b560a5afe37e72604cf9d56c6`; only `.github/workflows/baseline-qa-01.yml` changed from frozen source. Workflow read-only token, persisted checkout credentials disabled, no production credentials. All jobs explicitly checkout frozen source, not trigger tree. This note is the only additional authorized repository write. No application, test, dependency, schema, UI, main, deployment or external resource mutation.
- AGENTS.md and 22 historical note files retrieved/indexed across connector calls; selected substantive sections and code inspected. Inventory tool read all 596 tracked blobs, 592 text / 4 binary, 112443 text lines, 4508284 bytes. Categories: src 352, test 105, docs 43, notes 22, drizzle 21, scripts 3, remaining config/assets/metadata 50. Static regex review scanned src/test/scripts/workflow/config text and produced 690 locations (603 network, 29 path-resolution, 21 secret-log-review, 21 forwarded-trust, 7 raw HTML, 3 remote migration, 2 type suppression, 2 early return, 1 permissive host, 1 TODO). These are review pointers, NOT defect counts. Not every line or every flagged location independently semantically reviewed; no exhaustive exploit or secret scan claimed.

## 2. Historical finding reconciliation

- Cycle 1 F-01–F-21 (5/5), Cycle 2 S-01–S-08 (3/3), earlier BUG-NEW-01–12: reported resolved in historical ledgers and note 06. Do not reopen without reproduction. Current selected source spot checks: namespace owned-first sort in namespaces.ts:51–60; site admin cross-namespace checks in ui/helpers.ts:252,274,354,404 and authRepositories.ts:132,519; commitFile.ts:196–203 mode retention, 760 queue and 786 branch-cache invalidation; routes/admin.ts:170,239,281,320 ref invalidation; repositoryDelete.ts:72 branch-cache removal; demoSeed.ts:913,1014 visibility and namespace-scoped seed; ui/blob.ts:256 activity; refsApi.ts:33–49 and routes/admin.ts catch handlers mask unexpected 500. overview.ts:173,343,357 and commitFile.ts:804,811 existing README cache keys. These confirm current corrective patterns, not full fresh live proof of all old defects. Preserve prior evidence and all 507 existing assertions.
- QA-F01, QA-F02, P01-R01 CLOSED; CF-01 initial qualification satisfied, final qualification remains. P02-R01 wrapper defect retained with recovered evidence; P03 resolver failure history retained, compatible remediation qualified. PR-F01, PR-F02, CF-04 and P04-R01 CLOSED for qualified P04 tree. CF-03 batching constraints retained; CF-05 historical docs; CF-07 intentional storage/limits constraints. QA-F03 OPEN, CF-02 BLOCKED, CF-06 actual production acceptance OPEN. P05–P08 pending. No risk waiver or claim that 4/8 deliverables is a production readiness percentage.

## 3. Actual discovery CI

Run [47200948328](https://github.com/vibtoolshq/Gitra/actions/runs/47200948328), attempt 1, 2026-12-03 20:54:35–20:55:23 UTC (2026-12-04 02:54:35–02:55:23 Asia/Dhaka). Terminal FAILURE (2/3 jobs succeeded). Node 22.22.0, isolated integrity-verified npm 11.12.1, Ubuntu 24.04; locked install and tracked parity PASS in all three jobs.

- Inventory 144592102039: format, typecheck, Free build, Paid build, four dry-run combinations (Free/Paid x queue/no-queue), all exit 0. Full static inventory exported. No remote provisioning. Dry-run is not runtime queue execution.
- Dependencies 144592101465: full audit exit 1 with valid report, runtime exit 0, npm ls --all exit 0. Registry candidate metadata captured (15 names).
- Runtime 144592102021: explicitly opted-in missing-fixture test exited 0, marker FINAL_FIXTURE_EARLY_RETURN_REPRODUCED. JSON reporter 1 passed (the early-returning real test), 1 skipped (filtered synthetic), 0 failed. This is FALSE PASS of fixture validation, not a new real fixture PASS. No fixture:loaded or fixture:stats. Loopback process reached readiness check, but agent-authored inline Node module failed parsing at [eval1]:15, `if(!cookie)return;`, SyntaxError: Illegal return statement, exit 1. Therefore no actual host check, initial-admin setup, PAT, Git clone/fetch/push or browser results. Browser script was not implemented in this discovery run. Treat runtime as NOT QUALIFIED, not application failure. Cleanup trap and runner orphan cleanup executed; tracked parity PASS. Do not rerun this discovery automatically; fix harness in final approved implementation (wrap main in async function, preflight node --check, explicit result status, no silent returns). Preserve this failure rather than replacing it.
- Artifact [15773301223](https://github.com/vibtoolshq/Gitra/actions/runs/47200948328/artifacts/15773301223), inventory, 71334 bytes, SHA-256 `31823cf712b154bb3d9022fb8c221b447f20d7067747e3331c5647f870c30010`.
- Artifact [15773315973](https://github.com/vibtoolshq/Gitra/actions/runs/47200948328/artifacts/15773315973), dependencies, 34325 bytes, SHA-256 `622de86b755f9f0bdb14e56f9cd295a944eeeaf861debc91efd3da8a8122db6b`.
- Artifact [15771332878](https://github.com/vibtoolshq/Gitra/actions/runs/47200948328/artifacts/15771332878), runtime, 21403 bytes, SHA-256 `f8f6e829f6dc079a0d72825cb950f9c2c49e1f6f8c7932aaa2ce6258da87f938`.
- All three archives independently downloaded and SHA-256/ZIP CRC verified; parsed inventory, check status, npm audit JSON, registry metadata and fixture report. All evidence references expire per artifact retention; preserve authorized durable evidence. No second discovery run.

## 4. Consolidated findings register and RCA

### FINAL-F01 — P0 / REPRODUCED QA defect; CF-02 remains blocked

`test/pack-indexer-fixture.worker.test.ts:118–129`: both disabled opt-in and missing files return from a normal test, so the reporter counts a missing mandatory fixture as passed. Reproduced with PACK_INDEXER_FIXTURE=1 and absent pair in run above. Fix: explicit skipped test when optional, assert fail on absent/unreadable/hash-mismatched pair when opted in or release gate required. Require original `pack-395a180893e59dad8ef9d7fa135ecd8b1b399bb1.pack` and matching .idx (42 MiB pack), independently authorized origin and SHA-256 for both; no fabricated fixture or committed binary. Preserve synthetic assertions, actual loaded/stats markers, byte-for-byte generated index and subrequest count <5000. Negative missing pair fails; ordinary optional run visibly skips; mandatory gate no skip.

### FINAL-F02 — P1 / STATIC development host security

`vite.config.ts:17–20`: server host 0.0.0.0 and allowedHosts true. package.json dev command additionally binds 0.0.0.0. Intended preview support must not disappear. Root: unrestricted development host validation. Reproduce with disposable loopback server and synthetic untrusted Host versus approved host (not executed because runtime harness failed). Default loopback and explicit trusted preview host/binding opt-in; preserve normal local dev. Reject untrusted Host, do not rely on development server for production. No actual remote exposure claim.

### FINAL-F03 — P0 / STATIC deploy recovery risk and qualification gap

`scripts/cf-auto-deploy.mjs:401–512` provisions remote resources then applies remote D1 migrations before build and deploy; package.json deploy scripts similarly migrate before build. Deployment workflow is manual, no explicit protected environment or concurrency. Root: multi-step resource/schema/bundle update is not a single transaction; migration can persist even if later build/deploy fails. Reproduce failure sequencing with mocked operations only; preflight build before remote mutation wherever feasible, verify identity/credential plan, separate staging/production and protected approvals, bounded idempotence, migration compatibility, backup/restore and Worker rollback runbook. Validate local dry-run (already 4/4 PASS), then authorized staging failure injection and actual recovery. No claim rollback implemented or remote failure observed. Never automatically drop/revert production data.

### FINAL-F04 — P1 / STATIC test-only fixture confinement

`vitest.config.ts` FIXTURE_READER resolves a caller-derived pathname using path.resolve(import.meta.dirname, filePath), reads existing file without explicit allowed fixture directory or file allowlist. Root: test service boundary does not constrain canonical path. Reproduce with dummy temp files only; restrict to verified fixture pair in dedicated directory, reject escape, non-file, symlink escape and excessive read; no reading unrelated filesystem data. This is test harness security, not public application endpoint.

### FINAL-F05 — P0 / QUALIFICATION GAP storage network and credential policy

`src/shared/storage/accounts.ts:120–208`, `src/worker/storage/client.ts:224–323`, adminStorage.ts:377,560,762: existing initial validation, protected network literal checks and manual redirects; DNS/egress behavior and TLS policy for configured S3/R2 require authorized real staging and threat model. HTTP support is intentional existing functionality; require HTTPS for credential-bearing production destinations or explicitly approved trusted compatibility boundary, do not silently break public or local paths. Only safe mocked DNS/endpoint cases or owner-controlled external storage in staging. No global SSRF exploit or complete mitigation claim.

### FINAL-F06 — P1 / STATIC diagnostic redaction risk

`src/worker/common/logger.ts:30–49` copies arbitrary extra entries directly into JSON log; `src/worker/index.ts:414–424` logs raw unexpected message. Existing log review includes 21 pattern hits, no real sensitive values inspected or leaked. Root: no central reserved-field protection or redaction contract for untrusted diagnostics; JSON serialization may throw on unsupported values. Reproduce with synthetic markers and captured logs; bounded safe serialization, redact actual credential-bearing fields/known formats and protect context, preserve useful diagnostics and existing public error behavior. Avoid global arbitrary string suppression; only evidence-backed changes. No real credential disclosure asserted.

### FINAL-F07 — P1 / SOURCE-CONFIRMED literal endpoint validation defect

`src/shared/storage/accounts.ts:66–113,165–204` normalizes bracketed IPv6, then mapped-address branch invokes dotted-decimal parser. WHATWG URL canonicalizes mapped IPv4 addresses to hexadecimal IPv6 components, so dotted parser returns null and deny check is skipped. Independently ran pure Node URL canonicalization (container, no network, not a project build or deployed request). Source branch logically permits the canonical mapped representation; actual application regression test still required. Use canonical IPv6 parsing/mapped classification, test loopback/private/link-local/metadata and valid public endpoints; preserve all existing validation contracts and P04 redirect regression. No live SSRF request.

### FINAL-F08 — P1 / SOURCE-CONFIRMED unexpected error classification/exposure gap

`src/client/server/error.ts:43–63`: generic /not found/i message match chooses 404; non-debug public helper exposes any status <500. `src/worker/index.ts:414–451` uses that status; HTML branch also exposes non-5xx messages. Existing `test/error-handling.test.ts` explicitly expects recognized Ref not found to remain 404. Root: classification by arbitrary untyped error text can misclassify internal failures as safe 4xx. Reproduce via synthetic marker containing not found using existing P04 failing D1 seam and helper tests. Preserve typed expected 4xx, known Git misses, explicit safe exposure, debug and Git framing; distinguish trusted known miss contract from arbitrary internal error and sanitize both HTML and JSON. No real secret exposure or live exploit claim; new Worker reproduction pending.

### FINAL-F09 — P1 / STATIC bounded upstream response risk

`src/worker/storage/client.ts:186–205,398–402` reads full external error and list XML via res.text() before parsing/truncating display message. Root: output truncation is not an input body memory cap. Reproduce oversized synthetic Response stream with no external connection; impose justified bounded XML/error reading, abort/cancel safely, preserve valid pagination and the 25 MiB upload contract, signing/timeouts/redirect/typed failure mapping. Do not cap normal file-download streaming as if it were XML. No observed production OOM.

### FINAL-F10 — P0 / QUALIFICATION GAP distributed auth and trusted-origin boundaries

`src/worker/auth/rateLimit.ts:36–54,187–255` combines isolate-local and KV snapshots with max count and KV read/modify/write; not proof of globally atomic enforcement. `src/worker/auth/origin.ts:35–123` accepts forwarded host/proto for preview compatibility; require platform trusted-boundary evidence, preserve legitimate proxy behavior. Test concurrent failures, restart/expiry and untrusted forwarding with dummy identities. Only narrowly reproduced fixes in named paths; if globally consistent enforcement requires new D1/DO schema or bindings, do not improvise, record exact architecture blocker before any mutation. Not a demonstrated authentication bypass.

### FINAL-R01 — P0 / REPRODUCED discovery harness defect

Inline ESM top-level return syntax error described in section 3. Correct in final acceptance harness and use node --check before starting process, test process cleanup and results; distinguish incomplete execution from pass. No new workflow run in discovery. Browser coverage explicitly not executed.

## 5. Dependency root causes and bounded version investigation allowlist

Fresh audit date 2026-12-03, full 12 package rows (8 high, 4 moderate, zero critical), production graph 0; 38 unique advisory URLs (previous 37), no runtime advisory rows. All affected rows from lock dev graph; root manifest/lock unchanged (0856e6572314f66bbcbe8db68a4228ae2366c565 / 212c487177955a835850dfc423fc3b1588b7766f). Preserve Hono 4.13.16, root Zod 4.6.6, Vite 8.1.6, Vitest 4.1.12 and unrelated direct roots unless separately evidenced. A package row can aggregate several advisories and transitive dependencies; not 12 separate app bugs. Actual audit JSON is the authority.

Cloudflare group: @cloudflare/vite-plugin 1.36.4, @cloudflare/vitest-pool-workers 0.16.4, wrangler 4.90.1, miniflare 4.20260508.0, sharp 0.34.5, undici 7.24.8, ws 8.18.0, nested Zod 3.25.76, esbuild root 0.27.3. Drizzle group: drizzle-kit 0.31.10 -> @esbuild-kit/esm-loader 2.6.5 -> @esbuild-kit/core-utils 3.3.2 -> esbuild 0.18.20. Shared esbuild row counted once. Root production Zod is not affected. npm audit fix proposals include incompatible pool 0.12.21 and drizzle 0.18.1 downgrades; forbidden.

Exact registry-observed direct investigation candidates (not accepted upgrades):

- @cloudflare/vite-plugin 1.72.0: pins ws 8.22.0 (audit range through 8.22.2), wrangler 4.170.0, miniflare 5.20261129.0-beta; peer vite ^6.1.0 || ^7.0.0 || ^8.0.0; wrangler ^4.170.0. Still direct vulnerable ws pin.
- @cloudflare/vitest-pool-workers 0.23.0: pins zod 4.4.3 (audit range <4.6.6), esbuild 0.28.1, wrangler 4.124.0, miniflare 5.20260815.0-alpha; peer vitest, runner and snapshot ^4.1.0. Latest pool still affected Zod pin, not complete remediation.
- wrangler 4.171.0: Node >=22.12.0, exact undici 7.30.2, esbuild 0.28.2, miniflare 5.20261201.0-beta, workerd 1.20261201.1; candidate for compatibility investigation only, nested graph not verified. Dist metadata in registry-candidates.json.
- drizzle-kit 0.31.11: still depends on @esbuild-kit/esm-loader ^2.5.5, latest loader 2.6.5 and core-utils 3.3.2 still lead to esbuild ~0.18.20. Latest stable root does not close this chain.
- Observed transitive metadata, NOT direct root additions: miniflare latest tag 4.20260730.0 still pins ws 8.21.0, sharp 0.35.2, undici 7.28.0; sharp 0.35.6, undici 8.14.0, ws 8.23.1, zod 4.6.7, esbuild 0.28.2. These do not authorize replacement of pinned parent edges or major migration. Vitest latest 5.1.2 incompatible with observed pool ^4.1.0; Vite latest 8.4.1 and tsx 4.23.15 not required for known fix and not approved for automatic update.

Definitive safe dependency mutation allowlist: EMPTY until a compatible non-vulnerable resolved graph is demonstrated. The four exact direct candidates above are bounded investigation targets, not a safe install authorization. No lock resolution candidate generated in discovery. During consolidated implementation, allow read-only registry/version/peer investigation and isolated exact candidate resolution without publishing; record exact necessary direct/nested versions and every parent edge before any tracked dependency change. No guessed pins, temporary root additions, blanket overrides, force, legacy-peer-deps, downgrade, prerelease migration without explicit acceptance, or full unrelated lock regeneration. Only user-approved exact compatible versions with verified lock closure, tarball integrity, npm ci/npm ls, fresh full/runtime audits and regression may publish. If no safe graph within scope, preserve accepted manifest/lock, report QA-F03 BLOCKED; do not claim security closure, no automatic risk acceptance. Prefer upstream compatible fixes or separately reviewed migration; explicit residual decision required for any final GO with nonzero findings.

## 6. Proposed exact repository write allowlist

Maximum 38 paths (including 3 additions relative to frozen source). This is the bounded consolidated implementation proposal for known findings, NOT permission to implement yet. Paths for conditional findings are writable only with reproducible evidence and required minimal test/documentation compatibility. All other existing blobs protected, including historical notes except explicit format-only paths, all UI design, schema/migration files, Wrangler templates and public assets. No fixture binary committed. No blanket src/** permission. Exact dependency graph or architectural changes outside this scope must be explicitly reviewed; no speculative edits.

### Dependency graph (conditional only)

- `package.json`
- `package-lock.json`

### Development/test config and fixture contract

- `vite.config.ts`
- `vitest.config.ts`
- `test/pack-indexer-fixture.worker.test.ts`
- `test/scripts/validate-fixture-indexer.ts`

### Storage validation and bounded response handling

- `src/shared/storage/accounts.ts`
- `src/worker/storage/client.ts`
- `src/worker/routes/adminStorage.ts`
- `test/storage-accounts.test.ts`
- `test/admin-storage.worker.test.ts`

### Unexpected error policy and diagnostic logging

- `src/client/server/error.ts`
- `src/worker/index.ts`
- `src/worker/common/logger.ts`
- `test/error-handling.test.ts`
- `test/error-boundary.worker.test.ts`
- `test/logger.test.ts` (new relative to initial source anchor)

### Conditional auth origin and distributed-limit remediation (no new schema/binding)

- `src/worker/auth/origin.ts`
- `src/worker/auth/rateLimit.ts`
- `test/admin-auth.test.ts`
- `test/admin-csrf.worker.test.ts`
- `test/auth-production-setup.worker.test.ts`

### Deploy safety and validation

- `scripts/cf-auto-deploy.mjs`
- `scripts/cf-auto-deploy-lib.mjs`
- `test/cf-auto-deploy.node-test.ts`
- `.github/workflows/deploy-cloudflare.yml`
- `docs/CLOUDFLARE_DEPLOY.md`
- `README.md`
- `.dev.vars.example`

### Final CI and acceptance harness

- `.github/workflows/baseline-qa-01.yml`
- `test/scripts/final-production-acceptance.mjs` (new relative to initial source anchor)

### Evidence documentation

- `notes/18-FINAL-PRODUCTION-01.md` (new relative to initial source anchor)
- `notes/10-PRODUCTION-PHASE-ROADMAP.md`
- `notes/11-PRODUCTION-PHASE-EXECUTION-LOG.md`
- `notes/12-PRODUCTION-ERROR-HANDLING-INVENTORY.md`
- `notes/13-PRODUCTION-ACTUAL-STATUS.md`

### Formatting-only historical documents

- `notes/16-P03-DEPENDENCY-REMEDIATION.md`
- `notes/17-P04-ERROR-SECURITY-QUALIFICATION.md`

## 7. One consolidated implementation / acceptance sequence

S01: Finish missing baseline reproductions inside the same approved final workflow preparation using source-owned pure/mocked tests and local ephemeral services; preflight executable harness syntax; collect all negative controls and roots. Reconcile static pointers relevant to affected subsystems. Unknown findings not counted as closed. No separate discovery retry or micro-phase. For all in-scope findings, implement together after confirming causal evidence. New required out-of-scope changes halt publication and require a single documented amendment, not arbitrary expansion.

S02: Attempt coordinated QA-F03 graph qualification under the exact version investigation rules above. Record lock closure and all advisories; no publish of an incompatible or non-improving dependency graph. No changes to application behavior for tooling-only advisories unless evidence demands them.

S03: Apply one consolidated minimal patch for reproduced defects and explicitly approved safety contract fixes. Add targeted negative and positive tests; preserve 507 historical assertions. Follow AGENTS.md tagged DO outcomes, canonical helpers/types, limiter and cross-runtime ownership, source/behavior compatibility. No restyle or new features. Use formatting only on listed documents with semantic parity. Preserve previous historical evidence.

S04: One fresh final isolated qualification run with read-only hosted runner and independent lanes on same exact derived Git tree. Prepare includes focused red/green and syntax checks; all mandatory tests must actually execute. Matrix requires locked install, peer integrity, full and runtime audit (zero runtime findings, zero unresolved high/critical or unaccepted advisory risk), repo-wide format/typecheck, Free and Paid builds, four dry-runs, all 507 baseline assertions plus exact new counts, real fixture loaded/stats/index byte equality/subrequest budget, actual local Git v2 and legacy clone/fetch/push plus lease/concurrency, refs/tags, CRUD/web commit, auth/PAT/RBAC/CSRF/production-demo negative, queue-enabled and queue-disabled actual execution, browser at 1440x900 and 390x844 with actual interaction/console/error/accessibility checks, storage bounded response and redirect/SSRF mock checks, cleanup. Distinguish each test and failure from infrastructure issue. Pin browser/tool provenance and no credentials in logs or artifacts. Any missing required gate => NO-GO. Do not falsely call CI orchestration success all gates pass. Export exact changed blobs, patch, Git tree, SHA256 manifests and per-job test counts; independent verify before non-force ref publication.

S05: P07 staging qualification requires explicit approved Cloudflare account, disposable Worker/resource IDs/prefix, domain or workers.dev, plan, queue choice, permitted costs, external test S3/R2 endpoint/bucket, narrowly scoped credentials via secret store, backup destination and rollback/cleanup boundaries. These inputs were not supplied. No external staging mutation authorized now. Test version rollback plus data restore (D1/DO/R2/KV as applicable), idempotent deployment, interrupted migration/build/deploy, production setup, distributed origin/limiting, credential key rotation/recovery, quotas and true external storage. Preserve live data. No production deployment.

S06: P08 requires independent artifact digest, same-tree and full protected-path parity, final exact candidate verification, real fixture and staging proof, resolved QA-F03 or explicit risk disposition, no mandatory failure/skip, documented operations and recovery evidence, review of existing draft PR #1. Publish only exact accepted tree under non-force expected-SHA update; documentation-only descendant identified separately and verified formatted before publication to avoid note 16 repeat. Synchronize root memory where connector supports; otherwise verified append-only handoff with limitation. Production GO/NO-GO separate from permission to merge/release/deploy. No main merge or production deployment under this scope.

## 8. Current disposition

Discovery runtime incomplete because of agent script syntax failure, browser untested, fixture pair not available and no live staging authorization. Fresh dependency registry metadata does not prove a fully patched compatible graph. All 596 files inventoried but not exhaustive semantic inspection. There is one freshly reproduced application-adjacent test defect (F01), two source-confirmed application policy defects (F07/F08; integration repro pending), five other static risks (F02/F03/F04/F06/F09), two qualification gaps (F05/F10) and one reproduced agent harness defect (R01), plus QA-F03 dependency group and CF-02/CF-06 acceptance gaps (overlap, not additive). Counts do not mean there are no other defects. Exact bounded scope for known findings is ready for a single consolidated approval, not an exhaustive all-defects guarantee. Do not start application/dependency implementation under discovery authorization. No new branch/PR, rerun, main merge, release, PC/RDP build or deployment. Production NO-GO.
