# Triage record schema

Every triage record appended to `.loop-memory/vuln/<ticket-id>.md` under
`## Triage` must include these fields, in this order. This file is read by
the `triage-vuln-ticket` skill so every run produces the same shape of
output regardless of which ticket it's processing.

- **CVE(s):** comma-separated CVE identifiers
- **CVSS score:** numeric, plus source (NVD / vendor advisory / Snyk)
- **Package:** name + ecosystem (npm, pip, NuGet, Maven, etc.)
- **Current version (resolved):** exact version pinned in the lockfile today
- **Patched version:** minimum version that resolves the CVE per the advisory
- **Bump type:** patch | minor | major
- **Reachability:** reachable | transitive-only | unknown — with a
  one-sentence justification citing the specific import path
- **Importing modules:** file paths that import the affected package,
  from the dependency graph
- **Open questions:** anything triage could not establish with certainty

If any required field cannot be established, do not fabricate a value —
write `UNKNOWN` and flag the ticket per the skill's stop condition instead
of guessing.
