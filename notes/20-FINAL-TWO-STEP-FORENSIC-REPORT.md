# Gitra — final production forensic findings

> Planning and evidence only. This is the existing GITRA-FINAL-PRODUCTION-01, reorganized into exactly two final steps. No executable change, CI execution, release, external resource authorization, or production acceptance is conveyed by this document.

## 1. Evidence grades and source boundary

Current branch and isolated candidate are distinct (note 19). This is a targeted forensic reconciliation of existing source, authoritative note 18, CI 47207638631, candidate patch/index, archived JSON/TAP evidence and dependency lock graph, not a claim of a new exhaustive line-by-line codebase audit. Earlier full inventory and historical F/S findings remain in notes 09, 15–18. Do not reopen accepted work without regression evidence.

- REPRODUCED: execution observed, causal result only when demonstrated.
- CANDIDATE GREEN: isolated patch regression passed, publication blocked.
- OPEN: reproducible failure, exact cause not established.
- QUALIFICATION GAP: source concern or missing external proof, not demonstrated exploit.
- BLOCKED: input or authorization absent.

## 2. Findings register

- FINAL-F01 / CF-02, P0: false-PASS fixture gate reproduced in discovery 47200948328. Candidate `test/pack-indexer-fixture.worker.test.ts:118–126` explicit skip only when optional; mandatory run failed with FINAL_REQUIRED_FIXTURE_MISSING_OR_UNVERIFIED. Candidate gate behavior GREEN; original 42 MiB pack/idx unavailable, CF-02 BLOCKED. No substitute.
- FINAL-F02, P1: unrestricted Vite host. Candidate `vite.config.ts:19–24`, `package.json` dev script loopback default and explicit opt-in; real Host check loopback 200/untrusted 403 PASS. Keep preview compatibility and approved host positive control.
- FINAL-F03, P0: remote mutation before production bundle verification. Candidate `scripts/cf-auto-deploy.mjs:411–432,504+`, `scripts/cf-auto-deploy-lib.mjs`, direct deploy scripts, workflow concurrency/environment; mock ordering and four dry-runs PASS. Real protected reviewers, external build/migration/deploy interruption, rollback/restore not established. Do not call Worker rollback data restoration.
- FINAL-F04, P1: test-only unrestricted fixture reader. Candidate `vitest.config.ts:46–78`, fixture and standalone Node validator confined to exact pair, SHA-256 and size; path rejection test GREEN. Real fixture still blocked.
- FINAL-F05, P0 qualification gap: production credential-bearing storage HTTPS, initial literal SSRF and redirect. Candidate `src/worker/storage/client.ts:249,718–754` and `src/worker/routes/adminStorage.ts`; mocked HTTP credential rejection GREEN. Public HTTP/local compatibility preserved by intention; verify it. DNS/egress and real external endpoint not proven.
- FINAL-F06, P1: reserved structured logging fields, untrusted credential fields and serialization failures. Candidate `src/worker/common/logger.ts:31–115`, `test/logger.test.ts` two red/green tests PASS. No proof of universal redaction; add exact Git diagnostic policy without exposing raw credentials or lease tokens.
- FINAL-F07, P1: WHATWG mapped IPv4 canonicalization. Candidate `src/shared/storage/accounts.ts:108–118`; red/green endpoint tests PASS. No actual external SSRF request.
- FINAL-F08, P1: arbitrary "not found" error matched generic 404 and exposed internal text. Candidate `src/client/server/error.ts:57–63`; helper and Worker JSON/HTML synthetic marker negative GREEN. Preserve typed 4xx, canonical Git misses and debug behavior.
- FINAL-F09, P1: unbounded response body consumption. Candidate `src/worker/storage/client.ts:188–216,428`; 8 MiB list XML, 64 KiB error bounds, cancellation tests GREEN. Preserve streamed file downloads, pagination and existing 25 MiB uploads.
- FINAL-F10, P0 qualification gap: production forwarded-origin trust restricted in candidate `src/worker/auth/origin.ts:58,138`; unit and actual local runtime forged-origin denial PASS. Global distributed auth rate limiter is not atomic: `src/worker/auth/rateLimit.ts:39–54,211–237` synchronous isolate-local increment then KV get/merge/put. No demonstrated bypass or global guarantee. If a strongly consistent design is necessary, new schema/bindings are not authorized; record evidence and require explicit bounded architecture approval. Do not fake global correctness with local tests.
- FINAL-R01, P0: original inline ESM top-level return replaced by standalone syntax-checked `test/scripts/final-production-acceptance.mjs`. Four actual production-built variants reached Git operations. Two initial workflow definition failures (oversized shell block and duplicate YAML tail) repaired, zero jobs ran in those attempts. Current harness has incomplete diagnostic/continuation coverage; see FINAL-R02.
- FINAL-R02, P0, NEW reproduced acceptance failure: second Git push configured with `protocol.version=0` exited 1 in all four Free/Paid x queue/inline variants. Each achieved 19 preceding controls; first push and legacy clone passed. No stderr class, HTTP/report-status or ref snapshot was exported. `git()` at candidate lines 57–64 records only exit/signal and throws through record; lines 342–361 show sequence. This is NOT proof of a v0-specific server defect. Git pushes use receive-pack; client option alone does not identify the cause. Test stale refs, post-push visibility, thin-pack connectivity, receive lease/cleanup, authentication/transport, harness assumptions and report-status as hypotheses, not confirmed bugs. Diagnose in Step 01; no speculative engine patch.
- QA-F03, P0 release gate: 12 affected full-graph package rows (8 high, 4 moderate), runtime-only 0; npm ls exit 0. Exact investigated direct graph resolved but still 12 rows (audit exit 1) and prerelease edges. Preserve manifest dependency declarations and lock until secure graph is proven or explicit independent risk disposition. No risk waiver presently.
- P06 remaining coverage: fetch, concurrent push, branch/tag create/delete, repository/web commit CRUD, PAT revocation, browser desktop/mobile interaction and accessibility, actual queue execution were not reached or not independently proven. These are acceptance gaps, not additional confirmed bugs.
- P07/P08: external staging account/resource authorization, distributed/auth/storage and backup/restore evidence absent; final publish prohibited. All remediation candidate changes remain isolated.

## 3. Git failure source trace and concrete hypotheses

Read-only live source inspected at frozen parent:
- `src/worker/routes/git.ts:221–281,479–550` authenticates receive-pack route, delegates to `handleStreamingReceivePackPOST`; post-state-change callback touches D1 updatedAt and purges refs/branch cache.
- `src/worker/git/receive/streamReceivePack.ts:264–374` begins lease, returns 503 on active lease, handles abort and pipeline.
- `src/worker/git/receive/pipeline.ts:43–147,310–390` cleanup/retry, staged pack and finalize; tagged lease_mismatch path.
- `src/worker/do/repo/repoDO.ts:189–212` begin/abort/finalize delegation.
- `src/worker/do/repo/catalog/leases.ts:33–72` reads lease, puts lease, snapshots refs/pack catalog, token-matched abort.
- `src/worker/do/repo/catalog/receive.ts:53–182` transactional finalize and lease validation.
- Existing `test/streaming-receive.worker.test.ts:145,370,412,567,630,656` covers create push/fetch, stale old OID cleanup, thin pack bases, abort, lease busy and invalid refs. These passed within normal suites but do not replace actual CLI evidence.

First reproduce on exact candidate. Record git version, mode, local HEAD/parent, advertised remote refs before and after first push and before second push, exit/signal, bounded normalized stderr classification, safe request correlation and receive result category. Assert first push actually changed remote ref and second clone parent equals that OID. Compare v2/v2, v2/v0 and v0/v0 on isolated repos, no silent sleeps/retries or forced push. Diagnose fresh clone versus stale ref separately; if stale negative expected, assert rejection and correct state. Use exact minimal source patch only if causal red/green evidence proves owner. Never bypass lease, authentication, connectivity or transaction.

## 4. Dependency rows and decision

Affected locked rows: @cloudflare/vite-plugin, @cloudflare/vitest-pool-workers, @esbuild-kit/core-utils, @esbuild-kit/esm-loader, drizzle-kit, esbuild, miniflare, sharp, undici, wrangler, ws, zod. Source: dependency ZIP 15776121358, full audit and investigated audit, same candidate. Investigated direct versions 1.72.0 / 0.23.0 / 4.171.0 / 0.31.11. Nested examples: Wrangler 4.170.0 and 4.124.0, Miniflare 5.20260815.0-alpha and 5.20261129.0-beta, ws 8.21.0 and 8.22.0, Zod 4.4.3, esbuild 0.18.20 and 0.27.3. Fresh security metadata may change; no speculative new pins authorized. Read exact audit JSON advisory/range/path and npm view integrity, distinguish transitive effect from advisory, validate peer closure in scratch. No npm audit fix --force, arbitrary override, downgrade or lock-only "PASS" claim. See note 25 for artifact references.

## 5. Decision

The only new verified runtime failure is FINAL-R02; exact code fix cannot responsibly be locked before causality is known. Note 21 gives a bounded conditional path proposal to avoid serial approvals. All other identified in-scope candidate fixes are preserved; only missing or failing gates remain. No application changes in this planning pass.

## Step 01 terminal update — 2026-12-03

STEP 01 PARTIAL / BLOCKED — 2026-12-03 UTC. No application candidate published; STEP 02 NOT STARTED; production NO-GO. This is a continuation of the existing approved two-step sequence, not another phase.

CI 47213461834 and 47214295009 terminal FAILURE. Exact candidate aa1fb16b5a72a3448cbf729e8e8f1f314f28a5ea exported, 606 tracked blobs, 24 changed paths vs trigger, 582 protected records verified. 132 focused tests PASS (38 unit, 83 Worker, 11 Node); historical 517 tests preserved, not rerun in this step. Actual Free queue/inline repo deletion and v2 follow-on Git/PAT/web commit controls observed; desktop/mobile login/layout and zero uncaught exceptions observed but browser wrapper failure remains. Legacy discovery missing refs creates parentless clone; ref-conflict is expected second-push rejection. Exact fix requires protected shared upload-stream handler and F-17 test (plus shared ACK helper if necessary), not a speculative receive lease edit. Full audit 12 / runtime 0, original fixture fail closed, external staging and global auth/storage/recovery open. See note 22 terminal detail, note 20 RCA, note 21 exact conditional scope amendment, note 25 artifact/source proof. No new phase.

### FINAL-R02 source-confirmed RCA

See note 22 terminal evidence. The upload-pack capability advertisement always emits version 2 in src/worker/git/core/protocol.ts:19–42. Legacy requests reach v2 streaming through src/worker/routes/git.ts:103–219,479–499; shared uploadStream/index.ts:34–62,106 emits v2 acknowledgment and packfile frames. Old F-17 assertion at test/fetch-streaming.worker.test.ts:1179–1221 enshrines incorrect framing. This is why legacy ls-remote and clone can exit zero with no ref/HEAD, leading to a root commit and legitimate non-fast-forward rejection. Both variants repeated it; v2 ref parity and later v2 operations succeeded. No receive lease root cause. Source fix NOT implemented; exact protected owners must be authorized.

## STEP 01 consolidated continuation — 2026-12-03 UTC

**Feasible implementation and selected local runtime controls PASS; mandatory STEP 01 gate remains BLOCKED on QA-F03 and original fixture. STEP 02 NOT STARTED. Production NO-GO.**

User authorized the recorded 61 paths plus three conditional paths (maximum 64). Approved anchor db56ee1b35f04adb53b64ce2b224a77bda96372f / bc30d3744d2ba5c6ee3e20fa76a817c2493134ae, 604 blobs; prior candidate aa1fb16b5a72a3448cbf729e8e8f1f314f28a5ea recovered and verified. No new phase/branch/PR. Main remains a14fa71f3b9a603a4e79fd76b08d666ecbebf114; no unqualified application publication, merge, release, remote staging or personal PC/RDP build.

FINAL-R02 causal protocol fix implemented in isolated candidate and actual local Free queue/inline controls pass. CI [47218403893](https://github.com/vibtoolshq/Gitra/actions/runs/47218403893): typecheck PASS, 155 focused PASS (38 unit, 106 Worker, 11 Node; zero failed/skipped in those suites), browser form/login/layout at 1440x900 and 390x844, zero uncaught runtime exceptions and browser profile/process cleanup PASS, legacy v0/v1 discovery/clone/push, v0 fetch and correct ancestry and v2 preservation PASS. Overall FAILURE due to overly narrow race classifier and full audit/fixture gates. CI [47219215500](https://github.com/vibtoolshq/Gitra/actions/runs/47219215500) terminal SUCCESS on harness-only delta: two actual production-built Free queue/inline lanes, 80/80 recorded controls each, no failed rows; losing ref-conflict, exact winner ref, fsck --strict, recovery push, v1 fetch advancement, branch/tag operations, web commit exact content, PAT revocation/denial, real queue/inline repository deletion all observed. Source and counted test blobs match previous 155-PASS candidate exactly. Browser intentionally not rerun in final runtime-only job; earlier successful browser bytes preserved. Historical 517 regression assertions preserved (F-17 corrected to actual wire semantics, added one discovery test; no full fresh regression count asserted).

Latest immutable candidate 17caa96e44eeae81589a74328edfa295c6b40ab9, 606 tracked blobs, artifact [15780500992](https://github.com/vibtoolshq/Gitra/actions/runs/47219215500/artifacts/15780500992), ZIP SHA256 dc227a747d62ca297ce84bd950ebb94aae32713bcb531140e4e74426e97cf132, 187337 bytes. Latest candidate base trigger cb8664242c902f9fdc8690191e9bb6f008ff7187 / 7d83390012a3272658c974b510c1b5ac6c330009. 29 paths changed vs trigger (27 M, 2 A); 577/577 protected mode/blob/path records independently verified; no out-of-scope changes. Full audit remains 12 (8 high/4 moderate), runtime-only 0, npm ls PASS. Original required fixture missing/unverified, gate FAIL closed; exact Drive filename filter returned zero files. No safe new dependency graph or explicit independent risk acceptance. Step 02 remains unauthorized; no extra phase or repeated approval for in-scope code.

FINAL-R02 causal fix locally verified; race harness classification and recovery verified. No known remaining reproduced application fault from these controls. Browser cleanup verified; prior exact cleanup exception not proven. QA-F03 and CF-02 are unresolved mandatory gates, not solved by runtime-only CI. See note 22 terminal evidence.
