# teamrc

teamrc syncs AI coding agent teams across platforms. Define your team once in `.teamrc.yaml`, and teamrc generates native agent files for Claude Code, Cursor, Codex, Gemini, and OpenClaw.

## Quick Start

```bash
# Install
npm install -g @teamrc/cli

# Create a team from a template
teamrc init --team fullstack

# Join an existing team
teamrc join <invite-code>

# Sync changes
teamrc sync
```

## Wiki Pages

- [[Get Started]] - Create a synced team in 2 minutes
- [[CLI Reference]] - All 23 commands with flags and examples
- [[Configuration]] - `.teamrc.yaml` format, config files, platform detection
- [[Platforms]] - How teamrc works on each platform (file locations, formats, orchestration)
- [[Template Catalog]] - 12 team templates, 68 agents, 49 skills
- [[API Reference]] - REST API endpoints for the relay
- [[Web UI]] - Pages and features at teamrc.ai
- [[Architecture]] - System design, auth, sync protocol
