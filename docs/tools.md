# Tools

Louvain's tools are the product's own reads and writes, the same functions Louvain's Ask page calls, under the same
permission fence. A collection in Louvain's Library is called a `space` in tool names and fields.

Which tools a connection gets depends on what you approved (see [scopes](authentication.md#scopes)) and on what your
workspace has switched on. Some tools below appear only where the workspace uses that feature, such as Lou (the
meeting notetaker) or custom agents.

Every argument and field is described in the tool's own MCP definition (`tools/list`), and in Louvain's full reference,
which you can read in Louvain's documentation once signed in.

## Ask (`answer`)

| Tool | What it is for |
| --- | --- |
| `louvain_ask` | Ask one specific question and get a checked answer with its sources. A refusal is an answer: it says what the sources do establish |
| `louvain_whoami` | Who the connection acts for and where: your name, workspace, role and time zone |
| `louvain_setup` | Your **Get set up** list from Today |
| `louvain_memory` | What Louvain remembers for you, where your workspace has memory on |
| `louvain_agent_suggestions` | Jobs a custom agent of yours could take over, where your workspace has custom agents |

## Search and read (`sources`)

| Tool | What it is for |
| --- | --- |
| `louvain_search_sources` | Find documents, emails, messages and files by meaning or keyword |
| `louvain_sweep_sources` | Check every source containing some words against one criterion, where offered |
| `louvain_read_source` | Read one document in full, in pages |
| `louvain_lookup_source` | Open the source an identifier names: a ticket key, pull request, URL, file name or id |
| `louvain_choose_source` | Choose between sources that disagree, where the workspace turned it on |
| `louvain_drive` | Browse your files the way your drive shows them |
| `louvain_locate_file` | Which file in which collection a document is |
| `louvain_file_versions` | A file's versions, newest first |
| `louvain_discuss_read` | Read a discussion on a document, file or collection |
| `louvain_open_document` | Open a document inside the conversation, for clients that show apps |
| `louvain_plate` | Your plate: what you were asked to do, asked others for or were promised |
| `louvain_plate_nudge` | The follow-up for one item you're waiting on |
| `louvain_plate_repeats` | Your repeating items |
| `louvain_plate_suggestions` | Action items your recorded meetings listed under your name |
| `louvain_categories` | Your categories for sorting the plate |
| `louvain_meeting_items` | Action items and notes from calls you sent Lou to |
| `louvain_meeting_agenda` | A meeting's agenda |
| `louvain_meeting_space` | A meeting's shared space |
| `louvain_noticed_tools` | Apps your email shows you use that Louvain can connect |
| `louvain_connection_activity` | What one of your own connections did |
| `louvain_corrections` | Corrections people made to one recorded fact, where offered |
| `louvain_brand` | Your workspace's brand kit |
| `louvain_propose_brand` | A brand kit proposed from example files. It changes nothing |

## Knowledge (`graph`)

| Tool | What it is for |
| --- | --- |
| `louvain_entities` | What Louvain knows about, to orient before asking |
| `louvain_entity` | One entity's profile: statements and relationships |
| `louvain_facts` | Search statements, with source, modality and certainty |
| `louvain_timeline` | How one thing changed over time, and which source changed it |

`louvain_ask`, `louvain_facts`, `louvain_entity`, `louvain_timeline` and `louvain_search_sources` accept `asOf` (what was
true then) and `knownAt` (what Louvain had recorded by then).

## Make changes for you (`write`)

Only when you turn on **Make changes for you** at approval.

| Area | Tools |
| --- | --- |
| Saving files | `louvain_spaces`, `louvain_save`, `louvain_save_to_space`, `louvain_upload_url`, `louvain_save_link`, `louvain_update`, `louvain_saved`, `louvain_space_files`, `louvain_suggest_knowledge` |
| Organising | `louvain_create_space`, `louvain_rename_space`, `louvain_create_folder`, `louvain_rename_folder`, `louvain_delete_folder`, `louvain_move_file`, `louvain_move_folder`, `louvain_copy_file`, `louvain_rename_file`, `louvain_restore_version`, `louvain_delete_file`, `louvain_bin`, `louvain_restore_file`, `louvain_set_reading` |
| Tags | `louvain_tags`, `louvain_tag_file`, `louvain_untag_file`, `louvain_set_file_tags`, `louvain_tagged_files` |
| Plate | `louvain_plate_set`, `louvain_plate_add`, `louvain_plate_suggestions_decide`, `louvain_category_add` |
| Discussions and messages | `louvain_discuss_post`, `louvain_send_message` (drafts a message for you to send as yourself) |
| Meetings (where Lou is on) | `louvain_send_notes`, `louvain_dont_send_notes`, `louvain_notes_action_items`, `louvain_notes_auto_join`, `louvain_notes_email`, `louvain_meeting_items_decide`, `louvain_meeting_item_edit`, `louvain_meeting_item_add`, `louvain_meeting_space_claim`, `louvain_meeting_agenda_suggest`, `louvain_share_meeting` |
| Proposals for you to confirm | `louvain_propose_sharing`, `louvain_propose_reading`, `louvain_propose_space_delete`, `louvain_propose_delegation`, `louvain_propose_tidy`, `louvain_propose_correction`, `louvain_propose_handoff`, `louvain_propose_edit` |
| What you are shown | `louvain_setup_dismiss`, `louvain_noticed_tools_dismiss`, `louvain_agent_suggestions_dismiss`, `louvain_memory_forget` |

A `propose_` tool changes nothing by itself: you review and confirm the change in Louvain.

## Tool annotations

Every tool tells the client whether it only reads or changes something, so a client like Claude can run reads without
asking and ask you before each change. That is a label, not a permission: Louvain's own limits on where an assistant can
write are the same for every client.

Where your workspace applies per-person tool permissions, a tool you set to **Never** is not offered, and one set to
**Asks me first** returns a waiting request with a link for you to approve in Louvain.

## Skills

Louvain's server also provides skills over MCP, starting with **Answer from Louvain** (`answer-from-louvain`): how to
search, read, cite and say plainly when Louvain can't confirm something. A skill reads nothing on its own. Clients that
speak only an older MCP revision see the tools and no skills.

## Limits

- A question is at most 4,000 characters.
- Each person has a per-minute answer rate shared by every assistant they connect. Over it, the tool returns an error
  saying how long to wait.
- Only `louvain_ask` counts against the workspace's monthly answer allowance.

The numbers, and the settings that change them, are in Louvain's **Limits** page once signed in.
