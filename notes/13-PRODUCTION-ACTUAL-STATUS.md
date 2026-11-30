# Gitra — actual implementation and acceptance tracker

Status at pre-planning candidate `26edc1279cbdce194d146317faeb5f2edb6f4051`. Application source unchanged vs QA-tested `f97d3d131af1ed674ae56c4c3a304382ae24e5a7` and main `a14fa71f3b9a603a4e79fd76b08d666ecbebf114`. 500 executed assertions PASS, one fixture SKIP, overall CI FAILED. "Source present / suite PASS" is not production working proof. Historical features from 05 status ledger are retained as historical. No new feature added during planning.

| Feature/subsystem                                            | Current evidence                                                      | Remaining qualification                                    |
| ------------------------------------------------------------ | --------------------------------------------------------------------- | ---------------------------------------------------------- |
| Git Smart HTTP v2 + legacy, refs/pack/receive/lease          | Source present; worker batch tests PASS                               | real CLI, concurrency, Free/Paid/queue P06; fixture P05    |
| Auth, setup, session, RBAC/PAT, CSRF                         | source present; 3 dedicated auth and general suites PASS              | distributed/rotation live P07                              |
| Repository CRUD, web editing, metadata, namespaces/discovery | historical implementation + general Worker/Node suites PASS           | isolated real Git & UI P06                                 |
| Repo DO SQLite, D1, R2 packs, KV/cache, queues               | source present; worker suites PASS                                    | actual tier/queue/recovery P06/P07                         |
| React SSR, zero-radius UI, toast/PWA                         | source present; build and tests PASS; prior browser report historical | fresh browser P06; preserve design                         |
| Admin storage Workspace, S3v4, vault, upload/analysis guards | source present; related suites PASS                                   | error/redirect P04, actual external S3/R2 and rotation P07 |
| Deploy automation                                            | build/dry-run/Node tests PASS                                         | actual staging/rollback P07                                |
| Full format/typecheck                                        | FAILED                                                                | P01                                                        |
| Dependency security                                          | aggregate 19 reported                                                 | P02/P03                                                    |
| Real large fixture                                           | NOT RUN / BLOCKED                                                     | P05                                                        |
| Release / live production                                    | UNVERIFIED                                                            | P08 decision after P06/P07                                 |

Historical F-01–F-21 and S-01–S-08 implementation reported complete; do not reopen by default. Demo-only login/seeding remains gated out in production per historical source ledger; verify negative behavior in P06/P07, not a live claim. No feature/function/UI change authorized in P01 other than minimal typed compatibility and formatting. For each phase append accepted changes, actual evidence and still-missing items here; do not change source-present into live PASS without evidence. Production NO-GO.

## P01 preflight update

P01 approved but BLOCKED before application changes or CI. Existing source and runtime behavior unchanged; previous CI evidence is still the latest. QA-F01/F02 remain OPEN, QA-F03 and CF-02 remain OPEN. No feature added. See execution ledger for exact tooling evidence and recovery proposal.

## P01 recovery outcome

Run 46457820353 terminal FAILED in patch preparation; no artifact/derived tree, no source publication. Application source, tests, UI, dependencies and configuration unchanged. Type generation PASS but tsc/build/regression/dry-run NOT RUN. Previous QA evidence remains historical. QA-F01/F02 OPEN; P01-R01 harness defect OPEN; 0/8 accepted phases. See ledger.
