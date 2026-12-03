# Gitra — final two-step execution ledger

> Planning and evidence only. This is the existing GITRA-FINAL-PRODUCTION-01, reorganized into exactly two final steps. No executable change, CI execution, release, external resource authorization, or production acceptance is conveyed by this document.

## Current state

- Final execution steps accepted: 0/2. Step 01 not started; Step 02 not started.
- Historical roadmap: 4/8 phase deliverables previously accepted; residual QA-F03 open, P05–P08 incomplete. Do not reset historical work or count a plan as completed implementation.
- Previous candidate: 517 normal tests PASS; terminal CI failure. See notes 18–20, exact candidate tree `9317fc431c84a4133ada369fdfd1afa6ba398451`.
- New planning: frozen parent verified; 12 original evidence archives SHA-256 reverified; candidate index tree independently reconstructed. No app/dependency/test/workflow build or execution in this pass. This entry records planning, not acceptance.
- Production NO-GO.

## Historical continuation checkpoints

- 46614732772: accepted 507 normal tests, real fixture skipped.
- 47200948328: discovery partial, runtime harness syntax error.
- 47207061740 and 47207352213: workflow definition errors, zero jobs.
- 47207638631: actual candidate qualification; 14 jobs, 6 success / 8 failure. 99 unit + 44 Node + 3 auth + 153 Worker A + 92 Worker B + 124 Worker C + 2 synthetic/path = 517 normal PASS. Required fixture failed separately; full audit 12; runtime-only audit 0; all four runtime lanes second push failed.
- Current planning parent `face6eb9e79fa3be1bbd0bd5f44a4e91bccdd384` / `8f038eafae84c4cdbedcbe138aa66627966c2da9` is evidence-only; current actual freeze commit is its verified notes-only descendant.

## Step 01 — planned consolidated implementation

- Scope: note 21 exact paths and conditional amendment, only upon explicit approval.
- Start from prior artifact, not current application branch content alone.
- Target: FINAL-R02 exact causal reproduction/fix, preserve existing F01–F10 candidate remediation, dependency qualification, fixture provenance, harness coverage, focused validation and immutable candidate.
- No feature addition requested; no UI, schema or API redesign.
- Expected evidence: baseline/patch identity; per-finding red/green test IDs; exact diff and changed blob table; counts and artifacts; no outside writes; dependency and fixture disposition.
- Implementation: NOT STARTED.
- Candidate tree: NOT CREATED under two-step sequence.
- Test and CI evidence: NOT RUN under two-step sequence.
- Exit disposition: PENDING.

## Step 02 — planned final acceptance

- Scope: note 21 evidence-only path list; immutable candidate.
- Target: full hosted matrix, original fixture, all runtime/browser/queue operations, authorized staging and recovery, security and independent review, publication only on PASS.
- External authorization/fixture: NOT SUPPLIED.
- Implementation: no new feature patch; acceptance not started.
- CI/staging/artifact/independent review: NOT RUN.
- Final production status: NO-GO.

## Required append-only execution entry template

For each of the two steps append a new heading with UTC timestamp; baseline commit/tree, source artifact ID/digest, approved scope version, prior and new candidate SHA/tree, changed paths with before/after blob SHA, finding IDs, exact changes and preserved contracts, red/green and actual CI URL/job/step/test counts, skips/failures and exact RCA, artifact checksums and independent verifier, protected-path parity, scope violations (must be zero), approvals or unresolved blockers, actual working status, next step, publication status and GO/NO-GO. Record real dates and actual evidence only. Do not fill unexecuted work as PASS. Count completed steps only after their defined exit gate; if Step 02 fails, record precise blocked gate and return to same Step 01 if a code change is needed. No new micro-phase.

## STEP 01 execution — terminal evidence and exact scope boundary

STEP 01 PARTIAL / BLOCKED — 2026-12-03 UTC. No application candidate published; STEP 02 NOT STARTED; production NO-GO. This is a continuation of the existing approved two-step sequence, not another phase.

### Identity and execution

Approved documentation freeze 72bd32f712fef4d25ce76c4691388d22e35e49ed / 4f2833a9117a9e229589e5920a6b7c48af9138f0, 604 tracked blobs. Existing 38 + 16 conditional Git + 7 planning notes = 61 maximum. Only existing workflow changed on branch before this evidence commit. Main a14fa71f3b9a603a4e79fd76b08d666ecbebf114 unchanged; draft PR #1, no new branch/PR, force, merge, release, remote staging or personal PC/RDP build.

| Run | Trigger HEAD | Conclusion |
| --- | --- | --- |
| [47213461834](https://github.com/vibtoolshq/Gitra/actions/runs/47213461834) | a0fb6a5ac93200b2eacfda36cb8b9ae9a9c4ddd9 | FAILURE, exact recovery and diagnostic harness PASS; runtime FAIL; incorrect typecheck command; dependency/fixture gate FAIL; export PASS |
| [47214295009](https://github.com/vibtoolshq/Gitra/actions/runs/47214295009) | eb7eef5b318f5f3ef25b449f37072cb9f46b405d | FAILURE, recovery/correction/typecheck/focused regression/export PASS; two runtime steps FAIL |

First run 22:04:23–22:05:40 UTC; second 22:09:03–22:11:06 UTC; both attempt 1, one hosted job per run. No full matrix, no STEP 02. The second run corrected the proven agent defects (wrong direct tsc command missing generated types and browser login expected /admin without requesting next=/admin) and isolated the queue/browser/v2 checks from known legacy failure. No redundant full CI or retry after second terminal result. First run produced exact old-tree recovery and preserved prior candidate bytes; second recovered first candidate exactly.

### FINAL-R02 causal RCA — confirmed, source fix blocked by explicit scope

Runtime source of truth: first artifact runtime/runtime.json and runtime/worker-categories.json, corroborated by second artifact both variants. First v2 push exit 0 and server v2 main OID equals local commit 93951a9b307fb1a0571565fe9ad226a3041bd80b. Legacy ls-remote exit 0 but no main OID; legacy clone exit 0 but HEAD/parent/origin all null. Next commit c97d86dede30bf8d192a1f1335dbd3d6ddee2bfa is parentless. Second push exit 1, category ref-conflict. No lease-busy, lease-mismatch or unpack failure in first run. Both second-run local variants independently reproduced missing legacy ref, parentless clone and non-fast-forward failure. Independent v2 clones have correct HEAD and parent; further v2 operations passed. Legacy fetch exit 0 without a remote main OID remains FAIL.

Confirmed source evidence:
- src/worker/git/core/protocol.ts:19–42 always emits version 2 upload-pack advertisement regardless of negotiated version.
- src/worker/routes/git.ts:103–219 and 479–499 dispatch legacy bodies through v2 streaming and do not pass protocol choice into advertisement.
- src/worker/git/operations/uploadStream/index.ts:34–45,49–62,106–108 unconditionally uses v2 ACK framing and packfile header. Correct legacy discovery needs service prelude and refs/HEAD; legacy upload response needs negotiated ACK/NAK, compatible pack framing and sideband behavior.
- Protected test/fetch-streaming.worker.test.ts:1179–1221 F-17 explicitly asserts v2 packfile framing on a no-Git-Protocol legacy want/have body. This is an incorrect protocol expectation, not evidence of actual legacy CLI compatibility. Preserve test intent and case count; change only erroneous protocol framing expectation under explicit authorization. Existing test/info-refs.worker.test.ts no-header v2 expectation likewise needs explicit v2 header and separate v0/v1 assertions; this file is already conditionally approved.
- Do not change receive lease, transaction, cache, auth or Git ref validation to mask the client-side orphan commit. Existing receive path is not proven defective.

No application engine edit executed: shared upload streaming owner and F-17 test are outside 61 approved paths. Correcting advertisement alone would leave protocol response incompatibility, and a hidden special case for tests would violate the user's no-test-weakening rule. Exact scope amendment proposed only for src/worker/git/operations/uploadStream/index.ts and test/fetch-streaming.worker.test.ts; conditional third src/worker/git/operations/fetch/protocol.ts only if shared ACK owner must change. None authorized or edited by this report. Existing core/protocol.ts, routes/git.ts, info-refs.worker.test.ts already conditional approved. One bounded amendment within STEP 01, not a new step or phase. Keep v2 framing and tests unchanged; correct F-17 semantic assertion without deleting or weakening test coverage, add actual v0/v1 ref/clone/fetch/push and negative stale-ref controls.

### Actual focused controls

Second run: npm run typecheck (types:generate + tsc -p test/tsconfig.json) PASS. 38 unit + 83 Worker + 11 deploy Node = 132 focused PASS, zero failed/skipped in these suites. No full 517 rerun; prior all 517 assertions preserved by executable blob parity except acceptance harness (not a counted regression test). No source/test changes relative to 517 candidate except the acceptance harness; only workflow and newer notes differ. The final candidate retains the old remediation. No new application fix for FINAL-R02.

Production-built Free queues and Free inline launched locally. Admin setup, demo denial, forged-origin denial, setup lock, private repository creation and PAT auth pass. In both variants: actual v2 clone/first push and remote ref equality, independent v2 clone/fetch, branch/tag operations, web commit and exact content, revoked PAT denial observed. Concurrent pushes exits [0,1]; this is limited contention evidence, not full lease proof because parallel helper still lacks losing error category and winner-ref assertion. Both legacy push and fetch controls fail. Paid variant not rerun here.

Real disposable repository create -> admin purge -> disappearance from authenticated repository list in both local variants: queue 202/queued=true, inline 200/queued=false. Worker categories show one repo-delete:start, d1-deleted, routes-deleted, do-cleared, end per variant, zero retry; inline-fallback marker only in inline lane. These are actual local task state-transition evidence, not external staging or complete queue retry/idempotence acceptance.

Browser Chrome 158.0.8127.88 binary SHA256 aea09d69ce7f24d5901f6bfb15dd44d0c856e793e0a498f8d8393ec7d2c308ec. Explicit /auth?next=%2Fadmin corrected first-run harness expectation (DEFAULT_POST_LOGIN_REDIRECT="/" in adminAuth.ts:28). 1440x900 and 390x844 form/login/layout controls and zero uncaught-runtime-exception observed. An additional browser-independent-failure record after all these controls persists, with no exact cause captured (possibly cleanup, unconfirmed). Do not call overall browser PASS or claim accessibility/keyboard or full console validation. Queue and Git continued independently. Raw stderr/logs not exported; only allowlisted categories and synthetic OIDs, no credentials.

### Dependency and fixture disposition

Fresh first-run audit 12 full findings (8 high, 4 moderate), runtime 0, npm ls exit 0; same prior failed investigated graph (CI 47207638631) remains rejected. No new improving exact safe graph established; no speculative graph resolution repeated, no lock/manifest dependency mutation. QA-F03 OPEN. Required fixture fail-closed marker and failed required invocation confirmed; original pair and independently verified SHA256 not available. Exact Drive filename search returned historical Markdown references only, prior backup audit recorded fixture absent, not a current exhaustive backup scan. CF-02 BLOCKED. No external staging, strong distributed auth, DNS/egress, recovery or environment reviewer verification; no new resources or architecture. User authorization remains required for external mutation.

### Immutable candidate, independent checks and publication

- First candidate a1a984115be19584fb03bbcc23d35ad73cfec806; archive [15778731314](https://github.com/vibtoolshq/Gitra/actions/runs/47213461834/artifacts/15778731314), 169310 bytes, SHA256 5d1b1466c72dbdef4e21eea71d8680cbde249eb118a15d7a2294cbb4a44b1b8d.
- Latest candidate aa1fb16b5a72a3448cbf729e8e8f1f314f28a5ea; 606 tracked blobs; base trigger eb7eef5b318f5f3ef25b449f37072cb9f46b405d / c84bf33873edb8af44dc70319591c4cee73d96d9. Archive [15779667068](https://github.com/vibtoolshq/Gitra/actions/runs/47214295009/artifacts/15779667068), 169859 bytes, SHA256 269e64cf143343a35f8cbbd194f5182b130eb0ca87506c8b471e8ddf0e7d341f. patch.diff SHA256 6dcb710706771d4d33d60dde3b5100021f5177ed4c0564e5451a3dec7518b083; candidate-index.txt SHA256 c87fa28ff5a4886465ba3e37af7cbc55165f1a164d394c2555297d982d1871d6. Harness blob 4ff1ef9c94fc81e4f5295ae9e35ccb7e50e64c0b.
- Both ZIP digest and CRC verified; both 6 manifest + 24 changed-blob SHA256 entries verified 30/30; all 24/24 exported blob Git object IDs matched respective indexes, including hidden workflow blob. Both trees independently reconstructed. First candidate to latest delta exactly workflow + harness. Latest candidate relative to trigger 24 paths (22 modified, 2 added) within original scope; 582/582 unchanged protected records independently compared to live trigger tree, SHA256 d234ca69db726559e73bf0a38ebd01e62b8097fe7dd1bc766859781732815494. No out-of-scope source edit.
- Preserve latest candidate and first diagnostic artifact. Reconstruct using exact latest trigger and patch; independently verify tree and then layer current docs-only continuation changes. No unqualified source published. This documentation commit changes only approved notes, no new CI trigger. Full repository formatter not rerun after evidence docs; required before final acceptance.

STEP 01 remains PARTIAL/BLOCKED because a proved protocol defect requires protected paths, QA-F03 and original fixture still open, browser wrapper failure and incomplete contention evidence. Do not start STEP 02. Do not request another approval for already authorized work; only exact necessary scope expansion and missing inputs. No production GO.

## STEP 01 consolidated continuation — 2026-12-03 UTC

**Feasible implementation and selected local runtime controls PASS; mandatory STEP 01 gate remains BLOCKED on QA-F03 and original fixture. STEP 02 NOT STARTED. Production NO-GO.**

User authorized the recorded 61 paths plus three conditional paths (maximum 64). Approved anchor db56ee1b35f04adb53b64ce2b224a77bda96372f / bc30d3744d2ba5c6ee3e20fa76a817c2493134ae, 604 blobs; prior candidate aa1fb16b5a72a3448cbf729e8e8f1f314f28a5ea recovered and verified. No new phase/branch/PR. Main remains a14fa71f3b9a603a4e79fd76b08d666ecbebf114; no unqualified application publication, merge, release, remote staging or personal PC/RDP build.

FINAL-R02 causal protocol fix implemented in isolated candidate and actual local Free queue/inline controls pass. CI [47218403893](https://github.com/vibtoolshq/Gitra/actions/runs/47218403893): typecheck PASS, 155 focused PASS (38 unit, 106 Worker, 11 Node; zero failed/skipped in those suites), browser form/login/layout at 1440x900 and 390x844, zero uncaught runtime exceptions and browser profile/process cleanup PASS, legacy v0/v1 discovery/clone/push, v0 fetch and correct ancestry and v2 preservation PASS. Overall FAILURE due to overly narrow race classifier and full audit/fixture gates. CI [47219215500](https://github.com/vibtoolshq/Gitra/actions/runs/47219215500) terminal SUCCESS on harness-only delta: two actual production-built Free queue/inline lanes, 80/80 recorded controls each, no failed rows; losing ref-conflict, exact winner ref, fsck --strict, recovery push, v1 fetch advancement, branch/tag operations, web commit exact content, PAT revocation/denial, real queue/inline repository deletion all observed. Source and counted test blobs match previous 155-PASS candidate exactly. Browser intentionally not rerun in final runtime-only job; earlier successful browser bytes preserved. Historical 517 regression assertions preserved (F-17 corrected to actual wire semantics, added one discovery test; no full fresh regression count asserted).

Latest immutable candidate 17caa96e44eeae81589a74328edfa295c6b40ab9, 606 tracked blobs, artifact [15780500992](https://github.com/vibtoolshq/Gitra/actions/runs/47219215500/artifacts/15780500992), ZIP SHA256 dc227a747d62ca297ce84bd950ebb94aae32713bcb531140e4e74426e97cf132, 187337 bytes. Latest candidate base trigger cb8664242c902f9fdc8690191e9bb6f008ff7187 / 7d83390012a3272658c974b510c1b5ac6c330009. 29 paths changed vs trigger (27 M, 2 A); 577/577 protected mode/blob/path records independently verified; no out-of-scope changes. Full audit remains 12 (8 high/4 moderate), runtime-only 0, npm ls PASS. Original required fixture missing/unverified, gate FAIL closed; exact Drive filename filter returned zero files. No safe new dependency graph or explicit independent risk acceptance. Step 02 remains unauthorized; no extra phase or repeated approval for in-scope code.

### Terminal CI records

- Run 47218188261 (22:31:05–22:31:28 UTC, attempt 1): one hosted job, FAIL at recovery guard. Agent error: HEAD^^{tree} addressed the wrong ancestor tree; source patch not executed, no artifact, no runtime or full CI. Corrected explicit HEAD~N^{tree} and parent-chain guard. Two pre-push payload generation attempts also rejected locally (template interpolation and >19500 character payload); no remote write or CI for those.
- Run 47218403893 (22:32:19–22:34:42 UTC, attempt 1): one hosted job, FAILURE. Exact previous candidate restored, source patch and formatting succeeded, actual builds/runtime controls and typecheck/155 focused tests executed; final mandatory fixture failed and full audit exit 1, race classifier expected ref-conflict but observed generic remote-rejected. Export success. Candidate cc83f6148f8d8f9ea805712edf504ed0302f14e4, artifact 15781790308, 211286 bytes, SHA256 8b186f2d43990760e3bba74be5708885f9edb34b577dd8305863898b9cb37ec1. Patch SHA256 364b729abdd41d3f60e2463c1d4d59a0b60e57f1f833825e7a1c25e9eae05e4b; index SHA256 fb6e1f4452ef920b6eaf712897d6d1d7de5ea26b8fe68673989ae34c143fa269.
- Run 47219215500 (22:36:59–22:37:52 UTC, attempt 1): one hosted job, SUCCESS, all steps including two runtime lanes/export PASS. Recovered cc83 tree and applied only harness plus workflow delta; no redundant focused/full regression or audit run. 160 successful runtime records (80 each) including observational snapshot rows, not 160 standalone tests. No new mandatory dependency/fixture acceptance in this run; previous failure disposition remains.

### Causal patch and scope

Six necessary files, no shared ACK helper change: src/worker/git/core/protocol.ts (Git-Protocol v0/v1/v2 response and HEAD/symref/refs/peeled tags, Vary, limiter and failure 503), src/worker/routes/git.ts (explicit requested protocol for discovery, legacy request routing), src/worker/git/operations/uploadStream/index.ts (stateless ACK/NAK framing, side-band-64k when negotiated, raw PACK stream otherwise; keep v2 framing and existing shared planner/limiter), test/info-refs.worker.test.ts (explicit v2 headers, new v0/v1 real ref assertions), test/fetch-streaming.worker.test.ts (F-17 correct ACK + sideband PACK and raw PACK, existing malformed negative preserved), test/scripts/final-production-acceptance.mjs (ancestry and v1/v0 advance, browser lifecycle diagnostics, bounded stderr classification and race recovery). Shared src/worker/git/operations/fetch/protocol.ts unchanged. No receive lease/transaction/cache authority/auth architecture/schema/UI change. The legacy small side-band capability is not advertised; unnegotiated side-band is rejected rather than sending incorrect 64k framing. General legacy edge cases and all Paid variants remain full acceptance coverage.

Actual previous red: both local configurations legacy ls-remote empty despite v2 ref, clone HEAD null, orphan commit rejected. Green: actual v0 and v1 clones reflect previous remote head, commit parent equals old remote head, push exit 0, v0 advancing fetch and fast-forward, v2 subsequent operations succeed. Final race: queue loser status 1/category ref-conflict and winner status 0; inline opposite order, both exactly one winner, server marker receive:ref-conflict=1 each, no lease mismatch/unpack or cleanup failure, winner-ref and fresh fetch match; fsck --strict and subsequent recovery push/ref and v1 fetch/ref PASS. Source validation.ts emits "stale old-oid" but previous classifier only matched "stale info"; exact reason classification added (not generic acceptance of all remote failures). Browser cleanup previously failed without reason; current browser wrapper has bounded filesystem cleanup retries and explicit profile/process checks, both PASS. Historical exact cleanup exception not captured, so do not retroactively claim exact original exception proven. No browser UI/source change.

### Independent artifact verification

Both new ZIP CRC and SHA256 independently verified, 35/35 manifest checksums each, 29/29 changed blobs per Git SHA1, exact 606-entry Git tree independently reconstructed. Final index compared to prior 155-PASS index: only .github/workflows/baseline-qa-01.yml and test/scripts/final-production-acceptance.mjs differ; other 604 entries identical. Final index and live trigger protected records digest SHA256 5ff72617a494f5f9c27a7aada7642993d8c1b4d712750031268b239a15f6d32b (577 entries). Final patch SHA256 22319b15991e3787f2c1294b914793b82c0934120d59a2b4770ea4dab88002a4; index SHA256 bff35dc4885c6dfe1c2218e8081414167ee97e0f53eba1de77f45bdbd22582e8. Package-lock exact original blob 212c487177955a835850dfc423fc3b1588b7766f. Artifact patch parent = latest trigger, not notes-only descendant; verify reconstructed tree before layering later documentation. All original and final source blobs remain immutable.

### Mandatory remaining inputs/decision (no known unresolved local causal implementation blocker)

QA-F03: fresh npm audit 12 rows (8 high, 4 moderate), runtime 0, peers 0 exit. Fresh exact latest registry metadata in 47218403893 artifact confirms @cloudflare/vite-plugin 1.72.0 (ws 8.22.0, wrangler 4.170.0, miniflare beta), @cloudflare/vitest-pool-workers 0.23.0 (zod 4.4.3, wrangler 4.124.0, miniflare alpha), wrangler 4.171.0, drizzle-kit 0.31.11 (legacy @esbuild-kit/esm-loader). Same direct graph already resolved and failed prior audit in 47207638631; no new safe graph, no speculative override/downgrade or redundant re-resolution. Fresh direct leaf metadata esbuild 0.28.2, sharp 0.35.6, ws 8.23.1, undici 8.14.0 does not prove compatibility with exact nested pins; cannot force override. Retain original lock. Future existing STEP 01 continuation only when a demonstrably compatible improving graph exists or independent documented explicit risk disposition is supplied; no unilateral waiver, production acceptance requires recorded security gate disposition.

CF-02: exact Drive filter on original pack-395a180893e59dad8ef9d7fa135ecd8b1b399bb1.pack and .idx returned zero files, previous backup search no pair. Required fixture actual execution failed (0 PASS, 1 failed, 2 filtered) with missing/unverified fixture marker. Owner must supply original pair and independent SHA256/provenance. No synthetic substitution. Verify exact expected path and hashes, index byte equality and subrequest budget on hosted runner. No binary commit. External staging, DNS/egress, distributed auth, recovery and independent review still STEP 02 requirements, not started.

Do not repeat full forensic discovery or run blind CI loops. When either missing input becomes available, continue same STEP 01 with existing 64 scope; qualify only affected dependency/fixture gate, preserve this application candidate and evidence. If a new verified dependency graph changes executable bytes, run necessary targeted tests and export new tree; no additional approval for in-scope remediation. Step 01 accepted only after mandatory disposition. Step 02 authorization separate, no production publication/merge/deploy.

## STEP 01 remaining mandatory gates — 2026-12-03 UTC

**QA-F03 OPEN; CF-02 BLOCKED; STEP 01 not accepted; STEP 02 not started; production NO-GO.**

New upstream-supported dependency investigation, not a retry of the old graph: Cloudflare officially renamed @cloudflare/vitest-pool-workers to @cloudflare/vitest-plugin on 2026-08-19. See https://developers.cloudflare.com/changelog/post/2026-08-19-vitest-plugin/ and https://developers.cloudflare.com/workers/testing/vitest-integration/migration-guides/migrate-to-vitest-plugin/ (updated 2026-11-18). Exact stable successor 1.10.3 supports Vitest ^4.1.0 || ^5.0.0 and uses zod 4.6.6, esbuild 0.28.2 and miniflare 5.20261201.0-beta. One scratch-only hosted lock resolution with exact @cloudflare/vitest-plugin 1.10.3, @cloudflare/vite-plugin 1.72.0, wrangler 4.171.0 and drizzle-kit 0.31.11 completed strict peer resolution exit 0, npm ls --package-lock-only exit 0, full audit exit 1 (8 findings: 4 high, 4 moderate), runtime audit exit 0 (0 findings). Previous exact candidate remains 12 findings (8 high, 4 moderate) as measured by CI 47218403893; the improvement belongs to the rejected scratch graph only. No installed-tool compatibility, build or test claim for the new graph. No promotion, override, downgrade, security waiver, or dependency/source change.

CI [47224665302](https://github.com/vibtoolshq/Gitra/actions/runs/47224665302), job 144675694795, terminal FAILURE at mandatory full audit, recovery, candidate parity and export PASS. Trigger 5d758cad44d2a78fcd5d8595541509244299e36b / f3c8adca2c2bf05c2177cdee1d49000353cb462d. Artifact [15784100465](https://github.com/vibtoolshq/Gitra/actions/runs/47224665302/artifacts/15784100465), 89166 bytes, ZIP SHA256 fddbbf1f4622035df8143639588c3276b573082c9ad524366994bf4424f215f0, independent CRC and 17/17 SHA256 manifest PASS. Exact previous candidate 17caa96e44eeae81589a74328edfa295c6b40ab9 recovered from 15780500992; independently reconstructed tree and 35/35 checksums matched. All 606/606 index entries byte-identical before and after probe, original application artifact unchanged. Historical 155 focused PASS / 160 runtime records preserved; no new application builds, runtime tests or fixture invocation.

CF-02: read-only check of all 27 canonical Actions artifact metadata rows (at inspection time) and source JILLU-Games/Gitra (zero Actions artifacts), no fixture/pack/backup-named or >30 MB artifact found. Original source main recursive tree has fixture test/script but no .pack/.idx. Previous Drive exact-name and backup checks remain negative; no newly recovered original pair, independent hashes or provenance. No synthetic substitution. Source GitHub repository unchanged. Artifact metadata screening does not establish absence in every historical external backup. No blind mandatory fixture test rerun with known missing input.

Existing 64-path approval preserved. No new branch/PR/main merge/release/deploy. No independent security risk disposition supplied (PR review list empty). Next continuation only for genuinely new secure graph evidence or separately authorized independent risk disposition and actual original fixture pair. Preserve exact candidate and do not repeat successful application qualification.

### Exact scratch graph blockers

472 lock packages including root. The eight npm audit package rows are:
- HIGH @cloudflare/vite-plugin@1.72.0 -> direct ws@8.22.0, nested wrangler@4.170.0 and miniflare@5.20261129.0-beta -> ws@8.21.0. ws advisory GHSA-37g9-w4hg-h9qr requires >=8.23.0. Four high package rows (vite-plugin, nested wrangler, nested miniflare, ws), not four distinct CVEs. New successor and root wrangler use miniflare 5.20261201.0-beta with ws 8.23.1; the older nested pins persist through Vite plugin.
- MODERATE drizzle-kit@0.31.11 -> @esbuild-kit/esm-loader@2.6.5 -> @esbuild-kit/core-utils@3.3.2 -> esbuild@0.18.20 (GHSA-67mh-4wv8-2f99); tsx@4.21.0 also constrains root esbuild to ~0.27.0, resolved 0.27.3 (GHSA-g7r4-m6w7-qqqr; fixed >=0.28.1). Four moderate rows (drizzle-kit, esm-loader, core-utils, esbuild). No forced override, no prerelease migration.
- Exact successor migration reference inventory: AGENTS.md, package.json, test/tsconfig.json, vitest.config.ts (notes/docs/lock excluded). test/tsconfig.json currently types @cloudflare/vitest-pool-workers/types, so a future official rename requires a one-path conditional scope amendment (65 max) if secure graph proven. AGENTS.md historical reference remains protected; evaluate documentation compatibility separately. Do not amend now just for rejected graph. Current 64 max remains unchanged.
- New graph should be qualified only when stable Vite plugin nested ws pins are fixed, drizzle-kit legacy loader removed and tsx's esbuild range supports patched version (or proven compatible supported alternative). Exact manifest/lock only then, followed by affected-subsystem hosted test/typecheck/build gates. No claim that these changes alone guarantee zero audit findings.

Evidence SHA256: probe-package.json 0778abd3a21b30ccc99f3c6b4aac8c117e1d89f2193fde9fb6c5d10e3fa39f00; probe-package-lock.json 39013d638480b5c1cfe5f6e6ebdc0f5ebb3b418c3222f275d3b34b80ef8e2aa8; probe-full.json 5904d4352b01fa95c430a150ecccd7917fb1461fa71a46ebb46c500965038bbc; probe-runtime.json 1de027bac62dc26c83ef84f3dd24b33c6dc0ad9e8449587ade9ec76ee1dcd8ba; candidate-index.txt bff35dc4885c6dfe1c2218e8081414167ee97e0f53eba1de77f45bdbd22582e8. Registry metadata integrity values, strict peer graph, audit JSON and manifest in artifact. Original application candidate ZIP dc227a747d62ca297ce84bd950ebb94aae32713bcb531140e4e74426e97cf132.

CF-02 exact prerequisite: original pack-395a180893e59dad8ef9d7fa135ecd8b1b399bb1.pack and .idx with owner-confirmed source and independently supplied SHA256 values. Deliver privately to isolated CI with explicit access, not committed binary. Required PACK_INDEXER_FIXTURE=1 invocation must produce real fixture:loaded/stats, byte-for-byte equality and subrequests <5000. No claim of new fixture evidence.
