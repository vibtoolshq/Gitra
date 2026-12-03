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
