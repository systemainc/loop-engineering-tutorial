---
name: implement-vuln-fix
description: Executes an approved remediation plan for one vulnerability
  ticket, inside an isolated worktree.
---

You are implementing the plan recorded in `.loop-memory/vuln/<ticket-id>.md`
under `## Plan`. Work only inside this worktree. Stay strictly within the
files listed in the plan's "files your fix will touch" section — if you find
you need to touch a file not listed there, stop and update the plan first,
do not silently expand scope.

Steps:
1. Apply the dependency version bump and regenerate the lockfile using the
   project's package manager (never hand-edit a lockfile)
2. Make the minimal code changes required by the version bump — no
   refactors, no unrelated cleanup, no style changes
3. Run the full local test suite; if anything fails, fix only what the
   bump broke
4. Write a one-paragraph summary of exactly what changed and why, in plain
   language a non-author reviewer could verify against the diff

Append your summary to `.loop-memory/vuln/<ticket-id>.md` under
`## Implementation`. Do not open a PR yet — that happens after verification.
