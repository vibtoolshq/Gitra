# GITRA-BASELINE-QA-01 — Scope lock and evidence

Status: APPROVED, execution pending. User authorization: current Gitra conversation, 2026-11-30.
Canonical: https://github.com/vibtoolshq/Gitra
Frozen main: `a14fa71f3b9a603a4e79fd76b08d666ecbebf114`
Frozen tree: `99aa57bf45ab39ee5666891423e75b7b7e24a67c`
Preflight: main only, 584 tracked blobs, 660 entries, zero Actions runs and open PRs; admin/push access verified. Candidate: `qa/baseline-qa-01`.

## Exact write scope

- `.github/workflows/baseline-qa-01.yml` — isolated QA workflow only.
- `notes/07-BASELINE-QA-01.md` — scope lock and actual evidence.

All other repository files read-only. This scope lock must precede workflow creation. One initial workflow run on candidate push changing the workflow path; no PR or notes-only trigger. One QA-only PR, no merge or direct main write. No source/test/config/dependency edits, timeout overrides, failure suppression, reruns, deploy, releases, real Cloudflare API calls or secrets, remote migration, RDP/PC install/build/test, historical repo changes or force pushes. Preserve runtime architecture, UI and security invariants. No production qualification claim.

## Validation contract

GitHub-hosted Ubuntu 24.04, pinned Node 22 patch satisfying locked engines (at least 22.12.0), official action pins, read-only contents permission, no persisted checkout credentials, no production environment. Check exact baseline ancestry and two added paths; use npm ci. Record actual versions, exact tested SHA/tree, exit codes, file and test counts, skips and terminal evidence. Independent jobs and fresh processes; no failure suppression.

- Static: format:check, typecheck, build.
- Unit: npm run test (16 files); Node: lockfile tsx --test test/\*.node-test.ts (7).
- Auth: npm run test:auth (1 file).
- Worker: all 60 general files sorted by C locale in 3 batches of 20, exclude exact auth and fixture paths.
- Synthetic fixture: existing named multi-object pack assertion; separate process. Real fixture only with separately verified approved pack/idx provenance; absent in tracked baseline, mark BLOCKED_MISSING_FIXTURE and CF-02 OPEN, never count early return as PASS.
- Credential-free cf:auto-deploy -- --dry-run only; dry-run source returns before provisioning. No real deployment.

Historical reported counts (93 unit, 43 Node, 3 auth) are comparison only. Do not infer Worker totals. All mandatory gates must pass for CORE_PASS; full PASS additionally requires real fixture validation. Failure => FAILED; access/runner prevents execution => BLOCKED. Stop on baseline drift/unsafe scope; preserve failures, no fixes. Independent jobs may finish the single authorized run. Production NO-GO regardless.

## Evidence

Preflight baseline verified. Tests NOT RUN. CI run ID not yet available. CF-01/02/03 remain open. CF-04/06 deferred outside scope. Record terminal evidence here without triggering another run. Sync verified phase evidence to existing Gitra Drive memory with read-back. No main merge before separate acceptance.

## Terminal qualification evidence — 2026-11-30

**BASELINE_QA_FAILED.** Run [46448511542](https://github.com/vibtoolshq/Gitra/actions/runs/46448511542), push, attempt 1, terminal failure at 15:19:13 UTC (21:19:13 Asia/Dhaka). Tested commit `f97d3d131af1ed674ae56c4c3a304382ae24e5a7`; tested tree `0b90c6d82604080ba7dcce7832341a6a40aa2146`. Identity job verified 586 tracked paths, exact parent chain, only two additions, clean checkout. Main remains frozen. Runner Ubuntu 24.04, Node v22.22.0; official checkout v4.2.2 and setup-node v4.4.0 pinned by SHA. All six qualification lanes installed via npm ci, no tracked mutations reported. No second run or rerun.

| Job       | ID           | Result |
| --------- | ------------ | ------ |
| identity  | 141952291711 | PASS   |
| static    | 141952462798 | FAIL   |
| unit-node | 141952463041 | PASS   |
| auth      | 141952462898 | PASS   |
| worker-a  | 141952462856 | PASS   |
| worker-b  | 141952462854 | PASS   |
| worker-c  | 141952462807 | PASS   |

| Gate    | Actual evidence                                                                 |
| ------- | ------------------------------------------------------------------------------- |
| G01/G02 | PASS, baseline identity and two-path diff                                       |
| G03     | PASS, all six npm ci installs                                                   |
| G04     | FAIL, Prettier exit 1, 23 files                                                 |
| G05     | FAIL, typecheck exit 2, TS2322                                                  |
| G06     | PASS, Free Vite build                                                           |
| G07     | PASS, 16/16 files, 93/93 unit tests                                             |
| G08     | PASS, 7 Node files, 43/43 tests, zero skipped                                   |
| G09     | PASS, 1/1 file, 3/3 auth tests                                                  |
| G10     | PASS, A 20 files/144 tests; B 20/92; C 20/124; total 60/60 files, 360/360 tests |
| G11     | PASS, 1 synthetic assertion, real case skipped by test-name filter              |
| G12     | BLOCKED_MISSING_FIXTURE, CF-02 OPEN; real byte comparison NOT RUN               |
| G13     | PASS, credential-free dry run completed cleanly                                 |
| G14     | PASS, original 584 paths unchanged; tracked mutation checks passed              |
| G15     | Terminal logs reviewed, evidence recorded here; PR and Drive handoff follow     |

Total 500 passed, 0 failed test assertions, 1 skipped real fixture case (not 501 PASS). 85 test files invoked across suites; 84 without the fixture file, fixture file has one passed and one skipped. CI fails independently on mandatory format and typecheck gates. Historical reports do not override this run.

### QA-F01 — formatting (OPEN)

Prettier exit 1, 23 paths: 22 from frozen baseline plus this newly authored scope note. No mass formatting or source edits performed. Exact list:

- notes/06-CANONICAL-BASELINE-FREEZE.md
- notes/07-BASELINE-QA-01.md (QA-owned)
- notes/STORAGE-FORENSIC-AUDIT-REPORT.md
- src/client/components/UserSettingsLayout.tsx
- src/client/islands/admin-settings.tsx
- src/client/islands/admin-storage/AccountFormModal.tsx
- src/client/islands/admin-storage/AccountsSection.tsx
- src/client/islands/admin-storage/AnalysisSection.tsx
- src/client/islands/owner-profile.tsx
- src/client/islands/repo-admin/useRepoAdminActions.ts
- src/client/islands/system-admin/RepositoriesSection.tsx
- src/shared/admin/panel.ts
- src/shared/branding.ts
- src/shared/slugs.ts
- src/shared/storage/accounts.ts
- src/worker/auth/pat.ts
- src/worker/auth/session.ts
- src/worker/db/d1/dal/tokens.ts
- src/worker/git/commitFile.ts
- src/worker/routes/adminStorage.ts
- src/worker/routes/git.ts
- src/worker/routes/hono.ts
- src/worker/storage/crypto.ts

### QA-F02 — generated Cloudflare context type mismatch (OPEN)

`src/worker/git/pack/indexer/resolve/index.ts:659`, TS2322, fallback object in ensureResolveCacheContext: property mapVirtualHost does not exist in generated ExecutionContext<unknown>. Typecheck exited 2. Source inspection confirms fallback includes mapVirtualHost. Root-cause compatibility investigation and minimal typed fix require separately approved scope. No casts or suppression added.

### QA-F03 — incidental dependency audit (OPEN)

npm ci logs report 19 vulnerabilities (6 moderate, 13 high), 146 packages added/147 audited in observed unit-node lane. This is aggregate install-time audit evidence, not a full runtime-only advisory analysis or exploit proof. No dependency changes. Separate read-only advisory classification and approved remediation required.

## Disposition

CF-01 initial CI established, full qualification FAILED; CF-03 split/batched worker qualification PASS for this exact tested candidate; CF-02 remains blocked. CF-04 and CF-06 deferred, production NO-GO. No additional CI, source edits, RDP operations, Cloudflare deployment or main merge. Candidate evidence-only update is not the tested SHA; compare workflow blob and all application paths to the tested commit. Open one draft QA-only PR for review, not merge. Recommended next action: approval of a focused remediation plan for QA-F01/F02, dependency audit triage separately, fixture provenance separately. Keep this run as historical fresh evidence.
