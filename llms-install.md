# Installing the Delta-QA MCP server

Delta-QA is a remote MCP server: there is nothing to download or build.

1. Add this server to the MCP settings:

   ```json
   {
     "mcpServers": {
       "delta-qa": {
         "type": "streamableHttp",
         "url": "https://app.delta-qa.com/api/mcp/v1"
       }
     }
   }
   ```

2. On first use, the client opens a browser window: the user signs in to Delta-QA (a free
   account is enough) and allows the access. No key needs to be pasted.
3. If the client cannot sign in through the browser, the user creates an API key in Delta-QA
   and the client sends it in a header: `Authorization: Bearer dqa_…`.
4. Check the installation: call `list_workspaces`. It returns the workspaces the user can reach.

Then follow `skills/create-regression-journey/SKILL.md` to create a first journey.
Delta-QA tests websites and web apps only, not native mobile apps.
