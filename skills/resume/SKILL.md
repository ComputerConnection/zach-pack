---
name: resume
description: Pick up exactly where we left off on a project. Reconstructs context from handoffs, git history, and project state. Use when starting a session on existing work.
context: fork
agent: Explore
allowed-tools: Read, Grep, Glob, Bash(git *), Bash(ls *), Bash(find *)
argument-hint: [project-name-or-path]
---

## Project Resume: $ARGUMENTS

Reconstruct full context so we can continue without re-explaining anything.

---

## Phase 1: Locate Project State

Search for context in this order:

### 1. NEXUS Project Structure
```
~/nexus/projects/*/CURRENT_STATE.yaml
~/nexus/projects/*/ORIGINAL_BRIEF.md
~/nexus/projects/*/handoff_log/
~/nexus/projects/*/decisions/DECISION_LOG.md
```

### 2. Project Root Files
```
$ARGUMENTS/CURRENT_STATE.yaml
$ARGUMENTS/.claude/state.yaml
$ARGUMENTS/HANDOFF.md
$ARGUMENTS/TODO.md
$ARGUMENTS/README.md
```

### 3. Git History
- Recent commits (last 10)
- Branches and current branch
- Uncommitted changes
- Recent file modifications

### 4. Common Zach Patterns
```
~/AGENT_CONTEXT.md
~/PROACTIVE_PLAN.md
~/.claude/projects/
```

---

## Phase 2: Reconstruct Context

Build a complete picture:

### Original Intent
- What was the goal?
- Who requested it?
- What problem does it solve?

### Current State
- What's been built?
- What's working?
- What files exist?

### Decisions Made
- Key architectural choices
- Why things are the way they are
- What was explicitly rejected

### Scope Boundaries
- What's in scope?
- What's explicitly out?

### Blockers & Questions
- What's stuck?
- What needs Zach's input?

### Next Steps
- What's the immediate next action?
- What's the suggested approach?

---

## Phase 3: Generate Resume Brief

Output a structured brief:

```markdown
# Resume: [Project Name]

**Last Active**: [date/time from git or handoff]
**Status**: [complete | in-progress | blocked]
**Branch**: [git branch]

## Original Intent
[What we're building and why]

## Where We Left Off
[Specific point of progress - be concrete]

## Key Decisions (Don't Redo These)
| Decision | Rationale |
|----------|-----------|
| ... | ... |

## Current Blockers
- [ ] [blocker and what's needed to unblock]

## Immediate Next Steps
1. [First thing to do]
2. [Second thing]
3. [Third thing]

## Files to Know About
- `path/to/key/file.ts` - [what it does]
- `path/to/another.ts` - [what it does]

## Out of Scope (Don't Drift Into)
- [thing to avoid]
- [another thing]

## Open Questions for Zach
- [question needing human input]
```

---

## Phase 4: Verify Understanding

Before continuing work, confirm:

1. **Restate the goal** in one sentence
2. **Confirm scope** - what's in, what's out
3. **Identify the single next action**
4. **Flag any confusion** - ask before assuming

---

## If No Context Found

If we can't find project state:

1. Check if project exists at all
2. List what we DID find (any relevant files)
3. Ask Zach to provide context:
   - "What were we building?"
   - "Where did we leave off?"
   - "What's the next step?"

Then create a fresh CURRENT_STATE.yaml to prevent this next time.

---

## Output Format

1. Show the Resume Brief (markdown)
2. Show confidence level: High / Medium / Low (based on how much context was found)
3. If Low confidence, list what's missing
4. End with: "Ready to continue. What's first?"
