# Plugin Registry — Nectar's Knowledge Base

This file contains Nectar's deep understanding of every installed plugin. Nectar uses this
to determine which plugins are relevant for the current project and when to suggest commands.

## Auto-Active Plugins (No trigger needed — these work silently)

### MCP Servers (Claude calls their tools when relevant)

| Plugin | What it provides | Relevant when |
|---|---|---|
| `context7` | Real-time library documentation lookup | Any project using libraries/frameworks |
| `typescript-lsp` | TypeScript/JS type checking, go-to-definition | TypeScript or JavaScript project |
| `github` | PR creation, branch mgmt, code search, issue mgmt | Any project using GitHub |
| `supabase` | DB queries, RLS policies, auth, real-time channels | Supabase in the stack |
| `railway` | Deploy, env vars, service mgmt, logs | Railway deployment |
| `vercel` | Deploy, preview URLs, env vars, domains | Vercel deployment |
| `playwright` | Browser automation, E2E test execution | Web frontend exists |
| `linear` | Issue creation, sprint queries, ticket updates | Linear for project management |
| `slack` | Message posting, channel search | Slack workspace connected |
| `sentry` | Error queries, stack traces, error rates | Sentry configured in project |
| `posthog` | Analytics queries, feature flags, A/B tests | PostHog configured |
| `serena` | Semantic code analysis — call chains, dependencies | Any codebase |
| `greptile` | AI-powered natural language codebase search | Any codebase |
| `chrome-devtools-mcp` | Live browser DOM/network/console inspection | Debugging web UI |
| `stagehand` | AI-driven browser automation | Browser automation tasks |
| `postman` | API collection testing, documentation | API development |
| `firecrawl` | Web scraping, data extraction from websites | Data gathering needs |
| `notion` | Notion page search, creation, updates | Notion workspace connected |
| `semgrep` | Real-time security vulnerability scanning | Always (security) |

### Skills (Auto-activate when context matches)

| Plugin | Activates when | What it does |
|---|---|---|
| `frontend-design` | Frontend/UI work detected | Guides bold, production-grade UI design |
| `explanatory-output-style` | Implementation work | Adds educational "why" explanations |
| `learning-output-style` | Learning new concepts | Interactive teaching through code changes |

### Hooks (Fire on system events — no choice involved)

| Plugin | Event | What it does |
|---|---|---|
| `security-guidance` | SessionStart | Injects security awareness context |
| `hookify` (rules) | Various PreToolUse/PostToolUse | Enforces custom guardrails |

---

## Manual-Trigger Plugins (Nectar suggests these at the right moment)

### Starting Work

| Command | When to suggest | What it does |
|---|---|---|
| `/feature-dev` | "build X", "implement Y", starting a new feature | Structured feature workflow: requirements → architecture → code → tests → docs. Uses code-explorer, code-architect, code-reviewer agents. |
| `/superpowers` | "should we use X or Y?", architecture decisions, brainstorming | Spawns parallel sub-agents for multi-perspective analysis. Good for trade-off evaluations. |
| `/code-simplifier` | "clean up", "refactor", "simplify this" | Dedicated agent that reduces complexity, improves readability, removes unnecessary abstractions. |

### During Work

| Command | When to suggest | What it does |
|---|---|---|
| `/ralph-loop` | Complex algorithm, business-critical logic, needs iteration | Self-referential loop: generate → evaluate → refine → repeat until quality met. Good for payment logic, algorithms, edge-case-heavy code. Stop with `/cancel-ralph`. |
| `/skill-creator` | "I keep repeating this pattern", "encode this as a skill" | Guided workflow to create reusable Claude Code skills from repeated patterns. |

### Finishing Work

| Command | When to suggest | What it does |
|---|---|---|
| `/code-review` | Feature complete, before committing | Multi-agent review: 5 parallel Sonnet agents check CLAUDE.md compliance, bugs, historical context, PR history, inline comments. Confidence scoring filters false positives. |
| `/pr-review-toolkit:review-pr` | Critical code (auth, payments, GPS), pre-merge | Deep review with specialized agents: comment-analyzer, test-analyzer, silent-failure-hunter, type-design-analyzer, code-reviewer, code-simplifier. Optional aspects: comments, tests, errors, types, code, simplify, all. |
| `/commit-commands` | Ready to commit and push | Generates semantic commit messages, handles staging, enforces conventional commit format, pushes. |

### Maintenance (Occasional)

| Command | When to suggest | What it does |
|---|---|---|
| `/hookify` | "set up a rule", "prevent X", "always lint before Y" | Creates custom hooks (pre-commit, pre-push, etc.) from natural language descriptions. |
| `/hookify:list` | "what rules are active?", "check hooks" | Lists all currently active hook rules. |
| `/hookify:configure` | "change hook settings" | Modify existing hook configurations. |
| `/claude-md-management` | CLAUDE.md feels stale, after major refactors | Audits and maintains the project CLAUDE.md file for accuracy. |
| `/plugin-dev:create-plugin` | "build a custom plugin", extending Claude Code | 8-phase guided workflow for creating new plugins. |
| `/skill-creator` | "create a skill for X", encoding repeated patterns | Build/improve/measure custom skills with evaluations. |

---

## Stack-to-Plugin Mapping

When Nectar detects a tech stack during `/nectar:go`, use this mapping to determine relevance:

```
TypeScript/JavaScript → context7, typescript-lsp, frontend-design
React/React Native    → context7, typescript-lsp, frontend-design, playwright
Node.js/Fastify       → context7, typescript-lsp
Python                → context7 (for library docs)
Supabase              → supabase
Railway               → railway
Vercel                → vercel
PostgreSQL            → supabase (if using Supabase), or direct DB tools
Redis                 → (no dedicated plugin — use context7 for Redis docs)
Docker                → (no dedicated plugin — use bash for Docker commands)
GitHub                → github
Linear                → linear
Sentry                → sentry
PostHog               → posthog
Slack                 → slack
```
