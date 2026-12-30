# Delta-QA plugin for Claude Code

Connect Claude Code to [Delta-QA](https://delta-qa.com/en/mcp-server/?utm_source=claude-directory&utm_medium=directory&utm_content=mcp)
through its MCP server. Your agent creates regression journeys for your website; Delta-QA replays
every step in a real browser, photographs it, and only validates what actually worked.

The plugin adds the remote MCP server `https://app.delta-qa.com/api/mcp/v1` (sign-in with OAuth in
your browser) and the `create-regression-journey` skill, which guides your agent from a first
journey to its verification. Web only: websites and web apps, not native mobile apps.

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

```text
/plugin marketplace add delta-qa-com/delta-qa-agent-plugins
/plugin install delta-qa@delta-qa
```

Then run `/mcp` in Claude Code and sign in to Delta-QA in your browser.

## Privacy and support

- Privacy policy: https://delta-qa.com/en/privacy/
- Support: https://delta-qa.com/en/support/
