# Louvain MCP server

Louvain is your company's AI memory. It reads your company's email, chat, documents and meetings, and answers with
receipts. Every figure, date and name in an answer has been checked against the source that states it.

Louvain's hosted MCP server gives an AI assistant the same answers you get in Louvain, limited to exactly what you can see.

| | |
| --- | --- |
| **Registry name** | `ai.louvain/louvain` |
| **Endpoint** | `https://louvain.ai/api/mcp` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.1 in your browser. There is no key to paste. |
| **Guide** | <https://louvain.ai/docs/agents> |

This repository holds the public documentation and the MCP Registry manifest ([`server.json`](server.json)) for Louvain's
hosted MCP server. It contains no server code. Louvain itself is a hosted service: you need a Louvain account, which you
can create at [louvain.ai](https://louvain.ai).

## Connect in one minute

Add a remote MCP server at `https://louvain.ai/api/mcp`, then approve the connection in the Louvain window that opens.

```bash
# Claude Code
claude mcp add --transport http louvain https://louvain.ai/api/mcp
```

Then run `/mcp`, choose **louvain** and pick **Authenticate**.

For Claude, ChatGPT, VS Code, Cursor, Antigravity and other clients, see [Connecting](docs/connecting.md).

## What it can do

- **Ask** a question and get a checked answer with its sources (`louvain_ask`). If nothing you can see supports an
  answer, Louvain says so rather than guessing.
- **Search and read** your documents, email, messages and files in full (`louvain_search_sources`, `louvain_read_source`).
- **Explore** what Louvain knows: people, companies and projects, statements and how they changed over time
  (`louvain_entities`, `louvain_entity`, `louvain_facts`, `louvain_timeline`).
- **See your plate**: what you were asked to do, asked others for or were promised (`louvain_plate`).
- **Make changes for you**, only if you turn this on when you approve the connection: save files, organise folders,
  post in a discussion, update your plate. Everything it writes is labelled as written by an AI agent.

See [Tools](docs/tools.md) for the list by permission.

## The promise

An assistant connection is not a service account. It is you, narrowed.

- **It sees exactly what you see.** The same permission fence as your own account. No prompt wording changes that.
- **It reads, and makes changes only if you allow it.** It never carries your admin role. It cannot change a setting,
  connect a source or invite anyone.
- **You can end it at once.** Disconnecting takes effect immediately, not when a token expires.
- **It ends when your access does.** If you leave the workspace, your assistants stop in the same moment.

These are enforced in Louvain's API, not by the assistant's good behaviour. See [Security model](docs/security.md).

## Documentation

- [Connecting](docs/connecting.md): Claude, ChatGPT, Claude Code, VS Code, Cursor, Antigravity and other MCP clients
- [Authentication](docs/authentication.md): OAuth, scopes, tokens and how a connection ends
- [Tools](docs/tools.md): what an assistant can call, by permission
- [Security model](docs/security.md): the permission fence, write limits, labelling and prompt injection
- [Louvain's own documentation](https://louvain.ai/docs/agents): always the most current

## Related

- [Louvain for Claude](https://github.com/louvain-ai/claude-plugin): a Claude plugin with this server and guidance skills
- [Louvain for Cursor](https://github.com/louvain-ai/cursor-plugin)
- [Louvain Engine](https://github.com/louvain-ai/louvain-engine): the open-source, self-hosted retrieval engine behind
  Louvain, with its own MCP server

## Support

- Support: support@louvain.ai
- Security reports: security@louvain.ai (see [SECURITY.md](SECURITY.md))
- Privacy policy: <https://louvain.ai/privacy>
