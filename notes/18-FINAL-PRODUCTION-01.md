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

Maximum 38 paths (including 3 additions relative to frozen source). This is the bounded consolidated implementation proposal for known findings, NOT permission to implement yet. Paths for conditional findings are writable only with reproducible evidence and required minimal test/documentation compatibility. All other existing blobs protected, including historical notes except explicit format-only paths, all UI design, schema/migration files, Wrangler templates and public assets. No fixture binary committed. No blanket src/\*\* permission. Exact dependency graph or architectural changes outside this scope must be explicitly reviewed; no speculative edits.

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

## 9. Approved consolidated implementation execution — 2026-12-03 UTC

The user subsequently approved the exact 38-path scope and one consolidated implementation from 8be2bd85cfaf9d17d9719cd902b85a905d29fba0 / e9dd070838e0087b88298e41ff9e90fa94b390de. Sections 1–8 remain historical discovery evidence; this section supersedes that disposition. The implementation is not a new phase.

Actual trigger history (all push events on the existing branch):

| Run         | Commit                                   | Disposition                                |
| ----------- | ---------------------------------------- | ------------------------------------------ |
| 47207061740 | 0baa26c2a78eb1c7444b499ad315af3d05ac3b8e | Definition failure; zero jobs              |
| 47207352213 | df97ada89dce116733465d0f08e881adf20978ff | Definition failure; zero jobs              |
| 47207638631 | 22b23a2a92fc6ca20c139a166a946fd09237feda | Terminal failure; 14 actual jobs executed  |

Agent defects: initial generated shell block exceeded GitHub's 21,000-character run limit; split the same payload into five bounded steps. The initial generator also expanded a JavaScript replacement dollar-apostrophe sequence, duplicating a YAML suffix and corrupting a TAP-count grep. Corrected both in the existing workflow; no application or candidate payload mutation across trigger repairs. The first two triggers ran zero jobs, not full CI runs. Run 47207638631 was the only actual full candidate qualification, attempt 1, 2026-12-03 21:32:04–21:34:13 UTC. No rerun after its terminal result.

### Exact isolated candidate and independent evidence

- Qualification trigger HEAD: 22b23a2a92fc6ca20c139a166a946fd09237feda; tree b0b6125ab17ad7969ebe28b4069c81877f4d3f9e.
- Derived candidate tree: 9317fc431c84a4133ada369fdfd1afa6ba398451; 599 tracked blobs; 26 changed paths relative to approved source (24 modifications and 2 new files), all within the 38-path allowlist. Payload has 36 exact replacements and 25 paths before workflow formatting.
- Prepare and all 12 qualification lanes verified the same candidate tree. Independent reconstruction of Git tree from artifact index reproduced 9317fc431c84a4133ada369fdfd1afa6ba398451. All 573 unchanged baseline blob/mode/path records matched independently calculated SHA-256 9a82fc8b0867e90ed99b88cd976a84f5eb6e073e31f366790849ff950e917099.
- Candidate archive 15776116438, 163140 bytes, SHA-256 22a7f60407c2a010979e7d73b266ee879d470cc9d55925a2fe66320071ab7cb8; ZIP CRC valid. 30 of 32 checksum entries present directly and verified. GitHub upload-artifact excluded hidden .github files; independently reconstructed both from exact trigger source plus patch hunks and matched both remaining SHA-256 manifest entries. All 24 available exported blobs matched candidate index Git blob IDs; two hidden file postimages validated by independent SHA-256 and patch/index identities. All 32 manifest entries verified across direct and reconstructed evidence.
- package-lock.json unchanged (212c487177955a835850dfc423fc3b1588b7766f). package.json candidate changes only the dev binding and direct deployment command ordering; dependency declarations, package metadata and lock preserved. These scripts-only changes address explicitly recorded F02/F03 root causes. No safe dependency mutation accepted.
- Candidate remains isolated, NOT published to branch. Current branch includes only qualification workflow and evidence notes relative to approved source. Existing PR #1 remains draft. Main unchanged at a14fa71f3b9a603a4e79fd76b08d666ecbebf114. No main merge, deployment, release, external staging mutations, new branch/PR, personal PC/RDP builds or new phase.

### Regression and mandatory gate evidence

| Lane / gate                           | Result                         |
| ------------------------------------- | ------------------------------ |
| Prepare and 5 focused red controls    | PASS; 5/5 baseline failures    |
| Static format, typecheck, Free/Paid   | PASS                           |
| Four credential-free deploy dry runs  | 4/4 PASS                       |
| Unit tests                            | 99 PASS                        |
| Node tests                            | 44 PASS                        |
| Auth suite                            | 3 PASS                         |
| Worker A                              | 153 PASS                       |
| Worker B                              | 92 PASS                        |
| Worker C general                      | 124 PASS                       |
| Synthetic fixture and path rejection  | 2 PASS; optional fixture skip |
| Required original fixture             | FAIL closed; CF-02 BLOCKED     |
| Development Host check                | PASS; loopback 200, denied 403 |
| Full dependency gate                  | FAIL; 12 rows                  |
| Four production-built runtime lanes   | 4/4 failed at second Git push  |
| Final production gate                 | FAIL; NO-GO                    |

Total 517 normal regression tests PASS (historical 507 preserved plus 10 new); zero failures in those normal suites. One real fixture failed in the separately required invocation; two other tests filtered in that invocation. Optional invocation correctly skipped the real fixture. No fixture:loaded/stats or original byte comparison evidence. Six of 14 jobs succeeded; eight failed, including the final gate. All qualification lanes completed tracked-mutation parity checks. Four runtime cleanup trap markers observed; this is execution evidence, not independent external recovery proof.

Reproduced 5 targeted red controls and green assertions: mapped IPv6, arbitrary internal not-found classification, strict forwarded-origin policy, reserved log fields and credential redaction, cyclic/BigInt safe logging. F01 missing fixture now explicitly fails; F04 non-fixture path negative passes. F02 actual development host negative passes. F03 mock build/migration failure-order and four dry-runs pass; actual external recovery not run. F05 mocked credential-bearing HTTP denial, F08 Worker JSON/HTML masking and F09 oversized response cancellation passed in Worker A. No real external DNS/egress test, no distributed global rate-limit claim. F10 production forwarded origin denied in real local runtime; distributed limiter architecture still open. Candidate F06 redaction is bounded by implemented policy, not a proof of universal secret absence. F03 adds production environment name and concurrency, but independent GitHub environment reviewer protection has not been established.

### QA-F03 dependency investigation — blocked

Locked full audit 12 rows (8 high, 4 moderate), runtime audit zero, npm ls exit 0. Exact approved direct investigation graph resolved in a scratch lock-only workspace with no scripts and no tracked mutations: Cloudflare Vite plugin 1.72.0, Vitest pool 0.23.0, Wrangler 4.171.0, Drizzle Kit 0.31.11. Resolver exit 0, candidate npm ls --package-lock-only exit 0. Investigated full audit still 12 rows (8 high, 4 moderate), 24 unique advisory URLs, with alpha/beta Miniflare edges, nested ws 8.21.0/8.22.0, Zod 4.4.3, sharp 0.35.2, undici 7.29.0, legacy esbuild 0.18.20 and root esbuild 0.27.3. No exact safe graph. No upgrade, downgrade, blanket override, prerelease migration or security disposition accepted. Preserve locked versions. Dependency artifact 15776121358, SHA-256 35442f3e7b574707a7f3013ce772e34af9987d65f1945586f226bd86b478deba, contains both audits, exact metadata, investigated manifest/lock and npm ls.

### Actual production-built runtime and remaining blocker

All four Free/Paid x queues/inline lanes built and launched dist/final_local/wrangler.json via local Wrangler. Each executed 19 successful controls, including actual production auth render, demo denial, forged forwarded-origin rejection, initial admin, locked setup, authenticated admin, private repository creation with README, unauthenticated token denial, push/pull PAT creation, anonymous private read denial, v2 clone, pull-only push denial, v2-configured push, legacy v0 clone, and local commit preparation. The command configured with protocol.version=0 for the second push exited 1 in every lane (4/4). The harness aborted after that assertion. Git push uses receive-pack, so the evidence does not establish a protocol-specific server defect; the actual second-push cause is unqualified. The harness omitted sanitized Git stderr and Worker diagnostic capture to avoid leaking credentials, preventing conclusive RCA. This is a new runtime acceptance blocker, not a verified application root cause. Git engine files remain protected; no speculative engine edit. Fetch, concurrency/lease, branch/tag CRUD, web commit, PAT revocation, browser desktop/mobile and real queue work were not reached. Actual local queue binding configurations launched but queue task execution was not proven. Browser tooling exists in the harness but was not executed; no accessibility claim. Independent external staging, DNS/TLS trust, distributed rate limits and rollback/restore remain blocked by missing authorized resources and fixture provenance. No additional full CI loop.

### Evidence manifest and disposition

Run: https://github.com/vibtoolshq/Gitra/actions/runs/47207638631

| Artifact             | ID          | SHA-256                                                          |
| -------------------- | ----------- | ---------------------------------------------------------------- |
| final-reviewed-patch | 15776116438 | 22a7f60407c2a010979e7d73b266ee879d470cc9d55925a2fe66320071ab7cb8 |
| dependency           | 15776121358 | 35442f3e7b574707a7f3013ce772e34af9987d65f1945586f226bd86b478deba |
| unit-node            | 15774963893 | 48297207c0ba0afa043384b80544da8efc574dcc67b2c20462b78ba1bde4ca25 |
| auth                 | 15775801736 | 01e1d4f0da3bdec8bfb67cbb6994ad9e4d6e88c3c11ef7c95edfa14cf87453d2 |
| worker-a             | 15775238709 | c56bab09a581d83b95ab322ae1759d812a1ccd82afd8b57e594ac60cae5c8d7e |
| worker-b             | 15775841775 | 44a664f67847261148ad3500d0104404451c0e9d8c790fd3c757e10dc2de419e |
| worker-c             | 15776456212 | f1323eb9256cdeb2067c071fa2ac552ea03ef782732b230965e9149414b9ffb1 |
| host                 | 15776935869 | cd23cc899f2a7a38208533885d24793d5aa841df799c6591c764d2a07a96e733 |
| runtime-free-queues  | 15775651869 | 35d8cb54b2343099fe8f27350fbf94f0e0a98ec07cef2a9870914789b7b785c2 |
| runtime-free-inline  | 15774697246 | 2dac8220d3df2b56d93d0ce3dbfe50ff8867405383b7b9c210fd07e5804f7e28 |
| runtime-paid-queues  | 15774642287 | 35d8cb54b2343099fe8f27350fbf94f0e0a98ec07cef2a9870914789b7b785c2 |
| runtime-paid-inline  | 15776535942 | 100832d8701113d964b42881817dcdb06f3ff90bfc6a1d6e6a84e0ee36410a50 |

All 12 ZIP digests and CRC independently verified. No production acceptance or candidate publication. Preserve the exact artifact and review evidence; the next continuation must start with this already-tested candidate, not a fresh discovery or blind full rerun. Only genuinely new out-of-scope engine/architecture changes require bounded approval after evidence. Original fixture and external staging inputs remain mandatory. Production NO-GO.

## 10. Two-step continuation navigation — 2026-12-03 UTC

The user requested a documentation-first consolidation into exactly two final execution steps within this same FINAL-PRODUCTION-01. See [baseline and index](19-FINAL-TWO-STEP-BASELINE.md), [forensic findings](20-FINAL-TWO-STEP-FORENSIC-REPORT.md), [roadmap and exact proposed scope](21-FINAL-TWO-STEP-ROADMAP-AND-SCOPE.md), [execution ledger](22-FINAL-TWO-STEP-EXECUTION-LOG.md), [error handling](23-FINAL-TWO-STEP-ERROR-HANDLING.md), [actual status](24-FINAL-TWO-STEP-ACTUAL-STATUS.md) and [exact patch proof](25-FINAL-TWO-STEP-EXACT-PATCH-REFERENCE.md). Section 9 remains authoritative historical terminal evidence. No source or workflow change in this documentation commit; new conditional engine paths require explicit approval; no staging authorization or production GO. Current planning parent HEAD/tree recorded in note 19; verify its notes-only descendant before Step 01.

## Step 01 terminal update — 2026-12-03

STEP 01 PARTIAL / BLOCKED — 2026-12-03 UTC. No application candidate published; STEP 02 NOT STARTED; production NO-GO. This is a continuation of the existing approved two-step sequence, not another phase.

CI 47213461834 and 47214295009 terminal FAILURE. Exact candidate aa1fb16b5a72a3448cbf729e8e8f1f314f28a5ea exported, 606 tracked blobs, 24 changed paths vs trigger, 582 protected records verified. 132 focused tests PASS (38 unit, 83 Worker, 11 Node); historical 517 tests preserved, not rerun in this step. Actual Free queue/inline repo deletion and v2 follow-on Git/PAT/web commit controls observed; desktop/mobile login/layout and zero uncaught exceptions observed but browser wrapper failure remains. Legacy discovery missing refs creates parentless clone; ref-conflict is expected second-push rejection. Exact fix requires protected shared upload-stream handler and F-17 test (plus shared ACK helper if necessary), not a speculative receive lease edit. Full audit 12 / runtime 0, original fixture fail closed, external staging and global auth/storage/recovery open. See note 22 terminal detail, note 20 RCA, note 21 exact conditional scope amendment, note 25 artifact/source proof. No new phase.

## STEP 01 consolidated continuation — 2026-12-03 UTC

**Feasible implementation and selected local runtime controls PASS; mandatory STEP 01 gate remains BLOCKED on QA-F03 and original fixture. STEP 02 NOT STARTED. Production NO-GO.**

User authorized the recorded 61 paths plus three conditional paths (maximum 64). Approved anchor db56ee1b35f04adb53b64ce2b224a77bda96372f / bc30d3744d2ba5c6ee3e20fa76a817c2493134ae, 604 blobs; prior candidate aa1fb16b5a72a3448cbf729e8e8f1f314f28a5ea recovered and verified. No new phase/branch/PR. Main remains a14fa71f3b9a603a4e79fd76b08d666ecbebf114; no unqualified application publication, merge, release, remote staging or personal PC/RDP build.

FINAL-R02 causal protocol fix implemented in isolated candidate and actual local Free queue/inline controls pass. CI [47218403893](https://github.com/vibtoolshq/Gitra/actions/runs/47218403893): typecheck PASS, 155 focused PASS (38 unit, 106 Worker, 11 Node; zero failed/skipped in those suites), browser form/login/layout at 1440x900 and 390x844, zero uncaught runtime exceptions and browser profile/process cleanup PASS, legacy v0/v1 discovery/clone/push, v0 fetch and correct ancestry and v2 preservation PASS. Overall FAILURE due to overly narrow race classifier and full audit/fixture gates. CI [47219215500](https://github.com/vibtoolshq/Gitra/actions/runs/47219215500) terminal SUCCESS on harness-only delta: two actual production-built Free queue/inline lanes, 80/80 recorded controls each, no failed rows; losing ref-conflict, exact winner ref, fsck --strict, recovery push, v1 fetch advancement, branch/tag operations, web commit exact content, PAT revocation/denial, real queue/inline repository deletion all observed. Source and counted test blobs match previous 155-PASS candidate exactly. Browser intentionally not rerun in final runtime-only job; earlier successful browser bytes preserved. Historical 517 regression assertions preserved (F-17 corrected to actual wire semantics, added one discovery test; no full fresh regression count asserted).

Latest immutable candidate 17caa96e44eeae81589a74328edfa295c6b40ab9, 606 tracked blobs, artifact [15780500992](https://github.com/vibtoolshq/Gitra/actions/runs/47219215500/artifacts/15780500992), ZIP SHA256 dc227a747d62ca297ce84bd950ebb94aae32713bcb531140e4e74426e97cf132, 187337 bytes. Latest candidate base trigger cb8664242c902f9fdc8690191e9bb6f008ff7187 / 7d83390012a3272658c974b510c1b5ac6c330009. 29 paths changed vs trigger (27 M, 2 A); 577/577 protected mode/blob/path records independently verified; no out-of-scope changes. Full audit remains 12 (8 high/4 moderate), runtime-only 0, npm ls PASS. Original required fixture missing/unverified, gate FAIL closed; exact Drive filename filter returned zero files. No safe new dependency graph or explicit independent risk acceptance. Step 02 remains unauthorized; no extra phase or repeated approval for in-scope code.

## STEP 01 remaining mandatory gates — 2026-12-03 UTC

**QA-F03 OPEN; CF-02 BLOCKED; STEP 01 not accepted; STEP 02 not started; production NO-GO.**

New upstream-supported dependency investigation, not a retry of the old graph: Cloudflare officially renamed @cloudflare/vitest-pool-workers to @cloudflare/vitest-plugin on 2026-08-19. See https://developers.cloudflare.com/changelog/post/2026-08-19-vitest-plugin/ and https://developers.cloudflare.com/workers/testing/vitest-integration/migration-guides/migrate-to-vitest-plugin/ (updated 2026-11-18). Exact stable successor 1.10.3 supports Vitest ^4.1.0 || ^5.0.0 and uses zod 4.6.6, esbuild 0.28.2 and miniflare 5.20261201.0-beta. One scratch-only hosted lock resolution with exact @cloudflare/vitest-plugin 1.10.3, @cloudflare/vite-plugin 1.72.0, wrangler 4.171.0 and drizzle-kit 0.31.11 completed strict peer resolution exit 0, npm ls --package-lock-only exit 0, full audit exit 1 (8 findings: 4 high, 4 moderate), runtime audit exit 0 (0 findings). Previous exact candidate remains 12 findings (8 high, 4 moderate) as measured by CI 47218403893; the improvement belongs to the rejected scratch graph only. No installed-tool compatibility, build or test claim for the new graph. No promotion, override, downgrade, security waiver, or dependency/source change.

CI [47224665302](https://github.com/vibtoolshq/Gitra/actions/runs/47224665302), job 144675694795, terminal FAILURE at mandatory full audit, recovery, candidate parity and export PASS. Trigger 5d758cad44d2a78fcd5d8595541509244299e36b / f3c8adca2c2bf05c2177cdee1d49000353cb462d. Artifact [15784100465](https://github.com/vibtoolshq/Gitra/actions/runs/47224665302/artifacts/15784100465), 89166 bytes, ZIP SHA256 fddbbf1f4622035df8143639588c3276b573082c9ad524366994bf4424f215f0, independent CRC and 17/17 SHA256 manifest PASS. Exact previous candidate 17caa96e44eeae81589a74328edfa295c6b40ab9 recovered from 15780500992; independently reconstructed tree and 35/35 checksums matched. All 606/606 index entries byte-identical before and after probe, original application artifact unchanged. Historical 155 focused PASS / 160 runtime records preserved; no new application builds, runtime tests or fixture invocation.

CF-02: read-only check of all 27 canonical Actions artifact metadata rows (at inspection time) and source JILLU-Games/Gitra (zero Actions artifacts), no fixture/pack/backup-named or >30 MB artifact found. Original source main recursive tree has fixture test/script but no .pack/.idx. Previous Drive exact-name and backup checks remain negative; no newly recovered original pair, independent hashes or provenance. No synthetic substitution. Source GitHub repository unchanged. Artifact metadata screening does not establish absence in every historical external backup. No blind mandatory fixture test rerun with known missing input.

Existing 64-path approval preserved. No new branch/PR/main merge/release/deploy. No independent security risk disposition supplied (PR review list empty). Next continuation only for genuinely new secure graph evidence or separately authorized independent risk disposition and actual original fixture pair. Preserve exact candidate and do not repeat successful application qualification.

## Owner-approved execution-management correction — 2026-12-03

The owner explicitly authorized the permanent consolidated-delivery and anti-loop rules in AGENTS.md and the existing STEP 01 final mandatory gate continuation. The previous 64-path implementation scope is preserved; test/tsconfig.json is now conditionally authorized only for a demonstrably secure compatible official Vitest successor migration (65 implementation paths maximum). AGENTS.md is separately and explicitly authorized for this policy-only edit; this is not a blanket 66-path application scope. All other protected paths remain protected.

Verified pre-edit anchor c10ae6b841fd534697f732e3d6aa2fb625eb83fc / 9e1cb8958349951588f63e7b6ffa82c4301fdadc, 604 tracked blobs, main a14fa71f3b9a603a4e79fd76b08d666ecbebf114 and existing draft PR #1. Immutable candidate 17caa96e44eeae81589a74328edfa295c6b40ab9, artifact 15780500992 (not expired at inspection), 187337 bytes, SHA256 dc227a747d62ca297ce84bd950ebb94aae32713bcb531140e4e74426e97cf132. Independently rechecked the archived ZIP CRC and 35/35 manifest entries; reconstructed exact tree from all 606 index entries. Candidate bytes unchanged. No source/dependency/test or workflow modification and no new build/runtime/fixture invocation. Prior 155 focused PASS / 160 successful runtime records preserved as historical evidence. This policy/evidence-only descendant is not a new application candidate; when resuming, recover exact candidate at original trigger cb8664242c902f9fdc8690191e9bb6f008ff7187, then separately layer approved newer policy/notes.

QA-F03 remains OPEN: prior actual full audit 12 (8 high/4 moderate), runtime 0; rejected scratch graph 8 (4 high/4 moderate) in CI 47224665302. New read-only lead: tsx 4.23.15 is published (https://www.npmjs.com/package/tsx?activeTab=versions); upstream issue https://github.com/privatenumber/tsx/issues/808 documents patched esbuild 0.28.1 resolution on 4.23.9 and ~0.28.0 range. This is a supported candidate lead, not installed or qualified in Gitra. Public npm registry latest endpoint reads unavailable via web; direct current registry integrity not verified in this turn. Drizzle Kit stable 0.31.11 still has legacy loader according to https://www.npmjs.com/package/drizzle-kit?activeTab=versions and upstream https://github.com/drizzle-team/drizzle-orm/issues/5481. No new evidence of a complete stable safe Cloudflare Vite plugin + Drizzle Kit graph. Do not rerun the prior rejected graph merely to prove the same blockers; no speculative override or prerelease. No independent risk disposition: existing PR review list empty at inspection.

CF-02 remains BLOCKED: current exact-name Drive check returned zero matching original files, previous GitHub/source/backup search evidence retained. No new original provenance or SHA256. No repeated missing-fixture invocation.

STEP 01 mandatory gate BLOCKED; STEP 02 NOT STARTED; production NO-GO. No new phase or approval loop. Only resume affected gate when its material prerequisite changes.

## STEP 01 alternative-resolution assessment and STEP 02 readiness plan — 2026-12-03

Owner requested all blockers fixed, STEP 01 closed and STEP 02 implementation plan, not authorization to bypass an existing mandatory acceptance contract. STEP 01 remains BLOCKED on QA-F03 and CF-02; STEP 02 plan prepared only, NOT STARTED. Main/PR unchanged. Pre-edit anchor 743c54973edfaaa3bcfa90cf46d71116d6bd4b13 / c5dd81e1bd1be660be965c5b654183b5cbb8bb28. Candidate 17caa96e44eeae81589a74328edfa295c6b40ab9 remains isolated; local archive 15780500992 CRC, ZIP SHA256 dc227a747d62ca297ce84bd950ebb94aae32713bcb531140e4e74426e97cf132 and 6 manifest + 29 blob SHA256 checks verified. Rejected graph artifact 15784100465 CRC and 17 manifest entries verified, SHA256 fddbbf1f4622035df8143639588c3276b573082c9ad524366994bf4424f215f0. No new executable changes, no CI, no security-risk acceptance, no replacement fixture generated. Preserve historical 155 focused PASS and 160 runtime observations. Prior full 517 PASS applies to earlier candidate; fresh full count remains Step 02.

New read-only recovery evidence: authorized Vibtools-Project-backup device WIN-IK7N6SD2UBU, C:/Users/Administrator/Desktop/project/Gitra; exact filename-stem search including hidden files completed 0 matches, project root has no uncommitted-fixture directory, .git/objects/pack contains only pack-b787258c16f46eab86344ffa62c2b88d22d4edaf pack/idx/rev. Project parent listing shows Gitra, no second Gitra backup name. No PC build, file write or remote mutation. No original pair/provenance located. This is not exhaustive of all owner or original author backups. Prior Drive/source/artifact searches retained.

QA-F03 alternatives: candidate manifest actually invokes drizzle-kit generate for both D1 and repository DO SQLite; removing it would delete a documented generation capability, not a harmless unused dependency removal. Candidate vite.config.ts uses Cloudflare plugin with SSR/client entries, manifests and Free/Paid Wrangler configuration; deployment consumes generated dist/client and Worker build output. Official Wrangler custom-build route exists (https://developers.cloudflare.com/workers/local-development/wrangler-vs-vite/) but removing the plugin would require a separately reviewed build/asset/deploy integration change and fresh qualification, not a simple patch. Stable drizzle-kit 0.31.11 upstream manifest still declares deprecated esm-loader (https://github.com/drizzle-team/drizzle-orm/blob/main/drizzle-kit/package.json; https://github.com/drizzle-team/drizzle-orm/issues/5481); 1.x prerelease is not approved. New stable tsx 4.23.15 is a supported lead, not a complete secure graph. Rejected scratch audit contains 3 direct advisory IDs: GHSA-37g9-w4hg-h9qr (ws <8.23.0), GHSA-67mh-4wv8-2f99 (esbuild <=0.24.2), GHSA-g7r4-m6w7-qqqr (esbuild >=0.27.3 <0.28.1). Eight audit package rows, not eight distinct vulnerabilities. Do not treat these as the entire currently retained 12-row graph's advisory list. The current retained lock has additional undici, sharp, nested zod and older ws findings. Neither upstream report nor dev-only status proves non-reachability. No evidence of a fully safe stable graph. Do not remove generation/build functionality, force an override, install an unapproved prerelease, or repeat the prior failed graph. An independent reviewer may assess exact residual risk only when owner explicitly permits that route; cannot self-approve.

CF-02 concrete alternate proposal (NOT AUTHORIZED): signed public git/git v2.52.0 annotated tag 8273149fa7c8cbc30474b3d0028b62e2a474e152, peeled commit 9a2fb147f2c61d0cab52c883e7e26f5b7948e3ed, tree 94f1ac8de654644ceff7b83c48619d420e6d37b6 verified through public GitHub API, tag verification true. Use real immutable upstream commit history rather than synthetic objects. Must explicitly amend original-only contract before use; cannot claim it recovers the original pack. No generated fixture yet or measured size/object/delta/depth. Hosted generation from pinned source, deterministic object selection/range, pinned Git binary/config, non-thin pack and independently generated reference idx via native Git; require actual 42–64 MiB pack, <=16 MiB idx, representative real delta coverage and independently verified checksums, git verify-pack, Worker and standalone byte equality, subrequests <5000, confinement negatives, no Git binary commit. Verify fixture shape before accepting; if unable to achieve coverage/budget, fail closed. Preserve original-required mode and record separate alternate provenance and acceptance. Existing exact fixture paths only: vitest.config.ts, test/pack-indexer-fixture.worker.test.ts, test/scripts/validate-fixture-indexer.ts, .github/workflows/baseline-qa-01.yml and authorized notes. No acceptance weakening or substitution without explicit owner amendment.

Next one consolidated decision: owner supplies original fixture or explicitly approves above separate real-corpus acceptance contract; owner chooses secure graph remediation (only when supported evidence exists) or expressly permits independently reviewed candidate-specific risk disposition. No automatic waiver. One bounded execution only once inputs are actionable. Existing 65-path maximum remains, no new scope authorized. No repeated approval for existing in-scope work. Production NO-GO.


## Owner-approved alternate gate qualification — terminal evidence (2026-12-04 UTC)

**STEP 01 BLOCKED; STEP 02 NOT STARTED; production NO-GO.** The latest owner authorization covers the existing 65 paths and separate real-history alternate contract plus submission of a security-risk assessment, not unilateral risk acceptance or pack engine edits. No new phase/branch/PR. Approved anchor 1465ea97b200f6594b4dc17931730637fa81ceb2 / 04288dc906060187733d6d7b7bbd81075564282b. One hosted qualification, trigger 1d0cbd5be5b8afc99b5f099b9ffdc3e6cf7af125 / eda45c4db7cdaf0d4cf2e0bc6bb4faa773f47f36, [run 47231054963](https://github.com/vibtoolshq/Gitra/actions/runs/47231054963), job 144697931051, terminal FAILURE, 2026-12-03T23:50:53Z to 2026-12-04T00:04:56Z. Initial workflow string interpolation error caught before write; first Step 02 draft rejected by structural preflight before write; corrected workflow parsed/executed on runner. No local/RDP build. Independent offline full YAML/shell parsing was not performed. Old candidate recovered exactly before applying isolated alternate-mode changes to vitest.config.ts, test/pack-indexer-fixture.worker.test.ts, test/scripts/validate-fixture-indexer.ts. Original mode preserved, separate alternate stem git-v2.52.0-real-history and PACK_INDEXER_ALT_PACK_SHA256/IDX_SHA256, size and path/hash confinement unchanged or strengthened. Historical 155 focused PASS and 160 runtime observations retained, not fresh full regression/Paid/staging qualification.

### Immutable evidence
- Isolated candidate tree 7c1a130402753b16c2731035d069a3dd9d855539, 606 tracked blobs; artifact 15787990281, ZIP 295850 bytes, SHA256 40cbd959512e2435fb26effcb7ac1bbcd69f58de0152da33a5af36f91f25e097; patch a25aa3d1104e9b2f3791d3b2cf373b21aad74f9039df86db064429e9de05d24e; index ebdba49b3c6106eea35a9d9092c5675b4eb2071356ef0c4dfe9fe01e28e2f54d. CRC + 6 manifest +29 blob +80 ALL.SHA256 entries independently verified; changed 29 Git blobs checked and exact tree reconstructed. 29 changes vs trigger (27 M,2 A); 577 protected trigger entries match independently from live Git tree SHA256 1a840fcdcb4c5172c76339d02c0c05cc8256717df93598c2ad84e9cc3c20d779. 591/606 entries unchanged vs prior candidate; other differences are three validation paths plus workflow/policy/notes. Candidate patch is against the trigger, NOT subsequent documentation/workflow-only head. No candidate publication.
- [Real-history fixture artifact 15788045221](https://github.com/vibtoolshq/Gitra/actions/runs/47231054963/artifacts/15788045221), ZIP 50116364 bytes, SHA256 2fce71e883874f57fba439611a83c2b44b418d1f07f69ae309ae91f303b1afdc. Native pack 48234492 bytes (46.0 MiB), idx 1881552 bytes; SHA256 pack ea55059927ebfe8bd9007699265d54c315b69f34d909c0e59f17a3df9748efef and idx 4c61809a8e32a535d437ff46de17f3d1ee37c867a02556c4ed337da7ea2c7bb2. Pack trailer SHA1 734a676c92273ea4e70e248b3bb302fd5352655c. ZIP CRC + both files independently checked. Source git/git signed v2.52.0 tag 8273149fa7c8cbc30474b3d0028b62e2a474e152, commit 9a2fb147f2c61d0cab52c883e7e26f5b7948e3ed, tree 94f1ac8de654644ceff7b83c48619d420e6d37b6; fetch depth 30000; sorted object list; non-thin native pack generation with --index-version=2 --max-pack-size=46m --delta-base-offset --threads=1 --window=10 --depth=50 --compression=6 --no-reuse-delta --no-reuse-object, repeated identical pack hashes, deterministic size/hash selection before testing, independent native index-pack/cmp/verify-pack. Runner Git 2.56.1 recorded binary SHA256, not pinned in advance; exact archived pair is authoritative. 67160 objects (5963 commits,43948 blobs,17249 trees), 56871 deltas, depth 50. Original missing fixture NOT recovered. Reuse this exact approved real-history pair; no regeneration or lighter corpus selection.

### Actual gates and new CF-02 causal finding
- QA-F03: fresh retained full audit 12 rows (8 high/4 moderate,38 direct advisory IDs), runtime 0, peer integrity 0, typecheck PASS. Lock blob 212c487177955a835850dfc423fc3b1588b7766f / SHA256 730ad644c064d4f0cf7a6e02d68da1906ea9346a58a625a113e0654e7ea1c805; full audit SHA256 e46ba650ab1bfac49eed05b1d30acc4240f6b0b39c78d9ab4ecc3bac3bc3b05f; runtime 6fee1e5342c9c657dba72162da744c51160945c6a94b5c57db9d521fd7b526c1. Supported scratch successor 1.10.3 + vite-plugin 1.72.0 + wrangler 4.171.0 + drizzle-kit 0.31.11 + exact tsx 4.23.15 resolves strict peers, runtime 0, full 8 rows (4 high/4 moderate), residual direct GHSA-67mh-4wv8-2f99 and GHSA-37g9-w4hg-h9qr. TSX direct advisory eliminated in scratch only; graph NOT promoted, existing lock intact. No repeat absent supported material change. Independent assessment submitted and updated [PR #1 comment 7396267290](https://github.com/vibtoolshq/Gitra/pull/1#issuecomment-7396267290). No independent review/disposition at inspection; final human decision must bind corrected candidate and exact lock/audit, scope/reachability, controls, expiry, owner, remediation trigger. No self-approval.
- CF-02: native byte equality PASS in both standalone and Worker (Worker budget assertion after exact index comparison). Actual 25231 subrequests in both, strict <5000 FAIL. Scan 47, resolve+write 25184 (includes 2 writes). Need >=20232 fewer requests (~80.2%). Standalone 3495ms scan +78368ms resolve=81863ms, 7.17MiB typed arrays, 32.9MiB heap, 571.8MiB Node RSS; .refs sidecar 127041064 bytes. Worker 120352ms; actual synthetic case PASS, budget assertion FAIL, later confinement negative FAIL 'Network connection lost'; total 1 PASS/2 FAIL/0 pending. Node RSS not Worker memory measurement; disconnect cause not proven. No weakening threshold, no dropping refs/objects, no bypassing counter or acceptance.
- Read-only source evidence: scan.ts:238-257 sequential bounded reads; resolve/index.ts:99-123 separate single-window readers and byte-budgeted payload LRU; 136-189 OFS fast path; resolve/reader.ts:48-140 discards window on misses/preload at requested offset; materialize.ts:21-109 replays earlier base chains on LRU misses; payloadCache.ts:38-178 deadline-aware eviction then LRU; helpers.ts:52-100 rematerialization and OID/refs construction. packMeta.ts:20-36 counts real successful R2 get; resolve/index.ts:699-719 counts idx/refs writes. Confirmed excessive reads in resolve stage; precise per-reader/cache attribution and resource-disconnect cause still require instrumentation. Large .refs bytes also require bounded memory evaluation; no schema change. Proposed bounded cache/locality remediation (not implemented): measure per-reader real reads and replay; coalesce aligned bounded compressed windows, avoid repeated chain rematerialization, preserve byte budgets and abort/EOF/corruption semantics; evaluate bounded sidecar writing only if evidence requires. Independent small confinement negatives before/separate from heavy fixture; test exact same pack in standalone and Worker, native index equality, <5000 actual requests each, correct .refs and full lifecycle. Focused OFS/REF/scan/connectivity/receive/cancellation regressions, typecheck/build on changed candidate, protected parity. No blind retry or fresh full matrix before Step 02.

### Consolidated conditional scope amendment (NOT YET AUTHORIZED)
Existing 65 paths remain. Add only these 12 exact paths, maximum 77, conditional as a single causal amendment:
- src/worker/git/pack/indexer/resolve/reader.ts
- src/worker/git/pack/indexer/resolve/index.ts
- src/worker/git/pack/indexer/resolve/materialize.ts
- src/worker/git/pack/indexer/resolve/payloadCache.ts
- src/worker/git/pack/indexer/resolve/helpers.ts
- src/worker/git/pack/indexer/resolve/dependencies.ts
- src/worker/git/pack/indexer/types.ts
- src/worker/git/pack/refIndex.ts
- test/pack-indexer.resolve.ofs.worker.test.ts
- test/pack-indexer.resolve.ref.worker.test.ts
- test/pack-indexer.scan.worker.test.ts
- test/pack-ref-index.test.ts
Primary reader/resolve orchestration; other engine/test paths only if measurements demonstrate causal need, refIndex.ts and its test only if sidecar memory evidence requires. No schema/pack format/storage API changes. Existing fixture/CI/notes scope already approved; no repeat approval for those. No other protected paths. Same Step 01 only. Recover 15787990281 with exact trigger/tree/patch and verify 577 protected entries first; reuse 15788045221, validate source/hash/byte equality and budget; one consolidated targeted hosted qualification, freeze new candidate and sync evidence. Independent reviewer decision remains mandatory; owner arrange actual reviewer on existing PR. If missing review or any failing mandatory gate, preserve exact blocked candidate; do not start Step 02.

### Step 02 workflow preparation only
Prepared guarded 12-lane local qualification draft blob 223f37761860cb1739bd0d9db305ada595d5724f at existing .github/workflows/baseline-qa-01.yml; readback verified. Guard requires explicit GITRA_STEP02_AUTHORIZED commit message with exact candidate/fixture artifact IDs and hashes, trigger and candidate tree and independent review ID. Exact recovery/manifest checks, actual fixture reports, reviewed retained audit or zero full audit, fresh audit and regression lanes plus Free/Paid x queue/inline browser-enabled runtime. No direct deploy. Draft structurally checked, not run or fully qualified; explicit final Step 02 approval and disposable staging inputs still required. No automatic acceptance, queue failure/retry/idempotence, accessibility and actual external staging proof remain required. This subsequent branch change is orchestration/evidence only; original CI workflow remains at trigger. Main a14fa71f3b9a603a4e79fd76b08d666ecbebf114 and existing draft PR #1 unchanged in status. No merge/release/deploy.


## 2026-12-04 UTC — STEP 01 consolidated pack remediation terminal evidence

Status: STEP 01 OPEN / NO-GO. STEP 02 not authorized or started. Existing draft PR #1; main a14fa71f3b9a603a4e79fd76b08d666ecbebf114 unchanged. Scope amendment max 77; only five additional causal source/test paths changed in isolated candidate; no refIndex/schema/format/lock change. Original frozen HEAD e24b2ba318e313684cc420f3b00eabe8581b602c / tree bc818287bf931a9016aeed68c5000fdd038ad020 retained as historical anchor. Branch transport HEAD 516c6a6ab4bc775efa5920066e4cd0867de5be9b / tree 26ec0cf2a30170cd944911419c56ac64f75c7459 precedes this notes-only record.

Hosted run 47238853413 (https://github.com/vibtoolshq/Gitra/actions/runs/47238853413), trigger 0056bc549b769b80203d61bfb5a28a5bc8cc3e9d, terminal FAILURE. Artifact 15791220172, ZIP SHA256 658aaf643f28d4c4b28f0474c480bf8c86b625250b54f79daad01d11c5711d40. All 5 manifest, 34 blob and 65 full checksums independently verified. Exact corrected candidate tree 17a6d46fc4ad1471f09dc8b20f62558f3ceb34f5 independently reconstructed; prior candidate recovered index byte-identical to artifact 15787990281 tree 7c1a130402753b16c2731035d069a3dd9d855539; 601/606 entries unchanged, all five changed blob identities independently verified. New blobs: resolve/index.ts 9dcaa472dcec73ae6a9641d6c6d78c42e0b02063; resolve/materialize.ts 06e1c0ab1afaf229986c257921339dbf47371559; resolve/payloadCache.ts e1059170c7203dea06215750c3ef9ce66758db0e; resolve/reader.ts 7690d1a198a4ae55136f08e52c4bf8a978ab8d25; test/pack-indexer.resolve.ofs.worker.test.ts 86e21914aec98e054b62d5106b91042a19992189.

CF-02 actual standalone and Worker index byte equality PASS; each 2630 actual subrequests (47 scan + 2581 resolver + 2 writes), down from 25231; zero delta replays, 3410 payload misses, 56871 hits. Same immutable fixture artifact 15788045221, pack SHA256 ea55059927ebfe8bd9007699265d54c315b69f34d909c0e59f17a3df9748efef / idx 4c61809a8e32a535d437ff46de17f3d1ee37c867a02556c4ed337da7ea2c7bb2, 67160 objects. Prior fixture native verify-pack independently PASS. No budget increase or counter bypass. Affected unit 10/10 and Worker 66/66 PASS; independent confinement negative 1/1 PASS (2 deliberately excluded by name). Combined Worker fixture 2/3: actual real-history test PASS; subsequent confinement test fails Network connection lost after workerd disconnect. Not proven to be memory, security defect or fixture-service defect. Do not mark combined suite PASS or blindly rerun. Sidecar unchanged 127041064 bytes. Typecheck/build logs completed. Full suite and mandatory CF-02 closure remain blocked on observed runtime disconnect pending causal resolution or expressly permitted independent disposition.

QA-F03: peers exit 0, runtime audit exit 0, full audit exit 1 (8 high/4 moderate). Retained lock SHA256 730ad644c064d4f0cf7a6e02d68da1906ea9346a58a625a113e0654e7ea1c805; blob 212c487177955a835850dfc423fc3b1588b7766f. Fresh full audit SHA256 e46ba650ab1bfac49eed05b1d30acc4240f6b0b39c78d9ab4ecc3bac3b05f; runtime SHA256 6fee1e5342c9c657dba72162da744c51160945c6a94b5c57db9d521fd7b526c1. PR reviews empty at terminal inspection. Actual independent reviewer must address exact corrected tree and lock/audit; no self approval/automatic waiver. No publication.

Transport disclosure: original connector run registration delayed; native workflow push rejected for missing OAuth workflow scope, then connector guard-only commit 38696623a41af1d38f9998960aedca4e38d5c7cf and native empty trigger commit 516c6a6ab4bc775efa5920066e4cd0867de5be9b. Original connector run registered later; only one hosted qualification observed. Step 02 local-qualification job skipped. No retry or further build. Preserved prior Step 02 guard. Full local YAML parser unavailable; shell/JS syntax preflight 24/9 blocks. Job details API timeout/502; downloaded artifact independently verified. Retain candidate and archived fixture; no STEP 02 trigger.
