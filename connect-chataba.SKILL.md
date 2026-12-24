---
id: 10a9ae86-479e-4e23-aefd-4400adde9235
name: connect-chataba
description: Connect to ChatABA/Toil to submit validation jobs, rerun jobs, or read job tracking pages. Use for direct ChatABA API access, mstr-test-scripts runners, or GitHub-comment triggers and result lookups.

metadata:
  category: connectors
  tags: chataba,toil,automation,connector
  connectors: github
---

# Connect to ChatABA

## Select the connection mode

Support Windows, Linux, and macOS. This connector owns host selection, authentication, transport, and secret-safe errors. Calling workflows own suite selection, payload parameters, confirmation gates, and result interpretation.

- **GitHub comments:** Load `connect-github` to read PRs/results or post OCR trigger comments. Do not resolve ChatABA configuration or credentials just to post/read comments or include existing track links in a report. Posting a trigger comment starts work and requires the calling workflow's confirmation gate.
- **Direct HTTP:** Resolve the ChatABA target below for track-page reads and validation API submissions. Load `connect-github` only if recovering a payload or checking results requires PR comments.
- **Test-script runner:** Resolve the target and submission credential below, then follow the runner preflight. Git checkout/authentication stays with the calling workflow and `connect-gitlab`/`git-repo-operate`.

## Configuration and credentials

Use `read-secrets-and-config-maps` to read `chataba.json` under `AI_AGENT_CONFIG_MAPS_FOLDER` when configuration is not already supplied by the process environment:

| Key | Purpose | When needed |
| --- | --- | --- |
| `CHATABA_URL` | ChatABA web/service URL | Direct HTTP or runner submission |
| `CHATABA_ADMIN_API_TOKEN` | Secret used in the validation payload's `APIToken` field | API or runner submission only |
| `CHATABA_OM_USER` | Web-login user | Only if a track-page read requires an authenticated web session |
| `CHATABA_OM_PASSWORD` | Web-login password secret | Only with the documented web-login flow |

Prefer non-empty process environment values; otherwise use `normal_values` for URL/user and resolve declared secret names from the environment, then the local config-map `.env`. Report missing key names and sources checked, never secret values. Do not request secrets in chat. Do not lift a credential out of an old job payload or a checked-in script to use in a request of your own — a runner that submits using its own embedded credential is a separate case, governed by the runner preflight below.

`CHATABA_URL` may be a login-page URL (the current config uses `/login`). Parse and validate it as an HTTP(S) URL without embedded credentials, query, or fragment. Remove a terminal `/login` (and trailing slash) to obtain the service base, preserving any deployment path prefix. Use this normalized base for `/api/abavalidation` and `/users/...` paths; never append them after `/login`. Do not use a historical hostname from examples as a fallback. Prefer HTTPS where supported; use an explicitly configured internal HTTP target only on the trusted internal network and never disable TLS verification.

Keep credentials scoped to their service and operation:

- Track reads start without the admin token. Never attach `APIToken` to GET URLs or use it as an undocumented bearer token. If login is required, use only a verified, documented web-session mechanism with the OM credentials; if unavailable, stop and report the access requirement rather than guessing login endpoints or form fields.
- Submission uses only `CHATABA_ADMIN_API_TOKEN` in the JSON body. Never substitute GitHub/GitLab tokens or the OM password.
- Validate input track URLs against the normalized configured target before fetching; stop on an unconfirmed scheme/host/port/path-prefix mismatch. Normalize default ports when comparing origins. Validate or URL-encode member and job ID path segments.
- Do not send credentials to linked output hosts. Reject redirects on authenticated requests; review any new target before making a separate request. Keep tokens, cookies, and unredacted payloads out of commands, files, history, logs, and reports.

## Direct HTTP operations

Use a shell-appropriate client with explicit timeouts and HTTP error handling; Python (`python` or `python3`) is available across all supported platforms. Keep secret-bearing requests and responses in memory and redact before displaying errors.

| Request relative to normalized base | Purpose |
| --- | --- |
| `GET /users/{member}/jobs/{job_id}/track` | Read job state and original trigger details |
| `POST /api/abavalidation` | Submit a new validation job |

For submission, wait for the calling workflow's authorization, preserve its selected payload fields, and replace any old `APIToken` with the resolved current token in memory. Send JSON with `Content-Type: application/json`; use a bounded timeout (for example 60 seconds) and disable automatic redirects and POST retries. A read-only check or dry run must never submit a job.

A successful submission requires a successful HTTP status, valid JSON, API `code: 200`, and non-empty `job_ids`. A typical response is:

```json
{"code": 200, "job_ids": "aef427fca20211f180fe32dafb1c2b52"}
```

Extract each returned job ID according to the verified response format; do not guess how to split an unfamiliar value. Build each track URL as `<normalized-base>/users/<Member>/jobs/<job_id>/track`, using the submitted member. Return job IDs and URLs to the calling workflow. Acceptance is not test completion.

For HTTP, API, timeout, login-page, or JSON errors, report the operation, HTTP status when available, and a concise redacted error. A timeout or malformed success response may mean the job was created: mark the submission as uncertain and inspect job state or PR comments before any retry. Never automatically submit a duplicate.

## Test-script runner preflight

Before running a ChatABA `run.py` from the verified `mstr-test-scripts` checkout:

1. Inspect its documentation and configuration/HTTP code without exposing embedded secrets. Verify the effective endpoint, authentication source, payload construction, output/logging, and any supported dry-run behavior. Do not assume that setting environment variables overrides hard-coded script values.
2. Supply the normalized URL and current API token through the runner's documented environment/configuration mechanism. Prefer child-process environment or protected stdin; do not put tokens in command arguments, tracked configuration, or temporary payload files. Establish whether the runner actually uses the resolved target and token.
3. **Stop and report** if the runner would leak secrets into displayed output or a persistent log, or if it retries submissions automatically. Both are unrecoverable once they have happened: a secret in `test_log.txt` has to be rotated, and a duplicate submission has already consumed test capacity.
4. **A runner that ignores the supplied values and uses its own embedded endpoint and credential is not, by itself, a reason to stop.** Compare its effective endpoint with the normalized `CHATABA_URL`: proceed when scheme, host and port match, and stop when they do not — an embedded endpoint pointing elsewhere would submit jobs to an unintended ChatABA, which is the risk actually worth refusing over. A checked-in credential is already exposed to everyone with repository access, so declining to use it protects nothing that is not already lost. When you proceed this way, say so in the report: name the endpoint used, and note that the submission carried the runner's embedded credential rather than the resolved one. Do not edit helper code and do not replace the suite with a guessed API payload.
5. The transport rules under *Direct HTTP operations* — bounded timeout, no automatic redirects, no POST retries — govern requests **this connector makes itself**. A third-party runner's own request options are a quality observation worth reporting, not a precondition for executing it.
6. Honor the workflow's confirmation gate and exact suite/build/member arguments. Redact dry-run output and errors before display; do not allow secret-bearing output into `test_log.txt` or other persistent logs.
7. Validate returned job IDs as above and report only the newest relevant log entries, redacted. Preserve member-to-job mappings and distinguish submitted, running, completed, failed, and uncertain states.
