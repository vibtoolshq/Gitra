# Gitra — production forensic findings and patch references

Evidence anchor: pre-plan candidate `26edc1279cbdce194d146317faeb5f2edb6f4051` (all application paths unchanged from main). See [freeze](08-PRODUCTION-BASELINE-FREEZE.md), [roadmap](10-PRODUCTION-PHASE-ROADMAP.md). Status labels: REPRODUCED (fresh CI), STATIC (code observation), QUALIFICATION GAP (not proven defect), HISTORICAL (not reopened). No patch applied.

| ID | Priority / class | Evidence | Phase |
| --- | --- | --- | --- |
| QA-F02 | P0 REPRODUCED | TS2322 fallback ExecutionContext | P01 |
| QA-F01 | P0 REPRODUCED | 23 exact Prettier warnings | P01 |
| CF-01 | P0 QUALIFICATION GAP | first CI exists, full gate failed | P01 then P08 |
| QA-F03 | P1 OBSERVED aggregate | npm ci 19 (13 high, 6 moderate); reachability unknown | P02 audit, P03 conditional remediation |
| PR-F01 | P1 STATIC | JSON global error branch returns raw error before SSR masking | P04 |
| PR-F02 | P1 STATIC | storage outbound fetch has no explicit redirect policy | P04 |
| CF-04 | P2 STATIC | ignore hygiene gap | P04 |
| CF-02 | P0 BLOCKED | real fixture missing; synthetic passed | P05 |
| CF-03 | PASS for tested SHA | 60/60 general Worker, auth separate | preserve/requalify P01/P08 |
| CF-06 | P0 release QUALIFICATION GAP | real Git/tier/queue/storage/security/recovery/deploy not accepted | P06–P08 |
| CF-07 | constraint | 25 MiB, bounded analysis, protected do/ operations | preserve P04/P06/P07 |
| CF-05 | docs alignment done, residual review deferred | do not reopen without reproduction | preserve |

## QA-F02 — exact evidence and proposed patch

[Static job](https://github.com/vibtoolshq/Gitra/actions/runs/46448511542/job/141952462798), 15:18:00 UTC, exit 2:
```text
src/worker/git/pack/indexer/resolve/index.ts(659,7): error TS2322
Object literal may only specify known properties, and 'mapVirtualHost' does not exist in type 'ExecutionContext<unknown>'.
```
Source: [src/worker/git/pack/indexer/resolve/index.ts](https://github.com/vibtoolshq/Gitra/blob/26edc1279cbdce194d146317faeb5f2edb6f4051/src/worker/git/pack/indexer/resolve/index.ts) lines 646–681, ensureResolveCacheContext; [src/worker/cache/cache.ts](https://github.com/vibtoolshq/Gitra/blob/26edc1279cbdce194d146317faeb5f2edb6f4051/src/worker/cache/cache.ts) lines 58–60 declares ctx: ExecutionContext. `package.json` typecheck runs Wrangler types using .dev.vars.example then tsc; generated worker-configuration.d.ts is ignored, not tracked. Proposed minimal deletion only after inspecting generated interface on approved CI (see P01 patch plan). Keep caller memo, limiter, activeCatalog and existing typed fields; no broad cast/ts-ignore. If other required fields differ, STOP and report rather than guessing.

## QA-F01 — exact formatting evidence

Same job at 15:17:48 UTC: Prettier exit 1, "Code style issues found in 23 files." 22 pre-existing paths plus QA scope note created in this conversation. Full exact list is in [P01 patch plan](14-PHASE-01-EXACT-PATCH-PLAN.md); no style defects invented beyond logs. New planning docs have not been formatted by a runner; explicitly allow only these seven new docs for formatting if needed. No global --write.

## QA-F03 — dependency audit

npm ci: 146 packages added, 147 audited in unit-node job; aggregate 19 vulnerabilities (13 high, 6 moderate). No advisory IDs or dependency roots established, no exploit or runtime counts inferred. P02 produces full and --omit=dev JSON audit, advisory chains, exact installed versions and reachability; P03 only after user approves concrete version/path patch. Never npm audit fix --force. No dependency mutation now.

## PR-F01 — public JSON error policy inconsistency

[src/worker/index.ts](https://github.com/vibtoolshq/Gitra/blob/26edc1279cbdce194d146317faeb5f2edb6f4051/src/worker/index.ts) lines 413–435, exact current excerpt:
```ts
if (wantsJsonErrorResponse(c)) {
  return json({ error: message || "Internal Server Error" }, status, {
    "Content-Type": "application/json; charset=utf-8",
  });
}

const debug = String(c.env.LOG_LEVEL || "").toLowerCase() === "debug";
```
The HTML branch masks non-debug 5xx, JSON branch uses raw error. [src/client/server/error.ts](https://github.com/vibtoolshq/Gitra/blob/26edc1279cbdce194d146317faeb5f2edb6f4051/src/client/server/error.ts) lines 59–63 has resolvePublicErrorMessage (allows explicit HttpError.expose). Static inconsistency, not proof of actual leaked secrets. Proposed P04 narrow policy: non-debug unexpected 5xx return generic JSON message while preserving status/header, expected 4xx and existing Git response framing; explicit safe exposed errors must be reviewed before altering compatibility.
```ts
// Proposed, NOT applied; evaluate explicit HttpError exposure contract first.
const debug = String(c.env.LOG_LEVEL || "").toLowerCase() === "debug";
if (wantsJsonErrorResponse(c)) {
  const publicJsonMessage =
    status >= 500 && !debug ? "Internal Server Error" : message;
  return json({ error: publicJsonMessage || "Internal Server Error" }, status, {
    "Content-Type": "application/json; charset=utf-8",
  });
}
```
Move existing debug declaration (do not duplicate). Tests: error-handling.test.ts and error-boundary.worker.test.ts; use controlled synthetic error, no production test route. If harness cannot reach boundary without new runtime hooks, STOP for narrower test plan. Review logging redaction separately: logger.ts:30–54 serializes supplied extra fields; presence is not evidence of secret logging.

## PR-F02 — outbound redirect boundary

[src/worker/storage/client.ts](https://github.com/vibtoolshq/Gitra/blob/26edc1279cbdce194d146317faeb5f2edb6f4051/src/worker/storage/client.ts) lines 266–299 uses injected fetchImpl or fetch and signed outbound headers, bounded timeout. Exact current fragment:
```ts
fetchFn(options.url.toString(), {
  method: options.method,
  headers: outboundHeaders,
  body: bodyInit,
  signal: AbortSignal.timeout(timeoutMs),
})
```
[src/shared/storage/accounts.ts](https://github.com/vibtoolshq/Gitra/blob/26edc1279cbdce194d146317faeb5f2edb6f4051/src/shared/storage/accounts.ts) lines 119–191 validates initial URL/host and rejects private/metadata hosts and embedded credentials. No explicit redirect policy at outbound call site. Cloudflare runtime redirect behavior and credential forwarding are not established here. P04 first reproduce with injected/mock fetch only; proposed one-line hardening if compatible:
```diff
+        redirect: "manual",
         signal: AbortSignal.timeout(timeoutMs),
```
Verify all 3xx fail safely or are explicitly permitted/revalidated by approved design; never follow untrusted target or forward signed headers across origin. Do not silently break valid S3 region endpoints; report migration/compatibility needs. DNS rebinding/distributed SSRF remains separate platform qualification, no live probing without authorization. No attack simulation against external services.

## CF-04 / CF-02

[.gitignore](https://github.com/vibtoolshq/Gitra/blob/26edc1279cbdce194d146317faeb5f2edb6f4051/.gitignore) currently ignores .dev.vars and .env.deploy*, not explicit root .env or .playwright-cli/. Proposed:
```gitignore
/.env
/.playwright-cli/
```
Preserve example files; use git check-ignore with synthetic paths, no real secrets read. Separate .env.* policy requires explicit scope.

[test/pack-indexer-fixture.worker.test.ts](https://github.com/vibtoolshq/Gitra/blob/26edc1279cbdce194d146317faeb5f2edb6f4051/test/pack-indexer-fixture.worker.test.ts) lines 118–129 returns early if flag or files absent. Real test has byte comparison and fixture:stats around lines 190–210. Exact names pack-395a180893e59dad8ef9d7fa135ecd8b1b399bb1.pack/.idx under uncommitted-fixture/. Synthetic PASS; real skipped by filter. P05 requires authorized provenance, checksums and actual assertions; no fixture fabrication or commit. Missing remains BLOCKED.

## Release evidence boundaries

P06 isolated browser/real Git/Free-Paid/queue matrix, P07 approved disposable staging external storage/backup-restore/security, P08 final release acceptance. No new confirmed defect inferred from an unrun test. Historical fixes stay historical until regression evidence. All code examples proposed only, not validated patches. No full security audit, fresh install or live probes in this planning operation.
