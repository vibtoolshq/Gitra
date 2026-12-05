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

## Exact diagnostic patch reference
.github/workflows/baseline-qa-01.yml mode 100644, old blob 911a9fea2cfeb61c87d1452b4a64b312e6098dd4, new blob 184acdef0369c4788ef3afda92636091958a31a1. Workflow SHA256 873fc086ff1e794f10fcb269880c0782447e4730a7816909d8bf6c3fc2852c35. Appended proxy-observation job prefix GITRA_STEP01_PROXY_TRACE; job SHA256 0c12bb51fd40ea0c4095315f04a8a8b30bf73a32f47f541632ecdeda6e7b82cd. Existing workflow prefix unchanged. Eight unique published-module instrumentation anchors checked. Temporary observer SHA256 76dfed16a619f383422c95a6b514ed65a3e60d7dcfb5ef14b9b446a6e9dfc658. Original module restored. Trace captures bounded diagnostic IDs, timing, method, queue, port, status and socket tuple/count/ownership only; no payloads/auth. Retained candidate patch unchanged.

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

## Independently verified archived patch path/blob/mode ledger

This is the recovered existing 42-path historical patch from immutable archive, not a new write scope or permission to publish. Zero SHA means addition. All entries 100644; 40 modified + 2 added. Exact full-index patch digest above. New executable scope unchanged, no new writes. Existing latest QA docs must not be overwritten by historical note postimages.

| Path | Old blob | New blob | Status / mode |
| --- | --- | --- | --- |
| .github/workflows/baseline-qa-01.yml | 724cd2ab16f72c9d3909b63c83467b58584a095c | 9631035c4d2baa9892b3552ef923925a6afb7d2f | M / 100644 |
| .github/workflows/deploy-cloudflare.yml | f0dd08b9b5f1fe99c8baa65af2b2e2bacace3026 | fae147e91499956da149df34197f2a0c4adfa38a | M / 100644 |
| AGENTS.md | db91431d39f7a0bd45c9625f751d180ecc303e52 | 6c248efaa9787a2b391b66e87b3284c28b89ab12 | M / 100644 |
| README.md | ef3531322d328c605a47af0b4d979c6131a158b4 | 9025bf10486fd550c6abb337a515b556c9017a45 | M / 100644 |
| docs/CLOUDFLARE_DEPLOY.md | 78315c8c4e0be26ed6fdf00a01dff612ecdaf776 | 82dee82619e2da790bf9c5f2d4b1026a2b0d61bc | M / 100644 |
| notes/18-FINAL-PRODUCTION-01.md | 6a7921a2e1ec05c014b8d77cc349f2323a8ca56f | c6160c596b710a84551936c296a003b3017ff45b | M / 100644 |
| notes/20-FINAL-TWO-STEP-FORENSIC-REPORT.md | 481ccd40ee7432ea2ae598568ab9795e392ca82c | 9367b967940151d311d66aa02beadcc85ae9ca9d | M / 100644 |
| notes/21-FINAL-TWO-STEP-ROADMAP-AND-SCOPE.md | 568d0a03e2b812014175edae74d4aa1816d5ef85 | 1b526ee7569d4819694ed9700c8df1d7514f9b9c | M / 100644 |
| notes/22-FINAL-TWO-STEP-EXECUTION-LOG.md | da9f0ff6560aff5f70183f02f49e292bc027d279 | d730542c15f65ee373121411cd7e663fd876fa63 | M / 100644 |
| notes/25-FINAL-TWO-STEP-EXACT-PATCH-REFERENCE.md | 1680658ef48a9b668d310acdf559a580c0686d2e | 729d768565ac0826fc8674293f6bcf03dc383e3f | M / 100644 |
| package.json | 0856e6572314f66bbcbe8db68a4228ae2366c565 | 8449376d720df68812a34807f2af53b96947a6a3 | M / 100644 |
| scripts/cf-auto-deploy-lib.mjs | e553a6ae28b51512a4a2ac9428f3276e2a0aa624 | 566f3344b5c728a73593d7ab6e83c56019fc5483 | M / 100644 |
| scripts/cf-auto-deploy.mjs | 40dcfc5e985f1f21ce77abe4acac0312a62aa425 | ba6b2c4f8b56919c1e10d6ef3e8ae7e0b2dfdaec | M / 100644 |
| src/client/server/error.ts | a1f1c5234f720ebbb241986b2706f832cde50613 | 4276348c4ec00c9c0ba4f31f72c70fbe3e3a90cf | M / 100644 |
| src/shared/storage/accounts.ts | dcce3d4b9a6e46a63fab1674564be72e2b0eeca6 | 7afb4df089437b416614be7b1fc39288dd2e4578 | M / 100644 |
| src/worker/auth/origin.ts | ce52a884ad96ab011fe1677b1c3ec2da2857cc15 | a522852d0cfa2903e1011aa3a6d7118a059d887a | M / 100644 |
| src/worker/common/logger.ts | f6741e054267dd29a15a95ccfd94c6fc23c1236a | 12813607fe4a0d1136ff61a5cfe17c2c25b8bf63 | M / 100644 |
| src/worker/git/core/protocol.ts | 1dc578e71b0451599e6c44641840c1d6c2632495 | e7af6d517f293e56125151fe896d0ea4f250b746 | M / 100644 |
| src/worker/git/operations/uploadStream/index.ts | 770c7eedc933e6b04a4ee61cf26e3865b3db798d | 25711d67c502d346b82f5b02ff99b18da888bd89 | M / 100644 |
| src/worker/git/pack/indexer/resolve/index.ts | b6e00ccdd032ac1b4d9dfb789de1b7cb1dc7fb77 | 9dcaa472dcec73ae6a9641d6c6d78c42e0b02063 | M / 100644 |
| src/worker/git/pack/indexer/resolve/materialize.ts | d8be58b57ecc14ebba1bf34d58e9a53d56376fc2 | 06e1c0ab1afaf229986c257921339dbf47371559 | M / 100644 |
| src/worker/git/pack/indexer/resolve/payloadCache.ts | 20c8a7ecbdff5e1e67d2f7089342be3704ac1646 | e1059170c7203dea06215750c3ef9ce66758db0e | M / 100644 |
| src/worker/git/pack/indexer/resolve/reader.ts | 03be663536a0de0a529cf30764a5e934cd2b2e7e | 7690d1a198a4ae55136f08e52c4bf8a978ab8d25 | M / 100644 |
| src/worker/routes/adminStorage.ts | 70edcc04a4020c2ca40d019e418609f1076b692a | 4c25c2dfb50cd088d8d71f10ede4e4ac448388d2 | M / 100644 |
| src/worker/routes/git.ts | bf5f82d3b3014c75a88e827a1df5b90a22ca31f5 | 3759414242c94e0f9c4c1d4bc80721dcd414ae13 | M / 100644 |
| src/worker/storage/client.ts | 0614cd545f16ffe220abb00fa519aa722ff12c88 | 9b28bd3c5721d98923dee4993b4f7a818b651c61 | M / 100644 |
| test/admin-auth.test.ts | 9ea7d38206c154c4e61273b136bbbe1d38265e98 | 9e81c89fb1e840336011797743e472ce303e9bca | M / 100644 |
| test/admin-storage.worker.test.ts | e4456ab05e6a4a167f8d5a1568f57f361ca34e31 | ef3e48cac0398cbcc6a13da212913625dbc81c71 | M / 100644 |
| test/cf-auto-deploy.node-test.ts | 896a555ad0ffa6661e304b1f95bb0c3df3464284 | 658edd5ef31a0bdb37daaaf9d81e09decd307870 | M / 100644 |
| test/error-boundary.worker.test.ts | 6d53f17a154f1903498cbc9a27504c208a2e1799 | 5d67a1e8dff342137c33a3d0809c840f58330cae | M / 100644 |
| test/error-handling.test.ts | aa9202e9e4e6e1021b94c2e91d9075e6aeb4359f | 1964a57647b9a1ebecb60b877eb57ce1ef95a578 | M / 100644 |
| test/fetch-streaming.worker.test.ts | 480f3e52922ca98e4b234600bef3215ee09db01a | 7f2a22cd6be914eb6a2cc8f8da0584d25d3c6c4c | M / 100644 |
| test/info-refs.worker.test.ts | 3e1911cda83e4b96a5bfb995f088cd050c13493a | 16bb367ec7d01e61677401e5cde4cab7f1c1645c | M / 100644 |
| test/logger.test.ts | 0000000000000000000000000000000000000000 | 74f0fdf793c714233a5eb3eff9b36827a6f19923 | A / 100644 |
| test/pack-indexer-fixture.worker.test.ts | 65c8d2611b8e69f1e7fd7c39756ecfd53d02ab6a | 664167a94385bf0e43e979c9b0f7c46073851551 | M / 100644 |
| test/pack-indexer.resolve.ofs.worker.test.ts | d7619e17e3a0d77f31104f5ff5f00bd1712bd51f | 86e21914aec98e054b62d5106b91042a19992189 | M / 100644 |
| test/repository-delete.worker.test.ts | 9752f58de1a05006c246d1197b10a3ffbbf0ec60 | aa166b994350d354d17532e481e5ed65cf30f928 | M / 100644 |
| test/scripts/final-production-acceptance.mjs | 0000000000000000000000000000000000000000 | 4b4f8b51d8f644194c859b2d16726734906e5f87 | A / 100644 |
| test/scripts/validate-fixture-indexer.ts | b5b4ce782079bd5166bc13d9b2ebc6af615f30b5 | 1d70b4d2b08bfd91e7a8c6cc1e09eed21e835486 | M / 100644 |
| test/storage-accounts.test.ts | f141ee476e6bcd33e54fc180ade762bc3e454dbb | 46e2e62bfe922f132105b2e5636f980b5c46c36a | M / 100644 |
| vite.config.ts | 2a18f355dfb3086fb1e9a5f481f7f2a4add69090 | a03f5835305a9f401ecfafb4e9540c6c1f2ed0ba | M / 100644 |
| vitest.config.ts | b3c6bd437e4a58efa5e6cba1da6a79eafd836e8f | 45b6441045e94d0af92c6ac286f34e4b28891666 | M / 100644 |

Candidate F01 postimages inspected: src/worker/git/core/protocol.ts lines 44, 79–103, version1 line and Vary/no-store; src/worker/routes/git.ts line 515 protocol negotiation; lines 146–159 refsData head guard returns explicit 503/no-store. test/info-refs.worker.test.ts lines 49–72 legacy refs, 74–99 genuine unborn HEAD, 101–147 failed metadata RPC/no-store. This is existing archived code, not new changes. Prior C05 red/green evidence preserved. No fresh execution of these tests. Do not overwrite with QA preimages.

---

<!-- Prior checkpoint preserved below; newer status above controls. -->

# Exact patch references and code proof — latest preflight

**2026-12-05 — owner-requested documentation-only continuation plan. PRODUCTION NO-GO.** This section supersedes conflicting current-state claims below, not historical evidence or approvals. Existing FINAL-PRODUCTION-01 STEP 01/02 only; 0/2 final steps accepted. No executable work authorized by this record. Prior one-run allowance consumed. Source/candidate/live identities are distinct. No main merge or deployment.

## Exact immutable anchors

- Canonical repository: https://github.com/vibtoolshq/Gitra; existing branch qa/baseline-qa-01, draft PR #1 open/unmerged; main a14fa71f3b9a603a4e79fd76b08d666ecbebf114 / 99aa57bf45ab39ee5666891423e75b7b7e24a67c.
- Audited pre-documentation HEAD 64a7ffc2aba9b1e07a5cdcd2c0dfe2527d6ebeb2; tree 629f1761b55278e73d15a8bc76366a57e03bd5c9; recursive 604 blobs + 76 directories = 680, non-truncated. No application change. The later documentation commit is an evidence-only descendant; verify its SHA/tree and nine-path diff before implementation.
- Retained isolated tree f8ebead39626dcab577b7447ce7eca22e9f31090; artifact [15917941106](https://github.com/vibtoolshq/Gitra/actions/runs/47484340644/artifacts/15917941106); size 3090555; unexpired through 2027-03-05; API digest sha256:fb527e17df8a87fb4bdc1a991b11af9bd3c5ed51f19376ba2a5d07e3c1d1e641. Index SHA256 5e7496ee391423dab585e253efddd749326106bfa6e4e5261d3d523606c3d197 (previous independently verified evidence, not recalculated this turn).
- Patch base 1d0cbd5be5b8afc99b5f099b9ffdc3e6cf7af125 / eda45c4db7cdaf0d4cf2e0bc6bb4faa773f47f36, freshly read Git object (604 blobs). Original workflow trigger 1ea2a264dbf2fc399d25e35dcb47ad1469eb8dd0 is NOT patch base. Previous verification: 606 candidate index entries, 42 exported Git blobs, 77 checksums. Current GitHub tree API returns 422 for isolated tree; archive binary not exposed by current GitHub connector. Fresh API digest matches, raw archive reconstruction pending before implementation. Never invent postimages or infer exact archive path inventory from blob count.
- CI 47489109658 skipped (docs-only); 47488637647 failure (diagnostic, not new seal); 47484340644 failure 11/14 (retained tree). Artifact 15919895646 is diagnostic ONLY, not a replacement candidate. Original immutable fixture 15788045221, SHA256 2fce71e883874f57fba439611a83c2b44b418d1f07f69ae309ae91f303b1afdc, unchanged.


## Fresh code proof — QA branch preimages (not the isolated candidate)

All source excerpts below were read at audited HEAD 64a7ffc2aba9b1e07a5cdcd2c0dfe2527d6ebeb2; blob IDs are immutable. Exact code for the already-corrected candidate is archived in patch.diff; do not substitute these older preimages for candidate postimages. No new executable patch is claimed for unproven RCA.

### F01 — legacy discovery: protocol.ts

[src/worker/git/core/protocol.ts lines 26–29](https://github.com/vibtoolshq/Gitra/blob/64a7ffc2aba9b1e07a5cdcd2c0dfe2527d6ebeb2/src/worker/git/core/protocol.ts#L26-L29), blob 1dc578e71b0451599e6c44641840c1d6c2632495:

```ts
const chunks: Uint8Array[] = [];
chunks.push(pktLine("version 2\\n"));
chunks.push(pktLine(`agent=git-on-cloudflare/0.1\\n`));
chunks.push(pktLine("ls-refs\\n"));
```

[src/worker/routes/git.ts lines 496–499](https://github.com/vibtoolshq/Gitra/blob/64a7ffc2aba9b1e07a5cdcd2c0dfe2527d6ebeb2/src/worker/routes/git.ts#L496-L499), blob bf5f82d3b3014c75a88e827a1df5b90a22ca31f5:

```ts
if (authorized.kind === "response") return authorized.response;
const { cacheCtx } = authorized;
return await capabilityAdvertisement(c.env, service, route.doName, cacheCtx);
```

Prior artifact verification records actual candidate Git-Protocol negotiation v2 -> 2, v1 -> 1, absent -> 0, legacy HEAD/refs and peeled tags, Vary and fail-closed advertisement; recover exact archived delta. Do not author another protocol implementation. Validate actual clone/fetch (not just ls-remote).

### C05 — false-empty metadata response (already corrected in candidate)

[src/worker/routes/git.ts lines 131–149](https://github.com/vibtoolshq/Gitra/blob/64a7ffc2aba9b1e07a5cdcd2c0dfe2527d6ebeb2/src/worker/routes/git.ts#L131-L149):

```ts
const result = await getHeadAndRefs(env, route.doName, cacheCtx);
return { head: result.head, refs: result.refs };
```

```ts
const { head, refs } = refsData || { refs: [] };
```

Prior red/green 47255649125: metadata RPC failure incorrectly returned 200; existing candidate rejects undefined HEAD as 503/no-store, legitimate empty unborn HEAD and recovery pass. This is NOT R01 root cause. Test test/info-refs.worker.test.ts; preserve archived correction.

### F02 / R01 — busy lease behavior (do not replace)

[src/worker/git/receive/streamReceivePack.ts lines 263–273](https://github.com/vibtoolshq/Gitra/blob/64a7ffc2aba9b1e07a5cdcd2c0dfe2527d6ebeb2/src/worker/git/receive/streamReceivePack.ts#L263-L273), blob 112a31fb6f6045e30ae40fd7a47d60056913b531:

```ts
const begin = await stub.beginReceive();
if (!begin.ok) {
  log.warn("receive:block-busy", { retryAfter: begin.retryAfter, mode: "streaming" });
  logReceiveEnd(log, 503, { reason: "receive-lease-active" });
  return new Response("Repository is busy receiving; please retry shortly.\\n", {
    status: 503,
    headers: {
      "Retry-After": String(begin.retryAfter),
      "Content-Type": "text/plain; charset=utf-8",
    },
  });
}
```

[src/worker/do/repo/repoDO.ts lines 168–171, 189–192](https://github.com/vibtoolshq/Gitra/blob/64a7ffc2aba9b1e07a5cdcd2c0dfe2527d6ebeb2/src/worker/do/repo/repoDO.ts#L168-L192), blob 1927f20050be941c14f72634edc723ccf44cbb2a, delegates getHeadAndRefs and beginReceiveLease after ensureAccessAndAlarm. refs.ts blob 65675658b2d8016f879cf72618d423f937d89936. Latest diagnostic actual pre-Worker delay vs fast DO/response, no proven app patch. Conditional proof required before touching these protected-by-default files. Retain limiter, RPC boundaries, tagged unions and 503 semantics.

### F06 — deployment naming/secret/migration preimages

[scripts/cf-auto-deploy-lib.mjs lines 219–235](https://github.com/vibtoolshq/Gitra/blob/64a7ffc2aba9b1e07a5cdcd2c0dfe2527d6ebeb2/scripts/cf-auto-deploy-lib.mjs#L219-L235), blob e553a6ae28b51512a4a2ac9428f3276e2a0aa624:

```js
const appName = normalizeAppName(cliFlags.appName || env.APP_NAME || "git-on-cloudflare");
// Separate existing source excerpts, lines 232–235:
const d1Name = String(env.CF_D1_NAME || appName).trim();
const kvTitle = String(env.CF_KV_TITLE || `${appName}-routes`).trim();
const r2Bucket = normalizeAppName(env.CF_R2_BUCKET || `${appName}-repos`);
const queueName = normalizeAppName(env.CF_QUEUE_NAME || `${appName}-repo-maint`);
```

[scripts/cf-auto-deploy.mjs lines 407–418, 447–456](https://github.com/vibtoolshq/Gitra/blob/64a7ffc2aba9b1e07a5cdcd2c0dfe2527d6ebeb2/scripts/cf-auto-deploy.mjs#L407-L456), blob 40dcfc5e985f1f21ce77abe4acac0312a62aa425: ensureD1/ensureKv/ensureR2/ensureQueue by configured names run before existing secret lookup:

```js
const existingSecrets = await listWorkerSecretNames(
  deployConfig.apiToken,
  accountId,
  deployConfig.appName
);
const secretPlan = planSecretReconciliation({
  existingRemoteSecretNames: existingSecrets,
  envSecrets: deployConfig.envSecrets,
  forceRotate: deployConfig.forceRotateSecrets,
});
```

[scripts/cf-auto-deploy-lib.mjs lines 309–375](https://github.com/vibtoolshq/Gitra/blob/64a7ffc2aba9b1e07a5cdcd2c0dfe2527d6ebeb2/scripts/cf-auto-deploy-lib.mjs#L309-L375) generated name = deployConfig.appName, workers_dev: true; routes only if appDomain provided. [scripts/cf-auto-deploy.mjs lines 475–518](https://github.com/vibtoolshq/Gitra/blob/64a7ffc2aba9b1e07a5cdcd2c0dfe2527d6ebeb2/scripts/cf-auto-deploy.mjs#L475-L518) remote D1 migrations precede Vite build and Worker deploy; secret file mode 0600 removed in finally. Actual Worker name differs from storage prefix; exact existing identity is independently verified. Risk is supported by source, repeat-deploy defect not yet reproduced. Test existing test/cf-auto-deploy.node-test.ts blob 896a555ad0ffa6661e304b1f95bb0c3df3464284, existing name/secret/initial config controls. Upgrade mode design contract (pseudocode ONLY; not compilable or approved implementation):

```text
read actual account, active deployment, current bindings, secret names, domain and flags
compare all against owner-approved expected deployment and exact resource identifiers
if anything missing, mismatched, stale, or rotation requested: stop before side effects
use actual Worker identity for secret lookup; use existing resource identities separately
require verified backup and migration compatibility; stage exact artifact
recheck expected active version and binding map; only separately approved deployment
```

### F03 / CI protection

package-lock.json blob 212c487177955a835835850dfc423fc3b1588b7766f, prior verified SHA256 730ad644c064d4f0cf7a6e02d68da1906ea9346a58a625a113e0654e7ea1c805; full audit e46ba650ab1bfac49eed05b1d30acc4240f6b0b39c78d9ab4ecc3bac3bc3b05f; runtime audit 6fee1e5342c9c657dba72162da744c51160945c6a94b5c57db9d521fd7b526c1. No stable new graph proven. Read exact graph, no fabricated dependency versions or advisory mapping.

[baseline-qa-01.yml lines 4–18, 463–465](https://github.com/vibtoolshq/Gitra/blob/64a7ffc2aba9b1e07a5cdcd2c0dfe2527d6ebeb2/.github/workflows/baseline-qa-01.yml#L4-L18), blob 911a9fea2cfeb61c87d1452b4a64b312e6098dd4: QA push triggers run record, job gates require GITRA_FINAL_TRANSPORT_CAUSAL or GITRA_STEP02_AUTHORIZED commit-message prefixes. Documentation commit deliberately uses neither prefix. [deploy-cloudflare.yml lines 3–5](https://github.com/vibtoolshq/Gitra/blob/64a7ffc2aba9b1e07a5cdcd2c0dfe2527d6ebeb2/.github/workflows/deploy-cloudflare.yml#L3-L5), blob f0dd08b9b5f1fe99c8baa65af2b2e2bacace3026: workflow_dispatch only. Cloudflare Git auto-build is main only. No dispatch. Existing guard not weakened.

## Exact archived patch recovery commands (planned, not executed)

Use authorized hosted isolated checkout, no local PC build. Extract archive into safe temporary directory after verifying archive digest and rejecting unexpected paths; verify ALL.SHA256 and archive identity/index as recorded; actual artifact filenames and patch path must be read from archive before command. Example commands from exact patch base, with archive path supplied by verified recovery, not branch HEAD:

```sh
git checkout --detach 1d0cbd5be5b8afc99b5f099b9ffdc3e6cf7af125
test "$(git rev-parse HEAD^{tree})" = "eda45c4db7cdaf0d4cf2e0bc6bb4faa773f47f36"
# PATCH_FILE is the verified absolute path to archived patch.diff.
git apply --check --index "$PATCH_FILE"
git apply --index "$PATCH_FILE"
test "$(git write-tree)" = "f8ebead39626dcab577b7447ce7eca22e9f31090"
git diff --cached --name-status
# Compare every changed path, mode and old/new blob to verified archive index.
```

These commands are planned only, subject to archive format preflight; never run on existing QA checkout or main. No executable delta for unresolved R01/security/upgrade beyond proven anchors is fabricated. Postimages/diffs require controlled reproduction and fresh scope validation before implementation.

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

# Latest authoritative checkpoint — single final causal patch

**NO-GO / PRELIMINARY ONLY.** Existing GITRA-FINAL-PRODUCTION-01 OPEN. This section supersedes older status; no new phase/branch/PR. Owner-approved starting branch fa8c2c97e575b9697351f5a81455e30e3375bc54 / a1da5f8caa3156ec48c71825aab82654ea0e53db; isolated 9e7c1c9bda161b39c30afef2698f780a6af28d4d / artifact 15804400958. Scope lock 904b1572cc5953d4b2eb1e71c8e524289ddd3a30 / 1667519d08621004f8b9d190acbc027ad436795e; exact 15 remaining paths, historical named union 80 unchanged, not blanket authorization. Workflow-only trigger 1ea2a264dbf2fc399d25e35dcb47ad1469eb8dd0 / 8117bc2336ed9b8632352f3e47eaaeeed5c235c2. Main a14fa71f3b9a603a4e79fd76b08d666ecbebf114 unchanged; PR #1 open/draft/unmerged. No unqualified candidate publication.

## Exact isolated candidate and current run

[Hosted run 47484340644](https://github.com/vibtoolshq/Gitra/actions/runs/47484340644) terminal FAILURE, 11/14 jobs PASS. API records 2026-12-05T05:32:21Z through 2026-12-05T05:34:48Z. One authorized consolidated cycle used; no extra run permitted. Prepare PASS. Latest candidate tree f8ebead39626dcab577b7447ce7eca22e9f31090; artifact 15917941106; ZIP SHA256 fb527e17df8a87fb4bdc1a991b11af9bd3c5ed51f19376ba2a5d07e3c1d1e641; index SHA256 5e7496ee391423dab585e253efddd749326106bfa6e4e5261d3d523606c3d197. Patch base 1d0cbd5be5b8afc99b5f099b9ffdc3e6cf7af125 / eda45c4db7cdaf0d4cf2e0bc6bb4faa773f47f36; trigger separate as above. Independently reconstructed 606-entry tree, 6/6 manifest, 42/42 Git blob IDs, 77/77 archive checksum entries. Only .github/workflows/baseline-qa-01.yml and test/scripts/final-production-acceptance.mjs changed relative to approved isolated tree; 604/606 entries identical including modes. No production source, dependency, pack, fixture, UI/schema changes. Backup device used only to retrieve exact archive and static preflight (20 shell blocks, 10 inline JS blocks, 18 anchors, outer and generated wrapper syntax); no build/install/application test on PC or RDP.

Fresh same-tree full regression 520/520 (99 unit +44 Node +3 auth +153/97/124 Worker); task-controls 10/10 overlapping; full formatting, typecheck, Free/Paid build, 4 dry-runs PASS. Real fixture 5/5 and separately selected confinement 1/1 PASS; 67160 objects, 1881552-byte native index exact, both modes 2630 subrequests/5000 budget, zero delta replays, post-health and idle transport PASS. Fixture artifact 15917154850; original immutable fixture 15788045221 SHA256 2fce71e883874f57fba439611a83c2b44b418d1f07f69ae309ae91f303b1afdc. All four normal production-built runtime suites 113/113 (452/452 total). Both actual queue fault suites 30/30 each with seeded KV, broker retry/recovery/replay and all held lease v0/v2/v1 checks. Free Inline and Paid Inline each 16/18 recorded fault records, lease-fault-ref-unchanged false due native v0 timeout; recovery not reached, cleanup passed. All four actual HTTP 503/Retry-After=10 and correlated source plus rendered receipts PASS. Fresh audit 8 high/4 moderate full findings, runtime zero, strict peers exit 0; security lane FAIL. Independent reviews zero. No external staging performed.

## R01 exact causal boundary

Free Inline artifact 15917856527: failed diagnostic ID bb3f7ce9b127794446144056. Native Git connected and sent GET; no captured HTTP status/content-length or packet, timeout 60046ms, SIGTERM. Correlated Worker request-start, D1 route hit, DO getHeadAndRefs start/end (3ms, ok), legacy advertisement emitted, response-ready 200 in 19ms, wrapper response-return 200 in 20ms with Connection: close header. Independent read c045ddac5eeb7303a473a64b 200, 248 bytes, complete packet framing + flush + correct OID, 45ms. Paid Inline artifact 15917896500: failed diagnostic ID 2b3d94630fdc8bc38e36e107. Same native trace pattern, timeout 60061ms, DO RPC 2ms ok, response ready/return 200 in 17ms. Independent read 34fee7b6eefce40a619084c8 200, 248 bytes, complete valid pkt framing/flush and expected OID, 25ms. Both inline v1/v2 and direct DO ref equal expected while lease receiving. Both queue v0 success 21/34ms; same 248-byte length and flush. Rejected push trace incomplete flag is also present in successful queue variants, so not causal discrimination. Wrapper sets Connection: close; parsed client Connection-close flag false even on successful reads; do not infer exact socket mechanism. Failure boundary after application response-return and before native client receives recorded response headers; exact socket/client/proxy mechanism not established. Do not claim source-level root cause, production data loss or lease defect. No speculative production source correction, timeout increase, mutation retry, or weakened assertion. R02 numeric/boolean parser and exact repository correlation corrected, actual rendered receipts 4/4; R03 native traces and R04 sanitized request/DO timeline implemented and verified (85 stages each queue, 68 each inline). Original self-controls and receipt/trace positive and negative checks PASS. Both inline failure records remain genuine failures. No raw credential export.

## Security and acceptance

Lock SHA256 730ad644c064d4f0cf7a6e02d68da1906ea9346a58a625a113e0654e7ea1c805, fresh audit SHA256 e46ba650ab1bfac49eed05b1d30acc4240f6b0b39c78d9ab4ecc3bac3bc3b05f. No dependency graph change or rejected migration repetition. Independent disposition request [comment 7432753018](https://github.com/vibtoolshq/Gitra/pull/1#issuecomment-7432753018) not approval. Genuine reviewer must assess build/dev/CI reachability and exact candidate, lock, audit, controls, risk owner, expiry and trigger. Owner must separately authorize account/tier/budget, disposable Worker/D1/KV/R2/queues identities, staging URL, secret store, backup destination/retention and migration/rollback/cleanup permissions. No resource accessed/mutated. Final full acceptance/publication/freeze pending. One hosted run consumed; no repeat without materially new causal correction and explicit authorization. Preserve all prior successful evidence at original identity. Candidate remains isolated. No main merge/release/deploy.

Archive identities above control recovery. Retained red-green ref-loader evidence is historical, but full regression freshly verifies corrected code. Current fixture lane fresh 15917154850; preparation carries prior fixture evidence with its original b001 tree identity only. Patch base is never trigger.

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

Immutable identities and scope in section above. Current artifact includes full binary patch, index, blob manifests, lock audit and carried fixture evidence with original source identity; 41 cumulative patch paths versus original patch base, not 41 new edits. Latest run changed exactly workflow + runtime harness. No app publish.

---

# Gitra — exact patch references and code proof

> Planning and evidence only. This is the existing GITRA-FINAL-PRODUCTION-01, reorganized into exactly two final steps. No executable change, CI execution, release, external resource authorization, or production acceptance is conveyed by this document.

## 1. Reproducible exact prior patch

[CI 47207638631 / reviewed candidate artifact 15776116438](https://github.com/vibtoolshq/Gitra/actions/runs/47207638631/artifacts/15776116438). Use the durable [Drive evidence archive](https://drive.google.com/file/d/1_0Td-2hhab_83eN6sI1OQZ1IBI5NwR8V/view) if Actions artifact expires. Exact patch SHA-256 and candidate index in note 19. The following snippets are from the recorded candidate postimages, not edits to the branch. Full binary diff and exact old/new Git blob IDs are in `patch.diff`; candidate index includes all 599 entries. Two hidden workflow postimages omitted by uploader remain reconstructible from full patch; verify in runner.

### Actual 26-path patch index

- `.github/workflows/baseline-qa-01.yml`
- `.github/workflows/deploy-cloudflare.yml`
- `README.md`
- `docs/CLOUDFLARE_DEPLOY.md`
- `notes/18-FINAL-PRODUCTION-01.md`
- `package.json`
- `scripts/cf-auto-deploy-lib.mjs`
- `scripts/cf-auto-deploy.mjs`
- `src/client/server/error.ts`
- `src/shared/storage/accounts.ts`
- `src/worker/auth/origin.ts`
- `src/worker/common/logger.ts`
- `src/worker/routes/adminStorage.ts`
- `src/worker/storage/client.ts`
- `test/admin-auth.test.ts`
- `test/admin-storage.worker.test.ts`
- `test/cf-auto-deploy.node-test.ts`
- `test/error-boundary.worker.test.ts`
- `test/error-handling.test.ts`
- `test/logger.test.ts`
- `test/pack-indexer-fixture.worker.test.ts`
- `test/scripts/final-production-acceptance.mjs`
- `test/scripts/validate-fixture-indexer.ts`
- `test/storage-accounts.test.ts`
- `vite.config.ts`
- `vitest.config.ts`

All are exact existing allowlist paths; `test/logger.test.ts` and `test/scripts/final-production-acceptance.mjs` new in candidate only. Other 12 existing allowlist paths unchanged. Do not replace these patches with new approximate code.

## 2. FINAL-R02 — actual failure proof and next patch target

Candidate `test/scripts/final-production-acceptance.mjs:57–64`, blob `6f555237921924ed31365a5fbf4ea81b1b84ec04` (not in current branch).

```text
function git(name, args, token = pat, expected = true) {
  const p = spawnSync("git", args, { env: gitEnv(token), encoding: "utf8", timeout: 60000 });
  record(name, expected ? p.status === 0 : p.status !== null && p.status !== 0, {
    exit: p.status,
    signal: p.signal ?? null,
  });
  return p.stdout.trim();
}
```

Candidate sequence lines 342–361: v2-configured push, then clone with v0, commit, then second push. Actual exact failing command:

```text
  git("v0-push", [
    "-C",
    second,
    "-c",
    "protocol.version=0",
    "push",
    "origin",
    "HEAD:refs/heads/main",
  ]);
```

Actual runtime.json record from all four runtime artifacts:

```json
{
  "name": "v0-push",
  "ok": false,
  "detail": {
    "exit": 1,
    "signal": null
  }
}
```

The helper discards stderr and assumes any nonzero is sufficient for negative tests. Required future patch contract: capture bounded safe normalized failure category; avoid raw stderr/credentials; check spawn error/timeout, actual HTTP or receive result category if available, pre/post refs and local parent. Use per-case expected category, not merely arbitrary nonzero. Separate Git, browser and actual queue outcomes. Do not fabricate a completed diff against engine code before RCA. Conditional paths and approval in note 21.

Read-only source evidence `src/worker/git/receive/streamReceivePack.ts:264–268` includes beginReceive and busy 503; `src/worker/do/repo/catalog/receive.ts:69–80` transactional finalize lease validation; `src/worker/routes/git.ts:221–281` callback touches D1 and purges refs/cache after changed state. These are causal investigation boundaries, not demonstrated defects. Existing `test/streaming-receive.worker.test.ts` regression controls at lines 145, 370, 412, 567, 630, 656. Verify exact ref freshness, lease release and report-status before modifying them.

## 3. Retained verified code proofs

F01: candidate `test/pack-indexer-fixture.worker.test.ts:118–126` (blob `6231d25b5f831395d03943ef9208453031da778d`):

```text
  it.skipIf(fixtureEnv.PACK_INDEXER_FIXTURE !== "1")(
    "generates idx matching fixture byte-for-byte",
    { timeout: 120_000 },
    async () => {
      // Read fixture files via the FIXTURE_READER service binding.
      const fixturePack = await readFixtureFile(`uncommitted-fixture/${FIXTURE_PACK_NAME}.pack`);
      const fixtureIdx = await readFixtureFile(`uncommitted-fixture/${FIXTURE_PACK_NAME}.idx`);
      if (!fixturePack || !fixtureIdx) {
        throw new Error("FINAL_REQUIRED_FIXTURE_MISSING_OR_UNVERIFIED");
      }
```

F02: candidate `vite.config.ts:19–24` loopback default and exact hosts, dev script binding removed; host artifact records 200/403.

F03: candidate `scripts/cf-auto-deploy.mjs:411–432,504+` preflight/real build before migration; `runBuildBeforeMigration({build, migrate})` calls build then migrate in lib. Preserve mock ordering and deployment runbook; actual recovery remains mandatory.

F04: `vitest.config.ts:46–78` confined exact paths and SHA-256; `test/scripts/validate-fixture-indexer.ts` same provenance gate. Required pair named `uncommitted-fixture/pack-395a180893e59dad8ef9d7fa135ecd8b1b399bb1.pack` and same stem .idx. Supply approved `PACK_INDEXER_PACK_SHA256` and `PACK_INDEXER_IDX_SHA256` through safe CI input; no binary committed.

F05: candidate `src/worker/storage/client.ts:249`:

```text
    allowHttp: !target.credentials || !isProductionRuntime(ctx.env),
```

F06: candidate `src/worker/common/logger.ts:31–115` reserved fields/redactText/safeDiagnostic/emit; two `test/logger.test.ts` focused red/green. Do not weaken central logger for CLI capture.

F07: candidate `src/shared/storage/accounts.ts:108–118` (blob `7afb4df089437b416614be7b1fc39288dd2e4578`):

```text
  if (lower.startsWith("::ffff:")) {
    const mapped = lower.slice("::ffff:".length);
    const octets = parseIpv4Octets(mapped);
    if (octets) return isDisallowedIpv4(octets);
    // WHATWG URL serializes mapped IPv4 addresses as two hexadecimal words.
    const match = /^([0-9a-f]{1,4}):([0-9a-f]{1,4})$/.exec(mapped);
    if (match) {
      const high = Number.parseInt(match[1]!, 16);
      const low = Number.parseInt(match[2]!, 16);
      return isDisallowedIpv4([high >>> 8, high & 255, low >>> 8, low & 255]);
    }
  }
```

F08: candidate `src/client/server/error.ts:57` (blob `4276348c4ec00c9c0ba4f31f72c70fbe3e3a90cf`):

```diff
-  return /not found/i.test(getErrorMessage(error)) ? 404 : 500;
+  // Only canonical expected misses qualify; arbitrary infrastructure text is not a public 404.
+  return /^(ref|object|path) not found$/i.test(getErrorMessage(error)) ? 404 : 500;
```

F09: candidate `src/worker/storage/client.ts:188–216` (blob `9b28bd3c5721d98923dee4993b4f7a818b651c61`), excerpt:

```text
const MAX_LIST_XML_BYTES = 8 * 1024 * 1024;
const MAX_ERROR_XML_BYTES = 64 * 1024;
```

```text
      total += value.byteLength;
      if (total > maxBytes) {
        await reader.cancel().catch(() => undefined);
        return "";
      }
```

F10: candidate `src/worker/auth/origin.ts:54–58,138`:

```text
  if (originUrl.origin === parsedRequestUrl.origin) {
    return true;
  }
  // Production Worker requests carry their public URL; do not trust client-supplied proxy headers.
  if (headers?.trustProxy === false) return false;
```

Current branch `src/worker/auth/rateLimit.ts:227–233` (blob `934c8e58ab437d023c9afb6d3d4df5afa535efd7`) shows existing non-atomic KV path:

```text
    const kvCurrent = parseState(await kv.get(key));
    const kvNext = kvCurrent ? recordAuthRateLimitFailure(kvCurrent, nowMs) : null;
    const latestLocal = readLocalRateLimitState(key, nowMs);
    const mergedNext = mergeRateLimitStates(latestLocal, kvNext, nowMs) ?? localNext;
    writeLocalRateLimitState(key, mergedNext, nowMs);
    const expirationTtl = Math.max(MIN_KV_TTL_SECONDS, AUTH_RATE_LIMIT_WINDOW_SECONDS);
    await kv.put(key, JSON.stringify(mergedNext), { expirationTtl });
```

This is source evidence of the architecture boundary, not proof of live bypass. No invented atomic KV fix.

## 4. Exact evidence anchors and next checks

- Patch 15776116438: patch.diff, candidate-index.txt, tree.txt, SHA256SUMS, BLOBS.SHA256, scope.json, red.json/log and payload.
- Dependency 15776121358: audit-full/runtime, exact-candidates, investigated lock/manifest and audit/ls, resolver output; full exit 1, runtime 0, npm ls 0; alternate resolver 0, alternate full audit 1, alternate ls 0.
- Runtime artifacts 15775651869, 15774697246, 15774642287, 15776535942: built config path `dist/final_local/wrangler.json`, runtime.json; four failures at same second push. No raw diagnostic in archive.
- Unit/Node 15774963893, auth 15775801736, Worker A 15775238709, B 15775841775, C 15776456212, host 15776935869. JSON counts independently re-read: 99, 3, 153, 92, 124, 2 fixture optional (1 skipped), required fixture 0 passed / 1 failed / 2 filtered. Node TAP 44 per qualified job and note 18. No claim of fresh test in this documentation pass.
- Expected Step 01 validation uses focused tests only plus format/typecheck, syntax and actual bounded runtime controls; exact candidate revision exported. Step 02 requalifies immutable final candidate and external gates.

Do not assume a final code patch for an unresolved root cause. Any proposed new algorithm must be tied to reproducible red control, exact owning file, minimal diff and green postcondition, inside note 21 scope. No speculative version or architecture change.

## Step 01 terminal update — 2026-12-03

STEP 01 PARTIAL / BLOCKED — 2026-12-03 UTC. No application candidate published; STEP 02 NOT STARTED; production NO-GO. This is a continuation of the existing approved two-step sequence, not another phase.

CI 47213461834 and 47214295009 terminal FAILURE. Exact candidate aa1fb16b5a72a3448cbf729e8e8f1f314f28a5ea exported, 606 tracked blobs, 24 changed paths vs trigger, 582 protected records verified. 132 focused tests PASS (38 unit, 83 Worker, 11 Node); historical 517 tests preserved, not rerun in this step. Actual Free queue/inline repo deletion and v2 follow-on Git/PAT/web commit controls observed; desktop/mobile login/layout and zero uncaught exceptions observed but browser wrapper failure remains. Legacy discovery missing refs creates parentless clone; ref-conflict is expected second-push rejection. Exact fix requires protected shared upload-stream handler and F-17 test (plus shared ACK helper if necessary), not a speculative receive lease edit. Full audit 12 / runtime 0, original fixture fail closed, external staging and global auth/storage/recovery open. See note 22 terminal detail, note 20 RCA, note 21 exact conditional scope amendment, note 25 artifact/source proof. No new phase.

### Actual latest artifact and exact code proof

Latest artifact [15779667068](https://github.com/vibtoolshq/Gitra/actions/runs/47214295009/artifacts/15779667068), tree aa1fb16b5a72a3448cbf729e8e8f1f314f28a5ea, SHA256 269e64cf143343a35f8cbbd194f5182b130eb0ca87506c8b471e8ddf0e7d341f, patch SHA256 6dcb710706771d4d33d60dde3b5100021f5177ed4c0564e5451a3dec7518b083. First diagnostic artifact [15778731314](https://github.com/vibtoolshq/Gitra/actions/runs/47213461834/artifacts/15778731314), tree a1a984115be19584fb03bbcc23d35ad73cfec806, SHA256 5d1b1466c72dbdef4e21eea71d8680cbde249eb118a15d7a2294cbb4a44b1b8d.

Actual source in src/worker/git/core/protocol.ts:

```typescript
if (service === "git-upload-pack") {
  const chunks: Uint8Array[] = [];
  chunks.push(pktLine("version 2\n"));
```

Actual source in src/worker/git/operations/uploadStream/index.ts:106:

```typescript
controller.enqueue(pktLine("packfile\n"));
```

Protected F-17 at test/fetch-streaming.worker.test.ts:1204:

```typescript
expect(new TextDecoder().decode(bytes.subarray(4, 13))).toBe("packfile\n");
```

Actual first run diagnostic remote main v2 93951a9b307fb1a0571565fe9ad226a3041bd80b, v0 null; legacy clone HEAD/parent/origin null; parentless local commit c97d86dede30bf8d192a1f1335dbd3d6ddee2bfa; v0-push exit 1 category ref-conflict. No raw stderr credential exposure. Actual next code diff requires explicit scope amendment; not yet written or qualified. Latest artifact contains all 24 changed postimages and original focused reports; see note 22.

## STEP 01 consolidated continuation — 2026-12-03 UTC

**Feasible implementation and selected local runtime controls PASS; mandatory STEP 01 gate remains BLOCKED on QA-F03 and original fixture. STEP 02 NOT STARTED. Production NO-GO.**

User authorized the recorded 61 paths plus three conditional paths (maximum 64). Approved anchor db56ee1b35f04adb53b64ce2b224a77bda96372f / bc30d3744d2ba5c6ee3e20fa76a817c2493134ae, 604 blobs; prior candidate aa1fb16b5a72a3448cbf729e8e8f1f314f28a5ea recovered and verified. No new phase/branch/PR. Main remains a14fa71f3b9a603a4e79fd76b08d666ecbebf114; no unqualified application publication, merge, release, remote staging or personal PC/RDP build.

FINAL-R02 causal protocol fix implemented in isolated candidate and actual local Free queue/inline controls pass. CI [47218403893](https://github.com/vibtoolshq/Gitra/actions/runs/47218403893): typecheck PASS, 155 focused PASS (38 unit, 106 Worker, 11 Node; zero failed/skipped in those suites), browser form/login/layout at 1440x900 and 390x844, zero uncaught runtime exceptions and browser profile/process cleanup PASS, legacy v0/v1 discovery/clone/push, v0 fetch and correct ancestry and v2 preservation PASS. Overall FAILURE due to overly narrow race classifier and full audit/fixture gates. CI [47219215500](https://github.com/vibtoolshq/Gitra/actions/runs/47219215500) terminal SUCCESS on harness-only delta: two actual production-built Free queue/inline lanes, 80/80 recorded controls each, no failed rows; losing ref-conflict, exact winner ref, fsck --strict, recovery push, v1 fetch advancement, branch/tag operations, web commit exact content, PAT revocation/denial, real queue/inline repository deletion all observed. Source and counted test blobs match previous 155-PASS candidate exactly. Browser intentionally not rerun in final runtime-only job; earlier successful browser bytes preserved. Historical 517 regression assertions preserved (F-17 corrected to actual wire semantics, added one discovery test; no full fresh regression count asserted).

Latest immutable candidate 17caa96e44eeae81589a74328edfa295c6b40ab9, 606 tracked blobs, artifact [15780500992](https://github.com/vibtoolshq/Gitra/actions/runs/47219215500/artifacts/15780500992), ZIP SHA256 dc227a747d62ca297ce84bd950ebb94aae32713bcb531140e4e74426e97cf132, 187337 bytes. Latest candidate base trigger cb8664242c902f9fdc8690191e9bb6f008ff7187 / 7d83390012a3272658c974b510c1b5ac6c330009. 29 paths changed vs trigger (27 M, 2 A); 577/577 protected mode/blob/path records independently verified; no out-of-scope changes. Full audit remains 12 (8 high/4 moderate), runtime-only 0, npm ls PASS. Original required fixture missing/unverified, gate FAIL closed; exact Drive filename filter returned zero files. No safe new dependency graph or explicit independent risk acceptance. Step 02 remains unauthorized; no extra phase or repeated approval for in-scope code.

### Exact final patch evidence

Candidate source blobs:
- src/worker/git/core/protocol.ts e7af6d517f293e56125151fe896d0ea4f250b746
- src/worker/routes/git.ts fe4078b5d47523e47a37c92342788fbc2ea8f5c7
- src/worker/git/operations/uploadStream/index.ts 25711d67c502d346b82f5b02ff99b18da888bd89
- test/fetch-streaming.worker.test.ts 7f2a22cd6be914eb6a2cc8f8da0584d25d3c6c4c
- test/info-refs.worker.test.ts 7f435e1275511d85df30fc2dfb5b67499557d95f
- test/scripts/final-production-acceptance.mjs 39bd872c8ecf74869a4bf2144d61d3f7a55aeba3

Artifact 15780500992 includes binary full-index diff, candidate-index, exact postimages and manifests. Artifact 15781790308 includes actual focused JSON, Node TAP, typecheck and browser evidence, full/runtime audits and registry metadata. See note 22 for independent hashes and test disposition. Candidate's current executable source is not published on the branch.

## STEP 01 remaining mandatory gates — 2026-12-03 UTC

**QA-F03 OPEN; CF-02 BLOCKED; STEP 01 not accepted; STEP 02 not started; production NO-GO.**

New upstream-supported dependency investigation, not a retry of the old graph: Cloudflare officially renamed @cloudflare/vitest-pool-workers to @cloudflare/vitest-plugin on 2026-08-19. See https://developers.cloudflare.com/changelog/post/2026-08-19-vitest-plugin/ and https://developers.cloudflare.com/workers/testing/vitest-integration/migration-guides/migrate-to-vitest-plugin/ (updated 2026-11-18). Exact stable successor 1.10.3 supports Vitest ^4.1.0 || ^5.0.0 and uses zod 4.6.6, esbuild 0.28.2 and miniflare 5.20261201.0-beta. One scratch-only hosted lock resolution with exact @cloudflare/vitest-plugin 1.10.3, @cloudflare/vite-plugin 1.72.0, wrangler 4.171.0 and drizzle-kit 0.31.11 completed strict peer resolution exit 0, npm ls --package-lock-only exit 0, full audit exit 1 (8 findings: 4 high, 4 moderate), runtime audit exit 0 (0 findings). Previous exact candidate remains 12 findings (8 high, 4 moderate) as measured by CI 47218403893; the improvement belongs to the rejected scratch graph only. No installed-tool compatibility, build or test claim for the new graph. No promotion, override, downgrade, security waiver, or dependency/source change.

CI [47224665302](https://github.com/vibtoolshq/Gitra/actions/runs/47224665302), job 144675694795, terminal FAILURE at mandatory full audit, recovery, candidate parity and export PASS. Trigger 5d758cad44d2a78fcd5d8595541509244299e36b / f3c8adca2c2bf05c2177cdee1d49000353cb462d. Artifact [15784100465](https://github.com/vibtoolshq/Gitra/actions/runs/47224665302/artifacts/15784100465), 89166 bytes, ZIP SHA256 fddbbf1f4622035df8143639588c3276b573082c9ad524366994bf4424f215f0, independent CRC and 17/17 SHA256 manifest PASS. Exact previous candidate 17caa96e44eeae81589a74328edfa295c6b40ab9 recovered from 15780500992; independently reconstructed tree and 35/35 checksums matched. All 606/606 index entries byte-identical before and after probe, original application artifact unchanged. Historical 155 focused PASS / 160 runtime records preserved; no new application builds, runtime tests or fixture invocation.

CF-02: read-only check of all 27 canonical Actions artifact metadata rows (at inspection time) and source JILLU-Games/Gitra (zero Actions artifacts), no fixture/pack/backup-named or >30 MB artifact found. Original source main recursive tree has fixture test/script but no .pack/.idx. Previous Drive exact-name and backup checks remain negative; no newly recovered original pair, independent hashes or provenance. No synthetic substitution. Source GitHub repository unchanged. Artifact metadata screening does not establish absence in every historical external backup. No blind mandatory fixture test rerun with known missing input.

Existing 64-path approval preserved. No new branch/PR/main merge/release/deploy. No independent security risk disposition supplied (PR review list empty). Next continuation only for genuinely new secure graph evidence or separately authorized independent risk disposition and actual original fixture pair. Preserve exact candidate and do not repeat successful application qualification.

### Exact scratch graph blockers

472 lock packages including root. The eight npm audit package rows are:
- HIGH @cloudflare/vite-plugin@1.72.0 -> direct ws@8.22.0, nested wrangler@4.170.0 and miniflare@5.20261129.0-beta -> ws@8.21.0. ws advisory GHSA-37g9-w4hg-h9qr requires >=8.23.0. Four high package rows (vite-plugin, nested wrangler, nested miniflare, ws), not four distinct CVEs. New successor and root wrangler use miniflare 5.20261201.0-beta with ws 8.23.1; the older nested pins persist through Vite plugin.
- MODERATE drizzle-kit@0.31.11 -> @esbuild-kit/esm-loader@2.6.5 -> @esbuild-kit/core-utils@3.3.2 -> esbuild@0.18.20 (GHSA-67mh-4wv8-2f99); tsx@4.21.0 also constrains root esbuild to ~0.27.0, resolved 0.27.3 (GHSA-g7r4-m6w7-qqqr; fixed >=0.28.1). Four moderate rows (drizzle-kit, esm-loader, core-utils, esbuild). No forced override, no prerelease migration.
- Exact successor migration reference inventory: AGENTS.md, package.json, test/tsconfig.json, vitest.config.ts (notes/docs/lock excluded). test/tsconfig.json currently types @cloudflare/vitest-pool-workers/types, so a future official rename requires a one-path conditional scope amendment (65 max) if secure graph proven. AGENTS.md historical reference remains protected; evaluate documentation compatibility separately. Do not amend now just for rejected graph. Current 64 max remains unchanged.
- New graph should be qualified only when stable Vite plugin nested ws pins are fixed, drizzle-kit legacy loader removed and tsx's esbuild range supports patched version (or proven compatible supported alternative). Exact manifest/lock only then, followed by affected-subsystem hosted test/typecheck/build gates. No claim that these changes alone guarantee zero audit findings.

Evidence SHA256: probe-package.json 0778abd3a21b30ccc99f3c6b4aac8c117e1d89f2193fde9fb6c5d10e3fa39f00; probe-package-lock.json 39013d638480b5c1cfe5f6e6ebdc0f5ebb3b418c3222f275d3b34b80ef8e2aa8; probe-full.json 5904d4352b01fa95c430a150ecccd7917fb1461fa71a46ebb46c500965038bbc; probe-runtime.json 1de027bac62dc26c83ef84f3dd24b33c6dc0ad9e8449587ade9ec76ee1dcd8ba; candidate-index.txt bff35dc4885c6dfe1c2218e8081414167ee97e0f53eba1de77f45bdbd22582e8. Registry metadata integrity values, strict peer graph, audit JSON and manifest in artifact. Original application candidate ZIP dc227a747d62ca297ce84bd950ebb94aae32713bcb531140e4e74426e97cf132.

CF-02 exact prerequisite: original pack-395a180893e59dad8ef9d7fa135ecd8b1b399bb1.pack and .idx with owner-confirmed source and independently supplied SHA256 values. Deliver privately to isolated CI with explicit access, not committed binary. Required PACK_INDEXER_FIXTURE=1 invocation must produce real fixture:loaded/stats, byte-for-byte equality and subrequests <5000. No claim of new fixture evidence.

## Owner-approved execution-management correction — 2026-12-03

The owner explicitly authorized the permanent consolidated-delivery and anti-loop rules in AGENTS.md and the existing STEP 01 final mandatory gate continuation. The previous 64-path implementation scope is preserved; test/tsconfig.json is now conditionally authorized only for a demonstrably secure compatible official Vitest successor migration (65 implementation paths maximum). AGENTS.md is separately and explicitly authorized for this policy-only edit; this is not a blanket 66-path application scope. All other protected paths remain protected.

Verified pre-edit anchor c10ae6b841fd534697f732e3d6aa2fb625eb83fc / 9e1cb8958349951588f63e7b6ffa82c4301fdadc, 604 tracked blobs, main a14fa71f3b9a603a4e79fd76b08d666ecbebf114 and existing draft PR #1. Immutable candidate 17caa96e44eeae81589a74328edfa295c6b40ab9, artifact 15780500992 (not expired at inspection), 187337 bytes, SHA256 dc227a747d62ca297ce84bd950ebb94aae32713bcb531140e4e74426e97cf132. Independently rechecked the archived ZIP CRC and 35/35 manifest entries; reconstructed exact tree from all 606 index entries. Candidate bytes unchanged. No source/dependency/test or workflow modification and no new build/runtime/fixture invocation. Prior 155 focused PASS / 160 successful runtime records preserved as historical evidence. This policy/evidence-only descendant is not a new application candidate; when resuming, recover exact candidate at original trigger cb8664242c902f9fdc8690191e9bb6f008ff7187, then separately layer approved newer policy/notes.

QA-F03 remains OPEN: prior actual full audit 12 (8 high/4 moderate), runtime 0; rejected scratch graph 8 (4 high/4 moderate) in CI 47224665302. New read-only lead: tsx 4.23.15 is published (https://www.npmjs.com/package/tsx?activeTab=versions); upstream issue https://github.com/privatenumber/tsx/issues/808 documents patched esbuild 0.28.1 resolution on 4.23.9 and ~0.28.0 range. This is a supported candidate lead, not installed or qualified in Gitra. Public npm registry latest endpoint reads unavailable via web; direct current registry integrity not verified in this turn. Drizzle Kit stable 0.31.11 still has legacy loader according to https://www.npmjs.com/package/drizzle-kit?activeTab=versions and upstream https://github.com/drizzle-team/drizzle-orm/issues/5481. No new evidence of a complete stable safe Cloudflare Vite plugin + Drizzle Kit graph. Do not rerun the prior rejected graph merely to prove the same blockers; no speculative override or prerelease. No independent risk disposition: existing PR review list empty at inspection.

CF-02 remains BLOCKED: current exact-name Drive check returned zero matching original files, previous GitHub/source/backup search evidence retained. No new original provenance or SHA256. No repeated missing-fixture invocation.

STEP 01 mandatory gate BLOCKED; STEP 02 NOT STARTED; production NO-GO. No new phase or approval loop. Only resume affected gate when its material prerequisite changes.

## STEP 01 alternative-resolution assessment and STEP 02 readiness plan — 2026-12-03

Owner requested all blockers fixed, STEP 01 closed and STEP 02 implementation plan, not authorization to bypass an existing mandatory acceptance contract. STEP 01 remains BLOCKED on QA-F03 and CF-02; STEP 02 plan prepared only, NOT STARTED. Main/PR unchanged. Pre-edit anchor 743c54973edfaaa3bcfa90cf46d71116d6bd4b13 / c5dd81e1bd1be660be965c5b654183b5cbb8bb28. Candidate 17caa96e44eeae81589a74328edfa295c6b40ab9 remains isolated; local archive 15780500992 CRC, ZIP SHA256 dc227a747d62ca297ce84bd950ebb94aae32713bcb531140e4e74426e97cf132 and 6 manifest + 29 blob SHA256 checks verified. Rejected graph artifact 15784100465 CRC and 17 manifest entries verified, SHA256 fddbbf1f4622035df8143639588c3276b573082c9ad524366994bf4424f215f0. No new executable changes, no CI, no security-risk acceptance, no replacement fixture generated. Preserve historical 155 focused PASS and 160 runtime observations. Prior full 517 PASS applies to earlier candidate; fresh full count remains Step 02.

New read-only recovery evidence: authorized Vibtools-Project-backup device WIN-IK7N6SD2UBU, C:/Users/Administrator/Desktop/project/Gitra; exact filename-stem search including hidden files completed 0 matches, project root has no uncommitted-fixture directory, .git/objects/pack contains only pack-b787258c16f46eab86344ffa62c2b88d22d4edaf pack/idx/rev. Project parent listing shows Gitra, no second Gitra backup name. No PC build, file write or remote mutation. No original pair/provenance located. This is not exhaustive of all owner or original author backups. Prior Drive/source/artifact searches retained.

QA-F03 alternatives: candidate manifest actually invokes drizzle-kit generate for both D1 and repository DO SQLite; removing it would delete a documented generation capability, not a harmless unused dependency removal. Candidate vite.config.ts uses Cloudflare plugin with SSR/client entries, manifests and Free/Paid Wrangler configuration; deployment consumes generated dist/client and Worker build output. Official Wrangler custom-build route exists (https://developers.cloudflare.com/workers/local-development/wrangler-vs-vite/) but removing the plugin would require a separately reviewed build/asset/deploy integration change and fresh qualification, not a simple patch. Stable drizzle-kit 0.31.11 upstream manifest still declares deprecated esm-loader (https://github.com/drizzle-team/drizzle-orm/blob/main/drizzle-kit/package.json; https://github.com/drizzle-team/drizzle-orm/issues/5481); 1.x prerelease is not approved. New stable tsx 4.23.15 is a supported lead, not a complete secure graph. Rejected scratch audit contains 3 direct advisory IDs: GHSA-37g9-w4hg-h9qr (ws <8.23.0), GHSA-67mh-4wv8-2f99 (esbuild <=0.24.2), GHSA-g7r4-m6w7-qqqr (esbuild >=0.27.3 <0.28.1). Eight audit package rows, not eight distinct vulnerabilities. Do not treat these as the entire currently retained 12-row graph's advisory list. The current retained lock has additional undici, sharp, nested zod and older ws findings. Neither upstream report nor dev-only status proves non-reachability. No evidence of a fully safe stable graph. Do not remove generation/build functionality, force an override, install an unapproved prerelease, or repeat the prior failed graph. An independent reviewer may assess exact residual risk only when owner explicitly permits that route; cannot self-approve.

CF-02 concrete alternate proposal (NOT AUTHORIZED): signed public git/git v2.52.0 annotated tag 8273149fa7c8cbc30474b3d0028b62e2a474e152, peeled commit 9a2fb147f2c61d0cab52c883e7e26f5b7948e3ed, tree 94f1ac8de654644ceff7b83c48619d420e6d37b6 verified through public GitHub API, tag verification true. Use real immutable upstream commit history rather than synthetic objects. Must explicitly amend original-only contract before use; cannot claim it recovers the original pack. No generated fixture yet or measured size/object/delta/depth. Hosted generation from pinned source, deterministic object selection/range, pinned Git binary/config, non-thin pack and independently generated reference idx via native Git; require actual 42–64 MiB pack, <=16 MiB idx, representative real delta coverage and independently verified checksums, git verify-pack, Worker and standalone byte equality, subrequests <5000, confinement negatives, no Git binary commit. Verify fixture shape before accepting; if unable to achieve coverage/budget, fail closed. Preserve original-required mode and record separate alternate provenance and acceptance. Existing exact fixture paths only: vitest.config.ts, test/pack-indexer-fixture.worker.test.ts, test/scripts/validate-fixture-indexer.ts, .github/workflows/baseline-qa-01.yml and authorized notes. No acceptance weakening or substitution without explicit owner amendment.

Next one consolidated decision: owner supplies original fixture or explicitly approves above separate real-corpus acceptance contract; owner chooses secure graph remediation (only when supported evidence exists) or expressly permits independently reviewed candidate-specific risk disposition. No automatic waiver. One bounded execution only once inputs are actionable. Existing 65-path maximum remains, no new scope authorized. No repeated approval for existing in-scope work. Production NO-GO.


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


## 2026-12-04 UTC — approved consolidated remaining remediation, terminal checkpoint

**STEP 01 OPEN / STEP 02 NOT STARTED / PRODUCTION NO-GO.** Owner approved remaining 34 exact paths, existing 77-path maximum, one targeted hosted qualification and conditional STEP02 only after verified closure. No new phase, branch, PR or repeated in-scope approval. Starting approved HEAD 25469d60ab5d81e63d0738facd7926bdb86d32b8 / tree 7021551aba63d78c6df6e75e9414c049c9868b32. Scope Lock 24f0ad8292ea72544aa390898bc79f3659b66ace / ce1b81d2f288337b23b79148b278b5f6c1a10b04. Trigger 8460497119aaf5c1659e90cedbc0726442d40f2a / 8b0f59889ce2e8a496db8341ddf5ebdb0241bd19. One new hosted [run 47243178728](https://github.com/vibtoolshq/Gitra/actions/runs/47243178728), terminal FAILURE, 2026-12-04T01:24:11Z–01:26:32Z; lifecycle job 144738798079; Step02 job 144738800589 SKIPPED. Connector registration delayed but no additional push/trigger. Prior delayed native transport run 47239541762 (from earlier authorization, trigger 516c6a6ab4bc775efa5920066e4cd0867de5be9b) was subsequently observed terminal FAILURE, artifact 15790012057 SHA256 76ea24660aaba9d5cc410488d12c6073a2403d8681f3cdda2245930725b315be independently verified; same prior candidate 17a6d46fc4ad1471f09dc8b20f62558f3ceb34f5, 2630 both modes, combined fixture 2/3, affected 76/76, same audit hashes. Corrects previous provisional one-run observation; no new retry of that old run.

New immutable artifact 15793720119 ZIP SHA256 1304508ed68b2f577de2f4f22e48efa54b44b1481d5a03faddc426afcdebdfb5 (2,980,301 bytes). Independently verified 5 manifest, 35 blob, 68 full checksums, 606-entry index and exact reconstructed tree 97d51319aa2f2880c7e93cd873bcd414e08f39c2; recovered index byte-identical to prior candidate. 602/606 records protected, four changed allowed paths, modes unchanged: .github/workflows/baseline-qa-01.yml d0a7cfc57712feaa899505bf18b86d7a12abca58; test/pack-indexer-fixture.worker.test.ts 71ef8fc628b7251e0380ad6e135226ab28299272; test/scripts/final-production-acceptance.mjs 475744ffd6e8944a13e114827b038c251ff4d2c3; vitest.config.ts c05666be224a3872d3c7cee1669a684348f14c0a. Patch relative to original immutable 1d0cbd5be5b8afc99b5f099b9ffdc3e6cf7af125, not most recent trigger. Full candidate 35 cumulative changed paths relative to original patch base; all four new changes within remaining primary scope. No resolver/refIndex/lock/schema/UI/feature changes. Branch contains workflow and evidence notes only; application candidate isolated. Workflow YAML independently parsed, guarded Step02 prefix semantics retained with 4/4 fixture and post-health requirement, task-control lane for existing queue handler failure/replay tests, browser AX named controls, Tab focus, console error checks and stable deletion observation prepared. Script syntax independently checked; no Step02 browser/runtime matrix run, no claim actual built-queue injected failure/retry qualification, no staging mutation.

CF-02: fixture service returns bounded chunks of exact verified snapshot; Worker streams pack into FixedLengthStream instead of retaining full pack; all synthetic/negative response bodies consumed, exact test-owned pack/idx/refs keys cleaned, sidecar size assertion and same-runtime post-fixture service/R2 health added. Native verify-pack -v captured and PASS (67160 objects, 56871 deltas, depth 50). Fixture archive unchanged 15788045221 SHA256 2fce71e883874f57fba439611a83c2b44b418d1f07f69ae309ae91f303b1afdc. Standalone 2630 actual subrequests, byte-identical idx, total 9376ms, RSS growth 476.1 MiB (Node only); Worker 2630, byte equality, scan 3610ms, resolve 12376ms, total 15986ms, zero delta replay, sidecar 127041064 bytes, cleanup marker PASS. Combined fixture 3/4 PASS: synthetic, real fixture, post-fixture service and R2 health all PASS; original confinement negative fails Network connection lost in 2ms immediately following heavy fixture teardown. Independently executed confinement 1/1 PASS (3 filtered). Affected Worker 66/66 and ref-index unit 10/10 PASS; formatting 3 scoped files, typecheck and Free build completed, build chunk-size warning retained. The post-health PASS refutes a persistent whole-runtime outage; exact transient service/RPC stream cause still unproven. Do not claim OOM or security bypass; do not hide failing test by ordering or accepting separate runs. No additional hosted run under one-run approval; no final acceptance/publication. Follow-up causal work should instrument each forbidden service fetch with request lifecycle/transport evidence and retained test-context resource state, verify error arises before/after host handler, then smallest proven correction without changing confinement, pack format or budgets.

QA-F03 retained lock blob 212c487177955a835850dfc423fc3b1588b7766f SHA256 730ad644c064d4f0cf7a6e02d68da1906ea9346a58a625a113e0654e7ea1c805. Fresh full/production/peer reports byte-identical to previous artifact: full SHA256 e46ba650ab1bfac49eed05b1d30acc4240f6b0b39c78d9ab4ecc3bac3bc3b05f, runtime 6fee1e5342c9c657dba72162da744c51160945c6a94b5c57db9d521fd7b526c1, peers bc434a57b7b97c0190c1518f73c83758c7771fa28c2477b4a14cbe1cebf1a7c2. Exits 1/0/0, full 8 high + 4 moderate, runtime 0. Cloudflare renamed pool migration and Drizzle prerelease are not demonstrated secure compatible graph; no unsafe upgrade or lock changes. PR #1 actual independent reviews empty; updated risk assessment submitted as conversation comment 7397865535, not approval. Reviewer authority and disposition still mandatory. No staging account/resource IDs/tier/budget/secret store/backup/cleanup authorization. No main merge, release, external staging or deployment; main a14fa71f3b9a603a4e79fd76b08d666ecbebf114 and draft PR #1 preserved. Existing conditional owner authorization for local Step02 remains but cannot be activated while CF-02 and QA-F03 are open. No new phase or approval for in-scope work; one targeted hosted run consumed; no blind retry. No accepted production baseline freeze.
