# Architecture

Zidane separates durable control-plane state from autonomous execution.

```text
Browser ──HTTP──> Zidane Web/nginx ──HTTP──> Zidane Server ──> MongoDB
Agent   ──WSS───────────────────────────────>       │
                                                    └──> Redis
Agent local disk <── Pi sessions, skills, memory, knowledge, soul, crontab, workspaces
```

## Component responsibilities

`zidane-agent` owns execution. Each prompt enters an isolated Pi conversation workspace.
The configured capacity is enforced locally, so multiple conversations can run in
parallel without sharing session state. The agent also owns skill discovery, soul,
long-term memory, knowledge indexing, model credentials, tool execution, local logs,
portable export/import, and its own crontab. Scheduled tasks run in a lane of their own,
outside the advertised capacity and silent on every chat surface while they work; when
one finishes it reports itself, and the control plane records that as a direct message
with a thread bound to the run's own session, so the work nobody watched can be picked up
and continued. The backend still has no scheduler, and relays crontab CRUD to the agent
like any other agent-owned resource.

`zidane-backend` owns the control plane: email/password users, hashed browser and agent
credentials, registration, reusable account configuration, encrypted account secrets,
monitoring history, chat messages, and routing. It does not have an LLM or
execute prompts.

`zidane-web` is a same-origin console. Nginx proxies the REST API, archive transfer, and
agent WebSocket. A TLS terminator should sit in front of it for remote deployments.

## Conversations

A conversation is a thread from its first message. Sending in a room or a direct message
opens a topic — an opening message on the main stream, and a thread on it that carries
the whole exchange — so the answer and every reply after it run in one Pi session, and
the main stream reads as a list of what has been talked about rather than one endless
transcript. Starting something unrelated is a deliberate act, which is the point: two
subjects in one session is how context gets muddled.

A message may open with `$skill args…`. The control plane relays it untouched; the agent
resolves the name against its own installed skills and rewrites the prompt to use that
skill, because skills live on the agent and nothing else knows what is installed.

## Organizations and shared rooms

An **organization** is a group of accounts that share rooms. A person belongs to at most
one — a unique index on `org_memberships.user_id` enforces it, and a pending request
counts. Anyone outside one may found one and becomes its admin. Admins create **invite
links** (a 7-day code stored as a digest, shown once); opening one files a pending
request that an admin approves. An organization with members always keeps an admin: the
last one cannot leave or be demoted until somebody else is promoted.

An organization has **one room everybody is in** from the moment it is founded:
`org_id` set and `is_default` true, unique per organization by a partial index. Being
approved joins it and leaving the organization leaves it, so it cannot be deleted, left,
or invited to by hand — `GET /rooms` repairs a missing one or a missing membership, the
way it repairs an account's own default room. It is otherwise an ordinary shared room:
people talk in it and each brings in their own agents.

A **shared room** (`rooms.org_id` set) has `member_ids` and `agents[{agent_id,
added_by}]`. Personal rooms are unchanged. In a shared room:

- every member reads the whole history, including what was said before they joined;
- any member may invite another active member of the organization;
- a person adds only their **own** agents, and mentions reach only the agents added —
  whoever owns them. Agent names are unique within a room, so a mention is unambiguous;
- an agent stays only while its owner is a member: leaving a room, or the organization,
  takes that person's agents out and sends `DELETE_THREAD` for every conversation they
  held there (read from `chat_deliveries`);
- the room's owner (`user_id`) and org admins may remove people, remove agents, and
  delete the room. The owner cannot leave; on leaving the organization their rooms pass
  to an admin. The last member leaving deletes the organization and its rooms.

An agent in a shared room **answers everyone in it with its owner's credentials, tools,
and memory**. There is deliberately no restricted guest mode; the owner monitors instead.
Every delivery records `requested_by` and the first 2,000 characters of the request, and
`GET /api/v1/agents/{id}/activity` (owner-only) lists them. Those rows outlive a deleted
thread or shared room, because they are the owner's record rather than the room's.

Room members who do not own an agent cannot read its event feed, so a room conversation
streams from `GET /api/v1/rooms/{id}/events?conversation_id=`, which checks membership
and returns only events from agents currently in the room.

## Data ownership

MongoDB is authoritative for all durable server records. An account directly owns its
agent registration keys, skills, config maps, secrets, chat rooms, and registered agents. Model
profiles, knowledge-source definitions, and archive transfers belong to one specific
agent. Expiring access/refresh tokens, one-use agent sessions, telemetry, logs, and events
use MongoDB TTL indexes.

An agent's **icon** is a control-plane record and the agent is never told about it: how
it is drawn is no business of the thing being drawn. An emoji is small enough to travel
with the agent row and with every listing. A picture is not — the row keeps its media
type and a content hash, the bytes live in `agent_icons`, and `GET
/api/v1/agents/{id}/icon` serves them under a strong ETag so the console reads each one
once per version and keeps it. The browser squares the picture off and shrinks it before
uploading; the server takes at most 512 KiB and refuses anything whose bytes do not match
the image type it claims to be.

Redis contains no unique durable state. It provides authentication rate-limit counters,
agent presence leases, per-replica routing channels, and transient request/response
coordination. Restarting or flushing Redis may briefly mark agents offline, but connected
agents repopulate presence and durable data remains intact.

Agent-local data is intentionally outside the control-plane database. This preserves
autonomy and keeps Pi session/workspace data close to its tools. The server can manage it
through versioned request/response WebSocket commands and can request a portable archive.
Skills, named agent config maps, and agent secrets are CRUDed directly on the connected
agent. Importing one or more account config maps or encrypted account secrets copies their
current values to that agent without making MongoDB authoritative for the local copy.

An account owns three shareable resource kinds: skills (a reusable `SKILL.md`), config
maps, and secrets — the latter two both named key/value maps. Each carries a visibility:
every agent, a chosen list of agents, or none. Only a visible resource can be imported,
synced as desired state, or used as an agent's LLM or knowledge credential. An account
sync re-applies the visible resources to the copies an agent already imported and deletes
the copies it may no longer see. Account skills can additionally be pushed to and
pulled from a GitHub or GitLab repository — see
[skill-repository.md](skill-repository.md). Because a stored secret value is never readable, a write
may send null for a key to carry the existing value forward; only the keys it gives a
value to are rewritten, and only the keys it omits are dropped.

LLM configuration follows the same boundary, and lives entirely on the agent. Profiles
(provider, model, thinking level, endpoint) are agent-owned records relayed over
`AGENT_DATA` like skills and secrets; MongoDB stores no copy and does not track which
profile an agent has selected. A profile names one of the agent's own secrets instead of
carrying a key. Zidane Web guides provider selection and relays Pi login prompts, but Pi
performs the login and stores OAuth/API credentials on the agent. MongoDB retains only
short-lived flow status and never OAuth tokens.

### What the console polls for

The console has no push channel of its own, so every list it shows is a timer. Three
rules keep that affordable, and a new endpoint should follow them:

- **A list answers small.** `GET /api/v1/agents` omits each agent's advertised
  `model_catalog` — roughly 95% of the document, and read only on the agent's own page,
  which fetches `GET /api/v1/agents/{id}` and gets the full capabilities.
- **A tail is a query, not a slice.** `GET /api/v1/agents/{id}/events` reads newest-first
  with its `limit` applied by MongoDB, and narrows to one exchange with `delivery_id` or
  one conversation with `conversation_id`. An agent's feed outlives any conversation in
  it by thousands of rows.
- **Per-agent work is batched.** Presence and in-flight deliveries for a whole fleet are
  one Redis pipeline and two `$in` queries, not three round trips per agent.
- **A listing reads only what it shows.** `GET /api/v1/knowledge` projects away article
  bodies and the base64 bytes of every image, which it would otherwise load in full to
  print a list of file names.
- **A relay poll never stacks.** The Schedule page's `crontab` and `progress` reads are
  RPCs to the agent itself, not server queries: the console keeps one in flight at a
  time, so an agent that takes seconds to answer is waited for rather than piled on, and
  it reads an agent's installed skills when a task form opens rather than on arrival.

Responses are gzipped above 1 KiB, the console skips a poll while its tab is hidden, and
a poll whose answer is unchanged does not touch React state.

## Security model

- Passwords use Argon2; bearer, registration, archive, and session tokens are
  stored only as SHA-256 digests.
- Secrets are encrypted with Fernet per key before MongoDB persistence, and list
  responses carry key names but never values. Agents receive decrypted values only when
  applying authorized desired state, and only for resources visible to them.
- LLM OAuth tokens never pass through the browser or MongoDB. API keys cross the
  authenticated agent channel once from an encrypted Zidane Secret.
- Registration keys are shown once. Agents exchange them for rotating one-use session
  tokens; revoking the source key invalidates all derived sessions.
- Access to an organization room is membership in `rooms.member_ids`; outsiders get 404,
  like any cross-account access. Members who may not perform an action get 403.
- Remote agents require WSS by default. Protocol frames are versioned and limited to
  2 MiB. Archive paths, sizes, and SHA-256 checksums are validated.

## Horizontal scaling

Server replicas share MongoDB, Redis, the Fernet master key, and an archive filesystem.
Each sets a unique `ZIDANE_SERVER_ID`. Redis presence leases identify the replica holding
an agent socket; commands and synchronous memory responses are routed through replica
channels. Connection IDs fence superseded sockets after reconnects.

The current archive implementation uses `ZIDANE_DATA_DIR/archives`, so replicas must mount
the same filesystem at that path or keep archive requests sticky. Moving archive payloads
to object storage is the natural next scaling step; MongoDB metadata remains unchanged.
