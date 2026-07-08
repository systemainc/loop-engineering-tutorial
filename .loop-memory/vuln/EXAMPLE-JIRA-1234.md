# Vulnerability loop record — JIRA-1234

Worked example showing the full lifecycle of one ticket through the loop.
Real records are created and appended to automatically by the four skills
in `.claude/skills/`; this file is a reference so you can see the expected
shape before running anything for real.

## Triage

- **CVE(s):** CVE-2024-XXXXX
- **CVSS score:** 7.5 (High) — source: Snyk advisory
- **Package:** example-http-lib, npm
- **Current version (resolved):** 2.3.1
- **Patched version:** 2.3.6
- **Bump type:** patch
- **Reachability:** reachable — imported directly in `src/api/client.ts`
- **Importing modules:** src/api/client.ts, src/api/retry.ts
- **Open questions:** none

## Plan

- **Version bump:** example-http-lib 2.3.1 → 2.3.6 (patch)
- **Files touched:** package.json, package-lock.json
- **Breaking-change check:** changelog reviewed for 2.3.2–2.3.6, no breaking
  changes or removed APIs affecting `src/api/client.ts` or `src/api/retry.ts`
- **Rollback note:** revert package.json/package-lock.json to the previous
  commit and re-run `npm install`
- **requires_human_review:** false (patch bump, within allowed scope)

## Implementation

Bumped example-http-lib from 2.3.1 to 2.3.6 in package.json, regenerated
package-lock.json via `npm install`. No source changes required — the patch
release doesn't touch any API surface this repo uses. Full local test suite
passed (312/312).

## Verification: PASS

- Unit + integration suite: green (312/312)
- Snyk re-scan: CVE-2024-XXXXX no longer reported
- License scan: pass, no new dependency introduced
- Diff footprint: package.json, package-lock.json — within allowed_paths
- PR opened: #482, linked to JIRA-1234

## Decision

Closed. Attempt 1 of 3. No escalation required.
