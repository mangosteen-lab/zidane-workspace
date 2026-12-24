# Operations

## Start and health

Copy `.env.example` to `.env`, replace every placeholder, and start the stack:

```bash
docker compose up --build -d
docker compose ps
curl --fail http://127.0.0.1:17001/healthz
curl --fail http://127.0.0.1:17001/readyz
```

`healthz` checks the process. `readyz` pings both MongoDB and Redis. The web console is at
`http://127.0.0.1:17000` by default.

For any multi-replica or production deployment, keep `ZIDANE_MASTER_KEY` in an external
secret manager and make it identical on every server replica. Losing it makes encrypted
MongoDB secrets unrecoverable. Do not store real secret values in config maps.

MongoDB and Redis are published on `127.0.0.1:17017` and `127.0.0.1:17079` for the
backend's test suite — loopback only, because the backend itself reaches both over the
Compose network and a database on the host's routable address serves nobody. Both require
authentication, so the tests need credentials from `.env`; see CLAUDE.md for the exports.

## Backup and restore

Back up MongoDB and `data/backend` (the archive payloads) together — the metadata for an
archive is in MongoDB and the payload is on disk, so either alone is incomplete. Redis
does not need a backup. Back up each agent working directory (`data/agent` for the
Compose agent) or create a portable agent export from the console.

MongoDB archive from the Compose deployment:

```bash
docker compose exec -T mongo sh -lc \
  'exec mongodump --quiet --username "$MONGO_INITDB_ROOT_USERNAME" --password "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin --db zidane --archive --gzip' \
  > zidane-mongodb.archive.gz
sha256sum zidane-mongodb.archive.gz
```

Restore only into a stopped/empty target after checking the archive and taking a current
backup:

```bash
docker compose exec -T mongo sh -lc \
  'exec mongorestore --username "$MONGO_INITDB_ROOT_USERNAME" --password "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin --archive --gzip' \
  < zidane-mongodb.archive.gz
```

Also snapshot `${ZIDANE_DATA_DIR}` — `data/mongo`, `data/backend` and `data/agent` —
according to the storage provider's consistency requirements. Stop the stack first, or
accept that a live copy of `data/mongo` is only as consistent as the filesystem snapshot
underneath it; `mongodump` above is the consistent path.

## Clean reset

This is destructive. Stop the server and agents, create and verify a backup, then drop the
Zidane database and flush only the configured Redis database:

```bash
docker compose stop backend agent
docker compose exec mongo sh -lc \
  'mongosh --quiet --username "$MONGO_INITDB_ROOT_USERNAME" --password "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin --eval '\''db.getSiblingDB("zidane").dropDatabase()'\'''
docker compose exec redis sh -lc \
  'redis-cli -a "$REDIS_PASSWORD" --no-auth-warning FLUSHDB'
```

Deleting `data/backend` or `data/agent` is a separate action and is not required
to reset MongoDB/Redis. Restart the stack and create the first account again.

## Retention and monitoring

Agents send heartbeat resource telemetry and structured, redacted logs. The Fleet page
shows current and historical capacity, memory, CPU, uptime, and log data. MongoDB TTL
indexes expire telemetry, logs, and events according to
`ZIDANE_EVENT_RETENTION_SECONDS`.

Monitor MongoDB storage/replication, Redis reachability, `/readyz`, server process metrics,
agent online state, heartbeat age, capacity saturation, failed knowledge syncs, and agent
error logs. If Redis is lost, restore service and let presence repopulate; do not restore
stale presence keys from backup.

## Updates

Run each component's CI commands before deployment. Roll server/web replicas normally.
Agents reconnect with exponential backoff, rotate their session token, and resume durable
local data. Back up an agent before a replacement deployment if its data volume will not
be retained.

### Telling agents apart from the release they should be on

`ZIDANE_AGENT_LATEST_VERSION` is the newest agent release this server knows about. It
defaults to the release current when the server was built, and the console marks every
agent behind it — in the fleet table and on the agent's own page — with what to run and
where. Set it when you publish an agent release; set it **empty to turn the marking
off**, which is what a deployment pinning agents to an older build should do. An agent
whose version cannot be read as a version is never marked: a dev build or a hand-set
`ZIDANE_AGENT_VERSION` is not evidence of being out of date.

The server is *told* this rather than finding it out. It runs no scheduler and makes no
outbound calls of its own, and a release feed it polled would be the first of both.

**Upgrading stays a host action.** The console shows the command and the host the agent
last reported; it cannot run it. The agent is unprivileged in a container that mounts
nothing but its own state, so it cannot replace itself — and the means to do so would
belong equally to every command a session runs inside that container. For a container
install that command is `upgrade-container.sh <container>`, which runs the target
release's own installer, keeps the state directory, and rolls back if the new container
will not stay up.
