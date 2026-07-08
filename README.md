# Loop Engineering Tutorial: Agentic Vulnerability Remediation

Companion repo to a two-part LinkedIn series on loop engineering, walking
through a real enterprise use case instead of the usual weather-alert demo:
using an autonomous agent loop to remediate critical security vulnerabilities
against a tightened SLA, with a human reviewing only the final PR.

- [Part 1 — architecture and the loop contract](docs/loop-engineering-part-1.md)
- [Part 2 — the prompts, guardrails, and whether any of this is new](docs/loop-engineering-part-2.md)
- [Jira MCP setup — connecting the Atlassian Rovo MCP Server](docs/jira-mcp-setup.md)

![Loop architecture diagram](docs/loop-engineering-diagram.png)

## What's in here

| Path | What it is |
|---|---|
| `.loop/loop-contract.yaml` | The single source of truth for the loop: goal, scope, allowed/disallowed actions, verifier checks, budget, and stop/escalation conditions. Every stage reads it; the orchestration layer should also enforce it in code, not just trust the model to honor it. |
| `.claude/skills/triage-vuln-ticket/` | Stage 1 — turns a Jira ticket into a scoped, verified fact set. No fixing allowed at this stage. |
| `.claude/skills/plan-vuln-fix/` | Stage 2 — produces a remediation plan against the loop contract's scope. Escalates to a human for major version bumps before any code changes exist. |
| `.claude/skills/implement-vuln-fix/` | Stage 3 — applies the approved plan inside an isolated git worktree. |
| `.claude/skills/verify-vuln-fix/` | Stage 4 — an independent check, run separately from the implementer, with no access to its reasoning. Opens the PR on pass, retries or escalates on fail. Includes `pr-template.md`. |
| `.github/workflows/vuln-remediation-loop.yml` | Stage 5 — the scheduling heartbeat that ties the other four stages together. Skeleton only: swap the placeholder CLI calls for your actual agent platform's invocation. |
| `.loop-memory/vuln/` | Where each ticket's working state lives — triage, plan, implementation notes, verification result, decision. Committed to the repo, not held only in a chat session. `EXAMPLE-JIRA-1234.md` shows a completed record end to end. |
| `docs/jira-mcp-setup.md` | How the skills and the scheduler actually reach Jira: connecting the official Atlassian Rovo MCP Server, OAuth for interactive use, API-token auth for the unattended Stage 5 scheduler, and the security tradeoffs of giving a loop both Jira read access and PR-opening write access. |

## Adapting this to your own stack

Every file path above is a convention, not a requirement — the pattern is
what matters:

1. A **contract file** (`.loop/loop-contract.yaml`) that every stage reads
   and that your orchestration layer enforces in code.
2. **One skill per stage**, each doing exactly one job and refusing to do
   more (triage doesn't fix, planning doesn't implement).
3. A **maker/checker split** — the agent that verifies a fix is a separate
   invocation from the agent that wrote it, with no shared context.
4. **Durable state** outside any single conversation, so work survives
   across runs, agents, and model changes.
5. **Mandatory escalation paths**, not just retry loops — major changes,
   high-severity findings, and repeated failures should always reach a
   human, regardless of how confident the agent sounds.

If you're running this on Codex instead of Claude Code, the skills map to
`.codex/agents/*.toml` and the scheduling maps to the Automations tab —
same five stages, same contract, different file format.

## Status

This is a reference implementation for the article series, not a packaged
product — the scheduling workflow in particular is a skeleton you'll need
to wire up to your actual Jira/Snyk/agent-CLI setup before it does
anything. Issues and PRs welcome.
