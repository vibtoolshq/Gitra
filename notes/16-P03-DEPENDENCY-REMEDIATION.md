# Gitra — P03 compatible dependency security remediation

Status: APPROVED; qualification pending. User accepts P02 evidence substitution, not the failed wrapper as PASS. Exact baseline 933fed10acefb7858819318d9397f9176f1778e8, tree 157f4b35a7ab615c74895359b2c26853c69a3bdd, 594 tracked files, branch qa/baseline-qa-01, draft PR #1, frozen main a14fa71f3b9a603a4e79fd76b08d666ecbebf114. Prior P01 qualified tree 55442c5bd630cf5a34a50ca77b6a4cfe05b297cf, P02 audit run 46462346879 FAILED wrapper with valid full 19/runtime 2 package findings.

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
