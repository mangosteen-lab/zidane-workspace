# Account resources in a git repository

An account's skills and config maps can be pushed to a branch of a GitHub or GitLab
repository and pulled back, so a set of them can be reviewed, versioned, and moved
between deployments through the same workflow as code.

The control plane talks to the provider's **REST API**, not a `git` binary: there is no
working copy, no clone directory, and the access token is never written to disk. It is
stored Fernet-encrypted in MongoDB and never returned by any read —
`GET /api/v1/skill-repository` reports only `token_configured`.

## Starting one from the template

`POST /api/v1/skill-repository/from-template` creates a **private** repository on
GitHub, fills it from the public template at
`https://github.com/mangosteen-lab/zidane-resource`, and stores it as this account's
repository in the same call. It takes a `name`, a `token`, an optional `owner` (blank
creates it under the token's own account, otherwise an organization it may create
repositories in), and `private`.

The hard part of this integration was never the token — it was knowing the layout
below, which people discovered by exporting into an empty repository and reading what
came back. The template is that layout as files, with an example of each kind in it.

**GitHub generates it, and copying is the fallback.** `POST /repos/{template}/generate`
does the whole thing in one call, and leaves no moment where the repository exists and
is empty. Two things stop it: the template must still be flagged as one in its own
settings, and the call is a **write against the template's path** — a public repository
the account does not own.

That second one is why the fallback is the normal path rather than a rare one. GitHub
lists "contribute to public repos where the user is not a member" among the things a
fine-grained token cannot do, so `generate` is refused for **every** fine-grained token
whose resource owner is not the template's owner, no matter how its permissions are set.
Somebody who has carefully ticked Administration and Contents is refused for a reason no
permission screen mentions. Classic tokens with `repo` are unaffected.

So anything but a name clash falls back to copying: read the template unauthenticated —
it is public, and no token means no token to refuse — create the repository under the
token's own owner, and commit the blobs. Every step is something a fine-grained token
can do.

A 422 is both "the template is not a template" and "the name is taken". They are told
apart, because only the first is worth a second attempt: the second is answerable in the
field the person is looking at, and retrying it another way would create nothing, fail
again, and report it from further away.

Either way the new repository holds the template's contents and none of its history — a
starting point, not a fork.

The copy path creates the repository **with** an initial commit (`auto_init`), which is
not a preference: the Git database answers a repository that has none with `409 Git
Repository is empty`, so a blob cannot be written into one. The template's files then go
in as a second commit on top, built without a base tree, so the placeholder README does
not survive. Reading the new ref is retried briefly — creating a repository and being
able to read its ref are not quite the same moment, and a miss there reads as a 404 on a
repository that plainly exists.

Connecting is part of the same action. A repository made for the account and then left
unwired looks finished and syncs nothing.

Creating a repository needs more permission than committing to one. A classic token
needs `repo`. A fine-grained token needs **Administration: Read and write** (GitHub's
own requirement for all three creation endpoints) and **Contents: Read and write** for
the copy path — and its repository access must be **All repositories**, because a token
limited to selected repositories holds those permissions over repositories that already
exist and a new one is not among them. For an organization, the token's resource owner
must be that organization and the organization must allow fine-grained tokens.

The 403 for this says so. The generic one names Contents, which is right for every other
call here and exactly wrong for this one: the token that cannot create a repository is
usually the token someone set up for committing to one.

If a copy fails after the repository exists, the error says so — otherwise a retry with
the same name reports a name clash nobody can explain.

## Repository layout

```text
skills/<name>.md
config-maps/<name>.json
knowledge/<id>/<Name>.md
knowledge/<id>/image.png
knowledge/<id>/<sub-id>/<Sub-Name>.md
```

Connectors are **not** in that list, deliberately: the catalog is how one reaches a new
account, and a connector without its credential would import inert. See
`docs/connectors.md`.

Knowledge nests: a directory inside an article's directory is an article filed under it. Images travel as binary — a GitHub tree entry only takes text, so they go through the blob API, and GitLab takes a base64 action. An import keeps the repository's own article id, so re-importing updates in place.

The two folders are the authority: whatever the branch holds in them is what an import
brings in. There is no manifest to drift out of step with the files.

A skill file is an ordinary `SKILL.md`. Its frontmatter `id:` says **which** skill it is
and `name:` says what it is called; without frontmatter the file name is used for the
name, so a skill that lacks it is renamed to its slug on a round trip.

The id is the account row's own id, written into the file on export, and an import
matches on it first: renaming a skill on the branch renames the one in the account
instead of creating a second copy beside it. A file with no id — hand-written, or from
before this existed — still matches by name and is given an id on the way in. A rename
that would collide with another skill's name is reported as a `conflict` and skipped,
since a branch may not merge two skills into one. This mirrors what knowledge already
does with `id:`, and it is the same id an agent's copy carries.

A config map is the same document the agent stores:

```json
{
    "title": "Confluence",
    "description": "Confluence is a collaboration tool …",
    "normal_values": {
        "CONFLUENCE_URL": "https://microstrategy.atlassian.net",
        "CONFLUENCE_USER": "qhu@microstrategy.com"
    },
    "secret_values": ["CONFLUENCE_TOKEN"]
}
```

**`secret_values` carries names, never values.** The values live in the account,
encrypted in MongoDB, and reach an agent only over its authenticated channel — which is
why these repositories gitignore `.env`. On import a declared name keeps whatever the
account already holds for it, and stays declared-but-unset when it holds nothing; the
response lists those as `unset_secrets`.

Visibility is not part of the repository format. It stays local: an import leaves an
existing resource's visibility alone and gives a new one the default, `all`.

## Endpoints

| Route | Purpose |
| --- | --- |
| `GET`/`PUT`/`DELETE /api/v1/skill-repository` | Read, configure, or remove the connection. A null `token` on a write keeps the stored one. |
| `GET /api/v1/skill-repository/branches` | The branch list and the repository's default branch. |
| `POST /api/v1/account/export` | Commit every skill and config map onto `branch`, created from `base` (default: the repository's default branch) if it does not exist. |
| `POST /api/v1/account/import` | Pull `branch` into the account. |

**Export only touches the files it writes.** On GitHub the new tree is built with
`base_tree`, and on GitLab each path is classified as create or update against the base
branch, so nothing else in the repository is disturbed. A resource deleted from the
account remains as a file until someone removes it.

**Import only adds and overwrites.** The branch wins for everything it contains; a
resource the branch does not mention is left exactly as it is.

Branch names are validated before any request is made: no `..` segments, no trailing
slash, and only `A-Za-z0-9._/-`.
