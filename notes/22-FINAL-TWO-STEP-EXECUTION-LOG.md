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
