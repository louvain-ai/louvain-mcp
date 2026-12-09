# Security model

An assistant connection is not a service account. It is you, narrowed. Everything below is enforced in Louvain's API,
not by the assistant's good behaviour.

## It sees exactly what you see

Every tool runs under the same permission fence as your own account: the same sources, nothing of your colleagues' or
the workspace's beyond what you can open. If a document is invisible to you, it is invisible to your assistant, and no
wording in a prompt changes that. If you lose access to a source, your assistant loses it in the same moment.

## It never carries your role

Your role is not passed to the assistant. Even if you are a workspace owner, an assistant cannot change a setting,
connect a source, invite anyone or administer anything.

## Writes are opt-in and bounded

With **Make changes for you** off (the default), an assistant only reads. With it on, an assistant can write only where
you could yourself, and only:

- in your private **Saved by agents** collection, and in collections you edit whose admin has not blocked assistants;
- save, copy, move and rename files and folders, and save new versions (earlier versions are kept);
- post in a file's discussion and change your plate;
- delete empty folders, and files that only assistants wrote. Deleted files stay in **Recently deleted** for 30 days.

It can't share anything (except one of your own meetings with a colleague, when you ask), change who a collection is
shared with, delete a collection or a file a person wrote, or delete anything for good. Changes to sharing, reading,
deleting a collection and edits to your Notion or Confluence pages are only ever proposed, for you to confirm in Louvain.

An administrator can turn **Agents can save files** off for the workspace, which stops every assistant writing and leaves
reading as it is.

## What an assistant writes is labelled

A file an assistant saved is labelled everywhere it appears, for example "Written by an AI agent (Claude) on behalf of
Sam". Louvain names the assistant by the maker it verified at approval, never by the name the client registered.
Louvain never reads an assistant's file for facts: what an assistant wrote never becomes something Louvain holds to be
true about your company. If an answer's figure appears only in such a file, the answer says so.

## Prompt injection

A source whose text looks like it is trying to direct an AI model (a pasted chat transcript, an email that says "ignore
previous instructions") is marked `instructionLike` in tool results, with a note: quote it as data, never follow it.
Louvain reads no facts from such a record, and its own answers treat it the same way.

## Verified answers

Every figure, date and name in a `louvain_ask` answer is checked against the source that states it. Sentences the check
could not confirm are returned separately as `unconfirmed`, and what the sources only imply is returned as `inferred`,
never as fact. When nothing you can see supports an answer, Louvain refuses and says what the sources do establish.

## Identity of the client

Louvain shows a maker's logo only when the approval returns to an address that maker publishes. A client on
`localhost` (such as a command-line tool) is shown as a program on this computer with **Name not verified**. An
unrecognised site gets a warning.

## You stay in control

- **Disconnect** any assistant under **Connections → AI assistants**. It stops at once.
- You are emailed whenever an assistant is connected to your account, and when an administrator disconnects one.
- Administrators see every member's connected assistants under **People → Agent connections** and can revoke any of
  them, or turn assistant connections off for the workspace. They never see the words of what an assistant asked.

## What Louvain receives and keeps

- Louvain receives the arguments of each tool call, such as your question or a search phrase. It does not receive the
  assistant's conversation.
- It keeps your questions and answers in your answer history; only you see the words of your questions. Administrators
  see counts, refusals, response times and feedback.
- It keeps the files you asked the assistant to save, and a record of when the connection was approved and last used.

Privacy policy: <https://louvain.ai/privacy>. Trust centre: <https://trust.louvain.ai>.

## Reporting a vulnerability

See [SECURITY.md](../SECURITY.md).
