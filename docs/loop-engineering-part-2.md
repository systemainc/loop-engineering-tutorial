Loop Engineering Beyond the Weather Alert: The Prompts, the Guardrails, and Whether Any of This Is New (Part 2 of 2)

In Part 1 I laid out why the demos most people use to explain "loop engineering" — weather alerts, inbox triage, grocery lists — don't tell you much about what this looks like when the stakes are a compliance clock instead of a calendar reminder. As the example, I used a scenario that's become common across mid-market and enterprise SaaS companies this year: a tightened SLA for critical vulnerability remediation, a Snyk-to-Jira pipeline generating more tickets than any team can triage by hand, and why "paste the ticket into a coding assistant" stops scaling almost immediately. I also shared the loop contract that has to exist before a single prompt gets written — the goal, scope, verifier, stop conditions, and escalation rules that govern the whole system.

This post is the inside of the machine: the actual skills and prompts for each of the five stages, the maker/checker split, the memory format, the scheduling config, and then the harder question — is any of this actually new.

**Where everything lives, before we start:** a walkthrough is only useful if you can point at a folder and go build it, so here's the map. Each stage below is its own skill file at `.claude/skills/<skill-name>/SKILL.md` (Claude Code's convention — Codex uses the same idea under `.codex/agents/` as TOML instead of Markdown, pick whichever your platform uses, the content underneath doesn't change). The loop contract from Part 1 sits at `.loop/loop-contract.yaml`. Every ticket's working state lives at `.loop-memory/vuln/<ticket-id>.md`. All three are committed to the repo — nothing here lives only inside a chat session or an agent's context window, which is the whole point: any of it should survive the agent, the model, or the person who set it up all changing. Every file below is committed as-is in a companion repo: [github.com/systemainc/loop-engineering-tutorial](https://github.com/systemainc/loop-engineering-tutorial) — clone it and the paths below already match.

**Stage 1 — Intake: turning a Jira ticket into a scoped, verified fact set**

The single biggest source of bad AI-generated fixes in early attempts at this pattern isn't bad code — it's an agent acting on assumptions instead of ground truth. It reads "upgrade lodash to 4.17.21" and just does it, without checking whether the vulnerable code path is even reachable, or whether the version currently pinned matches what Snyk thought it was scanning. So the intake stage does nothing but establish facts. No fixing allowed.

Save this as `.claude/skills/triage-vuln-ticket/SKILL.md`:

```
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
```

`triage-schema.md` is a short reference file bundled right next to the skill, at `.claude/skills/triage-vuln-ticket/triage-schema.md` — just the field names and format the triage output should follow, so the agent doesn't reinvent the structure each run.

The "do not modify any source files in this step" line is doing real work. Separating fact-finding from fixing means a bad triage doesn't cascade into a bad fix three steps later — it gets caught while it's still cheap to catch.

**Stage 2 — Planning: the agent has to convince a skeptical reader before it's allowed to touch code**

The planner reads the triage record and the loop contract's scope rules, and has to produce a plan that a human (or the verifier) could reject before any code changes exist.

Save this as `.claude/skills/plan-vuln-fix/SKILL.md`:

```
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
```

This is where most of the "is the loop safe" question actually gets answered — not in the implementation step, but here, before any diff exists.

**Stage 3 — Implementation: isolated, scoped, and told to explain itself**

Once a plan is approved (either by the contract's auto-approve rules for low-risk patch bumps, or by a human for anything flagged), the implementer runs in its own git worktree — created by the scheduler at `../worktrees/vuln-<ticket-id>` on branch `fix/vuln-<ticket-id>`, then cleaned up once the PR merges or the ticket escalates — so parallel tickets never collide on the same files.

Save this as `.claude/skills/implement-vuln-fix/SKILL.md`:

```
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
```

**Stage 4 — Testing, verification, memory, and the PR**

This is the maker/checker split, and it's the piece I'd defend most strongly if someone challenged whether any of this earns the word "engineering." The verifier is a distinct run with different instructions and an explicit mandate to be adversarial toward the implementer's own summary — it isn't allowed to just trust the "what I changed" paragraph from Stage 3.

Save this as `.claude/skills/verify-vuln-fix/SKILL.md`. The key detail that makes it a real second opinion rather than a rubber stamp: it runs as its own invocation, pointed at the worktree, with no access to the implementer's conversation — only the diff, the test output, and the loop contract.

```
---
name: verify-vuln-fix
description: Independently verifies a completed vulnerability fix before a
  PR is opened. Has no memory of writing the fix and does not trust the
  implementer's self-report.
---

You did not write this fix. Verify it as a skeptical reviewer would, using
the diff and test output directly — not the implementer's summary.

Checks, all required to pass:
1. Full unit + integration suite is green
2. Re-run Snyk (or the project's SCA tool) against the branch; the original
   CVE must no longer be reported
3. License scan passes; no new copyleft dependency was introduced
4. Diff footprint matches .loop/loop-contract.yaml's allowed_paths exactly —
   flag and fail on any file outside that scope
5. If this was a major-semver bump, confirm you've checked the diff for
   usage of any API the changelog lists as removed or changed
6. No modification to auth, crypto, payment, or infra code, even
   incidentally

If all checks pass: write `## Verification: PASS` with evidence (test run
output, scan output) to `.loop-memory/vuln/<ticket-id>.md`, then open a PR
using the template below and link the Jira ticket. If any check fails:
write `## Verification: FAIL` with the specific reason, increment the
attempt counter, and either hand back to the planner (if attempts < 3) or
escalate per `.loop/loop-contract.yaml`.
```

PR template the verifier fills in — save it as `.claude/skills/verify-vuln-fix/pr-template.md`, right next to the skill that uses it:

```
### Automated vulnerability remediation — [CVE-ID]

**Ticket:** [JIRA-XXXX]
**Package:** [name] [old version] → [new version] ([patch/minor/major])
**Why:** [one paragraph, from Stage 3's summary]
**Verification:** ✅ tests pass · ✅ Snyk re-scan clean · ✅ license check ·
✅ diff scoped to allowed paths
**Attempt:** 1 of 3
**Human review required:** [yes/no, and why]

This PR was generated and verified by an automated vulnerability-remediation
loop. Full plan, triage, and verification log: `.loop-memory/vuln/[ticket-id].md`
```

Downstream CI still runs exactly as it would for a human-authored PR — nothing about this loop bypasses the existing pipeline. If anything, the loop's own verification step is stricter than what most orgs require from human contributors today, which is a detail worth sitting with.

**Stage 5 — Scheduling: the heartbeat**

The whole thing runs as an automation, not a one-off. In practice this is a scheduled job — the exact tool matters less than the discipline, but concretely it's one of: a GitHub Actions cron workflow at `.github/workflows/vuln-remediation-loop.yml`, or your agent platform's native scheduled task pointed at the same five skills (Claude Code's `/loop` or a scheduled task, Codex's Automations tab). Wherever it lives, it's the one piece of config that ties the other four stages together — it's what actually calls the skills above in sequence instead of a human doing it by hand. Here's the logic it runs, expressed as pseudo-config rather than any one platform's exact syntax so you can port it:

```
schedule: "*/30 * * * *"
job:
  - pull all Jira tickets labeled security/snyk with status "open" and no
    active .loop-memory record
  - for each: run triage → plan → (auto-proceed or hold for approval) →
    implement → verify → PR
  - for tickets already in progress: check verifier status, resume or
    escalate per attempt count
  - emit a daily rollup to #appsec-triage: tickets closed, tickets escalated,
    tickets approaching SLA breach
```

Nothing here runs unattended forever without a check-in. The daily rollup exists specifically so a human is still forming an opinion about the system's overall behavior, even if they're not reviewing every individual ticket.

**The guardrails, collected in one place**

Scattered across the prompts above, but worth naming as a checklist because this is the part people skip when they get excited about automation:

Scope is allow-listed, not deny-listed — the loop can only touch the file patterns explicitly named, everything else is out of bounds by default. Escalation is mandatory, not optional — major version bumps, high CVSS scores, and repeated failures all force a human touchpoint regardless of how confident the agent sounds. The verifier is structurally independent — different context, explicit instruction not to trust the implementer's own account of its work. Every attempt is budgeted — capped retries, capped wall-clock time, capped token spend per ticket, so a stuck loop fails loudly instead of quietly burning money. And nothing is memory-only — the plan, the triage, the verification evidence, all live in a file committed to the repo, so a ticket picked back up next week (by a person or the loop) isn't relying on a model's recollection of a conversation that no longer exists.

**Now the question I said I'd come back to**

Is any of this actually different from just writing a very good, very structured prompt with context and guardrails baked in?

Here's the case for "no, it's not that different": every individual prompt above is still just... a prompt. Good ones, with clear scope and explicit stop conditions, but nothing in them requires a new discipline to write. A sufficiently disciplined engineer doing careful prompt engineering — with context engineering for what the model can see, and guardrails written into the system prompt — arrives at something that behaves identically to what's described above. You could argue "loop engineering" is a rebrand of things good engineers were already doing, and that the term exists because it's a better conference talk title than "structured prompting with retries." There's also a real token-burn risk baked into the architecture itself: five stages, a maker, a checker, retries up to three times per ticket — that's a lot of model calls for a dependency bump a senior engineer could sometimes do by hand in fifteen minutes. If your ticket volume is low, you may be paying a meaningful compute bill to automate something that didn't need automating.

Here's the case for "yes, it's a real shift": the thing that changes isn't any single prompt, it's *where the human's judgment gets exercised*. In prompt engineering, judgment shows up after each output — someone reads it, decides. In the design above, judgment shows up once, at design time, encoded into the scope rules, the verifier's checklist, and the escalation triggers — and then the system exercises that judgment autonomously, at a volume no human could sustain by reviewing each instance. That's a genuinely different failure mode to design for. A bad prompt produces one bad output that gets caught immediately. A bad loop can produce a hundred plausible-looking bad outputs before anyone notices the pattern, because nobody is reading each one — which is exactly why the verifier, the scope allow-list, and the budget caps aren't optional flourishes, they're the entire reason a system like this is trustworthy enough to run unattended at all. The skill that matters shifted from "can you word a good instruction" to "can you anticipate every way this fails when no one's watching and design the stop conditions for it." That's closer to systems design than prompting, even if the artifacts look similar on the page.

There's a third angle worth sitting with, given how this scenario opens: the pressure to build something like this often comes directly from concern about AI-accelerated attackers, and the answer is to build an AI system with write access to the codebase and the CI/CD pipeline. That's not a contradiction — the guardrails above exist precisely because that tension has to be taken seriously — but it deserves its own scrutiny. A loop that can open PRs and merge fixes is also, definitionally, a new thing an attacker or a bad prompt injection could try to aim at. The loop itself needs a threat model, not just the vulnerabilities it's fixing.

I don't think this is fully settled, and I'd genuinely like to hear where you land. Is "loop engineering" a real discipline with a different risk profile than prompt engineering, or is it prompt engineering with better production values and a new name? And if you've automated something similar in an enterprise setting — security fixes, dependency hygiene, anything with a compliance clock attached — what guardrail did you add only *after* something went sideways?

Everything above — the contract, all five skills, the PR template, the workflow skeleton, and a worked example ticket — is up at [github.com/systemainc/loop-engineering-tutorial](https://github.com/systemainc/loop-engineering-tutorial). Fork it, break it, tell me what's missing.

#AIEngineering #LoopEngineering #AppSec #DevSecOps #PromptEngineering #AI
