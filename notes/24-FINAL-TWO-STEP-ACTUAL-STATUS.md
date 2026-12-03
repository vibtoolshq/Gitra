# Gitra — actual working functionality and final acceptance ledger

> Planning and evidence only. This is the existing GITRA-FINAL-PRODUCTION-01, reorganized into exactly two final steps. No executable change, CI execution, release, external resource authorization, or production acceptance is conveyed by this document.

## Evidence status definitions

SOURCE PRESENT is not runtime proof. REGRESSION PASS refers to the isolated candidate only, LOCAL RUNTIME PASS means actual production-built local Worker control observed; STAGING PASS requires actual authorized infrastructure; PUBLISHED requires exact accepted Git tree. No application changes published during latest qualification. No live production acceptance.

## Current feature map

- Git Smart HTTP: real v2 clone, first push, legacy clone observed in all four local variants; second push configured v0 fails 4/4. Fetch after second push, concurrency/lease, branch/tag mutations not reached. Historical worker tests cover receive/fetch and cleanup. Overall runtime partial.
- Auth and security: actual local production auth render, setup, admin, locked setup, demo denied, forged forwarded-origin rejected, PAT create and pull-only push denial passed in four variants. Further RBAC/session lifecycle, revoke and distributed behavior require final gates. Existing 3 dedicated auth tests and broader Worker tests passed.
- Repository functionality: actual private repo creation with initialized README, private anonymous denial, first commit via Git observed. Repository updates/deletion, web file editor/commit, refs and tags require complete real acceptance. Existing implementation preserved; no new feature.
- DO/D1/R2/KV: source present, local production runtime built with configured bindings and operations above, Worker regression PASS. Real hosted Cloudflare data plane, quotas, recovery, consistency not proven.
- Free/Paid and queue/no-queue: two builds and four dry-runs PASS; four production-built local variants launched, but actual queue task execution and inline parity not proven.
- SSR/React, existing UI, PWA and client islands: source/build/regression evidence; actual browser desktop/mobile interaction, accessibility, console and responsiveness not reached. UI/UX frozen.
- Admin storage workspace / S3v4 / vault: source and Worker tests PASS, candidate mocked endpoint validation, TLS denial, redirect and bounded XML protections. External S3/R2 networking, DNS/egress and rotation/restore unverified.
- Deploy automation: source and mock order/four dry-run PASS, candidate environment/concurrency change prepared. Actual resource provisioning, migration, deployment/recovery, rollback plus data restore not executed.
- Large pack indexing: synthetic fixture and confinement PASS; original 42 MiB fixture required test FAIL closed (missing/unverified). Actual bytes/index budget not proven.
- Security dependencies: runtime-only 0 reported; full 12 (8 high, 4 moderate), alternate exact candidate graph still 12, no graph publication; QA-F03 OPEN.
- Application fixes from FINAL-F01–F10: candidate-only regression verified where listed in note 20; F05/F10 distributed/external and F03 recovery qualification incomplete. No release/deployment.

## Numerical ledger

Historical accepted CI: 507 normal PASS. Latest isolated candidate: 517 normal PASS, 1 mandatory fixture failure in separate invocation, four runtime failure lanes, full dependency failure, final gate failure. Static format/typecheck, Free/Paid builds, four dry-runs PASS. 26 changed paths within existing 38; 573 protected blobs independently matched. Current branch 597 tracked blobs before planning commit, not 599 candidate blobs.

## Update record after each step

Step 01: record exact source changes, actual bug root cause, focused tests, preserved features, verified candidate and remaining dependencies/fixture/staging gates. Step 02: record each actual working runtime operation, queue evidence, browser proof and actual staging/rollback, exact qualified tree and publication decision. Preserve historical feature claims separately. No new feature added by this planning pass. Step 01/02 accepted 0/2; production NO-GO.

## Step 01 terminal update — 2026-12-03

STEP 01 PARTIAL / BLOCKED — 2026-12-03 UTC. No application candidate published; STEP 02 NOT STARTED; production NO-GO. This is a continuation of the existing approved two-step sequence, not another phase.

CI 47213461834 and 47214295009 terminal FAILURE. Exact candidate aa1fb16b5a72a3448cbf729e8e8f1f314f28a5ea exported, 606 tracked blobs, 24 changed paths vs trigger, 582 protected records verified. 132 focused tests PASS (38 unit, 83 Worker, 11 Node); historical 517 tests preserved, not rerun in this step. Actual Free queue/inline repo deletion and v2 follow-on Git/PAT/web commit controls observed; desktop/mobile login/layout and zero uncaught exceptions observed but browser wrapper failure remains. Legacy discovery missing refs creates parentless clone; ref-conflict is expected second-push rejection. Exact fix requires protected shared upload-stream handler and F-17 test (plus shared ACK helper if necessary), not a speculative receive lease edit. Full audit 12 / runtime 0, original fixture fail closed, external staging and global auth/storage/recovery open. See note 22 terminal detail, note 20 RCA, note 21 exact conditional scope amendment, note 25 artifact/source proof. No new phase.
