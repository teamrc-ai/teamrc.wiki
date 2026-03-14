# Platforms

teamrc generates native agent files for each platform. This page describes how each adapter works, what files it creates, and any platform-specific behavior.

All managed files use the `trc-` prefix so teamrc can track and clean up its own files without touching your other configs.

## Claude Code

**Scope:** Project or global

**File locations:**

| What | Project | Global |
|------|---------|--------|
| Agents | `.claude/agents/trc-*.md` | `~/.claude/agents/trc-*.md` |
| Rules (always-on / glob skills) | `.claude/rules/trc-*.md` | `~/.claude/rules/trc-*.md` |
| On-demand skills | `.claude/skills/trc-*/SKILL.md` | `~/.claude/skills/trc-*/SKILL.md` |
| Team section | `CLAUDE.md` (project only) | n/a |

**Agent file format:** Markdown with YAML frontmatter containing `name`, `description`, and optional skill references.

```yaml
---
name: trc-architect
description: "Designs system structure and data flow. Use when tasks involve architecture review or system design."
model: inherit
---
```

The `description` field is populated from the member's `description` (capability-based routing text). Falls back to a role-based description if not set.

**How it works:**
- Each team member becomes a subagent file that Claude Code auto-discovers for delegation
- Skills with `alwaysApply: true` or `globs` are written as native rule files (`.claude/rules/trc-*.md`)
- On-demand skills are written as `SKILL.md` inside skill directories
- A teamrc section is added to `CLAUDE.md` (project scope) listing team members, their roles, and a pointer to shared knowledge
- Per-agent skills are listed in each agent's frontmatter and body
- Stale agent/rule/skill files are cleaned up automatically on apply

**Team knowledge:** `.teamrc/knowledge-<team-slug>.md` (project) or `~/.teamrc/knowledge-<team-slug>.md` (global)

---

## Cursor

**Scope:** Project only

**File locations:**

| What | Path |
|------|------|
| Agents | `.cursor/agents/trc-*.md` |
| Rules (always-on / glob skills) | `.cursor/rules/trc-*.mdc` |
| On-demand skills | `.cursor/skills/trc-*/SKILL.md` |
| Routing | `.cursor/AGENTS.md` |

**Agent file format:** Markdown with YAML frontmatter.

**How it works:**
- Each team member becomes a subagent Markdown file in `.cursor/agents/`
- Skills with `alwaysApply`/`globs` are written as `.mdc` rule files (Cursor's native format) with frontmatter specifying `alwaysApply` and `globs`
- On-demand skills are written as `SKILL.md` inside skill directories
- An `AGENTS.md` routing file is written to `.cursor/` listing all team members and delegation instructions
- Per-agent skills are resolved and included in agent files

**Team knowledge:** `.teamrc/knowledge-<team-slug>.md`

---

## Codex

**Scope:** Project only

**File locations:**

| What | Path |
|------|------|
| Agent configs | `.codex/agents/trc-*.toml` |
| Agent registry | `.codex/config.toml` |
| On-demand skills | `.agents/skills/trc-*/SKILL.md` |
| Routing | `AGENTS.md` (project root) |

**Agent file format:** TOML with `model`, `developer_instructions`, and optional `tools` fields.

```toml
model = "o3"

[developer_instructions]
content = "You are architect, a System architect on the my-team team..."
```

**How it works:**
- Each team member gets a TOML config file with their full instructions inlined as `developer_instructions`
- Agents are registered in `.codex/config.toml` so Codex discovers them
- Skills with `alwaysApply`/`globs` are inlined into `AGENTS.md` as a "Team Rules" section (not written as separate files)
- On-demand skills (no `alwaysApply`, no `globs`) are written to `.agents/skills/` as `SKILL.md` files
- `AGENTS.md` in the project root provides team context and routing instructions
- Per-agent skills are resolved and included in the TOML developer instructions

**Team knowledge:** `.teamrc/knowledge-<team-slug>.md`

---

## Gemini

**Scope:** Project or global

**File locations:**

| What | Project | Global |
|------|---------|--------|
| Agents | `.gemini/agents/trc-*.md` | `~/.gemini/agents/trc-*.md` |
| On-demand skills (Gemini CLI) | `.agents/skills/trc-*/SKILL.md` | `~/.agents/skills/trc-*/SKILL.md` |
| On-demand skills (Antigravity) | `.agent/skills/trc-*/SKILL.md` | `~/.gemini/antigravity/skills/trc-*/SKILL.md` |
| Team section | `GEMINI.md` | n/a |

**Agent file format:** Markdown with YAML frontmatter.

**How it works:**
- Each team member becomes an agent Markdown file with YAML frontmatter
- Skills are written to two locations for compatibility: `.agents/skills/` (Gemini CLI) and `.agent/skills/` (Antigravity)
- Skills with `alwaysApply`/`globs` are inlined into the `GEMINI.md` team section as a "Team Rules" block (Gemini has no native rules format)
- A teamrc section is added to `GEMINI.md` listing team members
- Per-agent skills are listed in each agent file

**Team knowledge:** `.teamrc/knowledge-<team-slug>.md` (project) or `~/.teamrc/knowledge-<team-slug>.md` (global)

---

## OpenClaw

**Scope:** Global only

**File locations:**

| What | Path |
|------|------|
| Agents | `~/.openclaw/agents/trc-*.md` |
| Skills | `~/.openclaw/skills/trc-*/SKILL.md` |
| Config | `~/.openclaw/openclaw.json` |

**Agent file format:** Markdown with YAML frontmatter and HTML role comment for round-trip parsing.

```markdown
---
name: trc-architect
description: System architect
---

<!-- teamrc-role: System architect -->

# architect

You are architect. Your role is System architect.

## Team: my-team

## Teammates
- **dev** - Developer

## Skills
- **code-review**: Review code for quality
```

**How it works:**
- Each team member becomes a Markdown file in `~/.openclaw/agents/`
- Agents are registered in `~/.openclaw/openclaw.json` with their ID, name, and **subagent permissions**
- Each trc-* agent is configured with `subagents.allowAgents` listing all team member IDs, so every agent can spawn every teammate (full mesh orchestration)
- Skills are written to `~/.openclaw/skills/` as `SKILL.md` files
- Non-trc agents in `openclaw.json` are preserved untouched
- Stale agent files and config entries are cleaned up on apply

**Subagent orchestration:**

OpenClaw requires explicit spawn permissions. teamrc configures this automatically:

```json
{
  "agents": {
    "list": [
      {
        "id": "trc-architect",
        "name": "architect",
        "default": true,
        "subagents": {
          "allowAgents": ["trc-architect", "trc-implementer", "trc-reviewer"]
        }
      },
      {
        "id": "trc-implementer",
        "name": "implementer",
        "subagents": {
          "allowAgents": ["trc-architect", "trc-implementer", "trc-reviewer"]
        }
      }
    ]
  }
}
```

Without these permissions, agents can only see themselves in `agents_list` and cannot delegate to teammates. teamrc sets this up automatically on `apply`/`sync`.

**Team knowledge:** `~/.openclaw/knowledge-<team-slug>.md`

---

## Platform Comparison

| Feature | Claude Code | Cursor | Codex | Gemini | OpenClaw |
|---------|-------------|--------|-------|--------|----------|
| Scope | project + global | project | project | project + global | global |
| Agent format | Markdown | Markdown | TOML | Markdown | Markdown |
| Rule format | `.md` | `.mdc` | inline | inline | n/a |
| Skill format | `SKILL.md` | `SKILL.md` | `SKILL.md` | `SKILL.md` | `SKILL.md` |
| Routing file | `CLAUDE.md` | `AGENTS.md` | `AGENTS.md` | `GEMINI.md` | `openclaw.json` |
| Config registry | n/a | n/a | `config.toml` | n/a | `openclaw.json` |
| Subagent permissions | auto | auto | auto | auto | explicit (managed by teamrc) |
| Detection signal | `~/.claude` | `.cursor/` | `~/.codex` or `.codex/` | `.gemini/` or `~/.gemini` | `~/.openclaw` |
