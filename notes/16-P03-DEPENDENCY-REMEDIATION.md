# Gitra — P03 compatible dependency security remediation

Status: P03 implementation CLOSED / ACCEPTED WITH TEMPORARY NON-PRODUCTION DEFERRAL (owner approval 2026-12-01). Three of eight phase deliverables complete: P01 accepted, P02 audit complete with evidence substitution (CI wrapper failed), P03 compatible remediation accepted. P04–P08 not implemented. QA-F03 residual OPEN; CF-02 BLOCKED; production NO-GO. No production risk waiver. Historical planning and failures preserved below.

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

## TOOLING-01 terminal evidence and resolver RCA

P03 TOOLING-01 FAILED / NOT ACCEPTED; runtime RECOVERY-01 remains ACCEPTED. [Run 46469832046](https://github.com/vibtoolshq/Gitra/actions/runs/46469832046), attempt 1, terminal failure 2026-11-30 17:08:26 UTC / 23:08:26 Asia/Dhaka. npm 10.9.4 Arborist null-parent dereference during direct Vite/Vitest lock resolution; manifest and lock unchanged, no derived tree or qualified tooling patch. Prior runtime 0/full 18 (12 high, 6 moderate) audit and 500 PASS/1 SKIP remain latest accepted evidence. QA-F03 tooling OPEN; CF-02 BLOCKED; P04 not started; production NO-GO.

- Approved baseline 9d89377e9c69244f3c9a11ad3c23cb9f62f013c3 / b3a0e87d5dab20d5434195ee2ce9fa25b34b5836. Scope Lock a0150898161898271d090402ec0c2c34847da9a2. Trigger 92d4fb62daa8ad38f0599152e5c9c9267703d7b3 / ee811ca54fe776c2c7c121665f1071395cfd0083.
- Prepare [job 142028376817](https://github.com/vibtoolshq/Gitra/actions/runs/46469832046/job/142028376817) FAILED. Qualification 142028625536 SKIPPED; matrix did not expand. Ubuntu 24.04, Node 22.22.0/npm 10.9.4. Direct command npm install --save-dev --save-exact --package-lock-only --ignore-scripts --no-audit --no-fund vite@8.1.6 vitest@4.1.12 exit 1. Summary at 17:08:22 UTC: vite ^8.0.12, vitest ^4.1.6, hono 4.13.16, zod 4.6.6, changes []; no temporary root pins. Conditional transitive operation NOT RUN.
- Diagnostic [artifact 15403270586](https://github.com/vibtoolshq/Gitra/actions/runs/46469832046/artifacts/15403270586), 703 bytes, GitHub reported sha256 8315c7328b214cd375a0afbd3451809596675b9a5130d46ba4355918b67419e7. Archive not independently downloaded; sanitized lines verified in terminal log. Diagnostic capture PASS.

```text
Cannot read properties of null (reading 'edgesOut')
@npmcli/arborist/lib/arborist/build-ideal-tree.js:1289:38
@npmcli/arborist/lib/arborist/build-ideal-tree.js:1297:11
@npmcli/arborist/lib/arborist/build-ideal-tree.js:1308:23
@npmcli/arborist/lib/arborist/build-ideal-tree.js:904:11
Error: Tooling lock resolution failed direct 1
```

Independent upstream read-only source verification: [npm v10.9.4 build-ideal-tree.js:1276–1308](https://github.com/npm/cli/blob/v10.9.4/workspaces/arborist/lib/arborist/build-ideal-tree.js#L1276-L1308), blob 54f86dea0f65c02b49acc2fc4f7bb596f3b3cd76. Exact failing statement line 1289:

```js
const parentEdge = node.parent.edgesOut.get(edge.name);
```

This confirms immediate null-parent dereference inside #loadPeerSet; exact dependency/peer edge that detached the node is not identified. Public [npm/cli issue #9787](https://github.com/npm/cli/issues/9787) reports the same stack; not proof that Gitra has the same dependency conflict. [Apache Knox KNOX-3518](https://issues.apache.org/jira/browse/KNOX-3518) search result reports a related Vitest 4.1.12 optional peer conflict, but page fetch failed; treat as unverified lead only. No definitive ERESOLVE or candidate incompatibility established.

Independently inspected [npm v11.12.1 source lines 1322–1341](https://github.com/npm/cli/blob/v11.12.1/workspaces/arborist/lib/arborist/build-ideal-tree.js#L1322-L1341), blob a256b79049eba6d87bc206f8a91d56a3db269a20. It explicitly guards detached parent before the access:

```js
if (!node.parent) {
  break
}
```

Its package.json engine is ^20.17.0 || >=22.9.0, compatible with Node 22.22.0. This is a source-verified mitigation candidate, NOT a successful Gitra resolution. The older npm resolver was retained in this attempt under original scope; no npm version change performed. Next proposed recovery requires separate approval of npm 11.12.1 isolated runner-only bootstrap (verify exact npm registry integrity/engine and version first, no project dependency or global machine change). Use the same normal resolution and all ten-path guards, collect exact peer conflict if returned, preserve original runtime and deferred group. If optional peer conflict/ETARGET/ERESOLVE occurs, STOP rather than overrides or unsafe fallback. No repeat CI under current approval. A clean resolver may still reject the candidate graph; no guarantee.

## Acceptance gates

| Gate                                                         | Result            |
| ------------------------------------------------------------ | ----------------- |
| Frozen baseline and scope preflight                          | PASS              |
| Direct tooling lock resolution                               | FAIL              |
| Sanitized diagnostic capture                                 | PASS              |
| Transitive resolution / lock scope / npm ci / peer integrity | NOT RUN           |
| Fresh full/runtime audit                                     | NOT RUN           |
| Format/typecheck/build / full regression / dry-run           | NOT RUN / SKIPPED |
| Derived tree publication                                     | NOT RUN           |
| Independent repository scope and runtime pin parity          | PASS              |

No new tooling version qualified or published. Existing package.json blob 70dc24c9466237b79b58ffccb6d5209c44190dde and lock 047e5bf5d5a28e059ebc76bac8cf14c3752cdba4 identical to accepted runtime anchor. No app/test/UI changes or remote deploy. No new branch, PR, merge, force push, RDP or additional CI. P03 partial; two completed phase deliverables, runtime accepted. Preserve both previous failed runs and accepted runtime evidence. P04 prohibited. Evidence-only Markdown updates not newly formatted/tested.

## TOOLING-RECOVERY approved scope

User authorized one isolated recovery run at `c10a807ad1014154e43f3f31b711c1dc5fd20450` / `b2a0094e654f9dce91ea29fd89fbb0ef99429eb2`. Existing ten-path allowlist unchanged. Node 22.22.0; use npm 11.12.1 exclusively for resolution/install/audit/qualification, bootstrapped in runner temp directory with official registry tarball SHA-512 verified before extraction and execution. Independent registry metadata: https://registry.npmjs.org/npm/11.12.1, engine ^20.17.0 || >=22.9.0, integrity sha512-zcoUuF1kezGSAo0CqtvoLXX3mkRqzuqYdL6Y5tdo8g69NVV3CkjQ6ZBhBgB4d7vGkPcV6TcvLi3GRKPDFX+xTA==. No global install or npm manifest entry. Keep accepted runtime pins and all unrelated/deferred lock entries. Direct exact Vite 8.1.6/Vitest 4.1.12, matching companions and compatible declared transitive targets, no temporary root pins, overrides, force or peer bypass. Verify fresh audits, scope, peer integrity, same-tree full regression. Capture bounded sanitized peer/resolver diagnostics (package names, ranges, stack, exit; no raw environment, tokens or configuration), stop on failed mandatory gate. Preserve previous failed runs and runtime accepted anchor. No new branch/PR, app/test/UI changes, RDP, merge, deployment or P04. No retry or fallback resolver. Publish only terminal PASS tree with connector parity; evidence-only notes follow. Residual tooling findings require explicit disposition.

## TOOLING-RECOVERY terminal evidence — resolver fixed for observed operation, candidate rejected

P03 TOOLING-RECOVERY FAILED scope gate / NOT ACCEPTED; npm resolver mitigation PASS, runtime RECOVERY-01 remains ACCEPTED. [Run 46471166455](https://github.com/vibtoolshq/Gitra/actions/runs/46471166455), attempt 1, terminal failure 2026-11-30 17:15:30 UTC / 23:15:30 Asia/Dhaka. Hash-verified npm 11.12.1 resolved Vite 8.1.6/Vitest 4.1.12 without edgesOut crash, but selected PostCSS 8.5.34, Nanoid 3.3.20, source-map-js 1.3.0 instead of approved exact targets. Gate stopped before lock-scope completion, fresh audit/install/regression or publication. Independent baseline ancestry review found shared frozen @emnapi/runtime 1.10.0 → 1.11.1. No published dependency changes. Prior runtime 0/full 18 (12 high, 6 moderate) audit and 500 PASS/1 SKIP remain latest accepted evidence. QA-F03 tooling OPEN; CF-02 BLOCKED; P04 not started; production NO-GO.

- Approved baseline c10a807ad1014154e43f3f31b711c1dc5fd20450 / b2a0094e654f9dce91ea29fd89fbb0ef99429eb2; Scope Lock 5962521534ac3839775aeed3a929039a00b78891. Trigger fde96f69a29b32c943de6a0c9cd6efd4670a4f82 / 9c17206a48931c8d8ae5a7175308c703c6e05d1d.
- [Prepare job 142033098698](https://github.com/vibtoolshq/Gitra/actions/runs/46471166455/job/142033098698) FAIL; dependent job 142033411008 SKIPPED (matrix not expanded). Ubuntu 24.04, Node 22.22.0; npm 11.12.1 registry SHA-512 verified before extraction, actual version and engine PASS. No global install or project npm entry.
- Direct command npm install --save-dev --save-exact --package-lock-only --ignore-scripts --no-audit --no-fund vite@8.1.6 vitest@4.1.12 exit 0. Conditional normal npm update --package-lock-only --ignore-scripts --no-audit --no-fund postcss nanoid source-map-js exit 0; same version summary. Both emitted exact manifest pins and 40 changed lock entries including root (39 non-root). No resolver exception, no ERESOLVE in observed operations. Prior null-parent crash mitigation succeeded for this operation, not full graph acceptance.
- Actual failure at 17:15:25 UTC: `Error: Target version mismatch postcss`. Exact target gate checked before final scope guard, install, peer integrity, audit and regression. The normal npm update cannot select an earlier exact candidate merely because it was listed as a target; the agent's conditional strategy did not account for newer registry selections. No candidate patch/tree artifact. [Diagnostic artifact 15403106994](https://github.com/vibtoolshq/Gitra/actions/runs/46471166455/artifacts/15403106994), 2042 bytes, GitHub reported SHA-256 01f714387228d180746cb0064c1fecc63defe2755fdedb33df0473e1921e5bfe. Raw archive not independently downloaded; terminal log summary verified.

| Package       | Approved target | Resolved candidate |
| ------------- | --------------- | ------------------ |
| vite          | 8.1.6           | 8.1.6              |
| vitest        | 4.1.12          | 4.1.12             |
| postcss       | 8.5.23          | 8.5.34             |
| nanoid        | 3.3.18          | 3.3.20             |
| source-map-js | 1.2.2           | 1.3.0              |

### Exact observed candidate lock versions (NOT published)

| Lock path                                                  | Before  | Candidate |
| ---------------------------------------------------------- | ------- | --------- |
| `node_modules/@emnapi/core`                                | 1.10.0  | 1.11.1    |
| `node_modules/@emnapi/runtime`                             | 1.10.0  | 1.11.1    |
| `node_modules/@emnapi/wasi-threads`                        | 1.2.1   | 1.2.2     |
| `node_modules/@napi-rs/wasm-runtime`                       | 1.1.4   | 1.1.6     |
| `node_modules/@oxc-project/types`                          | 0.129.0 | 0.139.0   |
| `node_modules/@rolldown/binding-android-arm64`             | 1.0.0   | 1.1.8     |
| `node_modules/@rolldown/binding-darwin-arm64`              | 1.0.0   | 1.1.8     |
| `node_modules/@rolldown/binding-darwin-x64`                | 1.0.0   | 1.1.8     |
| `node_modules/@rolldown/binding-freebsd-x64`               | 1.0.0   | 1.1.8     |
| `node_modules/@rolldown/binding-linux-arm-gnueabihf`       | 1.0.0   | 1.1.8     |
| `node_modules/@rolldown/binding-linux-arm64-gnu`           | 1.0.0   | 1.1.8     |
| `node_modules/@rolldown/binding-linux-arm64-musl`          | 1.0.0   | 1.1.8     |
| `node_modules/@rolldown/binding-linux-ppc64-gnu`           | 1.0.0   | 1.1.8     |
| `node_modules/@rolldown/binding-linux-s390x-gnu`           | 1.0.0   | 1.1.8     |
| `node_modules/@rolldown/binding-linux-x64-gnu`             | 1.0.0   | 1.1.8     |
| `node_modules/@rolldown/binding-linux-x64-musl`            | 1.0.0   | 1.1.8     |
| `node_modules/@rolldown/binding-openharmony-arm64`         | 1.0.0   | 1.1.8     |
| `node_modules/@rolldown/binding-wasm32-wasi`               | 1.0.0   | 1.1.8     |
| `node_modules/@rolldown/binding-win32-arm64-msvc`          | 1.0.0   | 1.1.8     |
| `node_modules/@rolldown/binding-win32-x64-msvc`            | 1.0.0   | 1.1.8     |
| `node_modules/@tybys/wasm-util`                            | 0.10.2  | 0.10.5    |
| `node_modules/@types/estree`                               | 1.0.9   | 1.0.11    |
| `node_modules/@vitest/expect`                              | 4.1.6   | 4.1.12    |
| `node_modules/@vitest/mocker`                              | 4.1.6   | 4.1.12    |
| `node_modules/@vitest/pretty-format`                       | 4.1.6   | 4.1.12    |
| `node_modules/@vitest/runner`                              | 4.1.6   | 4.1.12    |
| `node_modules/@vitest/snapshot`                            | 4.1.6   | 4.1.12    |
| `node_modules/@vitest/spy`                                 | 4.1.6   | 4.1.12    |
| `node_modules/@vitest/utils`                               | 4.1.6   | 4.1.12    |
| `node_modules/chai`                                        | 6.2.2   | 6.3.0     |
| `node_modules/nanoid`                                      | 3.3.12  | 3.3.20    |
| `node_modules/picomatch`                                   | 4.0.4   | 4.0.7     |
| `node_modules/postcss`                                     | 8.5.14  | 8.5.34    |
| `node_modules/rolldown`                                    | 1.0.0   | 1.1.8     |
| `node_modules/rolldown/node_modules/@rolldown/pluginutils` | 1.0.0   | 1.1.1     |
| `node_modules/source-map-js`                               | 1.2.1   | 1.3.0     |
| `node_modules/tinyglobby`                                  | 0.2.16  | 0.2.17    |
| `node_modules/vite`                                        | 8.0.12  | 8.1.6     |
| `node_modules/vitest`                                      | 4.1.6   | 4.1.12    |

### Read-only post-failure compatibility review

Official exact registry metadata retrieved independently: [PostCSS 8.5.34](https://registry.npmjs.org/postcss/8.5.34) declares nanoid ^3.3.20, source-map-js ^1.2.4, picocolors ^1.1.1; Node ^10 || ^12 || >=14. [Nanoid 3.3.20](https://registry.npmjs.org/nanoid/3.3.20) and [source-map-js 1.3.0](https://registry.npmjs.org/source-map-js/1.3.0) exist, have integrity metadata, satisfy those declared ranges and Node 22.22.0; Tailwind node 4.3.0 declares source-map-js ^1.2.1. This is registry metadata compatibility, not successful peer install, audit or test proof. Do not infer security from version ordering alone. The earlier approved exact targets cannot satisfy the new PostCSS declared ranges together.

A second blocker is independently demonstrated by intersecting the observed 39 non-root changed paths with the immutable baseline dependency/optional dependency closure of Cloudflare, Drizzle, tsx and production roots. Intersection: `node_modules/@emnapi/runtime` 1.10.0 → 1.11.1, reached by @cloudflare/vite-plugin, @cloudflare/vitest-pool-workers and Wrangler via sharp's optional wasm dependency. Baseline @img/sharp-wasm32 0.34.5 declares @emnapi/runtime ^1.7.0; Tailwind oxide-wasm32-wasi 4.3.0 declares @emnapi/core/runtime ^1.10.0. [Rolldown binding wasm32 1.1.8](https://registry.npmjs.org/@rolldown%2Fbinding-wasm32-wasi/1.1.8) requires exact @emnapi/core and @emnapi/runtime 1.11.1 and @napi-rs/wasm-runtime 1.1.6. [Rolldown 1.1.8](https://registry.npmjs.org/rolldown/1.1.8) declares Node ^20.19.0 || >=22.12.0. [@emnapi/runtime 1.11.1](https://registry.npmjs.org/@emnapi%2Fruntime/1.11.1) declares tslib ^2.4.0. Shared range compatibility alone does not waive the frozen subtree requirement. The final candidate lock content was not exported; the intersection is based on observed version changes and baseline ancestry, not a complete independent candidate-lock verification.

### Recommended next decision (no execution)

Avoid another blind CI loop. Either explicitly defer incompatible tooling updates with documented residual risk (no production acceptance, retain QA-F03 OPEN), or authorize a narrow evidence-backed scope amendment to qualify the observed normal resolver selections: exact Vite 8.1.6/Vitest 4.1.12, PostCSS 8.5.34/Nanoid 3.3.20/source-map-js 1.3.0 and declared closure in the table, with explicit shared @emnapi/runtime 1.11.1 exception only after validating every parent edge including Cloudflare optional wasm usage. All other frozen paths unchanged; no override, forced downgrade, broad lock rebuild, app/test/UI changes. One additional run only if approved, npm 11.12.1 verified in runner, fresh exact lock/peer/integrity audit, full/runtime advisory classification, full regression and exact tree publication. Reject new unrelated changes, new vulnerability findings or failed mandatory gates. Candidate drift must STOP, not silently expand scope. Consider separately approved platform qualification for optional native/wasm packages; prior Linux-only regression does not prove all platform behavior. No claim of full tooling closure.

| Gate                                            | Result            |
| ----------------------------------------------- | ----------------- |
| Baseline / scope preflight                      | PASS              |
| Verified npm 11.12.1 bootstrap                  | PASS              |
| Direct and conditional transitive resolver exit | PASS              |
| Exact transitive version gate                   | FAIL              |
| Final lock scope / npm ci / peer integrity      | NOT RUN           |
| Fresh full/runtime audit                        | NOT RUN           |
| Format/typecheck/build/full regression/dry-run  | NOT RUN / SKIPPED |
| Derived tree publication                        | NOT RUN           |
| Independent repository parity                   | PASS              |

Manifest and lock remain accepted runtime blobs 70dc24c9466237b79b58ffccb6d5209c44190dde / 047e5bf5d5a28e059ebc76bac8cf14c3752cdba4. No application, test, UI or dependency changes published, no additional CI, RDP, new branch/PR, main merge or deployment. Only approved workflow and Markdown changes. Evidence-only notes not newly format-tested. Two of eight phase deliverables completed; P03 partial. P04 prohibited.

## TOOLING-SCOPE-AMENDMENT approved scope

User approved one consolidated isolated run from `965079a01e282c4c8f552f56c1cc225f690554cd` / `a3b93fad9c299cdec4ba0bdf180520c6a6252550`. Existing ten writable repository paths unchanged. Authorize exactly the 39 non-root lock entries and before/after versions in the preceding observed-candidate table, plus only Vite 8.1.6/Vitest 4.1.12 root dev declarations. No other lock entry metadata or root/top-level manifest drift. Revised transitive targets PostCSS 8.5.34, Nanoid 3.3.20, source-map-js 1.3.0. Shared node_modules/@emnapi/runtime 1.11.1 exception only: prove its exact registry SHA-512 and downloaded tarball integrity; enumerate every candidate dependency/optional/peer parent edge (including optional platform packages), resolve actual lock path and validate range with npm bundled semver. Preserve all other frozen Cloudflare/Drizzle/runtime entries and Hono/Zod pins. Normal direct npm resolution only, no temporary root pins, overrides, fallback or repeat resolution on failure. Hash-verified isolated npm 11.12.1 and Node 22.22.0. Exact 39-path guard, fresh full/runtime audit improvement vs 18/0, npm ci/peer integrity, format/typecheck/build, all 85 existing test files, synthetic fixture, dry-run; same-tree publication only if terminal PASS. Capture diagnostic evidence before gate failures. No workflow changes in exported patch (avoid additional push trigger). No app/test/UI changes, new branch/PR, RDP, merge, deploy, P04 or repeat CI. Preserve prior audit evidence and residual blockers.

## TOOLING-SCOPE-AMENDMENT — terminal acceptance and publication

P03 TOOLING-SCOPE-AMENDMENT ACCEPTED; approved compatible runtime and tooling patches now qualified and published. [Run 46487519827](https://github.com/vibtoolshq/Gitra/actions/runs/46487519827), attempt 1, SUCCESS 2026-11-30 18:46:31 UTC / 2026-12-01 00:46:31 Asia/Dhaka. 7/7 jobs PASS, 500 assertions PASS, one real fixture SKIP. Qualification commit `4fe643215ebecb9a533ec40c80ce89bd3b489de3`, exact qualified tree `07aaff5103fac1a90c2fc22d2fe84184a3187840`. Full npm audit 19 → 18 → 12 (8 high, 4 moderate, 0 critical), runtime 2 → 0 → 0, unique advisory IDs 77 → 51 → 37. QA-F03 residual tooling OPEN; complete P03 risk disposition still pending explicit approval, CF-02 BLOCKED. P04 not started; production NO-GO.

- Approved baseline 965079a01e282c4c8f552f56c1cc225f690554cd / a3b93fad9c299cdec4ba0bdf180520c6a6252550; Scope Lock 98255b937c1ccce94b23eaf95f8d7532c6bdf9fe; trigger bac2d4d90911693e3272c5c7531e0380d76f6ec9 / 5c281e6f42c35aaff8c3373dd01de4338106470c. Trigger tree differs from derived tested tree. Published qualification commit above matches derived tree exactly.
- Ubuntu 24.04, Node 22.22.0, npm 11.12.1 verified in all lanes; hash-verified isolated tarball. One normal direct resolution, no transitive update fallback, temporary root pins or override. Prepare job 142090970449 PASS, exact 39-path guard PASS, approved before/after versions matched, 235 unchanged lock entries plus root declaration, npm ci / npm ls --all PASS. Hono 4.13.16 / Zod 4.6.6 unchanged.
- Shared @emnapi/runtime 1.11.1: all four declared candidate parent edges resolve same root entry, valid via bundled semver. @img/sharp-wasm32 0.34.5 dependency ^1.7.0, @napi-rs/wasm-runtime 1.1.6 peer ^1.7.1, @rolldown/binding-wasm32-wasi 1.1.8 dependency 1.11.1, @tailwindcss/oxide-wasm32-wasi 4.3.0 dependency ^1.10.0. Registry metadata and actual tarball SHA-512 matched sha512-vgj7R3y3Wgx24IQaGPA/R6YFXLHVMOZ0uVEyIQPaWs+rd1AzfEMXlAC22FYwO1XkKR6NPsq7mUandH8oIRdZFw==. No other frozen path changed; Linux regression is not cross-platform native/WASM runtime proof.
- Full audit exit 1 with valid report (12 package rows: 8 high, 4 moderate); production-only audit exit 0 with valid zero report. Unique advisory IDs 37; no new package names under prior audit gate. Artifact [15410223254](https://github.com/vibtoolshq/Gitra/actions/runs/46487519827/artifacts/15410223254), 30636 bytes, GitHub digest SHA-256 0e19ac09f22534cbc6d22aba73dc8e6002c99e3df955eb7a8bc656f4f0149261. Archive not independently downloaded; exported blob bytes and tree separately verified.
- Static 142091484805 PASS format/typecheck/build/credential-free dry-run. Unit-node 142091484715 PASS 16 files/93 + 7 files/43. Auth 142091484648 PASS 3. Worker A 142091484641 PASS 20 files/144; B 142091484596 PASS 20/92; C 142091484712 PASS 20/124 + synthetic 1 PASS, real fixture 1 SKIP. All six lanes independently verified same derived tree; 85 test files, 500 executed assertions, no count drift. No tracked mutation; no deployment.
- Manifest blob 0856e6572314f66bbcbe8db68a4228ae2366c565; lock 212c487177955a835850dfc423fc3b1588b7766f. Independent semantic comparison matched exactly two dev pins and 39 approved non-root paths with root declarations; 235 other lock entries identical. Two Markdown files formatted only (note 16 fenced JS semicolon formatting); no application/test/UI/schema/API source changes. Connector reconstructed 4/4 exported Git blobs and exact qualified tree before non-force branch update. Workflow excluded from patch, no additional CI trigger.
- Prior failed TOOLING-01/TOOLING-RECOVERY evidence preserved. No RDP/PC, branch/PR creation, main merge, production deploy, or P04. Final evidence-only Markdown descendant not requalified; non-note blobs must match immutable qualified tree.

### Remaining 12 package findings

| Package                         | Severity |
| ------------------------------- | -------- |
| @cloudflare/vite-plugin         | high     |
| @cloudflare/vitest-pool-workers | high     |
| @esbuild-kit/core-utils         | moderate |
| @esbuild-kit/esm-loader         | moderate |
| drizzle-kit                     | moderate |
| esbuild                         | moderate |
| miniflare                       | high     |
| sharp                           | high     |
| undici                          | high     |
| wrangler                        | high     |
| ws                              | high     |
| zod (nested dev copy only)      | high     |

Six full-audit package findings removed since RECOVERY-01: vite, vitest, @vitest/mocker, postcss, nanoid, source-map-js. Residuals correspond to previously deferred Cloudflare/Drizzle groups; retain QA-F03 OPEN. Do not equate npm production graph zero with full application security or live production readiness. All approved compatible updates completed; P03 closeout requires explicit residual-risk disposition (or separately authorized coordinated tooling migration qualification). Recommend documenting temporary deferral for non-production development only and proceeding to P04 after user approval; keep production NO-GO until final risk disposition and readiness gates. No automatic dependency migration, downgrade, force, or P04 execution under this approval.

## P03 FINAL-CLOSEOUT — 2026-12-01

P03 implementation CLOSED / ACCEPTED WITH TEMPORARY NON-PRODUCTION DEFERRAL (owner approval 2026-12-01). Three of eight phase deliverables complete: P01 accepted, P02 audit complete with evidence substitution (CI wrapper failed), P03 compatible remediation accepted. P04–P08 not implemented. QA-F03 residual OPEN; CF-02 BLOCKED; production NO-GO. No production risk waiver.

- Owner-authorized documentation checkpoint: `0f506f73eb365d7c00d935cf7a4a1a0d56ae7eaf` / `582eff77e0ff1beed6f34a1e604dad565095243d`; existing candidate `qa/baseline-qa-01`, PR #1; frozen main `a14fa71f3b9a603a4e79fd76b08d666ecbebf114`.
- Immutable qualification: `4fe643215ebecb9a533ec40c80ce89bd3b489de3` / `07aaff5103fac1a90c2fc22d2fe84184a3187840`; [CI 46487519827](https://github.com/vibtoolshq/Gitra/actions/runs/46487519827), 7/7 terminal jobs independently checked success; 500 PASS / 1 real fixture SKIP per existing qualification record. GitHub compare confirms checkpoint is one descendant with only four Markdown paths changed. No fresh CI or production runtime proof.
- Full audit 12 package findings (8 high, 4 moderate, 0 critical), runtime audit 0, 37 unique advisory IDs. Residual Cloudflare/Drizzle tooling findings temporarily deferred **only for non-production development**, not fixed, suppressed or accepted for production. Reassess before P08 or earlier if exposure changes; coordinated migration requires separate approval. Keep QA-F03 OPEN. No dependency migration, downgrade, override or audit bypass.
- CF-02 real fixture remains BLOCKED; PR-F01/PR-F02/CF-04 remain OPEN for P04; P06–P08 runtime/staging/final gates outstanding. No merge, deploy, source, dependency, workflow or test change under closeout.
- Next: proposed P04 only, separate approval required. Maximum 12 named paths from note 10 (six source/test/hygiene paths, two phase notes, three trackers, one conditional workflow). Reproduce before patch; preserve expected 4xx, JSON/HTML and Git framing, S3 signing/timeout/budget, R2 path and examples. Mock-only redirect/network/timeout evidence, dummy ignore paths; no external requests or live credentials. No new test endpoint or out-of-scope fixture injection. One isolated CI after approval; existing 500 assertions must remain, new tests counted separately, real fixture still SKIP unless independently authorized. STOP on drift or mandatory gate failure. Final closeout commit is documentation-only, not a new CI-tested tree.
