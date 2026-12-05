# Gitra — P01 exact patch specification and Scope Lock

Status: ACCEPTED for P01 mandatory qualification; the original scope and proposed patches below are historical. Goal: close QA-F01/F02, requalify unchanged functionality, not full release. Start from published planning commit (verify exact parent `26edc1279cbdce194d146317faeb5f2edb6f4051` and seven added Markdown paths); main `a14fa71f3b9a603a4e79fd76b08d666ecbebf114`, PR #1 draft, run 46448511542 preserved. No new branch/PR or merge. Fresh preflight before approval/execution.

## Exact code patch target

[src/worker/git/pack/indexer/resolve/index.ts](https://github.com/vibtoolshq/Gitra/blob/26edc1279cbdce194d146317faeb5f2edb6f4051/src/worker/git/pack/indexer/resolve/index.ts) lines 646–681; ensureResolveCacheContext. Current fallback:

```ts
const resolvedCacheCtx: CacheContext = cacheCtx ?? {
  req: new Request("http://localhost"),
  ctx: {
    waitUntil() {},
    passThroughOnException() {},
    props: undefined,
    exports: {} as Cloudflare.Exports,
    mapVirtualHost() {
      return "";
    },
    tracing: {} as Tracing,
    abort() {},
  },
  memo: {},
};
```

CI TS2322 at line 659 proves mapVirtualHost incompatible with generated ExecutionContext. `src/worker/cache/cache.ts:58–60` defines ctx: ExecutionContext. In approved disposable runner regenerate types via `npm run types:generate` and inspect interface; verify no call site relies on unsupported fallback member. Proposed minimal patch:

```diff
@@ ensureResolveCacheContext fallback ctx
-      mapVirtualHost() {
-        return "";
-      },
       tracing: {} as Tracing,
       abort() {},
```

Only apply if generated contract confirms removal is sufficient; compiler may reveal subsequent excess/missing fields (not yet known). No speculative changes to tracing/abort, no any/unknown casts, ts-ignore, generated type edits, cacheCtx weakening or runtime contract changes. If further compatibility work needed, STOP and report exact compiler evidence. Preserve real caller context, shared limiter, memo, activeCatalog, delta resolution and streaming.

## Exact WRITE allowlist (32 distinct paths)

### A. Reported formatting (23 paths)

```text
notes/06-CANONICAL-BASELINE-FREEZE.md
notes/07-BASELINE-QA-01.md
notes/STORAGE-FORENSIC-AUDIT-REPORT.md
src/client/components/UserSettingsLayout.tsx
src/client/islands/admin-settings.tsx
src/client/islands/admin-storage/AccountFormModal.tsx
src/client/islands/admin-storage/AccountsSection.tsx
src/client/islands/admin-storage/AnalysisSection.tsx
src/client/islands/owner-profile.tsx
src/client/islands/repo-admin/useRepoAdminActions.ts
src/client/islands/system-admin/RepositoriesSection.tsx
src/shared/admin/panel.ts
src/shared/branding.ts
src/shared/slugs.ts
src/shared/storage/accounts.ts
src/worker/auth/pat.ts
src/worker/auth/session.ts
src/worker/db/d1/dal/tokens.ts
src/worker/git/commitFile.ts
src/worker/routes/adminStorage.ts
src/worker/routes/git.ts
src/worker/routes/hono.ts
src/worker/storage/crypto.ts
```

Use locked local Prettier against only these explicit paths, never npm run format / prettier --write .; compare each diff, TS/TSX changes formatting only (AST equivalence excluding formatting/comments, review comments and literals). Historical QA report remains intact except formatting. The new QA note is a known contributor to failure from our own prior phase. New planning docs are not yet verified; allow formatting only for these exact seven Markdown paths if check requires it.

### B. Planning documentation (7 paths; status only where relevant)

```text
notes/08-PRODUCTION-BASELINE-FREEZE.md
notes/09-PRODUCTION-FORENSIC-FINDINGS.md
notes/10-PRODUCTION-PHASE-ROADMAP.md
notes/11-PRODUCTION-PHASE-EXECUTION-LOG.md
notes/12-PRODUCTION-ERROR-HANDLING-INVENTORY.md
notes/13-PRODUCTION-ACTUAL-STATUS.md
notes/14-PHASE-01-EXACT-PATCH-PLAN.md
```

### C. Minimal typing patch (one path)

```text
src/worker/git/pack/indexer/resolve/index.ts
```

### D. CI workflow (one path)

```text
.github/workflows/baseline-qa-01.yml
```

All other paths read-only, including tests, package.json, package-lock.json, schemas/migrations, public, scripts, wrangler configs, existing deploy workflow, AGENTS.md. No new test files or timeout changes. No global formatting or unrelated source changes.

## Workflow identity recovery (required)

Current QA workflow assumes HEAD^ = initial scope commit 71ab10d... and HEAD^^ = main, exact two-file diff and 586 paths; those conditions intentionally fail on a later candidate. Do not rerun original workflow unchanged. New candidate qualification must explicitly pin the accepted planning parent, verify ancestry and exact cumulative diff from main against the prior two additions + seven planning docs + approved P01 paths (main-only original files may be modified only if in formatting/type allowlist). Verify actual diff from planning parent is subset of 32 allowed paths, reject deletions/renames and unexpected changes. Do not remove identity gate. Keep push trigger restricted to candidate and workflow path; publish source/doc patches first, workflow last for ONE authorized run; note-only commits do not trigger. Preserve runner ubuntu-24.04, Node 22.22.0, pinned actions, read-only token, no persisted credentials, no secrets, no timeout increases, same suite inventory, no failure suppression.

## Approved-execution sequence (after separate approval)

1. Verify planning freeze receipt and current ref, exact scope, CI count and PR. Append P01 lock to 11 ledger before code edits.
2. Review generated ExecutionContext in approved isolated environment and exact source use. No RDP/PC installation or builds. A runner-side preflight can record generated type proof; if the single run exposes more errors, report, do not rerun. If type proof cannot be obtained before writing, use the minimal conditional patch based on existing TS2322 and explicitly verify the assumption in that one run; do not claim it proven beforehand.
3. Format named paths only using lockfile Prettier. If no authorized execution environment for formatting before publication, do not hand-wave or use RDP; STOP for authorized isolated tooling. Any generated files remain ignored/uncommitted. Record exact commands and diff.
4. Publish final workflow last, one run. Format check, typecheck, build; 16 unit/7 Node files; dedicated auth; 3 deterministic 20-file Worker batches; synthetic named fixture case; dry-run. Historical fresh comparison counts 93/43/3/144/92/124/1; investigate any count drift, no invented PASS. Real fixture remains blocked unless separate approved provenance; no attempt in P01 by default.
5. Verify terminal logs, scope, no tracked mutation, exact CI SHA/tree, unchanged main. Notes-only evidence update. P01 passes only mandatory gates all PASS; CF-02 still OPEN. No automatic merge/deploy. Record QA-F03 observed advisory counts only, P02 separately.
6. Rollback: retain failed evidence and prior anchor; no force-push/reset, no automatic reversion; propose scoped revert if required.

No code patch, formatting or CI executed during planning. Type fix is proposed, not tested; exact engine interface and Prettier output still require approved isolated execution. Production NO-GO.

## Approval and execution checkpoint

Exact 32-path scope approved in current conversation. No code patch, formatter, generated type or CI execution completed. The execution ledger records the observed environment blocker and proposed recovery. Original sequence remains authoritative until amended approval; do not bypass STOP.

## Recovery evidence amendment (not new execution authorization)

Run 46457820353 generated ExecutionContext with waitUntil, passThroughOnException, exports, props, optional cache and tracing; no mapVirtualHost or abort. Exact future proposed patch removes both unsupported fallback members, not just mapVirtualHost, conditional on usage review and real typecheck. No speculative changes to tracing, types or other fields. P01-R01 comparator incorrectly includes SourceFile.text; require positive whitespace-equivalence and negative semantic-change self-tests with explicit identifier/literal AST comparison. Existing 32 paths unchanged. Preparation FAILED before output; no source change, no derived tree. Stop after authorized one run; require explicit revised recovery approval. No P02.

## RECOVERY-02 accepted exact patch

P01 RECOVERY-02 ACCEPTED (mandatory qualification), [Run 46459496986](https://github.com/vibtoolshq/Gitra/actions/runs/46459496986), attempt 1, completed 2026-11-30 16:16:31 UTC / 22:16:31 Asia/Dhaka. Published qualification commit `d3bc36194f34bf309a9cb1dc5ee898f9ad7746a4`, exact CI-qualified Git tree `55442c5bd630cf5a34a50ca77b6a4cfe05b297cf`. QA-F01, QA-F02 and P01-R01 closed for this qualification; QA-F03 and CF-02 remain OPEN. No merge or deployment. 1/8 production phases accepted; P02–P08 not started.

The user-authorized two-member amendment superseded the original single-member proposal. Generated interface and usage review PASS; the published resolver removes exactly mapVirtualHost and abort, retains tracing and all other code. Locked formatter and comparator (nine self-tests, 21 comparisons) PASS. Exact 31-blob reconstruction matches the qualified tree. Existing 32-path allowlist unchanged. See execution ledger for terminal evidence and evidence-only descendant boundary. No more runs or later phase authorized.
