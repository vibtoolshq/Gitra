# STEP 01 — causal diagnostic checkpoint (2026-12-05 UTC)

Owner approved isolated Personal-02 Cloudflare diagnostics, synthetic data, distinct resources, Free tier / USD 0 incremental cost, backup/restore/cleanup, no live change. This is existing STEP 01, not a new phase. Authorization is retained; no repeated authorization needed. No main merge, deployment, PATCH 02, new branch or PR. Production NO-GO.

Verified diagnostic commit: `871e5dd818d33611559a5aab5eb5e71d359cf320`; tree `4ff26a0cd683c1d2546d2fb09ff52861c6e7142c`. Parent af05d4a56cd22a437d0afd209127f1247c6b822e. Main remains a14fa71f3b9a603a4e79fd76b08d666ecbebf114; PR #1 draft/unmerged. 604 tracked blobs, 76 tree directories, 680 recursive entries. Only workflow modified; 603 other blob identities preserved.

Retained corrected candidate tree f8ebead39626dcab577b7447ce7eca22e9f31090; artifact 15917941106 unchanged. ZIP SHA256 fb527e17df8a87fb4bdc1a991b11af9bd3c5ed51f19376ba2a5d07e3c1d1e641. Actual fresh hosted full checkout and apply --check --index / apply --index reproduced exact candidate tree; prior index-only recovery limitation resolved. No new source or lockfile changes, no new sealed candidate.

[Diagnostic run 47519923269](https://github.com/vibtoolshq/Gitra/actions/runs/47519923269), job 145673742283, terminal FAILURE (native assertion); setup/recovery/evidence upload PASS; previous matrix jobs SKIPPED. [Artifact 15931919162](https://github.com/vibtoolshq/Gitra/actions/runs/47519923269/artifacts/15931919162), 57423 bytes, SHA256 d06a5ac3fd42e5d985083ddcd7601bb5ac079a3d9db1cf578c25966fa72c4634; downloaded ZIP CRC and 29/29 internal checksums independently verified. One authorized hosted cycle consumed (1/1); focused recovery unused (0/1). This is diagnostic evidence, not full qualification.

## New causal findings

F02: two of three Free Wrangler async held-lease scenarios pass 23/23 each, third reproduces native v0 timeout. Control v0 32 ms, observed A 31 ms; observed B 60037 ms. Same application module SHA256 27a34059debceb764678fda970158ed19e755a7530ec54c5b6f40410bc8cffbe. Failed request ID 586d7be4db7afa9f34d45692: native starts at 1796473814182; front/DO proxy ingress, forward, forward-error, requeue all at 1796473814190 (+8ms), queue ready, target port 38243. Native timeout at 1796473874219; proxy forwards to same port at 1796473874227; actual Worker arrives at 1796473874229, DO RPC 2ms, response 200 at 1796473874244. Native socket PID 3187 local 56726 to proxy 38761 remained ESTAB for 549 samples; server counterpart PID 3122 observed; socket telemetry does not establish first internal exception. Busy push 503 Retry-After 10, lease/ref and cleanup/revoke evidence preserved. No application receive logic change, no retry addition, no timeout relaxation.

Confirmed 60-second stall amplifier: Wrangler 4.90.1 ProxyWorker misclassifies forwarding error on nonroot URL by comparing full href against origin-root href, queues GET/HEAD until subsequent activity; same port and observed retry queue prove local proxy delay rather than application/DO processing. Upstream merged [PR 14593](https://github.com/cloudflare/workers-sdk/pull/14593), merge 02232f348002d8dc002c108ac7095119d34d1b35, fixes comparison; [PR 15252](https://github.com/cloudflare/workers-sdk/pull/15252), merge 682cd44fcd18940e143b2c63bb7ebf17f3254531, improves transient proxy failures for idempotent requests. Initial forwarding error/socket mechanism still not fully established; corrected toolchain not yet qualified. Do not label F02 fully fixed.

F03: historical full audit 12 (8 high, 4 moderate), runtime-only 0. New exact installed drizzle-kit 0.31.10 manifest includes @esbuild-kit/esm-loader ^2.5.5; seven top-level distributed JS files inspected, zero esbuild-kit/esm-loader string hits; tsx references in api.js/api.mjs/bin.cjs (3/3/52). This narrows reachability inquiry but is not proof of unreachability or an independent waiver. No new audit or approved disposition. Official published Wrangler 4.129.1 pins Miniflare 5.20260907.0-alpha, and 4.171.0 pins 5.20261201.0-beta; not silently authorized under stable-toolchain scope. Earlier compatible scratch upgrade graph still had 8 full audit findings. Other registry probes returned 429. No arbitrary override or prerelease adopted. Need a supported, scope-compatible correction plus actual security qualification; genuine independent review remains absent.

F04/F05: live deployment/version unchanged; original deployed commit and lock evidence still absent. Personal-02 resource reads work but subscriptions, billing usage and spend policies GET return 403 / missing billing:read. Account/Worker labels are not proof of billing plan. R2 metrics: 6 Standard published objects, payload 3311 bytes, metadata 96; 30-day GraphQL adaptive operations 82 (Nov 5 12:00 to Dec 5 12:00 UTC), not authoritative billing-cycle totals. Cannot certify actual Free subscription and zero incremental charge. No temporary resource or remote deployment created, no backup/restore/cleanup executed because preflight not satisfied. No live mutation; no secrets retrieved. Need authoritative dashboard subscription/usage evidence or Billing Read permission if available, plus verified exact candidate deployment artifact and safe isolated binding/credential path. This is a prerequisite, not another request for the already-granted owner authorization.

## Resume and disposition

STEP 01 OPEN, F01/C05 retained and recovered, F02 causal diagnosis advanced but correction unqualified, F03 unresolved, F04/F05 unresolved. S01 recovery PASS; S03 new causal evidence captured; S04/S05/S06 incomplete; S07 full matrix NOT RUN; S08 evidence checkpoint only. Preserve remaining focused recovery for demonstrated compatible upstream correction/isolated diagnostic once prerequisites satisfied. No speculative source edit, duplicate unchanged CI, production gate bypass, or PATCH 02. Original accepted regression and fixture evidence preserved as historical, not fresh passes. No production readiness declaration.

## Scope lock
No extra paths. Workflow-only executable delta, original 13 conditional paths and nine documentation paths remain controlling. One focused recovery remaining, conditional on actual evidence and compatibility; no blind rerun.

---

## Prior checkpoint (preserved verbatim)

# Latest owner-approved STEP 01 execution checkpoint — 2026-12-05 UTC

**STEP 01 OPEN / PRODUCTION NO-GO.** Existing owner approval for S01–S08 received on HEAD 88396229b5112db72601eb8fbf9c70539f0070bf, tree 5bd3e932a36e782301009625d5cc3be59da6ab8f. No new phase, branch or PR. Only 13 conditional executable and nine documentation paths permitted. The current execution advances actual artifact recovery and read-only forensic verification; it does not establish a new application correction or new runtime acceptance. All new executable changes = 0. One consolidated hosted qualification and at most one materially evidence-driven focused recovery remain UNUSED under this approval. Prior failed cycles are historical, not this allowance. Do not ask owner to repeat this approval. STEP 02 not started. No live mutations, PC builds, main merge, release, paid resources or deployment.

## Source and retained artifact identity

- Canonical vibtoolshq/Gitra, qa/baseline-qa-01. Entry HEAD/tree exact via PR #1 and Git commit API. PR draft/unmerged; main a14fa71f3b9a603a4e79fd76b08d666ecbebf114 unchanged, 604 tracked QA blobs, 76 directories, recursive 680.
- Retained candidate: f8ebead39626dcab577b7447ce7eca22e9f31090 (isolated Git tree, NOT published commit); artifact [15917941106](https://github.com/vibtoolshq/Gitra/actions/runs/47484340644/artifacts/15917941106).
- Actual binary download via GitHub artifact connector, 3090555 bytes, ZIP SHA256 fb527e17df8a87fb4bdc1a991b11af9bd3c5ed51f19376ba2a5d07e3c1d1e641. ALL.SHA256 77/77, SHA256SUMS 6/6, BLOBS.SHA256 42/42, Git blob IDs 42/42, candidate index SHA256 5e7496ee391423dab585e253efddd749326106bfa6e4e5261d3d523606c3d197, archived patch SHA256 d7469e30d80fb182a6bc320b5b41d5932571d641251434d3a5e431ff71ae01a0. Candidate index has 606 entries.
- Fresh independent scratch Git index reconstruction: write-tree --missing-ok exactly candidate; reverse apply --cached recreates base tree eda45c4db7cdaf0d4cf2e0bc6bb4faa773f47f36 (604 entries), matches Git API for base commit 1d0cbd5be5b8afc99b5f099b9ffdc3e6cf7af125. Forward apply --cached recreates exact candidate and byte-identical index. 42 archived changed paths (40 M, 2 A), 564 protected original entries unchanged, no existing mode changes. All 42 paths in recorded historical 80-path inventory, not new write authorization; exact old/new full-index patch ledger in note 25. Original trigger 1ea2a264dbf2fc399d25e35dcb47ad1469eb8dd0 is not patch base. Scratch Git index proof, not a full project checkout/build or fresh test. Initial --index check in sparse scratch failed index/worktree consistency; index-only reverse/forward proof succeeded; no actual project checkout or source mutated. Full checkout replay still mandatory in hosted job preflight.
- Actual fixture binary download 15788045221, 50116364 bytes, SHA256 2fce71e883874f57fba439611a83c2b44b418d1f07f69ae309ae91f303b1afdc. Pack 48234492 bytes SHA256 ea55059927ebfe8bd9007699265d54c315b69f34d909c0e59f17a3df9748efef; idx 1881552 bytes SHA256 4c61809a8e32a535d437ff46de17f3d1ee37c867a02556c4ed337da7ea2c7bb2, both match recorded provenance. No fixture rerun. Prior 67160 objects, 56871 deltas, depth 50, native idx equality and 2630 subrequests per mode retained historical evidence.
- Actual diagnostic artifact 15919895646, 2748632 bytes, SHA256 1d10f56d22be1208c995ee5bc3242887d0f91b9361b2b725240b20045a449573; 61/61 internal checksums freshly PASS. Diagnostic only, not a candidate. Historical CI 47484340644 FAILURE 11/14; 47488637647 FAILURE causal gate. Last pre-execution doc run 47506970341 SKIPPED. No fresh application CI here.

## Execution and next gate status

| Step / item | Actual status |
| --- | --- |
| S01 | VERIFIED archive ZIP, patch/index round trip, fixture bytes, lock, approved entry baseline; hosted full checkout replay still required before qualification |
| S02/F01/C05 | Existing candidate correction recovered and source postimages verified; live correction not deployed; historical regression only |
| S03/F02 | PARTIAL causal forensic reanalysis complete for available archived evidence; exact mechanism unproven |
| S04 | BLOCKED evidence-backed correction; no application or harness write |
| S05/F03 | BLOCKED secure complete graph or genuine independent risk disposition |
| S06/F04/F05 | PARTIAL source repo/branch/version confirmed, exact checkout and live lock unresolved |
| S07 | NOT RUN; both authorized CI allowances unused, avoid known-unqualifiable run |
| S08 | Evidence checkpoint only; no newly qualified candidate; retained tree unchanged |
| STEP 02 | NOT STARTED |
| Final steps accepted | 0/2, production NO-GO |

Previously verified 520/520 regression, 452/452 normal runtime, 60/60 Queue fault, 10/10 task controls (overlap), fixture 5/5 + separate 1/1 confinement remain historical. No new functional feature or fix implemented; preserve actual code. No application test/build/CI executed, no local PC/RDP access, no new phase. Only existing documentation updates authorized. QA push may create skipped record due non-trigger commit prefix. No final acceptance. No new candidate published or sealed.

Resume existing approval (do not repeat): once materially new causal transport evidence/qualified correction and genuine independent security disposition or demonstrably secure compatible graph are available, verify latest docs-only descendant and exact retained tree; execute the remaining in-scope work under existing 13+9 path lock and unused hosted allowance. If owner elects actual Cloudflare isolation, authorize separately concrete Free-tier disposable target, exact distinct resource names/IDs, workers.dev only, no production bindings, $0 incremental budget subject to quota preflight, synthetic-only data, distinct secret store, backup destination/retention and restore/cleanup authority. No paid provision; no production workflow dispatch. External diagnostic is within existing STEP 01, not STEP 02. Exact original deployment checkout evidence or independent documented historical provenance disposition needed as applicable. If materially new evidence absent, do not rerun. Preserve all historical evidence.

## R01/F02 actual comparative forensic reanalysis

Freshly read all eight verified diagnostic scenario records, not a rerun. All eight rejected native push traces reported incomplete=true, chunked=true, requestBodyUsed=false at Worker response-ready, and client trace connectionClose=false; next v0 begins 0–1 ms after push end in all eight. These factors are shared by seven successes and the one timeout; none alone identifies the discriminator. Prior worker wrapper returned connectionClose=true but native traces do not establish delivery. No actual socket-owner/ProxyWorker ingress/forward-dispatch timestamp exists in retained bounded state counts. No justification to drain body, modify lease, force connection headers, switch to direct fallback or increase timeout based solely on these data.

| Tier/mode | v0 duration ms | Native start to user Worker arrival ms |
| --- | ---: | ---: |
| Free Wrangler sync | 21 | 7 |
| Free Wrangler async | 60020 timeout | 60030 |
| Free direct sync | 16 | 6 |
| Free direct async | 20 | 6 |
| Paid Wrangler sync | 20 | 7 |
| Paid Wrangler async | 29 | 9 |
| Paid direct sync | 15 | 6 |
| Paid direct async | 20 | 7 |

Failed Free Wrangler async: Worker arrived 10 ms after native termination; DO 1 ms, response 19 ms; actual held lease 503 Retry-After=10, native v1/v2 and direct DO expected ref match, direct legacy complete 248 bytes in 22 ms. Cleanup/revoke passed. 7/8 complete scenarios; direct 4/4, Wrangler 3/4. Existing guard correctly stopped final matrix; no definitive app or upstream fix established. Upstream workers-sdk #15203, #15709, #15819 and workerd #7634 describe related early-response/proxy reset conditions; not proof of this exact pre-Worker 60-second stall. Current public reports do not establish a stable same-cause correction. No speculative code delta.

Next diagnostic must be materially different: exact same built-module hash and synthetic repo, record credential-free actual front-proxy ingress, queue/forward dispatch and return events correlated by bounded diagnostic ID, plus TCP tuple/socket owner and native process start/end; compare unmodified control and causally justified correction, preserve real native Git, 503/Retry-After, ref integrity, recovery, revocation, exact 60s assertion. Inspect exact installed ProxyWorker module and anchors first; no unverified in-run rewrite, no repeat old eight scenarios with identical instrumentation, no direct fallback acceptance. Alternatively obtain separately authorized isolated actual Cloudflare comparison of exact uninstrumented candidate to distinguish emulator-only condition. A pass without reproduction is not causal proof. Do not schedule the full matrix when mandatory security/transport prerequisites cannot be met. No new CI consumed.

---

<!-- Prior checkpoint preserved below; newer status above controls. -->

# Two-patch implementation roadmap and exact scope lock

**2026-12-05 — owner-requested documentation-only continuation plan. PRODUCTION NO-GO.** This section supersedes conflicting current-state claims below, not historical evidence or approvals. Existing FINAL-PRODUCTION-01 STEP 01/02 only; 0/2 final steps accepted. No executable work authorized by this record. Prior one-run allowance consumed. Source/candidate/live identities are distinct. No main merge or deployment.

## Proposed exact future Scope Lock (not execution approval)

STEP 01 / PATCH 01: 13 executable paths maximum, listed below. First two harness/workflow paths may change only with proven diagnostic need. Next seven source/test paths conditional on reproduced causal ownership, not an instruction to redo existing protocol/C05 fixes. Last four dependency/tooling paths conditional on compatible, peer-clean security remediation; preserve exact lock if no approved alternative. All paths exist on QA except test/scripts/final-production-acceptance.mjs, which exists in retained candidate per prior artifact evidence; recover it rather than invent it.

- .github/workflows/baseline-qa-01.yml
- test/scripts/final-production-acceptance.mjs
- src/worker/git/core/protocol.ts
- src/worker/git/receive/streamReceivePack.ts
- src/worker/routes/git.ts
- src/worker/do/repo/refs.ts
- src/worker/do/repo/repoDO.ts
- test/info-refs.worker.test.ts
- test/streaming-receive.worker.test.ts
- package.json
- package-lock.json
- vite.config.ts
- test/tsconfig.json

STEP 02 / PATCH 02: 5 executable paths maximum; first two for qualified acceptance only, remaining three for proven deployment identity/secret/upgrade safety. No automatic production workflow change or dispatch. Proposed new upgrade-mode behavior must fail before any provisioning, secret generation, migration, or upload on identity mismatch. These three deployment files are a conditional scope amendment to earlier 19-path maximum, subject to owner approval, not an active authorization.

- .github/workflows/baseline-qa-01.yml
- test/scripts/final-production-acceptance.mjs
- scripts/cf-auto-deploy.mjs
- scripts/cf-auto-deploy-lib.mjs
- test/cf-auto-deploy.node-test.ts

Shared documentation scope (9 exact existing paths, this turn documentation only):

- notes/18-FINAL-PRODUCTION-01.md
- notes/19-FINAL-TWO-STEP-BASELINE.md
- notes/20-FINAL-TWO-STEP-FORENSIC-REPORT.md
- notes/21-FINAL-TWO-STEP-ROADMAP-AND-SCOPE.md
- notes/22-FINAL-TWO-STEP-EXECUTION-LOG.md
- notes/23-FINAL-TWO-STEP-ERROR-HANDLING.md
- notes/24-FINAL-TWO-STEP-ACTUAL-STATUS.md
- notes/25-FINAL-TWO-STEP-EXACT-PATCH-REFERENCE.md
- notes/CURRENT-BASELINE-AUDIT-AND-FREEZE.md

Unique future executable maximum: 16 paths, plus 9 notes. All other paths read-only, including UI/UX, schema/migrations, pack indexer, fixture bytes, auth flows, storage adapters, Wrangler templates, production workflow, original mirror and main. An executable path listed does not mean it needs a change. No wildcard permissions. Candidate replay is separate from new remediation: replay only immutable patch.diff on exact historical patch base, independently validate SHA256, each old/new blob, file/mode inventory and exact 606-entry tree, list each path and reconcile with previously approved scope. The historical 80-path union is not blanket authority. Current connector cannot read ZIP bytes; do not publish any candidate until this entry gate passes. If archive contains unexpected paths or a newly proven owner falls outside these 16, stop that mutation and obtain one consolidated exact amendment, continue independent allowed work. No guessed executable diff. Production source change only on causal proof.


## Existing STEP 01 / PATCH 01 — consolidated correction and technical qualification

1. Verify new documentation-only descendant, original base, exact retained archive, index, full patch and fixture before any executable write. Recover candidate privately with checksum and tree proof; do not apply patch on QA HEAD. Produce exact recovered per-path old/new blob ledger, compare all protected entries and reconcile prior authority. Archive recovery failure is a hard stop, not a reason to reconstruct approximately.
2. Recover F01/C05 existing correction; focused protocol/metadata regression only on new candidate as necessary, not reimplement. Verify valid empty unborn HEAD vs metadata RPC failure, v0/v1/v2 discovery and full native fetch/clone semantics, Vary and no-store behavior, ref/pack integrity.
3. R01: use already retained diagnostics, inspect actual proxy forwarding, request/body/response lifecycle and native socket ownership with same built-module hash; capture correlation at proxy ingress, forwarding, Worker arrival, response return, client termination. Require real held lease and expected busy 503/Retry-After=10 and valid unchanged refs. Prefer authorized disposable uninstrumented Cloudflare comparison to distinguish hosted vs local failure if exact instrumentation is unavailable. No blind async rewrite, blanket body drain, timeout increase, retry of rejected push, or silent direct Miniflare fallback. If environment-only established, record exact evidence and obtain explicit independent qualification disposition; don't waive local gate. If not reproduced, don't claim fixed. Only modify source/harness with causal red/green proof.
4. F03: obtain exact archived audit/lock, enumerate advisory/package paths, runtime vs dev and actual reachability. Test only stable compatible secure graph, strict peer resolution, no force npm audit fix, no downgrade/bypass. If graph unavailable, authorized independent reviewer must disposition exact tree/lock/audit, reachability, controls, risk owner, expiry and remediation trigger. Existing comment not approval. Preserve runtime 0; audit after final graph.
5. F04/F05: retrieve trusted build checkout evidence/lock from owner or independently verifiable source-to-artifact mapping. Never infer commit from current main, Worker ETag or test repository ref. If unavailable, historical source remains UNKNOWN and live audit cannot be asserted clean; record risk and independent release-gate decision, use new exact candidate provenance. No rebuild merely to guess history.
6. Before dispatch, validate artifact inputs, actual trigger gate, all anchors, syntax and expected test counts. One consolidated hosted cycle; propose at most one evidence-driven focused recovery in STEP 01, with owner approval of budget before execution; no unchanged reruns. Preserve historical successes, require new final candidate exact relevant regression/normal runtime/fixture/Queue/Inline and security evidence. If candidate changes after tests, invalidate affected acceptance. No final seal on failed guard. Freeze corrected qualified candidate and actual diff before STEP 02, no main publication.

Exit: recovered exact tree plus causally justified delta; static/typecheck/build/dry-run, 520 regression baseline and 452 normal runtime preserved, fixture and queue/inline assertions all pass or separately documented mandatory independent disposition where permitted; R01 and QA-F03 closed on evidence, exact new source/build identity established. Stop if mandatory prerequisites unresolved. No promise that two patches guarantee all unknown defects will close.

## Existing STEP 02 / PATCH 02 — deployment safety, hosted acceptance and release preparation

1. Before any Cloudflare write, owner expressly authorizes account, tier/budget, unique disposable Worker/D1/KV/R2/Queue/DO resources, test URL, secret store, backup destination/retention, migration/restore/rollback/cleanup. Correct account access resolved, authority not inferred. No paid resources without consent. Distinct synthetic data only; no production Git mutation. If stage needed for STEP 01 causal comparison, use this same preflight under explicit owner permission, not a third phase.
2. Compare expected active version, exact account, service, domain, binding identities, queue consumers, DO namespace/class/migrations, existing secret names, workers.dev/preview flags before generating any config. Separate target Worker name from existing resource names; fail closed on mismatch, missing resource/secret, unintended creation/rotation, wrong domain or stale active version. Preserve all metadata; explicit initial install remains unchanged. In upgrade mode require expected resource IDs, no ensure-create fallback. Revalidate before apply. Dry-run must not mutate.
3. Use test/cf-auto-deploy.node-test.ts to prove initial install vs upgrade behavior, wrong Worker name, explicit resource mapping, wrong account/ID, missing existing secret, stale version, no mutation on failed preflight, repeat deployment, domain/preview preservation. Separate build/upload and migration compatibility; stage prebuilt exact artifact; migration order must be compatible with old/new Worker and approved backup. Stop on any failure; no blind repeat.
4. Establish consistent backup at agreed quiescent/checkpoint boundary, authorized encryption/retention, count/hash manifests for D1/DO/R2/KV + refs/object catalog and queue/config state; use supported restore procedure in disposable environment. D1 Time Travel not whole-app backup; DO state requires actual supported export/restore evidence. Secret values must stay in authorized store, no logging. Validate restoration including users/auth and native git fsck/refs/object byte hashes, no copy of private live data without express authority. If backup cannot restore DO/repositories, block release. Code rollback and data recovery distinct; never roll back a Worker against incompatible migrated data.
5. Actual hosted candidate native Git v0/v1/v2 clone/push/fetch/pull, incremental byte equality/fsck, private anonymous/read/write/PAT revoke/RBAC, real controlled lease busy/read/release/recovery, Queue/Inline success/retry/replay, large immutable fixture, browser/a11y and cleanup; no weaker assertions. Preserve Free/Paid and Queue/Inline distinctions; paid hosted execution only within authorized budget. No instrumented local wrapper in live artifact. Record evidence tied to exact artifact, resource identities and timing.
6. Final exact candidate full mandatory matrix only once after combined changes, plus at most one evidence-driven focused recovery proposed within STEP 02; no existing CI dispatch blindly, no reused stale results. Final freeze, build artifact digest and source identity, security disposition, backup/restore, cleanup and independent review. Stop NO-GO on any unresolved mandatory gate. No automatic merge/deploy/release; separate owner approval for main/production and verify auto-build risk. Rebuild/deploy exact accepted source/artifact only, with pre/post resource identity and smoke/integrity comparison and rollback plan.

Exit: all mandatory technical, security, actual hosted and upgrade/recovery gates satisfied on exact accepted candidate; final decision recorded. Target 2 patches, 0 new phases. No extra cycle without materially new evidence/explicit authorization. Production rebuild is a subsequent separately authorized action, not a guaranteed consequence of two patches.

---

<!-- Preserved previous checkpoint and historical ledger; do not treat older approvals as current. -->

# Latest authoritative checkpoint — final transport causal comparison

**NO-GO. Existing GITRA-FINAL-PRODUCTION-01 remains OPEN.** No new phase, branch, PR, release, deployment or unqualified publication. Current owner approval: maximum 19 exact paths; historical named inventory 80, unchanged. Scope lock 95fc97a60648a6a504d3ab95837fcf92bb634cab / e664b3614468f32bbc221754eb37c397b31ccc06. Starting branch 7ade35c2afac3e475116c3739d8a11e8022619cd / b657e5b51f75d0117bfce367a43ba6ae3f1a8235. Workflow-only trigger a5cb6d7097ee18924a83bb5ca932fa903b63123a / 9ba29056f81fda2baee7bc568b74f50b232e2788. Main a14fa71f3b9a603a4e79fd76b08d666ecbebf114 unchanged; PR #1 open/draft/unmerged; reviews 0.

## Preserved authoritative isolated candidate
Tree f8ebead39626dcab577b7447ce7eca22e9f31090; artifact 15917941106; ZIP SHA256 fb527e17df8a87fb4bdc1a991b11af9bd3c5ed51f19376ba2a5d07e3c1d1e641; index SHA256 5e7496ee391423dab585e253efddd749326106bfa6e4e5261d3d523606c3d197; patch base 1d0cbd5be5b8afc99b5f099b9ffdc3e6cf7af125 / eda45c4db7cdaf0d4cf2e0bc6bb4faa773f47f36; original trigger 1ea2a264dbf2fc399d25e35dcb47ad1469eb8dd0. Independently reconstructed 606 entries, 42 Git blob IDs and 77 archive checksums. Live Drive prior handoff and root file SHA256 values matched local readbacks. No candidate resealed: new run artifact does not have identity.json/tree.txt/patch.diff; never recover it as a candidate. Previous full matrix 47484340644 stays historical on f8eb tree: 520/520 regression, 452/452 normal runtime, fixture 5/5 plus independent confinement, 2630 subrequests both modes, both Queue fault suites 30/30; two Inline faults and security lane failed. Original fixture 15788045221 SHA256 2fce71e883874f57fba439611a83c2b44b418d1f07f69ae309ae91f303b1afdc unchanged.

## Single approved hosted cycle — actual evidence
Run 47488637647, job 145576032835, terminal FAILURE; full local-qualification matrix SKIPPED by mandatory pre-seal causal guard. API 2026-12-05T06:23:01Z to 06:25:31Z. Evidence artifact 15919895646, ZIP SHA256 1d10f56d22be1208c995ee5bc3242887d0f91b9361b2b725240b20045a449573, 61/61 internal checksums independently verified. Exact installed Wrangler 4.90.1, Miniflare 4.20260508.0, workerd 1.20260508.1, Undici 7.24.8 verified; source inspection at wrangler@4.90.1 confirms separate front ProxyWorker and user-runtime Miniflare instances, proxy fetch forwards Request and Response streams; unstable_getMiniflareWorkerOptions converts exact Wrangler config for direct native HTTP listener. Current upstream issue reports are contextual, not Gitra RCA. No new stable secure graph demonstrated; no repeat of rejected migration. Static preflight verified exact transformation anchors against archived harness, 14 inline JS blocks and new helper syntax, prep shell syntax with JS bodies separately checked; full hosted formatting/node-check/selftest ran before comparisons. No personal PC/RDP use this turn. Prepared two-path in-run harness/workflow correction; only workflow trigger published, no production source/dependency changes; temporary harness not sealed or published.

| Tier | Wrangler sync | Wrangler async | Direct sync | Direct async |
| --- | --- | --- | --- | --- |
| Free | 23/23 PASS; v0 21ms | 16/18 recorded, v0 60020ms timeout | 23/23 PASS; 16ms | 23/23 PASS; 20ms |
| Paid | 23/23 PASS; 20ms | 23/23 PASS; 29ms | 23/23 PASS; 15ms | 23/23 PASS; 20ms |

7/8 complete scenarios passed; direct 4/4, Wrangler 3/4. All 8 server-group/listener/persistence cleanup checks PASS; 4/4 asynchronous scenario lifecycle evidence shows no residual process-group members (including failed native command). Exact same original built-module SHA256 within each tier. Actual successful scenarios preserve v0/v1/v2 native Git, actual held lease busy 503/Retry-After=10, correlated source/rendered receipts, unchanged ref, release, recovery push/fetch/fsck, PAT revoke. Failed Free Wrangler async native diagnostic ID 1b9ec7ad3372c50f09fdfa7a: prior rejected push ends 1796451828325, v0 starts 1796451828326, ends 1796451888346 (60020ms; timeout SIGTERM; no recorded HTTP response; zero residual/remaining process-group members), Worker request arrives 1796451888356 (60030ms after native start, 10ms AFTER native termination); DO getHeadAndRefs 1ms; HTTP 200 response-ready/return at 1796451888375 (19ms after Worker arrival). Prior receive POST had unread body (requestBodyUsed false) when 503 returned at 1796451828314; native push had ended normally with exit 1 and no process-group remainder, v0 starts 1ms after push termination. Independent direct HTTP diagnostic returned valid 248-byte complete advertisement/expected OID in 22ms; native v1/v2 and direct DO ref match while receiving. 292 bounded TCP state samples; ESTAB counts observed across stall, no payload/packet-level attribution or exact socket owner proven. Prior unread-body observation also occurs on successful paths; not sole cause. No data corruption/ref mutation observed.

Causal conclusion: delay is BEFORE actual user Worker request arrival (not a slow DO read or slow response generation). Async process supervision did not eliminate failure; original sync controls passed both tiers. Direct native listener passed all four but mixed Wrangler results do not establish deterministic proxy-specific mechanism or a reliable causal correction. Do not claim root cause closed, direct fallback qualified, or new sealed candidate. Strict matched-red gate rejected comparison (both original sync reds not reproduced); no final matrix, no extra CI. The pre-seal design was intentionally conservative, and requiring both sync controls to fail is not a general valid reproduction requirement for intermittent bugs; no guard weakening or retrospective acceptance. Preserve results for materially different transport investigation, not repeated unchanged CI.

## Security and external prerequisites
Fresh independent audit in this run despite causal failure: peers exit 0, full exit 1 (8 high/4 moderate), production exit 0 (0 findings). Full audit SHA256 e46ba650ab1bfac49eed05b1d30acc4240f6b0b39c78d9ab4ecc3bac3bc3b05f, runtime audit 6fee1e5342c9c657dba72162da744c51160945c6a94b5c57db9d521fd7b526c1, retained lock 730ad644c064d4f0cf7a6e02d68da1906ea9346a58a625a113e0654e7ea1c805. Independent review count 0. Existing exact f8eb request https://github.com/vibtoolshq/Gitra/pull/1#issuecomment-7432753018 remains a request only. No self-approval. Actual Cloudflare staging NOT RUN: owner must authorize account/tier/max budget, unique disposable Worker, D1, KV, R2, Queue IDs, URL, secret store, backup destination/retention, migration/restore/rollback/cleanup permissions. No production access/mutation; use exact uninstrumented candidate and actual native Git, data integrity and recovery. Worker version rollback alone is not data restoration. Existing deploy workflow targets production and must not be dispatched for staging. Final acceptance/publication remains blocked. One authorized run consumed; no further run or speculative source changes under this approval.

## Resume trigger
Do not ask owner to repeat unchanged approval. Preserve pre-seal evidence and existing candidate; require materially new transport evidence/correction (e.g., upstream-confirmed fix with compatible stable toolchain or controlled forwarding isolation reproducing intermittent failure with exact request/socket attribution and demonstrating correction without retrying a failed mutation), or independently authorized disposable real Cloudflare acceptance to distinguish emulator-only behavior. New scope/CI authority only when needed. Never waive native Git assertions, security or staging requirements. Main stays unchanged.

---

# Owner-approved final transport causal remediation — scope lock

Anchor 7ade35c2afac3e475116c3739d8a11e8022619cd / b657e5b51f75d0117bfce367a43ba6ae3f1a8235. Recovered isolated tree f8ebead39626dcab577b7447ce7eca22e9f31090, artifact 15917941106, ZIP SHA256 fb527e17df8a87fb4bdc1a991b11af9bd3c5ed51f19376ba2a5d07e3c1d1e641, index SHA256 5e7496ee391423dab585e253efddd749326106bfa6e4e5261d3d523606c3d197. Verified 606 index entries and 42 Git blobs. Current exact 19-path maximum (conditional production/dependency changes require actual proof):

- `.github/workflows/baseline-qa-01.yml`
- `test/scripts/final-production-acceptance.mjs`
- `src/worker/git/core/protocol.ts`
- `src/worker/git/receive/streamReceivePack.ts`
- `src/worker/routes/git.ts`
- `src/worker/do/repo/refs.ts`
- `src/worker/do/repo/repoDO.ts`
- `test/info-refs.worker.test.ts`
- `test/streaming-receive.worker.test.ts`
- `package.json`
- `package-lock.json`
- `vite.config.ts`
- `test/tsconfig.json`
- `notes/21-FINAL-TWO-STEP-ROADMAP-AND-SCOPE.md`
- `notes/22-FINAL-TWO-STEP-EXECUTION-LOG.md`
- `notes/23-FINAL-TWO-STEP-ERROR-HANDLING.md`
- `notes/24-FINAL-TWO-STEP-ACTUAL-STATUS.md`
- `notes/25-FINAL-TWO-STEP-EXACT-PATCH-REFERENCE.md`
- `notes/CURRENT-BASELINE-AUDIT-AND-FREEZE.md`

Historical named inventory union 80 paths (not authorization):

- `.github/workflows/baseline-qa-01.yml`
- `.github/workflows/deploy-cloudflare.yml`
- `AGENTS.md`
- `README.md`
- `docs/CLOUDFLARE_DEPLOY.md`
- `notes/10-PRODUCTION-PHASE-ROADMAP.md`
- `notes/11-PRODUCTION-PHASE-EXECUTION-LOG.md`
- `notes/12-PRODUCTION-ERROR-HANDLING-INVENTORY.md`
- `notes/13-PRODUCTION-ACTUAL-STATUS.md`
- `notes/16-P03-DEPENDENCY-REMEDIATION.md`
- `notes/17-P04-ERROR-SECURITY-QUALIFICATION.md`
- `notes/18-FINAL-PRODUCTION-01.md`
- `notes/19-FINAL-TWO-STEP-BASELINE.md`
- `notes/20-FINAL-TWO-STEP-FORENSIC-REPORT.md`
- `notes/21-FINAL-TWO-STEP-ROADMAP-AND-SCOPE.md`
- `notes/22-FINAL-TWO-STEP-EXECUTION-LOG.md`
- `notes/23-FINAL-TWO-STEP-ERROR-HANDLING.md`
- `notes/24-FINAL-TWO-STEP-ACTUAL-STATUS.md`
- `notes/25-FINAL-TWO-STEP-EXACT-PATCH-REFERENCE.md`
- `notes/CURRENT-BASELINE-AUDIT-AND-FREEZE.md`
- `package-lock.json`
- `package.json`
- `scripts/cf-auto-deploy-lib.mjs`
- `scripts/cf-auto-deploy.mjs`
- `src/client/server/error.ts`
- `src/shared/storage/accounts.ts`
- `src/worker/auth/gitAuth.ts`
- `src/worker/auth/origin.ts`
- `src/worker/auth/rateLimit.ts`
- `src/worker/common/logger.ts`
- `src/worker/do/repo/catalog/leases.ts`
- `src/worker/do/repo/catalog/receive.ts`
- `src/worker/do/repo/refs.ts`
- `src/worker/do/repo/repoDO.ts`
- `src/worker/git/core/protocol.ts`
- `src/worker/git/operations/fetch/protocol.ts`
- `src/worker/git/operations/uploadStream/index.ts`
- `src/worker/git/pack/indexer/resolve/dependencies.ts`
- `src/worker/git/pack/indexer/resolve/helpers.ts`
- `src/worker/git/pack/indexer/resolve/index.ts`
- `src/worker/git/pack/indexer/resolve/materialize.ts`
- `src/worker/git/pack/indexer/resolve/payloadCache.ts`
- `src/worker/git/pack/indexer/resolve/reader.ts`
- `src/worker/git/pack/indexer/types.ts`
- `src/worker/git/pack/refIndex.ts`
- `src/worker/git/receive/pipeline.ts`
- `src/worker/git/receive/request.ts`
- `src/worker/git/receive/response.ts`
- `src/worker/git/receive/streamReceivePack.ts`
- `src/worker/git/receive/support.ts`
- `src/worker/index.ts`
- `src/worker/repositories/routeCache.ts`
- `src/worker/routes/adminStorage.ts`
- `src/worker/routes/git.ts`
- `src/worker/storage/client.ts`
- `src/worker/tasks/repositoryDelete.ts`
- `test/admin-auth.test.ts`
- `test/admin-csrf.worker.test.ts`
- `test/admin-storage.worker.test.ts`
- `test/auth-production-setup.worker.test.ts`
- `test/cf-auto-deploy.node-test.ts`
- `test/error-boundary.worker.test.ts`
- `test/error-handling.test.ts`
- `test/fetch-streaming.worker.test.ts`
- `test/info-refs.worker.test.ts`
- `test/logger.test.ts`
- `test/pack-indexer-fixture.worker.test.ts`
- `test/pack-indexer.resolve.ofs.worker.test.ts`
- `test/pack-indexer.resolve.ref.worker.test.ts`
- `test/pack-indexer.scan.worker.test.ts`
- `test/pack-ref-index.test.ts`
- `test/receive-adv.worker.test.ts`
- `test/repository-delete.worker.test.ts`
- `test/scripts/final-production-acceptance.mjs`
- `test/scripts/validate-fixture-indexer.ts`
- `test/storage-accounts.test.ts`
- `test/streaming-receive.worker.test.ts`
- `test/tsconfig.json`
- `vite.config.ts`
- `vitest.config.ts`

One hosted implementation cycle. Pre-seal independent disposable matched Wrangler sync, Wrangler async and direct Miniflare comparison. Preserve original failure and never accept substitute HTTP reads. No full matrix unless causal gate and complete green native sequence pass. No repeated dependency migration, production source speculation, external mutation, main merge or publication without gates. Independent review and staging remain prerequisites. This commit is scope documentation only.

---

# Latest authoritative checkpoint — single final causal patch

**NO-GO / PRELIMINARY ONLY.** Existing GITRA-FINAL-PRODUCTION-01 OPEN. This section supersedes older status; no new phase/branch/PR. Owner-approved starting branch fa8c2c97e575b9697351f5a81455e30e3375bc54 / a1da5f8caa3156ec48c71825aab82654ea0e53db; isolated 9e7c1c9bda161b39c30afef2698f780a6af28d4d / artifact 15804400958. Scope lock 904b1572cc5953d4b2eb1e71c8e524289ddd3a30 / 1667519d08621004f8b9d190acbc027ad436795e; exact 15 remaining paths, historical named union 80 unchanged, not blanket authorization. Workflow-only trigger 1ea2a264dbf2fc399d25e35dcb47ad1469eb8dd0 / 8117bc2336ed9b8632352f3e47eaaeeed5c235c2. Main a14fa71f3b9a603a4e79fd76b08d666ecbebf114 unchanged; PR #1 open/draft/unmerged. No unqualified candidate publication.

## Exact isolated candidate and current run

[Hosted run 47484340644](https://github.com/vibtoolshq/Gitra/actions/runs/47484340644) terminal FAILURE, 11/14 jobs PASS. API records 2026-12-05T05:32:21Z through 2026-12-05T05:34:48Z. One authorized consolidated cycle used; no extra run permitted. Prepare PASS. Latest candidate tree f8ebead39626dcab577b7447ce7eca22e9f31090; artifact 15917941106; ZIP SHA256 fb527e17df8a87fb4bdc1a991b11af9bd3c5ed51f19376ba2a5d07e3c1d1e641; index SHA256 5e7496ee391423dab585e253efddd749326106bfa6e4e5261d3d523606c3d197. Patch base 1d0cbd5be5b8afc99b5f099b9ffdc3e6cf7af125 / eda45c4db7cdaf0d4cf2e0bc6bb4faa773f47f36; trigger separate as above. Independently reconstructed 606-entry tree, 6/6 manifest, 42/42 Git blob IDs, 77/77 archive checksum entries. Only .github/workflows/baseline-qa-01.yml and test/scripts/final-production-acceptance.mjs changed relative to approved isolated tree; 604/606 entries identical including modes. No production source, dependency, pack, fixture, UI/schema changes. Backup device used only to retrieve exact archive and static preflight (20 shell blocks, 10 inline JS blocks, 18 anchors, outer and generated wrapper syntax); no build/install/application test on PC or RDP.

Fresh same-tree full regression 520/520 (99 unit +44 Node +3 auth +153/97/124 Worker); task-controls 10/10 overlapping; full formatting, typecheck, Free/Paid build, 4 dry-runs PASS. Real fixture 5/5 and separately selected confinement 1/1 PASS; 67160 objects, 1881552-byte native index exact, both modes 2630 subrequests/5000 budget, zero delta replays, post-health and idle transport PASS. Fixture artifact 15917154850; original immutable fixture 15788045221 SHA256 2fce71e883874f57fba439611a83c2b44b418d1f07f69ae309ae91f303b1afdc. All four normal production-built runtime suites 113/113 (452/452 total). Both actual queue fault suites 30/30 each with seeded KV, broker retry/recovery/replay and all held lease v0/v2/v1 checks. Free Inline and Paid Inline each 16/18 recorded fault records, lease-fault-ref-unchanged false due native v0 timeout; recovery not reached, cleanup passed. All four actual HTTP 503/Retry-After=10 and correlated source plus rendered receipts PASS. Fresh audit 8 high/4 moderate full findings, runtime zero, strict peers exit 0; security lane FAIL. Independent reviews zero. No external staging performed.

## R01 exact causal boundary

Free Inline artifact 15917856527: failed diagnostic ID bb3f7ce9b127794446144056. Native Git connected and sent GET; no captured HTTP status/content-length or packet, timeout 60046ms, SIGTERM. Correlated Worker request-start, D1 route hit, DO getHeadAndRefs start/end (3ms, ok), legacy advertisement emitted, response-ready 200 in 19ms, wrapper response-return 200 in 20ms with Connection: close header. Independent read c045ddac5eeb7303a473a64b 200, 248 bytes, complete packet framing + flush + correct OID, 45ms. Paid Inline artifact 15917896500: failed diagnostic ID 2b3d94630fdc8bc38e36e107. Same native trace pattern, timeout 60061ms, DO RPC 2ms ok, response ready/return 200 in 17ms. Independent read 34fee7b6eefce40a619084c8 200, 248 bytes, complete valid pkt framing/flush and expected OID, 25ms. Both inline v1/v2 and direct DO ref equal expected while lease receiving. Both queue v0 success 21/34ms; same 248-byte length and flush. Rejected push trace incomplete flag is also present in successful queue variants, so not causal discrimination. Wrapper sets Connection: close; parsed client Connection-close flag false even on successful reads; do not infer exact socket mechanism. Failure boundary after application response-return and before native client receives recorded response headers; exact socket/client/proxy mechanism not established. Do not claim source-level root cause, production data loss or lease defect. No speculative production source correction, timeout increase, mutation retry, or weakened assertion. R02 numeric/boolean parser and exact repository correlation corrected, actual rendered receipts 4/4; R03 native traces and R04 sanitized request/DO timeline implemented and verified (85 stages each queue, 68 each inline). Original self-controls and receipt/trace positive and negative checks PASS. Both inline failure records remain genuine failures. No raw credential export.

## Security and acceptance

Lock SHA256 730ad644c064d4f0cf7a6e02d68da1906ea9346a58a625a113e0654e7ea1c805, fresh audit SHA256 e46ba650ab1bfac49eed05b1d30acc4240f6b0b39c78d9ab4ecc3bac3bc3b05f. No dependency graph change or rejected migration repetition. Independent disposition request [comment 7432753018](https://github.com/vibtoolshq/Gitra/pull/1#issuecomment-7432753018) not approval. Genuine reviewer must assess build/dev/CI reachability and exact candidate, lock, audit, controls, risk owner, expiry and trigger. Owner must separately authorize account/tier/budget, disposable Worker/D1/KV/R2/queues identities, staging URL, secret store, backup destination/retention and migration/rollback/cleanup permissions. No resource accessed/mutated. Final full acceptance/publication/freeze pending. One hosted run consumed; no repeat without materially new causal correction and explicit authorization. Preserve all prior successful evidence at original identity. Candidate remains isolated. No main merge/release/deploy.

Scope amendment: current 15 paths remain exactly as approved; only two executable paths actually changed. Conditional production paths not written. Historical union 80 verified; protected app paths unchanged.

---

# Owner-approved single final causal patch — current Scope Lock

Approved anchor fa8c2c97e575b9697351f5a81455e30e3375bc54 / a1da5f8caa3156ec48c71825aab82654ea0e53db; isolated tree 9e7c1c9bda161b39c30afef2698f780a6af28d4d; artifact 15804400958; archive SHA256 f7007d23ae92ebacbbaa2c5bc14d6d80ffb8c31740c11d8774f5910a110849ed; index SHA256 aaa3b00dafc582a1960106f1578bbda9769c5075b198d9bdb472b99001276dd2. Verified 606 entries, all 42 blob identities and checksum manifests. R01–R04 only. One hosted implementation cycle and exact-candidate matrix, no additional runs under this approval. No dependency change, source correction absent causal reproduction, scope broadening or external mutation. Prior passing evidence retained under original identity. Remaining scope: 15 exact paths:

- `.github/workflows/baseline-qa-01.yml`
- `test/scripts/final-production-acceptance.mjs`
- `src/worker/git/core/protocol.ts` — conditional causal evidence only
- `src/worker/git/receive/streamReceivePack.ts` — conditional causal evidence only
- `src/worker/routes/git.ts` — conditional causal evidence only
- `src/worker/do/repo/refs.ts` — conditional causal evidence only
- `src/worker/do/repo/repoDO.ts` — conditional causal evidence only
- `test/info-refs.worker.test.ts` — conditional causal evidence only
- `test/streaming-receive.worker.test.ts` — conditional causal evidence only
- `notes/21-FINAL-TWO-STEP-ROADMAP-AND-SCOPE.md`
- `notes/22-FINAL-TWO-STEP-EXECUTION-LOG.md`
- `notes/23-FINAL-TWO-STEP-ERROR-HANDLING.md`
- `notes/24-FINAL-TWO-STEP-ACTUAL-STATUS.md`
- `notes/25-FINAL-TWO-STEP-EXACT-PATCH-REFERENCE.md`
- `notes/CURRENT-BASELINE-AUDIT-AND-FREEZE.md`

Historical named inventory union (previous 80 plus 0 paths; not authorization):

- `.github/workflows/baseline-qa-01.yml`
- `.github/workflows/deploy-cloudflare.yml`
- `AGENTS.md`
- `README.md`
- `docs/CLOUDFLARE_DEPLOY.md`
- `notes/10-PRODUCTION-PHASE-ROADMAP.md`
- `notes/11-PRODUCTION-PHASE-EXECUTION-LOG.md`
- `notes/12-PRODUCTION-ERROR-HANDLING-INVENTORY.md`
- `notes/13-PRODUCTION-ACTUAL-STATUS.md`
- `notes/16-P03-DEPENDENCY-REMEDIATION.md`
- `notes/17-P04-ERROR-SECURITY-QUALIFICATION.md`
- `notes/18-FINAL-PRODUCTION-01.md`
- `notes/19-FINAL-TWO-STEP-BASELINE.md`
- `notes/20-FINAL-TWO-STEP-FORENSIC-REPORT.md`
- `notes/21-FINAL-TWO-STEP-ROADMAP-AND-SCOPE.md`
- `notes/22-FINAL-TWO-STEP-EXECUTION-LOG.md`
- `notes/23-FINAL-TWO-STEP-ERROR-HANDLING.md`
- `notes/24-FINAL-TWO-STEP-ACTUAL-STATUS.md`
- `notes/25-FINAL-TWO-STEP-EXACT-PATCH-REFERENCE.md`
- `notes/CURRENT-BASELINE-AUDIT-AND-FREEZE.md`
- `package-lock.json`
- `package.json`
- `scripts/cf-auto-deploy-lib.mjs`
- `scripts/cf-auto-deploy.mjs`
- `src/client/server/error.ts`
- `src/shared/storage/accounts.ts`
- `src/worker/auth/gitAuth.ts`
- `src/worker/auth/origin.ts`
- `src/worker/auth/rateLimit.ts`
- `src/worker/common/logger.ts`
- `src/worker/do/repo/catalog/leases.ts`
- `src/worker/do/repo/catalog/receive.ts`
- `src/worker/do/repo/refs.ts`
- `src/worker/do/repo/repoDO.ts`
- `src/worker/git/core/protocol.ts`
- `src/worker/git/operations/fetch/protocol.ts`
- `src/worker/git/operations/uploadStream/index.ts`
- `src/worker/git/pack/indexer/resolve/dependencies.ts`
- `src/worker/git/pack/indexer/resolve/helpers.ts`
- `src/worker/git/pack/indexer/resolve/index.ts`
- `src/worker/git/pack/indexer/resolve/materialize.ts`
- `src/worker/git/pack/indexer/resolve/payloadCache.ts`
- `src/worker/git/pack/indexer/resolve/reader.ts`
- `src/worker/git/pack/indexer/types.ts`
- `src/worker/git/pack/refIndex.ts`
- `src/worker/git/receive/pipeline.ts`
- `src/worker/git/receive/request.ts`
- `src/worker/git/receive/response.ts`
- `src/worker/git/receive/streamReceivePack.ts`
- `src/worker/git/receive/support.ts`
- `src/worker/index.ts`
- `src/worker/repositories/routeCache.ts`
- `src/worker/routes/adminStorage.ts`
- `src/worker/routes/git.ts`
- `src/worker/storage/client.ts`
- `src/worker/tasks/repositoryDelete.ts`
- `test/admin-auth.test.ts`
- `test/admin-csrf.worker.test.ts`
- `test/admin-storage.worker.test.ts`
- `test/auth-production-setup.worker.test.ts`
- `test/cf-auto-deploy.node-test.ts`
- `test/error-boundary.worker.test.ts`
- `test/error-handling.test.ts`
- `test/fetch-streaming.worker.test.ts`
- `test/info-refs.worker.test.ts`
- `test/logger.test.ts`
- `test/pack-indexer-fixture.worker.test.ts`
- `test/pack-indexer.resolve.ofs.worker.test.ts`
- `test/pack-indexer.resolve.ref.worker.test.ts`
- `test/pack-indexer.scan.worker.test.ts`
- `test/pack-ref-index.test.ts`
- `test/receive-adv.worker.test.ts`
- `test/repository-delete.worker.test.ts`
- `test/scripts/final-production-acceptance.mjs`
- `test/scripts/validate-fixture-indexer.ts`
- `test/storage-accounts.test.ts`
- `test/streaming-receive.worker.test.ts`
- `test/tsconfig.json`
- `vite.config.ts`
- `vitest.config.ts`

Final acceptance requires independent risk disposition and explicitly authorized disposable staging. No main merge, release, deploy or unqualified publication. Scope lock precedes implementation.

---

# Latest authoritative checkpoint — final defect closure (2026-12-04 UTC)

**NO-GO.** Existing GITRA-FINAL-PRODUCTION-01 remains OPEN. This section supersedes conflicting older status. Owner-approved remaining scope 28 exact paths, recorded at 6ae4f3def81f43ab388a073f6715b03b15d644cf (tree ac6d8d0ef4ebd864073ca5ed1b979208d981bfca). Historical named inventory 80 is not blanket write authorization. Approved baseline 35335049982a2ca0ddea8ce1f889e6073646286f / e89fc0322e7c89e1bdaa7891ca1e18112b3527d6; original isolated tree 933824cfc67f7911c98e2cad0cc9e9d4b60aaecf / artifact 15799760860. Main a14fa71f3b9a603a4e79fd76b08d666ecbebf114 unchanged, PR #1 draft/open. No production deployment, release, merge or candidate publication.

- Run 47255421501 (trigger 85b0b7fc9aee717268ef2b44c28f33626ad47915) FAIL at agent-authored ANSI-sensitive red-test grep; controlled metadata RPC failure returned HTTP 200 instead of 503, red 4 pass / 1 fail, harness self-test 10 checks PASS. Artifact 15803648222 SHA256 068e03102e9e61fb70f7973ad8acb85ce8a7d231eb5fda3074107139ef000a74. No staged correction from this run.
- Run 47255649125 (trigger 774a06e8b150a595a1e0788c64044d6b5a3812ed) 9/14 jobs PASS. Fixed ANSI guard; controlled red 4/1 then green 5/5. Actual C05 root: shared getHeadAndRefs catches metadata RPC failure and returns undefined HEAD/empty refs; ls-refs route incorrectly returned 200. Scoped route rejects undefined HEAD as 503/no-store without cache poison; legitimate empty unborn HEAD and recovery remain successful. This establishes a distinct application defect, NOT the root of earlier lease timeout. Candidate b001787d3ff76e0bbb4cc9d4654fd8ee3c8e0262, artifact 15802249773 SHA256 4e82950da406ce5397b208308ffc444d946b4fc22489e3b71c7b870bc00f616d, index SHA256 92a0f0da92fa31cc13d7fcbe2b98194b29e1399374f0c007e70b038e25c1d78e. Full regression 520/520 (99+44+3+153+97+124), fixture 5/5 + separate confinement 1/1; native idx byte equality, 2630 actual subrequests each mode (<5000), original 67160-object fixture unchanged. Static full formatting (AGENTS formatting only), typecheck/build/dry-run gates PASS. Normal runtime 452/452. Both Queue populated route/branch KV precondition and delete/retry/replay controls PASS; runtime fault lanes failed lease evidence (native v0 timeout in Free, receipt/renderer mismatch); security gate FAIL. Actual busy HTTP 503 and Retry-After observed all four. No ref mutation proved.
- Run 47256675333 (trigger aa909a6c1ec8d42b3692218ee1f2d8fb4393565f / b9cbe852e548264ecaba14e63e118b2bafad39da) terminal FAILURE, 4/5 jobs PASS; final isolated tree 9e7c1c9bda161b39c30afef2698f780a6af28d4d, artifact 15804400958 SHA256 f7007d23ae92ebacbbaa2c5bc14d6d80ffb8c31740c11d8774f5910a110849ed, index SHA256 aaa3b00dafc582a1960106f1578bbda9769c5075b198d9bdb472b99001276dd2. Patch base 1d0cbd5be5b8afc99b5f099b9ffdc3e6cf7af125 / eda45c4db7cdaf0d4cf2e0bc6bb4faa773f47f36. Independent reconstruction 606 entries; 6 manifest/42 blob/76 full checksums verified. Latest delta only workflow and local harness vs b001 tree; 604 protected entries identical. Total six paths changed vs approved 933824 tree: .github/workflows/baseline-qa-01.yml, AGENTS.md (formatting), src/worker/routes/git.ts, test/info-refs.worker.test.ts, test/repository-delete.worker.test.ts, test/scripts/final-production-acceptance.mjs. 600/606 protected entries unchanged, all modes verified. No dependency, pack-indexer, production lease/queue handler changes. Original fixture artifact 15788045221 SHA256 2fce71e883874f57fba439611a83c2b44b418d1f07f69ae309ae91f303b1afdc preserved.
- Latest targeted runtime 452/452 normal assertions; Paid Inline fault 23/23 (15805880026); Paid Queue 30/30 (15805040901); Free Queue 30/30 (15804031265); Free Inline 16/18 recorded checks (15805576388). All actual busy 503/Retry-After=10/body/source structured event correlated with repo identity, v2/direct DO expected ref equal, active receiving; 3/4 v0 reads equal and full recovery push/fetch/fsck passed. Free Inline native v0 ls-remote timed out at existing 60s limit/SIGTERM; v2/direct DO ref remained correct; cleanup/revoke passed, recovery sequence not reached due strict assertion. No confirmed data loss/ref mutation. Root of v0 timeout unknown: distinguish native discovery HTTP/response lifecycle from handler delay or local transport by evidence, never rerun rejected mutation or weaken timeout/assertion. Local instrumentation observes actual production logger emission with AsyncLocalStorage and actual response receipt, preserves console.info; explicit local connection-close mitigated earlier socket errors. Supplemental rendered response marker parser still expected boolean Retry-After while receipt now numeric, so false is not proof of missing event. No instrumented wrapper deployed. Latest full static/regression/fixture results belong to b001 tree, not fresh full matrix on 9e7 tree.
- C01-C04 harness diagnostics/classifier/correlation/cleanup corrected; C05 controlled red-green PASS; C06 populated KV cleanup PASS; C07 unrestricted formatting PASS on b001. C08 OPEN: retained lock SHA256 730ad644c064d4f0cf7a6e02d68da1906ea9346a58a625a113e0654e7ea1c805; fresh full audit e46ba650ab1bfac49eed05b1d30acc4240f6b0b39c78d9ab4ecc3bac3bc3b05f, 8 high/4 moderate dev findings, runtime-only 0, peer 0. No materially new compatible secure graph established, no repeat of rejected migration. Genuine independent review count zero; latest request https://github.com/vibtoolshq/Gitra/pull/1#issuecomment-7399731045 is not approval. C09 external staging blocked on explicit authorization. C10 OPEN.
- CI allowance exhausted (one consolidated plus two evidence-driven continuations); no further trigger. Backup device only read/static syntax/anchor preflight and temporary artifact extraction, no project builds/install/tests there. Preserve all original artifacts and earlier passing evidence. Final exact matrix, security disposition, authorized actual staging, publication and accepted freeze remain pending.

## Disposable staging preparation (plan only, not executed or validated)
Require explicit account identity, approved tier/budget, unique disposable resource identities and staging URL, secret store, backup destination/retention, migration/rollback/cleanup permission. Existing production-bound workflow must not be dispatched. Reserve unique owner-authorized prefix; verify no collisions with production; bind only disposable Worker, D1, KV, R2 and applicable queues using existing configuration contracts. Prebuild uninstrumented exact candidate, verify provenance and resource mapping. Snapshot known synthetic refs/objects, D1/DO/KV/R2 state with supported export/restore methods and integrity manifests before migrations. Run actual native Git v0/v2, auth and queue/inline, integrity, failure recovery, migration failure in disposable resources only, code rollback separately from data restoration, compare restored state and verify cleanup. No resource created or mutated; no cost authorized. Do not claim any live test or final acceptance without actual evidence.

---



## Owner-approved consolidated final defect closure — current authorization

Anchor 35335049982a2ca0ddea8ce1f889e6073646286f / e89fc0322e7c89e1bdaa7891ca1e18112b3527d6; isolated candidate 933824cfc67f7911c98e2cad0cc9e9d4b60aaecf, artifact 15799760860, SHA256 bff7228c03553d084b6a4eca835389c3bf204991b53d4e8b2eab4bcd2f81f18f. Exact remaining scope (28 paths, supersedes prior remaining scope):

- `.github/workflows/baseline-qa-01.yml`
- `test/scripts/final-production-acceptance.mjs`
- `test/repository-delete.worker.test.ts`
- `AGENTS.md` — formatting only
- `package.json` — conditional causal/compatible evidence required
- `package-lock.json` — conditional causal/compatible evidence required
- `vite.config.ts` — conditional causal/compatible evidence required
- `test/tsconfig.json` — conditional causal/compatible evidence required
- `src/worker/routes/git.ts` — conditional causal/compatible evidence required
- `src/worker/git/receive/streamReceivePack.ts` — conditional causal/compatible evidence required
- `src/worker/do/repo/catalog/leases.ts` — conditional causal/compatible evidence required
- `src/worker/do/repo/repoDO.ts` — conditional causal/compatible evidence required
- `src/worker/tasks/repositoryDelete.ts` — conditional causal/compatible evidence required
- `test/info-refs.worker.test.ts` — conditional causal/compatible evidence required
- `test/streaming-receive.worker.test.ts` — conditional causal/compatible evidence required
- `notes/10-PRODUCTION-PHASE-ROADMAP.md`
- `notes/11-PRODUCTION-PHASE-EXECUTION-LOG.md`
- `notes/12-PRODUCTION-ERROR-HANDLING-INVENTORY.md`
- `notes/13-PRODUCTION-ACTUAL-STATUS.md`
- `notes/18-FINAL-PRODUCTION-01.md`
- `notes/19-FINAL-TWO-STEP-BASELINE.md`
- `notes/20-FINAL-TWO-STEP-FORENSIC-REPORT.md`
- `notes/21-FINAL-TWO-STEP-ROADMAP-AND-SCOPE.md`
- `notes/22-FINAL-TWO-STEP-EXECUTION-LOG.md`
- `notes/23-FINAL-TWO-STEP-ERROR-HANDLING.md`
- `notes/24-FINAL-TWO-STEP-ACTUAL-STATUS.md`
- `notes/25-FINAL-TWO-STEP-EXACT-PATCH-REFERENCE.md`
- `notes/CURRENT-BASELINE-AUDIT-AND-FREEZE.md`

Historical named path union reconstructed from explicit path bullets and recorded exceptions (inventory, not new write authorization; 80 unique named paths):

- `.github/workflows/baseline-qa-01.yml`
- `.github/workflows/deploy-cloudflare.yml`
- `AGENTS.md`
- `README.md`
- `docs/CLOUDFLARE_DEPLOY.md`
- `notes/10-PRODUCTION-PHASE-ROADMAP.md`
- `notes/11-PRODUCTION-PHASE-EXECUTION-LOG.md`
- `notes/12-PRODUCTION-ERROR-HANDLING-INVENTORY.md`
- `notes/13-PRODUCTION-ACTUAL-STATUS.md`
- `notes/16-P03-DEPENDENCY-REMEDIATION.md`
- `notes/17-P04-ERROR-SECURITY-QUALIFICATION.md`
- `notes/18-FINAL-PRODUCTION-01.md`
- `notes/19-FINAL-TWO-STEP-BASELINE.md`
- `notes/20-FINAL-TWO-STEP-FORENSIC-REPORT.md`
- `notes/21-FINAL-TWO-STEP-ROADMAP-AND-SCOPE.md`
- `notes/22-FINAL-TWO-STEP-EXECUTION-LOG.md`
- `notes/23-FINAL-TWO-STEP-ERROR-HANDLING.md`
- `notes/24-FINAL-TWO-STEP-ACTUAL-STATUS.md`
- `notes/25-FINAL-TWO-STEP-EXACT-PATCH-REFERENCE.md`
- `notes/CURRENT-BASELINE-AUDIT-AND-FREEZE.md`
- `package-lock.json`
- `package.json`
- `scripts/cf-auto-deploy-lib.mjs`
- `scripts/cf-auto-deploy.mjs`
- `src/client/server/error.ts`
- `src/shared/storage/accounts.ts`
- `src/worker/auth/gitAuth.ts`
- `src/worker/auth/origin.ts`
- `src/worker/auth/rateLimit.ts`
- `src/worker/common/logger.ts`
- `src/worker/do/repo/catalog/leases.ts`
- `src/worker/do/repo/catalog/receive.ts`
- `src/worker/do/repo/refs.ts`
- `src/worker/do/repo/repoDO.ts`
- `src/worker/git/core/protocol.ts`
- `src/worker/git/operations/fetch/protocol.ts`
- `src/worker/git/operations/uploadStream/index.ts`
- `src/worker/git/pack/indexer/resolve/dependencies.ts`
- `src/worker/git/pack/indexer/resolve/helpers.ts`
- `src/worker/git/pack/indexer/resolve/index.ts`
- `src/worker/git/pack/indexer/resolve/materialize.ts`
- `src/worker/git/pack/indexer/resolve/payloadCache.ts`
- `src/worker/git/pack/indexer/resolve/reader.ts`
- `src/worker/git/pack/indexer/types.ts`
- `src/worker/git/pack/refIndex.ts`
- `src/worker/git/receive/pipeline.ts`
- `src/worker/git/receive/request.ts`
- `src/worker/git/receive/response.ts`
- `src/worker/git/receive/streamReceivePack.ts`
- `src/worker/git/receive/support.ts`
- `src/worker/index.ts`
- `src/worker/repositories/routeCache.ts`
- `src/worker/routes/adminStorage.ts`
- `src/worker/routes/git.ts`
- `src/worker/storage/client.ts`
- `src/worker/tasks/repositoryDelete.ts`
- `test/admin-auth.test.ts`
- `test/admin-csrf.worker.test.ts`
- `test/admin-storage.worker.test.ts`
- `test/auth-production-setup.worker.test.ts`
- `test/cf-auto-deploy.node-test.ts`
- `test/error-boundary.worker.test.ts`
- `test/error-handling.test.ts`
- `test/fetch-streaming.worker.test.ts`
- `test/info-refs.worker.test.ts`
- `test/logger.test.ts`
- `test/pack-indexer-fixture.worker.test.ts`
- `test/pack-indexer.resolve.ofs.worker.test.ts`
- `test/pack-indexer.resolve.ref.worker.test.ts`
- `test/pack-indexer.scan.worker.test.ts`
- `test/pack-ref-index.test.ts`
- `test/receive-adv.worker.test.ts`
- `test/repository-delete.worker.test.ts`
- `test/scripts/final-production-acceptance.mjs`
- `test/scripts/validate-fixture-indexer.ts`
- `test/storage-accounts.test.ts`
- `test/streaming-receive.worker.test.ts`
- `test/tsconfig.json`
- `vite.config.ts`
- `vitest.config.ts`

C01–C10 approved. One consolidated hosted cycle and at most two evidence-driven targeted runs. No new phase/branch/PR. Candidate protected outside 28 exact paths; previous archived modifications remain immutable. No speculative dependency migration or production correction. Review/staging external gates remain mandatory. Do not publish isolated candidate before all gates pass. Scope note first, no runtime change in this commit.

---
## 2026-12-04 UTC — latest authoritative checkpoint (supersedes older instructions)

**NO-GO / PRELIMINARY ONLY.** Same GITRA-FINAL-PRODUCTION-01, same branch qa/baseline-qa-01, same draft PR #1; main a14fa71f3b9a603a4e79fd76b08d666ecbebf114 unchanged. No main merge, release, production deployment, or unqualified candidate publication. Owner approved 35 exact remaining paths and one consolidated hosted cycle plus up to two evidence-driven targeted runs. All three runs completed FAILURE; allowance exhausted. No fourth run or new phase. Scope record e3868702ab0e2f7a44b79b96ec5ae87a68a54a6c / 31421987a855f9133ab49f052c45059eb079c452. Branch trigger before documentation-only update 00c3d6f67c8844de2a3e620ee46d3946bd905d84 / 5788dd93e36a59e450c68565f8e2ab42c0245127; actual isolated latest candidate tree 933824cfc67f7911c98e2cad0cc9e9d4b60aaecf, not branch tree. Artifact 15799760860, ZIP SHA256 bff7228c03553d084b6a4eca835389c3bf204991b53d4e8b2eab4bcd2f81f18f; index SHA256 2b678988d9c408437b17e17db30118dfb0dc258ea80e786e8f53002401a4662f. Patch base 1d0cbd5be5b8afc99b5f099b9ffdc3e6cf7af125 / eda45c4db7cdaf0d4cf2e0bc6bb4faa773f47f36. Independent archive manifest 6/6, blobs 41/41, full archive checksum entries 69/69, Git tree reconstruction 606 entries exact. Original approved candidate 97d51319aa2f2880c7e93cd873bcd414e08f39c2: 10 approved changed paths / 596 unchanged / zero mode or entry changes; latest delta 2 paths / 604 unchanged. Candidate delta: .github/workflows/baseline-qa-01.yml, vitest.config.ts, test/pack-indexer-fixture.worker.test.ts, test/repository-delete.worker.test.ts, test/scripts/final-production-acceptance.mjs, notes/18,20,21,22,25 (format only). No production-source or dependency changes in this cycle.

| Run | Trigger | Candidate | Artifact | Actual outcome |
| --- | --- | --- | --- | --- |
| 47247773214 | a2d058ad6c446e1e92d78f5c98b53447f972bd6c | e4a3f8d8cb8f0ca6fe5f38bb4e091c745cdc3483 | 15795281076 | 8/14 jobs PASS; transport and normal regression PASS; static format/security/browser failure |
| 47249584172 | c9c83cc0c0b55bef51efa661d57a08cb157d47ac | 1f96e7d59e93678b8e0dcfb8ebb1184729613c06 | 15797050959 | 2/6 jobs PASS; both real queue fault suites 7/7; browser interaction checks PASS; cleanup race and protected AGENTS.md formatting |
| 47250614817 | 00c3d6f67c8844de2a3e620ee46d3946bd905d84 | 933824cfc67f7911c98e2cad0cc9e9d4b60aaecf | 15799760860 | 3/5 jobs PASS; all four normal runtime suites 113/113; two queue held-lease fault lanes failed |

First run 518/518 normal (99+44+3+153+95+124), fixture 5/5, separate confinement 1/1, task controls 10/10 overlapping, strict peer PASS, typecheck, Free/Paid build and four deployment dry-run PASS. CF-02 fixture transport PASS, unchanged original fixture bytes/artifact 15788045221, native index byte equality, both modes 2630 actual subrequests, zero delta replay, 67,160 objects. Fixture evidence artifact 15793888274 SHA256 7531f63dee066948589d2393b0425e091aeda49f01722fdc65647d7cb5674e9f on first candidate; later retained source/config/lock parity supports historical evidence only. No socket-level red A/B exclusive causal proof. Chromium normal runtime 452/452 and all four profile/process cleanup graceful on latest candidate. Actual built queue fault 7/7 per tier; recovery same message ID attempt 2, 30s delay, replay and cleanup PASS. Native Git actual held lease busy rejection in all four, Inline 17/17 each. Free Queue 16/18 fault records (unchanged ref false, terminal TypeError); Paid Queue 16/18 (server log marker false, AssertionError). Root cause unresolved: Free comparison omitted actual OID/category and cleanup exception details; Paid immediate log-marker read might race flush, not proven. Both queue-tier lease recovery postconditions not reached. Do not infer mutation or fix from missing evidence. Preserve the 4 normal runtime and both queue failure/retry successes, do not claim whole lane PASS.

F01 transport qualification PASS; F02 QA-F03 OPEN, retained lock 730ad644c064d4f0cf7a6e02d68da1906ea9346a58a625a113e0654e7ea1c805 and full audit e46ba650ab1bfac49eed05b1d30acc4240f6b0b39c78d9ab4ecc3bac3bc3b05f (8 high, 4 moderate), runtime zero, peers 0. Scratch official migration graph reduced 12 to 8 but pulled transitive Miniflare beta; no secure compatible promotion. F03 manifest identities implemented and proven by separate base/trigger recovery in hosted lanes. F04 review authority/content/expiry/exact identities guard implemented, actual reviews empty, not qualified until genuine disposition; PR comment https://github.com/vibtoolshq/Gitra/pull/1#issuecomment-7398889488 requests review only. F05 preliminary parallel lanes executed; final gate not bypassed. F06 queue broker failure/retry/replay PASS, separate queue-tier held-lease gate OPEN. F07 actual browser normal PASS four variants, desktop/mobile. Scoped formatting PASS, full formatting solely AGENTS.md outside scope; no unauthorized correction. Independent risk review and authorized external disposable staging/backup/restore/migration failure/rollback unavailable. Final full exact-candidate qualification, publication and accepted freeze NOT RUN. Both targeted allowances consumed; no additional blind CI. Preserve exact immutable evidence. No PC/RDP build/install/test. Backup-only static preflight and independent artifact inspection are not application test execution.

Latest runtime lane artifact IDs: Free Inline 15801875034 (113/113 + 17/17); Paid Inline 15801205429 (113/113 + 17/17); Free Queue 15802060218 (113/113 + 16/18 fault records); Paid Queue 15799381005 (113/113 + 16/18 fault records). All archive SHA256 and inner manifests verified, identical latest candidate and lock. First candidate ZIP SHA256 cb81162f1c7c1df361624ab98b815e3cf0ca939691bce591b9fb8aa5ec956993; first targeted ZIP SHA256 317dce76cb5ceab26b776dc4e74a092f84abf0f7d1661b737885c7ea282ee720. Continue only from latest immutable isolated candidate; first-run lanes are previous verified evidence, not new tests on latest tree. No GO until all required gates pass.

Scope remains exactly the approved 35 remaining paths; AGENTS.md is excluded. No new recovery phase. Any later formatting scope expansion must identify AGENTS.md explicitly and preserve instructions. No fourth run within this approval.

---

# Gitra — final two-step roadmap and exact Scope Lock

> Planning and evidence only. This is the existing GITRA-FINAL-PRODUCTION-01, reorganized into exactly two final steps. No executable change, CI execution, release, external resource authorization, or production acceptance is conveyed by this document.

## 1. Execution model

The user's requested Phase-01/Phase-02 are aliases for Step 01/02 of the SAME FINAL-PRODUCTION-01, not new roadmap phases. P05–P08 map to these steps; P01–P04 historical acceptance preserved. Exactly two implementation/acceptance stages, no micro-phases, no repeated full discovery, no separate per-defect approval. Current planning parent in note 19; starting application bytes are exact tested candidate `9317fc431c84a4133ada369fdfd1afa6ba398451`. Current branch holds only workflow/notes, not candidate.

## 2. Step 01 — consolidated remediation and candidate preparation

Status: NOT STARTED under new two-step sequence. Existing 517-PASS candidate is recovered, not rewritten.

1. Verify freeze and reconstruct prior candidate exactly; layer documentation delta separately; freeze original patch and baseline manifests.
2. Before any new hosted job, validate workflow YAML, expression quoting, unique step names, every run block <= 21000 characters, script syntax, shell syntax and exact immutable artifact refs. Preserve automatic push on existing QA branch. No secret-bearing job logs. One targeted hosted preparation workflow, no unnecessary full matrix.
3. Reproduce FINAL-R02 with diagnostic harness, keep production-built Worker; run disjoint controls, capture safe ref/OID/state and status, classify exact failing owner. Validate every assertion, including expected denial reason; negative command must not pass on arbitrary process failure. Browser and queue lanes should produce independent results even if a Git check fails. Keep overall failure fail-closed.
4. Retain all 26 candidate paths from run 47207638631 except evidence-only note reconciliation. Keep 517 normal assertions, no feature or UI changes. Only modify remediation code further if tests identify a real regression. If causal Git source fix lies within conditional amendment below, fix minimal proven owner with focused red/green; if outside it, no edit until one explicit exact amendment.
5. Resolve QA-F03 in isolated scratch. Preserve Hono 4.13.16, Zod 4.6.6, Vite 8.1.6, Vitest 4.1.12 and other accepted direct pins unless evidence-backed approved graph requires otherwise. Verify exact before/after graph, peer integrity, lock integrity and fresh full/runtime audit. Do not publish an unsafe candidate. No risk acceptance by agent.
6. Recover original pack/idx from owner-authorized source, independently verify SHA-256 and exact path; keep binaries out of Git. Validate fixture reader, standalone and Worker byte equality/budget. Missing provenance stays blocked. Add negative and positive fixture cases without fake evidence.
7. Address F10 distributed counter and F05 external policy only within proven existing design; check same-isolate race, expiry/restart, forwarded-origin and credentialed storage negatives. If stronger architecture or provider trust requires new resources/schema, record exact design and approval boundary; no invented global atomicity.
8. Complete every feasible scoped fix in ONE candidate, including deployment failure sequencing and regression tests. Run focused tests, syntax/static checks, preserve baseline test assertions, artifact checksums, protected parity. Prepare immutable final candidate, export patch/index and all changed blobs including hidden files without secrets. Record pending external gates distinctly. Do not publish application code before Step 02 acceptance.

### Step 01 exact existing 38-path maximum

The earlier approval already covers these paths only, subject to conditions in note 18. This is not permission to edit every listed file; retained fixes need no redundant modifications. Original historical notes 16/17 remain formatting-only with semantic parity. Package-lock is conditional on verified graph, source schema remains protected.

- `package.json`
- `package-lock.json`
- `vite.config.ts`
- `vitest.config.ts`
- `test/pack-indexer-fixture.worker.test.ts`
- `test/scripts/validate-fixture-indexer.ts`
- `src/shared/storage/accounts.ts`
- `src/worker/storage/client.ts`
- `src/worker/routes/adminStorage.ts`
- `test/storage-accounts.test.ts`
- `test/admin-storage.worker.test.ts`
- `src/client/server/error.ts`
- `src/worker/index.ts`
- `src/worker/common/logger.ts`
- `test/error-handling.test.ts`
- `test/error-boundary.worker.test.ts`
- `test/logger.test.ts`
- `src/worker/auth/origin.ts`
- `src/worker/auth/rateLimit.ts`
- `test/admin-auth.test.ts`
- `test/admin-csrf.worker.test.ts`
- `test/auth-production-setup.worker.test.ts`
- `scripts/cf-auto-deploy.mjs`
- `scripts/cf-auto-deploy-lib.mjs`
- `test/cf-auto-deploy.node-test.ts`
- `.github/workflows/deploy-cloudflare.yml`
- `docs/CLOUDFLARE_DEPLOY.md`
- `README.md`
- `.dev.vars.example`
- `.github/workflows/baseline-qa-01.yml`
- `test/scripts/final-production-acceptance.mjs`
- `notes/18-FINAL-PRODUCTION-01.md`
- `notes/10-PRODUCTION-PHASE-ROADMAP.md`
- `notes/11-PRODUCTION-PHASE-EXECUTION-LOG.md`
- `notes/12-PRODUCTION-ERROR-HANDLING-INVENTORY.md`
- `notes/13-PRODUCTION-ACTUAL-STATUS.md`
- `notes/16-P03-DEPENDENCY-REMEDIATION.md`
- `notes/17-P04-ERROR-SECURITY-QUALIFICATION.md`

### Proposed conditional Git RCA scope amendment — 16 exact existing paths

These paths are currently READ-ONLY under the previous 38-path approval. To avoid repeated approvals, request one explicit conditional authorization in the Step 01 command, limited to the minimal causal subset proven by red/green evidence. Listing does not assert any of them is defective. All other engine files stay protected; no schema/migrations, new bindings, new auth authority or unrelated Git refactor.

- `src/worker/routes/git.ts`
- `src/worker/git/core/protocol.ts`
- `src/worker/git/receive/streamReceivePack.ts`
- `src/worker/git/receive/pipeline.ts`
- `src/worker/git/receive/request.ts`
- `src/worker/git/receive/response.ts`
- `src/worker/git/receive/support.ts`
- `src/worker/do/repo/repoDO.ts`
- `src/worker/do/repo/catalog/leases.ts`
- `src/worker/do/repo/catalog/receive.ts`
- `src/worker/do/repo/refs.ts`
- `src/worker/auth/gitAuth.ts`
- `src/worker/repositories/routeCache.ts`
- `test/info-refs.worker.test.ts`
- `test/receive-adv.worker.test.ts`
- `test/streaming-receive.worker.test.ts`

The evidence currently identifies the harness as the first writable owner, not the Git engine. Prefer only `test/scripts/final-production-acceptance.mjs` and `.github/workflows/baseline-qa-01.yml` if harness-only RCA. Conditional engine paths are NOT authorized by this planning request; approval block below explicitly asks for bounded evidence-conditioned permission. No edit if hypothesis disproved. Read other source/tests freely, do not widen writes. Queue runtime evidence should use existing harness and existing tests first; actual new queue defect outside this list requires exact amendment, not speculative broad write.

### Additional notes-only scope for both steps

- `notes/19-FINAL-TWO-STEP-BASELINE.md`
- `notes/20-FINAL-TWO-STEP-FORENSIC-REPORT.md`
- `notes/21-FINAL-TWO-STEP-ROADMAP-AND-SCOPE.md`
- `notes/22-FINAL-TWO-STEP-EXECUTION-LOG.md`
- `notes/23-FINAL-TWO-STEP-ERROR-HANDLING.md`
- `notes/24-FINAL-TWO-STEP-ACTUAL-STATUS.md`
- `notes/25-FINAL-TWO-STEP-EXACT-PATCH-REFERENCE.md`

Step 01 may append exact records to notes 19–25, existing 38-path notes and format only named files; no unlisted doc changes. Step 01 executable maximum after explicit proposed amendment is existing 38 + 16 conditional paths + 7 new planning notes = 61 distinct paths; only a necessary subset may differ. If additional paths not approved, maximum 45 distinct paths (38 existing + 7 notes). No wildcard permission. This planning commit itself is limited to seven new notes plus note 18 navigation append.

### Step 01 exit gate

Exact causal outcome for FINAL-R02, focused red/green or harness correction, no unexplained regression, preserved 517 assertions, immutable candidate provenance, dependency decision and fixture input disposition, all feasible in-scope implementation complete. A failed/missing prerequisite must not erase successful work. If an unresolved mandatory defect remains, Step 01 is partial/blocked and cannot be claimed accepted. No external stage mutation under this step without separate explicit authorization. No new phase.

## 3. Step 02 — final production qualification and closeout

Status: NOT STARTED. One final qualification of the immutable Step 01 candidate, not a second implementation wave. If Step 02 discovers a defect, return to the existing Step 01 scope; never weaken gates or silently change tested tree. Do not blindly retry.

- Exact locked install, peer/dependency integrity and audit; format/typecheck; Free/Paid builds; all four dry-run variants.
- 517 existing normal assertions plus explicit new count; zero failed or unapproved skipped mandatory cases. Required original fixture loaded/stats/index byte equality/subrequests < 5000. No synthetic substitution.
- Built Worker, actual local Free/Paid x queue/inline. Real CLI clone/fetch/repeated push, stale-negative, concurrent non-fast-forward and lease contention with expected result/recovery; branch/tag CRUD; repo CRUD/web commit; read-only PAT denial, revoked PAT, RBAC, initial admin/setup locked, CSRF, demo denied. Separate runtime categories, safe diagnostics, no false pass on generic nonzero.
- Real queued task processing versus inline behavior with state-transition proof, failure/retry/idempotence, not just binding presence. Existing `src/worker/tasks/dispatch.ts` and `queue.ts` remain read-only unless exact future amendment.
- Real browser at 1440x900 and 390x844, authenticated interaction, keyboard/focus, labels/accessibility, console/page errors, layout without UI redesign; no screenshots/secrets from live user data.
- Authorized disposable Cloudflare staging: actual Free/Paid tier applicability, D1/KV/R2/DO/queue integration, scoped test S3/R2 endpoint, TLS/egress and credential rotation, cross-isolate rate-limit evidence, failed build/migration/deploy interruption, rollback + data restore and cleanup. No production resource. Record backup/restore scope and verified recovered state. Staging account/prefix/IDs/domain/plan/budget/secret-store/backup/cleanup approval absent; require owner to explicitly supply/authorize before mutation.
- Independently verify exact candidate tree, patch/blob/index/archive SHA-256, every gate and protected path parity. Retain test evidence, independent review of existing PR #1, production environment actual required reviewers. Do not equate YAML environment name to protected approval.
- If and only if all mandatory gates pass, non-force expected-SHA publication to existing QA branch of exact qualified tree. If evidence docs updated after testing, retain original tested tree identity, document docs-only descendant, verify formatting and executable blob parity before publication. Freeze accepted baseline and sync Drive handoff/root records if supported.
- GO/NO-GO separate from merge/release/deploy permission. No main merge, release or production deployment.

### Step 02 exact write scope

No application, dependency, test, workflow, schema, config, public asset, UI or external production mutation during acceptance of frozen candidate. Qualification orchestration must already be prepared in Step 01. Only append evidence and freeze in the following exact paths after acceptance; historical notes preserved. If an executable change is necessary, return to Step 01; no untested candidate publication.

- `notes/19-FINAL-TWO-STEP-BASELINE.md`
- `notes/20-FINAL-TWO-STEP-FORENSIC-REPORT.md`
- `notes/21-FINAL-TWO-STEP-ROADMAP-AND-SCOPE.md`
- `notes/22-FINAL-TWO-STEP-EXECUTION-LOG.md`
- `notes/23-FINAL-TWO-STEP-ERROR-HANDLING.md`
- `notes/24-FINAL-TWO-STEP-ACTUAL-STATUS.md`
- `notes/25-FINAL-TWO-STEP-EXACT-PATCH-REFERENCE.md`
- `notes/18-FINAL-PRODUCTION-01.md`
- `notes/10-PRODUCTION-PHASE-ROADMAP.md`
- `notes/11-PRODUCTION-PHASE-EXECUTION-LOG.md`
- `notes/12-PRODUCTION-ERROR-HANDLING-INVENTORY.md`
- `notes/13-PRODUCTION-ACTUAL-STATUS.md`

### Step 02 exit gate

All mandatory acceptance gates PASS; no unresolved security-risk disposition, missing fixture, unverified external recovery, missing independent review or unexplained runtime failure. If any condition remains, NO-GO, preserve exact tested candidate and evidence. No publication of an unqualified application candidate.

## 4. Approval command for Step 01 (proposal; not executed)

```text
APPROVED — GITRA-FINAL-PRODUCTION-01 / FINAL TWO-STEP EXECUTION — STEP 01 ONLY

Use canonical vibtoolshq/Gitra, existing qa/baseline-qa-01 and draft PR #1.
Verify HEAD/tree of the documentation-only freeze introducing notes/19–25 against note 19 parent; no guessed SHA.
Recover exact tested candidate tree 9317fc431c84a4133ada369fdfd1afa6ba398451 from CI 47207638631, artifact 15776116438, verified SHA-256.
Follow notes/19–25, note 18 and AGENTS.md.
Authorize existing 38-path Scope Lock and exact 7 planning-note paths.
Authorize the 16 named conditional Git RCA paths in note 21 ONLY for the smallest proven causal subset; otherwise read-only.
Execute STEP 01 as one consolidated implementation; no new phase/branch/PR, no separate approval for in-scope fixes.
First reproduce second-push failure with safe evidence; preserve all 517 normal regression assertions, previous candidate fixes, features, API, architecture, UI and schemas.
Qualify QA-F03 exact graph and original fixture if available; no unsafe upgrade, fake fixture, security waiver or external resource mutation.
Complete focused hosted validation and immutable candidate export; preserve all evidence even if blocked.
Do not start STEP 02 without its acceptance authorization; no full CI loop, main merge, release, production deployment, force push or personal PC/RDP build.
Production remains NO-GO until all mandatory gates pass.
```

Note: the Step 01 approval authorizes no staging account/resources and no unlisted architecture change. The Step 02 acceptance authorization is the single planned final gate, not a repeated approval for Step 01 in-scope fixes. Two steps are a work organization decision, not a guarantee that absent inputs or unproven defects will be resolved.

## Step 01 terminal update — 2026-12-03

STEP 01 PARTIAL / BLOCKED — 2026-12-03 UTC. No application candidate published; STEP 02 NOT STARTED; production NO-GO. This is a continuation of the existing approved two-step sequence, not another phase.

CI 47213461834 and 47214295009 terminal FAILURE. Exact candidate aa1fb16b5a72a3448cbf729e8e8f1f314f28a5ea exported, 606 tracked blobs, 24 changed paths vs trigger, 582 protected records verified. 132 focused tests PASS (38 unit, 83 Worker, 11 Node); historical 517 tests preserved, not rerun in this step. Actual Free queue/inline repo deletion and v2 follow-on Git/PAT/web commit controls observed; desktop/mobile login/layout and zero uncaught exceptions observed but browser wrapper failure remains. Legacy discovery missing refs creates parentless clone; ref-conflict is expected second-push rejection. Exact fix requires protected shared upload-stream handler and F-17 test (plus shared ACK helper if necessary), not a speculative receive lease edit. Full audit 12 / runtime 0, original fixture fail closed, external staging and global auth/storage/recovery open. See note 22 terminal detail, note 20 RCA, note 21 exact conditional scope amendment, note 25 artifact/source proof. No new phase.

### Exact necessary STEP 01 scope amendment — proposed, not approved

Retain existing 61 paths; add only the following conditional owners (maximum 64 total), with causal minimal diff:
- `src/worker/git/operations/uploadStream/index.ts` — real protocol-aware upload stream framing while reusing exact existing planner, limiter, streaming and pack logic.
- `test/fetch-streaming.worker.test.ts` — correct F-17 legacy protocol assertion; preserve all 517 test cases, no test deletion or weakened negative; add explicit legacy postconditions.
- `src/worker/git/operations/fetch/protocol.ts` — only if the shared ACK/NAK helper must support protocol-aware framing; no unrelated edit.

Existing approved `src/worker/git/core/protocol.ts`, `src/worker/routes/git.ts`, `test/info-refs.worker.test.ts`, harness and workflow remain authorized for minimal causal change. Legacy v0 default/v1 header and v2 explicit negotiation, refs/HEAD/symref and correct ACK/NAK/pack framing, sideband negotiation and no full-pack buffering; preserve v2, auth, limiter, DO authority, tag/lease and API behavior. No change to receive lease merely to accept non-fast-forward. Browser wrapper/cleanup diagnostic and parallel push category/winner ref assertions still need focused harness work. One bounded continuation of STEP 01; no additional phase, no broad scope, no repeated discovery. Do not edit these three additional paths before explicit approval. QA-F03/fixture and external inputs remain separate mandatory gates, not reasons to fabricate acceptance.

## STEP 01 consolidated continuation — 2026-12-03 UTC

**Feasible implementation and selected local runtime controls PASS; mandatory STEP 01 gate remains BLOCKED on QA-F03 and original fixture. STEP 02 NOT STARTED. Production NO-GO.**

User authorized the recorded 61 paths plus three conditional paths (maximum 64). Approved anchor db56ee1b35f04adb53b64ce2b224a77bda96372f / bc30d3744d2ba5c6ee3e20fa76a817c2493134ae, 604 blobs; prior candidate aa1fb16b5a72a3448cbf729e8e8f1f314f28a5ea recovered and verified. No new phase/branch/PR. Main remains a14fa71f3b9a603a4e79fd76b08d666ecbebf114; no unqualified application publication, merge, release, remote staging or personal PC/RDP build.

FINAL-R02 causal protocol fix implemented in isolated candidate and actual local Free queue/inline controls pass. CI [47218403893](https://github.com/vibtoolshq/Gitra/actions/runs/47218403893): typecheck PASS, 155 focused PASS (38 unit, 106 Worker, 11 Node; zero failed/skipped in those suites), browser form/login/layout at 1440x900 and 390x844, zero uncaught runtime exceptions and browser profile/process cleanup PASS, legacy v0/v1 discovery/clone/push, v0 fetch and correct ancestry and v2 preservation PASS. Overall FAILURE due to overly narrow race classifier and full audit/fixture gates. CI [47219215500](https://github.com/vibtoolshq/Gitra/actions/runs/47219215500) terminal SUCCESS on harness-only delta: two actual production-built Free queue/inline lanes, 80/80 recorded controls each, no failed rows; losing ref-conflict, exact winner ref, fsck --strict, recovery push, v1 fetch advancement, branch/tag operations, web commit exact content, PAT revocation/denial, real queue/inline repository deletion all observed. Source and counted test blobs match previous 155-PASS candidate exactly. Browser intentionally not rerun in final runtime-only job; earlier successful browser bytes preserved. Historical 517 regression assertions preserved (F-17 corrected to actual wire semantics, added one discovery test; no full fresh regression count asserted).

Latest immutable candidate 17caa96e44eeae81589a74328edfa295c6b40ab9, 606 tracked blobs, artifact [15780500992](https://github.com/vibtoolshq/Gitra/actions/runs/47219215500/artifacts/15780500992), ZIP SHA256 dc227a747d62ca297ce84bd950ebb94aae32713bcb531140e4e74426e97cf132, 187337 bytes. Latest candidate base trigger cb8664242c902f9fdc8690191e9bb6f008ff7187 / 7d83390012a3272658c974b510c1b5ac6c330009. 29 paths changed vs trigger (27 M, 2 A); 577/577 protected mode/blob/path records independently verified; no out-of-scope changes. Full audit remains 12 (8 high/4 moderate), runtime-only 0, npm ls PASS. Original required fixture missing/unverified, gate FAIL closed; exact Drive filename filter returned zero files. No safe new dependency graph or explicit independent risk acceptance. Step 02 remains unauthorized; no extra phase or repeated approval for in-scope code.

Scope amendment now APPROVED (64 exact paths maximum); six necessary paths actually used, no shared ACK helper change. For remaining missing inputs, preserve existing approval; no new phase. Dependency and fixture only, no repeated runtime closure absent changed executable bytes. STEP 02 authorization still separate.

## STEP 01 remaining mandatory gates — 2026-12-03 UTC

**QA-F03 OPEN; CF-02 BLOCKED; STEP 01 not accepted; STEP 02 not started; production NO-GO.**

New upstream-supported dependency investigation, not a retry of the old graph: Cloudflare officially renamed @cloudflare/vitest-pool-workers to @cloudflare/vitest-plugin on 2026-08-19. See https://developers.cloudflare.com/changelog/post/2026-08-19-vitest-plugin/ and https://developers.cloudflare.com/workers/testing/vitest-integration/migration-guides/migrate-to-vitest-plugin/ (updated 2026-11-18). Exact stable successor 1.10.3 supports Vitest ^4.1.0 || ^5.0.0 and uses zod 4.6.6, esbuild 0.28.2 and miniflare 5.20261201.0-beta. One scratch-only hosted lock resolution with exact @cloudflare/vitest-plugin 1.10.3, @cloudflare/vite-plugin 1.72.0, wrangler 4.171.0 and drizzle-kit 0.31.11 completed strict peer resolution exit 0, npm ls --package-lock-only exit 0, full audit exit 1 (8 findings: 4 high, 4 moderate), runtime audit exit 0 (0 findings). Previous exact candidate remains 12 findings (8 high, 4 moderate) as measured by CI 47218403893; the improvement belongs to the rejected scratch graph only. No installed-tool compatibility, build or test claim for the new graph. No promotion, override, downgrade, security waiver, or dependency/source change.

CI [47224665302](https://github.com/vibtoolshq/Gitra/actions/runs/47224665302), job 144675694795, terminal FAILURE at mandatory full audit, recovery, candidate parity and export PASS. Trigger 5d758cad44d2a78fcd5d8595541509244299e36b / f3c8adca2c2bf05c2177cdee1d49000353cb462d. Artifact [15784100465](https://github.com/vibtoolshq/Gitra/actions/runs/47224665302/artifacts/15784100465), 89166 bytes, ZIP SHA256 fddbbf1f4622035df8143639588c3276b573082c9ad524366994bf4424f215f0, independent CRC and 17/17 SHA256 manifest PASS. Exact previous candidate 17caa96e44eeae81589a74328edfa295c6b40ab9 recovered from 15780500992; independently reconstructed tree and 35/35 checksums matched. All 606/606 index entries byte-identical before and after probe, original application artifact unchanged. Historical 155 focused PASS / 160 runtime records preserved; no new application builds, runtime tests or fixture invocation.

CF-02: read-only check of all 27 canonical Actions artifact metadata rows (at inspection time) and source JILLU-Games/Gitra (zero Actions artifacts), no fixture/pack/backup-named or >30 MB artifact found. Original source main recursive tree has fixture test/script but no .pack/.idx. Previous Drive exact-name and backup checks remain negative; no newly recovered original pair, independent hashes or provenance. No synthetic substitution. Source GitHub repository unchanged. Artifact metadata screening does not establish absence in every historical external backup. No blind mandatory fixture test rerun with known missing input.

Existing 64-path approval preserved. No new branch/PR/main merge/release/deploy. No independent security risk disposition supplied (PR review list empty). Next continuation only for genuinely new secure graph evidence or separately authorized independent risk disposition and actual original fixture pair. Preserve exact candidate and do not repeat successful application qualification.

## Owner-approved execution-management correction — 2026-12-03

The owner explicitly authorized the permanent consolidated-delivery and anti-loop rules in AGENTS.md and the existing STEP 01 final mandatory gate continuation. The previous 64-path implementation scope is preserved; test/tsconfig.json is now conditionally authorized only for a demonstrably secure compatible official Vitest successor migration (65 implementation paths maximum). AGENTS.md is separately and explicitly authorized for this policy-only edit; this is not a blanket 66-path application scope. All other protected paths remain protected.

Verified pre-edit anchor c10ae6b841fd534697f732e3d6aa2fb625eb83fc / 9e1cb8958349951588f63e7b6ffa82c4301fdadc, 604 tracked blobs, main a14fa71f3b9a603a4e79fd76b08d666ecbebf114 and existing draft PR #1. Immutable candidate 17caa96e44eeae81589a74328edfa295c6b40ab9, artifact 15780500992 (not expired at inspection), 187337 bytes, SHA256 dc227a747d62ca297ce84bd950ebb94aae32713bcb531140e4e74426e97cf132. Independently rechecked the archived ZIP CRC and 35/35 manifest entries; reconstructed exact tree from all 606 index entries. Candidate bytes unchanged. No source/dependency/test or workflow modification and no new build/runtime/fixture invocation. Prior 155 focused PASS / 160 successful runtime records preserved as historical evidence. This policy/evidence-only descendant is not a new application candidate; when resuming, recover exact candidate at original trigger cb8664242c902f9fdc8690191e9bb6f008ff7187, then separately layer approved newer policy/notes.

QA-F03 remains OPEN: prior actual full audit 12 (8 high/4 moderate), runtime 0; rejected scratch graph 8 (4 high/4 moderate) in CI 47224665302. New read-only lead: tsx 4.23.15 is published (https://www.npmjs.com/package/tsx?activeTab=versions); upstream issue https://github.com/privatenumber/tsx/issues/808 documents patched esbuild 0.28.1 resolution on 4.23.9 and ~0.28.0 range. This is a supported candidate lead, not installed or qualified in Gitra. Public npm registry latest endpoint reads unavailable via web; direct current registry integrity not verified in this turn. Drizzle Kit stable 0.31.11 still has legacy loader according to https://www.npmjs.com/package/drizzle-kit?activeTab=versions and upstream https://github.com/drizzle-team/drizzle-orm/issues/5481. No new evidence of a complete stable safe Cloudflare Vite plugin + Drizzle Kit graph. Do not rerun the prior rejected graph merely to prove the same blockers; no speculative override or prerelease. No independent risk disposition: existing PR review list empty at inspection.

CF-02 remains BLOCKED: current exact-name Drive check returned zero matching original files, previous GitHub/source/backup search evidence retained. No new original provenance or SHA256. No repeated missing-fixture invocation.

STEP 01 mandatory gate BLOCKED; STEP 02 NOT STARTED; production NO-GO. No new phase or approval loop. Only resume affected gate when its material prerequisite changes.

### Single remaining gate disposition and owner action

| Gate | Responsible owner | Concrete next input and acceptance |
| --- | --- | --- |
| QA-F03 | Upstream maintainers for supported fixes; project owner and independent security reviewer for any explicitly permitted residual-risk disposition; implementation agent for exact graph qualification | Obtain stable published compatible versions with patched nested ws and removal/replacement of legacy Drizzle loader; include current tsx supported esbuild range, official Vitest successor, and exact registry integrity. Resolve strict peers and full/runtime audit in scratch before promoting. If clean, migrate package.json, package-lock.json, vitest.config.ts, conditional test/tsconfig.json only as necessary and run affected hosted tests/typecheck/build; otherwise no unilateral waiver. Any independent disposition must be candidate/lock/advisory specific, include reachability, controls, expiry and owner. |
| CF-02 | Original fixture custodian/project owner | Supply original pack-395a180893e59dad8ef9d7fa135ecd8b1b399bb1.pack and matching .idx privately from original worktree or backup, with independently supplied SHA256 and provenance. Verify actual pair, fixture:loaded/stats, byte-for-byte index and subrequests <5000 in hosted CI. No synthetic substitution. |

Remaining executable write scope: package.json, package-lock.json, vitest.config.ts, conditional test/tsconfig.json, existing authorized fixture validation paths and workflow, only if actual evidence requires a change. Preserve existing 65-path maximum and all unrelated application bytes. Do not re-run prior successful runtime lanes unless executable identity changes. Existing owner approval is sufficient for in-scope remediation.

Conditional resume: CONTINUE GITRA-FINAL-PRODUCTION-01 STEP 01 — QA-F03/CF-02 ONLY, using the actual live policy/evidence descendant HEAD/tree, immutable candidate 17caa96e44eeae81589a74328edfa295c6b40ab9, approved 65-path implementation scope, and newly supplied evidence. Verify exact candidate and protected parity, run only affected gates, update notes and Drive handoff; no new approval for in-scope work, no blind retry, no Step 02, no publication. If no new inputs, do not execute another CI.

## STEP 01 alternative-resolution assessment and STEP 02 readiness plan — 2026-12-03

Owner requested all blockers fixed, STEP 01 closed and STEP 02 implementation plan, not authorization to bypass an existing mandatory acceptance contract. STEP 01 remains BLOCKED on QA-F03 and CF-02; STEP 02 plan prepared only, NOT STARTED. Main/PR unchanged. Pre-edit anchor 743c54973edfaaa3bcfa90cf46d71116d6bd4b13 / c5dd81e1bd1be660be965c5b654183b5cbb8bb28. Candidate 17caa96e44eeae81589a74328edfa295c6b40ab9 remains isolated; local archive 15780500992 CRC, ZIP SHA256 dc227a747d62ca297ce84bd950ebb94aae32713bcb531140e4e74426e97cf132 and 6 manifest + 29 blob SHA256 checks verified. Rejected graph artifact 15784100465 CRC and 17 manifest entries verified, SHA256 fddbbf1f4622035df8143639588c3276b573082c9ad524366994bf4424f215f0. No new executable changes, no CI, no security-risk acceptance, no replacement fixture generated. Preserve historical 155 focused PASS and 160 runtime observations. Prior full 517 PASS applies to earlier candidate; fresh full count remains Step 02.

New read-only recovery evidence: authorized Vibtools-Project-backup device WIN-IK7N6SD2UBU, C:/Users/Administrator/Desktop/project/Gitra; exact filename-stem search including hidden files completed 0 matches, project root has no uncommitted-fixture directory, .git/objects/pack contains only pack-b787258c16f46eab86344ffa62c2b88d22d4edaf pack/idx/rev. Project parent listing shows Gitra, no second Gitra backup name. No PC build, file write or remote mutation. No original pair/provenance located. This is not exhaustive of all owner or original author backups. Prior Drive/source/artifact searches retained.

QA-F03 alternatives: candidate manifest actually invokes drizzle-kit generate for both D1 and repository DO SQLite; removing it would delete a documented generation capability, not a harmless unused dependency removal. Candidate vite.config.ts uses Cloudflare plugin with SSR/client entries, manifests and Free/Paid Wrangler configuration; deployment consumes generated dist/client and Worker build output. Official Wrangler custom-build route exists (https://developers.cloudflare.com/workers/local-development/wrangler-vs-vite/) but removing the plugin would require a separately reviewed build/asset/deploy integration change and fresh qualification, not a simple patch. Stable drizzle-kit 0.31.11 upstream manifest still declares deprecated esm-loader (https://github.com/drizzle-team/drizzle-orm/blob/main/drizzle-kit/package.json; https://github.com/drizzle-team/drizzle-orm/issues/5481); 1.x prerelease is not approved. New stable tsx 4.23.15 is a supported lead, not a complete secure graph. Rejected scratch audit contains 3 direct advisory IDs: GHSA-37g9-w4hg-h9qr (ws <8.23.0), GHSA-67mh-4wv8-2f99 (esbuild <=0.24.2), GHSA-g7r4-m6w7-qqqr (esbuild >=0.27.3 <0.28.1). Eight audit package rows, not eight distinct vulnerabilities. Do not treat these as the entire currently retained 12-row graph's advisory list. The current retained lock has additional undici, sharp, nested zod and older ws findings. Neither upstream report nor dev-only status proves non-reachability. No evidence of a fully safe stable graph. Do not remove generation/build functionality, force an override, install an unapproved prerelease, or repeat the prior failed graph. An independent reviewer may assess exact residual risk only when owner explicitly permits that route; cannot self-approve.

CF-02 concrete alternate proposal (NOT AUTHORIZED): signed public git/git v2.52.0 annotated tag 8273149fa7c8cbc30474b3d0028b62e2a474e152, peeled commit 9a2fb147f2c61d0cab52c883e7e26f5b7948e3ed, tree 94f1ac8de654644ceff7b83c48619d420e6d37b6 verified through public GitHub API, tag verification true. Use real immutable upstream commit history rather than synthetic objects. Must explicitly amend original-only contract before use; cannot claim it recovers the original pack. No generated fixture yet or measured size/object/delta/depth. Hosted generation from pinned source, deterministic object selection/range, pinned Git binary/config, non-thin pack and independently generated reference idx via native Git; require actual 42–64 MiB pack, <=16 MiB idx, representative real delta coverage and independently verified checksums, git verify-pack, Worker and standalone byte equality, subrequests <5000, confinement negatives, no Git binary commit. Verify fixture shape before accepting; if unable to achieve coverage/budget, fail closed. Preserve original-required mode and record separate alternate provenance and acceptance. Existing exact fixture paths only: vitest.config.ts, test/pack-indexer-fixture.worker.test.ts, test/scripts/validate-fixture-indexer.ts, .github/workflows/baseline-qa-01.yml and authorized notes. No acceptance weakening or substitution without explicit owner amendment.

Next one consolidated decision: owner supplies original fixture or explicitly approves above separate real-corpus acceptance contract; owner chooses secure graph remediation (only when supported evidence exists) or expressly permits independently reviewed candidate-specific risk disposition. No automatic waiver. One bounded execution only once inputs are actionable. Existing 65-path maximum remains, no new scope authorized. No repeated approval for existing in-scope work. Production NO-GO.

### STEP 02 final qualification plan (conditional; not approval or execution)

Use accepted STEP 01 immutable candidate only, with exact final HEAD/tree/patch/lock SHA256, fixture/disposition and independent review inputs. Current candidate is not accepted; do not start. Keep current two-step roadmap, do not create phase-03 or per-test recovery phases.

1. Before entry, verify STEP 01 mandatory dispositions, exact candidate and scope, confirm staging account/tier/region or workers.dev, disposable resource prefix and IDs, permitted budget, test S3/R2 endpoint, credential secret-store access, backup/restore destination, cleanup/rollback boundary and independent reviewer. Do not print credentials. Prepare bounded final qualification orchestration as part of STEP 01 closeout; current QA-F03 scratch-only workflow is not the final matrix. Authorize .github/workflows/baseline-qa-01.yml explicitly for that preparation under existing STEP 01 scope; do not modify executable bytes during STEP 02.
2. One hosted locked-install/full-matrix qualification on exact candidate: integrity/strict peers/full and runtime audit or explicitly approved independent disposition, format/typecheck, all 517 historical assertions plus actual new counts, actual mandatory fixture acceptance, Free/Paid builds, four deployment dry-runs. Distinguish historical counts from new results.
3. Real local production-built Free/Paid x queues/inline with v0/v1/v2 discovery/clone/fetch/push, stale rejection, concurrency/winner/ancestry/fsck/recovery, refs/tags/repo CRUD, web commit exact content, PAT/RBAC/auth/CSRF/demo/initial setup negatives, queue state transition, failure/retry/idempotence; desktop/mobile real browser with keyboard/focus/labels/accessibility/console and clean lifecycle. All must be measured; no generic nonzero PASS.
4. Only separately authorized disposable Cloudflare staging: D1, KV, R2, DO, queues and tier limits; actual scoped S3/R2 TLS/egress/DNS/credential policy, cross-isolate rate-limit, migration/build/deploy failure sequencing, idempotence, backup/restore/version rollback and cleanup. No production mutation. No claim distributed architecture proved by local controls. Actual reviewer/environment protection verification.
5. Verify exact tested tree, changed blobs and protected parity, all evidence and checksums; independent PR #1 review. Only if all mandatory gates pass or receive expressly permitted independent disposition, publish exact qualified candidate non-force expected-SHA to existing QA branch (owner approval required for publication); freeze accepted baseline, docs-only descendant parity, sync Drive. No main merge/release/production deploy. If failed, preserve exact candidate and provide one consolidated causal amendment, not arbitrary new phases.

STEP 02 write boundary remains existing 12 exact evidence notes (notes/18–25 and notes/10,11,12,13 named in original Scope Lock). Application/test/config/schema/workflow/lock/asset bytes frozen during acceptance; orchestration preparation belongs to STEP 01 and already authorized workflow path. External staging resources explicitly named and approved separately. No new write paths for unproven defects. Current missing inputs: STEP 01 accepted tree, actual final workflow, staging authorization and named resources/budget/secret store/backup, independent reviewer. Final approval must bind actual accepted SHA/tree and these inputs, not today's blocked tree as accepted.


## Owner-approved alternate gate qualification — terminal evidence (2026-12-04 UTC)

**STEP 01 BLOCKED; STEP 02 NOT STARTED; production NO-GO.** The latest owner authorization covers the existing 65 paths and separate real-history alternate contract plus submission of a security-risk assessment, not unilateral risk acceptance or pack engine edits. No new phase/branch/PR. Approved anchor 1465ea97b200f6594b4dc17931730637fa81ceb2 / 04288dc906060187733d6d7b7bbd81075564282b. One hosted qualification, trigger 1d0cbd5be5b8afc99b5f099b9ffdc3e6cf7af125 / eda45c4db7cdaf0d4cf2e0bc6bb4faa773f47f36, [run 47231054963](https://github.com/vibtoolshq/Gitra/actions/runs/47231054963), job 144697931051, terminal FAILURE, 2026-12-03T23:50:53Z to 2026-12-04T00:04:56Z. Initial workflow string interpolation error caught before write; first Step 02 draft rejected by structural preflight before write; corrected workflow parsed/executed on runner. No local/RDP build. Independent offline full YAML/shell parsing was not performed. Old candidate recovered exactly before applying isolated alternate-mode changes to vitest.config.ts, test/pack-indexer-fixture.worker.test.ts, test/scripts/validate-fixture-indexer.ts. Original mode preserved, separate alternate stem git-v2.52.0-real-history and PACK_INDEXER_ALT_PACK_SHA256/IDX_SHA256, size and path/hash confinement unchanged or strengthened. Historical 155 focused PASS and 160 runtime observations retained, not fresh full regression/Paid/staging qualification.

### Immutable evidence
- Isolated candidate tree 7c1a130402753b16c2731035d069a3dd9d855539, 606 tracked blobs; artifact 15787990281, ZIP 295850 bytes, SHA256 40cbd959512e2435fb26effcb7ac1bbcd69f58de0152da33a5af36f91f25e097; patch a25aa3d1104e9b2f3791d3b2cf373b21aad74f9039df86db064429e9de05d24e; index ebdba49b3c6106eea35a9d9092c5675b4eb2071356ef0c4dfe9fe01e28e2f54d. CRC + 6 manifest +29 blob +80 ALL.SHA256 entries independently verified; changed 29 Git blobs checked and exact tree reconstructed. 29 changes vs trigger (27 M,2 A); 577 protected trigger entries match independently from live Git tree SHA256 1a840fcdcb4c5172c76339d02c0c05cc8256717df93598c2ad84e9cc3c20d779. 591/606 entries unchanged vs prior candidate; other differences are three validation paths plus workflow/policy/notes. Candidate patch is against the trigger, NOT subsequent documentation/workflow-only head. No candidate publication.
- [Real-history fixture artifact 15788045221](https://github.com/vibtoolshq/Gitra/actions/runs/47231054963/artifacts/15788045221), ZIP 50116364 bytes, SHA256 2fce71e883874f57fba439611a83c2b44b418d1f07f69ae309ae91f303b1afdc. Native pack 48234492 bytes (46.0 MiB), idx 1881552 bytes; SHA256 pack ea55059927ebfe8bd9007699265d54c315b69f34d909c0e59f17a3df9748efef and idx 4c61809a8e32a535d437ff46de17f3d1ee37c867a02556c4ed337da7ea2c7bb2. Pack trailer SHA1 734a676c92273ea4e70e248b3bb302fd5352655c. ZIP CRC + both files independently checked. Source git/git signed v2.52.0 tag 8273149fa7c8cbc30474b3d0028b62e2a474e152, commit 9a2fb147f2c61d0cab52c883e7e26f5b7948e3ed, tree 94f1ac8de654644ceff7b83c48619d420e6d37b6; fetch depth 30000; sorted object list; non-thin native pack generation with --index-version=2 --max-pack-size=46m --delta-base-offset --threads=1 --window=10 --depth=50 --compression=6 --no-reuse-delta --no-reuse-object, repeated identical pack hashes, deterministic size/hash selection before testing, independent native index-pack/cmp/verify-pack. Runner Git 2.56.1 recorded binary SHA256, not pinned in advance; exact archived pair is authoritative. 67160 objects (5963 commits,43948 blobs,17249 trees), 56871 deltas, depth 50. Original missing fixture NOT recovered. Reuse this exact approved real-history pair; no regeneration or lighter corpus selection.

### Actual gates and new CF-02 causal finding
- QA-F03: fresh retained full audit 12 rows (8 high/4 moderate,38 direct advisory IDs), runtime 0, peer integrity 0, typecheck PASS. Lock blob 212c487177955a835850dfc423fc3b1588b7766f / SHA256 730ad644c064d4f0cf7a6e02d68da1906ea9346a58a625a113e0654e7ea1c805; full audit SHA256 e46ba650ab1bfac49eed05b1d30acc4240f6b0b39c78d9ab4ecc3bac3bc3b05f; runtime 6fee1e5342c9c657dba72162da744c51160945c6a94b5c57db9d521fd7b526c1. Supported scratch successor 1.10.3 + vite-plugin 1.72.0 + wrangler 4.171.0 + drizzle-kit 0.31.11 + exact tsx 4.23.15 resolves strict peers, runtime 0, full 8 rows (4 high/4 moderate), residual direct GHSA-67mh-4wv8-2f99 and GHSA-37g9-w4hg-h9qr. TSX direct advisory eliminated in scratch only; graph NOT promoted, existing lock intact. No repeat absent supported material change. Independent assessment submitted and updated [PR #1 comment 7396267290](https://github.com/vibtoolshq/Gitra/pull/1#issuecomment-7396267290). No independent review/disposition at inspection; final human decision must bind corrected candidate and exact lock/audit, scope/reachability, controls, expiry, owner, remediation trigger. No self-approval.
- CF-02: native byte equality PASS in both standalone and Worker (Worker budget assertion after exact index comparison). Actual 25231 subrequests in both, strict <5000 FAIL. Scan 47, resolve+write 25184 (includes 2 writes). Need >=20232 fewer requests (~80.2%). Standalone 3495ms scan +78368ms resolve=81863ms, 7.17MiB typed arrays, 32.9MiB heap, 571.8MiB Node RSS; .refs sidecar 127041064 bytes. Worker 120352ms; actual synthetic case PASS, budget assertion FAIL, later confinement negative FAIL 'Network connection lost'; total 1 PASS/2 FAIL/0 pending. Node RSS not Worker memory measurement; disconnect cause not proven. No weakening threshold, no dropping refs/objects, no bypassing counter or acceptance.
- Read-only source evidence: scan.ts:238-257 sequential bounded reads; resolve/index.ts:99-123 separate single-window readers and byte-budgeted payload LRU; 136-189 OFS fast path; resolve/reader.ts:48-140 discards window on misses/preload at requested offset; materialize.ts:21-109 replays earlier base chains on LRU misses; payloadCache.ts:38-178 deadline-aware eviction then LRU; helpers.ts:52-100 rematerialization and OID/refs construction. packMeta.ts:20-36 counts real successful R2 get; resolve/index.ts:699-719 counts idx/refs writes. Confirmed excessive reads in resolve stage; precise per-reader/cache attribution and resource-disconnect cause still require instrumentation. Large .refs bytes also require bounded memory evaluation; no schema change. Proposed bounded cache/locality remediation (not implemented): measure per-reader real reads and replay; coalesce aligned bounded compressed windows, avoid repeated chain rematerialization, preserve byte budgets and abort/EOF/corruption semantics; evaluate bounded sidecar writing only if evidence requires. Independent small confinement negatives before/separate from heavy fixture; test exact same pack in standalone and Worker, native index equality, <5000 actual requests each, correct .refs and full lifecycle. Focused OFS/REF/scan/connectivity/receive/cancellation regressions, typecheck/build on changed candidate, protected parity. No blind retry or fresh full matrix before Step 02.

### Consolidated conditional scope amendment (NOT YET AUTHORIZED)
Existing 65 paths remain. Add only these 12 exact paths, maximum 77, conditional as a single causal amendment:
- src/worker/git/pack/indexer/resolve/reader.ts
- src/worker/git/pack/indexer/resolve/index.ts
- src/worker/git/pack/indexer/resolve/materialize.ts
- src/worker/git/pack/indexer/resolve/payloadCache.ts
- src/worker/git/pack/indexer/resolve/helpers.ts
- src/worker/git/pack/indexer/resolve/dependencies.ts
- src/worker/git/pack/indexer/types.ts
- src/worker/git/pack/refIndex.ts
- test/pack-indexer.resolve.ofs.worker.test.ts
- test/pack-indexer.resolve.ref.worker.test.ts
- test/pack-indexer.scan.worker.test.ts
- test/pack-ref-index.test.ts
Primary reader/resolve orchestration; other engine/test paths only if measurements demonstrate causal need, refIndex.ts and its test only if sidecar memory evidence requires. No schema/pack format/storage API changes. Existing fixture/CI/notes scope already approved; no repeat approval for those. No other protected paths. Same Step 01 only. Recover 15787990281 with exact trigger/tree/patch and verify 577 protected entries first; reuse 15788045221, validate source/hash/byte equality and budget; one consolidated targeted hosted qualification, freeze new candidate and sync evidence. Independent reviewer decision remains mandatory; owner arrange actual reviewer on existing PR. If missing review or any failing mandatory gate, preserve exact blocked candidate; do not start Step 02.

### Step 02 workflow preparation only
Prepared guarded 12-lane local qualification draft blob 223f37761860cb1739bd0d9db305ada595d5724f at existing .github/workflows/baseline-qa-01.yml; readback verified. Guard requires explicit GITRA_STEP02_AUTHORIZED commit message with exact candidate/fixture artifact IDs and hashes, trigger and candidate tree and independent review ID. Exact recovery/manifest checks, actual fixture reports, reviewed retained audit or zero full audit, fresh audit and regression lanes plus Free/Paid x queue/inline browser-enabled runtime. No direct deploy. Draft structurally checked, not run or fully qualified; explicit final Step 02 approval and disposable staging inputs still required. No automatic acceptance, queue failure/retry/idempotence, accessibility and actual external staging proof remain required. This subsequent branch change is orchestration/evidence only; original CI workflow remains at trigger. Main a14fa71f3b9a603a4e79fd76b08d666ecbebf114 and existing draft PR #1 unchanged in status. No merge/release/deploy.


## 2026-12-04 UTC — STEP 01 consolidated pack remediation terminal evidence

Status: STEP 01 OPEN / NO-GO. STEP 02 not authorized or started. Existing draft PR #1; main a14fa71f3b9a603a4e79fd76b08d666ecbebf114 unchanged. Scope amendment max 77; only five additional causal source/test paths changed in isolated candidate; no refIndex/schema/format/lock change. Original frozen HEAD e24b2ba318e313684cc420f3b00eabe8581b602c / tree bc818287bf931a9016aeed68c5000fdd038ad020 retained as historical anchor. Branch transport HEAD 516c6a6ab4bc775efa5920066e4cd0867de5be9b / tree 26ec0cf2a30170cd944911419c56ac64f75c7459 precedes this notes-only record.

Hosted run 47238853413 (https://github.com/vibtoolshq/Gitra/actions/runs/47238853413), trigger 0056bc549b769b80203d61bfb5a28a5bc8cc3e9d, terminal FAILURE. Artifact 15791220172, ZIP SHA256 658aaf643f28d4c4b28f0474c480bf8c86b625250b54f79daad01d11c5711d40. All 5 manifest, 34 blob and 65 full checksums independently verified. Exact corrected candidate tree 17a6d46fc4ad1471f09dc8b20f62558f3ceb34f5 independently reconstructed; prior candidate recovered index byte-identical to artifact 15787990281 tree 7c1a130402753b16c2731035d069a3dd9d855539; 601/606 entries unchanged, all five changed blob identities independently verified. New blobs: resolve/index.ts 9dcaa472dcec73ae6a9641d6c6d78c42e0b02063; resolve/materialize.ts 06e1c0ab1afaf229986c257921339dbf47371559; resolve/payloadCache.ts e1059170c7203dea06215750c3ef9ce66758db0e; resolve/reader.ts 7690d1a198a4ae55136f08e52c4bf8a978ab8d25; test/pack-indexer.resolve.ofs.worker.test.ts 86e21914aec98e054b62d5106b91042a19992189.

CF-02 actual standalone and Worker index byte equality PASS; each 2630 actual subrequests (47 scan + 2581 resolver + 2 writes), down from 25231; zero delta replays, 3410 payload misses, 56871 hits. Same immutable fixture artifact 15788045221, pack SHA256 ea55059927ebfe8bd9007699265d54c315b69f34d909c0e59f17a3df9748efef / idx 4c61809a8e32a535d437ff46de17f3d1ee37c867a02556c4ed337da7ea2c7bb2, 67160 objects. Prior fixture native verify-pack independently PASS. No budget increase or counter bypass. Affected unit 10/10 and Worker 66/66 PASS; independent confinement negative 1/1 PASS (2 deliberately excluded by name). Combined Worker fixture 2/3: actual real-history test PASS; subsequent confinement test fails Network connection lost after workerd disconnect. Not proven to be memory, security defect or fixture-service defect. Do not mark combined suite PASS or blindly rerun. Sidecar unchanged 127041064 bytes. Typecheck/build logs completed. Full suite and mandatory CF-02 closure remain blocked on observed runtime disconnect pending causal resolution or expressly permitted independent disposition.

QA-F03: peers exit 0, runtime audit exit 0, full audit exit 1 (8 high/4 moderate). Retained lock SHA256 730ad644c064d4f0cf7a6e02d68da1906ea9346a58a625a113e0654e7ea1c805; blob 212c487177955a835850dfc423fc3b1588b7766f. Fresh full audit SHA256 e46ba650ab1bfac49eed05b1d30acc4240f6b0b39c78d9ab4ecc3bac3b05f; runtime SHA256 6fee1e5342c9c657dba72162da744c51160945c6a94b5c57db9d521fd7b526c1. PR reviews empty at terminal inspection. Actual independent reviewer must address exact corrected tree and lock/audit; no self approval/automatic waiver. No publication.

Transport disclosure: original connector run registration delayed; native workflow push rejected for missing OAuth workflow scope, then connector guard-only commit 38696623a41af1d38f9998960aedca4e38d5c7cf and native empty trigger commit 516c6a6ab4bc775efa5920066e4cd0867de5be9b. Original connector run registered later; only one hosted qualification observed. Step 02 local-qualification job skipped. No retry or further build. Preserved prior Step 02 guard. Full local YAML parser unavailable; shell/JS syntax preflight 24/9 blocks. Job details API timeout/502; downloaded artifact independently verified. Retain candidate and archived fixture; no STEP 02 trigger.


## Owner-approved consolidated continuation — exact remaining scope

Starting branch HEAD 25469d60ab5d81e63d0738facd7926bdb86d32b8, tree 7021551aba63d78c6df6e75e9414c049c9868b32; recovered candidate 17a6d46fc4ad1471f09dc8b20f62558f3ceb34f5 (artifact 15791220172, SHA256 658aaf643f28d4c4b28f0474c480bf8c86b625250b54f79daad01d11c5711d40). Original patch base is 1d0cbd5be5b8afc99b5f099b9ffdc3e6cf7af125, not transport trigger 0056bc549b769b80203d61bfb5a28a5bc8cc3e9d. Owner approved S01–S12, STEP02 conditional on all STEP01 gates, no separate approval for in-scope local work. Maximum 34 paths (21 executable/config and 13 notes); previous 77-path limit retained. Primary: .github/workflows/baseline-qa-01.yml, vitest.config.ts, test/pack-indexer-fixture.worker.test.ts, test/scripts/final-production-acceptance.mjs. Conditional only with causal evidence: src/worker/git/pack/indexer/resolve/{reader,index,materialize,payloadCache,helpers,dependencies}.ts, src/worker/git/pack/indexer/types.ts, src/worker/git/pack/refIndex.ts, test/pack-indexer.resolve.ofs.worker.test.ts, test/pack-indexer.resolve.ref.worker.test.ts, test/pack-indexer.scan.worker.test.ts, test/pack-ref-index.test.ts, test/scripts/validate-fixture-indexer.ts, package.json, package-lock.json, vite.config.ts, test/tsconfig.json. Notes: notes/10-PRODUCTION-PHASE-ROADMAP.md, notes/11-PRODUCTION-PHASE-EXECUTION-LOG.md, notes/12-PRODUCTION-ERROR-HANDLING-INVENTORY.md, notes/13-PRODUCTION-ACTUAL-STATUS.md, notes/18-FINAL-PRODUCTION-01.md, notes/19-FINAL-TWO-STEP-BASELINE.md, notes/20-FINAL-TWO-STEP-FORENSIC-REPORT.md, notes/21-FINAL-TWO-STEP-ROADMAP-AND-SCOPE.md, notes/22-FINAL-TWO-STEP-EXECUTION-LOG.md, notes/23-FINAL-TWO-STEP-ERROR-HANDLING.md, notes/24-FINAL-TWO-STEP-ACTUAL-STATUS.md, notes/25-FINAL-TWO-STEP-EXACT-PATCH-REFERENCE.md, notes/CURRENT-BASELINE-AUDIT-AND-FREEZE.md. All other files frozen against recovered candidate; original main unchanged. Candidate and fixture archives independently hashed; exact 606-entry tree reconstructed, full audit hash e46ba650ab1bfac49eed05b1d30acc4240f6b0b39c78d9ab4ecc3bac3bc3b05f. Actual review list empty. Lifecycle hypothesis: unconsumed R2 and service response bodies plus full pack retained in Worker; correction targets test resource lifecycle and bounded streaming, no asserted OOM or proven resolver defect. Require same-runtime post-fixture service/R2 probe; all original tests preserved. Preserve lock absent proven compatible secure graph. No external staging authorization, publication, merge, release or deploy. One targeted hosted qualification; no blind rerun.


## 2026-12-04 UTC — approved consolidated remaining remediation, terminal checkpoint

**STEP 01 OPEN / STEP 02 NOT STARTED / PRODUCTION NO-GO.** Owner approved remaining 34 exact paths, existing 77-path maximum, one targeted hosted qualification and conditional STEP02 only after verified closure. No new phase, branch, PR or repeated in-scope approval. Starting approved HEAD 25469d60ab5d81e63d0738facd7926bdb86d32b8 / tree 7021551aba63d78c6df6e75e9414c049c9868b32. Scope Lock 24f0ad8292ea72544aa390898bc79f3659b66ace / ce1b81d2f288337b23b79148b278b5f6c1a10b04. Trigger 8460497119aaf5c1659e90cedbc0726442d40f2a / 8b0f59889ce2e8a496db8341ddf5ebdb0241bd19. One new hosted [run 47243178728](https://github.com/vibtoolshq/Gitra/actions/runs/47243178728), terminal FAILURE, 2026-12-04T01:24:11Z–01:26:32Z; lifecycle job 144738798079; Step02 job 144738800589 SKIPPED. Connector registration delayed but no additional push/trigger. Prior delayed native transport run 47239541762 (from earlier authorization, trigger 516c6a6ab4bc775efa5920066e4cd0867de5be9b) was subsequently observed terminal FAILURE, artifact 15790012057 SHA256 76ea24660aaba9d5cc410488d12c6073a2403d8681f3cdda2245930725b315be independently verified; same prior candidate 17a6d46fc4ad1471f09dc8b20f62558f3ceb34f5, 2630 both modes, combined fixture 2/3, affected 76/76, same audit hashes. Corrects previous provisional one-run observation; no new retry of that old run.

New immutable artifact 15793720119 ZIP SHA256 1304508ed68b2f577de2f4f22e48efa54b44b1481d5a03faddc426afcdebdfb5 (2,980,301 bytes). Independently verified 5 manifest, 35 blob, 68 full checksums, 606-entry index and exact reconstructed tree 97d51319aa2f2880c7e93cd873bcd414e08f39c2; recovered index byte-identical to prior candidate. 602/606 records protected, four changed allowed paths, modes unchanged: .github/workflows/baseline-qa-01.yml d0a7cfc57712feaa899505bf18b86d7a12abca58; test/pack-indexer-fixture.worker.test.ts 71ef8fc628b7251e0380ad6e135226ab28299272; test/scripts/final-production-acceptance.mjs 475744ffd6e8944a13e114827b038c251ff4d2c3; vitest.config.ts c05666be224a3872d3c7cee1669a684348f14c0a. Patch relative to original immutable 1d0cbd5be5b8afc99b5f099b9ffdc3e6cf7af125, not most recent trigger. Full candidate 35 cumulative changed paths relative to original patch base; all four new changes within remaining primary scope. No resolver/refIndex/lock/schema/UI/feature changes. Branch contains workflow and evidence notes only; application candidate isolated. Workflow YAML independently parsed, guarded Step02 prefix semantics retained with 4/4 fixture and post-health requirement, task-control lane for existing queue handler failure/replay tests, browser AX named controls, Tab focus, console error checks and stable deletion observation prepared. Script syntax independently checked; no Step02 browser/runtime matrix run, no claim actual built-queue injected failure/retry qualification, no staging mutation.

CF-02: fixture service returns bounded chunks of exact verified snapshot; Worker streams pack into FixedLengthStream instead of retaining full pack; all synthetic/negative response bodies consumed, exact test-owned pack/idx/refs keys cleaned, sidecar size assertion and same-runtime post-fixture service/R2 health added. Native verify-pack -v captured and PASS (67160 objects, 56871 deltas, depth 50). Fixture archive unchanged 15788045221 SHA256 2fce71e883874f57fba439611a83c2b44b418d1f07f69ae309ae91f303b1afdc. Standalone 2630 actual subrequests, byte-identical idx, total 9376ms, RSS growth 476.1 MiB (Node only); Worker 2630, byte equality, scan 3610ms, resolve 12376ms, total 15986ms, zero delta replay, sidecar 127041064 bytes, cleanup marker PASS. Combined fixture 3/4 PASS: synthetic, real fixture, post-fixture service and R2 health all PASS; original confinement negative fails Network connection lost in 2ms immediately following heavy fixture teardown. Independently executed confinement 1/1 PASS (3 filtered). Affected Worker 66/66 and ref-index unit 10/10 PASS; formatting 3 scoped files, typecheck and Free build completed, build chunk-size warning retained. The post-health PASS refutes a persistent whole-runtime outage; exact transient service/RPC stream cause still unproven. Do not claim OOM or security bypass; do not hide failing test by ordering or accepting separate runs. No additional hosted run under one-run approval; no final acceptance/publication. Follow-up causal work should instrument each forbidden service fetch with request lifecycle/transport evidence and retained test-context resource state, verify error arises before/after host handler, then smallest proven correction without changing confinement, pack format or budgets.

QA-F03 retained lock blob 212c487177955a835850dfc423fc3b1588b7766f SHA256 730ad644c064d4f0cf7a6e02d68da1906ea9346a58a625a113e0654e7ea1c805. Fresh full/production/peer reports byte-identical to previous artifact: full SHA256 e46ba650ab1bfac49eed05b1d30acc4240f6b0b39c78d9ab4ecc3bac3bc3b05f, runtime 6fee1e5342c9c657dba72162da744c51160945c6a94b5c57db9d521fd7b526c1, peers bc434a57b7b97c0190c1518f73c83758c7771fa28c2477b4a14cbe1cebf1a7c2. Exits 1/0/0, full 8 high + 4 moderate, runtime 0. Cloudflare renamed pool migration and Drizzle prerelease are not demonstrated secure compatible graph; no unsafe upgrade or lock changes. PR #1 actual independent reviews empty; updated risk assessment submitted as conversation comment 7397865535, not approval. Reviewer authority and disposition still mandatory. No staging account/resource IDs/tier/budget/secret store/backup/cleanup authorization. No main merge, release, external staging or deployment; main a14fa71f3b9a603a4e79fd76b08d666ecbebf114 and draft PR #1 preserved. Existing conditional owner authorization for local Step02 remains but cannot be activated while CF-02 and QA-F03 are open. No new phase or approval for in-scope work; one targeted hosted run consumed; no blind retry. No accepted production baseline freeze.


## Owner-approved final causal remediation and sequencing amendment

Approved anchor abe6c001eeeab99116ac6c63985a07668964c0db / 3cb42e1d27e6ff1dd740badcaf711c08f198c97f; isolated candidate 97d51319aa2f2880c7e93cd873bcd414e08f39c2, artifact 15793720119 SHA256 1304508ed68b2f577de2f4f22e48efa54b44b1481d5a03faddc426afcdebdfb5, patch base 1d0cbd5be5b8afc99b5f099b9ffdc3e6cf7af125, trigger 8460497119aaf5c1659e90cedbc0726442d40f2a. Retain previous 34 exact paths above; add only test/repository-delete.worker.test.ts (35 maximum remaining, cumulative cap 78 if additional). F01–F07 per owner approval. Primary five paths: workflow, vitest.config.ts, fixture test, final-production-acceptance.mjs, repository-delete test; conditional 17 unchanged; notes 13 unchanged. All other paths/modes/blob identities protected. Preliminary independent hosted lanes permitted before STEP01 closure, never final acceptance. One consolidated hosted cycle plus at most two targeted additional runs only on material new causal evidence/change. No production mutations or publication before all mandatory gates. No independent review or staging inputs yet. Upstream PR 14850 titled Disable keep-alive timeout on loopback server; Gitra-specific causality not yet proven. Official Vitest plugin migration may be qualified, not promoted unless secure compatible graph established. Preserve exact retained lock otherwise. No new branch/PR/phase.
