---
name: plan-vuln-fix
description: Use after triage is complete for a vulnerability ticket. Produces
  a remediation plan against the loop's declared scope and escalation rules.
---

Read `.loop-memory/vuln/<ticket-id>.md`. Using the triage findings and the
constraints in `.loop/loop-contract.yaml`, produce a remediation plan.

Your plan must state:
- The exact version bump proposed, and whether it is patch/minor/major
- Every file your fix will touch (must fall within .loop/loop-contract.yaml's
  allowed_paths — if it doesn't, stop and escalate, do not proceed)
- What could break: check the package's changelog/release notes between
  current and target version for any breaking changes, deprecations, or
  removed APIs that the app's reachable code paths use
- A rollback note: what a human would need to revert if this fix is bad

If the bump is major semver, or touches anything the contract lists under
disallowed_actions, do not proceed to implementation. Write the plan, mark
it `requires_human_review: true`, and stop.

Append the plan to `.loop-memory/vuln/<ticket-id>.md` under `## Plan`.
