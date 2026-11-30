# Gitra — production-readiness baseline freeze and index

Baseline ID: GITRA-PROD-PLAN-01. Verified 2026-11-30 15:49:54 UTC / 21:49:54 Asia/Dhaka. Planning only; no fix authorization. Production NO-GO.

## Immutable identities

| Role                                     | Branch / commit                                                | Tree                                       | Inventory                                      |
| ---------------------------------------- | -------------------------------------------------------------- | ------------------------------------------ | ---------------------------------------------- |
| Accepted main (GITRA-BASELINE-02)        | main / `a14fa71f3b9a603a4e79fd76b08d666ecbebf114`              | `99aa57bf45ab39ee5666891423e75b7b7e24a67c` | 584 blobs / 660 entries                        |
| Application anchor (historical original) | `ac3bc1ae69f02f8ce1694b690b396abf7f342325`                     | `4c65f78b9a4016499303f6b6e3d33ab31bb3fdeb` | 583 blobs / 659 entries at previous acceptance |
| CI-tested candidate                      | `f97d3d131af1ed674ae56c4c3a304382ae24e5a7`                     | `0b90c6d82604080ba7dcce7832341a6a40aa2146` | 586 blobs                                      |
| Pre-planning candidate                   | qa/baseline-qa-01 / `26edc1279cbdce194d146317faeb5f2edb6f4051` | `eceb955b6bfed732783cb714ff14673534b47534` | 586 blobs / 662 entries                        |

Canonical https://github.com/vibtoolshq/Gitra; existing [draft PR #1](https://github.com/vibtoolshq/Gitra/pull/1) open and unmerged. Fresh GitHub reads: two branches, main unchanged and unprotected, one Actions run, attempt 1, terminal failure. Full recursive tree comparison nontruncated: main→candidate only workflow and notes/07; tested→candidate only notes/07. All original 584 blobs/modes identical. This planning commit adds exactly seven notes; actual new continuation commit/tree are determined from the published commit, not guessed self-referential hashes. For resume verify its parent is the pre-planning candidate and only these seven files were added. Record exact new SHA/tree from GitHub acceptance receipt. No branch lock/tag or merge. The historical original and RDP backup are not touched or newly reverified here; prior RDP parity refers to main, not candidate.

## Fresh test evidence

[Run 46448511542](https://github.com/vibtoolshq/Gitra/actions/runs/46448511542): 6/7 jobs PASS, static FAIL. Ubuntu 24.04, Node 22.22.0; 16 unit files/93 tests, seven Node files/43, auth one/3, Worker A 20/144, B 20/92, C 20/124, synthetic one/1; 500 PASS, 0 failed assertions, 1 real fixture skipped, 85 files invoked. Format 23 warnings exit 1, typecheck TS2322 exit 2, build and dry run PASS. npm ci reports 19 advisory count (13 high, 6 moderate), not runtime classification. G01–15: 12 PASS, G04/G05 FAIL, G12 BLOCKED. No new CI execution in this planning phase. See immutable [notes/07-BASELINE-QA-01.md](https://github.com/vibtoolshq/Gitra/blob/26edc1279cbdce194d146317faeb5f2edb6f4051/notes/07-BASELINE-QA-01.md) and run logs.

## Navigation (authoritative for this roadmap)

- [09-PRODUCTION-FORENSIC-FINDINGS.md](09-PRODUCTION-FORENSIC-FINDINGS.md)
- [10-PRODUCTION-PHASE-ROADMAP.md](10-PRODUCTION-PHASE-ROADMAP.md)
- [11-PRODUCTION-PHASE-EXECUTION-LOG.md](11-PRODUCTION-PHASE-EXECUTION-LOG.md)
- [12-PRODUCTION-ERROR-HANDLING-INVENTORY.md](12-PRODUCTION-ERROR-HANDLING-INVENTORY.md)
- [13-PRODUCTION-ACTUAL-STATUS.md](13-PRODUCTION-ACTUAL-STATUS.md)
- [14-PHASE-01-EXACT-PATCH-PLAN.md](14-PHASE-01-EXACT-PATCH-PLAN.md)

Historical notes/00–07 and audit reports retained, not overwritten; their historical F-01–21/S-01–08 completion claims are not current production acceptance. New planning phase numbering P01–P08 is independent of historical cycles. Source anchor and run evidence outrank older memory. No source/config/test/workflow changes in planning commit. No claim of exhaustive line-by-line audit, actual security exploit or live deployment. Before each phase independently verify candidate/main/PR/run state and obtain explicit write/CI approval. No RDP builds, no production mutations without separately scoped approval. Workspace Drive memory remains prior QA snapshot until authorized synchronization; repo planning index is newer.
