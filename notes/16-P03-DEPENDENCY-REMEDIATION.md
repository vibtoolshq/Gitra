# Gitra — P03 compatible dependency security remediation

Status: RECOVERY-01 runtime remediation ACCEPTED; P03 tooling remediation pending. Earlier failed resolution is historical. User accepts P02 evidence substitution, not the failed wrapper as PASS. Exact baseline 933fed10acefb7858819318d9397f9176f1778e8, tree 157f4b35a7ab615c74895359b2c26853c69a3bdd, 594 tracked files, branch qa/baseline-qa-01, draft PR #1, frozen main a14fa71f3b9a603a4e79fd76b08d666ecbebf114. Prior P01 qualified tree 55442c5bd630cf5a34a50ca77b6a4cfe05b297cf, P02 audit run 46462346879 FAILED wrapper with valid full 19/runtime 2 package findings.

## Scope Lock

Exactly ten writable paths (including three formatting-only paths):

- package.json
- package-lock.json
- .github/workflows/baseline-qa-01.yml
- notes/16-P03-DEPENDENCY-REMEDIATION.md
- notes/10-PRODUCTION-PHASE-ROADMAP.md
- notes/11-PRODUCTION-PHASE-EXECUTION-LOG.md
- notes/13-PRODUCTION-ACTUAL-STATUS.md
- notes/09-PRODUCTION-FORENSIC-FINDINGS.md (format only)
- notes/14-PHASE-01-EXACT-PATCH-PLAN.md (format only)
- notes/15-P02-DEPENDENCY-AUDIT.md (format only)

Only candidate direct pins hono 4.13.16, zod 4.6.6, vite 8.1.6 and vitest 4.1.12. Keep tsx 4.21.0 unless required for approved compatible esbuild resolution; no esbuild override, current Cloudflare pins constrain it, so this attempt leaves tsx unchanged. Resolve necessary declared dependency/optional/peer closure only. Target Vitest companions 4.1.12, postcss 8.5.23, nanoid 3.3.18, source-map-js 1.2.2; no permanent temporary root dependencies or overrides. Preserve Cloudflare, Drizzle, their locked dependency subtrees, other direct versions and unrelated lock entries. Any shared dependency change must be in approved closure, satisfy existing parents, and pass peer integrity. No unrelated changes, no breaking downgrade, no force, no legacy-peer-deps. Exact manifest and lock hashes before execution: 6c6ffa4bd2637262e7080a371a5145b89d5e2314 / 928d3ca20d8b1b81609d388c9ab8fad85e4f3b7f.

One isolated GitHub-hosted Ubuntu 24.04 / Node 22.22.0 run, read-only token, no persisted credentials. npm lock resolution and locked install in disposable workspace. Resolve candidate roots in package-lock-only mode with scripts disabled; temporary explicit dev pins for exact transitive selection if necessary, remove temporary declarations before final resolution; no overrides. Validate allowed closure, frozen deferred entries, npm ci and npm ls peer integrity, exact full/runtime audit evidence, zero runtime high/critical and reduction in full findings without new package findings, full format/typecheck/build, dedicated unit/Node/auth/60 Worker files/synthetic fixture and dry-run. Real fixture remains blocked. Compare exact derived tree across jobs, export patch/blobs and publish only after mandatory success and connector parity. Evidence-only notes may follow, no rerun. If any mandatory gate or scope fails, stop and preserve evidence, no source/dependency publication.

All other files read-only. No application source, test, UI, database or configuration changes outside the named workflow. No RDP/PC, new branch/PR, main merge, live deploy or P04 execution. Residual dev findings remain open pending separately approved disposition.

## Terminal execution evidence

P03 FAILED / NOT ACCEPTED. [Run 46465037213](https://github.com/vibtoolshq/Gitra/actions/runs/46465037213), attempt 1, terminal failure 2026-11-30 16:43:13 UTC / 22:43:13 Asia/Dhaka. Prepare job 142011292107 failed during the first npm lock-only resolution with npm 10.9.4 TypeError: Cannot read properties of null (reading 'edgesOut'). No derived tree, artifact, fresh audit, install or regression qualification. No published dependency patch. QA-F03 OPEN; prior P02 full 19/runtime 2 package findings remain the latest verified audit evidence. P04–P08 not started. Production NO-GO.

- Approved baseline 933fed10acefb7858819318d9397f9176f1778e8 / 157f4b35a7ab615c74895359b2c26853c69a3bdd.
- Scope Lock commit 0208f40b5469e4e7d958a4ba275ee962526da17c.
- CI trigger SHA c6f4c95fd4813cb9b7f46834a1a545b3ad1277a6; trigger tree eae70cc2dd628c38733db6bad27894cda75d009b. This is not a qualified source tree. Ubuntu 24.04, Node 22.22.0, npm 10.9.4 verified in log; initial scope and baseline assertions passed far enough to enter npm resolution.
- [Prepare job 142011292107](https://github.com/vibtoolshq/Gitra/actions/runs/46465037213/job/142011292107) FAILED; dependent qualification 142011548107 SKIPPED, matrix did not expand. No artifact uploaded (directory empty).
- Actual command: `npm install --package-lock-only --ignore-scripts --no-audit --no-fund` after temporary in-run manifest pins for four direct and three transitive candidates. Failure at first resolve() call, Node eval1 line 18, not the second restoration resolution.

```text
2026-11-30T16:43:08.9917368Z npm error Cannot read properties of null (reading 'edgesOut')
2026-11-30T16:43:08.9929573Z npm error A complete log of this run can be found in: /home/runner/.npm/_logs/2026-11-30T16_43_01_250Z-debug-0.log
2026-11-30T16:43:09.026852Z Error: Scoped npm lock resolution failed 1
```

The last line is the wrapper error (timestamp shortened in this note); exit 1. npm internal resolver failure is observed; exact arborist stack, causal dependency/peer edge and registry-resolution result are NOT established. The debug log path was reported but the workflow did not copy its contents to the artifact directory before throwing. This is a diagnostic collection flaw in the agent-authored workflow. The temporary root-pin strategy also introduces extra resolver complexity; no evidence that any candidate version itself is incompatible. Do not infer ERESOLVE, a verified npm upstream bug, or a fix. No direct package versions actually qualified.

| Gate                                              | Result                                 |
| ------------------------------------------------- | -------------------------------------- |
| Baseline / authorized scope preflight             | PASS                                   |
| npm lock-only resolution                          | FAIL                                   |
| Exact candidate lock/peer scope                   | NOT RUN                                |
| npm ci on candidate                               | NOT RUN                                |
| Fresh full/runtime audit                          | NOT RUN                                |
| Formatting/typecheck/build                        | NOT RUN                                |
| Unit/Node/auth/Worker/synthetic/dry-run           | SKIPPED / NOT RUN                      |
| Real fixture                                      | Remains BLOCKED                        |
| Derived patch/tree publication                    | NOT RUN                                |
| Remote repository source and manifest/lock parity | PASS (independent Git tree comparison) |

Remote manifest/lock blobs remain 6c6ffa4bd2637262e7080a371a5145b89d5e2314 / 928d3ca20d8b1b81609d388c9ab8fad85e4f3b7f. No application/test/UI/config changes outside authorized workflow. No dependency upgrade, no forced override, no npm audit fix, no main update/merge, no RDP or deployment. One authorized CI run consumed. Prior P01 500 PASS / 1 SKIP remains historical; do not count it as P03 fresh qualification. P02 evidence substitution explicitly accepted by user; P02 wrapper remains FAILED. 2/8 phase deliverables complete, P03 unaccepted.

## Proposed P03 recovery (requires separate approval; no P04)

Priority: runtime-only Hono 4.13.16 and Zod 4.6.6; both are registry-confirmed and have no declared runtime dependency additions in the retrieved exact version metadata. Narrow the first resolution operation to these direct packages only, using pinned Node/npm, no temporary root transitive pins. Collect sanitized npm resolver debug logs, exact command/exit, manifest and candidate lock diff even on failure (no tokens, credentials or private registry config). If successful, verify exact lock change closure, unchanged deferred subtrees and all unrelated direct/lock entries, npm ci / npm ls, fresh full/runtime audit (runtime zero high/critical, full decrease and no new findings), global format, typecheck, build and full existing regression/dry-run on derived tree; publish only exact tree parity. No force/legacy-peer-deps/overrides and no broad npm update. If runtime resolution still fails, STOP and report with debug evidence; do not silently rebuild entire lockfile or change npm version. Vite/Vitest/PostCSS/Nanoid/source-map-js and conditional tsx are deferred in this proposed narrow recovery; after runtime acceptance, qualify them under separately scoped P03 continuation or explicit risk disposition. No claim of full QA-F03 closure when dev/tooling findings remain. User must approve this narrowed sequence and one additional run. Existing ten paths maximum, no application/test changes.

No further CI run or dependency modification under current approval.

## RECOVERY-01 approved scope

User approved runtime-only recovery on 2026-11-30 at checkpoint `2e2e3b387494454ad662a83c9c2ca094793146d2` / `e171119e31291de80b38e5f2fa8a2f97cb657e2d`. Existing exact ten-path write allowlist unchanged; only Hono 4.13.16 and Zod 4.6.6 direct production pins may change. No temporary root pins, dev updates, overrides, force, legacy peer mode or full lock regeneration. Use one explicit npm install --package-lock-only --save-exact --ignore-scripts --no-audit --no-fund hono@4.13.16 zod@4.6.6 with Node 22.22.0/npm 10.9.4; stop on failure. Sanitize and retain bounded resolver stack/diagnostics (allowlisted error types, resolver stack frames, exit and tool versions; no config, credentials or private URLs), exact manifest/lock scope summary even on failure. Require exact two production package entries and matching root declarations only in lock; all other lock entries identical including nested dev Zod. Fresh full/runtime audit, peer integrity, format/typecheck/build, full regression and dry-run; preserve CF-02 blocked. No publish until all mandatory gates PASS and Git tree parity. Existing branch/PR only, read-only runner, no RDP, merge, deploy or P04. Vite/Vitest and tooling remain pending even if runtime recovery succeeds. One authorized run, no rerun.

## RECOVERY-01 terminal acceptance and exact publication

P03 RECOVERY-01 runtime remediation ACCEPTED. [Run 46466489195](https://github.com/vibtoolshq/Gitra/actions/runs/46466489195), attempt 1, terminal SUCCESS 2026-11-30 16:53:03 UTC / 22:53:03 Asia/Dhaka, 7/7 jobs PASS, 500 assertions PASS, one real fixture SKIP. Published qualification commit `abced344a79404725eb88c14611c9d6177806aa2`, exact qualified tree `e9884df8a05a3120707b5e14c240876b3320e975`. Hono 4.13.16 and Zod 4.6.6 production pins; fresh production audit 2 high → 0, full 19 → 18 (12 high, 6 moderate, 0 critical), 77 → 51 unique advisory IDs. P03 remains PARTIAL pending compatible tooling remediation or explicitly approved residual disposition; QA-F03 OPEN for tooling, CF-02 BLOCKED. P04 not started. Production NO-GO.

- Recovery baseline 2e2e3b387494454ad662a83c9c2ca094793146d2 / e171119e31291de80b38e5f2fa8a2f97cb657e2d; Scope Lock commit 031001c37661edca9b741916d75864d20e8839a3.
- Trigger commit de4c59f0b7a6a6b7c1524d66c1af3f92d05b9b3b / df353a71e8a2fbde8196b1453a6d0db97d08d166. The tested derived tree is distinct from this trigger tree. Published qualification commit is the identical derived tree, not a new test run.
- Ubuntu 24.04, Node 22.22.0, npm 10.9.4. Exact command: npm install --package-lock-only --save-exact --ignore-scripts --no-audit --no-fund hono@4.13.16 zod@4.6.6. Exit 0. Prior edgesOut failure did not recur; its internal causal stack remains unknown. Sanitized diagnostic collector installed; no recognized failure emitted in successful resolution. No temporary root pins or overrides.
- Prepare job 142016466538 PASS: npm ci, npm ls --all, peer integrity, fresh full and production audit JSON, exact lock scope, global format check, artifact [15399594855](https://github.com/vibtoolshq/Gitra/actions/runs/46466489195/artifacts/15399594855), reported SHA-256 87974c40e2e6c8f4f775779d9c6a6ba95de55528bc36115d1b28539787742b05, 25388 bytes. Artifact archive bytes not independently downloaded; exported blobs independently checked.
- Static 142016985609 PASS: format, generated types/typecheck, Free build and dry-run. Auth 142016985696 PASS 3. Unit-node 142016985640 PASS 16 files/93 unit assertions and 7 files/43 Node assertions. Worker A 142016985645 PASS 20 files/144; B 142016985639 PASS 20/92; C 142016985496 PASS 20/124 plus 1 synthetic PASS and 1 real fixture SKIP. All six lanes verified identical derived tree and no tracked mutations. 85 test files invoked; 500 executed assertions PASS, no count drift. No actual Cloudflare deployment.
- Independent Git connector reconstruction: 5/5 exported blob hashes matched, exact tree matched before non-force ref update. Manifest 70dc24c9466237b79b58ffccb6d5209c44190dde; lock 047e5bf5d5a28e059ebc76bac8cf14c3752cdba4. Semantic comparison: only production manifest pins, matching root lock declarations and node_modules/hono, node_modules/zod changed; other 272/272 lock entries identical. Nested development Zod 3.25.76 unchanged. All application/test/UI/schema blobs unchanged. Three Markdown files formatted only (note 15 escapes literal asterisk); workflow unchanged between trigger and qualified tree. No new branch, PR, merge, rerun, RDP or remote mutation.
- Full audit exit 1 with valid report: 18 package rows (12 high, 6 moderate); production audit exit 0 with valid report: zero vulnerabilities. Unique advisory URLs 51, down from 77. No new package finding names. These are npm graph results at audit time, not evidence of no exploitable vulnerabilities or live qualification.

### Residual findings and next proposed continuation

Full residual package rows: @cloudflare/vite-plugin, @cloudflare/vitest-pool-workers, @esbuild-kit/core-utils, @esbuild-kit/esm-loader, @vitest/mocker, drizzle-kit, esbuild, miniflare, nanoid, postcss, sharp, source-map-js, undici, vite, vitest, wrangler, ws, zod (nested dev copy only). Production Hono/Zod finding closure is accepted for this exact tree. QA-F03 remains OPEN for dev/tooling; no overall P03 completion or production acceptance claimed.

Next separately approved P03 TOOLING continuation: Vite 8.1.6 and Vitest 4.1.12 only as direct changes; matching Vitest companions, PostCSS 8.5.23, Nanoid 3.3.18, source-map-js 1.2.2 only through compatible declared resolution. No temporary direct pins, overrides, forced resolution or unrelated changes. Keep Hono/Zod pins and exact Cloudflare/Drizzle/tsx group unchanged. First validate peer compatibility and exact scope; if normal resolver cannot achieve these targets without violating scope, STOP with sanitized evidence rather than inventing a lockfile. One separately approved isolated run, full/runtime audit (runtime remains zero high/critical, full findings reduction, no new package findings), regression and exact tree publication gates. Residual group disposition may require separate authorization after evidence. Same ten writable paths; P04 prohibited until P03 accepted or explicit residual disposition.

Final notes-only descendant records evidence, not a newly qualified tree; no extra formatting/test run authorized. All non-note blobs must match the immutable qualification tree exactly.

## TOOLING-01 approved scope

User authorized one isolated P03 tooling qualification run at `9d89377e9c69244f3c9a11ad3c23cb9f62f013c3` / `b3a0e87d5dab20d5434195ee2ce9fa25b34b5836`. Existing exact ten-path allowlist unchanged. Runtime pins Hono 4.13.16 and Zod 4.6.6 frozen (manifest/lock blobs 70dc24c9466237b79b58ffccb6d5209c44190dde / 047e5bf5d5a28e059ebc76bac8cf14c3752cdba4). Direct changes only Vite 8.1.6 and Vitest 4.1.12 via npm install --save-dev --save-exact --package-lock-only --ignore-scripts --no-audit --no-fund. No temporary root pins. If direct resolution succeeds but named transitive targets remain unresolved, one normal npm update restricted to postcss, nanoid and source-map-js in the same preparation job, only where required; no retry on command failure. Require approved exact versions, matching Vitest companions and only necessary declared dependency closure, unchanged Cloudflare/Drizzle/tsx and all unrelated roots, no overrides/force/legacy-peer-deps. Review shared entries against parent ranges and npm ls. Preserve production graph; full audit must improve on 18 (12 high/6 moderate), runtime audit remains zero high/critical, no new package names. Capture sanitized npm diagnostic and exact lock diff, locked install, format/typecheck/build/full existing regression/dry-run, 85 files and 500 prior assertions reconciled; real fixture stays blocked. One read-only GitHub-hosted runner workflow, exact derived tree qualification and connector publication only after mandatory PASS. No RDP, new branch/PR, main merge, deployment or P04. Residual findings require explicit disposition; no automatic P03 full closure.
