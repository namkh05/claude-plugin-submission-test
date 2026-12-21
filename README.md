# claude-plugin-submission-test
Original minimal test connector plugin for Claude.

## Public Docs Demo

A dummy plugin for testing connector setup with a real, documented MCP server:
[DeepWiki](https://docs.devin.ai/work-with-devin/deepwiki-mcp). It uses the public
Streamable HTTP endpoint `https://mcp.deepwiki.com/mcp`, with no account, API key,
OAuth setup, local server, or hosting required for public-repository reads.

This is an independently authored configuration, not an official DeepWiki
plugin or an affiliation with its provider. The previous checklist-only skill
has been replaced. There are no skills, hooks, mods, scripts, or dependencies.

## Test in Claude web

If your account and workspace allow custom connectors:

1. Open Claude's connectors page, choose **+ Add**, then **Add custom connector**.
2. Enter `https://mcp.deepwiki.com/mcp` as the remote MCP server URL.
3. Continue and check the display name. Select **No sign-in** if asked.
4. Finish adding the connector and enable it for a new conversation.
5. Ask: "Use DeepWiki's read_wiki_structure tool to list the documentation topics
   for facebook/react."

Expect documentation topic headings for that public repository. This tests the
remote connector directly; it does not submit or install this GitHub plugin.
If custom connectors are unavailable, account or workspace policy may block
this route.

## Plugin source for a directory submission

- Repository: https://github.com/namkh05/claude-plugin-submission-test
- Branch: `main`
- Plugin path: leave blank (the plugin is at the repository root).

```text
.claude-plugin/plugin.json
.mcp.json
README.md
```

The root `.mcp.json` is discovered automatically by Claude's plugin loader.
The plugin manifest and MCP configuration follow the official references below.
This is plugin source, not a marketplace catalog. A source URL does not replace
the MCP server URL when adding a custom connector.

Directory submission, end-to-end installation in Claude web, review, and
acceptance have not been verified. Reusing someone else's public service may
not meet directory ownership or listing requirements; do not represent this
test configuration as a service you operate.

## Optional Claude Code check

With Claude Code installed, clone the repository. From its root:

```shell
claude plugin validate .
claude --plugin-dir .
```

In the session, inspect `/mcp`, approve the connection if prompted, and try the
same public-repository request. The root configuration may also be offered as
a project MCP server; enable only one copy if both entries appear.

## Checks and limitations

The endpoint was checked without credentials using MCP initialization,
`tools/list`, and `read_wiki_structure` for `facebook/react`. It returned public
documentation topics. JSON and plugin structure were also checked locally.
Claude CLI was not installed in the authoring environment, so its native
validator and Claude UI installation were not run.

DeepWiki is a third-party public service, not a controlled mock. Availability,
rate limits, tool names, and indexed repositories can change. Requests and
tool arguments go to DeepWiki; use public sample data only, never secrets,
private code, or company content. No private-repository support is configured.
Review the provider's terms and privacy practices before use.

## Official references

- [Claude plugin manifest reference](https://code.claude.com/docs/en/plugins-reference)
- [Claude MCP configuration](https://code.claude.com/docs/en/mcp#plugin-provided-mcp-servers)
- [Claude web custom connectors](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp)
- [DeepWiki MCP endpoint and tools](https://docs.devin.ai/work-with-devin/deepwiki-mcp)
