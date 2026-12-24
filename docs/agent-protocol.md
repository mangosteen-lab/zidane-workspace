# Agent protocol v1

Agents create an outbound JSON WebSocket connection to `/ws/agent`. Every frame has a
`type`, `protocol_version: 1`, and `message_id`; registered agent frames also identify the
agent. A frame may be at most 2 MiB.

## Registration and rotation

The first `REGISTER` contains the bootstrap registration `api_key`, identity metadata,
capacity, and capabilities. The server returns `REGISTERED` with `agent_id` and a rotating
`session_token`. The agent stores this token with owner-only permissions.

On reconnect, `REGISTER` sends that session token. The server atomically consumes it and
returns a replacement, preventing replay. An invalid/expired session returns
`auth.invalid_session`; the agent removes it and retries with its bootstrap key. Revoking
the registration key invalidates every session derived from it.

Removing an agent in the console (`DELETE /api/v1/agents/{id}`) sends it `ERROR` with
`agent.removed` and closes the socket. The removal is recorded against the key and the name
the agent registered with, so the bootstrap-key `REGISTER` it would otherwise fall back to
is refused with the same code; on it the agent stops reconnecting and stays idle. The key is
not revoked, since other agents may share it — a key created afterwards, or another name,
registers normally. A removal recorded after the agent's session had expired (key unknown)
matches the name with any key created before the removal.

## Server-to-agent frames

| Type | Purpose |
| --- | --- |
| `PING` | Heartbeat request |
| `PROMPT` | Start a Pi session for a delivery/conversation and optional LLM profile |
| `CANCEL_PROMPT` | Abort an active delivery |
| `APPLY_AGENT_INFO` | Persist name/description and update the live parallel-session capacity |
| `APPLY_STATE` | Apply config-map values and encrypted-secret key/value maps |
| `APPLY_RESOURCE` | Update a skill, soul, memory resource, or knowledge resource |
| `LLM_AUTH_START` | Start a Pi-owned API-key or OAuth provider login |
| `LLM_AUTH_INPUT` | Answer a provider-owned interactive login prompt |
| `LLM_AUTH_CANCEL` | Abort an active provider login |
| `APPLY_KNOWLEDGE_SOURCE` | Configure and immediately synchronize a connector |
| `REMOVE_KNOWLEDGE_SOURCE` | Remove connector, credential, chunks, and index entries |
| `MEMORY_QUERY` | Search agent-local durable memory |
| `MEMORY_STORE` | Add agent-local durable memory |
| `MEMORY_DELETE` | Delete one agent-local memory |
| `COMPACT_THREAD` | Summarise a thread into memory, then drop its session and workspace |
| `DELETE_THREAD` | Drop a thread's session and workspace |
| `TASK_REPORT_ACK` | The thread for a `TASK_REPORT`'s `conversation_id` is recorded; the agent stops re-sending it |
| `AGENT_DATA` | List or CRUD agent-local skills, config maps, write-only secrets, or LLM profiles, import account resources, and refresh the imported copies |
| `EXPORT` | Create an archive and upload it through a one-time URL |
| `IMPORT` | Download, validate, and optionally apply an archive |
| `ERROR` | Protocol or authentication failure |

## Agent-to-server frames

| Type | Purpose |
| --- | --- |
| `PONG` | Heartbeat with capacity, uptime, memory, CPU, and load telemetry |
| `LOG` | Redacted structured log entry |
| `PROMPT_EVENT` | Incremental text or tool event |
| `PROMPT_DONE` | Completed, cancelled, or failed final result; a failure names its `reason` |
| `BUSY` | Delivery refused, with a `reason`: `capacity` or `conversation` |
| `AGENT_INFO_APPLIED` / `AGENT_INFO_REJECTED` | Basic-information update result |
| `STATE_APPLIED` / `STATE_REJECTED` | Desired-state result |
| `RESOURCE_APPLIED` / `RESOURCE_REJECTED` | Resource update result |
| `LLM_AUTH_EVENT` | Safe OAuth URL, device code, information, or progress update |
| `LLM_AUTH_PROMPT` | Provider-owned select, text, or manual-code prompt |
| `LLM_AUTH_DONE` | Login completion status without credential material |
| `KNOWLEDGE_SYNCED` / `KNOWLEDGE_SYNC_FAILED` | Connector refresh result |
| `MEMORY_RESULT` | Memory RPC result, including `reply_server` when cross-replica |
| `THREAD_COMPACTED` / `THREAD_COMPACT_FAILED` | Compaction result, with the memory id and summary |
| `THREAD_DELETED` / `THREAD_DELETE_FAILED` | Thread removal result |
| `TASK_REPORT` | A finished scheduled run: its prompt, its report, and the conversation id that resumes its session |
| `CONNECTOR_STATUS` | A connector's health check changed: `failed` or `recovered`, with the redacted detail |
| `ACCOUNT_SYNC_REQUEST` | Ask the control plane for the account resources this agent may see |
| `REACT` | Put an emoji on the message this delivery is answering, or take one off |
| `AGENT_DATA_RESULT` | Agent-local storage RPC result; secret values are never included |
| `EXPORT_READY` | Archive upload result and manifest |
| `IMPORT_DONE` | Archive validation/import result |

## Delivery behavior

Direct chat routes to one agent and stays in one conversation per agent, because the
agent derives its Pi session and workspace from `conversation_id`; a per-prompt id would
restart the session on every message. Group chat passes the room id for the same reason.
Resetting a direct chat allocates a new conversation, which the agent answers in a fresh
workspace. Group chat dispatches only when the user or an agent
mentions `@all`, an exact `@agent-name`, or an agent ID. Agent replies can mention another
agent, creating a collaboration chain. The server caps a trace at four hops and twenty
deliveries and carries a visited list to prevent loops.

Prompts are idempotent by delivery ID inside an active agent process. When capacity is
full the agent returns `BUSY` with `reason: "capacity"`; it never silently queues
unbounded work. A second prompt for a conversation that is already running is
refused the same way with `reason: "conversation"` — a session is derived from the
conversation id, so running two at once would put two Pi sessions over one
workspace and one session history. Text and tool
events are persisted by the control plane, while full Pi state remains agent-local.

## LLM authentication

The agent advertises each Pi provider's models, authentication methods, and configured
status during registration. The web flow is provider, authentication, then model. API
keys originate in an encrypted Zidane Secret and cross the authenticated agent channel
once; they are never included in an HTTP response or authentication-flow record. OAuth
access and refresh tokens are written only to the agent's local Pi credential store.

Provider login remains interactive. Pi emits a select/text/manual-code prompt or an
OAuth/device-code event, the server stores only that short-lived safe interaction state,
and the browser polls it. Prompt answers are forwarded without being persisted. Flow
records expire from MongoDB after twenty minutes.

## Agent-local storage

Agents advertise `agent_storage.version: 8` with the supported resource types. The
server sends `AGENT_DATA` with a request ID and one of `skill.*`, `config.*`, `secret.*`,
`llm.*`, `cron.*`, `follow-up.*`, `connector.*`, or `account.refresh`; the agent returns `AGENT_DATA_RESULT`, which
supports the same cross-replica `reply_server` routing as memory RPCs. Version 2 was the
first to carry secrets as key/value maps, to accept `skill.import`, and to accept
`account.refresh`. Version 3 adds `llm.list`, `llm.create`, `llm.update`, `llm.delete`,
and `llm.select`. Version 4 adds `cron.list`, `cron.create`, `cron.update`, `cron.delete`,
and `cron.run`. Version 5 adds `skill.adopt`. Version 6 adds `follow-up.list` and
`follow-up.cancel`, which is how a console shows that a conversation is being watched and
calls it off. Version 7 adds `connector.list`, `connector.get`, `connector.create`,
`connector.update`, `connector.delete`, and `connector.verify`. Version 8 answers
`account.refresh` with the skill edits the agent has to hand back — see below. The
server refuses each operation against an agent advertising less than the version that
introduced it.

### Reporting a refused prompt

`PROMPT_DONE` with `status: "error"` carries **`reason`** — one of `rate_limit`,
`quota`, `overloaded`, `auth`, `no_model` or `error` — the provider's own `error` text,
already redacted, and `retry_after_seconds` when the provider asked for a wait.

The reason exists because the text does not answer the only question a person has.
"429 Too Many Requests: too many requests" says nothing about whether to wait, fix a
credential, or top up an account, and a provider's `RESOURCE_EXHAUSTED` is another's
`429`. `describeFailure` in `prompt-failure.mjs` classifies it on the agent, where the
error object still has its status code; `429` is tested before anything else, because a
rate-limit body routinely mentions a quota and calling that a billing problem sends
somebody to the wrong page. A `cancelled` prompt is not a failure and carries no reason.

The control plane records the failure as a **message with `kind: "prompt_failed"`**,
where the reply would have gone — the thread that asked, or the room — with
`outcome: "error"` and the reason as its `subject`. Nothing is dispatched from it: a
failure is not a hand-off. Until this, a reply was recorded only when there *was* one,
so a provider refusing to serve the request was indistinguishable from an agent that
had simply gone quiet.

### Asking for account resources

A person who adds a skill or rotates a credential expects agents to pick it up, and
until the agent asks, nothing does. So the agent asks — on `REGISTERED`, because a
reconnect is when it is most likely to be out of date, and then on its own timer
(`ZIDANE_AGENT_ACCOUNT_SYNC_MINUTES`, six hours by default, five minutes at the
shortest; `ZIDANE_AGENT_ACCOUNT_SYNC=false` turns it off).

`ACCOUNT_SYNC_REQUEST` carries only a `reason`, for the log. The server answers with the
same `account.refresh` that `POST /agents/{id}/account-sync` sends, built by the same
function, so a timed sync and a clicked one can never disagree about visibility.

**The timer is the agent's.** The control plane still runs no scheduler: it is answering
an inbound frame, exactly as it does for `TASK_REPORT`. Nothing on the server knows what
time it is.

### Handing an edit back

A sync is two-way for skills. Each account skill travels with a `version` that counts
its content changes, and the agent records it beside the copy along with `base`, the
fingerprint of the content the two levels last agreed on. That is enough for the agent
to tell a stale copy from an edited one, and it decides per skill:

| on the agent | in the account | what happens |
| --- | --- | --- |
| identical | — | the version is recorded, nothing is written |
| untouched | newer | the account's content is written, as it always was |
| edited | unmoved | the edit is offered in the reply's `skills.push` and the file stands |
| edited | also moved | neither is discarded: the file stands, marked `conflict` |

`skills.push` entries carry `source_id`, `content`, and `base_version` — **no name**. A
row's name is account state, unique across the account, so a rename travels down only,
and this path cannot collide two skills into one. The server applies each entry as a
compare-and-set against `base_version` and bumps the row; anything stale is refused and
becomes a conflict on the agent when the newer row reaches it.

Adopting an edit moves the row, so the server sends **one** further `account.refresh`
to settle the new version. That round finds the agent's own text already in place, has
nothing to push, and ends. Two deliveries per sync at most.

An agent also asks shortly (~5s, coalesced) after a local edit to a skill it imported,
rather than holding it until the timer is due. Still the agent's timer, still no
scheduler on the control plane.

The server **must not await** that RPC in the socket's receive loop. `account.refresh`
is answered by the same socket, so awaiting it means the loop cannot read the reply it
is waiting for: the sync deadlocks until the request times out and every later frame
from that agent queues behind it. It is spawned instead.

### Reporting a lapsed credential

A connector carries a declarative health check, and the agent runs it on its own timer —
as it does the crontab and its check-backs. The control plane gains no scheduler here: it
is told only when something changed, in a `CONNECTOR_STATUS` frame naming the connector,
the transition (`failed` or `recovered`), the previous and current state, and the detail,
**already redacted on the agent** since a failing probe is exactly where a credential
comes back in an error body.

Only edges are reported. A connector that has been failing for days is still failing, and
saying so every six hours trains people to ignore it; a connector nobody finished setting
up reads as `unconfigured` and never reports at all.

The server records the frame as a direct message on the agent's own stream carrying
`kind: "connector_status"` and an `outcome`, which the console already renders as an
event card rather than as speech — the same path a scheduled run's report takes, so no
notification machinery exists for this. Unlike a task report there is no thread: a broken
token is not a conversation to resume. Recording is idempotent on the connector and the
check's timestamp, so a frame redelivered after a reconnect posts nothing twice.

`POST /api/v1/agents/{id}/skills/{skill_id}/publish` copies an agent's own skill up to
the account, or pushes its edits back to the row it came from — which of the two follows
from the id the skill carries. A new row is created with that same id and is visible to
the publishing agent alone until it is widened. The route then sends `skill.adopt` so the
agent's copy names the row it now belongs to and the next sync updates that directory
instead of importing a second copy of it; an agent too old for the operation keeps its
own id, which the new row has just taken, so that sync still matches. The response
reports `outcome` and whether the copy was `linked`.

## Scheduled tasks

A crontab entry is agent-private, like memory: it lives in `crontab/tasks.json`, its
history in `crontab/history.json`, and both travel with a portable archive. The control
plane stores nothing and schedules nothing — every `/api/v1/agents/{id}/crontab` route is
a synchronous `AGENT_DATA` relay, so an offline agent has an unreadable schedule rather
than a stale one served from the server.

The agent evaluates standard five-field cron **in UTC** on a 30-second tick, claiming the
minute in `history.json` before the first run starts so a slow task is not fired twice and
a crash mid-run does not replay it. A minute missed while the agent was offline is never
made up: a nightly job resumes at its next firing rather than running at breakfast.

Execution is silent *while it happens*. A scheduled run emits no `PROMPT_EVENT` and no
`PROMPT_DONE`, so nothing it does streams into a room, thread, or direct message; a `LOG`
frame and the task's own history are the only trace until it is over. It runs in
`workspaces/cron-<task-id>-<run>` under a session of its own, and it is deliberately
outside `config.capacity` — a nightly task must not be refused because someone is
chatting. `CronScheduler` bounds it
instead (`ZIDANE_AGENT_CRON_CONCURRENCY`, default 3); work over the bound waits in a FIFO
queue rather than being dropped, since a daily task that lost its slot would lose the
whole day. One queue entry per task — a schedule that fires faster than it runs does not
stack up copies of itself — and a task is re-read when its slot comes, so one edited,
paused, or deleted while it waited is honoured as it stands. Only a full queue (100
entries) drops a firing. A task that names skills is staged a directory containing only
those, so an unattended run cannot reach for a skill the schedule never authorised.

`cron.run` starts a task immediately whatever its schedule says, and answers with
`{started, queued}` rather than the outcome — the run outlives the RPC. `cron.list`
annotates each task with `running` and `waiting`, and `cron.progress` returns the live
output and tool steps of a run in flight, because a run reports itself only through
history, which lands when it is already over. Progress is *reported*, never emitted: it
crosses the agent channel on request and still reaches no chat surface.

History keeps exactly two entries per task — the newest success and the newest failure —
and discards everything else, since a schedule firing every minute would otherwise fill
the agent's disk with transcripts nobody reads.

### Reporting a finished run

Scheduled work is the work nobody watched, so when a run ends the agent hands it over in
a `TASK_REPORT`: the task's id and name, the prompt it was given, its report or its
error, the timings, and the **conversation id the run used**. Both outcomes report —
a failure is exactly when someone wants to pick the session up.

The control plane turns that into a direct message on the agent's own stream saying what
happened, and a thread hanging off it holding the two turns the session actually had: the
prompt as the user turn, the report as the agent's. The thread's id **is** the run's
conversation id, which is the whole point — a reply there is dispatched with that same
`conversation_id`, so the agent reopens the very session and workspace the task ran in
rather than an empty one. Recording is idempotent on that id: a report redelivered after
a reconnect does not open a second thread.

A report is **acknowledged**, not assumed delivered. The server answers `TASK_REPORT_ACK`
with the conversation id once the thread exists (or already did), and until then the agent
re-sends the run's report after every run and on every `REGISTERED`. The outbox is the
history file itself — the newest run of a task, its session, the prompt it was given, and
`reported` naming the session last acknowledged — so neither a frame that reached a socket
the server was already closing nor a restart loses a report. Without it the Schedule page
offers "Resume last run" for a thread that was never recorded.

The run's session and workspace therefore survive it, and the newest run of a task is the
one that keeps them. When the task fires again the agent announces the new session first,
then reclaims the one it replaced and sends `THREAD_COMPACTED` for it — the same signal a
sweep sends, and it means the same thing: the session is gone, work from the transcript.
A superseded run that someone is replying to right now keeps its workspace, and the
control plane's own thread sweep reclaims it in its turn. A report the socket will not
take waits in memory and is flushed on the next `REGISTERED`; it does not survive a
restart, but the run is in history either way.

## Session confinement

Every session — interactive, thread, and scheduled alike — runs with two lifetimes:

| | Where | Lives until |
| --- | --- | --- |
| Work: clones, builds, scratch | `workspaces/<conversation_id>`, and `$TMPDIR` inside it | the conversation ends |
| Tools: installs and configuration | `home/`, as `$HOME` and the `XDG_*` directories | removed by hand |

The split is the point. A workspace is deleted with its conversation, which is what lets
a thread leave nothing behind and what bounds the one workspace a scheduled task keeps —
so a checkout, a build tree, and a temporary file belong there. But a session cannot use
`apt`, and reinstalling the same CLI on every prompt is absurd, so `$HOME` is durable and
shared: `gh auth login` writes `~/.config/gh` once, `~/.gitconfig` survives, and
`~/.local/bin` leads `PATH` so an unprivileged install is on the path by name next time.
One session can therefore shadow a system tool for every session after it; that is the
same trade every shared `~/.local/bin` makes.

`home/` is a *subdirectory* of the working directory rather than the working directory
itself. `auth/`, `config-maps/`, `memory/` and every workspace are then siblings of
`$HOME`, not children of it, so a tool writing to `~/.config` — or a glob over `~` —
cannot reach the agent's credentials by accident. It is also outside the portable
export's roots, so tool state and any token left in it never travel in an archive.

`bash`, `write`, and `edit` are re-registered as custom tools pinned to the workspace (Pi
resolves the name collision in favour of a custom tool, so the allowlist still has to
name them). Installing and configuring happen through `bash`; the file tools stay
confined, and a `write` to an absolute path outside the workspace is refused with a
message the model can act on. `read`, `grep`, `find`, and `ls` are untouched: seeing the
rest of the disk is not what causes the damage.

`AI_AGENT_SESSION_WORKSPACE_DIR` is that workspace's absolute path, exported into every
command the session runs. It is what a skill should read when it needs somewhere to clone
a repository, unpack an archive, or build: a checkout is too large to want in `$TMPDIR`
and too disposable to want in `$HOME`, and a hard-coded `/tmp/<name>` is shared with every
other session in the container and outlives them all. Unlike `AI_AGENT_CONFIG_MAPS_FOLDER`
the image cannot set it — it differs per session and means nothing outside one — and the
same `AI_AGENT_` reservation keeps a config map from repointing it.

## The daily digest

Every completed exchange appends one line to `memory/journal/<date>.jsonl` — what was
asked, the opening of the reply, and which conversation it belonged to. Once a day is
over, the agent asks its own model what that day amounted to and stores the answer as a
memory tagged `daily` and the date.

The journal exists so the digest has something small to read: session transcripts are
the real record, but they are event dumps, far too large to hand a model. Journals older
than fourteen days are pruned once digested.

It runs from a slow timer on the agent, not a schedule — an agent asleep at midnight, or
restarted, catches up on the next tick, one day per tick so a long outage does not
produce a burst of model calls. A digest occupies a capacity slot like any other run, so
being busy simply defers it. `ZIDANE_AGENT_DAILY_DIGEST=false` turns it off;
`ZIDANE_AGENT_DIGEST_INTERVAL_SECONDS` (default 900) sets how often it checks.

## Knowledge

A **knowledge article** is markdown with frontmatter, owned by the account and copied to
the agents that may see it. Articles form a tree through `parent_id`, and each carries
its own images.

```text
knowledge/<id>/<Name>.md
knowledge/<id>/image.png
knowledge/<id>/<sub-id>/<Sub-Name>.md
```

```
---
id: 31e213ef-f7ac-81bf-86dc-d0ba1bfc536e
name: How To Configure NFS Server on CentOS 7
description: A step-by-step guide.
tags: [CentOS, NFS, Linux]
---
![alt text](image.png)

### Server
```

That is the repository layout. On the agent the tree is flattened —
`knowledge/articles/<id>/` with `parent_id` in the frontmatter — because the agent only
ever searches, and nesting would buy it nothing. `account.refresh` carries the articles
an agent may see, replacing its set wholesale, and the agent rebuilds
`knowledge/index.json` from them. That index is what `search_knowledge` has always read,
so the tool is unchanged; it now searches curated articles rather than scraped URLs.

The `github`/`notion`/`confluence`/`http` connectors, `knowledge_sources`, and the
`APPLY_KNOWLEDGE_SOURCE` / `KNOWLEDGE_SYNCED` frames are gone with them.

An agent's `knowledge/articles/` is a replica: `apply` replaces that set wholesale, so
the account stays authoritative over everything it shares. What the agent writes for
itself lives beside it in `knowledge/notes/<id>/<Name>.md` — same file format, same
`index.json`, so `search_knowledge` finds both without knowing the difference — and
`apply` never sweeps that root. A note's id is `note-<slug-of-title>`, which is why
writing the same title again replaces it rather than filing a second copy, and why it
can never collide with an account article id.

Nothing goes *up* from there. A note is the agent's own, an account article is the
account's, and the one crossing is still made from the browser — a memory can be copied
up as an account article, titled by hand, shared with the agent it came from until it is
widened. The memory stays where it is.

## Saving a skill from a session

`draft_skill` is a session tool alongside `remember`: the model supplies a name, a
description of when the skill applies, and the instructions, and the agent assembles the
`SKILL.md` and stores it through the same serialised store the `skill.*` relays write
through. It assembles the file rather than taking one, because Pi parses the frontmatter
as real YAML and skips a skill whose description is missing — a body written straight to
disk would be a skill that silently never loads. Saving a name that already exists
replaces that skill, so refining one does not leave two behind. A session cannot write to
`skills/` any other way: `bash`, `write`, and `edit` are pinned to its workspace.

`draft_knowledge` is its counterpart for reference material: a title, a one-line
description, and the article, written into `knowledge/notes/` and indexed on the spot.
The pair divides by shape rather than by subject — a procedure worth repeating is a
skill, what is true about a thing is an article, and a short fact is still `remember`.
Both are in the default `tools` allowlist; a profile that names its own tools must name
them too.

## Coming back to a conversation

Nothing in Zidane polls anything: the control plane has no scheduler, and a session ends
when its turn does. An agent that started something slow therefore asks to be woken —
`check_back(minutes, note)` stores one pending wake for its own conversation, and the
agent's own timer prompts that conversation again when it comes due.

No frame changes for it, and none is needed. `PROMPT_DONE` is recorded from its
`conversation_id` alone: the control plane looks the conversation up, and an agent reply
on an agent's own stream or on one of its threads is stored there whether or not a
delivery caused it. A wake carries a fresh `delivery_id` that matches nothing, which
deletes nothing and updates nothing.

So a follow-up reaches the person exactly as an answer does — as a message in the thread
they asked in, streamed live from the same event feed. What bounds it lives on the agent:
one pending wake per conversation, re-armed by hand rather than repeating, and the whole
watch bounded from when it started rather than from the last look.

## `$skill` commands

A prompt may open with `$name args…`, meaning "do this with that skill". Nothing about
the frame changes: the control plane relays the text exactly as it was written, because
it has no idea which skills an agent has. The **agent** resolves it in `commands.mjs`,
just before the session is asked anything — the text becomes an instruction naming the
skill, pointing at its `SKILL.md`, and passing the rest as input. Every other installed
skill stays loadable, so a skill that leans on another one still works.

`\watch [minutes] <what>` and `\unwatch` are built in rather than being skills: they start
and stop the follow-up above, and a person who types an interval gets that interval rather
than the one the model would have picked. They take a **backslash**, because `$` means "a
skill of mine" — the sigil decides which list is consulted, and the two never overlap, so
`$watch` is only ever a skill called `watch`.

`\summarize_skill [name]` and `\summarize_knowledge [title]` are built in for the same
reason: they put the conversation away through the agent's own tools. The first asks for
the procedure — when it applies, the steps, what actually worked — and calls
`draft_skill`; the second asks for what is true about the subject, written for somebody
who was not in the conversation, and calls `draft_knowledge`. Either way what the person
typed after the command is the name or title to use, and an empty conversation is
answered with "there is nothing here worth keeping" rather than an empty file. A built-in
is matched through the same normalisation skills get, so `\summarize-skill` and
`\summarize_skill` are one command.

The rule is narrow on purpose. A command is only the first token of a message, and a
`$word` that names no installed skill — or a `\word` that names no built-in — is left
exactly as typed, so `$HOME` and `$5` are ordinary text. What is stored in `messages` is what the person wrote; only the prompt
handed to Pi is rewritten, which keeps a transcript readable as the conversation it was.

`skill.list` carries each skill's frontmatter `description`, which is what lets a console
offer the names while one is being typed.

### Who is speaking in a shared room

A `PROMPT` dispatched in an organization room carries `author`, so the agent can tell the
person it works for from everybody else who can mention it there:

```json
{"type": "user", "user_id": "…", "display_name": "Bob", "is_owner": false}
{"type": "agent", "agent_id": "…", "name": "reviewer"}
```

`is_owner` is computed per target agent. The agent (`runtime.mjs#attributed`) prefixes
the prompt handed to Pi with one bracketed line naming the speaker — after `$skill`
expansion, which only reads the first token — and leaves what is stored and journalled
as typed. A personal room carries no `author`: only its owner is ever in it. An agent
that ignores the field still works; it just cannot tell who is asking.

A relay in a room reaches only agents added to that room, continues in the thread it was
made in, and keeps the `requested_by` of the person whose message started the chain.

## Threads

A **thread** hangs off a single message, the way a Slack thread does, and is its own
continuing Pi session. Its id is the `conversation_id` in the `PROMPT` frame, so the
agent derives `workspaces/<id>` and its session history from it without knowing that
threads exist.

The *main* stream is not a thread. A room's main stream uses the room id as its
conversation; an agent's direct messages use the agent id. Both are one continuing
session, and neither is ever compacted — only threads are.

```text
room / direct message   conversation_id = room id, or agent id
  └── message           the topic that was opened
        └── thread      conversation_id = thread id, own workspace and session
```

**A conversation is a thread from its first message.** `POST /api/v1/agents/{id}/topics`
and `POST /api/v1/rooms/{id}/topics` write the opening message on the main stream, open
a thread on it, and dispatch that first prompt with the thread as its `conversation_id`
— so the answer and every reply after it are in one session. Opening on the main stream
and threading afterwards would split them: the follow-up would reach a session that
never saw the question. Both return the thread, with the `message_id` it hangs off.

The console sends only through those two routes and `POST /api/v1/threads/{id}/messages`.
`POST /api/v1/agents/{id}/prompts` and `POST /api/v1/rooms/{id}/messages` are unchanged
and still reach the never-compacted main-stream session — which is what an agent-to-agent
relay and any other client use.

`POST /api/v1/messages/{id}/threads` opens the thread on a message that does not have
one yet, returning the existing one if there is; a thread reply cannot itself carry a
thread. It is how old history, and a scheduled run's report, become conversations.
`POST /api/v1/threads/{id}/messages` replies in one: a direct thread goes to its own
agent, and a room thread dispatches by mention — falling back to the agent whose
message the thread hangs off, since replying to an agent means replying to it.

A reply in a room thread that mentions nobody goes to **whoever answered last** in that
conversation — the newest agent turn, falling back to the message the thread hangs off —
so talking to an agent does not mean naming it again in every sentence. A mention still
decides when one is there.

While an agent has a room message in hand it marks that message: the control plane adds
its id under `messages.reactions["👀"]` when the prompt is delivered and takes it off on
`PROMPT_DONE` or `BUSY`. Nothing is asked of the agent for this; it is drawn from the
delivery it already reports.

People react too, through `POST /api/v1/messages/{id}/reactions` and
`DELETE …/reactions/{emoji}` — anybody who can read the message, removing only their own
mark. Every reaction comes back named (`{id, name, kind}`), because a room has agents and
people marking the same message and an id says neither which it is nor what to call it.

An agent can also mark it itself, in whatever emoji it likes, with
`REACT {delivery_id, emoji, remove?}` — its `react` tool, which a session reaches for
while it works ("building", "found it", "blocked"). It names a delivery, never a message
id, so an agent can only ever mark what it was actually asked; `valid_emoji` refuses
anything with a letter, digit, space, dot or dollar in it, and a message holds at most
twelve distinct marks. What the agent put there stays until it takes it off — leaving it
is itself something it said.

Both sides of every exchange are written to `messages`, scoped by `room_id` or
`agent_id` and carrying `thread_id` when they are replies. `agent_events` still carries
a reply as it is being written, and still expires; `messages` does not.

### Queueing and retention

A refused delivery is **queued, not dropped**: on `BUSY` the control plane parks it and
re-sends it when that agent next reports `PROMPT_DONE`, skipping any thread that is
already running. So `capacity` bounds concurrency without losing work.

An agent keeps at most `capacity * ZIDANE_THREADS_PER_SLOT` (default 10) live threads.
Past that, the oldest thread with no work in flight is sent `COMPACT_THREAD`: the agent
summarises it with its own model, writes the summary to durable memory, and deletes
`sessions/<id>.json` and `workspaces/<id>`. The thread becomes `compacted` — its
transcript in `messages` is untouched, only the session is gone.

Prompting a compacted thread **revives** it: the agent is sent its own summary plus the
last 20 messages as leading context, ahead of the new prompt. Compaction that fails
leaves the thread live and is retried on the next sweep, so a bad model call never
destroys history.

## LLM profiles

**The agent owns its LLM profiles outright.** MongoDB holds no copy, no
`llm_profile_id`, and no record of which profile is selected — a profile survives the
control plane losing its database entirely, and the same agent binary can be pointed at a
different deployment without losing how it talks to a model.

A profile lives in `config/llm-profiles/<id>.json`, and `config/default-llm-profile.json`
names the selected one. It carries **no credential**: `secret_name` and `secret_key` refer
to one of the agent's own secrets under `secrets/`, resolved at prompt time. So a
profile write crosses the control plane with nothing sensitive in it, and a `PROMPT` frame
carries at most a `profile_id` — the agent resolves everything else from disk.

OAuth credentials were already agent-side and are unchanged: Pi writes them to
`secrets/pi-auth.json`, and the server keeps only ~20-minute flow status.

A config map write may send a **null** for a secret value name, which keeps whatever is
already stored for it. That lets an edit go through without re-entering a credential the
browser is never allowed to read back. The same convention applies to
`PUT /api/v1/config-maps/{id}` on the control plane.

Skills are discovered recursively from the agent's `skills/` directory. A managed skill
records its origin in `.zidane.json`, so an imported account skill can be recognised,
refreshed in place, and removed when it stops being shared; a skill placed in the
directory by hand carries no such record and is never touched by a sync.

A config map is one JSON record per map:

```text
config-maps/<name>.json
config-maps/.env
```

```json
{
  "title": "Confluence",
  "description": "…",
  "normal_values": { "CONFLUENCE_URL": "https://example.atlassian.net" },
  "secret_values": ["CONFLUENCE_TOKEN"]
}
```

`normal_values` are merged, in creation order, into the effective configuration at
`config/applied.json` and exported to the process environment. `secret_values` holds
**names only** — the record never contains a value. A name resolves from `process.env`,
seeded at startup from `config-maps/.env`; an environment variable set by the deployment
always wins over the file.

The account is the source of truth for secret values. They are stored Fernet-encrypted
in MongoDB and decrypted only to cross this channel — on `config.import`,
`account.refresh`, and `APPLY_STATE` — where the agent writes them into `.env`. A list
response reports each name and whether it currently resolves, never the value.

`AI_AGENT_CONFIG_MAPS_FOLDER` names the directory for a skill that has to find it, and
`AI_AGENT_KNOWLEDGE_FOLDER` does the same for the knowledge under `knowledge/`
(`articles/<id>/` synced from the account, `notes/<id>/` the agent wrote itself, and the
`index.json` over both that `search_knowledge` reads) for a skill that
needs the files rather than a search result. Both are re-asserted from the actual working
directory at startup, so the values the image bakes in cannot be stale for an agent
started elsewhere. Any key beginning `AI_AGENT_` or `ZIDANE_` is reserved: a config map
may not declare one as a secret value, and a normal value carrying such a name is stored
but never exported, so neither can redirect a skill to a directory of its own choosing.

**The agent's own credentials live in `auth/`** — the rotating `session-token`, Pi's
`pi-auth.json`, and each `knowledge-<source_id>` — so nothing a config map declares can
reach them. The earlier `secrets/` store is removed on first start.

## Account resource visibility

An account skill, config map, or secret carries a visibility of `all`, `selected` (with a
list of agent IDs), or `none`. A resource saved before this setting existed is read as
`all`, so narrowing is always an explicit act. The server checks visibility before an
import, a desired-state sync, or any use of a secret as an agent's LLM or knowledge
credential.

`account.refresh` carries every skill, config map, and secret the agent may currently see.
The
agent updates the local copies it already imported, deletes the account-scoped copies
whose source is no longer in the list, and leaves resources it never imported alone. That
is what makes revoking visibility take the value off the agent's disk.
