# Gitra — P04 error, storage security and repository hygiene

Status: APPROVED / IN PROGRESS (2026-12-01). Not accepted. Production NO-GO.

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
