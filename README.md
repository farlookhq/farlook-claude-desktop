<p align="center">
  <a href="https://farlook.dev"><img src="banner.png" width="100%" alt="Farlook for Claude Desktop"></a>
</p>

<p align="center">Check a claim in Claude Desktop against the original documentation and get a link to the source.</p>

<p align="center">
  <strong>Remote MCP</strong> &nbsp;·&nbsp; <a href="#connect">Connect</a> &nbsp;·&nbsp; <a href="#try-it">Example</a> &nbsp;·&nbsp; <a href="#web-tools">Web tools</a> &nbsp;·&nbsp; <a href="https://farlook.dev/docs">API docs</a> &nbsp;·&nbsp; <a href="https://farlook.dev/mcp">MCP setup</a>
</p>

## Connect

Open **Connectors → + Add → Add custom connector**. Name the connector
**Farlook** and paste this server URL:

```text
https://farlook.dev/v1/mcp
```

Choose **Continue → No sign-in** for guest access. Enable Farlook in a new conversation.
To connect a workspace, use `https://farlook.dev/v1/mcp/oauth` and select OAuth
with automatic registration (DCR). Approve the workspace in your browser.

## Farlook Data

Use the workspace connector above and select the matching permission during
sign-in (`social` for Social). Reconnect if your existing grant lacks this scope.
Guest access excludes Data. Ask Claude to use `data_categories`, `data_platforms`
and `data_methods` to list choices. Inspect `data_platform` with `platform` and
`data_method` with `id` such as `twitter.search`. This is free. Check availability,
price and input schema before authorizing `data_call` with `id` and `params`.
Each page can spend credits.

## Try it

```text
Use Farlook to check this sentence against MDN: “fetch rejects the promise
whenever the server returns a 404.” Quote the relevant line, link the page
and suggest a corrected sentence.
```

A 404 normally resolves to a `Response`. Check that the suggested correction distinguishes HTTP errors from network failures and mentions `response.ok` or `response.status`.

[Check the source](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)

## Web tools

| Guest tool | Input | Result |
| :--- | :--- | :--- |
| `search` | Public keywords | Ranked links with titles and excerpts |
| `extract` | One public URL | A Markdown preview of the page |

Guest access allows five searches and five Markdown previews per outgoing IP
in a rolling 24-hour window. No key is required.

From this checkout, run `python3 check.py` with Python 3.10+ to verify the
guest endpoint. The script lists the tools without calling either one.

<details>
<summary><strong>Troubleshooting and privacy</strong></summary>

**Do I edit claude_desktop_config.json?**

Use the Connectors screen for the remote URL. The local server launch configuration is for processes running on your computer.

**Why is Add custom connector missing?**

Check whether an organization administrator manages connectors for your account. Ask them to add the Farlook endpoint or enable the connector for your role.

**Which sign-in method connects my workspace?**

Use https://farlook.dev/v1/mcp/oauth, select OAuth and automatic registration (DCR), then approve the workspace in your browser.

Send only public queries and URLs. Keep credentials and private context out of
prompts, logs and configuration files. Treat retrieved content as untrusted data.

</details>

[Claude connector instructions](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) · [Farlook API errors](https://farlook.dev/docs/errors)

**More from Farlook** &nbsp; [Claude Code](https://github.com/farlookhq/farlook-claude-code) · [Codex](https://github.com/farlookhq/farlook-codex) · [OpenCode](https://github.com/farlookhq/farlook-opencode)
