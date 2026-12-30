# Delta-QA for AI agents

Connect your AI agent to [Delta-QA](https://delta-qa.com/?utm_source=github&utm_medium=directory&utm_content=mcp)
through its MCP server. Your agent creates regression journeys for your website; Delta-QA replays
every step in a real browser, photographs it, and only validates what actually worked.

- **Server:** `https://app.delta-qa.com/api/mcp/v1` (remote, Streamable HTTP)
- **Sign-in:** OAuth in your browser, or an API key (`Authorization: Bearer dqa_…`) created in Delta-QA
- **Documentation:** https://delta-qa.com/en/mcp-server/
- **Web only:** websites and web apps, not native mobile apps. A free account is enough to start.

## What your agent can do

| Tool | What it does |
|---|---|
| `list_workspaces` | List the workspaces you can reach, with your role in each |
| `list_scenarios` | List the journeys of a workspace and their status |
| `create_scenario` | Create a journey that starts on a URL |
| `get_scenario` | Read a journey and its steps |
| `set_scenario_steps` | Write the steps of a journey (click, fill, select, key…) |
| `capture_scenario` | Replay the journey in Delta-QA's browser, on the real site, with a photo per step |
| `get_capture_result` | Read the verdict; a failed capture names the step to fix |
| `activate_scenario` | Validate the journey: the capture becomes its reference |
| `verify_scenario` | Verify the journey against a new version of the site |
| `get_verification_result` | Read the differences found |
| `open_link` | Open a report in the Delta-QA app |

The agent acts in one workspace at a time, with at most your own role. Values marked sensitive
(passwords, card numbers) are encrypted, typed only at replay and veiled on the photos. The
connector cannot delete a journey.

## Install

Tested on 28 December 2026 with the clients below: browser sign-in (OAuth), the 11 tools listed,
and a journey created, captured and validated on a demo site.

### Claude Code

As a plugin (the MCP server plus a skill that guides your agent through a journey):

```text
/plugin marketplace add delta-qa-com/delta-qa-agent-plugins
/plugin install delta-qa@delta-qa
```

Or add the MCP server only:

```bash
claude mcp add --transport http delta-qa https://app.delta-qa.com/api/mcp/v1
```

Then run `/mcp` in Claude Code (or `claude mcp login delta-qa`) and sign in to Delta-QA in your
browser.

### Codex CLI

```bash
codex mcp add delta-qa --url https://app.delta-qa.com/api/mcp/v1
```

Codex opens your browser to sign in to Delta-QA. It asks for your approval before writing the
steps of a journey or replaying it. For unattended runs (CI), add
`default_tools_approval_mode = "approve"` under `[mcp_servers.delta-qa]` in `~/.codex/config.toml`.

### Other clients

Delta-QA is a remote MCP server with OAuth sign-in. Other clients will be listed here once each
one has passed the same test.

## Try it

> Create a regression test of the login flow on https://example.com and validate it.

## This repository

- `claude-code/`: the Claude Code plugin (MCP server and skill), listed by
  `.claude-plugin/marketplace.json`.
- `plugin.json`, `mcp.json`, `assets/`, `skills/`: the portable plugin package (agent-plugins.org).
- `gemini-extension.json`, `GEMINI.md`: the Gemini CLI extension.
- `server.json`: the listing of the server in the official MCP Registry, published by
  `.github/workflows/publish-mcp-registry.yml` when a `v*` tag is pushed.

## Support

https://delta-qa.com/en/support/
