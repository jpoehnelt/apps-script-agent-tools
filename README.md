# Google Apps Script tools for AI coding agents

These tools let an AI coding agent type-check the Google Apps Script it writes and fix every error before it hands you the code. They use the [myFunction](https://myfunction.dev/apps-script-mcp) remote MCP server, which checks code against declarations generated from the Apps Script runtime.

The repository has two parts:

- **The MCP server.** Its `gas_diagnostics` tool reports type errors, unknown methods, missing OAuth scopes, trigger mistakes, manifest problems, and HtmlService page errors, each with its file, line, and a fix when one exists.
- **The `check-apps-script` skill** ([`SKILL.md`](plugins/apps-script/skills/check-apps-script/SKILL.md)). It tells the agent how to collect the project's files, run the check, apply fixes, and repeat until no errors are left. It uses the [Agent Skills](https://agentskills.io) format, so any agent that reads `SKILL.md` skills can use it.

## Claude Code

Install the plugin, which adds the server and the skill together:

```
/plugin marketplace add benchcutlogic/apps-script-agent-tools
```

```
/plugin install apps-script@myfunction
```

Then run `/mcp`, select `plugin:apps-script:myfunction`, and sign in with your Google account. To check a project yourself, run `/apps-script:check-apps-script`.

## Other agents

1. Add the MCP server at `https://api.myfunction.dev/mcp`. Sign in with your Google account when your client asks.

   VS Code with GitHub Copilot, in `.vscode/mcp.json`:

   ```json
   {
     "servers": {
       "myfunction": { "type": "http", "url": "https://api.myfunction.dev/mcp" }
     }
   }
   ```

   Cursor, in `~/.cursor/mcp.json` or the project's `.cursor/mcp.json`:

   ```json
   {
     "mcpServers": {
       "myfunction": { "url": "https://api.myfunction.dev/mcp" }
     }
   }
   ```

   Claude apps: in Settings, open Connectors, add a custom connector, and paste the server URL.

   Any other client that supports remote MCP servers over HTTP with OAuth works the same way.

2. Add the skill. Copy the [`plugins/apps-script/skills/check-apps-script`](plugins/apps-script/skills/check-apps-script) folder into the folder your agent reads skills from. If your agent does not support skills, add this line to your project instructions (such as `AGENTS.md` or `.github/copilot-instructions.md`):

   > When you write or edit Google Apps Script (.gs) code, call the gas_diagnostics tool with every file in the project before you show me the result. Fix each reported error, using the fixes the tool attaches where it has one, and call it again until no errors remain.

## What the check covers

The check is static. It does not run your script, so it cannot catch authorization prompts, quota limits, or errors that depend on the data in a spreadsheet.

## Limits and pricing

Each Google account gets 50 free tool calls a month and runs 1 check at a time. [myFunction Pro](https://myfunction.dev/pricing) includes 10,000 tool calls a month and runs 4 checks at once. A project can hold up to 100 files, 200 KB per file, and 1 MB in total.

## Support

Email support@myfunction.dev. This repository is copied from the myFunction source for each release, so send issues by email rather than pull requests.
