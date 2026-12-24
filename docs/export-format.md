# Portable agent archive

Agent export produces a gzip-compressed tar archive with `format_version: 1`. The root
contains a `manifest.json` plus zero or more of these paths:

```text
agent.json
SOUL.md
skills/**
memory/**
knowledge/**
config/**
config-maps/**
crontab/**
```

`config-maps/.env` is excluded in both directions: a portable archive carries
configuration, not the secret values seeded from it. `crontab/` carries the agent's
scheduled tasks and the one success and one failure it retains for each.

The manifest has one record per file:

```json
{
  "format_version": 1,
  "files": [
    {
      "path": "SOUL.md",
      "sha256": "hex-encoded SHA-256",
      "size": 123
    }
  ]
}
```

Secrets, registration/session tokens, Pi auth material, conversation sessions,
workspaces, logs, prior exports, and server-side user account data are excluded.
Each file is limited to 50 MiB; the server limits uploaded/downloaded archive payloads to
100 MiB.

Before extraction, imports reject absolute paths, parent traversal, links, devices, and
other non-file/non-directory entries. After extraction, every manifest path must be under
an allowed root and its SHA-256 must match.

Import modes:

- `validate` checks structure and hashes without changing agent state.
- `merge` adds files that do not already exist.
- `replace` removes existing portable roots, then restores the archive. `agent.json` is
  copied but is not deleted first, preserving a local identity if the archive omits it.

The normal migration sequence is export, download and retain the checksum, register the
target agent, upload in `validate` mode, then repeat in `merge` or `replace` mode. Keep the
source until the target has connected, synchronized configuration, and answered a test
prompt.
