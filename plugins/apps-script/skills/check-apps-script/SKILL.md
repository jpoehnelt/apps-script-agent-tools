---
name: check-apps-script
description: Type-check Google Apps Script with the myFunction gas_diagnostics MCP tool and fix every error before showing the code. Use after writing, editing, or reviewing Apps Script (.gs files, clasp .js files, appsscript.json, or HtmlService .html pages), before telling the user the code is done, or when the user asks to check Apps Script.
allowed-tools: mcp__plugin_apps-script_myfunction__gas_diagnostics
---

# Check Apps Script with myFunction

`gas_diagnostics` is a tool on the myFunction MCP server (`https://api.myfunction.dev/mcp`). It type-checks Apps Script against declarations generated from the Apps Script runtime. It reports type errors, unknown methods, missing OAuth scopes, trigger mistakes, manifest problems, and HtmlService page errors, each with its file, line, and a fix when one exists. The check is static: it does not run the script, so it cannot find authorization, quota, or data-dependent failures.

## Find the project files

1. Find the project root. In a clasp project, `.clasp.json` names it in `rootDir`; otherwise it is the folder that holds `appsscript.json`.
2. Collect every script file (`.gs`, or `.js` in a clasp project), every `.html` file, and `appsscript.json`. Apps Script files share one global scope with no imports, so a function declared in one file resolves only when the others are sent too.
3. Skip `node_modules` and test files that clasp does not push (check `.claspignore`).

If the project is written in TypeScript or another language compiled before `clasp push`, the compiled output is what Apps Script runs, so check it, and the sources are what you edit. Build the project first, collect the files from the build output folder (usually the `rootDir` in `.clasp.json`), and follow the compiled-project steps in the loop below.

## Run the check loop

1. Call `gas_diagnostics` once with `files` set to a map of every collected file name to its contents, `applyFixes: "safe"`, and `minCategory: "warning"`. For a single snippet with no project, pass `code` instead of `files`.
2. If the result returns patched `files`, write each changed file back to disk.
3. Fix each remaining error. A diagnostic with `causedBy` clears when its root diagnostic is fixed, so fix the root first. When a diagnostic offers `fixes`, start from the one marked `preferred: true`:
   - Apply a fix with `safety: "safe"` as it is.
   - A fix with `safety: "review"` can change what the script does, even when it is preferred. Read its `guidance`, and apply it only when it matches what the script is meant to do. Otherwise fix the code by hand, or ask the user which behavior they want.
4. Call `gas_diagnostics` again with the updated files. Repeat until `ok` is `true` (no errors).

For a compiled project, the next build overwrites the output folder, so a fix made there is lost:

- Leave `applyFixes` at its default (`"none"`) and never write returned `files` into the output folder.
- Find the source line behind each diagnostic (use the matching function or text, or a source map if the build writes one) and make the fix there. If `appsscript.json` is copied into the output by the build, fix the copy the build reads from.
- Rebuild, collect the regenerated output, and call `gas_diagnostics` again. Repeat until `ok` is `true`.
5. Report the warnings that remain to the user instead of hiding them. Do not change `appsscript.json` OAuth scopes without telling the user, because users must approve new scopes.

## Limits

- Send one call at a time and wait for it. An account runs 1 check at a time without myFunction Pro, and 4 at once with it. A call over that limit is turned away without being counted; wait for the running call to finish and retry it.
- Each call counts against the account's monthly allowance: 50 tool calls a month free, 10,000 with myFunction Pro. Check the whole project in one call instead of one call per file. When the free calls run out, the tool returns a checkout link; show it to the user and stop calling.
- A project can have at most 100 files, 200 KB per file, and 1 MB in total.

## If the tool is missing or not signed in

If `gas_diagnostics` is not available, tell the user to add the myFunction MCP server; setup for each client is at https://myfunction.dev/apps-script-mcp. If it returns an authentication error, tell the user to sign in to the server with their Google account from their client's MCP settings (in Claude Code, run `/mcp`). Do not report the code as checked until a call succeeds.
