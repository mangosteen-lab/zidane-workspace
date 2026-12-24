# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout

This directory is a **superproject**: it tracks the workspace-level files and pins each
component as a git submodule. Each component is still its own repo with its own GitHub
remote (`mangosteen-lab/zidane-{agent,backend,web,resource}`), and **a change inside one
is committed and pushed from inside that directory** — the superproject only records which
commit of it the workspace is on. So a change that spans components is still several
commits in several repos, plus one more in the superproject to move the pointers.

```bash
git clone --recurse-submodules <workspace remote>     # or, after a plain clone:
git submodule update --init --recursive
git submodule update --remote                         # advance each to its tracked branch
git -C zidane-backend add -A && git -C zidane-backend commit && git -C zidane-backend push
git add zidane-backend && git commit -m 'Point at ...' # record the new commit here
```

`git status` in the root shows a submodule as modified whenever its checkout moved — that
is the pointer being stale, not a file change to stage blindly.

| Path | Stack | Repo |
| --- | --- | --- |
| `zidane-agent/` | Node 22 ESM, embeds `@earendil-works/pi-coding-agent` | zidane-agent (submodule, `main`) |
| `zidane-backend/` | Python 3.12, FastAPI + MongoDB + Redis, managed with `uv` | zidane-backend (submodule, `main`) |
| `zidane-web/` | React 18 + TypeScript + Vite | zidane-web (submodule, `main`) |
| `zidane-resource/` | Account skills, config maps and knowledge for the skill repository | zidane-resource (submodule, `master`) |
| `docs/`, `compose.yaml`, `.env.example`, `README.md`, `CLAUDE.md` | workspace-level docs and the Compose stack | tracked here |
| `data/`, `.env` | bind-mounted container state and real credentials | gitignored |

## Commands

### zidane-backend (`make help` lists all)
```bash
make install                    # uv sync --extra dev --locked
make dev                        # uvicorn with reload on 0.0.0.0:17001
make start HOST=127.0.0.1 PORT=18001 ENV_FILE=/path/to.env
make check                      # ruff format --check + ruff check + pytest  (= CI)
uv run --locked pytest -q tests/test_unit.py::test_password_hashes_are_salted_and_verified
```
Tests need a live MongoDB on `127.0.0.1:17017` and Redis on `127.0.0.1:17079`
(override with `ZIDANE_TEST_MONGO_URI` / `ZIDANE_TEST_REDIS_URL`). The Compose stack
publishes both on those ports, on loopback only — but **with authentication**, which the
bare default URIs do not carry, so export them from `.env`:

```bash
set -a; . ./.env; set +a
export ZIDANE_TEST_MONGO_URI="mongodb://$ZIDANE_MONGO_USERNAME:$ZIDANE_MONGO_PASSWORD@127.0.0.1:17017/?authSource=admin"
export ZIDANE_TEST_REDIS_URL="redis://:$ZIDANE_REDIS_PASSWORD@127.0.0.1:17079/15"
``` `tests/conftest.py`
creates a uniquely-named database and uses Redis db 15, dropping both afterwards.
OpenAPI UI: `http://127.0.0.1:17001/docs`.

### zidane-agent
```bash
npm ci
npm run check                   # node --check syntax pass over an explicit file list
npm test                        # node --test over test/*.test.mjs
node --test test/memory.test.mjs
node --test --test-name-pattern "rejects credentials"
npm audit --audit-level=high    # part of CI
```
`npm run check` enumerates every `src/*.mjs` file by name — **add new source files to that
list in `package.json`** or they are never syntax-checked. There is no linter or formatter.
`local.sh` rebuilds and restarts a local Docker agent against a dev backend.
`scripts/install-container.sh` / `upgrade-container.sh` / `uninstall-container.sh` are the
curl-able installers for the published image (an upgrade runs the target release's own
`install-container.sh` with `--yes`, rolling back if the container will not stay up) (state in `/opt/mangosteen/zidane-agent-<container>`); their
`ZIDANE_AGENT_RELEASE` must equal `package.json`'s version, which a test enforces. Pushing a
`v<version>` tag runs `release.yml`, which publishes `ghcr.io/mangosteen-lab/zidane-agent`.

### zidane-web (`make help` lists all)
```bash
make install                    # npm ci
make dev                        # vite on :17000, proxies /api and /ws/agent to the backend
make start                      # build + vite preview (same proxy), foreground
make check                      # test + typecheck + build + audit  (= CI)
npx vitest run src/lib/api.test.ts
```
`npm run lint` is declared but eslint is not a dependency and CI does not run it — use
`make check`. Tests opt into jsdom per file with a `// @vitest-environment jsdom` comment;
there is no vitest config file.

### Full stack
```bash
cp .env.example .env            # then replace the Mongo/Redis passwords and Fernet key
docker compose up --build -d    # mongo, redis, backend:17001, web:17000
docker compose --profile agent up --build -d agent   # optional containerized agent
```

## Architecture

The invariant that shapes everything: **the backend never runs an LLM.** All prompt
execution, model credentials, sessions, and workspaces live on the agent. The backend is a
control plane that authorizes, routes, monitors, and persists — nothing more. There is
deliberately no scheduler, job runner, workflow engine, or hub; do not reintroduce one.
Agent crontab does not change this — the schedule and its evaluator live on the agent, and
the backend only relays CRUD.

```
Browser ──HTTP──> zidane-web (vite dev / nginx prod) ──> zidane-backend ──> MongoDB
zidane-agent ──WSS /ws/agent────────────────────────────────>    │
                                                                 └──> Redis
```

### zidane-backend
`app/main.py` (~2.7k lines) is the whole service: `ControlPlane`, all Pydantic models, every
`/api/v1` route, and the `/ws/agent` WebSocket handler, in that order. `app/storage.py` is
`MongoStore` — a thin `find_one`/`insert`/`update`/`consume` wrapper that maps Mongo `_id`
to `id`, owns every index (including the TTL indexes that expire tokens, telemetry, logs,
and LLM auth flows), and holds the Fernet cipher and the Redis client.

- **MongoDB is the only durable store. Redis holds nothing unique** — rate-limit counters,
  agent presence leases, and cross-replica pub/sub routing. Flushing it is survivable.
- **Cross-replica routing.** `ControlPlane.send()` writes to a locally held socket, or
  publishes to `zidane:server:{destination}` after reading the agent's presence key.
  `request()` is the synchronous RPC (default 15s timeout, 504 `agent.timeout`); replies
  come back via `resolve_or_forward()` using the `reply_server` field. Any new
  request/response frame type must carry `request_id` through this path or it will silently
  fail on a multi-replica deployment.
- **The heartbeat loop must never die.** It is what renews every agent's presence lease;
  each agent's step is guarded, because one unexpected exception once ended it and every
  agent was then cut off (1012) ninety seconds after registering, its next frame dropped.
  `touch` also reclaims a lapsed lease (`SET NX`) for a socket this replica still holds.
- **Presence is fenced by connection ID.** `register`/`touch`/`unregister` compare both
  `server` and `connection` in the presence value (unregister uses a Lua CAS-delete) so a
  superseded socket cannot clobber a newer one.
- **Authorization** is `principal()` (SHA-256 digest of the bearer token → `tokens`
  collection) plus `owner()`, which returns 404 rather than 403 on a cross-account access.
- Errors are always `fail(status, code, message)` → `{"error": {"code", "message"}}`.
- **Discord is a transport, polled from MongoDB** (`discord_bridge.py`, one replica holds
  the bots under a Redis lease). `flush_replies` delivers the agent's replies in threads
  Discord started; `flush_mirror`, when the binding's `mirror_web` is on, posts everything
  *else* the agent writes on its direct stream and conversations — replies and `kind`
  events — to the owner's DM, from a `mirror_cursor` set when it was turned on (never the
  backlog), naming each conversation and its `!resume <id>`. `!resume` adopts such a web
  thread into the DM only while mirroring is on. Rooms are never mirrored, and a message
  carrying `echo_of` (the thread copy of a task report) is skipped as a duplicate.

### zidane-agent
`src/index.mjs` is the WebSocket client and the frame dispatcher; each frame type routes to a
module: `runtime.mjs` (Pi sessions), `agent-data.mjs` (skills/config/secrets CRUD),
`config.mjs` (working-directory layout, desired-state application, session-token rotation),
`memory.mjs`, `knowledge.mjs`, `llm-auth.mjs`, `portable.mjs`, `model-catalog.mjs`,
`logger.mjs`.

- A **thread** hangs off one message and is its own continuing Pi session; its id is the
  `conversation_id` the agent keys `workspaces/<id>` on. Messages live in `messages`,
  scoped by `room_id` or `agent_id`, with `thread_id` set on replies; unlike
  `agent_events` it never expires.
- **A conversation is a thread from its first message.** `POST /agents/{id}/topics` and
  `POST /rooms/{id}/topics` write the opening message on the main stream, open a thread
  on it, and dispatch the prompt with that thread as the conversation id — so the
  opening exchange and every reply after it share one session. Starting on the main
  stream and threading afterwards would split them: the reply would land in a session
  that never saw the question. The console only ever sends through these two routes and
  `POST /threads/{id}/messages`; the main stream is the list of what has been talked
  about. `POST /agents/{id}/prompts` (with or without `thread_id`) and `POST
  /rooms/{id}/messages` still exist and still talk to the never-compacted main-stream
  session — they are how another client, or an agent-to-agent relay, reaches it.
  `POST /messages/{id}/threads` still opens a thread on an existing message, which is
  what makes old history and a scheduled run's report resumable.
- A refused prompt is **queued** (`prompt_deliveries`) and re-sent on the agent's next
  `PROMPT_DONE`. An agent holds at most `capacity * ZIDANE_THREADS_PER_SLOT` live
  threads; the oldest idle one is compacted into agent memory and its session and
  workspace deleted. Prompting a compacted thread replays its summary plus the last
  20 messages.
- `PiRuntime.#run` gives every conversation its own `workspaces/<conversation_id>` directory
  and a `SessionManager.continueRecent` session; `SOUL.md` is the system-prompt override and
  `skills/` is an additional skill path. Concurrency is capped by `config.capacity` — over
  capacity the agent replies `BUSY` (`reason: capacity`), it never queues. One
  conversation runs one prompt at a time — a second is refused with
  `reason: conversation`, since both would share a workspace and session history.
- Everything the agent emits is redacted: `runtime.mjs#sanitise` strips
  `api key|authorization|secret|token` keys from Pi events before they become
  `PROMPT_EVENT`/session transcripts, and the same discipline applies to `LOG` frames.
- On the agent a config map is one JSON record, `config-maps/<name>.json`, holding
  `title`, `description`, `normal_values`, and `secret_values` (names only). Secret
  values resolve from `process.env`, seeded at startup from `config-maps/.env` — an
  environment variable always wins.
- **The agent's own credentials live in `auth/`** — `session-token`, `pi-auth.json`,
  `knowledge-<id>` — kept clear of anything a config map can name. The old `secrets/`
  store is removed on first start.
- A managed skill records `source` in its `.zidane.json`, which is what lets a sync
  refresh or delete imported account skills while leaving hand-placed `SKILL.md` files
  (`source.scope === "manual"`) alone.
- **A skill's identity travels in its frontmatter `id:`**, like a knowledge article's,
  and is the account row's own id. `skillIdentity`/`withSkillIdentity` in
  `agent-data.mjs` and `skill_identity`/`with_skill_identity` in `skill_repository.py`
  read and stamp it; every write repairs it, so editing can neither drop an identity nor
  rebind one, and an id already in use is never transferable by pasting it. The file
  outranks `.zidane.json`, which makes a restored or promoted copy re-link to its account
  row on the next sync instead of appearing twice. Reconcile id → name → create.
- **An agent asks for its account resources; the control plane never pushes them.**
  `account-sync.mjs` sends `ACCOUNT_SYNC_REQUEST` on `REGISTERED` and on its own timer
  (`ZIDANE_AGENT_ACCOUNT_SYNC_MINUTES`, default 360, floor 5;
  `ZIDANE_AGENT_ACCOUNT_SYNC=false` disables), and the server answers with the same
  `account.refresh` the REST route sends — both built by `account_resources_for`, so a
  timed sync and a clicked one cannot disagree. This is how a rotated credential reaches
  agents without somebody remembering to press Sync, **and it adds no scheduler**: the
  timer is the agent's, like the crontab and check-backs, and the server only answers an
  inbound frame. The handler **spawns** the refresh rather than awaiting it — that RPC is
  answered by the socket the loop is reading, so awaiting deadlocks it until the timeout.
- **A skill sync runs both ways, decided by version.** Every account skill row carries a
  `version` counting its content changes; it travels in `account.refresh`, and the agent
  records it beside the copy with `base`, the fingerprint of the content the two levels
  last agreed on. That is what lets `#refreshAccountSkills` tell a stale copy from an
  edited one: identical is recorded and not rewritten (an unchanged skill is no longer
  rewritten every six hours), untouched takes the account's content as before, **edited
  while the row stood still goes up** in the reply's `skills.push`, and edited on both
  sides is held as a `conflict` — the local file stands, nothing is discarded, and a
  person settles it. `adopt_pushed_skills` applies each push as a compare-and-set on
  `base_version`, so a console edit in between refuses the write rather than losing it,
  and a row the agent may no longer see refuses it too. **Content only**: a name is
  account state, unique across the account, so a rename travels down and never up, and
  this path cannot collide two skills into one. Adopting moves the row, so
  `account_sync_rounds` delivers **one** further refresh to settle the new version —
  two deliveries per sync at most, and the second finds the agent's own text already in
  place. An edit on the agent also `nudge`s a sync ~5s later (coalesced) rather than
  waiting for the timer. Still the agent's timer; still no scheduler on the server.
  Auto-push covers **imported skills only** — one the agent wrote itself still needs the
  explicit Publish, or every `draft_skill` would become account state.
- **A connector is a skill and a config map bound into one folder**, plus the two
  things that pairing never had: a health check and an expiry. `connectors/<name>/`
  holds `SKILL.md`, `config.json`, the `.zidane.json` every skill has, and
  `status.json` (the last check — machine-local, never exported). `connectors.mjs` is
  the store; the whole model-facing integration is that `#session` puts
  `local.connectors` in `skillPaths` beside `local.skills`, because `discoverSkills`
  already walks exactly this shape. So a connector is found, described, `$name`-invoked
  and published by the machinery skills already use, and `config.json` is the document a
  config map stores, so values reach the environment the same way and export by name
  only. **Verify is declarative** (`{http: {...}}` with `${VALUE}` interpolation), with
  a `{shell: {command}}` escape hatch for a credential that has no endpoint —
  `gh auth status` is why it exists — run in a throwaway `workspaces/.verify-<name>`
  with the session sandbox's environment. Either way the result goes through `redact`
  where it is made, since a failing probe is where a credential comes back in an error
  body. **Three states**: `pass`, `fail`, and `unconfigured` for a value nothing
  supplies — neither a failure to chase nor a green light that proves nothing.
  Connector and config-map values share one `process.env`, so **a value name has exactly
  one owner** and both stores refuse what the other holds; that is why Jira and
  Confluence are separate connectors with namespaced values rather than one.
  `ConnectorWatcher` runs due checks on the agent's own timer, outside `config.capacity`
  since nothing asks a model anything, and emits `CONNECTOR_STATUS` on **edges only** —
  `pass→fail` and `fail→pass`, never `unconfigured`, because a connector failing for
  three days is still failing. The backend records that as a message with
  `kind: "connector_status"`, which the console already draws as an event card; there is
  no notification machinery and still no scheduler on the control plane. Account
  connectors are a MongoDB collection with the same visibility rules, synced by
  `account.refresh` and reconciled by `source_id` (`agent_storage.version` is **8**).
  **A connector does not go in the skill repository, on purpose** — `skill_repository.py`
  has no `connectors/` folder and `/account/export` never queries the collection. The
  catalog is already how a connector reaches a new account, and what a branch could
  carry is inert: a secret exports by name only, which leaves an imported connector
  permanently `unconfigured` with a health check that never has an answer. The folder
  would also list every service the account reaches — sites, emails, credential shapes —
  on a branch that gets shared more widely than the credentials it implies. A connector
  moves by the catalog, by `account.refresh`, or in a portable archive (which carries the
  folder but not `config-maps/.env` or `status.json`). Do not add it to the branch.
  **Catalog templates ship as content, not code** — `app/connectors/catalog/<slug>/`,
  the same two files, read from disk and versioned with the release. Adding one
  **copies** it, never links it: `source` records the template for a diff nudge that is
  never applied on its own. The old `github`/`notion`/`confluence`/`http` knowledge
  connectors died because the platform implemented each provider; the moment `verify`
  grows a per-provider branch, that is back.
- **A conversation can ask to be woken later.** `check_back(minutes, note)` in
  `context-tools.mjs` arms one pending wake for the session's own conversation, stored in
  `follow-ups/pending.json`; `follow-up.mjs`'s timer claims what is due and prompts *that
  conversation* again, so the reply lands in the same thread and the same Pi session. This
  is how an agent follows a slow external job — nothing else in the system polls anything.
  It needed no control-plane change: `PROMPT_DONE` is recorded from its `conversation_id`
  alone, so an unsolicited reply on an existing thread is stored like any other (pinned by
  `test_an_agent_may_speak_again_in_a_conversation_nobody_prompted`). One wake per
  conversation, re-armed by hand, bounded from when the watch started (24h / 120 wakes)
  with the last wake told it is the last. A wake refused because the conversation is busy
  goes back in the file and is not counted as an attempt. Unlike cron it shares the
  ordinary `config.capacity`, because a wake speaks in a conversation. `follow-up.list`
  and `follow-up.cancel` relay it (`GET`/`DELETE /agents/{id}/follow-ups`, storage
  version 6) so the conversation header can show the promise and call it off, and the
  agent **refuses `COMPACT_THREAD` for a watched conversation** — the control plane
  cannot know a wake is coming, and a summary is not what the wake needs to read.
- **`\summarize_skill [name]` and `\summarize_knowledge [title]`** put the conversation
  away through the agent's own tools: the first asks for the procedure and calls
  `draft_skill`, the second asks for what is true about the subject — written for
  somebody who was not in the conversation — and calls `draft_knowledge`. Built-ins for
  the same reason `\watch` is, and matched through the same normalisation skills get, so
  `\summarize-skill` is the same command.
- **`\watch [minutes] <what>` and `\unwatch` are built in**, resolved by `commands.mjs`,
  because they drive the agent's own follow-up machinery rather than describing work.
  They take a **backslash, not a dollar**: `$` means "a skill of mine" and these are not
  skills. `parseCommand` records the sigil and `expandCommand` looks in that list *only* —
  a `\` never falls through to a skill and a `$` never reaches a built-in, so a skill
  called `watch` keeps `$watch` and cannot redefine `\watch`; a `\word` naming no built-in
  stays ordinary text, the same leniency `$HOME` gets. `\watch` is how a person sets the
  interval themselves; left to itself the model picks one, and each wake tells it which
  interval it has been using so it keeps to it. `BUILT_IN_COMMANDS` in the web's
  `chatFormat.ts` is only the completion list, offered on `\` while skills are offered on
  `$` — the agent owns the behaviour.
- **A prompt may open with `$skill args…`**, which is resolved on the agent by
  `commands.mjs` before Pi is asked anything: the text is rewritten to name the skill,
  point at its `SKILL.md`, and pass the rest as input. Every other installed skill stays
  available, so a skill that leans on another still works. The rule is deliberately
  narrow — a command is only the *first* token of a message, and a `$word` naming no
  installed skill is left as ordinary text, so `$HOME` and `$5` survive untouched. What
  is stored is what the person typed; only the prompt handed to Pi is rewritten. The
  console completes the names from `skill.list`, which now carries each skill's
  `description`.
- **Every working session recalls before a task and after an error.** `recall.mjs` is an
  inline Pi extension the runtime registers in `#session`: `before_agent_start` attaches
  matching memory and knowledge as a hidden `zidane.recall` custom message, and
  `tool_result` appends matches to any failed tool's result. `recallGuidance` adds a
  section to the system prompt telling the model to act on them and to search itself.
  Matching is IDF-weighted with a minimum score (`rank`), stricter than
  `retrieve_memory`'s `query`; `MemoryStore.recall` writes nothing when nothing matched.
  `summarise`/`compact` pass `recall: false` — recalled notes would leak into the
  summary being written.
- **`draft_skill`** (in `context-tools.mjs`, alongside `remember`) is how a session saves
  a skill: it assembles the `SKILL.md` from a name/description/instructions and writes it
  through `PiRuntime.data`, the same `AgentDataStore` the relays use. It is in the default
  `tools` allowlist; a profile that names its own tools must include it. Sessions cannot
  reach `skills/` any other way — `bash`/`write`/`edit` are workspace-pinned.
- **`draft_knowledge`** is its counterpart for reference material, writing through
  `PiRuntime.knowledge` into `knowledge/notes/`. The pair divides by shape, not subject:
  a procedure worth repeating is a skill, what is true about a thing is an article, a
  short fact is still `remember`. Also in the default allowlist.
- **A memory can be promoted to an account knowledge article** from the agent Memory
  page. That is still the only agent → account path for knowledge. `apply()` replaces
  `knowledge/articles/` wholesale — the account stays authoritative over what it shares —
  so what the agent writes for itself lives in `knowledge/notes/<id>/<Name>.md`, which
  the sync never sweeps. Same format, same `index.json`, so `search_knowledge` reads both;
  the id is `note-<slug>`, so re-saving a title replaces it and can never collide with an
  account id. Nothing goes up from there.
- **Publishing is the agent → account direction.** `POST
  /api/v1/agents/{id}/skills/{skill_id}/publish` updates the row a skill came from, or
  creates one carrying the same id, visible to that agent alone; it then relays
  `skill.adopt` so the local copy names the row, with the `version` it was published at.
  It is how a skill the agent *wrote* reaches the account; one it *imported* goes back
  on its own, above. `agent_storage.version` is **8** — the version that answers
  `account.refresh` with the edits it has to hand back.
- Scheduled tasks (`crontab/tasks.json` + `crontab/history.json`) are agent-private like
  memory and travel with a portable archive. `cron.mjs` parses five-field cron in **UTC**,
  never makes up a missed minute, and runs each firing in a conversation of its own
  (`cron-<task-id>-<run>`) — silently while it works, emitting no
  `PROMPT_EVENT`/`PROMPT_DONE`, in a lane outside `config.capacity` bounded by
  `ZIDANE_AGENT_CRON_CONCURRENCY` (default 3); over the bound a firing queues rather than
  being dropped, one entry per task. History keeps only the newest success and the newest
  failure. The backend still owns no scheduler: its `/agents/{id}/crontab` routes are
  `AGENT_DATA` relays.
- **A finished run is handed over, not thrown away.** Its session and workspace survive,
  and the agent sends `TASK_REPORT` (prompt, report or error, timings, conversation id).
  The backend records a direct message on the agent's stream plus a thread whose **id is
  that conversation id**, holding the prompt as the user turn and the report as the
  agent's — so a reply resumes the exact session the task ran in. Only the newest run of a
  task keeps a session: the next firing announces its own, then discards the previous
  workspace and sends `THREAD_COMPACTED` for it. Recording is idempotent on the
  conversation id. **A report is acknowledged** (`TASK_REPORT_ACK`), and until then the
  agent re-sends it after each run and on every `REGISTERED`. The outbox is
  `crontab/history.json` itself (`reported` names the session last acknowledged), so
  neither a frame that reached a socket the server was closing nor a restart can leave
  "Resume last run" naming a thread nobody recorded.
- **A session has two lifetimes.** `sandbox.mjs` gives it `TMPDIR`/`TMP`/`TEMP` inside
  `workspaces/<conversation_id>/.tmp`, which dies with the conversation, and `HOME` plus
  the `XDG_*` directories in the shared, durable `home/` — so a tool installed or
  configured once (`~/.config/gh`, `~/.gitconfig`, `~/.local/bin`) is still there next
  time. `~/.local/bin` leads `PATH`, which is what makes an unprivileged install worth
  doing; it also means one session can shadow a system tool for the rest. `bash`,
  `write`, and `edit` are re-registered as custom tools pinned to the workspace — a
  custom tool shadows Pi's built-in of the same name, but the `tools` allowlist must
  still name it — so installing goes through `bash` and the file tools stay confined.
  `read`/`grep`/`find`/`ls` are deliberately left alone.
- **`home/` is beside the agent's state, not around it.** It is a subdirectory of the
  working directory, so `auth/`, `config-maps/`, `memory/` and every workspace are
  siblings of `$HOME` rather than children: a tool writing to `~/.config`, or a glob over
  `~`, cannot reach the agent's credentials by accident. It is not in the portable
  export's `ROOTS`, so machine-local tool state — and any token `gh auth login` left in
  it — never travels in an archive.
- **A session's environment does not carry the agent's own configuration.**
  `sandboxEnvironment` drops every `ZIDANE_*` variable before a session sees it. Pi hands
  the bash tool `{...process.env}`, so `ZIDANE_AGENT_API_KEY` — the registration key,
  which exchanges for session tokens and can register *another* agent on the account and
  ask it for every shared secret — was reaching every command a session ran. Stripping
  the whole prefix is safe because it is reserved: `isRuntimeEnvironmentKey` refuses a
  config map a `ZIDANE_`-prefixed name, so this can never remove a value meant for a
  tool. **It is not a boundary.** A session runs as the same user as the agent, so
  `/proc/<agent pid>/environ` stays readable to it, and clearing the variable in-process
  does not scrub that — the kernel keeps the exec-time copy. What it removes is the
  casual path: an `env` dump into a transcript, a script that logs its environment. A
  real boundary needs sessions running as a different user, which is also what would
  make encrypting `config-maps/.env` worth more than the key management it costs.
- `config.mjs#paths()` defines the durable working directory (`agent.json`, `SOUL.md`,
  `skills/`, `memory/`, `knowledge/`, `config/`, `config-maps/`, `crontab/`, `auth/`,
  `home/`, `follow-ups/`, `sessions/`, `workspaces/`, `exports/`, `logs/`).
- **`AI_AGENT_CONFIG_MAPS_FOLDER`** and **`AI_AGENT_KNOWLEDGE_FOLDER`** are exported to
  the session environment, and set by the image, so a skill can find `config-maps/` and
  `knowledge/` without hard-coding the layout. `initialise` re-asserts both from the real
  working directory, and `isRuntimeEnvironmentKey` reserves the `AI_AGENT_` and `ZIDANE_`
  prefixes, so a config map cannot repoint either.
- **`AI_AGENT_SESSION_WORKSPACE_DIR`** is the running session's own
  `workspaces/<conversation_id>`, exported by `sandbox.mjs` into every command it runs.
  It is where a skill should clone, unpack, or build — that directory dies with the
  conversation, while `$HOME` and `/tmp/<name>` are shared and outlive it. Per-session,
  so the image cannot set it the way it sets the config-maps folder.
- **A repository is downloaded once per agent and cloned per session.** `bin/git` — a
  POSIX shell wrapper, first on every session's `PATH`, owned by root in the image — hands
  `git clone <remote>` to `git-cache.mjs` and `exec`s the real git (`AI_AGENT_GIT`) for
  everything else. The clone fills or refreshes a bare mirror at
  `home/.cache/zidane/repos/<host>/<path>.git` (heads and tags only, never GitHub's
  `refs/pull/*`; fetched under a per-repository mkdir lock renewed while held, skipped if
  fetched in the last 10 minutes), clones **from the mirror** — git hard-links the
  objects, so it is seconds and no disk, yet fully independent of the mirror — then sets
  `origin` to the URL asked for and **fetches it**. That fetch is not optional: it proves
  this URL's own credentials reach the repository (a mirror filled over http must not
  hand an ssh clone what it could not fetch) and brings in anything newer. Any failure
  removes the attempt and runs the clone exactly as typed, so the worst case is plain git.
  The key is host + lowercased path, port and scheme dropped, so the `ssh://…:22222` and
  `http://` spellings of one repository share a mirror; the folder keeps git's own name
  (`humanish`). Shallow, bare, `--reference`, `--filter` and local-path clones pass
  through untouched. `checkout_repo` (default allowlist) and `\checkout <url> [ref]` are
  the asked-for form of the same thing, which also reuses a clone the conversation
  already has. Mirrors unused for 14 days are pruned daily; `ZIDANE_AGENT_GIT_CACHE=false`
  removes the wrapper. This is why `capacity` need not be 1 to protect a big repository:
  sessions share the download, never the working files.
- `dotenv.mjs` owns `config-maps/.env`; add new source files to the `check` script in
  `package.json` or they are never syntax-checked.
- `daily.mjs` journals every completed exchange to `memory/journal/<date>.jsonl` and,
  once a day is over, has the agent summarise it into durable memory tagged `daily`.
  Driven by a slow timer on the agent, one day per tick; `ZIDANE_AGENT_DAILY_DIGEST=false`
  disables it. There is still no scheduler on the control plane.
- Remote plain `ws://` is rejected at config parse time unless
  `ZIDANE_AGENT_ALLOW_INSECURE_WS=true`.

### zidane-web
**A message can be an event.** A message the control plane generated carries `kind`
— `task_report` from a scheduled run, `connector_status` from a health check, and
`prompt_failed` from a reply the model provider refused — plus
`outcome`/`subject`/`duration`; one somebody wrote carries none. `MessageBody` draws
**any** message with a `kind` as an event card rather than as speech, so a failed run is
findable in a long history and a rate limit is not read as something the agent said; it
never infers the type from the message text. `eventTitle` names the card per kind, and
for `prompt_failed` per `subject`, so the card says whether waiting is the answer
without a reader parsing a provider's status line.

**A failed reply is recorded, not swallowed.** A reply used to be written only when
there *was* one, so a provider rate-limiting an agent looked exactly like an agent going
quiet. `PROMPT_DONE` with `status: "error"` now carries a `reason`
(`rate_limit`/`quota`/`overloaded`/`auth`/`no_model`/`error`), the provider's own
redacted text and any `retry_after_seconds`; `prompt_failure_message` turns that into
the event, in the thread that asked or the room — and dispatches nothing from it,
because a failure is not a hand-off. Classification happens on the agent
(`prompt-failure.mjs`), where the error still has its status code. A `cancelled` prompt
is not a failure. Capacity is not one either: `BUSY` is queued and re-sent, and only
what the provider refused reaches a person this way.

**Out of date is stated, not discovered.** `ZIDANE_AGENT_LATEST_VERSION` (default: the
release current when the server was built) is the newest agent release the control plane
knows of; `agent_update_available` compares each agent to it once, in `agent_payload`, so
`update_available`/`latest_version` reach every view that draws an agent. Empty turns it
off, and a version that does not parse is never called old — a wrong nag is worse than
none. The server is told because polling a release feed would be a scheduler and an
outbound call, and it has neither. The badge is **not** part of `Presence`: an agent three
releases old is working perfectly well, and that is not one of the states presence names.
Pressing it opens the command and the host the agent last reported (`hostname`/`platform`/
`arch`, sent on every REGISTER and now kept). **Upgrading is a host action and stays one** —
the agent is unprivileged in a container mounting only its own state, so it cannot replace
itself, and the means to do so would belong equally to every command a session runs in
that container.

**Unread is counted, and the account owns it.** `GET /api/v1/chat/activity` answers for
the whole rail in one request: a *running total* of messages the account did not write
per room, per agent, and per conversation, plus `read` — what this account has read,
from the `read_marks` collection (one document per person, `{key: count}` keyed
`room:`/`agent:`/`thread:`). The difference is the badge; two integers cannot disagree
about a clock the way two timestamps can. `PUT /api/v1/chat/read` writes marks with
`$max`, so they only ever go up and two tabs — or two machines — cannot un-read each
other; `localStorage` stays in front as a cache so a badge clears on the click, merged
with `mergeSeen` (the larger wins). The **first** read of all seeds the marks from the
totals as they stand, which is what stops an account with a year of history opening to
a year of unread; after that an unmarked conversation is entirely unread, so a new agent
still announces itself.

A room's and an agent's total is its **main stream** alone — looking at a list of topics
reads the list, not the replies inside twenty conversations — and `scopeUnread` adds its
unread conversations back for the rail badge. `threads` lists only what is actually
unread, newest first and capped at `ACTIVITY_THREAD_LIMIT`, each with the facts a reader
triages by: `newest` (who spoke, a preview, and `kind`/`outcome` when the control plane
generated it), `mention` (addressed to this person by name — `@all` is a dispatch to the
agents, not a mention), and `working`. The server reports facts; what outranks what is
the console's.

**The inbox is the landing view.** A count says how much has not been read; it does
not say what to read first, which is the question somebody arrives with after six
conversations moved. `Inbox` sits above Rooms in the rail and shows one list across
every room and agent — `inboxEntries` in `chatFormat.ts` builds it, `classify` tiers it:
**Needs you** (addressed to this person by name, or an event with `outcome: "error"` —
a failed run, a refused reply, a connector that went down), **Being answered** (an agent
is in there now), then **New**, newest first inside each. A main stream is a row like a
conversation is, because an event that belongs to no conversation lands there and
leaving those out would hide the rows the list exists for. Only `kind`-bearing messages
can be failures: an agent saying the word "error" is talking. A row read during a visit
stays in place, dimmed, until the inbox is left — a list that deletes the row under the
pointer makes the next click land on something else. Opening a row reads **that**
conversation and nothing around it, which is why `markRead` on the main stream is
conditioned on actually looking at its topic list. There are no keyboard shortcuts yet.

**The console installs.** `public/manifest.json`, the icons (the mark the sidebar draws
before its wordmark) and `public/sw.js` make it a home-screen app; `lib/pwa.ts` registers
the worker and owns the Install button and the "a new version is ready" bar. The worker
**caches the shell and never the API** — `/api` and `/ws` get no `respondWith` at all, so
polling, SSE and uploads behave as they would with no worker; navigations are network
first with the last good shell as the fallback; `/assets` is cache first because Vite
fingerprints every name, bounded by count rather than by a generated precache list. A
first install is not announced (it replaces nothing); a waiting worker is, because an
installed console runs the code it launched with until somebody reloads. Registration is
skipped in dev and outside a secure context, and a failure is silent — it is an
enhancement, not a feature. Three deployment details that each fail *quietly*: the
Dockerfile must `COPY public`, the cache headers live in a `map` at the server level
because an `add_header` inside a `location` drops everything inherited (the CSP
included), and the manifest is `.json` because nginx's mime.types knows that extension
and not `.webmanifest`.

**A phone is a width, not a port.** No separate mobile build: the breakpoints at 900px
(the sidebar becomes a top bar) and 560px carry it, plus three rules that only matter on
a phone. Heights are `dvh`, never `vh`, which is measured against the viewport with the
URL bar hidden. `env(safe-area-inset-*)` pads the top bar, the main column and the
update toast, since `viewport-fit=cover` puts the app under the notch. `@media (pointer:
coarse)` grows the controls and takes every field to 16px — below that iOS zooms on
focus and never zooms back — and it sits *after* the input rules in `styles.css`, or the
base `font` shorthand wins. On a phone a conversation **covers** its list (`covering` in
`Chat`): the rail and the page title are two more ways of saying where you are, and the
conversation header, which holds the back arrow, already says it.

**Light and dark are one class.** `:root` is the light palette, `:root.dark` the dark
one, and the `@media (prefers-color-scheme: dark)` block carries the same tokens for
machines that ask for it — `:root:not(.light)`, so an explicit choice wins. The switch
in the sidebar footer (`components/theme.tsx`) has three states and stores `system`,
`light` or `dark` in `localStorage` under `zidane.theme`; the inline script in
`index.html` applies it before the first paint. Every colour in `styles.css` is a token,
so a new rule needs no theme of its own.

**Read before you edit.** Skills, config maps and knowledge each have a read-only view
(`components/resourceView.tsx` — `SkillView`, `ConfigView`, `ArticleView`), shared by the
account page and an agent's resources tab, with an Edit button that hands the same
already-fetched item to the form. A row's name and its View button open it; Edit is still
one click from the list. An agent's knowledge is view-only there, because knowledge is
account-owned.

**A skill template is a seed, not a link.** `New skill` opens a picker
(`components/skillTemplates.tsx`) — a blank editor, focused so `New skill → Enter` still
reaches it, beside the templates. A template generates a `SKILL.md` and hands it to the
ordinary `SkillEditor` through its `seed` prop, which still owns validation, visibility
and the `POST /skills`; what comes out is an account skill like any other, read and
edited before it is written and never touched from the template again. So this stays in
the browser, unlike the connector catalog, which is server-side because its templates
carry `verify` scripts that run on an agent and must be versioned with the release —
nothing a skill template produces runs anywhere. The first one is **external knowledge
repository**: point an agent at notes kept in GitHub or GitLab and it writes the
clone-into-`~/knowledge-repos`, pull-before-the-first-search, search-with-`rg` skill that
nobody wants to write by hand. `lib/knowledgeRepo.ts` is the parsing and the generation,
both pure. Its parser keeps **every** segment of a GitLab subgroup — `repositoryLabel` in
`main.tsx` takes the last two, which is a display label and would clone a path that does
not exist — and `withUniqueDirs` renames **both** sides of a cache-directory collision,
since renaming only the loser leaves a citation ambiguous. The generated skill says why
it clones into `$HOME` when the GitHub connector's skill says not to: both rules are
right for their own case, and a contradiction nobody explains is one the model resolves
by guessing.

**One status component.** `presenceOf`/`Presence` in `main.tsx` decide what an agent's
state looks like everywhere it is shown — rail, chat header, hover card, agent page,
fleet table. Working is the loud one (teal, `Working…`, a pulsing ring) because it is
the only state that is happening rather than being the case; online is quiet green,
offline grey, and **`No model` is amber** — an agent connected with no model selected
cannot answer anything, which belongs where somebody is about to ask it something rather
than only on its own page. It is read from the heartbeat's `llm`, which only the agent
knows; an agent that has not sent one yet is *unknown*, not unconfigured, so the badge
never appears and clears itself a second after registering. The backend still knows no
third state: `status` is ONLINE/OFFLINE, `working` is derived from live deliveries, and
the model is telemetry.

**Chat is a list of conversations, not a transcript.** `TopicList` shows a room's or an
agent's main stream as the topics that have been opened on it, each with its reply
count; `TopicView` is one of those conversations — the opening message, everything said
since, and a composer that posts to `/threads/{id}/messages`. Sending from the list
calls `/topics` and follows the new conversation. Above 1100px a conversation opens as
a panel *beside* its list — dragged wide by the grip between them, remembered per
browser — with the row it belongs to marked; below that there is no room for two
streams and two composers, so it covers the pane and the back arrow returns. A room can
be deleted from its header menu (`DELETE /api/v1/rooms/{id}`, which takes its messages
and threads with it); the default room is refused, because `GET /rooms` recreates one
the moment none is there. A direct conversation streams its
reply live from `/agents/{id}/events`, filtered to that thread's `conversation_id`.
The composer completes `$commands` from the agents' installed skills and `@mentions`
from the roster; both menus are presentation only — the agent resolves what a command
means.

`src/main.tsx` holds every page component and the hash-router — `#agents/{id}/{section}`
and `#chat/{agent}/{thread}`, the deep link the Schedule page's "Resume last run" uses to
open a finished scheduled run as a conversation; `src/lib/api.ts` is the fetch
client; `src/components/agentStorage.tsx` is the skills/config/secrets CRUD panel. The API
client shares a single in-flight refresh across concurrent 401s — refresh tokens are
single-use, so parallel refreshes would log the user out. Tokens live in `localStorage`.

### Organizations
**One organization per person, and shared rooms inside it.** `orgs`, `org_memberships`
(unique on `user_id`, so a pending request counts) and `org_invites` (digest, 7-day TTL)
back `/api/v1/org*` and `/api/v1/invites/{code}`. Anyone outside an organization may found
one and is its admin; an invite link only files a request an admin approves; the last admin
cannot leave or be demoted while others remain. An organization has one **default room** (`org_id` set, `is_default` true, unique by a
partial index) that every member is in: `join_org_room` on founding and on approval,
`list_rooms` repairs it, and it refuses deletion, leaving, and hand-invites
(`not_the_default_room`). A room with `org_id` is shared: access is
`member_ids` (`visible_room`/`visible_thread`/`visible_message`, 404 to outsiders), and
mentions reach `room_agents(room)` — the agents added to it, whoever owns them — instead of
the caller's roster. Only an agent's owner adds it; names are unique per room. An agent
stays only while its owner is a member, so `leave_room`/`leave_org` take agents out and
`release_room_sessions` sends `DELETE_THREAD` for what they held. Leaving an organization
hands owned rooms to an admin; the last member leaving deletes the organization. A shared
agent answers everyone with its owner's credentials — there is no guest mode by design;
the owner watches `GET /agents/{id}/activity`, built from `chat_deliveries.requested_by`,
which a deleted thread or shared room does not erase. `PROMPT` in a shared room carries
`author` (`is_owner` per agent), which `runtime.mjs#attributed` turns into a speaker line
after `$skill` expansion. A reply in a room thread with no mention goes to whoever answered last
(`answering_agent`), and a message an agent is working on carries its id under
`reactions["👀"]` (`react()`, added on delivery and removed on `PROMPT_DONE`/`BUSY`).
A message says who is **still working on it** and since when (`working_on`, read from
the deliveries rather than the marks and bounded by `WORKING_TTL_SECONDS`); a disconnect
clears the marks that agent left behind. The console turns the `PROMPT_EVENT` tool stream
it used to discard into a live activity line — elapsed, the newest step, step count,
and a quiet or disconnected state — keeping only the newest step by design.
Anybody who can read a message reacts to it with `POST /messages/{id}/reactions`
(`DELETE …/reactions/{emoji}` removes their own, and only their own); a reaction is
returned named — `{id, name, kind}` — so a chip can say who is behind it.
An agent marks a message itself with the `REACT` frame — its `react` tool in
`context-tools.mjs`, in the default allowlist — naming the delivery, never a message id;
`valid_emoji` refuses anything word-like and a message holds twelve marks at most.
`message_payload` is the one shape both a stream and a thread's parent are read through.
In a shared room the composer completes `@mentions` from the room's agents **and its
people**, and both are marked in the transcript — only an agent's name dispatches
anything, since writing to somebody is writing rather than commanding.
Messages carry `author_name`; `GET /rooms/{id}/events` is how
members stream replies from agents whose own feed they cannot read. On the web,
`useMentionHover` opens an agent's usual card from its name in a transcript (own agents
only — the card reads telemetry and offers Manage);
`components/organization.tsx` holds the Organization page, `#join/<code>`, the room's
People & agents dialog and the agent Activity tab; `lib/org.ts` holds the shapes and
`useMe`. `#chat/room/{room}/{thread}` deep-links a room conversation.

## Protocol and boundary rules

`docs/agent-protocol.md` is the authoritative frame table; `docs/architecture.md`,
`docs/operations.md`, and `docs/export-format.md` cover the rest. Frames are JSON with
`type`, `protocol_version: 1`, `message_id`, max 2 MiB. Changing a frame means changing both
`app/main.py`'s `/ws/agent` handler and `src/index.mjs`'s dispatcher, and updating the doc.

- An account owns three shareable kinds: **skills** (`/api/v1/skills`, a named
  `SKILL.md`; list omits `content`, the single GET includes it), config maps, and
  secrets. Config maps and secrets are both **named key/value maps**. Secret values are
  Fernet-encrypted per key in MongoDB and **never returned by any list or read
  response** — they are decrypted only to cross the authenticated agent channel. A
  consumer that needs one value (LLM profile, knowledge source, provider login) names a
  `secret_key`; a single-key secret may omit it. A row still carrying the pre-map
  `ciphertext` field reads as a single `value` entry (`secret_entries`).
- An account owns **skills** and **config maps** — one merged kind replaced the old
  separate secrets. A config map holds `title`, `description`, `normal_values`, and
  `secret_values` (name → Fernet ciphertext, or null for declared-but-unset). Values are
  never returned to the browser; `config_map_payload` reports `secret_values` as
  `{key, configured}`. They are decrypted only to cross the agent channel, where the
  agent writes them into `config-maps/.env` and thence its environment.
- The account's skills, config maps and knowledge push to and pull from a GitHub/GitLab
  branch via `/api/v1/skill-repository` and `/api/v1/account/{export,import}`.
  **`POST /skill-repository/from-template`** makes that repository instead of asking for
  one: a private GitHub repo filled from the public template
  (`skill_repository.DEFAULT_TEMPLATE_URL`) and connected in the same call, because one
  made for the account and left unwired looks finished and syncs nothing. **GitHub
  generates it** (`POST /repos/{template}/generate`, one call, no moment where the repo
  exists and is empty) — but that call writes to the *template's* path, and GitHub bars
  a fine-grained token from contributing to a public repo its owner is not a member of,
  so it is refused for every such token however it is configured. Anything but a name
  clash therefore **copies**: read the template unauthenticated, create under the
  token's own owner *with* an initial commit (the Git database answers an empty
  repository with `409 Git Repository is empty`), then commit the template's files on
  top of it without a base tree. The fallback is the normal
  path for fine-grained tokens, not a rare one. Name-taken does not fall back, since it
  is answerable in the field the person is looking at. The
  console offers the button only while nothing is configured, since beside a working
  connection it would read as a way to replace it.
  `app/skill_repository.py` drives the provider REST APIs — no `git` binary, no working
  copy. The repo holds `skills/<name>.md` and `config-maps/<name>.json`; the folders are
  authoritative and **a secret value is exported by name only**. `knowledge/` is a tree
  rather than a folder: one directory per article holding a single `.md` with
  frontmatter (`name` or `title`, optional `id`), its sibling non-markdown files as that
  article's images, and nested directories as its children (`_pull_knowledge`). A
  directory's **first** `.md` is the article and any others are ignored, a `.md` with no
  frontmatter fails the whole import, and the limits are 1 MB per file and 2000 files
  across all three kinds. An import upserts — the branch wins, nothing is deleted — so
  bulk-loading existing markdown means reshaping it into that tree first, with `id:`
  stamped so a re-import updates rather than duplicates. See `docs/skill-repository.md`.
- **Knowledge articles** are account-owned markdown with frontmatter, forming a tree
  via `parent_id`, each with its own images (`knowledge_assets`, base64 in MongoDB).
  They sync to agents through `account.refresh` and rebuild the agent's
  `knowledge/index.json`, which `search_knowledge` reads. The old connector sources
  are gone.
- All three carry a **visibility**: `all` (the default, and how a row without the field
  reads), `selected` with an agent list, or `none`. `visible_to_agent` is checked on
  import, on desired-state sync, and on every credential use. `POST
  /api/v1/agents/{id}/account-sync` re-applies the visible resources to the copies an
  agent already imported and deletes the ones it may no longer see.
- LLM OAuth tokens never touch MongoDB or the browser. The server stores only ~20-minute
  flow status; Pi writes credentials to the agent's `secrets/pi-auth.json`.
- Skills, agent config maps, and agent secrets are **agent-owned**: their REST endpoints are
  synchronous relays over `AGENT_DATA`, not server-side copies. Account-level config maps and
  secrets are MongoDB-owned; importing them creates independent local copies on the agent.
- Registration keys are shown once and exchange for a rotating one-use session token;
  revoking the key invalidates every derived session.
- **Removing an agent keeps it removed.** Deleting the row alone undid itself: the running
  process's session died with it, so it fell back to its registration key and registered
  as a new agent seconds later. `delete_agent` records `removed_agents` (key + name, or
  name alone when the session had expired), tells the agent `agent.removed` — on which it
  stops reconnecting and idles rather than exiting into a restart loop — and REGISTER
  refuses a match. The key is never revoked for it (keys are shared); a newer key adds the
  agent back. Its direct conversations, deliveries, events, metrics and logs go with it;
  its room messages stay. The console's Remove is on the agent's Profile page.
- Group-chat dispatch requires `@all`, an exact `@agent-name`, or an agent ID, and the server
  caps a trace at four hops / twenty deliveries with a visited list.
