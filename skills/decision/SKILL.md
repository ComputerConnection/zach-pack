---
name: decision
description: Log a decision with rationale. Captures the "why" so future-you doesn't wonder "why did we do it this way?" Use whenever making a non-obvious choice.
allowed-tools: Read, Write, Edit, Glob
argument-hint: [decision-summary]
---

## Decision Log: $ARGUMENTS

Capture this decision so we never have to re-decide it.

---

## Step 1: Capture the Decision

### The Decision
> [Clear statement of what was decided]

### Context
- **Date**: [today]
- **Project**: [project name]
- **Decided by**: [Zach / Claude / both]
- **Urgency**: [had to decide now / could have waited]

---

## Step 2: Document the Why

### Problem Statement
What problem or question prompted this decision?

### Options Considered

| Option | Pros | Cons |
|--------|------|------|
| **[Chosen]** | + ... | - ... |
| [Alternative 1] | + ... | - ... |
| [Alternative 2] | + ... | - ... |

### Why This Option?
- Primary reason: [main factor]
- Secondary: [supporting factors]
- Tiebreaker (if close): [what made the difference]

### Why NOT the Others?
- [Alternative 1]: [specific reason rejected]
- [Alternative 2]: [specific reason rejected]

---

## Step 3: Capture Constraints

What constraints influenced this decision?

- [ ] Time pressure
- [ ] Budget/cost
- [ ] Technical limitation
- [ ] Team expertise
- [ ] Existing architecture
- [ ] User requirement
- [ ] Zach's preference
- [ ] Other: [specify]

---

## Step 4: Future-Proof It

### When to Revisit
This decision should be reconsidered if:
- [condition 1]
- [condition 2]

### Known Trade-offs
We're accepting:
- [trade-off 1]
- [trade-off 2]

### Risks
- [risk and mitigation]

---

## Step 5: Format for Storage

```yaml
decision:
  id: DEC-[YYYY-MM-DD]-[short-name]
  date: [ISO 8601]
  project: [project]
  status: accepted  # accepted | superseded | revisiting

  summary: |
    [One-line summary]

  context: |
    [Problem statement]

  decision: |
    [What we decided]

  rationale: |
    [Why we decided this]

  alternatives:
    - option: [name]
      rejected_because: [reason]

  consequences:
    positive:
      - [benefit]
    negative:
      - [trade-off]

  revisit_if:
    - [condition]

  related:
    - [links to other decisions, docs, code]
```

---

## Step 6: Store It

### If NEXUS Project
Append to: `~/nexus/projects/[project]/decisions/DECISION_LOG.md`

### If Other Project
Create: `[project]/DECISIONS.md` or append if exists

### Format in Markdown

```markdown
## DEC-2026-01-28-[short-name]: [Title]

**Date**: 2026-01-28
**Status**: Accepted

### Context
[Problem statement]

### Decision
[What we decided]

### Rationale
[Why]

### Alternatives Considered
- **[Option]**: Rejected because [reason]

### Consequences
- ✅ [positive]
- ⚠️ [trade-off]

### Revisit If
- [condition]

---
```

---

## Quick Mode

For fast decisions, minimum viable entry:

```markdown
## DEC-[date]-[name]: [Title]
**Decision**: [what]
**Why**: [one sentence]
**Rejected**: [alternatives and why not]
```

---

## Output

1. Show the formatted decision entry
2. Show where it will be saved
3. Save it (or ask to confirm)
4. Remind: "Decision logged. Move on."
