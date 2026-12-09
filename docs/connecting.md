# Connecting an AI assistant

Louvain's MCP server is at:

```
https://louvain.ai/api/mcp
```

It speaks MCP over Streamable HTTP. Every client signs in the same way: it opens Louvain in your browser, you sign in,
choose the workspace and approve. There is no key to copy.

The quickest route is in Louvain itself: **Connections → Add → App**, then pick your assistant under **AI assistants**.
Each card shows the steps and the address to copy.

**New to Louvain?** Connect from the assistant. When it opens Louvain, sign in: Louvain makes you a personal workspace,
offers to connect your mail, calendar and files (or **Skip for now**), then returns you to the approval page.

## Supported clients

| Client | How |
| --- | --- |
| Claude (web, desktop) | Custom connector |
| Claude Code | `claude mcp add` |
| ChatGPT | Published app, or add by URL |
| VS Code | MCP: Add Server, or the install link |
| Cursor | `~/.cursor/mcp.json` |
| Antigravity | MCP Servers config |
| Zed, Windsurf, Goose, MCP Inspector, your own agent | Any client with remote MCP over Streamable HTTP and OAuth |
| Code that can't do OAuth | Assistant token as a bearer header |

## Claude

1. Open **Customize → Connectors → Add → Add custom connector** in Claude.
2. Name it `Louvain` and paste `https://louvain.ai/api/mcp`.
3. Choose **Add**, then **Connect**, and approve in the Louvain window.

From Louvain, **Connections → Add → Claude → Connect in the browser** opens Claude's dialog already filled in.

The Louvain window says where it will send you back: **claude.ai**. If it names any other site, don't approve.

Where a company manages Claude, its owner adds the connector for everyone. A workspace can also connect Louvain to its
Claude organization so members connect without approving (see [Authentication](authentication.md#sign-in-from-claude)).

There is also a [Claude plugin](https://github.com/louvain-ai/claude-plugin) that adds this server with skills that teach
Claude to use it well.

## Claude Code

```bash
claude mcp add --transport http louvain https://louvain.ai/api/mcp
```

Then run `/mcp`, choose **louvain** and **Authenticate**. Claude Code receives its approval on a `localhost` port, so the
approval page shows it as a program on this computer, with its name marked **Name not verified**. That is expected when
you just started the connection yourself.

## ChatGPT

Louvain is a published app in ChatGPT. Open [louvain.ai/chatgpt](https://louvain.ai/chatgpt), choose **Connect**, sign in
to Louvain and approve. In a ChatGPT Enterprise or Edu workspace, an admin enables the app first.

Where published apps are not enabled, add Louvain by URL: turn on developer mode (**Settings → Connectors → Advanced**),
choose **Create** and paste `https://louvain.ai/api/mcp`.

## VS Code

Run **MCP: Add Server** from the Command Palette, choose **HTTP**, paste the address and name it `louvain`. Or:

```bash
code --add-mcp '{"name":"louvain","type":"http","url":"https://louvain.ai/api/mcp"}'
```

Or in `mcp.json`:

```json
{ "servers": { "louvain": { "type": "http", "url": "https://louvain.ai/api/mcp" } } }
```

## Cursor

Add this to `~/.cursor/mcp.json` (or a project's `.cursor/mcp.json`):

```json
{ "mcpServers": { "louvain": { "url": "https://louvain.ai/api/mcp" } } }
```

Cursor then signs in with Louvain in your browser. A managed Cursor may need an admin to allow it first. There is also a
[Cursor plugin](https://github.com/louvain-ai/cursor-plugin).

## Antigravity

Open **⋯ → MCP Servers**, view the raw config (`~/.gemini/config/mcp_config.json`), add Louvain's address and save.
Approve in the Louvain page that opens.

## Other MCP clients

Add a remote MCP server over Streamable HTTP at `https://louvain.ai/api/mcp`. When the client asks, sign in: it registers
itself (or names itself by a client ID metadata document) and opens Louvain in your browser.

Browser-based clients such as the MCP Inspector work too. The endpoint answers any origin without cookies and exposes the
`WWW-Authenticate` header that points to the sign-in.

## Your own code

If your client can't do OAuth, create a token in Louvain under **Connections → Add → Your own code** and send it as a
bearer token:

```
Authorization: Bearer louvain_agent_…
```

It is an assistant credential, not a personal API token. See [Authentication](authentication.md#assistant-tokens).

## Disconnecting

In Louvain: **Connections → AI assistants**, the assistant's **⋯ → Manage**, then **Disconnect**. It stops at once.
Files it saved stay unless you choose **Also remove what it saved**.

In Claude Code: `/mcp`, then **Clear authentication**.
