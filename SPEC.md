# Caspod SPEC

What Caspod does is in IDEA.md. This file holds only the optional parts
it activates, its overrides of AI.md and the technical contracts of
IDEA.md features AI.md has no contract for. Everything else follows AI.md.

## Optional parts

- PART 34: REQUIRED

## Overrides

The first three apply only to the workspace IDE.

### JavaScript on the IDE page

Overrides "works without JavaScript" (PART 16):

- The terminal and the debugger require JavaScript. Without it the page
  says so.
- The editor requires JavaScript only for its editing aids. Without it,
  viewing, editing and saving a file work through the file page and form.
- File drag and drop is an enhancement; the file forms work without it.
- Opening and closing terminals and debug sessions and starting language
  servers are done by the IDE page's scripts and have no form.

### Live two-way channels

Overrides "server pushes over an EventSource or the notification
WebSocket" (PART 16): terminals, language servers and debug sessions each
use their own WebSocket.

### Scoped file budget

`components/editor.js`, `components/terminal.js` and
`components/debugger.js` may each hold up to 800 non-blank,
non-comment lines instead of 300. Editor and terminal libraries are
vendored under `static/vendor/` as PART 16 requires.

### Registration mode

Overrides the `open` default (PART 34): `user.registration.mode`
defaults to `private`. An operator may set `open`.

### Build defaults

Overrides the `builds.*` defaults: disk `20g` (not `4g`), memory `4g`
(not `2g`), CPUs `2` (not `1`), timeout `30m` (not `15m`). The process
limit keeps its default.

### Build disk limit

Overrides the enforcement method only (`docker run --storage-opt`,
overlay2 on XFS): the built-in runtime enforces the `builds.*` disk limit.
The limit covers all space a build can write, reaching it fails the build
with `disk_limit`, and startup probes that it is enforced; if not, builds
are refused with `disk_quota_unsupported`.

### Agent channel

Overrides "anything the server delivers to an agent is a signed
instruction" (PART 33): terminal input, file operations, language server,
debug and preview traffic travel unsigned over the agent channel. It acts
only inside a workspace that a signed instruction created on that agent.

## Contracts

### Storage

Per PART 10, user-owned rows live in `users.db` and carry `user_id`;
project-wide rows live in `server.db`.

| Table | Database | Holds |
|-------|----------|-------|
| `workspaces` | users | name, project type, state, priority, limits, activity, `agent_id` (empty: the server) |
| `workspace_collaborators` | users | workspace, invited user, time |
| `workspace_backups` | users | workspace, file, size, checksum, time |
| `workspace_usage` | users | samples, kept 30 days |
| `workspace_quotas` | users | per-user limits |
| `templates`, `snippets` | users | owner content |
| `editor_settings` | users | settings and language overrides |
| `git_credentials` | users | host, username, encrypted token |
| `images` | server | reference, digest, size, last used |
| `registries` | server | address, username, encrypted secret |

- A user's export holds their rows without secrets; deleting the account
  removes their rows, containers, files and backups.
- Workspace files, images and container state live under `{data_dir}`;
  backups under the backup directory (PART 22), encrypted.
- Secrets are encrypted at rest with a key from `secrets.yml`, and are
  never returned or logged.

### Agent

- The agent runs the same container runtime, language tools and preview
  forwarding as the server, under the same rules.
- Lifecycle changes are PART 33 signed instructions of the types in
  IDEA.md. Outcomes go to `agents/outcomes`.
- The agent opens `agents/channel` over TLS with its token and keeps it
  open, reconnecting with backoff. The server checks user membership
  before relaying; the agent accepts only workspaces placed on it.
- Frames carry a workspace, a stream and data; streams are the messages
  under WebSockets plus files and preview requests. Frames stay under
  1 MiB; larger data is chunked.
- Backups travel over the channel in chunks, are verified by checksum and
  are stored and encrypted by the server.
- Git credentials are sent only when an operation needs them and are never
  written to the agent's disk.
- Terminal opens, commands run by tasks and every instruction are audited.
- `channel` and `outcomes` are reserved agent names.
- An offline agent's workspaces answer `503`; nothing is moved. A new
  workspace is refused when no machine has capacity.

### Container runtime

- Runs OCI images without an external engine and without root.
- Each workspace has its own user, process, mount and network namespaces,
  a default-deny seccomp profile, no added capabilities and cgroup v2
  limits for CPU, memory and processes; disk use is capped.
- If the host cannot enforce this, workspace creation is refused with
  reason `isolation_unavailable` and the missing prerequisite. A workspace
  never starts with weaker isolation.
- Images are addressed by digest after resolution, and every layer is
  checked against its digest. Archive entries cannot escape the root.
- Registries are reached over `https` under the outbound URL policy.
- Outbound traffic from a workspace cannot reach loopback, link-local,
  private ranges or the server.
- A failed pull is retried 3 times with exponential backoff.
- Image builds are a user-supplied-source build path and take the
  `builds.*` configuration and limits of AI.md, with the disk limit
  enforced as above.

### Workspace lifecycle

States: `initializing`, `ready`, `active`, `idle`, `sleeping`,
`hibernating`, `terminating`, `failed`.

- `ready` or `active` becomes `idle`, `sleeping`, `hibernating` and
  `terminating` at the times in IDEA.md; activity returns it to `active`.
- Priority scales those times: high 2, normal 1, low 0.5; critical is
  never removed.
- The sweep is a scheduler task (PART 19) and is safe to run twice.
- A warning is sent through notifications (PART 18) before each step.
- A failed backup stops hibernation or removal.
- One state change runs per workspace at a time; a second one answers
  `409`. A crash leaves `failed` or the last completed state.
- Project files are read in this order: DevContainer, Gitpod, editor
  settings, detection. Privileged mode, added capabilities, host mounts
  and raw run arguments are ignored and reported.

### Files

- Paths are relative to the workspace root and resolved without following
  links out of it.
- Every read returns a revision. A write sends the revision it started
  from and answers `409` if the file changed since.
- Uploads follow the request limits of AI.md.
- History is the workspace's saved versions, the last 20 per file.

### WebSockets

- Upgrade needs a session cookie with an own-origin `Origin`, or a bearer
  token, and workspace membership. Membership is checked again when a
  collaborator is removed, which closes their connections.
- `HEAD` answers `405`.
- Messages are JSON objects with `type`; a message over 1 MiB closes the
  connection.
- Terminal, client: `input {data}`, `resize {cols, rows}`. Server:
  `output {data}`, `exit {code}`. `data` is base64.
- A terminal outlives a dropped connection for 10 minutes and replays its
  last 1000 lines.
- Language server: `lsp {message}` carrying Language Server Protocol.
- Debugger: `dap {message}` carrying Debug Adapter Protocol.
- Clients reconnect with backoff (PART 16).

### Language tools

Language servers, formatters, linters and debug adapters run inside the
workspace with its limits. A missing tool is installed there on first use;
if that fails, the feature reports `tool_unavailable`.

### Live preview

- The server forwards only to a port of that workspace's own container, on
  the address the runtime assigned. No user input selects the host.
- Allowed ports are 3000 to 9000.
- Every preview response carries `Content-Security-Policy: sandbox
  allow-scripts allow-forms`, so it has no access to the Caspod origin.
- The preview URL is `/previews/{token}/{*path}`. It holds a random token, valid while the preview runs.
  Caspod cookies and `Authorization` are never forwarded.
