# Gitra — Canonical Git baseline and continuation contract

**Baseline ID:** GITRA-BASELINE-02  
**Audit date:** 2026-11-30  
**Status:** Source identity and static baseline VERIFIED; fresh runtime qualification NOT RUN.  
**Authority:** This document supersedes earlier workspace-based baseline claims for repository identity, evidence grading and continuation decisions. It does not erase historical implementation or test records.

## 1. Immutable source anchor

- Canonical repository: https://github.com/vibtoolshq/Gitra
- Canonical branch: `main`.
- Audited application/source commit: `ac3bc1ae69f02f8ce1694b690b396abf7f342325`.
- Audited complete pre-documentation Git tree: `4c65f78b9a4016499303f6b6e3d33ab31bb3fdeb`.
- Original source/backup: https://github.com/JILLU-Games/Gitra (read-only for this audit).
- RDP backup: Vibtools-Project-backup, `C:\Users\Administrator\Desktop\project\Gitra`.
- Repository migration: GITRA-REPO-SYNC-01, accepted before this audit.
- Original commit history: 148 reachable commits; 583 tracked blobs, 76 tree directories, 659 recursive entries; one branch (`main`), zero tags and releases.
- Source and canonical Git refs/tree/history were identical at migration acceptance; fresh target bare clone passed `git fsck --full --strict`. During this audit the RDP clone independently returned the same HEAD/tree, 583 tracked paths, 148 commits, clean working tree and fsck exit 0.
- Canonical API tree response was not truncated; `CLAUDE.md` is a mode-120000 symbolic link, previously verified as a real symbolic link on RDP.
- Branch protection was false and rulesets empty at the pre-documentation audit. Freeze is an immutable Git identity and operational contract, not a server-enforced branch lock.
- Canonical and original GitHub Actions run counts were both zero at audit time. No accepted canonical CI run exists for the source anchor.

The source anchor is deliberately the parent of the documentation-only freeze commit. The actual new continuation HEAD is the commit introducing this document and its narrow index/agent-documentation alignment; verify its parent and changed paths using Git. Do not write a guessed self-referential HEAD/tree hash into this file. The original backup remains at the source anchor until explicitly synchronized; a documentation-only difference after the freeze is intentional.

## 2. Evidence standard and limits

Use these evidence grades consistently:

- VERIFIED-GIT: immutable commit/tree/ref identity, tracked inventory, integrity commands and migration comparison.
- VERIFIED-STATIC: inspected source/configuration at the source anchor; proves presence/configuration, not successful execution.
- HISTORICAL-REPORTED: earlier workspace audit or execution log claims; not independently rerun in this audit, not tied to a canonical CI run.
- NOT RUN / UNKNOWN: no current execution evidence; never convert to PASS.

This audit enumerated the entire tracked tree, inspected the existing ten notes and their phase/status evidence, and cross-checked selected architecture, routing, auth, storage, schema, test and configuration entrypoints against the frozen source. It is not a line-by-line proof of correctness for all 352 source files or a comprehensive vulnerability assessment. The RDP backup had no node_modules. No dependencies were installed, no build/test/deployment or Cloudflare mutation was executed, no live instance or secrets were accessed, and no new workflow was introduced. The RDP Node version is v24.22.1; the deployment workflow specifies Node 22, so the device version is not a qualification claim.

## 3. Frozen project inventory and stack

The product is Gitra, a Git Smart HTTP server on Cloudflare Workers. Internal package and default Worker name remain `git-on-cloudflare`, package version `0.1.0`, private npm package, TypeScript ESM. This is not a release declaration.

Tracked pre-freeze inventory:

- Source: 352 files (122 client, 204 worker, 24 shared, 2 other source/type paths).
- Tests: 85 test files by naming convention: 16 unit, 7 Node `.node-test.ts`, 62 Worker `.worker.test.ts` (one auth, 61 other); file inventory is not a test execution result.
- UI: 19 SSR page files, 24 registered views, 16 client entrypoints, including styles/shell.
- Notes: 10 existing Markdown documents; docs: 43 tracked files; public: 7; scripts: 3; drizzle: 21 tracked files including metadata.
- Lockfile v3 parsed successfully on RDP. Resolved versions: Hono 4.12.18, React 19.2.6, Vite 8.0.12, Vitest 4.1.6, Wrangler 4.90.1, TypeScript 6.0.3, Drizzle ORM 0.45.2, Cloudflare Vitest pool 0.16.4, tsx 4.21.0, Prettier 3.8.3. See package.json and package-lock.json for full manifest and transitive versions. No dependency security scan was performed.

Runtime source/configuration:

- Entry: `src/worker/index.ts`; Hono with strict=false (not itty-router). Request services middleware precedes route registration.
- Both Wrangler profiles: compatibility date 2026-05-13, nodejs_als; REPO_DO (RepoDurableObject), DB (D1), REPO_BUCKET (R2), ROUTES (KV), REPO_TASKS_QUEUE, ASSETS (dist/client, html_handling=none). Free default; Paid config adds cpu_ms=300000. Local placeholder binding IDs are not deployed resource evidence.
- Durable Object migration tags v1–v3: RepoDurableObject created, AuthDurableObject formerly created then deleted. Do not treat AuthDurableObject as an active binding.
- D1 schema: 12 domain tables (users, namespaces, namespace_memberships, repositories, personal_access_tokens, pat_namespace_grants, pat_repo_grants, namespace_directory_meta, namespace_profile_meta, repository_meta, pat_global_grants, storage_accounts); d1_migrations is separate bookkeeping. Five SQL migrations 0000–0004 under drizzle/d1; bootstrap.ts contains matching CREATE TABLE definitions and upgrade logic.
- Repo DO SQLite: pack_catalog; four SQL migrations 0000–0003 under drizzle/repo-do. DAL is the directory src/worker/do/repo/db/dal/ (index.ts, packCatalog.ts, shared.ts), not dal.ts.
- Queue message discriminants: compaction, compaction-delete, pack-ref-backfill, route-cache-sync, repository-delete (src/worker/tasks/types.ts). Queue omission and Free-tier behavior require separate regression coverage.
- UI: React SSR, Tailwind v4, Vite entrypoints/registry, shared UI components and islands. Active CSS uses zero-radius tokens, Segoe UI/Helvetica and dark charcoal #09090b/#111114. Preserve existing visual design unless requested.

## 4. Subsystem map and implementation state

The following are present in source or described by the historical implementation ledger. Presence is not a claim of live operational success.

| Domain                      | Ownership and evidence                                                                                                                                                                                                                       |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Git Smart HTTP              | src/worker/routes/git.ts; git-upload-pack, git-receive-pack, info/refs; legacy want/have parsing present; Git receive/pack/operations and Repo DO are sensitive ownership boundaries.                                                        |
| Auth and RBAC               | routes/authLogin.ts, authTokens.ts, auth/ and D1 DAL; setup DB.batch, primary-admin resolution, session epoch, cookie profiles and rate-limit code present. Demo-only UI and login must remain separated from production.                    |
| Repository CRUD and editing | routes/authRepositories.ts includes repository create/patch, profile README, file edit/upload/delete/move; repo admin refs/HEAD and compaction in routes/admin.ts.                                                                           |
| Discovery and UI            | index.ts registers /, /explore, /repositories and /namespaces before wildcard UI routes; client pages, registry and entries own SSR/hydration.                                                                                               |
| System administration       | routes/systemAdmin.ts owns users, repositories, tokens, settings, security; registerAdminStorageRoutes invoked there.                                                                                                                        |
| Storage Workspace           | routes/adminStorage.ts registers /admin/storage, /admin/storage/files, /admin/storage/analysis and accounts/files/analysis APIs. src/worker/storage/ and src/shared/storage/accounts.ts own driver, vault, endpoint validation and analysis. |
| Deployment                  | scripts/cf-auto-deploy.mjs, cf-auto-deploy-lib.mjs and cloudflare-setup.mjs; workflow .github/workflows/deploy-cloudflare.yml is manual workflow_dispatch only, Node 22, npm ci then cf:auto-deploy. No CI validation workflow is present.   |

Verified source invariants: route registration order Git → repo admin → auth → system admin (storage included) → top-level discovery → wildcard UI last. The error response matcher in index.ts:387–412 anchors repo admin routes, avoiding the /admin/storage HTML collision. Storage upload cap 25 MiB, analysis maximum 10 pages, storage list limit capped at 500, top prefixes/largest objects capped at 20; protected Git do/ operations require explicit confirmation. The vault uses HKDF/AES-GCM and exposes key_mismatch after secret rotation. Endpoint guard code is present; distributed SSRF resilience, cross-isolate rate-limit guarantees, secret lifecycle and real external S3/R2 behavior are not independently proven by static inspection. Rate limiter uses isolate-local state and KV; do not describe this as globally atomic without runtime proof.

## 5. Historical implementation and verification ledger

The imported notes report:

- Earlier BUG-NEW-01–12 remediation: reported resolved; see FORENSIC-PRODUCTION-AUDIT-REPORT.md for original historical evidence, not a current open backlog.
- Cycle 1: 5/5 implementation phases, F-01–F-21 reported resolved (2026-11-26): auth/session; Git/tier/queues; repo metadata/web editing; UI/toast/PWA; deployment/formatting.
- Post-Cycle 1: /repositories directory reported implemented.
- Cycle 2: 3/3 implementation phases, S-01–S-08 reported resolved (2026-11-30): storage schema/vault/driver, APIs/analysis, Workspace UI and route error handling.
- No Cycle 3 scope or new fix is approved by this baseline.

These are historical completion claims, not fresh acceptance. Do not reopen historical findings automatically, and do not assume all are independently closed. Reproduce a suspected issue against the canonical anchor before assigning new work.

Historical reported verification (CURRENT-BASELINE-AUDIT-AND-FREEZE.md and 03-PHASE-EXECUTION-LOG.md):

| Gate                                                                          | Historical reported result                        | Current audit           |
| ----------------------------------------------------------------------------- | ------------------------------------------------- | ----------------------- |
| Format                                                                        | PASS                                              | NOT RUN                 |
| Typecheck                                                                     | PASS, 0 errors                                    | NOT RUN                 |
| Vite build                                                                    | PASS                                              | NOT RUN                 |
| Vitest unit                                                                   | 16/16 files, 93/93 tests                          | NOT RUN                 |
| Node test                                                                     | 7/7 files, 43/43 checks                           | NOT RUN                 |
| Worker auth                                                                   | 1 file, 3/3 tests                                 | NOT RUN                 |
| Non-auth Worker                                                               | 61/61 files in batches 24+20+17                   | NOT RUN                 |
| Deploy dry run                                                                | PASS                                              | NOT RUN                 |
| Browser E2E                                                                   | reported 0 console errors at 1440x900 and 390x844 | NOT RUN                 |
| 42 MiB external pack fixture                                                  | no actual fixture execution established           | NOT RUN; fixture absent |
| Dependency/security scan                                                      | no independently accepted evidence                | NOT RUN                 |
| Live Cloudflare deployment, Git end-to-end and external storage qualification | no canonical evidence                             | UNKNOWN / NOT RUN       |

Do not add the older 350/350 or 357/357 worker counts to the current 62-file inventory. The latest historical report does not give a complete current Worker test total. A file reported passed is not necessarily every assertion executed: the large fixture test returns early if opt-in or fixture files are missing.

## 6. Current findings and boundaries

- CF-01 (qualification gap, OPEN): no canonical CI run and no dedicated validation workflow; no fresh test/build/browser result for the frozen source. Gate before production approval and before broad implementation acceptance.
- CF-02 (test evidence gap, OPEN): test/pack-indexer-fixture.worker.test.ts:118–129 returns early when PACK_INDEXER_FIXTURE is unset or files missing. The uncommitted-fixture directory is absent in RDP and no pack/idx fixture is tracked. Obtain approved fixture provenance and check the actual byte-for-byte assertion before claiming PASS; opt-in alone is insufficient.
- CF-03 (runner constraint, OPEN): vitest.config.ts excludes auth from default worker run; singleWorker=true, isolatedStorage=false. Prior workerd contention and 5s timeout are reported, not newly reproduced. Separate auth and batch non-auth suites; do not suppress failures.
- CF-04 (hygiene, OPEN): .playwright-cli/ is ignored by Prettier but not Git; root .env is also not explicitly ignored in .gitignore. Only .env.example and .dev.vars.example were tracked at audit. No secret scan was conducted. Avoid staging any local credentials/capture files; fix ignore hygiene only in an approved follow-up.
- CF-05 (docs alignment): prior reports state no .git metadata, and AGENTS.md contained stale routing/DAL/Auth DO references; this documentation-only freeze establishes current identity and aligns those references. PRODUCT.md typography differs from active CSS; active CSS is authoritative for existing UI, preserve product design guidance as historical context. B-04 legacy casts are historically reported, not exhaustively rescanned.
- CF-06 (production validation, OPEN): credential rotation, external R2/S3, distributed auth/SSRF, Free/Paid and queue/no-queue behavior, real Git fetch/push, security/dependency review, backup/restore and live deployment readiness require separately approved runtime evidence. This is a qualification gap, not a declaration of a reproduced exploit or failure.
- CF-07 (intentional constraints): 25 MiB uploads, bounded analysis, sequential external S3 deletes and explicit protected do/ confirmation; keep the storage Workspace separate from /admin/settings. Historical B-06/B-07 remain design context, not permission to expand limits or restyle.

No new application defect is declared fixed by this documentation commit. No zero-vulnerability or production-ready claim is made.

## 7. Continuation protocol (developer and AI agent)

1. Start here, then read AGENTS.md, notes/00-BASELINE-FREEZE-AND-INDEX.md, notes/03-PHASE-EXECUTION-LOG.md and notes/05-ACTUAL-IMPLEMENTATION-STATUS.md. Read the owning source and relevant tests, not just historical claims.
2. Verify canonical main HEAD, tree, clean worktree, parent anchor and latest CI. If main differs from the accepted documentation commit, audit the intervening diff; never reset or force-push unrelated work.
3. Establish one explicit Scope Lock with target, exact writable paths, evidence, excluded paths, acceptance gates and rollback strategy. No implementation in this freeze. Preserve UI/UX, route order, typed RPC, receive lease, pack streaming, D1/DO authority, request limiter, structured logs, and API compatibility.
4. D1 schema changes require generated migration plus bootstrap alignment; Repo DO schema changes require generated migration and DAL changes. New SSR/island work must use existing registry and entrypoint conventions. Reuse canonical helpers/types; no new unsafe casts.
5. Recommended next gate: BASELINE-QA-01, one focused isolated CI qualification of the exact canonical source (or documentation-only descendant with no runtime diff). Obtain explicit approval for new workflow and runner. Keep RDP backup-only; do not run builds/tests or install dependencies on that backup by default. Use a pinned supported Node version (start with workflow Node 22 and record exact version), npm ci, npm run format:check, npm run typecheck, npm run build, npm run test, lockfile-installed tsx --test test/\*.node-test.ts, npm run test:auth, explicit batches of all 61 other worker files. Record file/test counts, skipped/early-return cases and logs; run fixture separately only with verified files. Dry run only after confirming script is non-mutating; no deploy script, remote migrations or Cloudflare secret changes. Browser checks require isolated runtime and no real credentials. Capture failures as failures, not historical PASS. No broad fixes in QA unless separately scoped.
6. After an approved change, use focused regression and full acceptance gates appropriate to risk; use check-only formatting or format touched paths rather than unrelated mass rewrites. Record exact commit, CI IDs, commands, counts, failure details and remaining gaps in execution/status notes. Keep original source read-only; synchronize RDP backup only after accepted canonical updates.

## 8. Final disposition and documentation scope

- Source identity / migration integrity: PASS.
- Current static baseline and navigation: VERIFIED within inspection scope.
- Historical Cycle 1 and 2: reported complete; no newly approved implementation phase.
- Fresh canonical runtime qualification: NOT RUN.
- Safe next action: read-only analysis and planning, then approved baseline QA. Production deployment/release: NO-GO until explicit qualification and approval.
- Authorized documentation scope for this freeze: this new document, the two existing baseline entrypoint notices, and AGENTS.md alignment. No runtime source, dependency, test, workflow, schema, public asset or configuration change. No branch-protection or tag change.

The pre-documentation source anchor remains recoverable by its exact immutable commit and tree. A subsequent acceptance report must record the actual documentation commit/tree after publication and independently verify that only the four declared Markdown files differ.
