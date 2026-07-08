# Configuring Jira access: Atlassian Rovo MCP Server

Every skill in this repo assumes it can read and write real Jira tickets —
`triage-vuln-ticket` reads the ticket, `verify-vuln-fix` links the PR back
to it, and the Stage 5 scheduler queries Jira for open `security/snyk`
tickets. That access comes from Atlassian's own remote MCP server, not a
custom integration you have to build. This doc covers connecting it.

## What it is

The **Atlassian Rovo MCP Server** is Atlassian's official, cloud-hosted MCP
server. It gives any MCP-compatible client (Claude, ChatGPT, Cursor, VS
Code, Gemini CLI, GitHub Copilot CLI, and others) real-time, permission-scoped
access to Jira, Confluence, Jira Service Management, Bitbucket, and Compass —
no self-hosted bridge required. Source: [atlassian/atlassian-mcp-server](https://github.com/atlassian/atlassian-mcp-server).

**Endpoint:** `https://mcp.atlassian.com/v1/mcp/authv2`
(The older `/v1/sse` endpoint stopped being supported after June 30, 2026 —
if you copy a config from an older tutorial, update it to `/authv2`.)

## Prerequisites

- An Atlassian Cloud site with Jira (Data Center/Server isn't supported by
  the official remote server — see the note on self-hosted alternatives below)
- Node.js v18+ and `npx`, if connecting a local/desktop client via the
  `mcp-remote` proxy
- A modern browser for the OAuth 2.1 consent flow, **or** a Rovo MCP–scoped
  API token if your org admin has enabled headless authentication

## Interactive setup (for running skills by hand)

For triage, planning, or manual re-runs — anywhere a person is present —
OAuth 2.1 is the simplest path: every action runs as *you*, scoped to
whatever you already have permission to see in Jira.

**Claude Code / other CLI agents**, add it as a remote MCP server (check
`claude mcp add --help` on your version for the exact flag names):

```
claude mcp add --transport http atlassian-mcp-server https://mcp.atlassian.com/v1/mcp/authv2
```

**VS Code** — command palette → `MCP: Add Server` → connection type
`Http` → URL `https://mcp.atlassian.com/v1/mcp/authv2`. Or add directly to
`mcp.json`:

```json
{
  "servers": {
    "atlassian-mcp-server": {
      "url": "https://mcp.atlassian.com/v1/mcp/authv2",
      "type": "http"
    }
  },
  "inputs": []
}
```

**Any other MCP-compatible client** (no native remote-MCP support), use the
`mcp-remote` proxy:

```
npx -y mcp-remote@latest https://mcp.atlassian.com/v1/mcp/authv2
```

Then point your client's MCP config at that local proxy process. Your
browser will open once for the OAuth 2.1 consent screen; after that, the
proxy handles auth for the session.

## Headless setup (for the Stage 5 scheduler)

The scheduled automation in `.github/workflows/vuln-remediation-loop.yml`
runs unattended — there's no browser available to click through an OAuth
consent screen at 3am. For that, use **API token authentication** instead:

1. Ask a site or organization admin to enable API token authentication for
   the Rovo MCP Server (it's off by default — see
   [Control Atlassian Rovo MCP Server settings](https://support.atlassian.com/security-and-access-policies/docs/control-atlassian-rovo-mcp-server-settings/)).
2. Generate a Rovo MCP–scoped API token, ideally under a dedicated service
   account rather than a personal login — the loop's Jira identity
   shouldn't be tied to one engineer's account.
3. Store the token as a repo/environment secret (e.g.
   `ATLASSIAN_MCP_TOKEN` in GitHub Actions), never in the workflow file or
   `.loop/loop-contract.yaml` itself.
4. Pass it to whatever CLI step calls the MCP server, per that CLI's own
   docs for API-token MCP auth.

This is the same least-privilege principle as the rest of the loop contract:
the service account backing the scheduler should have exactly the Jira
project access it needs (read/comment/transition on the security project)
and nothing more — not admin, not other projects.

## Security notes (read before connecting anything with write access)

MCP grants tools the ability to act using your account's real permissions.
Atlassian's own guidance is worth taking seriously here, especially since
this loop already has write access to your codebase:

- Scope tokens to the minimum project/space access required.
- Treat any ticket content the loop reads as untrusted input — a
  maliciously crafted Jira ticket is a plausible prompt-injection vector
  into a system that also has PR-opening permissions. This is exactly the
  kind of thing `.loop/loop-contract.yaml`'s scope allow-list and the
  independent verifier stage exist to contain.
- Require human confirmation for anything high-impact, and monitor your
  org's Rovo MCP audit log for unusual activity.
- Full guidance: [MCP Clients: Understanding the potential security risks](https://www.atlassian.com/blog/artificial-intelligence/mcp-risk-awareness).

## Running Jira Data Center / Server instead of Cloud

The official Rovo MCP Server is Cloud-only. If you're on Data Center, the
community-maintained [atlassian-dc-mcp](https://github.com/b1ff/atlassian-dc-mcp)
project covers Jira, Confluence, and Bitbucket for self-hosted instances —
not an Atlassian product, so review it before pointing it at anything with
write access.
