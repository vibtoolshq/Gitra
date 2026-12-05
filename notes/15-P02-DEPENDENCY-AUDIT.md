# Gitra — P02 Dependency Security Forensic Audit

Status: forensic deliverable COMPLETE WITH EVIDENCE SUBSTITUTION; CI wrapper FAILED. Remediation pending.

## Scope Lock

User authorized execution of documented GITRA-PROD-P02 only. Accepted continuation SHA `172840d07a93c55d78683ec53c8d2f3aa798042e`, tree `4aa40faa26adeaaefd0f629a7586505d91ba94e0`, branch `qa/baseline-qa-01`, draft PR #1, main unchanged at a14fa71f3b9a603a4e79fd76b08d666ecbebf114. Prior qualified P01 commit d3bc36194f34bf309a9cb1dc5ee898f9ad7746a4 / tree 55442c5bd630cf5a34a50ca77b6a4cfe05b297cf; only five evidence notes differ. Three prior Actions runs; latest 46459496986 SUCCESS. Manifest blob 6c6ffa4bd2637262e7080a371a5145b89d5e2314, lock blob 928d3ca20d8b1b81609d388c9ab8fad85e4f3b7f. Historical aggregate 13 high + 6 moderate; fresh classification pending.

Exact WRITE paths:

- notes/15-P02-DEPENDENCY-AUDIT.md
- notes/10-PRODUCTION-PHASE-ROADMAP.md (status)
- notes/11-PRODUCTION-PHASE-EXECUTION-LOG.md
- notes/13-PRODUCTION-ACTUAL-STATUS.md
- .github/workflows/baseline-qa-01.yml (conditional audit-only run)

All other paths read-only. Phase start authorizes one dedicated isolated audit run under the roadmap's conditional workflow path, as local registry connectivity remains unavailable. Use existing candidate branch and workflow path, preserving previous P01 workflow blob and run in history. GitHub-hosted Ubuntu 24.04, pinned Node 22.22.0, immutable action pins, read-only token, no persisted credentials, no production secrets. npm ci with --ignore-scripts (audit requires dependency inventory, not install-time code execution), --no-audit (separate explicit audits). Capture full and --omit=dev npm audit JSON, actual exit codes and npm explain chains; review lock paths, registry candidate metadata, static imports, deployment tooling exposure. Audit exit 1 with valid advisory report is evidence, not command failure; invalid report or unexpected exit blocks acceptance. No audit fix, no npm update, no manifest/lock changes, no builds/tests/deploy, no RDP, no new branch/PR, no merge. No remediation until P03 approval. Preserve CF-02 and all unrelated findings. Evidence-only updates must not trigger another run.

## Acceptance

Exact identities and scope, validated full/runtime audit evidence, unique advisory IDs vs npm package counts, actual locked versions/dependency roots, registry-supported remediation candidates and compatibility/unknowns, unchanged original application and dependency blobs, terminal notes and Drive read-back. Do not treat audit completion as vulnerability closure or production readiness. P03 proposed only.

## Terminal evidence — 2026-11-30

P02 forensic deliverable COMPLETE WITH EVIDENCE SUBSTITUTION; audit CI wrapper FAILED (not PASS). [Run 46462346879](https://github.com/vibtoolshq/Gitra/actions/runs/46462346879), attempt 1, trigger 6e34d030334435209f14efac65bdac5ca52f1b48, tree cc90e164649e59b429d9c2da10f5ab36a87f31fe. Both npm audit JSON reports validated; full 19 package findings (13 high, 6 moderate), production-only 2 high (Hono and Zod); 77 unique GHSA URLs (21 high, 47 moderate, 9 low), 19 package rows / 21 vulnerable lock paths, 10 direct roots. Independent lock graph and registry review recovered the interrupted classification; no application/manifest/lock/test edits. QA-F03 remains OPEN for remediation. P02-R01 audit harness defect documented, no rerun. P03 narrow remediation proposed, not approved. Production NO-GO.

- Scope Lock commit a4abd92db6e019ed986f8fa1e98dbc3c91ae685f. Exact CI job [142001681057](https://github.com/vibtoolshq/Gitra/actions/runs/46462346879/job/142001681057). npm ci --ignore-scripts --no-audit --no-fund completed, then full and runtime npm audit exit 1 with valid report v2. No install scripts, builds or application tests executed.
- [artifact 15398604273](https://github.com/vibtoolshq/Gitra/actions/runs/46462346879/artifacts/15398604273): SHA-256 digest reported by GitHub 87d631940413186579d301b23ecbfe0774308c392c247319d996ab25243ebb96, size 10688 bytes. Raw audit reports and first explain output stored there; report below reconstructed from terminal log JSON; archive bytes not independently downloaded or hashed.
- P02-R01: npm explain first direct dependency returned exit 0; custom recursive parser expected a location-empty root, yielded no root chain and threw `Error: No root chain node_modules/@cloudflare/vite-plugin`. Registry/usage collection and final runner scope check skipped. This is an agent-authored evidence harness defect, not npm audit failure. Do not mark job PASS. No rerun authorized. Independent read-only Git tree comparison before closeout: exactly audit note and workflow changed. Source, manifest and lock untouched. Reconstructed all vulnerable paths using immutable lock graph (dependencies, optionalDependencies, direct devDependencies, nearest ancestor node_modules resolution; peer-only paths not claimed exhaustively). Registry metadata fetched independently from exact npm registry endpoints. Selected source reviewed directly. No dynamic exploit verification. Browserless initially rate limited/returned trailing text; sequential exact-version metadata reads recovered the candidates below.

### Counts

| Scope                | High | Moderate | Critical | Total package findings |
| -------------------- | ---: | -------: | -------: | ---------------------: |
| Full                 |   13 |        6 |        0 |                     19 |
| npm audit --omit=dev |    2 |        0 |        0 |                      2 |

Full npm metadata dependency total 274 (prod 20, dev 255, optional 148; categories overlap). Lockfile v3 has 275 package entries including root. Unique advisory IDs 77; direct advisory records include duplicate GHSA-82fw-gwwq-j7x9 for Vitest and mocker, not double counted. Package severity is maximum/derived severity; do not subtract unique advisory counts to estimate exposure. Runtime classification is npm graph membership, not deployment bundle proof.

### All package findings

| Package                         | Locked versions | Severity | Classification     | Via package                       | npm fixAvailable                                                |
| ------------------------------- | --------------- | -------- | ------------------ | --------------------------------- | --------------------------------------------------------------- |
| @cloudflare/vite-plugin         | 1.36.4          | high     | dev/tooling        | miniflare, wrangler, ws           | true                                                            |
| @cloudflare/vitest-pool-workers | 0.16.4          | high     | dev/tooling        | esbuild, miniflare, wrangler, zod | @cloudflare/vitest-pool-workers@0.12.21 (breaking/out of range) |
| @esbuild-kit/core-utils         | 3.3.2           | moderate | dev/tooling        | esbuild                           | drizzle-kit@0.18.1 (breaking/out of range)                      |
| @esbuild-kit/esm-loader         | 2.6.5           | moderate | dev/tooling        | @esbuild-kit/core-utils           | drizzle-kit@0.18.1 (breaking/out of range)                      |
| @vitest/mocker                  | 4.1.6           | moderate | dev/tooling        | direct advisory                   | true                                                            |
| drizzle-kit                     | 0.31.10         | moderate | dev/tooling        | @esbuild-kit/esm-loader           | drizzle-kit@0.18.1 (breaking/out of range)                      |
| esbuild                         | 0.18.20, 0.27.3 | moderate | dev/tooling        | direct advisory                   | @cloudflare/vitest-pool-workers@0.12.21 (breaking/out of range) |
| hono                            | 4.12.18         | high     | runtime            | direct advisory                   | true                                                            |
| miniflare                       | 4.20260508.0    | high     | dev/tooling        | sharp, undici, ws                 | @cloudflare/vitest-pool-workers@0.12.21 (breaking/out of range) |
| nanoid                          | 3.3.12          | high     | dev/tooling        | direct advisory                   | true                                                            |
| postcss                         | 8.5.14          | high     | dev/tooling        | direct advisory                   | true                                                            |
| sharp                           | 0.34.5          | high     | dev/tooling        | direct advisory                   | @cloudflare/vitest-pool-workers@0.12.21 (breaking/out of range) |
| source-map-js                   | 1.2.1           | high     | dev/tooling        | direct advisory                   | true                                                            |
| undici                          | 7.24.8          | high     | dev/tooling        | direct advisory                   | @cloudflare/vitest-pool-workers@0.12.21 (breaking/out of range) |
| vite                            | 8.0.12          | high     | dev/tooling        | direct advisory                   | true                                                            |
| vitest                          | 4.1.6           | moderate | dev/tooling        | @vitest/mocker                    | true                                                            |
| wrangler                        | 4.90.1          | high     | dev/tooling        | esbuild, miniflare                | @cloudflare/vitest-pool-workers@0.12.21 (breaking/out of range) |
| ws                              | 8.18.0          | high     | dev/tooling        | direct advisory                   | @cloudflare/vitest-pool-workers@0.12.21 (breaking/out of range) |
| zod                             | 3.25.76, 4.4.3  | high     | runtime + dev copy | direct advisory                   | @cloudflare/vitest-pool-workers@0.12.21 (breaking/out of range) |

### Exact advisory index (including duplicate package mapping)

| Package        | GHSA                                                                     | npm source ID | Severity | Affected range           | Advisory title                                                                                                                        |
| -------------- | ------------------------------------------------------------------------ | ------------: | -------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------- |
| @vitest/mocker | [GHSA-82fw-gwwq-j7x9](https://github.com/advisories/GHSA-82fw-gwwq-j7x9) |       1193684 | moderate | `>=2.1.0 <4.1.11`        | Vitest: Path Traversal / Arbitrary File Read via @vitest/mocker Redirect Mock                                                         |
| @vitest/mocker | [GHSA-qxg6-89mg-rqv8](https://github.com/advisories/GHSA-qxg6-89mg-rqv8) |       1242767 | moderate | `>=2.1.0-beta.7 <4.1.12` | Vitest: Code injection via unauthenticated manual mock registration                                                                   |
| esbuild        | [GHSA-67mh-4wv8-2f99](https://github.com/advisories/GHSA-67mh-4wv8-2f99) |       1102341 | moderate | `<=0.24.2`               | esbuild enables any website to send any requests to the development server and read the response                                      |
| esbuild        | [GHSA-g7r4-m6w7-qqqr](https://github.com/advisories/GHSA-g7r4-m6w7-qqqr) |       1120680 | low      | `>=0.27.3 <0.28.1`       | esbuild allows arbitrary file read when running the development server on Windows                                                     |
| hono           | [GHSA-xrhx-7g5j-rcj5](https://github.com/advisories/GHSA-xrhx-7g5j-rcj5) |       1120082 | moderate | `<4.12.21`               | Hono: IP Restriction bypasses static deny rules for non-canonical IPv6                                                                |
| hono           | [GHSA-3hrh-pfw6-9m5x](https://github.com/advisories/GHSA-3hrh-pfw6-9m5x) |       1120083 | moderate | `<4.12.21`               | Hono: Cookie helper does not sanitize sameSite and priority, allowing Set-Cookie injection                                            |
| hono           | [GHSA-f577-qrjj-4474](https://github.com/advisories/GHSA-f577-qrjj-4474) |       1120084 | moderate | `<4.12.21`               | Hono: JWT middleware accepts any Authorization scheme, not only Bearer                                                                |
| hono           | [GHSA-2gcr-mfcq-wcc3](https://github.com/advisories/GHSA-2gcr-mfcq-wcc3) |       1120085 | moderate | `<4.12.21`               | Hono: app.mount() strips mount prefix using undecoded path, causing incorrect routing for percent-encoded paths                       |
| hono           | [GHSA-rv63-4mwf-qqc2](https://github.com/advisories/GHSA-rv63-4mwf-qqc2) |       1123997 | moderate | `<4.12.25`               | hono: Body Limit Middleware can be bypassed on AWS Lambda by understating `Content-Length`                                            |
| hono           | [GHSA-wgpf-jwqj-8h8p](https://github.com/advisories/GHSA-wgpf-jwqj-8h8p) |       1123998 | moderate | `<4.12.25`               | hono: Lambda@Edge adapter keeps only the last value of a repeated request header, dropping the rest                                   |
| hono           | [GHSA-88fw-hqm2-52qc](https://github.com/advisories/GHSA-88fw-hqm2-52qc) |       1123999 | high     | `<4.12.25`               | hono: CORS Middleware reflects any Origin with credentials when `origin` defaults to the wildcard                                     |
| hono           | [GHSA-wwfh-h76j-fc44](https://github.com/advisories/GHSA-wwfh-h76j-fc44) |       1124000 | moderate | `<4.12.25`               | hono: Path traversal in `serve-static` on Windows via encoded backslash (`%5C`)                                                       |
| hono           | [GHSA-j6c9-x7qj-28xf](https://github.com/advisories/GHSA-j6c9-x7qj-28xf) |       1124001 | moderate | `<4.12.25`               | hono: AWS Lambda adapter merges multiple `Set-Cookie` headers into one value, dropping cookies on ALB single-header and Lattice       |
| hono           | [GHSA-xgm2-5f3f-mvvc](https://github.com/advisories/GHSA-xgm2-5f3f-mvvc) |       1124005 | moderate | `>=4.3.3 <4.12.27`       | Hono: API Gateway v1 adapter can drop a distinct repeated request header value during de-duplication                                  |
| hono           | [GHSA-hvrm-45r6-mjfj](https://github.com/advisories/GHSA-hvrm-45r6-mjfj) |       1124009 | moderate | `>=4.11.8 <4.12.27`      | hono/jsx does not isolate context per request, leading to cross-request data disclosure                                               |
| hono           | [GHSA-w62v-xxxg-mg59](https://github.com/advisories/GHSA-w62v-xxxg-mg59) |       1124010 | moderate | `>=4.0.0 <4.12.27`       | Hono: Server-Side XSS via JSX Escaping Bypass in cx() Utility                                                                         |
| hono           | [GHSA-8j4g-w8fx-2239](https://github.com/advisories/GHSA-8j4g-w8fx-2239) |       1130733 | moderate | `<4.12.34`               | Hono: ReDoS in CORS middleware via Access-Control-Request-Headers                                                                     |
| hono           | [GHSA-f23p-vx2j-j53r](https://github.com/advisories/GHSA-f23p-vx2j-j53r) |       1138771 | moderate | `>=3.8.0 <4.12.34`       | Hono: `memo()` retains SSR output across requests, leading to cross-user data disclosure                                              |
| hono           | [GHSA-79qm-7rj5-m7r9](https://github.com/advisories/GHSA-79qm-7rj5-m7r9) |       1138772 | low      | `>=4.7.0 <4.12.34`       | Hono: Proxy Helper does not remove response headers listed in the `Connection` header                                                 |
| hono           | [GHSA-54fx-42gc-7vw4](https://github.com/advisories/GHSA-54fx-42gc-7vw4) |       1138773 | moderate | `>=4.12.0 <4.12.34`      | Hono: Algorithmic Complexity DoS in Language Middleware                                                                               |
| hono           | [GHSA-gqvv-2mrq-wpjv](https://github.com/advisories/GHSA-gqvv-2mrq-wpjv) |       1193729 | moderate | `<4.13.5`                | Hono: Incomplete fix for CVE-2026-39408: `toSSG()` still writes files outside the output directory                                    |
| hono           | [GHSA-g6gw-c38x-mqfc](https://github.com/advisories/GHSA-g6gw-c38x-mqfc) |       1193730 | moderate | `<4.13.5`                | Hono: Unbounded dot-notation nesting in `parseBody()` can cause memory exhaustion                                                     |
| hono           | [GHSA-crvj-82cr-hjcx](https://github.com/advisories/GHSA-crvj-82cr-hjcx) |       1193731 | moderate | `<4.13.5`                | Hono: Query parser reads parameters after the URL fragment, causing cache-key and proxy interpretation differentials                  |
| hono           | [GHSA-hxh3-vqpv-xpqv](https://github.com/advisories/GHSA-hxh3-vqpv-xpqv) |       1240640 | moderate | `<4.13.7`                | hono/jsx renders plain strings unescaped in boundary components, leading to XSS                                                       |
| hono           | [GHSA-5r4p-p66f-jhc7](https://github.com/advisories/GHSA-5r4p-p66f-jhc7) |       1242595 | moderate | `>=4.12.4 <4.13.11`      | Hono: `serveStatic` decodes the request path a second time, leading to bypass of middleware on static paths                           |
| hono           | [GHSA-4m76-xfj5-7975](https://github.com/advisories/GHSA-4m76-xfj5-7975) |       1246368 | moderate | `<4.13.16`               | Hono: `mount()` and `app.mount()` can forward a path that bypasses middleware scoped inside the mount prefix                          |
| hono           | [GHSA-h7mg-cq63-vhpq](https://github.com/advisories/GHSA-h7mg-cq63-vhpq) |       1246369 | moderate | `>=4.1.4 <=4.13.15`      | Hono: RegExpRouter skips wildcard middleware for some route sets and for paths with an encoded line terminator                        |
| hono           | [GHSA-3gg2-335m-rxc6](https://github.com/advisories/GHSA-3gg2-335m-rxc6) |       1246370 | low      | `>=3.12.0 <=4.13.15`     | Hono: `css` helper does not escape a closing tag split between the template and an interpolated value, allowing HTML injection        |
| hono           | [GHSA-46wx-v44x-9hh2](https://github.com/advisories/GHSA-46wx-v44x-9hh2) |       1246373 | moderate | `<4.13.16`               | Hono: `csrf()` does not check requests sent by hyperlink auditing (`text/ping`)                                                       |
| hono           | [GHSA-4h7h-rv7c-7m2v](https://github.com/advisories/GHSA-4h7h-rv7c-7m2v) |       1246374 | moderate | `>=4.5.1 <=4.13.15`      | Hono: `validator('form')` skips validation for `multipart/form-data` requests with extra parameters                                   |
| nanoid         | [GHSA-28wg-ghj8-5hjv](https://github.com/advisories/GHSA-28wg-ghj8-5hjv) |       1138811 | high     | `<3.3.16`                | nanoid: non-secure generators can loop indefinitely with negative size                                                                |
| nanoid         | [GHSA-2v37-7h3g-55p8](https://github.com/advisories/GHSA-2v37-7h3g-55p8) |       1139427 | high     | `<3.3.18`                | nanoid: custom generators can loop indefinitely when size is zero                                                                     |
| postcss        | [GHSA-fxqj-rqcc-2cmp](https://github.com/advisories/GHSA-fxqj-rqcc-2cmp) |       1130709 | moderate | `<=8.5.22`               | PostCSS: incomplete fix of GHSA-6g55-p6wh-862q — attacker-controlled sourceMappingURL reads arbitrary .map files when `from` is unset |
| postcss        | [GHSA-r28c-9q8g-f849](https://github.com/advisories/GHSA-r28c-9q8g-f849) |       1139510 | high     | `<=8.5.17`               | PostCSS: Path Traversal in Previous Source Map Auto-Loading (sourceMappingURL) leads to Arbitrary .map File Disclosure                |
| sharp          | [GHSA-f88m-g3jw-g9cj](https://github.com/advisories/GHSA-f88m-g3jw-g9cj) |       1124066 | high     | `<0.35.0`                | sharp inherited vulnerabilities in libvips: CVE-2026-33327, CVE-2026-33328, CVE-2026-35590, CVE-2026-35591                            |
| sharp          | [GHSA-rgj7-g3m4-5g8c](https://github.com/advisories/GHSA-rgj7-g3m4-5g8c) |       1193725 | high     | `<0.35.4`                | sharp: Vulnerabilities in libheif: GHSA-g89c-p67h-r497 and GHSA-2jg2-4ch7-h545                                                        |
| sharp          | [GHSA-wq5f-xc86-pv6w](https://github.com/advisories/GHSA-wq5f-xc86-pv6w) |       1241331 | high     | `<0.35.5`                | sharp : Vulnerability in librsvg dependency CVE-2026-96889                                                                            |
| source-map-js  | [GHSA-68fv-2mgg-jv7q](https://github.com/advisories/GHSA-68fv-2mgg-jv7q) |       1241209 | high     | `>=1.0.0 <1.2.2`         | source-map-js allows event-loop denial of service through indexed source-map section offsets                                          |
| undici         | [GHSA-vmh5-mc38-953g](https://github.com/advisories/GHSA-vmh5-mc38-953g) |       1121187 | high     | `>=7.23.0 <7.28.0`       | undici vulnerable to TLS certificate validation bypass via dropped requestTls in SOCKS5 ProxyAgent                                    |
| undici         | [GHSA-p88m-4jfj-68fv](https://github.com/advisories/GHSA-p88m-4jfj-68fv) |       1121241 | moderate | `>=7.0.0 <7.28.0`        | undici vulnerable to HTTP header injection via Set-Cookie percent-decoding                                                            |
| undici         | [GHSA-hm92-r4w5-c3mj](https://github.com/advisories/GHSA-hm92-r4w5-c3mj) |       1121247 | high     | `>=7.23.0 <7.28.0`       | undici vulnerable to cross-origin request routing via SOCKS5 proxy pool reuse                                                         |
| undici         | [GHSA-g8m3-5g58-fq7m](https://github.com/advisories/GHSA-g8m3-5g58-fq7m) |       1121254 | low      | `>=7.0.0 <7.28.0`        | undici vulnerable to Set-Cookie SameSite attribute downgrade via permissive substring matching                                        |
| undici         | [GHSA-pr7r-676h-xcf6](https://github.com/advisories/GHSA-pr7r-676h-xcf6) |       1121428 | moderate | `>=7.0.0 <7.28.0`        | undici vulnerable to cross-user information disclosure via shared cache whitespace bypass                                             |
| undici         | [GHSA-8xcm-r25x-g524](https://github.com/advisories/GHSA-8xcm-r25x-g524) |       1130715 | moderate | `>=7.0.0 <7.29.0`        | undici vulnerable to downstream response desynchronization via retry interceptor                                                      |
| undici         | [GHSA-4cwx-7wf7-3272](https://github.com/advisories/GHSA-4cwx-7wf7-3272) |       1130718 | high     | `>=7.0.0 <7.29.0`        | undici vulnerable to cross-user information disclosure and parse-time crash via degenerate private cache directives                   |
| undici         | [GHSA-m8rv-5g2x-5cg5](https://github.com/advisories/GHSA-m8rv-5g2x-5cg5) |       1130726 | moderate | `>=7.0.0 <7.29.0`        | undici vulnerable to CRLF Injection via blob-like body 'type' property                                                                |
| undici         | [GHSA-jr45-8vmc-qm54](https://github.com/advisories/GHSA-jr45-8vmc-qm54) |       1130729 | moderate | `>=7.0.0 <7.29.0`        | undici vulnerable to cross-user information disclosure via whitespace around equals in Cache-Control directives                       |
| undici         | [GHSA-v3r7-h72x-cjcm](https://github.com/advisories/GHSA-v3r7-h72x-cjcm) |       1130731 | moderate | `>=7.0.0 <7.29.0`        | undici vulnerable to cookie attribute injection via unsanitized domain and unparsed setCookie fields                                  |
| undici         | [GHSA-35p6-xmwp-9g52](https://github.com/advisories/GHSA-35p6-xmwp-9g52) |       1137242 | low      | `>=7.0.0 <7.28.0`        | undici vulnerable to HTTP response queue poisoning via keep-alive socket reuse                                                        |
| undici         | [GHSA-pmjh-fq2x-6v4x](https://github.com/advisories/GHSA-pmjh-fq2x-6v4x) |       1240036 | moderate | `>=7.11.0 <7.29.1`       | undici vulnerable to Denial of Service via orphaned RetryHandler response body                                                        |
| undici         | [GHSA-r53p-7pc4-xj5r](https://github.com/advisories/GHSA-r53p-7pc4-xj5r) |       1240038 | low      | `>=7.0.0 <7.29.1`        | undici vulnerable to downstream response splitting via retry interceptor                                                              |
| undici         | [GHSA-rfgv-xxqx-mfg5](https://github.com/advisories/GHSA-rfgv-xxqx-mfg5) |       1240041 | high     | `>=7.0.0 <7.29.1`        | undici vulnerable to Denial of Service via unrequested WebSocket subprotocol                                                          |
| undici         | [GHSA-3xpg-4rpp-hhhm](https://github.com/advisories/GHSA-3xpg-4rpp-hhhm) |       1240044 | moderate | `>=7.15.0 <7.29.1`       | undici vulnerable to Denial of Service via unbounded decompression of compressed responses                                            |
| undici         | [GHSA-2jfj-6hjv-fm6j](https://github.com/advisories/GHSA-2jfj-6hjv-fm6j) |       1240046 | moderate | `>=7.0.0 <7.29.1`        | undici vulnerable to cross-user cookie disclosure via Set-Cookie caching in shared caches                                             |
| undici         | [GHSA-2gqq-gqf2-x968](https://github.com/advisories/GHSA-2gqq-gqf2-x968) |       1240048 | low      | `>=7.1.0 <7.29.1`        | undici vulnerable to response truncation via oversized chunked responses in the dump interceptor                                      |
| undici         | [GHSA-w293-vg96-wgc3](https://github.com/advisories/GHSA-w293-vg96-wgc3) |       1240050 | high     | `>=7.24.1 <7.29.1`       | undici vulnerable to TLS certificate validation bypass via dropped connect options in BalancedPool                                    |
| undici         | [GHSA-8436-99hf-9mmv](https://github.com/advisories/GHSA-8436-99hf-9mmv) |       1240052 | low      | `>=7.0.0 <7.29.1`        | undici vulnerable to caching and replay of unsafe HTTP method responses                                                               |
| undici         | [GHSA-rx4f-c7p8-82vq](https://github.com/advisories/GHSA-rx4f-c7p8-82vq) |       1240055 | moderate | `>=7.0.0 <7.29.1`        | undici vulnerable to Denial of Service via WebSocketStream unclean close                                                              |
| undici         | [GHSA-4qv8-2p9j-2685](https://github.com/advisories/GHSA-4qv8-2p9j-2685) |       1243078 | moderate | `>=7.0.0 <7.30.1`        | undici vulnerable to Denial of Service via unbounded memory in the EventSource parser                                                 |
| undici         | [GHSA-f72v-6w45-q472](https://github.com/advisories/GHSA-f72v-6w45-q472) |       1243081 | moderate | `>=7.15.0 <7.30.1`       | undici vulnerable to Subresource Integrity bypass via non-lowercase algorithm tokens                                                  |
| undici         | [GHSA-xjj6-f33q-929c](https://github.com/advisories/GHSA-xjj6-f33q-929c) |       1243113 | high     | `>=7.18.0 <7.30.1`       | undici vulnerable to Denial of Service via unhandled error on excessive content-encodings                                             |
| undici         | [GHSA-4w7w-5xrc-9h26](https://github.com/advisories/GHSA-4w7w-5xrc-9h26) |       1243473 | high     | `>=7.0.0 <7.30.1`        | undici vulnerable to cache poisoning and cross-user disclosure via cross-origin redirects                                             |
| undici         | [GHSA-2m5v-pch6-74hx](https://github.com/advisories/GHSA-2m5v-pch6-74hx) |       1243475 | high     | `>=7.0.0 <7.30.1`        | undici vulnerable to TLS certificate validation bypass via dropped tls options in Agent                                               |
| undici         | [GHSA-qrxm-fqhp-jwvm](https://github.com/advisories/GHSA-qrxm-fqhp-jwvm) |       1243478 | high     | `>=7.0.0 <7.30.1`        | undici vulnerable to Denial of Service via TLS 1.2 certificate-changing renegotiation                                                 |
| undici         | [GHSA-9fm3-97px-rjf6](https://github.com/advisories/GHSA-9fm3-97px-rjf6) |       1243481 | moderate | `>=7.0.0 <7.30.1`        | undici WebSocket client vulnerable to Denial of Service via unbounded automatic PONG buffering                                        |
| undici         | [GHSA-55wc-3pg8-jfw6](https://github.com/advisories/GHSA-55wc-3pg8-jfw6) |       1243484 | moderate | `>=7.15.0 <7.30.1`       | undici vulnerable to Denial of Service via unhandled exception in the decompress interceptor                                          |
| undici         | [GHSA-vxpw-j846-p89q](https://github.com/advisories/GHSA-vxpw-j846-p89q) |       1244533 | high     | `>=7.0.0 <7.28.0`        | undici WebSocket client vulnerable to denial of service via fragment count bypass                                                     |
| vite           | [GHSA-v6wh-96g9-6wx3](https://github.com/advisories/GHSA-v6wh-96g9-6wx3) |       1120786 | moderate | `>=8.0.0 <=8.0.15`       | launch-editor: NTLMv2 hash disclosure via UNC path handling on Windows                                                                |
| vite           | [GHSA-698v-4r3x-3vcv](https://github.com/advisories/GHSA-698v-4r3x-3vcv) |       1242624 | moderate | `>=8.0.0 <=8.1.5`        | launch-editor: escapeCmdArgs() omits % escaping on Windows                                                                            |
| vite           | [GHSA-r825-w8mm-5pxw](https://github.com/advisories/GHSA-r825-w8mm-5pxw) |       1242653 | moderate | `>=8.0.0 <=8.1.5`        | launch-editor: Editor CLI flag misinterpretation causing arbitrary command execution for some editors                                 |
| vite           | [GHSA-587h-7wmj-h5pm](https://github.com/advisories/GHSA-587h-7wmj-h5pm) |       1242660 | high     | `>=8.0.0 <=8.1.5`        | launch-editor: `fs.existsSync()` existence check can be bypassed on Windows                                                           |
| vite           | [GHSA-9jrq-w75r-8gcw](https://github.com/advisories/GHSA-9jrq-w75r-8gcw) |       1242726 | low      | `>=8.0.0 <=8.1.5`        | Vite: Cross origin script execution through Vite custom middleware                                                                    |
| vite           | [GHSA-rq7h-c2jc-7f22](https://github.com/advisories/GHSA-rq7h-c2jc-7f22) |       1242732 | moderate | `>=8.0.0 <=8.1.5`        | Vite: Files outside `server.fs.allow` could be served when project paths match system paths on non-Windows machine                    |
| vite           | [GHSA-fx2h-pf6j-xcff](https://github.com/advisories/GHSA-fx2h-pf6j-xcff) |       1243434 | moderate | `>=8.0.0 <=8.0.15`       | vite: `server.fs.deny` bypass on Windows alternate paths                                                                              |
| vitest         | [GHSA-82fw-gwwq-j7x9](https://github.com/advisories/GHSA-82fw-gwwq-j7x9) |       1193683 | moderate | `>=2.1.0 <4.1.11`        | Vitest: Path Traversal / Arbitrary File Read via @vitest/mocker Redirect Mock                                                         |
| ws             | [GHSA-58qx-3vcg-4xpx](https://github.com/advisories/GHSA-58qx-3vcg-4xpx) |       1119108 | moderate | `>=8.0.0 <8.20.1`        | ws: Uninitialized memory disclosure                                                                                                   |
| ws             | [GHSA-96hv-2xvq-fx4p](https://github.com/advisories/GHSA-96hv-2xvq-fx4p) |       1123259 | high     | `>=8.0.0 <8.21.0`        | ws: Memory exhaustion DoS from tiny fragments and data chunks                                                                         |
| zod            | [GHSA-mrhx-c7xc-m3w5](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5) |       1243066 | high     | `<4.6.6`                 | Zod can exhaust memory while validating oversized constrained collections                                                             |

### Exact dependency ancestry (read-only lock reconstruction)

Ten direct roots: `@cloudflare/vite-plugin@1.36.4`, `@cloudflare/vitest-pool-workers@0.16.4`, `@tailwindcss/vite@4.3.0`, `drizzle-kit@0.31.10`, `hono@4.12.18`, `tsx@4.21.0`, `vite@8.0.12`, `vitest@4.1.6`, `wrangler@4.90.1`, `zod@4.4.3`. Each path follows the actual lock dependency declaration; this is not a completed npm explain run.

- `node_modules/@cloudflare/vite-plugin` (1.36.4, dev)
  - `@cloudflare/vite-plugin@1.36.4` [^1.36.4]
- `node_modules/@cloudflare/vitest-pool-workers` (0.16.4, dev)
  - `@cloudflare/vitest-pool-workers@0.16.4` [^0.16.4]
- `node_modules/@esbuild-kit/core-utils` (3.3.2, dev)
  - `drizzle-kit@0.31.10` [^0.31.4] → `@esbuild-kit/esm-loader@2.6.5` [^2.5.5] → `@esbuild-kit/core-utils@3.3.2` [^3.3.2]
- `node_modules/@esbuild-kit/esm-loader` (2.6.5, dev)
  - `drizzle-kit@0.31.10` [^0.31.4] → `@esbuild-kit/esm-loader@2.6.5` [^2.5.5]
- `node_modules/@vitest/mocker` (4.1.6, dev)
  - `vitest@4.1.6` [^4.1.6] → `@vitest/mocker@4.1.6` [4.1.6]
- `node_modules/drizzle-kit` (0.31.10, dev)
  - `drizzle-kit@0.31.10` [^0.31.4]
- `node_modules/@esbuild-kit/core-utils/node_modules/esbuild` (0.18.20, dev)
  - `drizzle-kit@0.31.10` [^0.31.4] → `@esbuild-kit/esm-loader@2.6.5` [^2.5.5] → `@esbuild-kit/core-utils@3.3.2` [^3.3.2] → `esbuild@0.18.20` [~0.18.20]
- `node_modules/esbuild` (0.27.3, dev)
  - `@cloudflare/vitest-pool-workers@0.16.4` [^0.16.4] → `esbuild@0.27.3` [0.27.3]
  - `tsx@4.21.0` [^4.7.0] → `esbuild@0.27.3` [~0.27.0]
  - `drizzle-kit@0.31.10` [^0.31.4] → `tsx@4.21.0` [^4.21.0] → `esbuild@0.27.3` [~0.27.0]
  - `wrangler@4.90.1` [^4.90.1] → `esbuild@0.27.3` [0.27.3]
  - `@cloudflare/vite-plugin@1.36.4` [^1.36.4] → `wrangler@4.90.1` [4.90.1] → `esbuild@0.27.3` [0.27.3]
  - `@cloudflare/vitest-pool-workers@0.16.4` [^0.16.4] → `wrangler@4.90.1` [4.90.1] → `esbuild@0.27.3` [0.27.3]
- `node_modules/hono` (4.12.18, runtime)
  - `hono@4.12.18` [^4.12.18]
- `node_modules/miniflare` (4.20260508.0, dev)
  - `@cloudflare/vite-plugin@1.36.4` [^1.36.4] → `miniflare@4.20260508.0` [4.20260508.0]
  - `@cloudflare/vitest-pool-workers@0.16.4` [^0.16.4] → `miniflare@4.20260508.0` [4.20260508.0]
  - `wrangler@4.90.1` [^4.90.1] → `miniflare@4.20260508.0` [4.20260508.0]
  - `@cloudflare/vite-plugin@1.36.4` [^1.36.4] → `wrangler@4.90.1` [4.90.1] → `miniflare@4.20260508.0` [4.20260508.0]
  - `@cloudflare/vitest-pool-workers@0.16.4` [^0.16.4] → `wrangler@4.90.1` [4.90.1] → `miniflare@4.20260508.0` [4.20260508.0]
- `node_modules/nanoid` (3.3.12, dev)
  - `vite@8.0.12` [^8.0.12] → `postcss@8.5.14` [^8.5.14] → `nanoid@3.3.12` [^3.3.11]
  - `vitest@4.1.6` [^4.1.6] → `vite@8.0.12` [^6.0.0 || ^7.0.0 || ^8.0.0] → `postcss@8.5.14` [^8.5.14] → `nanoid@3.3.12` [^3.3.11]
- `node_modules/postcss` (8.5.14, dev)
  - `vite@8.0.12` [^8.0.12] → `postcss@8.5.14` [^8.5.14]
  - `vitest@4.1.6` [^4.1.6] → `vite@8.0.12` [^6.0.0 || ^7.0.0 || ^8.0.0] → `postcss@8.5.14` [^8.5.14]
- `node_modules/sharp` (0.34.5, dev)
  - `@cloudflare/vite-plugin@1.36.4` [^1.36.4] → `miniflare@4.20260508.0` [4.20260508.0] → `sharp@0.34.5` [^0.34.5]
  - `@cloudflare/vitest-pool-workers@0.16.4` [^0.16.4] → `miniflare@4.20260508.0` [4.20260508.0] → `sharp@0.34.5` [^0.34.5]
  - `wrangler@4.90.1` [^4.90.1] → `miniflare@4.20260508.0` [4.20260508.0] → `sharp@0.34.5` [^0.34.5]
  - `@cloudflare/vite-plugin@1.36.4` [^1.36.4] → `wrangler@4.90.1` [4.90.1] → `miniflare@4.20260508.0` [4.20260508.0] → `sharp@0.34.5` [^0.34.5]
  - `@cloudflare/vitest-pool-workers@0.16.4` [^0.16.4] → `wrangler@4.90.1` [4.90.1] → `miniflare@4.20260508.0` [4.20260508.0] → `sharp@0.34.5` [^0.34.5]
- `node_modules/source-map-js` (1.2.1, dev)
  - `@tailwindcss/vite@4.3.0` [^4.3.0] → `@tailwindcss/node@4.3.0` [4.3.0] → `source-map-js@1.2.1` [^1.2.1]
  - `vite@8.0.12` [^8.0.12] → `postcss@8.5.14` [^8.5.14] → `source-map-js@1.2.1` [^1.2.1]
  - `vitest@4.1.6` [^4.1.6] → `vite@8.0.12` [^6.0.0 || ^7.0.0 || ^8.0.0] → `postcss@8.5.14` [^8.5.14] → `source-map-js@1.2.1` [^1.2.1]
- `node_modules/undici` (7.24.8, dev)
  - `@cloudflare/vite-plugin@1.36.4` [^1.36.4] → `miniflare@4.20260508.0` [4.20260508.0] → `undici@7.24.8` [7.24.8]
  - `@cloudflare/vitest-pool-workers@0.16.4` [^0.16.4] → `miniflare@4.20260508.0` [4.20260508.0] → `undici@7.24.8` [7.24.8]
  - `wrangler@4.90.1` [^4.90.1] → `miniflare@4.20260508.0` [4.20260508.0] → `undici@7.24.8` [7.24.8]
  - `@cloudflare/vite-plugin@1.36.4` [^1.36.4] → `wrangler@4.90.1` [4.90.1] → `miniflare@4.20260508.0` [4.20260508.0] → `undici@7.24.8` [7.24.8]
  - `@cloudflare/vitest-pool-workers@0.16.4` [^0.16.4] → `wrangler@4.90.1` [4.90.1] → `miniflare@4.20260508.0` [4.20260508.0] → `undici@7.24.8` [7.24.8]
- `node_modules/vite` (8.0.12, dev)
  - `vite@8.0.12` [^8.0.12]
  - `vitest@4.1.6` [^4.1.6] → `vite@8.0.12` [^6.0.0 || ^7.0.0 || ^8.0.0]
- `node_modules/vitest` (4.1.6, dev)
  - `vitest@4.1.6` [^4.1.6]
- `node_modules/wrangler` (4.90.1, dev)
  - `wrangler@4.90.1` [^4.90.1]
  - `@cloudflare/vite-plugin@1.36.4` [^1.36.4] → `wrangler@4.90.1` [4.90.1]
  - `@cloudflare/vitest-pool-workers@0.16.4` [^0.16.4] → `wrangler@4.90.1` [4.90.1]
- `node_modules/ws` (8.18.0, dev)
  - `@cloudflare/vite-plugin@1.36.4` [^1.36.4] → `ws@8.18.0` [8.18.0]
  - `@cloudflare/vite-plugin@1.36.4` [^1.36.4] → `miniflare@4.20260508.0` [4.20260508.0] → `ws@8.18.0` [8.18.0]
  - `@cloudflare/vitest-pool-workers@0.16.4` [^0.16.4] → `miniflare@4.20260508.0` [4.20260508.0] → `ws@8.18.0` [8.18.0]
  - `wrangler@4.90.1` [^4.90.1] → `miniflare@4.20260508.0` [4.20260508.0] → `ws@8.18.0` [8.18.0]
  - `@cloudflare/vite-plugin@1.36.4` [^1.36.4] → `wrangler@4.90.1` [4.90.1] → `miniflare@4.20260508.0` [4.20260508.0] → `ws@8.18.0` [8.18.0]
  - `@cloudflare/vitest-pool-workers@0.16.4` [^0.16.4] → `wrangler@4.90.1` [4.90.1] → `miniflare@4.20260508.0` [4.20260508.0] → `ws@8.18.0` [8.18.0]
- `node_modules/@cloudflare/vitest-pool-workers/node_modules/zod` (3.25.76, dev)
  - `@cloudflare/vitest-pool-workers@0.16.4` [^0.16.4] → `zod@3.25.76` [^3.25.76]
- `node_modules/zod` (4.4.3, runtime)
  - `zod@4.4.3` [^4.4.3]

### Static application and tooling reachability

- Hono 4.12.18 is a production direct dependency. `src/worker/index.ts:1,50–51` constructs Hono and registers wildcard request services; `src/worker/routes/hono.ts:1–2` imports factory middleware. `src/worker/index.ts:235–240,337` uses query parsing; `src/worker/routes/authLogin.ts:105,129` uses parseBody for auth/setup form input. Router/wildcard middleware/query/form advisory surfaces warrant direct regression priority. No proof of affected Hono router selection or crafted request bypass; selected files do not establish use of every CORS/JWT/JSX/SSG/Windows/AWS adapter function. React SSR is not evidence of Hono JSX use. Preserve Git route precedence, error policy and auth/RBAC.
- Zod 4.4.3 is production direct. `src/worker/routes/requestSchemas.ts:1,179,449–455` imports Zod, declares arrays including storage deletion keys min(1).max(200). `src/worker/routes/adminStorage.ts:1114–1121` same-origin guard then schema validation; authLogin.ts:100–130,439,538 uses safeParse; adminStorage.ts:351,524,733 likewise. Constrained collection advisory is relevant to input validation; no oversized input attack attempted and no claim that existing max check prevents the library defect. Nested dev Zod 3.25.76 is distinct.
- `vite.config.ts:3–6,14` directly imports Cloudflare plugin, Tailwind and Vite; `vitest.config.ts:2,6,18–19` imports pool workers and Vitest. Build/dev/test tools consume transitive esbuild, postcss, nanoid, source-map-js, miniflare, sharp, undici and ws via lock chains. Windows-specific/dev-server flaws are not shown reachable on Ubuntu CI or deployed Worker; maintain isolated loopback/trusted source input. Dev-only does not mean risk-free (build/test/deploy tooling executes).
- `scripts/cf-auto-deploy.mjs:479–486` invokes Wrangler for deployment path, not run here. Drizzle-kit CLI is used by package.json db:generate:\* scripts, older loader is not a runtime direct dependency. No remote configuration or public dev server exposure verified. Complete bundled transitive call graph and dynamic security tests remain unverified; P06/P07 for runtime qualification, P03 for compatibility acceptance.

### P03 concrete candidate allowlist — proposed, NOT applied

Independent exact-version npm registry metadata confirmed existence and candidate ranges. Same major and compatible declared range/peers are preconditions, not evidence of successful installation, behavior or post-upgrade audit. Use exact versions in a disposable runner; no global npm update or audit fix. Prefer scoped lock changes, no unapproved overrides.

| Direct package | Locked  | Candidate                                                                    | Evidence / rationale                                                                                                                         |
| -------------- | ------- | ---------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| hono           | 4.12.18 | 4.13.16                                                                      | [registry](https://registry.npmjs.org/hono/4.13.16); Node >=16.9; within ^4.12.18; above all observed affected Hono ranges                   |
| zod            | 4.4.3   | 4.6.6                                                                        | [registry](https://registry.npmjs.org/zod/4.6.6); within ^4.4.3; production copy only                                                        |
| vite           | 8.0.12  | 8.1.6                                                                        | [registry](https://registry.npmjs.org/vite/8.1.6); Node ^20.19 or >=22.12; current Vite plugin, React plugin and Tailwind peers accept 8.x   |
| vitest         | 4.1.6   | 4.1.12                                                                       | [registry](https://registry.npmjs.org/vitest/4.1.12); Node 22 supported; pool peers ^4.1.0; mocker and same-version Vitest companions 4.1.12 |
| tsx            | 4.21.0  | 4.23.15 (conditional, only if required for reviewed safe esbuild resolution) | [registry](https://registry.npmjs.org/tsx/4.23.15); Node >=18; esbuild ~0.28.0, within ^4.7.0; cannot resolve exact Cloudflare 0.27.3 pins   |

Transitive candidate targets: [@vitest/mocker 4.1.12](https://registry.npmjs.org/@vitest%2Fmocker/4.1.12) via Vitest exact matching companions; [postcss 8.5.23](https://registry.npmjs.org/postcss/8.5.23) within Vite ^8.5.17, [nanoid 3.3.18](https://registry.npmjs.org/nanoid/3.3.18) within postcss ^3.3.16, [source-map-js 1.2.2](https://registry.npmjs.org/source-map-js/1.2.2) within postcss and Tailwind ^1.2.1. Vite candidate depends on rolldown ~1.1.5, picomatch ^4.0.5, tinyglobby ^0.2.17 and lightningcss ^1.32.0; lock closure must be reviewed, exact actual transitive versions and new platform packages cannot be asserted before resolution. Scope any necessary dependency closure only, reject unrelated changes, compare resolved integrity, review Node/peer compatibility, no source modifications. Candidate esbuild 0.28.1 (Node >=18) only when naturally resolved by an approved parent range; no override of pinned parents. Do not call a lockfile fully safe until fresh audits.

### Deferred / incompatible groups (no automatic downgrade or migration)

- Cloudflare: exact wrangler 4.90.1, miniflare 4.20260508.0, esbuild 0.27.3, ws 8.18.0, undici 7.24.8, sharp ^0.34.5 tied across plugin/pool/CLI. Patched registry versions exist: [esbuild 0.28.1](https://registry.npmjs.org/esbuild/0.28.1), [sharp 0.35.5](https://registry.npmjs.org/sharp/0.35.5) (0.35.5-rc.1 remains affected in audit package range), [undici 7.30.1](https://registry.npmjs.org/undici/7.30.1), [ws 8.21.0](https://registry.npmjs.org/ws/8.21.0); these do not satisfy all current parent pins. Registry latest observed: plugin 1.70.2 pins wrangler 4.168.0, miniflare 5.20261123.1-beta, ws 8.22.0; wrangler 4.169.1 uses miniflare 5.20261127.1-beta/workerd 1.20261127.1 and undici 7.30.2/esbuild 0.28.2; pool 0.23.0 is deprecated (renamed @cloudflare/vitest-plugin), pins zod 4.4.3 and wrangler 4.124.0/miniflare 5.20260815.0-alpha. Not a demonstrated compatible unified set. npm suggests pool downgrade to 0.12.21 flagged isSemVerMajor. Reject downgrade, pre-release runtime migration or override of exact pins without separate compatibility audit/scope. Keep dev nested zod finding open.
- Drizzle Kit: 0.31.10 -> @esbuild-kit/esm-loader -> core-utils -> esbuild 0.18.20 (~0.18.20). Registry latest 0.31.11 retains loader ^2.5.5; npm suggests 0.18.1 (isSemVerMajor), rejected. No safe in-range removal demonstrated; do not override esbuild across 0.x incompatible range. Schema/migration generation compatibility must be separately established.
- P03 can address safe direct group and declared transitive closure; no blanket promise of full zero findings. If safe group resolution changes Cloudflare/Drizzle root versions, tests, runtime files, or requires unapproved major/minor-zero override, STOP. Residual dev findings need separate scoped investigation. Goal runtime 0 high/critical and reduce full findings, not a fabricated count forecast.

### P03 proposed exact write scope and gates

Only package.json, package-lock.json, notes/16-P03-DEPENDENCY-REMEDIATION.md, notes/10-PRODUCTION-PHASE-ROADMAP.md, notes/11-PRODUCTION-PHASE-EXECUTION-LOG.md, notes/13-PRODUCTION-ACTUAL-STATUS.md, .github/workflows/baseline-qa-01.yml. User approval required. Start from final P02 evidence descendant (verify actual SHA/tree); preserve P01 runtime source and tests. Candidate versions above only; exact transitive closure reviewed in isolated preparation, fresh full/runtime audits, npm ci/peer integrity, format/typecheck/build, 85 test files and synthetic fixture, 500 prior assertions reconciled, credential-free dry run, one qualified derived tree and connector parity before publication. If dependency update changes generated type contract or requires source patch, STOP. Avoid formatting outside P03 scope: new P02/P01 evidence notes may need formatting before global format acceptance; report actual blockers and seek explicit formatting allowlist rather than touching outside scope. CF-02 still BLOCKED, QA-F03 stays OPEN until verified remediation and residual disposition. No main merge/deploy.

### P02 post-audit disposition

Audit deliverable completed from fresh two audit reports plus independent reconstruction and selected static/registry evidence. Runner wrapper failure remains recorded (P02-R01); the full npm explain/registry collection steps did not complete in CI, and no extra run was triggered. P03 planning may proceed only with separate approval of narrow scope and acceptance of this substitution. Application production readiness NO-GO. The audit-only workflow replaces the current candidate workflow path; P01 qualified workflow preserved at its immutable commit, not rerun. All other repository paths read-only.
