# Zidane

**Project page: <https://mangosteen-lab.github.io/zidane-preview/>** — what it is, how it
works, and what the console looks like, with screenshots.

Zidane is an agent-first system built around autonomous Pi coding agents:

- `zidane-agent` embeds the Pi coding-agent SDK, owns sessions and workspaces, and runs
  prompts independently.
- `zidane-backend` is a thin control plane for identity, authorization, registration,
  configuration, monitoring, chat routing, and portable agent archives.
- `zidane-web` is the browser console for operating the control plane and agents.

The former server-side jobs, scheduler, workflows, tasks, and hub are intentionally gone.

Each component is a git submodule of this workspace — the three above, plus
`zidane-resource` (shareable skills, config maps and knowledge) and `zidane-preview` (the
project page). Clone it with them:

```bash
git clone --recurse-submodules https://github.com/mangosteen-lab/zidane-workspace.git
# after a plain clone:
git submodule update --init --recursive
```

## Quick start

1. Copy `.env.example` to `.env` and replace the MongoDB password, Redis password, and
   Fernet master key. Keep that key somewhere safe — it is what every stored secret is
   encrypted with.
2. Start the core stack:

   ```bash
   docker compose up --build -d
   ```

3. Open `http://localhost:17000`, create an account, and generate an agent registration
   API key on the Account page.
4. Run the optional container agent by putting that key in `.env`, then starting its
   profile:

   ```bash
   docker compose --profile agent up --build -d agent
   ```

Host service installers for Linux, macOS, and Windows are in `zidane-agent/scripts/`.
Remote agents should connect through the web proxy at
`wss://your-zidane-host/ws/agent`; terminate TLS before exposing Zidane publicly.

For text chat outside the browser, [connect a Discord bot](zidane-backend/README.md#discord-chat).

## Persistence boundary

The Compose stack bind-mounts everything durable under `${ZIDANE_DATA_DIR}` (`./data` by
default), so a backup is an archive of one directory plus the MongoDB dump, and nothing
depends on a named volume surviving.

| Data | Location | Backup? |
| --- | --- | --- |
| Users, tokens, agent registration keys, agent records and Discord bindings, account skills/config maps/secrets and their agent visibility, agent-owned LLM profiles and KB definitions, chats, telemetry, archive metadata | MongoDB — `data/mongo` | Yes |
| Rate limits, online presence, Discord connection status, replica routing | Redis — not persisted | No; safe to rebuild |
| Agent skills, soul, memory, KB index, Pi sessions, workspaces | Agent working directory — `data/agent` | Yes, or use agent export |
| Agent archive payloads | `data/backend` | Yes with MongoDB metadata |

`ZIDANE_MASTER_KEY` is not in that table and is not in `data/`: it is the Fernet key every
stored secret is encrypted with, so keep it in a secret manager. A restored `data/mongo`
read with a different key yields nothing.

See [architecture](docs/architecture.md), [operations](docs/operations.md),
[agent protocol](docs/agent-protocol.md), and [portable archive format](docs/export-format.md).
