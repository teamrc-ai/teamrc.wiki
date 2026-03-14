# Architecture

## System Overview

```
┌─────────────┐  HTTPS + Ed25519  ┌─────────────────┐     Postgres
│  CLI (Node)  │ ◄───────────────► │  Relay (Phoenix) │ ◄──────────►  DB
└─────────────┘  WebSocket (wss)  └─────────────────┘
       │                                  │
       ▼                                  ▼
  .teamrc.yaml                      teamrc.ai
  Platform files                    Web UI (LiveView)
```

**CLI** (`cli/`): TypeScript, Commander.js, @clack/prompts. Generates native platform files from `.teamrc.yaml`.

**Relay** (`teamrc/`): Elixir/Phoenix. Stores teams in Postgres, serves the web UI via LiveView, handles sync and auth.

## Auth

Zero signup required. Every machine gets an Ed25519 keypair on first run.

- **Token format:** `trc_ak_<base64url(pubkey)>`
- **Key storage:** `~/.teamrc/key` (JSON, `0600` permissions)
- **Request signing:** Each API request includes an Ed25519 signature. The relay verifies it against the public key encoded in the token.
- **Account linking (optional):** `teamrc login` triggers a device auth flow (like `gh auth login`). Links the machine token to a web account for recovery, dashboard access, and ownership.

### Token Prefixes

| Prefix | Purpose |
|--------|---------|
| `trc_ak_` | Machine identity token (public key) |
| `trc_inv_` | Invite code |
| `trc_cl_` | Clone token (public teams) |
| `trc_ocs_` | Ownership claim secret |

## Sync Protocol

Hash-based conflict detection using SHA-256:

1. Client computes local hash from `.teamrc.yaml` content
2. `GET /api/teams/:token/head` returns the server's stored hash
3. Compare:
   - Hashes match: in sync, nothing to do
   - Only local changed: push (send `base_hash` for optimistic concurrency)
   - Only remote changed: pull and rewrite platform files
   - Both changed: pull first, then push (knowledge is merged append-only)
4. Server rejects push with `409 Conflict` if `base_hash` doesn't match

Knowledge files (`.teamrc/knowledge-<team-slug>.md`) use append-only merge. New lines are added, existing lines are preserved, order is determined by the relay.

## Knowledge Sync (Daemon)

The daemon (`teamrc daemon`) provides real-time sync for team knowledge files only, using Phoenix Channels over WebSocket.

- **Transport:** WebSocket primary, Phoenix longpoll fallback, REST last-resort
- **Channel topic:** `knowledge:<team_id>`
- **Auth:** Ed25519 signed ticket (30s TTL) passed as query parameter on WebSocket upgrade
- **Flow:** Local file change → debounce → push via channel → server merges + persists → broadcasts to other connected machines
- **Anti-echo:** Tracks hash of last written content to avoid pushing back remote updates
- **Pruning:** Knowledge files are capped at 100KB. First 10KB is permanent preamble. Sections beyond the preamble are FIFO-evicted when the cap is reached (prune to 80KB).

Knowledge sync happens in all merge paths (push, pull, sync, daemon), not just the daemon.

## Platform Adapters

Each adapter reads a `TeamDefinition` and writes native files:

| Platform | Agent Files | Always-apply/Glob Skills | On-demand Skills | Routing |
|----------|-------------|--------------------------|------------------|---------|
| Claude Code | `.claude/agents/trc-{name}.md` | `.claude/rules/trc-{id}.md` | `.claude/skills/trc-{id}/SKILL.md` | `CLAUDE.md` |
| Cursor | `.cursor/agents/trc-{name}.md` | `.cursor/rules/trc-{id}.mdc` | `.cursor/skills/trc-{id}/SKILL.md` | `.cursor/AGENTS.md` |
| Codex | `.codex/agents/trc-{name}.toml` | Inlined in `AGENTS.md` | `.agents/skills/trc-{id}/SKILL.md` | `AGENTS.md`, `.codex/config.toml` |
| Gemini | `.gemini/agents/trc-{name}.md` | Inlined in `GEMINI.md` | `.agents/skills/trc-{id}/SKILL.md`, `.agent/skills/trc-{id}/SKILL.md` | `GEMINI.md` |
| OpenClaw | `~/.openclaw/agents/trc-{name}.md` | n/a | `~/.openclaw/skills/trc-{id}/SKILL.md` | `~/.openclaw/openclaw.json` |

All generated files use the `trc-` prefix to avoid collisions with user-created files. `teamrc delete` only removes `trc-` prefixed files.

### Scope

- **Project scope:** Files written to the current directory. Used by cursor, codex.
- **Global scope:** Files written to `~/.<platform>/`. Used by openclaw. Optional for claude-code, gemini.

## Data Model

Teams contain members and skills. Members reference skills by ID.

- Skills with `alwaysApply: true` are written as native always-on rules
- Skills with `globs` are written as file-pattern-triggered rules
- Skills with `userInvocable: true` are written as on-demand slash commands (where supported)
- Skills with no flags are passive (applied when the agent is active and the skill is assigned)

## Clone → Fork Flow

Cloning copies a team locally without joining the relay. Forking turns a clone into your own team:

1. `teamrc clone trc_cl_...`  --  fetches the team definition, writes `.teamrc.yaml` with `cloneToken` but no `teamId`
2. Cloned teams support read-only `pull` (fetches updates from original) but block `sync`, `push`, and other write operations
3. `teamrc init` in the same directory detects the existing `.teamrc.yaml` without `teamId`, adopts it
4. Strips `cloneToken`, sanitizes content (frontmatter injection, field length caps, source-body skill filtering)
5. Creates a new independent team on the relay (`POST /api/teams`) with a fresh `teamId`
6. Proceeds with normal init flow: knowledge file, ownership claim, invite generation
7. All future `pull`/`push`/`sync` operate on the new team  --  no connection to the original

## Multi-Team Support

A single machine token can participate in multiple teams. Each team has its own `team_id`. The `--global` flag controls whether a team is installed project-wide or globally.

Config resolution:
- Project teams: `.teamrc.yaml` in the current directory
- Global teams: `~/.teamrc/team.yaml`

## Ownership & Access

- Teams created via CLI show an ownership secret (`trc_ocs_`). Claim it with `teamrc claim`.
- Teams created via web UI set the signed-in user as owner automatically.
- Only the owner can toggle public visibility (`teamrc share`).
- Invite codes grant edit access. Clone tokens grant read-only access.
- The relay uses BOLA protection: tokens can only access teams they belong to.
