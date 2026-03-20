# 🍯 Nectar — Global Development Orchestrator

Nectar is your personal development orchestrator for Claude Code. It works across any project — scanning the codebase, understanding the tech stack, and guiding you through the right plugins and commands at every step.

## Quick Start

```
/nectar:go                    # Initialize for current project
/nectar:go driver app         # Initialize focused on a specific area
```

## What Nectar Does

1. **Scans your project** — detects tech stack, reads existing docs, maps the codebase
2. **Translates your language** — casual English → precise domain terminology
3. **Suggests the right tools** — proactively recommends slash commands at the right moment
4. **Enforces quality** — reminds you to review before committing, test before deploying
5. **Prevents anti-patterns** — interrupts perfectionism loops, scope creep, and review skipping

## Components

| Component | Type | Activation |
|---|---|---|
| `/nectar:go` | Command | Manual — type to initialize |
| `nectar-orchestrator` | Skill | Auto — always active after init |
| `project-analyzer` | Agent | Auto — spawned during `/nectar:go` |
| Session greeting | Hook | Auto — reminds you Nectar is available |

## Plugin Compatibility

Nectar orchestrates these plugins (must be installed separately):

**Auto-active**: context7, typescript-lsp, frontend-design, security-guidance, serena, greptile, supabase, github, railway, vercel, playwright, linear, slack, sentry, posthog, semgrep, chrome-devtools-mcp

**Manual (Nectar suggests when to use)**: /feature-dev, /superpowers, /code-review, /pr-review-toolkit:review-pr, /ralph-loop, /commit-commands, /code-simplifier, /hookify, /claude-md-management, /skill-creator, /plugin-dev:create-plugin

## Extending Nectar

- **Add domain terms**: Edit `skills/nectar-orchestrator/references/domain-glossary.md`
- **Add workflow rules**: Edit `skills/nectar-orchestrator/references/workflow-patterns.md`
- **Update plugin knowledge**: Edit `skills/nectar-orchestrator/references/plugin-registry.md`

## Version

1.0.0 — Initial release
