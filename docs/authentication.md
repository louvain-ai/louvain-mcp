# Authentication

Louvain's MCP server uses OAuth 2.1 with PKCE. A connection is bound to **you**, in the workspace you approved it from.
Your Louvain password never reaches the assistant.

## Discovery

An unauthenticated request to `https://louvain.ai/api/mcp` returns `401` with:

```
WWW-Authenticate: Bearer resource_metadata="https://louvain.ai/.well-known/oauth-protected-resource/api/mcp"
```

| Metadata | URL |
| --- | --- |
| Protected resource (RFC 9728) | `https://louvain.ai/.well-known/oauth-protected-resource/api/mcp` |
| Authorization server (RFC 8414) | `https://louvain.ai/.well-known/oauth-authorization-server` |

The authorization server supports:

- the authorization code grant with PKCE (`S256`) and refresh tokens;
- dynamic client registration (RFC 7591);
- client ID metadata documents, so a client can name itself by a URL it publishes;
- token revocation (RFC 7009).

Read the metadata documents for the current endpoints rather than hard-coding them.

## Scopes

| Scope | What it allows |
| --- | --- |
| `answer` | Ask questions (`louvain_ask`) and learn who the connection acts for (`louvain_whoami`) |
| `sources` | Search, browse and read your sources, your plate and your meetings' notes |
| `graph` | Read what Louvain knows: entities, statements and timelines |
| `write` | **Make changes for you**: save files, organise folders, post, update your plate. Off unless you turn it on |
| `openid` | **Know it's you**: your Louvain id in this workspace (for example `acme\|dana`) |
| `email` | **See your email address**: the address you sign in with |

`openid` and `email` are asked for by some clients (ChatGPT uses them to let a company allow only its own domain). They
reach nothing, and the approval screen shows them in plain words.

## The approval screen

It shows which assistant is asking and where it returns to, the account and workspace it connects as, what it can
reach, anything it asks to know about you, and the **Make changes for you** switch.

Louvain draws a maker's logo (Claude, ChatGPT, Cursor, VS Code, Antigravity) only when the address your browser returns
to is one that maker publishes. The name an assistant gives itself is never enough. Anything else is shown as a program
on this computer, or as a site Louvain doesn't recognise, with a warning.

A connection is bound to the workspace shown when you press **Approve**, and only while you are still a member of it.

## Token lifetime

- An OAuth connection refreshes its access hourly. Each refresh keeps it connected for another 30 days, so one you use
  never asks you to approve again. One left unused for 30 days asks again.
- A refresh token presented a second time ends the connection: only a copy of it could do that.

## How a connection ends

- You **disconnect** it. Its tokens end with it, at once.
- You **leave the workspace**, or your identity provider deprovisions you.
- You **reset or change your password**.
- An **administrator revokes** it, or turns assistant connections off for the workspace.
- It goes **unused for 30 days**.

Whenever an assistant is connected to your account, Louvain emails you. These security emails can't be turned off.

## Assistant tokens

For code that can't do OAuth, create a token under **Connections → Add → Your own code** and send it as
`Authorization: Bearer louvain_agent_…`.

It is an assistant credential, not a personal API token. It reads what you can read, administers nothing whatever your
role, reaches only the MCP endpoint and Louvain's answer and fact reads, and is listed and disconnected with your other
assistants. It doesn't expire on its own: it ends when you disconnect it, leave the workspace, reset or change your
password, or an administrator ends it. Treat it as a secret.

## Sign in from Claude

A workspace owner can connect Louvain to the workspace's Claude organization under **People → Sign in from Claude**.
Members then reach Louvain from Claude as themselves without approving, as long as their Claude account uses the same
email address as their Louvain account. It never creates an account. Such a connection has no refresh token: each access
lasts 15 minutes. Each member can turn it off for themselves, and an administrator can't turn it back on for them.
