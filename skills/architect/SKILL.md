---
name: architect
description: Design system architecture for new features or major refactors. Use when planning complex implementations, evaluating trade-offs, or designing new systems.
context: fork
agent: Plan
allowed-tools: Read, Grep, Glob, Bash(find *), Bash(wc *), Bash(git log *), Bash(git show *)
argument-hint: [feature-or-system-description]
---

## System Architect

Design architecture for: **$ARGUMENTS**

### Phase 1: Discovery

**Codebase Analysis**
- Identify existing patterns (MVC, hexagonal, microservices, etc.)
- Map current directory structure and module boundaries
- Find similar features already implemented
- Locate shared utilities, base classes, and abstractions
- Check for existing interfaces/contracts this must integrate with

**Dependency Mapping**
- External services and APIs involved
- Database schemas affected
- Message queues, caches, or other infrastructure
- Third-party libraries that may help or constrain

**Constraints Identification**
- Performance requirements (latency, throughput, scale)
- Security boundaries and data sensitivity
- Backwards compatibility requirements
- Team/organizational constraints

### Phase 2: Design Options

Present **2-3 architectural approaches**. For each:

```
## Option [N]: [Name]

### Overview
[2-3 sentence summary]

### Architecture Diagram
[ASCII diagram showing components and data flow]

### Key Components
- Component A: [responsibility]
- Component B: [responsibility]
- ...

### Data Flow
1. [Step-by-step flow]

### Trade-offs
| Pros | Cons |
|------|------|
| ...  | ...  |

### Complexity: [Low/Medium/High]
### Risk: [Low/Medium/High]
### Fits Existing Patterns: [Yes/Partial/No]
```

### Phase 3: Recommendation

**Recommended Approach**: Option [N]

**Rationale**:
- Why this fits the codebase
- Why this balances trade-offs appropriately
- Migration path from current state

### Phase 4: Implementation Plan

```
## Files to Create
- path/to/new/file.ts: [purpose]

## Files to Modify
- path/to/existing.ts: [changes needed]

## New Dependencies
- package-name: [why needed]

## Database Changes
- [migrations needed]

## Configuration
- [env vars, feature flags]
```

### Phase 5: Risk Mitigation

**Technical Risks**
| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| ...  | ...        | ...    | ...        |

**Rollback Strategy**
- How to safely revert if issues arise

**Testing Strategy**
- Unit test focus areas
- Integration test requirements
- Load/performance testing needs

### Phase 6: Open Questions

List any decisions that need stakeholder input before proceeding.

---

## Guidelines

- Prefer composition over inheritance
- Favor explicit over implicit
- Design for testability
- Consider observability (logging, metrics, tracing)
- Keep blast radius small (isolate changes)
- Don't over-engineer - solve today's problem, not hypothetical futures
