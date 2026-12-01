# Gitra — P04 error, storage security and repository hygiene

Status: SCOPE AMENDMENT APPROVED / qualification pending (2026-12-01). Prior failure retained. Production NO-GO.

## Scope Lock

Baseline `12bbdd194e86d4e42c64789efb77e86164327305`, tree `ba1d29937e835607f45aae09ae5b06bddd58496b`; branch `qa/baseline-qa-01`, draft PR #1, frozen main `a14fa71f3b9a603a4e79fd76b08d666ecbebf114`. Live ref, Git commit tree, draft PR and qualification comparison verified; only four Markdown paths differ from P03 qualified commit `4fe643215ebecb9a533ec40c80ce89bd3b489de3`. Accepted run 46487519827 (7/7, 500 PASS, 1 real fixture SKIP). QA-F03 OPEN (12 development-only deferred findings), CF-02 BLOCKED.

Exactly 12 allowed paths:

- `src/worker/index.ts`
- `src/worker/storage/client.ts`
- `.gitignore`
- `test/error-handling.test.ts`
- `test/error-boundary.worker.test.ts`
- `test/admin-storage.worker.test.ts`
- `notes/12-PRODUCTION-ERROR-HANDLING-INVENTORY.md`
- `notes/17-P04-ERROR-SECURITY-QUALIFICATION.md`
- `notes/10-PRODUCTION-PHASE-ROADMAP.md`
- `notes/11-PRODUCTION-PHASE-EXECUTION-LOG.md`
- `notes/13-PRODUCTION-ACTUAL-STATUS.md`
- `.github/workflows/baseline-qa-01.yml`

All other paths read-only. PR-F01 controlled unexpected non-debug JSON 5xx masking; retain expected 4xx, explicit safe exposure, HTML and Git framing. PR-F02 injected/mock fetch only, no real outbound credentials/requests; preserve signing, network/timeout, budget, R2 and protected objects. CF-04 exact root `/.env` and `/.playwright-cli/`, preserve examples. No new runtime test endpoint/hook, dependency, schema, UI, global logger or unrelated changes. Reproduce before patch in isolated runner, assert negative controls and regressions, one focused hosted run; read-only runner token, publish only qualified derived tree. Locked install, format/typecheck/build/dry-run, 500 old tests plus counted additions, fixture SKIP, protected parity. Stop on unreachable seam, drift or mandatory failure; sanitized RCA. No PC/RDP builds, new branch/PR, rerun, merge, deploy or P05.

## P04 terminal forensic evidence — 2026-12-01

**Latest P04 disposition (2026-12-01): FAILED / NOT ACCEPTED.** Controlled baseline reproduction of PR-F01 and PR-F02 passed; CF-04 candidate hygiene check passed. Mandatory full format check failed on protected note 16; no P04 source/test/hygiene patch published. P01–P03 dispositions preserved, 3/8 deliverables complete. QA-F03 OPEN, CF-02 BLOCKED, production NO-GO. P04 continuation requires separately approved recovery; no P05.

- Approved baseline `12bbdd194e86d4e42c64789efb77e86164327305` / `ba1d29937e835607f45aae09ae5b06bddd58496b`; Scope Lock `41cc65a32b3a1ade0eac3bd495a22888ce20f8d6` / `93a8942a254574b748f9691068c8e97900c8ec6c`; trigger `b86eea8a65877bd50e61e2ff7b239715482d4ad0` / `206daa0777e2eeafc3e576ffcd3c8aaa2ace67c0`. Existing draft PR #1, branch qa/baseline-qa-01. Frozen main `a14fa71f3b9a603a4e79fd76b08d666ecbebf114` unchanged. Manifest `0856e6572314f66bbcbe8db68a4228ae2366c565`, lock `212c487177955a835850dfc423fc3b1588b7766f` unchanged. Starting baseline 595 tracked blobs; trigger 596 (new Scope Lock), only workflow and scope note changed. No protected-source changes.
- [Run 46611765942](https://github.com/vibtoolshq/Gitra/actions/runs/46611765942), attempt 1, completed FAILURE at 08:58:20 UTC / 14:58:20 Asia/Dhaka. Prepare [142518532406](https://github.com/vibtoolshq/Gitra/actions/runs/46611765942/job/142518532406) FAILED; dependent matrix placeholder 142518959640 SKIPPED (six lanes never materialized). Exactly one new run, ten total at terminal read. Ubuntu 24.04, Node 22.22.0, isolated verified npm 11.12.1; npm ci 145 packages PASS.
- PR-F01: existing Worker entrypoint with failing synthetic D1 binding, no new test endpoint/hook. Negative control failed on intended assertion: P04_JSON_MASK expected P04_SYNTHETIC_MARKER to be Internal Server Error (test/error-boundary.worker.test.ts:229:41). One selected assertion failed; 0 passed, 7 pending from test filtering. This reproduces unexpected JSON message exposure with synthetic data only; no live secret leak claim.
- PR-F02: injected fetch, dummy signing inputs, no real storage/network requests. P04_REDIRECT_REJECT expected true to be false (test/admin-storage.worker.test.ts:619:46). One selected assertion failed; 0 passed, 6 pending from test filtering. This confirms missing manual policy under the mock's modeled follow behavior, not live platform SSRF or actual cross-origin credential forwarding. No new runtime hook.
- CF-04: baseline dummy .env and .playwright-cli/dummy.txt not ignored; candidate exact root rules matched at lines 4/5, example and nested synthetic paths stayed unignored. P04_HYGIENE_PASS logged. Candidate-only check, rules not published.
- Conditional source edits and seven new tests were applied only in disposable runner after both reproductions. Proposed JSON change reuses existing resolvePublicErrorMessage to preserve explicit safe exposure, debug, 4xx and status; storage change manual redirect + generic 502 upstream-redirect and response-body cancellation. Candidate behavior is NOT green-qualified. Six new Worker tests + one unit test prepared; no new test PASS asserted; all existing 500 regression tests NOT RUN under P04. The 500 PASS / 1 fixture SKIP record belongs only to accepted P03 run 46487519827.
- **RCA P04-R01:** mandatory npm run format:check exited 1 at 08:58:17 UTC. Sole warning notes/16-P03-DEPENDENCY-REMEDIATION.md. This file is outside the exact 12-path P04 write scope; its blob `62dd774ec3cb9c2becc747ea12fdb1cbec94a9e4` is identical at approved baseline and trigger, different from previously qualified P03 blob `f9dd25685443a381a548331490e80b2d52bf8b83`. Inherited evidence-document formatting drift after P03 qualification, not demonstrated executable regression. Agent previously published P03 closeout documentation without fresh formatter qualification; current strict gate correctly detected it. Do not weaken format gate or edit note 16 without approval. Formatting of in-scope candidates ran; final staging/scope, derived tree, export and qualification lanes NOT RUN.
- Artifact [15467862875](https://github.com/vibtoolshq/Gitra/actions/runs/46611765942/artifacts/15467862875), 2163 bytes, SHA-256 `4d6abdd6e3911986ad546f16caae1fb272068406c1ab6a13dae32765104ea1cb`: downloaded archive byte hash independently matched GitHub digest. Contains exactly red-json.json and red-redirect.json; both parsed to verify the expected failing assertion and count. No patch.diff/tree.txt or candidate blob export; no accepted derived tree.
- STOP: preserve P03 accepted qualification `4fe643215ebecb9a533ec40c80ce89bd3b489de3` / `07aaff5103fac1a90c2fc22d2fe84184a3187840`. No P04 executable publication, dependency change, new CI, rerun, PC/RDP build, merge, deploy, P05 or production waiver. Next proposed decision (not approved): explicitly extend scope by one formatting-only path note 16, preserve semantic Markdown content, retain prior red evidence and qualify the existing targeted candidate with one fresh approved isolated run. Do not start automatically. Preserve full format gate.


## Approved P04 scope amendment — 2026-12-01

User approved existing P04 continuation at `8ce1639ffe6675b65ae39e57de8cb7e4c18eff06` / `c7a37cf8f9a242585a9f400d26c9e8bd3c19a39a`. Exact original 12 paths remain authorized, plus **only** `notes/16-P03-DEPENDENCY-REMEDIATION.md` for locked Prettier formatting (13 maximum). Preserve historical text, evidence, Markdown meaning and all protected blobs. Verified complete recursive tree comparison against accepted P03 tree: 596 current tracked entries, 595 accepted, only 7 note/workflow deltas; main and existing draft PR unchanged. Preserve previous run 46611765942 and verified red artifact 15467862875, SHA-256 `4d6abdd6e3911986ad546f16caae1fb272068406c1ab6a13dae32765104ea1cb`. Reuse exact existing patch/test payload from previous workflow; no new feature or test scope. One fresh hosted run with full format gate, typecheck, Free build, credential-free dry-run, 500 existing + 7 new tests, real fixture SKIP/BLOCKED. Format note 16 using locked Prettier only; compare normalized Markdown AST before/after and idempotence; STOP on semantic drift or any mandatory failure. Publish exact qualified tree only after verification; no dependencies, main merge, deploy, RDP, repeated CI or P05. QA-F03 OPEN; production NO-GO.
