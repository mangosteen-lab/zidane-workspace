# Connectors

A connector is how an agent reaches a remote service it does not own — GitHub, Jira,
Confluence, an internal API. It is **a skill and a config map bound together in one
folder**, plus the two things that pairing never had: a health check, and an expiry.

```text
connectors/<name>/
  SKILL.md        the procedure. Pi reads it; `$name` invokes it
  config.json     the declaration. Values, secret names, verify, expiry
  .zidane.json    source and timestamps, as skills already have
  status.json     the last verify result. Local to the agent, never exported
```

Nothing here is a new mechanism. `discoverSkills` in `agent-data.mjs` already walks a
tree looking for `<dir>/SKILL.md` beside a `.zidane.json`, which is exactly this shape,
so a connector's procedure is found, described, and invoked by the machinery skills
already use. `config.json` is deliberately the same document a config map stores, so its
values reach the environment down the same path and export to a git branch under the
same rule: **a secret travels by name only.**

## Why not a skill and a config map

That pairing works, and a connector is not a replacement for it — it is the pairing with
the missing half of its contract written down.

Today `connect_jira.md` knows about `JIRA_TOKEN` because a person typed the same string
in two places. Nothing in the system knows they are related, so nothing can tell you that
importing one without the other produces a skill that fails at runtime; `visible_to_agent`
checks each row on its own and cannot know one needs the other. Nothing can tell you the
token expired until a scheduled run fails at 03:00 and `cron.mjs` keeps the one failure.

The folder is the binding. Two files, not one: `SKILL.md` is prose the model reads and
`config.json` is a declaration a machine reads, and folding the declaration into the
frontmatter would put secret names into the text the model sees and make the file
un-lintable.

## What the agent does with one

`paths()` gains `connectors`, and `#session` adds it to `skillPaths` — one entry
alongside `this.local.skills`. That is the whole integration: every connector's `SKILL.md`
becomes model-visible with the same progressive disclosure every skill gets, invocable as
`$name`, publishable and adoptable like any other.

Connector values land in `process.env` through `config-maps/.env`, the same file config
maps use, so a skill reads `$JIRA_TOKEN` without knowing which kind supplied it. One
namespace keeps that simple and makes one rule necessary: **a write that would claim a
value name already owned by something else is refused**, in `dotenv.mjs` beside the
`SAFE_ENV_KEY` and reserved-prefix checks. Last-write-wins across two owners is a
silent, order-dependent failure, and it is the kind that surfaces at 03:00.

The `$` namespace is shared for the same reason. A connector named `jira` and a skill
named `jira` cannot both exist; the second create is refused rather than shadowed.

## Verify

`verify` is declarative by default, because it runs unattended on a timer. A declarative
probe is auditable, deterministic, cannot be repurposed by a bad config, and answers
with a status code rather than an opinion:

```json
"verify": {
  "http": {
    "method": "GET",
    "url": "${JIRA_SITE}/rest/api/3/myself",
    "auth": { "type": "basic", "username": "${JIRA_EMAIL}", "password": "${JIRA_TOKEN}" },
    "expect_status": 200,
    "timeout_seconds": 20
  },
  "interval_minutes": 360
}
```

`${NAME}` interpolates from this connector's own values and nothing else.

A shell form exists for credentials that have no HTTP probe — `gh auth status` is the
reason it exists — and runs through `sandbox.mjs` with a throwaway
`workspaces/.verify-<name>`, so it reaches `$HOME` and nothing durable besides. A Pi
prompt is not an option: a health check that costs tokens and returns a different answer
each time is not a health check.

Whatever ran, **its output passes through `runtime.mjs#sanitise` before it becomes a
status.** A failing `curl` echoes request headers, and `status.json` is displayed in a
console.

## Expiry, and what it is really for

Most tokens do not announce when they expire, so `expires.at` is usually just what the
person typed when they pasted one in. That is worth having — it is the difference between
a warning and an outage — but it is not the valuable signal.

The valuable signal is the **transition**: verify was passing, and now it is not. That
is what reaches a person, and it needs no expiry date to work.

## How a person finds out

The agent owns the timer. That is not a new liberty — `follow-up.mjs`, `daily.mjs`, and
`cron.mjs` each hold one, and the control plane still has no scheduler.

On a pass → fail transition the agent emits a frame and the control plane records a
direct message on the agent's own stream carrying `kind: "connector_failed"`. The web
already renders a message with a `kind` as an event card rather than as speech, and the
unread badge already counts it. A lapsed Jira token arrives in the owner's rail as a
card, and **no notification system was built** — the same trick `TASK_REPORT` plays.

## The account side

`connectors` is a collection beside `skills` and `config_maps`, with the same
`visibility`, the same `visible_to_agent`, the same publish and adopt and identity rules.
`account.refresh` carries a `connectors` list, which takes `agent_storage.version` from
6 to 7.

`POST /agents/{id}/connectors/{connector_id}/verify` is an `AGENT_DATA` relay, so the
backend never talks to Jira. Verify status is meaningful only where the credential is, so
it is read live through the relay and **never persisted on the control plane**.

## Not in the repository

Skills, config maps and knowledge push to and pull from a git branch. **Connectors
deliberately do not**, and `skill_repository.py` has no `connectors/` folder.

This was considered and rejected rather than overlooked. The reasons, in order:

**The catalog is already the distribution mechanism.** Getting a connector into a fresh
account is what a template is *for* — versioned with the release, reviewed by pull
request, and filled in by the person who holds the credential. A branch would be a
second and worse way to do the same thing, and the two would disagree the first time a
template shipped a corrected probe.

**What travels is inert.** A secret exports by name only, which is right for a config
map — the values it carries are settings, and a map missing one still configures
something. A connector missing its credential configures nothing: it imports, reports
`unconfigured` for ever, and its health check never has an answer. That is not a
connector, it is a reminder to go and set one up, filed somewhere nobody looks.

**A branch of connectors is a map of the estate.** Even by name only, the folder would
list every service the account reaches, with its site URLs, its account emails, and the
shape of each credential. Each of those is individually unremarkable; the folder is not,
and a skills branch is routinely shared more widely than the credentials it implies.

So the ways a connector legitimately moves are: **the catalog**, for a new one, and
**`account.refresh`**, which copies an account's connectors to the agents that may see
them, credential included, over the authenticated channel that exists for exactly this.

The one other path is the **portable archive**, which is a different thing and stays:
that moves one agent wholesale to another machine, so its connectors travel with its
memory and its crontab. `config-maps/.env` is excluded there as it always was, so the
secret values do not travel either — the copy re-seeds them from its next account sync.
`status.json` is excluded too, being one machine's answer about one credential at one
moment.

## The catalog

Some connectors ship with the product, under `app/connectors/catalog/<slug>/`, as the
same two files. They are authored in the repository, reviewed by pull request, and
versioned with the release: read-only at runtime, no network call, no new trust boundary,
and the catalog's version is the backend's version. An organization that wants its own
catalog points `/api/v1/skill-repository` at a branch with a `connectors/` folder, which
is the pull described above — two mechanisms, no overlap.

**Adding a catalog entry copies it.** The result is an ordinary connector row with a
freshly minted id, owned by the account, editable and publishable and deletable like any
other; nothing afterwards distinguishes it from one written by hand. Provenance is
recorded for a nudge, never for an update:

```json
"source": { "scope": "catalog", "template": "jira", "version": "2026.09" }
```

That lets a console offer "a newer template exists, here is the diff" and leave the
decision to the person. It must never apply on its own. A linked template means an
upstream edit can break a working integration from outside the account, and it drags in
conflict resolution and migrations behind it. Copy-on-add is the same call already made
for account → agent import.

This is the rule the whole catalog depends on. The `github`/`notion`/`confluence`/`http`
knowledge connectors were removed because **the platform implemented each provider**. A
catalog entry is content: a `SKILL.md` a person could have written and a probe they could
have configured. The moment `verify` grows a `"type": "jira"` branch with provider code
behind it, that abstraction is back.

### What a template has to declare

A template cannot hold the site URL, the project key, or the token, so it must declare
what the person supplies — and names alone are not enough to build a setup screen from:

```json
"inputs": [
  { "key": "JIRA_SITE", "label": "Site URL", "required": true,
    "example": "https://acme.atlassian.net", "pattern": "^https://[A-Za-z0-9.-]+(:[0-9]{1,5})?$",
    "help": "The base URL only — no trailing slash, and no /jira or /browse suffix." },
  { "key": "JIRA_TOKEN", "label": "API token", "secret": true, "required": true,
    "help": "Atlassian → Account settings → Security → Create and manage API tokens." }
]
```

`multiline: true` marks a value that has newlines in it — a private key, a
`known_hosts` line or two — and the console draws a textarea instead of an `<input>`,
which strips the line breaks out of a paste without saying so. A multiline secret is
not masked: there is no way to obscure a textarea that works across browsers, and it is
write-only afterwards either way.

**An optional input may be interpolated by the health check only where instantiation
can prune it.** A `${NAME}` in a probe has to resolve or the whole check reports
`unconfigured` — so naming an optional value takes the check down for everyone who left
it blank, including the part that proves the service answers at all.

There are two ways out, and no third:

- In the `auth` block or a header, where `without_unset_auth` removes it as the
  template is copied. This is how one HTTP template serves both a service that wants a
  bearer token and one that wants nothing: with no token the `auth` block is not
  stored, and what is left is an ordinary probe that still checks the endpoint. Pruning
  reaches those two places only, so a template cannot lose its URL or its expected
  status this way.
- Anywhere else, read it from the environment inside a shell probe (`$NAME`, or
  `${NAME:-default}`, neither of which the interpolation pass sees). This is how the
  GitHub template checks an SSH key that is usually not there.

`test_a_health_check_only_interpolates_values_that_are_always_set` holds every shipped
template to this.

**A pattern is matched against the whole value** — `re.fullmatch` on the server, and
the console wraps it as `^(?:…)$`. A pattern that reads like a prefix test is not one:
`^/` accepted the string `/` and nothing else, which quietly refused every health-check
path but the default.

Think twice before giving an optional input a `default`, too: a default is stored
whether or not anything else about that feature was filled in, which claims a name in
the one-owner value namespace on behalf of a feature nobody is using. Default it in the
probe and the skill instead.

`inputs` is authoritative in a template; adding one derives `normal_values` from the
answers that are not secret and `secret_values` from the names of the ones that are. In a
stored connector those two fields are the record, as they are for a config map.

Be clear about where the value is. Perhaps a fifth of it is the `curl` recipes. The rest
is that `help` line and a probe that is correct — nobody writes
`GET /rest/api/3/myself → 200` from memory, and that is content a reviewer can check.

`inputs` is worth having for hand-written connectors too: it turns the connector form
from a bare key/value grid into a setup screen.

### What ships

| Template | Credential | Verify |
| --- | --- | --- |
| `github` | `GH_TOKEN`, optional SSH key | `gh auth status`, then the key if there is one (shell) |
| `gitlab` | instance URL, token, optional SSH key | `GET /api/v4/user` → 200 |
| `git-ssh` | host, port, user, private key | `ssh -T` to the host (shell) |
| `jenkins` | controller URL, username, API token | `GET /api/json?tree=mode` → 200 |
| `jira` | site, email, API token | `GET /rest/api/3/myself` → 200 |
| `confluence` | site, context path, email, API token | `GET …/rest/api/user/current` → 200 |
| `http-bearer` | base URL, probe path, optional token | the supplied probe path → 200 |

**A forge connector can clone over SSH.** `github` and `gitlab` take an optional key,
host, port and pinned host key beside the token, because the two credentials answer
different questions on the same service: the token drives the API, and some
repositories — or a `.gitmodules` full of `git@` URLs — are only reachable over SSH.
With a key the skill writes a `~/.ssh/config` block once into the durable `$HOME` and
clones natively; without one it keeps the old behaviour of rewriting `git@` URLs to
HTTPS and using the token. The skills are explicit that setting up both is the failure
mode: an `insteadOf` rewrite is applied before the SSH config is consulted, so a
leftover rewrite silently sends every clone over HTTPS and the key looks ignored.

`git-ssh` stays, and is still the answer for a host with no API — a Gerrit, a Bitbucket
Server, a plain `git@` box. The difference is whether there is a token worth having
alongside the key.

GitHub's shell probe checks the SSH key too, when one is set; GitLab's declarative HTTP
probe checks the token only, and its skill says so and tells the agent how to test the
key itself. A declarative probe is worth more than the extra coverage — turning it into
a shell script to reach an optional credential would give up the part a reviewer can
read before it runs.

**Jenkins is three fields and an HTTP probe**, because that is all a controller needs:
a base URL, a user id, and that user's API token, sent as HTTP basic auth on every
request. There is no OAuth flow to run and no CLI worth installing — `jenkins-cli.jar`
needs a JVM and covers less than the JSON API, which answers on every page by appending
`/api/json`. The probe is `GET /api/json?tree=mode`: `tree` keeps the response to a few
bytes, where a bare `/api/json` on a controller with a thousand jobs is megabytes, and
an invalid credential is a 401 whether or not the instance allows anonymous reads.

Two things its `SKILL.md` exists to say, both of which cost context or a wrong answer if
the model works them out by trial. **`tree` is not optional** on reads — the default
response carries every field of every child. And **a trigger returns a queue item, not a
build**: `POST …/buildWithParameters` answers `201` with a `Location` header, and the
build number appears only when an executor picks the item up, so an agent that assumes
`lastBuild + 1` is its own will report on somebody else's build on a busy controller.
The expiry is asked for but usually empty: a Jenkins API token does not expire on its
own, so the field is there for organizations that rotate them.

Seven, not fifteen. Every shipped template is a standing obligation — APIs drift,
endpoints are deprecated, and a stale template becomes a support ticket about your
product. `http-bearer` is load-bearing in that argument: it teaches the shape, covers
every internal API there will never be a template for, and is the answer to the fifth
request. Its token is **optional** for the same reason — a good share of the internal
services it exists for are open to anything that can reach them, and a template that
insists on a credential they do not have is a template they cannot use. It accepts
plain http for the same reason, and says in the field's help what that costs when a
token is set.

Its instructions say plainly that the connector is a copy the account owns: values of
its own and a rewritten Endpoints section are expected, and both are one click away
under **Connectors → Edit**. A generic template is a starting point or it is nothing.

Two things the catalog settles that were open questions:

**GitHub is not an HTTP connector.** `gh` installs unprivileged into `~/.local/bin` and
`gh auth login` persists in `~/.config/gh`, both of which `sandbox.mjs` keeps across
conversations. So the template is mostly "use `gh`", and its health check is a shell
command — the first real justification for that escape hatch.

**Jira and Confluence are separate connectors, and their value names are namespaced.**
They are two products with two audiences: an agent that summarises the wiki has no
business in the issue tracker, and `visibility` is per connector. They are also often two
deployments — Jira on Cloud, Confluence on Data Center is a common pairing, with
different hosts, different context paths, and on Data Center a different auth scheme
entirely.

Separating them collides with the one-owner-per-value rule, since on Cloud both do use
the same Atlassian token. The fix is namespaced keys — `JIRA_TOKEN` and
`CONFLUENCE_TOKEN` — not an exception to the rule. The cost is real and small: on a
shared Cloud site the same token is entered twice and rotated twice. A console can take
the sting out by noting at edit time that another connector holds an identical value,
which is a hint and not a link — it creates no dependency between the two rows and
nothing breaks when one is deleted.

The alternative was letting one connector declare that it shares another's value. That
reintroduces exactly the coupling connectors exist to remove, and brings "what happens
when you delete the owner" with it. A duplicated secret is the cheaper problem.

### Trust

A catalog `SKILL.md` is instructions an agent follows and a `verify` block is a request
an agent makes. Adding one is an act of trust in whoever reviewed it. Keep the catalog in
the repository, keep it code-reviewed, and never fetch one from an arbitrary URL at
runtime.

## Migrating an existing pair

A skill and the config map it was always used with combine into a connector. Reuse the
**skill's existing id** as the connector's, so a git branch and any agent copies re-link
on the next sync instead of appearing twice. Offer it; never do it automatically.
