# Template Catalog

teamrc ships with 12 team templates, 68 agent templates, and 49 skill templates. Templates are YAML files in the `templates/` directory.

## Team Templates

Use with `teamrc init --team <id>`:

| ID | Label | Agents | Default Platforms |
|----|-------|--------|-------------------|
| `fullstack` | Full-Stack Product | product-manager, team-lead, ux-designer, frontend-dev, backend-dev, qa-engineer | claude-code, cursor, copilot |
| `backend` | Backend / API | architect, implementer, reviewer, dba | claude-code, cursor |
| `frontend` | Frontend & Design | ux-designer, frontend-dev, accessibility-specialist, qa-engineer | claude-code, cursor |
| `security` | Security Testing | pentest-lead, vuln-analyst, code-auditor, report-writer | claude-code, codex |
| `mobile` | Mobile Development | product-manager, mobile-dev, backend-dev, qa-engineer | claude-code, cursor |
| `data-ml` | Data & ML | data-engineer, ml-engineer, data-analyst | claude-code, cursor |
| `marketing` | Marketing & Growth | marketing-lead, copywriter, seo-specialist, analytics-lead | claude-code, cursor |
| `research` | Research & Analysis | lead-researcher, analyst, fact-checker, writer | claude-code, cursor |
| `devops` | DevOps & Infrastructure | platform-engineer, sre, security-engineer | claude-code, cursor |
| `documentation` | Documentation | technical-writer, api-docs-writer, onboarding-specialist | claude-code, cursor |
| `startup-mvp` | Startup MVP | product-manager, fullstack-dev, qa-engineer | claude-code, cursor, codex |
| `custom` | Custom | (empty) | claude-code |

Each template also assigns specific skills to agents. For example, the `fullstack` template assigns `write-tests` and `api-first` to `backend-dev`, while `frontend-dev` gets `write-tests` and `no-any-types`.

## Agent Templates

68 agents across 10 categories.

| Category | Agents |
|----------|--------|
| **Core Development** (10) | team-lead, frontend-dev, backend-dev, fullstack-dev, mobile-dev, api-designer, architect, implementer, dba, systems-programmer |
| **Language Specialists** (6) | rust-dev, go-dev, python-dev, java-dev, elixir-dev, swift-dev |
| **Infrastructure** (6) | devops-engineer, cloud-architect, sre, kubernetes-specialist, ci-cd-engineer, platform-engineer |
| **Quality & Security** (9) | qa-engineer, security-engineer, pentest-lead, vuln-analyst, code-auditor, reviewer, accessibility-specialist, performance-engineer, report-writer |
| **Data & AI** (6) | data-engineer, ml-engineer, data-analyst, ai-researcher, prompt-engineer, llm-ops |
| **Developer Experience** (5) | dx-engineer, technical-writer, api-docs-writer, sdk-developer, onboarding-specialist |
| **Specialized Domains** (6) | game-dev, embedded-dev, blockchain-dev, compiler-engineer, graphics-programmer, audio-engineer |
| **Business & Product** (9) | product-manager, ux-designer, ux-researcher, marketing-lead, copywriter, seo-specialist, analytics-lead, growth-engineer, technical-pm |
| **Meta & Orchestration** (4) | release-manager, incident-commander, migration-specialist, monorepo-engineer |
| **Research & Analysis** (7) | lead-researcher, analyst, fact-checker, writer, competitive-analyst, market-researcher, content-strategist |

### Agent YAML Format

```yaml
name: backend-dev
role: Backend developer
description: "Designs APIs, data models, and business logic with focus on correctness, security, and reliability. Use when tasks involve endpoints, database schemas, auth, or server-side architecture."
category: core-dev
soul: |
  ## Identity
  You are a backend developer...

  ## Expertise
  - REST API design
  - Database optimization
  ...
```

The `description` field is used by all 5 AI platforms for subagent dispatch routing. It follows the pattern: `"[What it does]. Use when [trigger]."`

## Skill Templates

49 skills across 7 categories.

| Category | Skills |
|----------|--------|
| **Development Process** (5) | tdd, code-review, pair-programming, refactoring, debugging-systematic |
| **Architecture** (4) | api-first, schema-design, event-driven, microservices-decomposition |
| **Quality** (7) | write-tests, verify-fixes, security-audit, performance-profiling, accessibility-audit, load-testing, no-any-types |
| **Documentation** (4) | adr-writing, api-documentation, runbook-writing, changelog-maintenance |
| **Workflow** (6) | small-commits, conventional-commits, git-flow, trunk-based-dev, feature-flags, rollback-plan |
| **Constraints** (19) | brand-voice, cite-sources, document-findings, infra-as-code, go-concurrency-safety, elixir-process-safety, rust-ownership-safety, swift-concurrency-safety, secrets-management, database-constraints, safe-migrations, idempotent-operations, input-validation-boundary, graceful-degradation, structured-error-handling, main-thread-discipline, deterministic-builds, interrupt-safety, smart-contract-safety |
| **Analysis** (4) | root-cause-analysis, incident-postmortem, dependency-audit, tech-debt-assessment |

### Skill Types

Skills behave differently based on their flags:

| Flags | Behavior | Example |
|-------|----------|---------|
| `alwaysApply: true` | Always active for assigned agents | `write-tests`, `small-commits` |
| `globs: ["**/*.ts"]` | Active only when matching files are in scope | `no-any-types` |
| `userInvocable: true` | User triggers it on demand | `tdd`, `adr-writing` |
| No flags | Passive constraint, applied when assigned | `secrets-management` |

### Skill YAML Format

```yaml
id: write-tests
title: Write Tests
category: quality
description: Always write tests for new code
alwaysApply: true
body: |
  Write unit tests for all new functions and bug fixes...
```
