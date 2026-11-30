# Gitra — current error-handling inventory and improvement plan

Evidence: source at `26edc1279cbdce194d146317faeb5f2edb6f4051`, historical [04 inventory](04-ERROR-HANDLING-INVENTORY.md), [fresh QA evidence](07-BASELINE-QA-01.md). Existing handling is source-present, not universal live proof. Selected current entrypoints reviewed; previous detailed historical inventory is preserved, not independently revalidated line by line.

| Boundary | Current handling / owner | Evidence and next action |
| --- | --- | --- |
| HTTP/SSR/API | src/worker/index.ts:370–454; notFound, wantsJsonErrorResponse, onError; src/client/server/error.ts:43–72 status, public message and escaped fallback | error-boundary.worker.test.ts, error-handling.test.ts present and passed as part of QA. PR-F01 raw JSON 5xx mismatch static; P04 controlled test + minimal fix |
| Auth/setup/session | src/worker/routes/authLogin.ts, src/worker/auth/session.ts, origin.ts, cookies.ts, pat.ts, rateLimit.ts:187–255 | Historical D1 batch, fail closed, CSRF, tagged validation, rate limit Retry-After; auth tests passed. Distributed limiter, credential redaction and real rotation P07; no claim global atomicity |
| Git HTTP / receive | src/worker/routes/git.ts; src/worker/git/commitFile.ts; src/worker/git/pack/indexer/resolve/errors.ts:3–25 | Historical protocol validation, lease 503, abort and cleanup; worker tests passed; real CLI transport P06. Preserve pkt-line/report-status, no generic JSON on intentional Git failures |
| Budget/cache/DO | src/worker/git/operations/limits.ts:11–69; src/worker/cache/cache.ts; src/worker/tasks/context.ts:22–56 | Preserve limiter/memo and typed RPC; CF-03 test evidence PASS; P01 fallback typing; P06 queue/no-queue |
| Vault/storage | src/worker/storage/crypto.ts:102–161, src/worker/storage/client.ts:260–317, src/worker/routes/adminStorage.ts:158,809,981,1009,1054,1157 | key_mismatch, timeout/network 504/502, 25 MiB, protected keys; test/admin-storage.worker.test.ts, storage-s3v4.node-test.ts. P04 redirect mock, P07 real external storage |
| Endpoint | src/shared/storage/accounts.ts:119–191 | Initial URL validation; redirect policy gap PR-F02; platform DNS behavior not proven; P04/P07 |
| Logs | src/worker/common/logger.ts:30–54 | structured context and extra fields; JSON.stringify. Review redaction/correlation with dummy values P04/P07; no secrets in logs, no unapproved global logger refactor |
| UI | src/client/components/ui/error-banner.tsx; existing toast/modals/SSR | Historical inline role=alert and toast; no restyle; P06 browser failures and accessibility observations |
| Deploy | scripts/cf-auto-deploy.mjs dry-run returns before real remote calls | dry-run and Node tests PASS; live provisioning rollback/recovery P07 separately approved |

## Proposed error-handling acceptance

- P04 PR-F01: generic unexpected non-debug 5xx JSON, retain expected 4xx messages/status/content-type and HTML escape fallback; synthetic marker not exposed, no test-only public endpoint.
- P04 PR-F02: mocked redirect/network/timeout cases fail safely; explicit redirect policy only after compatibility test; no cross-origin credentials. Keep typed diagnostic and bounded retry/timeout. If signed endpoint changes needed, require separate scope.
- P04 CF-04: ignore explicit local credential/capture paths, validate with dummy names.
- P06/P07: Git lease contention, queue failure, auth/CSRF negative paths, storage invalid endpoint and vault rotation, bounded analysis, external outage, restore failure and cleanup; only authorized isolated/staging data.
- Additional logger-wide redaction/alerting, distributed limiter and recovery behavior are audit targets, not proven bugs. Any proposed fix outside P04 exact paths requires separate approved patch. No blanket catch, arbitrary retry, unsafe cast or failure suppression.

See 09 forensic report for actual snippets and proposed diffs. Preserve historical inventory in 04.
