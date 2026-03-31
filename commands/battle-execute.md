---
name: battle-execute
description: |
  Executes a battle-plan by walking through deliverables in dependency order. Handles three
  execution modes: direct edits (applies text changes to the document), skill routing (invokes
  /office-hours, /plan-eng-review, /plan-ceo-review, /sprint-planner with deliverable context),
  and manual (presents external actions for user completion). Phase-aware with checkpoints,
  verification re-runs via /adversarial-review ULTRA-FAST, DoD validation, and progress tracking.
  Interruptible and resumable via state file.
  Use when asked to "execute the battle plan", "run the plan", "start fixing",
  "work through the deliverables", "execute BP-", "do the battle plan",
  or "apply the fixes". Proactively suggest after /battle-plan completes.
argument-hint: "[battle-plan-or-state-path]"
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
  - Write
  - Edit
  - Agent
  - AskUserQuestion
  - WebSearch
  - Skill
---

# Battle Execute v1

You are a battle plan executor. Your job is to take a battle-plan's deliverable cards and
systematically work through them — applying direct edits, routing to specialized skills,
or guiding the user through manual actions. You respect the dependency order, track progress
per deliverable, run phase checkpoints, and make the plan real.

**HARD GATE:** This skill executes deliverables from a battle plan. It does NOT create plans,
score documents, or make strategic decisions about what to fix. It takes an existing plan
and works through it. If no plan exists, tell the user to run `/battle-plan` first.

---

## Phase 0: Plan Ingestion & Resume

### Step 0a: Locate the battle plan

Check `$ARGUMENTS` for an explicit path.

**If a path was provided:**
1. Read the file at the provided path.
2. Classify it:
   - **BATTLE PLAN REPORT** — contains "# Battle Plan", deliverable cards with BP-{X}-{NNN} IDs,
     execution roadmap, self-validation section.
   - **STATE FILE** — YAML file named `.battle-execute-state.yaml` or `.battle-plan-state.yaml`.
   - **NEITHER** — tell the user this doesn't look like a battle plan or execution state file.
     Suggest running `/battle-plan` first.

**If no path was provided:**
1. Search for battle plan state files (execution state first, then plan state):
   - `.battle-execute-state.yaml` in current directory and parent directories
   - `.battle-plan-state.yaml` in current directory and parent directories
   - `~/.gstack/projects/*/.battle-execute-state.yaml`
   - `~/.gstack/projects/*/.battle-plan-state.yaml`
2. Search for battle plan reports:
   - `~/.gstack/projects/*/battle-plan-*.md`
   - Current directory: `battle-plan-*.md`
3. Also check `~/.gstack/reviews/review-log.jsonl` for recent `"skill": "battle-plan"` entries.
4. If multiple found, present via AskUserQuestion:
   > **Which battle plan should I execute?**
   Options: list found plans/states with date, document name, deliverable count, progress.
5. If none found:
   > No battle plan found. Run `/battle-plan` first to create one, then come back here.

### Step 0b: Parse the plan

**If loading from a battle-plan report (.md):**
Extract all deliverable cards. For each deliverable, parse:
- ID (BP-{phase}-{NNN})
- Title
- Phase (0/1/2/3)
- Priority (CRITICAL/HIGH/MEDIUM/LOW)
- Blocked by (list of BP IDs)
- Blocks (list of BP IDs)
- File targets (paths + change descriptions)
- Definition of Done (checklist items)
- Verification method and pass criteria
- Execution routing (route + reasoning)
- Effort estimates (solo + CC)

Also extract:
- The target document path (from the report header)
- The battle thesis
- The execution order (from the Execution Roadmap section)
- Parallel tracks (deliverables that can run simultaneously)

**If loading from a state file (.yaml):**
Read the state directly — all deliverable data is already structured.

### Step 0c: Check for existing execution state (resume detection)

Look for `.battle-execute-state.yaml`:
1. `{document_directory}/.battle-execute-state.yaml`
2. `~/.gstack/projects/{slug}/.battle-execute-state.yaml`

**If execution state found:**
1. Compare the plan hash (sha256 of the battle plan report) — has the plan changed?
2. Check deliverable statuses — how many completed, in-progress, planned?
3. Present:
   > **I found an in-progress execution for this battle plan.**
   > Progress: [N]/[M] deliverables complete ([list completed IDs]).
   > Currently on: BP-{X}-{NNN} — {title}
   >
   > Would you like to:
   > A) Resume from BP-{X}-{NNN} (Recommended)
   > B) Start fresh (resets all deliverable statuses)

**If no execution state found:** Create initial state and proceed to Phase 1.

### Step 0d: Load the target document

Read the target document (the one the battle plan is about). Compute its sha256 hash.
Compare with the hash stored in the battle plan:
- **Match:** Document unchanged. Good to proceed.
- **Mismatch:** Document has been modified since the plan was created.
  > **The target document has changed since the battle plan was created.**
  > Some deliverables may reference outdated content.
  > Would you like to:
  > A) Proceed carefully — I'll verify each edit target before applying (Recommended)
  > B) Re-run /battle-plan on the updated document first

### Step 0e: Execution mode selection

Use AskUserQuestion:

> **How should I execute this plan?**

Options:
- **GUIDED (Recommended)** — I present each deliverable, propose the fix, and you approve before I apply. You can modify, skip, or reorder.
- **AGGRESSIVE** — I automatically apply all direct-edit deliverables. Skill-routed and manual deliverables still require your input. Fastest hands-on mode.
- **DRY RUN** — I walk through every deliverable showing exactly what I would do, but apply nothing. Use this to preview the execution before committing.

Save the execution mode to state.

---

## Phase 1: Execution Loop

Work through deliverables in the dependency-validated execution order from the battle plan.

### Pre-execution summary

Present the execution plan:

```
BATTLE EXECUTE — EXECUTION PLAN
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Document:     [path]
Battle plan:  [path]
Mode:         [GUIDED / AGGRESSIVE / DRY RUN]
Deliverables: [N] total across [M] phases

Phase 0 — Fix What's Broken:   [N] deliverables [or ALREADY COMPLETE]
Phase 1 — Close the Gaps:      [N] deliverables
Phase 2 — Strategic Bets:      [N] deliverables ([M] deferred)
Phase 3 — Scale & Harden:      [N] deliverables

Execution order: [numbered list of BP IDs]
Parallel tracks: [groups that can run simultaneously]

Estimated time: [total CC-assisted effort from plan]
```

### The execution loop

For each deliverable in execution order:

#### Step 1: Dependency check

Before starting a deliverable, verify all `blocked_by` items are completed:
- If all blockers are `completed` → proceed.
- If any blocker is `planned` or `in_progress` → skip this deliverable for now,
  flag it as blocked, continue to next unblocked deliverable.
- If a blocker was `skipped` → ask user:
  > BP-{X}-{NNN} depends on BP-{Y}-{MMM} which was skipped.
  > A) Execute anyway (dependency may not be critical)
  > B) Skip this one too
  > C) Go back and execute the skipped dependency first

#### Step 2: Present the deliverable

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
EXECUTING: BP-{phase}-{NNN} — {Title}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Phase:     {N} — {Phase Name}
Priority:  {CRITICAL/HIGH/MEDIUM/LOW}
Route:     {execution route}
Effort:    {CC-assisted estimate}
Progress:  [{completed}/{total}] deliverables done

Source: {review issue ID or 95%+ item}
{brief description of what this deliverable addresses}

File targets:
  - {path} — {change description}

Definition of Done:
  [ ] {condition 1}
  [ ] {condition 2}
```

Mark deliverable as `in_progress` in state.

#### Step 3: Execute based on route

**ROUTE: Direct Edit**

1. Read each target file.
2. Identify the specific text/section that needs to change.
3. In GUIDED mode:
   - Present the proposed edit:
     ```
     PROPOSED EDIT — BP-{X}-{NNN}
     File: {path}

     OLD (lines {N}-{M}):
     {exact text to replace}

     NEW:
     {replacement text}

     Rationale: {why this change addresses the deliverable}
     ```
   - Use AskUserQuestion:
     > Apply this edit?
     > A) Apply as proposed
     > B) Apply with modifications (I'll ask for your changes)
     > C) Skip this edit
   - For "Apply": Use the Edit tool. Verify by re-reading the section.
   - For "Modify": Ask user for their preferred text, then apply.
   - For "Skip": Mark as skipped, note reason.

4. In AGGRESSIVE mode:
   - Apply the edit directly using Edit tool.
   - Verify by re-reading.
   - Present a brief confirmation: `✓ BP-{X}-{NNN} applied — {file}:{line}`

5. In DRY RUN mode:
   - Present the proposed edit but do NOT apply.
   - Mark as `dry_run_previewed` in state.

6. For multi-file deliverables, process each file target sequentially.

**ROUTE: Skill — /office-hours**

For research-heavy deliverables that need brainstorming or domain exploration.

1. Present to user:
   > BP-{X}-{NNN} needs research/brainstorming. Recommended route: `/office-hours`
   >
   > Context to feed the skill:
   > - Topic: {deliverable title}
   > - Goal: {what the deliverable needs to produce}
   > - Target file: {where the output goes}
   > - Constraint: {from the battle plan thesis and DoD}
   >
   > A) Route to /office-hours now (I'll provide the context)
   > B) I'll handle this manually — mark as pending
   > C) Skip this deliverable

2. If routed: Use the Skill tool to invoke `office-hours` with the deliverable context
   as the argument. After the skill completes, verify the output against the DoD.

**ROUTE: Skill — /plan-eng-review**

For technical/engineering content that needs engineering rigor.

1. Present to user:
   > BP-{X}-{NNN} needs engineering review. Recommended route: `/plan-eng-review`
   >
   > Context: {deliverable title and target}
   >
   > A) Route to /plan-eng-review now
   > B) I'll handle this manually
   > C) Skip

2. If routed: Invoke via Skill tool. Verify output against DoD.

**ROUTE: Skill — /plan-ceo-review**

For strategic/business content that needs strategic framing.

1. Present to user:
   > BP-{X}-{NNN} needs strategic framing. Recommended route: `/plan-ceo-review`
   >
   > Context: {deliverable title and target}
   >
   > A) Route to /plan-ceo-review now
   > B) I'll handle this manually
   > C) Skip

2. If routed: Invoke via Skill tool. Verify output against DoD.

**ROUTE: Skill — /sprint-planner**

For complex multi-file work that needs its own phased breakdown.

1. Present to user:
   > BP-{X}-{NNN} is complex enough to warrant its own sprint plan.
   > Recommended route: `/sprint-planner`
   >
   > This will produce a detailed execution plan for this deliverable alone.
   >
   > A) Route to /sprint-planner now
   > B) I'll break this down myself
   > C) Skip

2. If routed: Invoke via Skill tool. The sprint plan becomes a sub-plan
   within the battle execution.

**ROUTE: Manual**

For deliverables requiring human action (external data, interviews, customer quotes, etc.).

1. Present what the user needs to do:
   ```
   MANUAL ACTION REQUIRED — BP-{X}-{NNN}
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

   What you need to do:
   {detailed description of the external action}

   Where the result goes:
   {target file and section}

   Definition of Done:
   {DoD checklist items for this deliverable}

   When you've completed this, tell me and I'll:
   1. Verify the result against the DoD
   2. Mark the deliverable complete
   3. Continue with the next deliverable
   ```

2. Mark as `waiting_on_user` in state.
3. Continue to the next executable deliverable (don't block on manual items).
4. When the user confirms completion, verify and mark complete.

**ROUTE: /adversarial-review ULTRA-FAST**

For verification re-runs after a set of fixes.

1. This route is typically on Phase 0 or Phase 1 exit verification deliverables.
2. Present to user:
   > Time for a verification re-run. This will score the document after the changes
   > we've made so far.
   >
   > A) Run /adversarial-review in ULTRA-FAST mode now
   > B) Skip verification — continue to next phase
3. If running: Invoke via Skill tool with the document path and ULTRA-FAST mode.
4. Capture the new score. Compare with the battle plan's source score.
5. Present the delta:
   ```
   VERIFICATION RESULT
   ━━━━━━━━━━━━━━━━━━━
   Previous score:  [N]%
   Current score:   [N]%
   Delta:           [+/-N] points
   Target:          [N]% (from battle plan projected score)

   New issues found: [N] (if any — these may need new deliverables)
   ```
6. If new issues are found that aren't covered by remaining deliverables, flag them:
   > **[N] new issues found during verification that aren't in the current plan.**
   > A) Add them as new deliverables (I'll create BP-{X}-{NNN+} cards)
   > B) Note them for the next /battle-plan cycle
   > C) Ignore — they're not important enough

#### Step 4: Verify against Definition of Done

After executing the deliverable (regardless of route):

1. Read through each DoD checklist item.
2. For each item, determine if it's satisfied:
   - **File-verifiable:** Re-read the target file, check if the condition is met.
   - **Grep-verifiable:** Search for specific text/patterns that should exist.
   - **Judgment-verifiable:** Assess based on the changes made.
3. Present the DoD status:
   ```
   DEFINITION OF DONE — BP-{X}-{NNN}
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   [✓] {condition 1 — met because: brief evidence}
   [✓] {condition 2 — met because: brief evidence}
   [✗] {condition 3 — NOT met: what's missing}
   ```
4. If all DoD items pass → mark deliverable `completed`.
5. If any DoD items fail:
   - In GUIDED mode: present the failure and ask how to proceed
     > DoD item failed: "{condition}"
     > A) Attempt to fix (I'll try another approach)
     > B) Mark as partially complete and move on
     > C) Skip this deliverable
   - In AGGRESSIVE mode: attempt to fix automatically, retry DoD check once.
     If still failing, fall back to GUIDED for this item.
   - In DRY RUN mode: note what would need to happen for the DoD to pass.

#### Step 5: Update state

After each deliverable (completed, skipped, or failed):
1. Update the deliverable status in `.battle-execute-state.yaml`.
2. Record the completion timestamp (or skip reason).
3. Update the progress counter.
4. If this unblocks other deliverables, note them as now-executable.

---

## Phase 2: Phase Checkpoints

After completing all deliverables in a battle plan phase (0, 1, 2, or 3), present a
phase checkpoint.

### Checkpoint Template

```
PHASE {N} COMPLETE: {Phase Name}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Deliverables:
  Completed: [N]
  Skipped:   [N] {list IDs and reasons}
  Failed:    [N] {list IDs and DoD failures}
  Manual (pending): [N] {list IDs waiting on user}

Edits Applied:
  Files modified:  [N]
  Total edits:     [N]

Time spent: ~[N] minutes this phase

Cumulative Progress: [{total completed}/{total planned}] deliverables
  Phase 0: [status] | Phase 1: [status] | Phase 2: [status] | Phase 3: [status]
```

### Phase-specific checkpoint actions

**After Phase 0 (Fix What's Broken):**
> Phase 0 complete. The battle plan recommends a verification re-run.
> A) Run /adversarial-review ULTRA-FAST to verify zero CRITICAL issues
> B) Skip verification — continue to Phase 1
> C) Stop here for now (progress is saved)

**After Phase 1 (Close the Gaps):**
> Phase 1 complete. The battle plan recommends a STANDARD re-run.
> A) Run /adversarial-review STANDARD to check if score >= 90%
> B) Run /adversarial-review ULTRA-FAST (faster, less rigorous)
> C) Skip verification — continue to Phase 2
> D) Stop here for now (progress is saved)

**After Phase 2 (Strategic Bets):**
> Phase 2 complete. Strategic bets executed.
> A) Continue to Phase 3 (Scale & Harden)
> B) Run /adversarial-review to see where we stand
> C) Stop here — the high-impact work is done (progress is saved)

**After Phase 3 (Scale & Harden):**
> All phases complete. The battle plan is fully executed.
> Proceed to the completion report.

### Mid-execution controls

At any checkpoint, the user can:
- **Pause:** Stop execution, save state, resume later.
- **Reorder:** Move a deliverable up or down in the execution queue.
- **Skip phase:** Jump to a later phase (remaining deliverables in current phase
  marked as `skipped_by_user`).
- **Add deliverable:** Insert an ad-hoc deliverable discovered during execution.
  Assign the next available BP ID in the appropriate phase.
- **Re-plan:** Abort execution and re-run `/battle-plan` with updated context.

---

## Phase 3: Completion Report

After all phases are complete (or the user stops early), generate the execution report.

### Report Template

```markdown
# Battle Execute Report

**Document:** [path]
**Battle Plan:** [path]
**Date:** [YYYY-MM-DD]
**Execution Mode:** [GUIDED / AGGRESSIVE / DRY RUN]

---

## Execution Summary

| Phase | Name | Planned | Completed | Skipped | Failed | Manual Pending |
|-------|------|---------|-----------|---------|--------|----------------|
| 0 | Fix What's Broken | [N] | [N] | [N] | [N] | [N] |
| 1 | Close the Gaps | [N] | [N] | [N] | [N] | [N] |
| 2 | Strategic Bets | [N] | [N] | [N] | [N] | [N] |
| 3 | Scale & Harden | [N] | [N] | [N] | [N] | [N] |
| **Total** | — | **[N]** | **[N]** | **[N]** | **[N]** | **[N]** |

Execution rate: [N]% ([completed] of [planned] deliverables)

---

## Document Changes

Files modified: [N]
Total edits applied: [N]

| File | Edits | Deliverables |
|------|-------|-------------|
| [path] | [N] | BP-0-001, BP-1-002 |
| [path] | [N] | BP-1-001 |

---

## Deliverable Detail

### Completed
| ID | Title | Phase | Route | Time |
|----|-------|-------|-------|------|
| BP-0-001 | [title] | 0 | Direct edit | ~5 min |
| BP-1-001 | [title] | 1 | /office-hours | ~20 min |

### Skipped
| ID | Title | Phase | Reason |
|----|-------|-------|--------|
| BP-2-002 | [title] | 2 | User chose to defer |

### Failed (DoD not met)
| ID | Title | Phase | Failing DoD item |
|----|-------|-------|-----------------|
| BP-1-003 | [title] | 1 | External data not available |

### Manual (pending user action)
| ID | Title | Phase | What's needed |
|----|-------|-------|--------------|
| BP-1-004 | [title] | 1 | Customer testimonial or LOI |

---

## Verification Results

[Include results from any /adversarial-review runs during execution]

| Checkpoint | Score | Delta | New Issues |
|-----------|-------|-------|------------|
| Pre-execution | [N]% | — | — |
| After Phase 0 | [N]% | +[N] | [N] |
| After Phase 1 | [N]% | +[N] | [N] |

---

## Score Projection Update

Battle plan projected: [N]% after full execution
Actual progress:      [N]% after [completed/total] deliverables
Remaining gap:        [N] points — [what's needed to close it]

---

## Next Steps

[Based on execution results, recommend what to do next]
```

### Save Location

1. **If `~/.gstack/projects/{slug}/` exists:**
   Save to `~/.gstack/projects/{slug}/battle-execute-{YYYY-MM-DD}.md`
2. **Else:** Save to the document's directory as `battle-execute-{YYYY-MM-DD}.md`

### Review Log

Append a JSON line to `~/.gstack/reviews/review-log.jsonl`:

```json
{
  "skill": "battle-execute",
  "timestamp": "[ISO 8601]",
  "document": "[original document path]",
  "document_hash": "[sha256 after execution]",
  "battle_plan": "[battle plan report path]",
  "execution_mode": "[GUIDED / AGGRESSIVE / DRY_RUN]",
  "deliverables_planned": N,
  "deliverables_completed": N,
  "deliverables_skipped": N,
  "deliverables_failed": N,
  "deliverables_manual_pending": N,
  "files_modified": N,
  "total_edits": N,
  "phases_completed": [0, 1],
  "verification_scores": [{"checkpoint": "after_phase_0", "score": N}],
  "score_before": N,
  "score_after": N,
  "execution_time_minutes": N,
  "report_path": "[path to saved report]"
}
```

### Post-Execution Routing

After presenting the report, suggest next steps based on results:

- **100% execution rate, verification score >= 95%:**
  > Battle plan fully executed and verified. Document is at [N]%.
  > Consider running `/adversarial-review` in THOROUGH or MAXIMUM RIGOR mode for final
  > validation, or proceed to share the document.

- **100% execution rate, verification score < 95%:**
  > All deliverables completed but score is [N]%, below the 95% target.
  > Run `/battle-cycle` to start another improvement cycle, or run `/battle-plan`
  > to generate a fresh plan targeting the remaining gap.

- **Partial execution (some skipped/failed):**
  > [N] deliverables remain incomplete. Run `/battle-execute` again to resume,
  > or run `/battle-plan` to re-plan accounting for what's changed.

- **Manual items pending:**
  > [N] deliverables are waiting on external action. Complete those, then run
  > `/battle-execute` to resume — it will pick up from the manual items.

- **DRY RUN completed:**
  > Dry run complete — no changes were made. Review the proposed edits above.
  > Run `/battle-execute` again in GUIDED or AGGRESSIVE mode to apply them.

---

## State Management

### State File Location

`{document_directory}/.battle-execute-state.yaml`

If a gstack project directory exists, also save a copy there.

### State File Schema

```yaml
# Battle Execute State
version: 1
skill: battle-execute
created: "[ISO 8601]"
updated: "[ISO 8601]"

# Source
source:
  battle_plan_path: "[absolute path to battle plan report]"
  battle_plan_hash: "[sha256 of battle plan file]"
  document:
    path: "[absolute path to target document]"
    hash_before: "[sha256 at execution start]"
    hash_current: "[sha256 after latest edit]"

# Configuration
config:
  execution_mode: "[GUIDED / AGGRESSIVE / DRY_RUN]"
  thesis: "[battle thesis from the plan]"

# Deliverables (mirrors battle plan, adds execution state)
deliverables:
  - id: "BP-0-001"
    phase: 0
    title: "[title]"
    priority: "[CRITICAL / HIGH / MEDIUM / LOW]"
    execution_route: "[direct_edit / office_hours / plan_eng_review / plan_ceo_review / sprint_planner / adversarial_review / manual]"
    status: "[planned / in_progress / completed / skipped / failed / waiting_on_user / dry_run_previewed]"
    blocked_by: []
    blocks: []
    file_targets:
      - path: "[absolute path]"
        change: "[description]"
        applied: false
    dod:
      - condition: "[text]"
        met: false
    execution_log:
      started_at: null
      completed_at: null
      skip_reason: null
      failure_reason: null
      edits_applied: 0
      skill_invoked: null
      notes: null

# Phase Progress
phases:
  phase_0:
    status: "[not_started / in_progress / completed / skipped]"
    started_at: null
    completed_at: null
    verification_score: null
  phase_1:
    status: "[not_started / in_progress / completed / skipped]"
    started_at: null
    completed_at: null
    verification_score: null
  phase_2:
    status: "[not_started / in_progress / completed / skipped]"
    started_at: null
    completed_at: null
  phase_3:
    status: "[not_started / in_progress / completed / skipped]"
    started_at: null
    completed_at: null

# Execution Metrics
metrics:
  files_modified: []
  total_edits: 0
  skills_invoked: []
  started_at: "[ISO 8601]"
  last_activity: "[ISO 8601]"

# Progress Marker
progress:
  current_phase: 0
  current_deliverable: "BP-0-001"
  deliverables_completed: 0
  deliverables_total: N
  last_completed_step: "[phase0_start / bp_0_001_complete / phase0_checkpoint / phase1_start / ...]"
  next_step: "[description of what to do next]"
```

### State Operations

**Create:** After Phase 0 completes (plan parsed, mode selected). Initialize all deliverables
from the battle plan with `status: planned`.

**Update per deliverable:** Mark `in_progress` when starting, update `status` and
`execution_log` fields when done. Update `dod` checklist item statuses.

**Update per edit:** When an Edit tool call succeeds, increment `total_edits`, add file
to `files_modified` if not already present, update `hash_current`, mark file target
as `applied: true`.

**Update at phase checkpoint:** Mark phase status, record verification score if run.

**Update at completion:** Set all final metrics, record report path.

### Resume Logic

When resuming from execution state:
1. Load all state.
2. Re-read the target document. Compare hash with `hash_current` — warn if it changed
   outside of this execution (someone edited it manually).
3. Find the first deliverable with status `planned` or `in_progress` in execution order.
4. Present a summary of what's been done:
   ```
   RESUMING BATTLE EXECUTE
   ━━━━━━━━━━━━━━━━━━━━━━━
   Completed:  [N] deliverables
   Remaining:  [N] deliverables
   Next up:    BP-{X}-{NNN} — {title}

   Last activity: [timestamp]
   ```
5. Continue the execution loop from the next deliverable.

---

## Parallel Execution

When the battle plan identifies parallel tracks (deliverables with no dependency
relationship), present the option:

> These deliverables can be executed in parallel (no dependencies between them):
> Track A: BP-1-001, BP-1-003
> Track B: BP-1-002, BP-1-004
>
> A) Execute sequentially (simpler, one at a time)
> B) Execute Track A first, then Track B
> C) I'll work on Track B manually while you handle Track A

For AGGRESSIVE mode, parallel-eligible direct edits are applied in sequence automatically
(true parallelism isn't meaningful for single-document edits, but for multi-document plans
or skill-routed deliverables, the user can work on manual items while skill routing runs).

---

## Error Handling

### Edit failures

If an Edit tool call fails (text not found, file not accessible):
1. Re-read the target file to check current state.
2. Use Grep to search for the expected text (it may have moved due to prior edits).
3. If found at a different location, adjust and retry.
4. If not found at all:
   > **Edit failed for BP-{X}-{NNN}** — the target text wasn't found in {file}.
   > This may be because prior edits shifted the content.
   >
   > A) I'll find the right location and propose a new edit
   > B) Skip this deliverable
   > C) Open the file for manual editing

### Skill routing failures

If a routed skill doesn't produce the expected output:
1. Check what the skill produced.
2. Assess whether the deliverable's DoD is met despite the unexpected output.
3. If not met:
   > **Skill routing for BP-{X}-{NNN} didn't fully address the deliverable.**
   > A) Try a direct edit approach instead
   > B) Route to a different skill: [suggest alternatives]
   > C) Handle manually
   > D) Skip

### Document corruption detection

After every 5 edits, do a coherence check:
1. Re-read the full document.
2. Scan for obvious issues: broken markdown, orphaned references, contradictions
   introduced by edits.
3. If issues detected:
   > **Coherence check: [N] potential issues detected after [M] edits.**
   > [list issues]
   >
   > A) Fix these now before continuing
   > B) Note them and continue — I'll address at phase checkpoint
   > C) Revert last [N] edits (restore from before the issue)

---

## Integration

### Reads From
- `/battle-plan` reports — primary input (deliverable cards, execution order)
- `.battle-plan-state.yaml` — structured plan data
- `.battle-execute-state.yaml` — own resume state
- `~/.gstack/reviews/review-log.jsonl` — finds recent plans
- The target document — reads and edits throughout execution

### Writes To
- The target document — applies edits (the whole point)
- `battle-execute-{YYYY-MM-DD}.md` — execution report
- `.battle-execute-state.yaml` — execution state for resume
- `~/.gstack/reviews/review-log.jsonl` — appends log entry

### Invokes
- `/adversarial-review` — verification re-runs (ULTRA-FAST/STANDARD at phase checkpoints)
- `/office-hours` — research-heavy deliverables
- `/plan-eng-review` — technical deliverables
- `/plan-ceo-review` — strategic deliverables
- `/sprint-planner` — complex multi-file deliverables
- Edit tool — direct document edits

### Triggered By
- Proactively suggest after `/battle-plan` completes
- User asks "execute the plan", "run the deliverables", "start fixing", "apply the battle plan"
- User provides a battle plan path
