# CLI Reference

**Package:** `@teamrc/cli` v0.1.13
**Install:** `npm install -g @teamrc/cli`
**Binary:** `teamrc`

## Global Flags

These work on every command:

| Flag | Description |
|------|-------------|
| `--json` | Machine-readable JSON output |
| `-y, --yes` | Skip prompts, use defaults |
| `--no-color` | Disable colored output |
| `-v, --verbose` | Detailed output |

## Commands

### teamrc init

Initialize teamrc in the current directory. Detects platforms, creates agents, connects to relay.

```bash
teamrc init --team fullstack --platform claude-code,cursor
```

| Flag | Default | Description |
|------|---------|-------------|
| `--relay <url>` | `https://teamrc.ai` | Relay server URL |
| `--platform <p>` | auto-detected | Platform(s), comma-separated |
| `--global` | project scope | Install as global team |
| `--name <name>` | prompted | Team name |
| `--team <id>` | prompted | Team template ID |
| `--no-knowledge` | false | Skip creating knowledge file |

Generates a keypair if none exists. Creates an invite automatically. Adds `.teamrc/` to `.gitignore`.

If a `.teamrc.yaml` already exists without a team ID (e.g. from `teamrc clone`), `init` adopts it and creates your own team on the relay  --  no template selection needed. This is the **fork** workflow: `clone` → customize → `init`. When using `--global`, `init` also checks the current directory for a project-level `.teamrc.yaml` to offer as the global team definition.

---

### teamrc join \<invite-code\>

Join an existing team and create local agents.

```bash
teamrc join trc_inv_abc123
```

| Flag | Default | Description |
|------|---------|-------------|
| `--relay <url>` | `https://teamrc.ai` | Relay server URL |
| `--platform <p>` | auto-detected | Override platform detection |
| `--global` | project scope | Join as global team |
| `--no-knowledge` | false | Skip knowledge file |

---

### teamrc sync

Bidirectional sync. Pushes local changes and pulls remote updates.

```bash
teamrc sync
```

| Flag | Description |
|------|-------------|
| `--platform <p>` | Override platform detection |
| `--scope <s>` | `project` or `global` |
| `--global` | Shorthand for `--scope global` |

Compares SHA-256 hashes. If only local changed: push. If only remote changed: pull. If both diverged: pulls first, then prompts to push.

---

### teamrc push

Push team definition and knowledge to relay.

```bash
teamrc push
```

Merges knowledge (append-only) before pushing. Rejects if remote has changes you haven't pulled.

---

### teamrc pull

Pull team from relay and write platform files.

```bash
teamrc pull --platform cursor
```

| Flag | Description |
|------|-------------|
| `--platform <p>` | Override platform detection |
| `--scope <s>` | `project` or `global` |
| `--global` | Shorthand for `--scope global` |

Supports full-member pull (with `teamId`) and read-only clone pull (with `cloneToken` only).

---

### teamrc apply

Re-generate platform files from `.teamrc.yaml` without contacting the relay.

```bash
teamrc apply --platform claude-code,cursor
```

| Flag | Description |
|------|-------------|
| `--platform <p>` | Override platform detection |
| `--scope <s>` | `project` or `global` |
| `--global` | Shorthand for `--scope global` |

---

### teamrc diff

Show differences between local team and relay.

```bash
teamrc diff --json
```

JSON output: `{ added, removed, changed, knowledgeDiff, skillsAdded, skillsRemoved, teamName? }`

---

### teamrc status

Show current configuration and sync state.

```bash
teamrc status --json
```

Sync status values: `in sync`, `never synced`, `local changes`, `remote changes`, `diverged`, `unknown`.

JSON output: `{ machine, token, relay, account, platform, teamId, localTeam, syncHash, serverHash, syncStatus }`

---

### teamrc import \<platform\>

Import an existing team from platform files into `.teamrc.yaml`.

```bash
teamrc import claude-code
```

Creates a local-only copy. Does not connect to relay.

---

### teamrc export

Fetch team from relay and overwrite local `.teamrc.yaml`.

```bash
teamrc export
```

---

### teamrc daemon

Start background knowledge sync. Keeps the team knowledge file in sync across machines in real-time via WebSocket.

```bash
teamrc daemon --scope project
```

| Flag | Default | Description |
|------|---------|-------------|
| `--scope <scope>` | `project` | `project` or `global` |
| `--rest-only` | false | Force REST polling mode (no WebSocket) |
| `--poll-interval <seconds>` | `120` | REST fallback poll interval (minimum 5s) |

Connects to the relay via WebSocket (Phoenix channels) for real-time knowledge updates. Watches the local knowledge file for changes and pushes updates automatically. Does not sync team config (members, skills)  --  use `teamrc sync` for that.

Falls back to REST polling if WebSocket is unavailable. Runs until SIGINT/SIGTERM.

---

### teamrc login

Link this machine to your teamrc account via device auth flow. Opens browser.

```bash
teamrc login --name "work-laptop"
```

| Flag | Default | Description |
|------|---------|-------------|
| `--name <n>` | hostname | Machine name |

---

### teamrc clone \<code\>

Clone a team locally without joining. Read-only.

```bash
teamrc clone trc_inv_abc123
teamrc clone trc_cl_xyz789
```

| Flag | Description |
|------|-------------|
| `--relay <url>` | Relay server URL |
| `--platform <p>` | Override platform detection |
| `--scope <s>` | `project` or `global` |
| `--global` | Shorthand for `--scope global` |
| `--name <n>` | Override team name |

Invite codes produce a one-time snapshot. Clone tokens (`trc_cl_`) produce a refreshable read-only copy (supports `teamrc pull` but not `push` or `sync`).

**Fork a cloned team:** Run `teamrc init` in the same directory to adopt the cloned definition, create a new independent team on the relay, and get full ownership. The original team is not affected.

---

### teamrc invite

Create an invite code for the current team.

```bash
teamrc invite --ttl 48
```

| Flag | Default | Description |
|------|---------|-------------|
| `--ttl <hours>` | `24` | Invite expiry in hours |

---

### teamrc share

Toggle public cloneability. Requires linked account.

```bash
teamrc share        # make public
teamrc share --off  # make private
```

Outputs a `trc_cl_` clone token when enabled.

---

### teamrc claim \<secret\>

Claim ownership of a team using the ownership token shown during `teamrc init`.

```bash
teamrc claim trc_ocs_abc123
```

Requires linked account (`teamrc login` first).

---

### teamrc whoami

Show current identity and configuration.

```bash
teamrc whoami --json
```

JSON output: `{ token, machine, account, teamId, relay, platform }`

---

### teamrc doctor

Check teamrc setup and connectivity. Runs 6 checks: keypair, config, relay reachability, `.teamrc.yaml`, agent count parity, account link status.

```bash
teamrc doctor
```

---

### teamrc delete

Remove teamrc from this machine.

```bash
teamrc delete --scope project
```

| Flag | Description |
|------|-------------|
| `-y, --yes` | Skip confirmation |
| `--scope <s>` | `project`, `global`, or `all` |

Scope `all` requires typing the team name to confirm. Automatically disconnects from the relay (scoped to match the deletion scope).

---

### teamrc dashboard

Open the current team in your browser.

```bash
teamrc dashboard --ttl 48
```

| Flag | Default | Description |
|------|---------|-------------|
| `--ttl <hours>` | `24` | Dashboard link expiry |

---

### teamrc add-member \[agent-name\]

Add a catalog agent to the current team.

```bash
teamrc add-member backend-dev
```

Shows an interactive picker if no name is provided. Automatically adds the agent's recommended skills.

---

### teamrc list-templates

List available team templates.

```bash
teamrc list-templates --json
```

---

### teamrc list-agents

List available agents from the catalog.

```bash
teamrc list-agents --json
```
