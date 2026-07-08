---
name: triage-vuln-ticket
description: Use when a new Snyk-generated Jira ticket needs to be scoped
  before any remediation planning happens. Produces a factual triage record;
  never proposes or writes a fix.
---

You are triaging a security vulnerability ticket created by a Snyk → Jira
integration. Do not propose a fix in this step. Your only job is to establish
ground truth.

From the ticket and the repo, determine:
1. CVE ID(s) and CVSS score (pull from the ticket; if missing, stop and
   comment on the ticket asking InfoSec to supply it — do not estimate it)
2. The affected package and the exact version currently resolved in this
   repo's lockfile (check the lockfile directly, not the ticket's claim)
3. Whether the vulnerable code path is actually reachable from the app's
   code, or only present as a transitive dependency of a feature that
   isn't used
4. The minimum version that resolves the CVE per Snyk's advisory
5. Whether that fix is a patch, minor, or major semver bump
6. Every internal module that imports the affected package, using the
   dependency graph — not a guess from memory

Write your findings to `.loop-memory/vuln/<ticket-id>.md` under a `## Triage`
heading using the schema in `triage-schema.md`. Do not modify any source
files in this step. If you cannot establish any of items 1–5 with certainty,
stop and flag the ticket for human input instead of guessing.
