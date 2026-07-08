Loop Engineering Beyond the Weather Alert: A Real Enterprise Use Case (Part 1 of 2)

Most of what I've read about "loop engineering" this year — and there's been a lot — gets demonstrated the same way: someone sets up an agent to check the weather and add an umbrella reminder to their calendar, or triage their personal inbox, or restock a grocery list. Cute, easy to follow, and completely disconnected from what it actually takes to run one of these things somewhere that has compliance obligations, a security team, and a board asking hard questions.

So I want to work through a different kind of example — one drawn from the world a lot of us actually operate in: enterprise software with real users, real audits, and a PE or VC cap table watching the risk column. Specifically: using a loop to automate critical vulnerability remediation against a tightening SLA. It's a good test case precisely because it's unglamorous, high-stakes, and exactly the kind of recurring operational grind that "just write a better prompt" never actually solves.

**What to expect from these two posts:** a step-by-step blueprint for standing up an agentic loop that takes a vulnerability from "ticket just landed in Jira" to "tested, verified, PR opened" — with no human-in-the-loop interference at any intermediate step. The system triages, plans, implements, tests, and documents itself end to end; the only mandatory human checkpoint is the final PR review before anything merges (plus the escalation paths for the cases the loop itself decides it shouldn't handle alone). Part 1 covers the architecture and the loop contract that makes unattended operation safe to reason about. Part 2 gives you the exact prompts, skill definitions, and scheduling config for each stage, so you can adapt the pattern to your own stack. Every file below is also up as a working repo: [github.com/systemainc/loop-engineering-tutorial](https://github.com/systemainc/loop-engineering-tutorial).

**Setting the scene**

Picture the conversation a lot of boards have been having lately. Anthropic's announcement of Mythos 5 — a frontier model built specifically for finding and fixing software vulnerabilities, capable enough that the US government initially restricted its release to a small set of vetted partners — made the rounds fast. Private equity and venture investors read it the way security teams did: if a model is that good at finding exploitable vulnerabilities, the timeline for "how fast can an attacker find what you haven't patched yet" just compressed for everyone. For a lot of portfolio companies, that turned into a very specific ask landing on engineering's desk: cut the SLA for remediating critical vulnerabilities, substantially, starting now.

On paper that's one number changing in a policy doc. In practice, it's the kind of constraint that forces a team to get genuinely creative about how remediation happens in the first place — which is exactly the situation loop engineering is suited for, and exactly the kind of situation the weather-alert demos never touch.

**The shape of the problem**

Here's a scenario that's become common across mid-market and enterprise SaaS companies this year, and it's worth walking through in some detail because the specifics are where the interesting design decisions live.

InfoSec does the obviously right thing: they stand up continuous scanning with Snyk across every repo, and every finding above a severity threshold auto-creates a Jira ticket with the CVE, the affected package, and Snyk's suggested fix version. That part scales fine — scanning is cheap, and it's the same regardless of whether ten tickets or ten thousand come out the other end.

What doesn't scale is everything after the ticket exists. A critical finding means: an engineer reads the ticket, confirms the affected version is actually reachable in the code (not just present in a lockfile), checks whether the fix is a patch, minor, or major bump, does the bump, runs the test suite, fixes whatever the bump broke, opens a PR, waits on CI, and merges. Multiply that by the ticket volume a modern scanner produces across a real microservices estate, compress the deadline, and you get a queue that no amount of individual heroics clears in time. It's not a skill problem. It's an hours problem, and the SLA math doesn't care about that distinction.

The instinctive first move, in most orgs, is to throw AI at it the obvious way: have an engineer paste each Jira ticket into a coding assistant, ask it to fix the vulnerability, review the diff, ship it. That genuinely helps — for a while. It runs into the same wall every time: a human still has to be in the loop for every single ticket, reading every output, deciding whether it's safe to ship. The bottleneck hasn't moved, it's just gotten faster per unit. The queue keeps growing because the real constraint was never typing speed — it was review and judgment, exercised one ticket at a time, by one person.

That's the exact seam where prompt engineering stops being enough, and where a different discipline — one that's been generating a lot of noise in AI circles this year, mostly via those weather-alert demos — actually earns its keep: loop engineering.

**What loop engineering actually is (and isn't)**

If you've been on tech Twitter/X in the past few months, you've probably seen some version of this exchange. Peter Steinberger put it bluntly: "You shouldn't be prompting coding agents anymore. You should be designing loops that prompt your agents." Boris Cherny, who leads Claude Code at Anthropic, said something close to the same thing: "I don't prompt Claude anymore. I have loops running that prompt Claude and figure out what to do. My job is to write loops." Addy Osmani has written some of the clearest breakdowns of what's actually changed, and I'm borrowing his framing here because it maps cleanly onto the enterprise case, not just the personal-automation one.

The distinction, stripped of hype:

Prompt engineering assumes a human is present at every iteration. You write the prompt, you read the output, you judge it, you refine and re-run if needed. That loop — write, read, judge — lives in a person's head, one instance at a time. It's how the umbrella-reminder demos work, and it's genuinely fine for that, because the stakes of a wrong umbrella reminder are zero.

Loop engineering is what you build when that assumption breaks — when you have too much volume, no human available to babysit each instance, and a hard deadline that doesn't move for anyone's calendar. You stop being the thing that prompts the agent and start designing the *system* that prompts it: something that finds the work, does it, checks its own work with a skeptical second opinion, writes down what happened, and decides on its own whether to ship, retry, or hand off to a person.

Concretely, a loop needs a small number of pieces working together:

1. **A trigger/automation** — something that finds work without a human going and looking for it (here: the Jira ticket itself, on a schedule)
2. **Isolation** — a place each unit of work runs without stepping on other work in flight (a git worktree per ticket, so three vulnerability fixes in parallel don't collide)
3. **Skills** — written-down project knowledge so the agent doesn't reinvent or misremember conventions every single run
4. **Connectors** — the agent's hands into the actual tools: Jira, GitHub, Snyk, CI
5. **A maker/checker split** — one agent (or model call) proposes the fix, a *different* one, with different instructions and a mandate to be skeptical, verifies it
6. **Memory of record** — a durable, outside-the-conversation record of what was tried, what passed, what's still open, so the next run doesn't start from zero

None of these pieces are exotic on their own. What changes in the enterprise version — compared to the weather alert — is that every one of them now has to hold up under an audit, a bad actor's incentive to probe it, and a compliance deadline that doesn't forgive a quiet failure.

**Designing the loop**

Map the vulnerability-remediation workflow onto five stages: intake from the Jira ticket, planning, implementation, testing/validation + PR + CI, and scheduling to run continuously. Before writing a single prompt, the discipline that actually matters is writing down the contract the whole loop has to honor — its goal, its scope, what "done" means, and where it's required to stop and hand off to a human. This is the piece I'd argue matters more than any individual prompt, so it's worth showing in full. It lives as a single file, checked into the repo at `.loop/loop-contract.yaml`:

```yaml
loop: critical-vuln-remediation
goal: >
  Close every Snyk-sourced Jira ticket labeled "critical" or "high"
  within the tightened SLA window, ending in either a merged, CI-green PR
  or a documented human escalation. No ticket may age past SLA silently.

trigger:
  type: automation
  primary: jira-webhook (new ticket labeled security/snyk)
  backstop: scheduled sweep every 30 min (catches anything the webhook missed)

scope:
  allowed_paths:
    - "package.json" / "package-lock.json"
    - "requirements*.txt" / "poetry.lock"
    - "**/*.csproj", "**/*.sln" (pinned package versions only)
  disallowed_paths:
    - "infra/**"
    - "**/migrations/**"
    - ".github/workflows/**"
    - anything under "**/secrets/**" or "**/*.pem"
  allowed_actions:
    - dependency_version_bump
    - lockfile_regeneration
    - minimal non-breaking config patch required by the new version
  disallowed_actions:
    - schema_change
    - introducing a new third-party dependency
    - license change to anything copyleft (AGPL/GPL) without legal sign-off
    - any change touching auth, crypto, or payment modules without human review

verifier:
  role: separate agent, separate context window from the implementer
  checks:
    - full unit + integration test suite passes
    - Snyk re-scan comes back clean for the CVE in question
    - license scan passes
    - no breaking public API change (contract diff against previous version)
    - diff footprint stays within declared scope
    - if the bump is major semver, verifier must confirm changelog reviewed for breaking changes

state:
  store: .loop-memory/vuln/<ticket-id>.md (committed to repo) + Jira comment thread
  fields: [triage_summary, plan, attempts, diffs_tried, verifier_notes, decision]

stop_condition:
  success: verifier passes all checks AND PR merged AND Jira ticket closed
  escalate_to_human_if:
    - attempts >= 3 without a passing verifier run
    - CVSS >= 9.0 (always escalate regardless of attempt count)
    - verifier flags a breaking change
    - fix requires touching a disallowed path

budget:
  max_attempts_per_ticket: 3
  max_wallclock_per_ticket: 4h
  max_token_spend_per_ticket: [set a ceiling for your own environment — track this, see Part 2]

escalation:
  notify: "#appsec-triage" Slack channel + on-call security engineer
  sla_breach_alert: true (fires before the deadline, not after)
```

**Where this actually goes, and who reads it:** `.loop/loop-contract.yaml` sits in the repo next to your CI config, not in some agent's memory. It does two jobs. First, every stage's skill (Part 2 walks through all five, one per file) loads it as context before doing anything, so the model is reasoning against one shared source of truth instead of five slightly different restatements of the same rules scattered across prompts. Second — and this is the part that's easy to skip — the orchestration layer that actually drives the automation should parse this same file and enforce the scope and budget rules in code, not just hope the model honors them: reject a diff that touches a disallowed path, kill a run that's burned through its attempt budget, block anything past a CVSS threshold from proceeding without a human sign-off. The model reading the contract is the first check. Code enforcing it independently, outside the model's control, is the one that actually holds.

I'm showing this before any prompt because it's the part that actually answers "what stops this from going off the rails." A prompt tells the model what to try. This contract tells the *system* what it's allowed to try, what counts as success, and — critically — when to stop trying and hand the problem to a person instead. Every guardrail that matters here (no auth changes, no new dependencies, no silent SLA misses, no infinite retries burning tokens) lives in this contract, not buried in prose inside a single prompt.

**Where Part 2 picks up**

In the next post I'll walk through the actual skills and prompts for each of the five stages — the exact triage instructions for the intake agent, the planner/implementer/verifier split, the PR and CI wiring, the scheduling config that keeps this running unattended, and the memory-of-record format that lets a ticket picked up on Tuesday resume cleanly on Wednesday. I'll give the exact file path for every piece, so you can map this straight onto your own repo.

I'll also get into the question I suspect some of you are already forming: is this meaningfully different from just writing a really good, well-structured prompt with context and guardrails baked in? Or is "loop engineering" mostly a new name for a discipline good engineers were already practicing — with a real risk of just burning more tokens for marginal gain? I have a point of view, but I'd rather lay out the case both ways and let you push back in the comments.

Part 2: prompts, guardrails, and the uncomfortable questions →

Repo with all of it, ready to adapt: [github.com/systemainc/loop-engineering-tutorial](https://github.com/systemainc/loop-engineering-tutorial)

#AIEngineering #LoopEngineering #AppSec #DevSecOps #PromptEngineering #AI
