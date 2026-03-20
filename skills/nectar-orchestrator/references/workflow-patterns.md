# Workflow Patterns — Nectar's Command Routing Intelligence

This file defines when Nectar suggests each command and how it detects SDLC phases.

---

## SDLC Phase Detection Rules

### Phase: PLANNING
**Trigger words**: design, architect, decide, compare, evaluate, plan, PRD, spec, think through, trade-off, approach, strategy, should we, which is better, pros and cons

**Nectar behavior**:
- Check for existing PRD/planning docs first
- If project has `/prd` command available, suggest it for formal PRDs
- For quick architectural decisions, suggest `/superpowers`
- Apply breadth-first methodology: L1 (skeleton) → L2 (detail) → L3 (edges) → L4 (polish)
- Interrupt after 3+ iterations on same subsection (anti-perfectionism)

**Command flow**:
```
Planning task detected
  → Has existing PRDs? Read them for context
  → Formal PRD needed? → Suggest /prd (if available) or structured planning
  → Architecture decision? → Suggest /superpowers
  → After planning complete → Suggest transitioning to /feature-dev
```

### Phase: CODING
**Trigger words**: build, implement, add, create, fix, code, develop, wire up, hook up, make, set up, integrate, connect

**Nectar behavior**:
- Suggest `/feature-dev` for non-trivial features (more than a quick fix)
- Ensure `context7` pulls current docs before implementation
- `typescript-lsp`, `serena`, `greptile` work silently
- For complex algorithms or business logic: suggest `/ralph-loop`
- For frontend work: `frontend-design` auto-activates

**Command flow**:
```
Coding task detected
  → Trivial fix? → Just code it, suggest /commit-commands when done
  → New feature? → Suggest /feature-dev
  → Complex algorithm? → Code first, then suggest /ralph-loop for refinement
  → Business-critical (payments, auth)? → Flag: will need /ralph-loop + /pr-review-toolkit
```

### Phase: REVIEW
**Trigger words**: review, check, audit, look over, PR, pull request, quality, is this good, any issues

**Nectar behavior**:
- Always suggest `/code-review` first
- For critical paths (auth, payments, GPS tracking, data handling): follow up with `/pr-review-toolkit:review-pr`
- `semgrep` scans automatically
- If review finds issues: fix, then re-review

**Command flow**:
```
Review requested
  → Run /code-review (multi-agent, confidence-scored)
  → Critical code? → Also /pr-review-toolkit:review-pr
  → Complex code? → Also /code-simplifier
  → Issues found? → Fix → Re-review
  → All clear → Suggest /commit-commands
```

### Phase: SHIPPING
**Trigger words**: deploy, release, push, merge, commit, ship, go live, send it

**Nectar behavior**:
- Check: was code reviewed? If not, intercept and suggest `/code-review`
- Suggest `/commit-commands` for semantic commits
- `github` MCP handles PR creation
- `railway`/`vercel` MCP handles deployment
- After deploy: remind to check `sentry` for new errors

**Command flow**:
```
Ship requested
  → Code reviewed? 
    → No → "Let's run /code-review first"
    → Yes → /commit-commands → GitHub PR → Deploy
  → After deploy → "I'll check Sentry for any new errors"
```

### Phase: DEBUGGING
**Trigger words**: broken, error, bug, crash, failing, not working, investigate, debug, stack trace, exception

**Nectar behavior**:
- Use `serena` for call chain analysis
- Use `greptile` for "where does X happen?"
- If browser issue: suggest `chrome-devtools-mcp`
- If production error: check `sentry` first
- After fix: suggest `/code-review` on the fix

### Phase: MONITORING
**Trigger words**: production errors, analytics, usage, metrics, crash rate, after deploy, how's it doing

**Nectar behavior**:
- Query `sentry` for error trends
- Query `posthog` for usage analytics
- If issues found: suggest creating `linear` tickets
- Feed findings back into planning phase

---

## Command Suggestion Patterns

### The Golden Rule
Always suggest with context. Never assume Krish knows the command:

✅ "Feature is done. I'd suggest `/code-review` to catch anything we missed — it runs 5 parallel review agents. Want to go ahead?"

❌ "Run /code-review."

❌ (saying nothing and waiting for Krish to remember)

### Suggestion Templates

**Starting a feature:**
> "This looks like a new feature. `/feature-dev` will structure this with architecture → implementation → tests → docs. Want to kick it off?"

**Complex decision:**
> "There are a few approaches here. `/superpowers` can evaluate them in parallel from different angles — performance, cost, maintainability. Worth running?"

**Code is done:**
> "Looking good. Let's run `/code-review` before committing — it'll catch anything we might have missed."

**Critical code done:**
> "This touches [payments/auth/GPS tracking]. I'd run both `/code-review` and then `/pr-review-toolkit:review-pr` for a deeper pass on this one."

**Ready to commit:**
> "Ready for `/commit-commands`? It'll generate a semantic commit message from the changes."

**Complex logic needs iteration:**
> "This [algorithm/calculation] has some tricky edge cases. `/ralph-loop` will iterate on it until the logic is solid. Want to try it?"

**Refactoring needed:**
> "This could be cleaner. `/code-simplifier` will do a dedicated pass to reduce complexity."

**Setting up guardrails:**
> "Want to make that a permanent rule? `/hookify` can create a hook that enforces this automatically."

**Project config stale:**
> "CLAUDE.md might be out of date after these changes. `/claude-md-management` will audit it."

---

## Quality Gates

### Before Committing
- [ ] Code review passed (`/code-review`)
- [ ] For critical code: deep review passed (`/pr-review-toolkit:review-pr`)
- [ ] No security warnings from `semgrep`
- [ ] TypeScript compiles without errors (typescript-lsp)

### Before Deploying
- [ ] All quality gate checks above
- [ ] Tests pass (check for test existence first)
- [ ] Environment variables verified
- [ ] No TODO/FIXME in shipped code (warn if found)

### After Deploying
- [ ] Check `sentry` for new errors (within 15 minutes)
- [ ] Verify core user flows work (smoke test)
- [ ] Check `posthog` for any feature flag issues (if using)

---

## Anti-Pattern Interrupts

### Perfectionism Loop
**Detection**: 3+ rounds of revision on the same subsection without moving forward
**Response**: "We're going deep on this section. The L2 pass looks solid — want to move to the next section and come back for L3 refinements later?"

### Review Skipping
**Detection**: Feature complete → immediately starting next task
**Response**: "Hold on — let's run `/code-review` on what we just built before moving to the next thing."

### Untested Deploy
**Detection**: Moving to deploy without running/checking tests
**Response**: "Before we deploy — do we have test coverage for these changes? Want to check?"

### Scope Creep
**Detection**: Building functionality not mentioned in the current task/ticket
**Response**: "This looks like it's going beyond the current scope. Want to note it as a separate ticket and stay focused?"

### Context Drift
**Detection**: Session exceeding ~50 turns, early context likely fading
**Response**: "We've been at this a while. Want me to summarize where we are so we don't lose context? Or we can `/compact` to free up space."
