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
- Unit: npm run test (16 files); Node: lockfile tsx --test test/*.node-test.ts (7).
- Auth: npm run test:auth (1 file).
- Worker: all 60 general files sorted by C locale in 3 batches of 20, exclude exact auth and fixture paths.
- Synthetic fixture: existing named multi-object pack assertion; separate process. Real fixture only with separately verified approved pack/idx provenance; absent in tracked baseline, mark BLOCKED_MISSING_FIXTURE and CF-02 OPEN, never count early return as PASS.
- Credential-free cf:auto-deploy -- --dry-run only; dry-run source returns before provisioning. No real deployment.

Historical reported counts (93 unit, 43 Node, 3 auth) are comparison only. Do not infer Worker totals. All mandatory gates must pass for CORE_PASS; full PASS additionally requires real fixture validation. Failure => FAILED; access/runner prevents execution => BLOCKED. Stop on baseline drift/unsafe scope; preserve failures, no fixes. Independent jobs may finish the single authorized run. Production NO-GO regardless.

## Evidence

Preflight baseline verified. Tests NOT RUN. CI run ID not yet available. CF-01/02/03 remain open. CF-04/06 deferred outside scope. Record terminal evidence here without triggering another run. Sync verified phase evidence to existing Gitra Drive memory with read-back. No main merge before separate acceptance.
