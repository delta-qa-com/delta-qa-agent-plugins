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

### Claude Code

```bash
claude mcp add --transport http delta-qa https://app.delta-qa.com/api/mcp/v1
```

<!-- Other clients (claude.ai, ChatGPT, Codex, Cursor, VS Code, Windsurf, Gemini CLI) are added
     here once each one has passed the test in Delta-QA's checklist. -->

## Try it

> Create a regression test of the login flow on https://example.com and validate it.

## This repository

- `server.json`: the listing of the server in the official MCP Registry, published by
  `.github/workflows/publish-mcp-registry.yml` when a `v*` tag is pushed.

## Support

https://delta-qa.com/en/support/
