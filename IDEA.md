## Project description

Caspod is a self-hosted cloud IDE. It gives developers a complete
development environment in the browser, running on their own server,
from a single self-contained binary with no plugins and no separately
installed container engine.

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
- Editor defaults: 2-space indent, wrap at 160 columns, dark theme

**Non-goals:**
- Plugins or an extension marketplace: features are built in
- Requiring Docker or another external container engine
- Desktop or native mobile applications
- Machine-learning driven scheduling or predictive scaling
- Real-time co-editing of one file by several people

**Data sources:**
- Users' own files and Git repositories
- Container images from configured registries

### Roles & permissions

- **Visitor**: sees public pages and signs in; no workspace access
- **User**: creates and manages their own workspaces, files, terminals,
  snippets, templates and editor settings, within their quota
- **Collaborator**: works inside a workspace shared with them; cannot
  delete it, change its limits or share it further
- **Server administrator**: manages the instance, user quotas, images,
  registries and running workspaces; does not open users' files or
  terminals

Regular user accounts and workspace sharing need multi-user support
(AI.md PART 34), which SPEC.md activates.

### Data model & sensitivity

- **Workspace**: owner, name, project type, state, priority, resource
  limits, last activity. Private to the owner and collaborators.
- **Workspace content**: files, Git history, terminal output, task and
  debug logs. Sensitive: source code and possibly secrets.
- **Collaborator grant**: workspace, user, when granted.
- **Image**: name, tags, size, source registry, last used.
- **Registry credential**: registry, username, secret. Secret.
- **Git credential**: remote host, username, key or token. Secret.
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
- **Container registries**: trusted only for the image requested; on
  failure, cached images keep working and new pulls report an error
- **Git remotes**: untrusted content; failures are reported to the user
  and local work is unaffected
- **Language servers, formatters, linters and debuggers**: run inside the
  workspace, never on the host; if one is unavailable, that feature is
  disabled and editing continues
- **Package registries** reached from a workspace: untrusted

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
| Secrets leaking into logs or backups | Secrets never logged; backups encrypted |

### Security decisions & exceptions

- Users run arbitrary code by design; isolation is per workspace.
- The server starts with elevated rights only for setup, then runs as an
  unprivileged system user (AI.md PART 24).
- Project lifecycle commands (for example post-create) run only inside
  the workspace container.
- Running containers without root may limit some runtime features; any
  need for more host privilege is a SPEC.md exception, not an assumption.

### API routes

All paths are under `/api/{api_version}`. "Owner" means the workspace
owner; "member" means the owner or a collaborator; "user" is any signed-in
user; "admin" is a server administrator.

**Workspaces:**
- GET /workspaces: user; list own and shared
- POST /workspaces: user; create from name, repository or image
- GET /workspaces/{id}: member; details
- PATCH /workspaces/{id}: owner; rename, priority, limits
- DELETE /workspaces/{id}: owner; delete
- GET /workspaces/{id}/status: member; current state
- POST /workspaces/{id}/start, /stop, /restart, /pause, /resume,
  /hibernate: owner; change state
- POST /workspaces/{id}/clone: owner; copy to a new workspace
- GET /workspaces/{id}/logs, /metrics: member
- GET, POST /workspaces/{id}/backups: owner; list, create
- POST /workspaces/{id}/backups/{backup_id}/restore: owner
- GET, POST /workspaces/{id}/collaborators: owner; list, invite
- DELETE /workspaces/{id}/collaborators/{user_id}: owner; remove

**Files** (member; paths are relative to the workspace):
- GET /workspaces/{id}/files: list the tree
- GET, PUT, DELETE /workspaces/{id}/files/{*path}: read, write, delete
- POST /workspaces/{id}/files-copy, /files-move: source and destination
- POST /workspaces/{id}/files-upload: upload files
- GET /workspaces/{id}/files-download/{*path}: download
- GET /workspaces/{id}/files-history/{*path}: list versions
- POST /workspaces/{id}/files-restore/{*path}: restore a version

**Terminals** (member):
- GET, POST /workspaces/{id}/terminals: list, open
- GET, DELETE /workspaces/{id}/terminals/{terminal_id}: details, close
- GET /workspaces/{id}/terminals/{terminal_id}/ws: WebSocket upgrade;
  input, output and resize

**Git** (member):
- GET /workspaces/{id}/git/status, /log, /diff, /blame
- POST /workspaces/{id}/git/init, /clone, /add, /commit, /push, /pull,
  /fetch, /checkout, /merge, /rebase, /stashes
- GET, POST /workspaces/{id}/git/branches: list, create
- GET, POST /workspaces/{id}/git/remotes: list, add
- DELETE /workspaces/{id}/git/remotes/{name}: remove

**Language servers** (member):
- GET /workspaces/{id}/language-servers: list with state
- POST /workspaces/{id}/language-servers/{language}/start, /stop
- GET /workspaces/{id}/language-servers/{language}/ws: WebSocket
  upgrade; code intelligence messages

**Tasks** (member):
- GET, POST /workspaces/{id}/tasks: list, define
- GET /workspaces/{id}/tasks/{task_id}: details
- POST /workspaces/{id}/tasks/{task_id}/run, /stop
- GET /workspaces/{id}/tasks/{task_id}/logs: output

**Debugging** (member):
- GET, POST /workspaces/{id}/debug-sessions: list, create
- DELETE /workspaces/{id}/debug-sessions/{session_id}: end
- GET /workspaces/{id}/debug-sessions/{session_id}/ws: WebSocket upgrade;
  breakpoints, stepping, stack and variables

**Live preview** (member):
- GET /workspaces/{id}/previews: list
- POST /workspaces/{id}/previews: start on a port
- DELETE /workspaces/{id}/previews/{preview_id}: stop

**Search** (member):
- POST /workspaces/{id}/searches: file, content or symbol query

**Templates, snippets and editor settings** (user):
- GET, POST /templates and GET, PATCH, DELETE /templates/{id}
- GET, POST /snippets and GET, PATCH, DELETE /snippets/{id}
- POST /snippets/{id}/expand: text with variables filled in
- GET, PATCH /editor-settings: own editor settings

**Administration** (admin; under `/server/{admin_path}`):
- GET /workspaces and POST /workspaces/{id}/stop: oversee workspaces
- GET /containers, GET /containers/{id}/stats, DELETE /containers/{id}
- GET /images, POST /images/pull, /images/build, /images/prune
- DELETE /images/{id}
- GET, POST /registries and PATCH, DELETE /registries/{id}

### Page routes

| Method | Path | Page or action | Auth | Purpose | Form fields / API route |
|--------|------|----------------|------|---------|-------------------------|
| GET | /workspaces | Dashboard | user | List workspaces | N/A |
| GET | /workspaces/new | New workspace | user | Creation form | N/A |
| POST | /workspaces | Create | user | Create a workspace | name, source, image / POST /workspaces |
| GET | /workspaces/{id} | IDE | member | Editor, files, terminals | N/A |
| GET | /workspaces/{id}/settings | Settings | owner | Limits, sharing, backups | N/A |
| POST | /workspaces/{id}/settings | Save | owner | Update workspace | name, priority, limits / PATCH /workspaces/{id} |
| POST | /workspaces/{id}/delete | Delete | owner | Delete workspace | confirm / DELETE /workspaces/{id} |

**Additional admin sections:** `workspaces` (oversee running
workspaces), `containers` (inspect and remove), `images` (images and
registries).

### Homepage

- **title**: Your development environment, in the browser
- **description**: Self-hosted workspaces with editor, terminal and Git
- **actions**: `workspaces` "Open workspaces" /workspaces (primary)
- **sections**: `features` "What you get", items: `workspaces`
  (isolated containers), `editor` (code intelligence built in), `git`
  (full Git workflow), `devices` (phone to desktop)

### UI components

| Name | Block and elements | Variants and states |
|------|--------------------|---------------------|
| IDE layout | activity bar, sidebar (right), editor, panel (bottom) | phone: bar at bottom, sidebar and panel overlay |
| File tree | item, icon, status | expanded, selected, modified |
| Editor | gutter, lines, tabs | modified, read-only, focus mode |
| Terminal panel | tabs, screen | active, exited, split |

### JavaScript features

| Feature | File | Page | User action | Why HTML and CSS cannot |
|---------|------|------|-------------|-------------------------|
| Code editor | static/js/components/editor.js | IDE | edit code | cursors, highlighting, completion |
| Terminal | static/js/components/terminal.js | IDE | type commands | live two-way stream and screen control |
| File tree actions | static/js/components/file-tree.js | IDE | drag and drop | no HTML equivalent |
| Debugger | static/js/components/debugger.js | IDE | step through code | live two-way stream |
