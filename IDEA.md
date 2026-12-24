## Project description

Caspod is a self-hosted cloud IDE. It gives developers a complete
development environment in the browser, running on their own server, with
no plugins and no separately installed container engine.

Each project lives in a workspace: an isolated container with its own
files, terminals, Git repository, language tooling, tasks and debugger.
Caspod detects what kind of project it is, honors the project's existing
DevContainer, Gitpod or editor settings, and manages the workspace's
lifecycle, putting idle workspaces to sleep to save resources. The
interface adapts from phones to very large displays.

It is for individual developers and small teams who want the convenience
of a hosted cloud IDE while keeping code and data on infrastructure they
control.

## Project variables

project_name:    caspod
project_org:     webappsrust
# STABLE — change only on an explicit rename or fork reset
internal_name:   caspod
# STABLE — change only on an explicit rename or fork reset
internal_org:    webappsrust
app_name:        Caspod
maintainer_name: casjay

## Business logic

### Product scope & non-goals

Component: agent

**Target users:**
- Developers working from any device, including phones and tablets
- Small teams sharing one self-hosted development server
- Operators who run that server

**Features:**

- **Workspaces**: create, clone, start, stop, pause, hibernate, back up,
  restore and delete isolated development environments
- **Container runtime**: built into Caspod and compatible with standard
  (OCI) images; pull, build, tag and prune images; public and private
  registries (Docker Hub, GHCR, Quay, GCR, GitLab)
- **Project detection**: configuration comes from, in order of priority,
  DevContainer files, Gitpod files, editor settings files, then
  auto-detection of the language, framework or build system
- **Editor**: syntax highlighting, multiple cursors, auto-closing pairs,
  comment toggling, bracket and indent coloring, tag renaming, color
  preview, folding, optional minimap, Emmet, spell checking, word count,
  focus mode, Markdown preview (math and diagrams), command palette,
  auto-save, format on save and paste, optional Vim mode
- **Editor gutter**: breakpoints, line numbers, Git change markers,
  folding controls and warnings for problematic characters
- **Code intelligence**: completion, parameter hints, hover help, go to
  definition, find references, rename and diagnostics through language
  servers for JavaScript, TypeScript, Python, Rust, Go, Java, PHP, C,
  C++, HTML, CSS, JSON, YAML, Markdown, Dockerfile, shell and SQL, with
  matching formatters and linters
- **Files**: file tree with Git status and icons, upload, download, move,
  copy, rename, history and restore
- **Search**: file, text and symbol search, fuzzy finder, recent files,
  project-wide replace
- **Terminals**: several terminals per workspace, tabs and splits,
  clickable links and file paths
- **Git**: status, staging by file, hunk or line, commit, push, pull,
  fetch, branch, merge, rebase, stash, remotes, diff, log and blame
- **Tasks**: tasks detected from package.json, Makefile and Cargo.toml,
  plus custom tasks
- **Debugging**: breakpoints, stepping, call stack, variables and watches
  for JavaScript, TypeScript, Python, Rust, Go, Java, C and C++
- **Live preview**: serve a workspace's web project with automatic reload
- **Templates and snippets**: new-file templates by file type with header
  variables (author, license, date, file name), built-in and user-defined
  snippets
- **Scheduling**: idle workspaces move to sleeping, then hibernating,
  then removed, with a warning before each step; workspace priority
  lengthens or shortens those times
- **Extra machines**: an operator can add shared machines that run
  workspaces, and users can add their own for their own workspaces;
  work on them is the same as on the server
- **Resource control**: per-workspace and server-wide CPU, memory, disk,
  process and port limits, and per-user quotas with fair sharing
- **Sharing**: a workspace owner may invite collaborators; off by default

**Default values:**

| Setting | Default | Maximum |
|---------|---------|---------|
| CPU per workspace | 2 cores | 8 cores |
| Memory per workspace | 4 GB | 16 GB |
| Disk per workspace | 20 GB | 100 GB |
| Processes per workspace | 1024 | - |
| Open terminals | 10 | - |
| Workspaces per user | 5 | - |
| Workspaces per server | 100 | - |

- Idle after 30 minutes, asleep after 2 hours, hibernated after 24 hours,
  removed after 7 days, with a 5 minute warning
- A workspace marked critical is never removed automatically
- A backup is taken before hibernation and before removal
- Default workspace image: Alpine Linux
- Image builds: 20 GB of disk, 4 GB of memory, 2 CPUs and 30 minutes by
  default
- Editor defaults: 2-space indent, wrap at 160 columns, dark theme

**Non-goals:**
- Plugins or an extension marketplace: features are built in
- Requiring Docker or another external container engine
- Desktop or native mobile applications
- Machine-learning driven scheduling or predictive scaling
- Real-time co-editing of one file by several people
- Moving a workspace between machines, or restarting it elsewhere when
  its machine is offline

**Data sources:**
- Users' own files and Git repositories
- Container images from configured registries

### Roles & permissions

- **Visitor**: sees public pages and signs in; no workspace access.
  Accounts are invite-only by default: the administrator invites or
  creates users, and may open public registration
- **User**: creates and manages their own workspaces, files, terminals,
  snippets, templates, editor settings and own machines, within their quota
- **Collaborator**: works inside a workspace shared with them; cannot
  delete it, change its limits or share it further
- **Server administrator**: manages the instance, user quotas, images,
  registries, shared machines and running workspaces; does not open users' files or
  terminals

Regular user accounts and workspace sharing need multi-user support
(AI.md PART 34), which SPEC.md activates.

### Data model & sensitivity

- **Workspace**: owner, name, project type, state, priority, resource
  limits, last activity. Private to the owner and collaborators.
- **Workspace content**: files, Git history, terminal output, task and
  debug logs. Sensitive: source code and possibly secrets.
- **Machine assignment**: the agent a workspace runs on; none means the
  server itself.
- **Collaborator grant**: workspace, user, when granted.
- **Image**: name, tags, size, source registry, last used.
- **Registry credential**: registry, username, secret. Secret.
- **Git credential**: remote host, username, access token. Secret.
- **Template and snippet**: owner, name, file types, content.
- **Editor settings**: per user, with per-language overrides.
- **Usage record**: resource use and activity per workspace over time.
  Reveals working habits; kept 30 days.
- **Workspace backup**: snapshot of a workspace. As sensitive as its
  content.

**Business rules:**
- A workspace has exactly one owner
- A workspace never exceeds the server maximums or its owner's quota
- Deleting a workspace removes its container and files
- Removal of an idle workspace always follows a warning and a backup

### Trust boundaries & external services

- **Untrusted**: all browser input, uploaded files, cloned repositories,
  project configuration files, container images, and all code run inside
  a workspace
- **Trusted**: the operator and the server's own configuration
- **Container registries and Git remotes**: third-party services, listed
  below; their content is untrusted
- **Language servers, formatters, linters and debuggers**: run inside the
  workspace, never on the host; if one is unavailable, that feature is
  disabled and editing continues
- **Package registries** reached from a workspace: untrusted
- **Shared machines**: enrolled by an administrator and trusted only with
  the workspaces placed on them
- **Users' machines**: untrusted; they hold only their owner's
  workspaces, and nothing they send is trusted. The owner of a machine can
  read everything on it, which collaborators are told
- **Offline machines**: if one cannot reach the server its
  workspaces keep running but cannot be opened, and others keep working

**Third-party services** (only those a user or operator actually uses):

| Name | Purpose | Data that leaves | Policy | On failure |
|------|---------|------------------|--------|------------|
| Docker Hub | pull images | image name, server address | https://www.docker.com/legal/docker-privacy-policy/ | cached images keep working |
| GitHub and GHCR | Git remote, images | repository or image name, user's commits, server address | https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement | local work unaffected |
| Quay | pull images | image name, server address | https://www.redhat.com/en/about/privacy-policy | cached images keep working |
| Google registry | pull images | image name, server address | https://cloud.google.com/terms/cloud-privacy-notice | cached images keep working |
| GitLab | Git remote, images | repository or image name, user's commits, server address | https://about.gitlab.com/privacy/ | local work unaffected |

A registry or remote the operator or user adds is governed by its own
terms; on failure the action reports an error.

### Threat model & abuse cases

**Assets:** the host system, other users' workspaces, source code,
stored credentials and server capacity.

**Attacker goals:** escape a container, read another user's data, steal
credentials, use the server for mining or attacks.

| Abuse case | Defense |
|------------|---------|
| Container escape | Unprivileged, minimal capabilities, no host file access |
| Hostile project configuration asks for privileges | Privileged mode, added capabilities and host mounts are refused |
| Access to another user's workspace | Ownership checked on every request and live connection |
| Path traversal in file operations or uploads | Paths confined to the workspace |
| Resource exhaustion, mining | Limits, quotas, idle handling |
| Attacks from a workspace on internal networks | Isolated container network; internal ranges blocked |
| Malicious web content in previews | Previews isolated from the Caspod session |
| Stolen agent token | Access only to that machine's workspaces; revocable |
| User's machine faking results or data | Accepted only for its owner's workspaces; checked like user input |
| User's machine collecting others' secrets | No shared registry secrets or collaborator credentials sent to it |
| Compromised server or connection driving a machine | Signed instructions; nothing runs outside a workspace |
| Secrets leaking into logs or backups | Secrets never logged; backups encrypted |

### Security decisions & exceptions

- Users run arbitrary code by design; isolation is per workspace.
- Workspaces run without server privileges (AI.md PART 24).
- The agent can run commands inside workspaces, never on its host.
- An IDE is interactive by nature: the terminal and debugger need
  JavaScript and a live two-way connection.
- Project lifecycle commands (for example post-create) run only inside
  the workspace container.
- Running containers without root may limit some runtime features; any
  need for more host privilege is a SPEC.md exception, not an assumption.

### Agent

- **Purpose**: run workspaces on extra machines (shape: workload)
- **Capabilities**: `report`, `instructions`, `stream`
- **Direction**: `both`
- **Listens**: nothing; the agent connects out to the server
- **agent_privileges**: `service-user`
- **placement**: `host`
- **Scope**: administrator (shared machines) and user (own machines)
- A user's machine runs only workspaces that user owns
- The owner may choose the server or one of their own machines; otherwise
  the workspace goes to the server or shared machine with the most free
  capacity
- On their own machine a user's CPU, memory and disk quotas do not apply;
  the workspace count quota does

**Instruction types:**

| Type | Body | Safe to repeat |
|------|------|----------------|
| `workspace_apply` | `workspace` (id), `image` (digest), `cpus` (number), `memory_bytes`, `disk_bytes`, `processes` (integers), `state` (`ready`, `sleeping` or `hibernating`) | yes |
| `workspace_delete` | `workspace` (id) | yes |
| `workspace_backup` | `workspace` (id), `backup` (id) | yes |
| `workspace_restore` | `workspace` (id), `backup` (id), `checksum` (SHA-256) | yes |
| `image_prune` | `older_than_days` (integer, 1 or more) | yes |

All fields are required and no others are accepted.

### API routes

"Owner" is the owner of the object; "member" is a workspace owner or
collaborator. Message formats are in SPEC.md.

**Workspaces:**

| Method | Path | Auth | Purpose | Request / response |
|--------|------|------|---------|--------------------|
| GET | `/api/{api_version}/workspaces` | user | List own and shared | - / workspaces |
| POST | `/api/{api_version}/workspaces` | user | Create or clone | name, repository, image or source workspace, machine / workspace |
| GET | `/api/{api_version}/workspaces/{id}` | member | Details and state | - / workspace |
| PATCH | `/api/{api_version}/workspaces/{id}` | owner | Rename, priority, limits, state | changed fields / workspace |
| DELETE | `/api/{api_version}/workspaces/{id}` | owner | Delete | - / result |
| GET | `/api/{api_version}/workspaces/{id}/logs` | member | Workspace log | - / lines |
| GET | `/api/{api_version}/workspaces/{id}/metrics` | member | Resource use | - / usage |
| GET | `/api/{api_version}/workspaces/{id}/backups` | owner | List backups | - / backups |
| POST | `/api/{api_version}/workspaces/{id}/backups` | owner | Back up now | - / backup |
| POST | `/api/{api_version}/workspaces/{id}/restores` | owner | Restore a backup | backup / workspace |
| GET | `/api/{api_version}/workspaces/{id}/collaborators` | owner | List collaborators | - / collaborators |
| POST | `/api/{api_version}/workspaces/{id}/collaborators` | owner | Invite | username / collaborator |
| DELETE | `/api/{api_version}/workspaces/{id}/collaborators/{user_id}` | owner | Remove | - / result |

**Files:**

| Method | Path | Auth | Purpose | Request / response |
|--------|------|------|---------|--------------------|
| GET | `/api/{api_version}/workspaces/{id}/files` | member | File tree | directory / entries |
| GET | `/api/{api_version}/workspaces/{id}/files/{*path}` | member | Read file | - / content |
| PUT | `/api/{api_version}/workspaces/{id}/files/{*path}` | member | Write file | content, base revision / revision |
| DELETE | `/api/{api_version}/workspaces/{id}/files/{*path}` | member | Delete | - / result |
| POST | `/api/{api_version}/workspaces/{id}/file-copies` | member | Copy | source, destination / entry |
| POST | `/api/{api_version}/workspaces/{id}/file-moves` | member | Move or rename | source, destination / entry |
| POST | `/api/{api_version}/workspaces/{id}/file-uploads` | member | Upload | files / entries |
| GET | `/api/{api_version}/workspaces/{id}/file-downloads/{*path}` | member | Download | - / bytes |
| GET | `/api/{api_version}/workspaces/{id}/file-versions/{*path}` | member | History | - / versions |
| POST | `/api/{api_version}/workspaces/{id}/file-restores/{*path}` | member | Restore a version | version / revision |

**Terminals:**

| Method | Path | Auth | Purpose | Request / response |
|--------|------|------|---------|--------------------|
| GET | `/api/{api_version}/workspaces/{id}/terminals` | member | List | - / terminals |
| POST | `/api/{api_version}/workspaces/{id}/terminals` | member | Open | size / terminal |
| GET | `/api/{api_version}/workspaces/{id}/terminals/{terminal_id}` | member | Details | - / terminal |
| DELETE | `/api/{api_version}/workspaces/{id}/terminals/{terminal_id}` | member | Close | - / result |
| GET | `/api/{api_version}/workspaces/{id}/terminals/{terminal_id}/ws` | member | WebSocket upgrade | input, resize / output |

**Git:**

| Method | Path | Auth | Purpose | Request / response |
|--------|------|------|---------|--------------------|
| POST | `/api/{api_version}/workspaces/{id}/git/repositories` | member | Init or clone | remote / status |
| GET | `/api/{api_version}/workspaces/{id}/git/status` | member | Status | - / changes |
| POST | `/api/{api_version}/workspaces/{id}/git/staged-changes` | member | Stage file, hunk or line | selection / status |
| GET | `/api/{api_version}/workspaces/{id}/git/commits` | member | Log | - / commits |
| POST | `/api/{api_version}/workspaces/{id}/git/commits` | member | Commit | message / commit |
| GET | `/api/{api_version}/workspaces/{id}/git/diffs` | member | Diff | refs or path / diff |
| GET | `/api/{api_version}/workspaces/{id}/git/blames/{*path}` | member | Blame | - / lines |
| POST | `/api/{api_version}/workspaces/{id}/git/pushes` | member | Push | remote, branch / result |
| POST | `/api/{api_version}/workspaces/{id}/git/pulls` | member | Pull | remote, branch / result |
| POST | `/api/{api_version}/workspaces/{id}/git/fetches` | member | Fetch | remote / result |
| POST | `/api/{api_version}/workspaces/{id}/git/checkouts` | member | Check out | ref / status |
| POST | `/api/{api_version}/workspaces/{id}/git/merges` | member | Merge | ref / result |
| POST | `/api/{api_version}/workspaces/{id}/git/rebases` | member | Rebase | ref / result |
| POST | `/api/{api_version}/workspaces/{id}/git/stashes` | member | Stash or apply | action / status |
| GET | `/api/{api_version}/workspaces/{id}/git/branches` | member | List branches | - / branches |
| POST | `/api/{api_version}/workspaces/{id}/git/branches` | member | Create branch | name, ref / branch |
| GET | `/api/{api_version}/workspaces/{id}/git/remotes` | member | List remotes | - / remotes |
| POST | `/api/{api_version}/workspaces/{id}/git/remotes` | member | Add remote | name, url / remote |
| DELETE | `/api/{api_version}/workspaces/{id}/git/remotes/{name}` | member | Remove remote | - / result |

**Language servers, tasks, debugging, preview, search:**

| Method | Path | Auth | Purpose | Request / response |
|--------|------|------|---------|--------------------|
| GET | `/api/{api_version}/workspaces/{id}/language-servers` | member | List with state | - / servers |
| PATCH | `/api/{api_version}/workspaces/{id}/language-servers/{language}` | member | Start or stop | state / server |
| GET | `/api/{api_version}/workspaces/{id}/language-servers/{language}/ws` | member | WebSocket upgrade | requests / responses |
| GET | `/api/{api_version}/workspaces/{id}/tasks` | member | List | - / tasks |
| POST | `/api/{api_version}/workspaces/{id}/tasks` | member | Define | name, command / task |
| GET | `/api/{api_version}/workspaces/{id}/tasks/{task_id}` | member | Details | - / task |
| POST | `/api/{api_version}/workspaces/{id}/tasks/{task_id}/runs` | member | Run | - / run |
| DELETE | `/api/{api_version}/workspaces/{id}/tasks/{task_id}/runs/{run_id}` | member | Stop | - / result |
| GET | `/api/{api_version}/workspaces/{id}/tasks/{task_id}/runs/{run_id}/logs` | member | Output | - / lines |
| GET | `/api/{api_version}/workspaces/{id}/debug-sessions` | member | List | - / sessions |
| POST | `/api/{api_version}/workspaces/{id}/debug-sessions` | member | Create | launch settings / session |
| DELETE | `/api/{api_version}/workspaces/{id}/debug-sessions/{session_id}` | member | End | - / result |
| GET | `/api/{api_version}/workspaces/{id}/debug-sessions/{session_id}/ws` | member | WebSocket upgrade | commands / events |
| GET | `/api/{api_version}/workspaces/{id}/previews` | member | List | - / previews |
| POST | `/api/{api_version}/workspaces/{id}/previews` | member | Start on a port | port / preview URL |
| DELETE | `/api/{api_version}/workspaces/{id}/previews/{preview_id}` | member | Stop | - / result |
| POST | `/api/{api_version}/workspaces/{id}/searches` | member | Search files, content, symbols | query / matches |

**Templates, snippets, settings:**

| Method | Path | Auth | Purpose | Request / response |
|--------|------|------|---------|--------------------|
| GET | `/api/{api_version}/templates` | user | List | - / templates |
| POST | `/api/{api_version}/templates` | user | Create | template / template |
| GET | `/api/{api_version}/templates/{id}` | user | Details | - / template |
| PATCH | `/api/{api_version}/templates/{id}` | owner | Change | fields / template |
| DELETE | `/api/{api_version}/templates/{id}` | owner | Delete | - / result |
| GET | `/api/{api_version}/snippets` | user | List | - / snippets |
| POST | `/api/{api_version}/snippets` | user | Create | snippet / snippet |
| GET | `/api/{api_version}/snippets/{id}` | user | Details | - / snippet |
| PATCH | `/api/{api_version}/snippets/{id}` | owner | Change | fields / snippet |
| DELETE | `/api/{api_version}/snippets/{id}` | owner | Delete | - / result |
| POST | `/api/{api_version}/snippets/{id}/expansions` | user | Fill in variables | file context / text |
| GET | `/api/{api_version}/editor-settings` | user | Own settings | - / settings |
| PATCH | `/api/{api_version}/editor-settings` | user | Change settings | fields / settings |
| GET | `/api/{api_version}/git-credentials` | user | List, without secrets | - / credentials |
| POST | `/api/{api_version}/git-credentials` | user | Add | host, username, token / credential |
| DELETE | `/api/{api_version}/git-credentials/{id}` | user | Remove | - / result |

**Agent** (machine only, agent token):

| Method | Path | Auth | Purpose | Request / response |
|--------|------|------|---------|--------------------|
| POST | `/api/{api_version}/server/{admin_path}/agents/outcomes` | agent | Instruction result | seq, status, reason / result |
| POST | `/api/{api_version}/users/agents/outcomes` | agent | Instruction result, user's machine | seq, status, reason / result |

**Administration:**

| Method | Path | Auth | Purpose | Request / response |
|--------|------|------|---------|--------------------|
| GET | `/api/{api_version}/server/{admin_path}/workspaces` | admin | All workspaces, no content | - / workspaces |
| PATCH | `/api/{api_version}/server/{admin_path}/workspaces/{id}` | admin | Stop a workspace | state / workspace |
| GET | `/api/{api_version}/server/{admin_path}/workspaces/quotas/{user_id}` | admin | User quota | - / quota |
| PATCH | `/api/{api_version}/server/{admin_path}/workspaces/quotas/{user_id}` | admin | Change quota | limits / quota |
| GET | `/api/{api_version}/server/{admin_path}/containers` | admin | List | - / containers |
| GET | `/api/{api_version}/server/{admin_path}/containers/{id}` | admin | Details and use | - / container |
| DELETE | `/api/{api_version}/server/{admin_path}/containers/{id}` | admin | Remove | - / result |
| GET | `/api/{api_version}/server/{admin_path}/images` | admin | List | - / images |
| POST | `/api/{api_version}/server/{admin_path}/images/pulls` | admin | Pull | reference / job |
| POST | `/api/{api_version}/server/{admin_path}/images/builds` | admin | Build | source, tag / job |
| POST | `/api/{api_version}/server/{admin_path}/images/prunes` | admin | Prune | - / removed |
| POST | `/api/{api_version}/server/{admin_path}/images/{id}/tags` | admin | Tag | tag / image |
| DELETE | `/api/{api_version}/server/{admin_path}/images/{id}` | admin | Delete | - / result |
| GET | `/api/{api_version}/server/{admin_path}/images/registries` | admin | List registries | - / registries |
| POST | `/api/{api_version}/server/{admin_path}/images/registries` | admin | Add | registry, credential / registry |
| PATCH | `/api/{api_version}/server/{admin_path}/images/registries/{id}` | admin | Change | fields / registry |
| DELETE | `/api/{api_version}/server/{admin_path}/images/registries/{id}` | admin | Remove | - / result |

### Page routes

| Method | Path | Page or action | Auth | Purpose | Form fields | Paired API route |
|--------|------|----------------|------|---------|-------------|------------------|
| GET | `/workspaces` | Dashboard | user | List workspaces | N/A | N/A |
| GET | `/workspaces/new` | New workspace | user | Creation form | N/A | N/A |
| POST | `/workspaces` | Create workspace | user | Create workspace | name, source, image, machine | POST `/api/{api_version}/workspaces` |
| GET | `/workspaces/{id}` | IDE | member | Editor, files, terminals, tasks, debugger, preview, search | N/A | N/A |
| GET | `/workspaces/{id}/files/{*path}` | File | member | View and edit one file | N/A | N/A |
| POST | `/workspaces/{id}/files/{*path}` | Save file | member | Save file | content, revision | PUT `/api/{api_version}/workspaces/{id}/files/{*path}` |
| POST | `/workspaces/{id}/file-deletes` | Delete file | member | Delete file | path, confirm | DELETE `/api/{api_version}/workspaces/{id}/files/{*path}` |
| POST | `/workspaces/{id}/file-copies` | Copy file | member | Copy file | source, destination | POST `/api/{api_version}/workspaces/{id}/file-copies` |
| POST | `/workspaces/{id}/file-moves` | Move file | member | Move file | source, destination | POST `/api/{api_version}/workspaces/{id}/file-moves` |
| POST | `/workspaces/{id}/file-uploads` | Upload files | member | Upload files | files | POST `/api/{api_version}/workspaces/{id}/file-uploads` |
| POST | `/workspaces/{id}/file-restores` | Restore version | member | Restore version | path, version | POST `/api/{api_version}/workspaces/{id}/file-restores/{*path}` |
| POST | `/workspaces/{id}/searches` | Search | member | Search | query, kind | POST `/api/{api_version}/workspaces/{id}/searches` |
| POST | `/workspaces/{id}/tasks` | Define task | member | Define task | name, command | POST `/api/{api_version}/workspaces/{id}/tasks` |
| POST | `/workspaces/{id}/task-runs` | Run task | member | Run task | task | POST `/api/{api_version}/workspaces/{id}/tasks/{task_id}/runs` |
| POST | `/workspaces/{id}/task-stops` | Stop task | member | Stop task | task, run | DELETE `/api/{api_version}/workspaces/{id}/tasks/{task_id}/runs/{run_id}` |
| POST | `/workspaces/{id}/previews` | Start preview | member | Start preview | port | POST `/api/{api_version}/workspaces/{id}/previews` |
| POST | `/workspaces/{id}/preview-stops` | Stop preview | member | Stop preview | preview | DELETE `/api/{api_version}/workspaces/{id}/previews/{preview_id}` |
| GET | `/workspaces/{id}/git` | Git | member | Status, log, diff, blame, branches, remotes | N/A | N/A |
| POST | `/workspaces/{id}/git/repositories` | Init or clone | member | Init or clone | remote | POST `/api/{api_version}/workspaces/{id}/git/repositories` |
| POST | `/workspaces/{id}/git/staged-changes` | Stage | member | Stage | selection | POST `/api/{api_version}/workspaces/{id}/git/staged-changes` |
| POST | `/workspaces/{id}/git/commits` | Commit | member | Commit | message | POST `/api/{api_version}/workspaces/{id}/git/commits` |
| POST | `/workspaces/{id}/git/pushes` | Push | member | Push | remote, branch | POST `/api/{api_version}/workspaces/{id}/git/pushes` |
| POST | `/workspaces/{id}/git/pulls` | Pull | member | Pull | remote, branch | POST `/api/{api_version}/workspaces/{id}/git/pulls` |
| POST | `/workspaces/{id}/git/fetches` | Fetch | member | Fetch | remote | POST `/api/{api_version}/workspaces/{id}/git/fetches` |
| POST | `/workspaces/{id}/git/checkouts` | Check out | member | Check out | ref | POST `/api/{api_version}/workspaces/{id}/git/checkouts` |
| POST | `/workspaces/{id}/git/merges` | Merge | member | Merge | ref | POST `/api/{api_version}/workspaces/{id}/git/merges` |
| POST | `/workspaces/{id}/git/rebases` | Rebase | member | Rebase | ref | POST `/api/{api_version}/workspaces/{id}/git/rebases` |
| POST | `/workspaces/{id}/git/stashes` | Stash | member | Stash | action | POST `/api/{api_version}/workspaces/{id}/git/stashes` |
| POST | `/workspaces/{id}/git/branches` | Create branch | member | Create branch | name, ref | POST `/api/{api_version}/workspaces/{id}/git/branches` |
| POST | `/workspaces/{id}/git/remotes` | Add remote | member | Add remote | name, url | POST `/api/{api_version}/workspaces/{id}/git/remotes` |
| POST | `/workspaces/{id}/git/remote-removals` | Remove remote | member | Remove remote | name | DELETE `/api/{api_version}/workspaces/{id}/git/remotes/{name}` |
| GET | `/workspaces/{id}/settings` | Settings | owner | Limits, state, sharing, backups | N/A | N/A |
| POST | `/workspaces/{id}/settings` | Save settings | owner | Save settings | name, priority, limits | PATCH `/api/{api_version}/workspaces/{id}` |
| POST | `/workspaces/{id}/state` | Change state | owner | Change state | state | PATCH `/api/{api_version}/workspaces/{id}` |
| POST | `/workspaces/{id}/delete` | Delete workspace | owner | Delete workspace | confirm | DELETE `/api/{api_version}/workspaces/{id}` |
| POST | `/workspaces/{id}/backups` | Back up | owner | Back up | - | POST `/api/{api_version}/workspaces/{id}/backups` |
| POST | `/workspaces/{id}/restores` | Restore backup | owner | Restore backup | backup, confirm | POST `/api/{api_version}/workspaces/{id}/restores` |
| POST | `/workspaces/{id}/collaborators` | Invite collaborator | owner | Invite collaborator | username | POST `/api/{api_version}/workspaces/{id}/collaborators` |
| POST | `/workspaces/{id}/collaborator-removals` | Remove collaborator | owner | Remove collaborator | user | DELETE `/api/{api_version}/workspaces/{id}/collaborators/{user_id}` |
| GET | `/templates` | Templates | user | List and create templates | N/A | N/A |
| POST | `/templates` | Create template | user | Create template | name, types, content | POST `/api/{api_version}/templates` |
| GET | `/templates/{id}` | Template | user | View and edit | N/A | N/A |
| POST | `/templates/{id}` | Save template | owner | Save template | name, types, content | PATCH `/api/{api_version}/templates/{id}` |
| POST | `/templates/{id}/delete` | Delete template | owner | Delete template | confirm | DELETE `/api/{api_version}/templates/{id}` |
| GET | `/snippets` | Snippets | user | List and create snippets | N/A | N/A |
| POST | `/snippets` | Create snippet | user | Create snippet | name, types, content | POST `/api/{api_version}/snippets` |
| GET | `/snippets/{id}` | Snippet | user | View and edit | N/A | N/A |
| POST | `/snippets/{id}` | Save snippet | owner | Save snippet | name, types, content | PATCH `/api/{api_version}/snippets/{id}` |
| POST | `/snippets/{id}/delete` | Delete snippet | owner | Delete snippet | confirm | DELETE `/api/{api_version}/snippets/{id}` |
| GET | `/editor-settings` | Editor settings | user | Own editor settings | N/A | N/A |
| POST | `/editor-settings` | Save editor settings | user | Save editor settings | settings fields | PATCH `/api/{api_version}/editor-settings` |
| GET | `/previews/{token}/{*path}` | Preview | preview token | Show a workspace's running web project | N/A | N/A |
| GET | `/git-credentials` | Git credentials | user | List without secrets, add, remove | N/A | N/A |
| POST | `/git-credentials` | Add credential | user | Add credential | host, username, token | POST `/api/{api_version}/git-credentials` |
| POST | `/git-credentials/{id}/delete` | Remove credential | user | Remove credential | confirm | DELETE `/api/{api_version}/git-credentials/{id}` |
| GET | `/server/{admin_path}/workspaces` | Workspaces | admin | Oversee workspaces and quotas | N/A | N/A |
| POST | `/server/{admin_path}/workspaces/{id}` | Stop workspace | admin | Stop workspace | state | PATCH `/api/{api_version}/server/{admin_path}/workspaces/{id}` |
| GET | `/server/{admin_path}/workspaces/quotas/{user_id}` | Quota | admin | A user's limits | N/A | N/A |
| POST | `/server/{admin_path}/workspaces/quotas/{user_id}` | Save quota | admin | Save quota | limits | PATCH `/api/{api_version}/server/{admin_path}/workspaces/quotas/{user_id}` |
| GET | `/server/{admin_path}/containers` | Containers | admin | List and inspect | N/A | N/A |
| POST | `/server/{admin_path}/containers/{id}/delete` | Remove container | admin | Remove container | confirm | DELETE `/api/{api_version}/server/{admin_path}/containers/{id}` |
| GET | `/server/{admin_path}/images` | Images | admin | Images and builds | N/A | N/A |
| POST | `/server/{admin_path}/images/pulls` | Pull image | admin | Pull image | reference | POST `/api/{api_version}/server/{admin_path}/images/pulls` |
| POST | `/server/{admin_path}/images/builds` | Build image | admin | Build image | source, tag | POST `/api/{api_version}/server/{admin_path}/images/builds` |
| POST | `/server/{admin_path}/images/prunes` | Prune images | admin | Prune images | confirm | POST `/api/{api_version}/server/{admin_path}/images/prunes` |
| POST | `/server/{admin_path}/images/{id}/tags` | Tag image | admin | Tag image | tag | POST `/api/{api_version}/server/{admin_path}/images/{id}/tags` |
| POST | `/server/{admin_path}/images/{id}/delete` | Delete image | admin | Delete image | confirm | DELETE `/api/{api_version}/server/{admin_path}/images/{id}` |
| GET | `/server/{admin_path}/images/registries` | Registries | admin | List and add | N/A | N/A |
| POST | `/server/{admin_path}/images/registries` | Add registry | admin | Add registry | registry, credential | POST `/api/{api_version}/server/{admin_path}/images/registries` |
| POST | `/server/{admin_path}/images/registries/{id}` | Save registry | admin | Save registry | fields | PATCH `/api/{api_version}/server/{admin_path}/images/registries/{id}` |
| POST | `/server/{admin_path}/images/registries/{id}/delete` | Remove registry | admin | Remove registry | confirm | DELETE `/api/{api_version}/server/{admin_path}/images/registries/{id}` |

**Additional admin sections:** `workspaces` (oversee workspaces and
quotas), `containers` (inspect and remove), `images` (images, builds and
registries).

### Homepage

- **title**: Your development environment, in the browser
- **description**: Self-hosted workspaces with editor, terminal and Git
- **actions**: id `workspaces`, label "Open workspaces", url
  `/workspaces` (primary)
- **sections**:
  - id `features`, title "What you get", items:
    - id `workspaces`, "Workspaces": isolated containers per project
    - id `editor`, "Editor": code intelligence built in
    - id `git`, "Git": the full workflow in the browser
    - id `devices`, "Any device": phone to large display

### UI components

| Name | Block and elements | Variants and states |
|------|--------------------|---------------------|
| ide | `.ide`, `.ide-activity-bar`, `.ide-sidebar`, `.ide-main`, `.ide-panel` | phone: bar at bottom, sidebar and panel overlay; `.ide--focus` |
| file-tree | `.file-tree`, `.file-tree-item`, `.file-tree-status` | expanded, selected, modified |
| editor | `.editor`, `.editor-tabs`, `.editor-gutter`, `.editor-body` | modified, read-only |
| terminal | `.terminal`, `.terminal-tabs`, `.terminal-screen` | active, exited, split |
| debugger | `.debugger`, `.debugger-stack`, `.debugger-variables` | running, paused, ended |

### JavaScript features

| Feature | File | Page or component | User action | Why HTML and CSS cannot do it |
|---------|------|-------------------|-------------|-------------------------------|
| Code editor | `static/js/components/editor.js` | editor | edit code | cursors, live highlighting, completion |
| Terminal | `static/js/components/terminal.js` | terminal | type commands | live two-way stream and screen control |
| File drag and drop | `static/js/components/file-tree.js` | file-tree | drag files | no HTML equivalent |
| Debugger | `static/js/components/debugger.js` | debugger | step through code | live two-way stream |
