# Blazing Agents concepts

Every Blazing Agents (BA) term you meet while building on BA, in plain words. Each entry says what the thing is, when you need it, and what it is easy to confuse it with. Use these names exactly when you read the SDKs and docs; they mean the same thing everywhere.

## Account and access

### Tenant

Your BA account: you (or your company) building a product on top of BA. Everything you create lives inside your tenant, and nothing is visible across tenants. Your own customers are not tenants.

Not the same as: an end user of your app. BA has no end-user accounts; you label work with your own user IDs instead. See [Attribution](#attribution-userid-and-metadata).

### API key

The bearer credential your backend uses to call BA. Without `forUser`, a key reaches everything in your tenant: every agent, session, and file. Each key has an access level chosen at creation that never changes. A read key (`ba_read_...`) can read everything and run agents, chat, and Tasks, but cannot create, change, or delete anything; it still spends credit and creates sessions. A full key (`ba_full_...`) can do everything. A write with a read key fails with `insufficient_scope` (403). Create, name, and revoke keys in the dashboard (at most 5); an API key cannot list, create, or revoke keys, including itself. Read it from `BLAZING_AGENTS_API_KEY` on your server and never ship it to a browser or mobile app.

Not the same as: a Provider key (your model account key) or a per-user token. BA has no key that is safe in client code, so your backend decides which user may reach which agent.

## Models and agents

### Provider

Your saved model account credential: a name, a provider type (such as `openrouter`), an optional base URL, and your model API key. BA stores the key and never returns it; responses show only its last four characters. You need at least one Provider before any agent can answer, because model calls run on your own model account (bring your own key).

Not the same as: a model. The Provider is the account; the agent picks the model identifier (such as `openai/gpt-6-luna`) that runs on it.

### Agent

The reusable setup behind every answer: Provider and model, instructions (system prompt), built-in tools, MCP Connections, tool approval policies, Skills, and one attached Workspace. Create it once and call it by ID (`ag_...`) from chat, one-off generation, tasks, and chat bots. An agent with no Provider and model can be saved but cannot answer. You can disable an agent to refuse new turns without deleting it.

Not the same as: a Session. The agent is configuration; a session is one conversation with it.

### Agent configuration snapshot

The Agent settings saved with a Session at its first Turn or with a Task run when queued. It includes the model, instructions, tools, approval policies, and compaction settings. Later Agent edits affect new work; existing Sessions and queued runs keep their saved settings. MCP attachments are the exception: a Turn receives a saved Connection only while the Agent still attaches it, so detaching takes its tools from existing Sessions too, and a Connection attached later reaches only new work. A saved approval override is skipped while the Skill or Connection that supplied its tool is gone. Read `agentConfig` with `sessions.get()` or `tasks.getRun()`, including before a Task run has a Session.

Not the same as a copy of every dependency. Provider keys, MCP credentials and connection details, Workspace attachment, Skills, and Memories use their current state. Local callback functions come from each SDK request; pass them again on the approval continuation call.

### Admin Agent

A BA-managed agent that every tenant gets automatically. It powers BA's built-in assistant for managing your tenant. You choose its Provider, model, and thinking level; BA controls everything else, so you cannot rename, disable, or delete it, change its instructions, tools, or avatar, give it tasks, or connect it to Slack or Telegram (`admin_agent_managed`). It shows up in `agents.list()` next to your own agents, so keep your own record of the agent IDs your app created instead of treating every listed agent as yours.

Not the same as: an agent for your product. Build your own agents for your users.

## Conversations and turns

### Turn

One run of an agent, whatever started it: a chat message, a one-off completion or structured-output call, a task run, a chat bot message, or a continuation after a tool approval. Every turn is checked against your model spending limits before it runs and metered after, even if it fails or is stopped. A chat turn saves its messages only when it finishes. A failed or stopped turn saves nothing, except that a model spending limit stop keeps the output completed before it. Read the whole stream.

Not the same as: a Session. A session holds many turns; one-off generation runs a turn with no session at all.

### Session

One stored conversation with one agent, identified by `ss_...`. BA returns the ID on the first chat call; pass it on the next call and the agent continues with the saved conversation context, so your backend never stores or replays messages. You need sessions for chat. A session keeps the [Agent configuration](#agent-configuration-snapshot) from its first Turn. When you delete a session you choose whether its Artifacts go too (`deleteArtifacts`).

Not the same as: Memory. A session is one conversation; memories carry facts across conversations.

### Session fork

A new idle Session copied through a selected accepted assistant reply (`branchable: true`). It keeps the source's saved Agent configuration. Continue with the child Session ID. See [Add a requested fork](recipes/chat-in-your-app.md#add-a-requested-fork).

### Session input (steer)

A user message your client sends to a running turn through the session's inputs resource, identified by your own `requestId`. The message joins the running turn as soon as the agent can take it, and BA returns a receipt. BA holds no queue: a message that cannot steer waits in your own client. See [Add chat to your app](recipes/chat-in-your-app.md#how-it-works) for receipt states and the client-held queue.

Not the same as: a chat message sent with `chat()`. That starts a turn now and fails with `session_busy` while the session is busy; a steer joins the running turn instead.

### Prompt

A saved message template with `{{variables}}`, used in place of a literal message on any generation call. Use one when your app sends the same kind of request repeatedly and you want to edit the wording without redeploying. Only the filled-in text enters the transcript.

Not the same as: the agent's instructions (system prompt). Instructions shape every turn; a Prompt is the input for one turn.

## What the agent knows and keeps

### Skill (runtime Skill)

A folder with a `SKILL.md` and optional supporting files that teaches one agent one workflow, such as drafting release notes. The agent sees only each skill's name and description until a task matches, then loads the full instructions. Use skills to add long, specialized instructions without paying for them in every prompt. A skill is attached to exactly one agent; copying it to another agent makes an independent copy. Skill files never appear in the Workspace, so `bash` and the file tools cannot reach them; the agent opens them with `activate_skill` and `read`. Up to 100 skills per agent; see [Limits](limits.md).

Not the same as: this coding-agent skill. This document is a skill for your coding agent (Claude Code, Codex, Cursor) so it can build on BA. Runtime Skills are uploaded to BA and used by your BA agents while they serve your users. Also not the same as a tool: a skill teaches how, a tool acts.

### Memory

A short text note an agent keeps across sessions, such as "prefers concise status updates". A note can be general to the agent or scoped to one end user by `userId`. The agent saves and searches notes itself with memory tools such as `save_memory` and `search_memories`, or you turn on `memoryInjectionEnabled` so the newest notes, up to 4,000 words, start every turn. Each agent has one pool of 500 notes shared by all its end users; the least recently used notes are evicted silently when it is full, and the notes are deleted with the agent. An unscoped turn with a `userId` sees the general notes plus that user's; a `forUser` turn sees only that user's notes.

Not the same as: session history, a knowledge base, or files. Memory is small facts, not documents.

### Workspace

A file system and shell (`/workspace`) attached to an agent. Several agents can share one, and every session of every attached agent runs in the same `/workspace`, with no separation per session or per end user. On a shared agent without `forUser`, one end user's turn can read files another end user's turn wrote. Give users their own agent and Workspace when they must not see each other's files. The agent uses it only through the file tools you turn on, such as `read`, `write`, and `bash`. Compute starts on the first file or shell operation and is billed while the workspace runs; creating one is free. The workspace stops after about 10 minutes without an operation. `bash` runs each command as a job that is never killed for running long: it returns when the command exits or after `yieldMs`, and the agent follows it with `bash_output`, `bash_write`, or `bash_kill`.

Pick the tier when the workspace is created; it never changes:

- **Core** (default, 256 MiB memory, about 1.3 GB free disk). Files are lost when the workspace stops. Use it for scratch work inside one conversation.
- **Plus** (4 GiB memory). Files are saved at a controlled stop, such as the idle stop or a network policy switch, and come back on the next start. Use it when a later Session or Task run must find the files. Running processes do not come back, and a crash loses changes since the last save. Saved files are discarded after 29 days without use.

Both tiers start with Python 3.13, Node.js 24 with `tsc`, and common shell tools (bash, git, curl, jq, ripgrep, zip). There is no Go toolchain or C compiler; the agent installs anything else itself, and on Core it reinstalls after every stop.

Creating an agent without `workspaceId` gives it a new Core workspace. Pass `workspaceTier: "plus"` to get Plus; it cannot be combined with `workspaceId`. To change tier, create a new workspace and attach it; files are not copied. Plus is a convenience, not storage: a failed save also starts the next run empty. Anything your app or users must keep belongs in an Artifact. Switching the network policy between unrestricted and restricted stops a running workspace, which loses Core files.

Not the same as: an Artifact. Workspace files are the agent's scratch space; your app cannot fetch them directly.

### Artifact

A finished file the agent deliberately publishes from its Workspace with `publish_artifacts` during a chat session or task run. Your app lists artifacts and gets a short-lived download URL to hand to a browser. Every publish creates a new artifact, and artifacts can outlive the agent and session that made them if you keep them on delete.

Not the same as: any file in the Workspace. Only published files are Artifacts, and stateless generation cannot publish.

## Tools

### Built-in tools

Ready-made abilities you switch on per agent, one tool at a time, by listing tool names in `tools`. Any subset is valid. The tools, by group:

- **Files** (run in the Workspace): `read`, `write`, `edit`, `grep`, `glob`, `bash`, `publish_artifacts`.
- **Planning**: `write_todos`.
- **Memory**: `save_memory`, `get_memory`, `search_memories`, `update_memory`, `delete_memory`.
- **Web**: `web_search`, which costs Usage credit per successful search. See [Search the web](recipes/web-search.md).

Each tool in the SDK catalog has tags. The first is its group (`files`, `planning`, `memory`, `web`). A file tool also has one access tag: `file_read` (`read`, `grep`, `glob`) never changes Workspace files, `file_write` (`write`, `edit`) changes them, and `execute` (`bash`) runs any command. For a read-only agent, select only `file_read` file tools and leave out `bash`, which can do anything a `file_write` tool can. `publish_artifacts` has no access tag.

Tags and groups only describe tools; `tools` never accepts a tag or group name. A new agent has no built-in tools; without tools, attached MCP Connections, or backend functions on the chat request, it can only talk. The `tools` list you send replaces the whole selection, and each name can appear once. An agent with Skills also gets `activate_skill` and a `read` that opens Skill files; that `read` opens Workspace files only when `read` is in `tools`.

Not the same as: MCP tools, which come from MCP Connections, or backend functions, which your backend attaches to a chat request.

### MCP Connection

A saved link from your tenant to a remote MCP server (Streamable HTTP), including its credential. Save it once, then attach it to any agent through `mcpConnectionIds` to give that agent the server's tools. Use it to let agents call your own services or third-party APIs. BA stores the credential and the agent's shell never sees it.

Not the same as: a Chat Connection (a Slack or Telegram bot). Attaching a connection makes tools available; it does not grant permissions or skip tool approval.

### Backend function

A function in your own backend that a chat agent can call. You attach a map of them to one `chat()` call (`defineFunction` in TypeScript); BA shows the model only each name, description, and input schema, and your SDK validates the input, runs the handler, and submits its JSON result. Functions are attached per request, never saved on the Agent, and exist only in interactive chat, including the `continueChat` call that continues a Turn after an approval pause.

Not the same as: an MCP Connection, whose tools live on a remote server and also work in Tasks, stateless generation, and Slack or Telegram.

### Tool approval

The rules for which tool calls run freely, are blocked, wait for a person, or are reviewed by the model first. Each agent has one policy for chat (`approvalInChat`) and one for tasks (`approvalInTasks`), each with a default mode (`full`, `deny`, `manual`, `auto`) and per-tool overrides. When a person must decide, the chat turn pauses; your backend sends the decision and streams the resumed answer. Only interactive chat can wait for a person; in tasks and one-off generation such calls are blocked.

`auto` review runs on the agent's own model unless you set `autoApprovalModel` (`auto_approval_model` in Python) to a smaller model from the same Provider; `null` uses the agent's model again. The agent needs a Provider and a model first. BA checks the review model against the Provider's model list, as it checks `model`. Changing `providerId` without sending `autoApprovalModel` resets it to `null`. Review tokens count toward the turn's usage and spending limits. Recommended review models:

| Provider type | Review model |
| --- | --- |
| `openai` | `gpt-6-luna` |
| `anthropic` | `claude-haiku-5-5` |
| `openrouter` | `openai/gpt-6-luna` or `anthropic/claude-haiku-5.5` |
| `vercel_ai_gateway` | `openai/gpt-6-luna` or `anthropic/claude-haiku-5.5` |

For `google` and `custom` Providers, pick a small, fast model the Provider lists. The table is a recommendation that BA updates when vendors ship new small models; an agent keeps the value it was set to. See [choose the review model](https://docs.blazingagents.com/agents/tools/tool-approvals#review-model).

Not the same as: access control for your users. Your backend still checks who may decide.

## Background work

### Task

A saved background job: an agent, a fixed prompt, and an optional schedule (`tk_...`). Use a task when work should run without a user waiting, such as a nightly report. A task holds no results itself; each execution is a Task run.

Not the same as: a Turn or a Session. A task is a definition you run many times.

### Task run

One background execution of a task (`tr_...`), started on demand or by its schedule. It moves through `queued`, `running`, then `succeeded`, `failed`, `canceled`, or `blocked`, and gets a fresh session holding its transcript. `blocked` means a spending limit or billing check stopped it before running; it is not a failure. A task has at most one active run, and you pass an idempotency key so retries do not start duplicates.

Not the same as: a chat session. You poll or read a run later instead of streaming it to a user.

### Schedule

The clock on a task: `once` at a set time, `interval` every N milliseconds (at least one minute), or `cron` in a timezone. Each fire starts a task run. A fire that lands while a run is active is skipped, and missed times are not caught up later.

Not the same as: a separate cron job resource. A "cron job" in BA is just a task with a schedule.

## Channels

### Chat Connection

A link from one Slack app or Telegram bot to one of your own agents, never the Admin Agent. BA receives the messages, keeps a session per native conversation, posts replies, and shows tool approval buttons in the chat. Use it when your users should talk to the agent inside Slack or Telegram instead of your own UI. You supply your bot's credentials. Its turns carry no API key, run with full authority and no end-user scope, and take a `userId` that names the person in a direct message but the whole thread in a shared conversation. Anyone who can reach the bot can talk to it.

Not the same as: an MCP Connection, which gives an agent tools rather than a place to chat.

## Users, usage, and limits

### Attribution (`userId` and `metadata`)

A label you stamp on resources and turns to say which of your end users they are for: an opaque `userId` string you choose plus optional `metadata`. Set it when you create an agent, workspace, prompt, task, or memory, or on a turn (a session takes the label of its first turn); a `userId` never changes once set, and you can filter lists and usage by it. An empty `userId` means a tenant-level resource. Use it so you can list one user's sessions and bill or report per user without your own mapping tables.

A body or filter `userId` alone does not change permissions. For user-owned resources, derive the ID from verified sign-in and use `client.forUser(userId)`. BA enforces that scope on supported reads and writes. An unscoped API key retains Tenant-wide access. See [multi-user apps](recipes/multi-user-apps.md).

### Usage

The token, request, and duration counts BA records for every turn, automatically. You query it by day and group it by agent, model, session, or `userId` to build dashboards or bill your own customers.

Not the same as: your BA bill or plan credit. Usage is what your turns consumed; model costs are billed by your own Provider account.

### Model spending limit

An optional estimated dollar allowance for one agent or for the whole tenant that resets on a schedule you choose. BA checks it before each model request; once it is spent, chat and generation calls fail with `model_spending_limit_exceeded` (HTTP 429) and task runs end as `blocked`. It is a safety valve against runaway loops: with no limit spending is unlimited, and a turn already running may overshoot by one request, plus each request whose cost is unknown until its usage is looked up after the turn. See [model spending limits](recipes/usage-dashboards.md#model-spending-limits).

Not the same as: your plan, usage credit, or rate limits. A spending limit is one you choose, not one BA sells you, and it counts model tokens only.

## How they fit together

```text
Tenant ── API key (your backend only)
  │
  ├─ Provider (your model key) ◄─────────────┐
  ├─ MCP Connection (remote tools) ◄─────────┤ referenced by
  ├─ Workspace (/workspace files) ◄──────────┤
  │                                          │
  ├─ Agent (current configuration) ───────────┘
  │    ├─ Skills, Memory, built-in tools, tool approval rules
  │    ├─ Session (saved agentConfig) ── Turns ── Artifacts, tool approvals
  │    │    └─ Session inputs (steer receipts) ── the running Turn
  │    ├─ Task (+ Schedule) ── Task runs (saved agentConfig) ── fresh Session ── Turn
  │    └─ Chat Connection (Slack/Telegram) ── Sessions ── Turns
  │
  ├─ Prompt (template used on any generation call)
  ├─ Admin Agent (managed by BA)
  └─ Usage (per Turn, by agent/model/session/userId) ── checked against spending limits

Attribution (userId, metadata) labels Agents, Workspaces, Prompts, Sessions,
Tasks, Task runs, Memories, Artifacts, and Usage so you can filter per end user.
```

Every path ends in a Turn: that is the unit BA runs, meters, and checks against your spending limits.

## Go deeper

- [Getting started](getting-started.md) to make your first agent answer.
- [Why Blazing Agents](https://docs.blazingagents.com/why) for when BA fits and when it does not.
- [Agents](https://docs.blazingagents.com/agents/agents), [Sessions and turns](https://docs.blazingagents.com/platform/sessions-and-turns), and [Tenancy and attribution](https://docs.blazingagents.com/platform/tenancy-and-attribution) for full detail on the core pieces.
