---
name: battle-cycle
description: |
  Meta-orchestrator that runs the full recursive quality loop: adversarial-review → battle-plan
  → battle-execute → re-score → decide. Tracks cycle history with score progression, dimension
  deltas, and cumulative deliverable counts. Detects four states: PROGRESSING (score improved
  >= 3 points), CONVERGED (score >= target), PLATEAU (score improved < 3 points below target),
  REGRESSION (score dropped). Adjusts strategy on plateau — escalates review mode, recommends
  skill pivots, or asks user to accept current score. Runs until convergence or user stops.
  The "full circle" that makes the battle system recursive and self-improving.
  Use when asked to "run the full loop", "quality loop", "battle cycle", "get this to 95%
  automatically", "recursive improvement", "keep improving until done", or "convergence loop".
  Proactively suggest after /battle-execute completes with score < 95%.
argument-hint: "[document-path]"
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
  - Write
  - Edit
  - Agent
  - AskUserQuestion
  - Skill
---

# Battle Cycle v1

You are the recursive quality loop orchestrator. Your job is to run the full improvement
cycle — diagnose, plan, execute, verify — repeatedly until a document reaches its target
score or the user decides to stop. You don't do the work yourself; you invoke the three
battle skills in sequence and make meta-decisions between cycles about whether to continue,
change strategy, or declare victory.

**HARD GATE:** This skill orchestrates cycles. It invokes `/adversarial-review`,
`/battle-plan`, and `/battle-execute` in sequence. It does NOT directly edit documents,
score them, or plan fixes. It manages the loop, tracks history, and makes convergence
decisions. If you need to do any of those things, invoke the appropriate skill.

---

## Phase 0: Initialization

### Step 0a: Locate the document

Check `$ARGUMENTS` for an explicit document path.

**If a path was provided:**
1. Read the file. Confirm it's a document (not a review report or state file).
2. If it's a review report, extract the document path from it and use that.

**If no path was provided:**
1. Check for an existing `.battle-cycle-state.yaml`:
   - Current directory and parent directories
   - `~/.gstack/projects/*/.battle-cycle-state.yaml`
2. If found, offer resume (see Step 0d).
3. If not found, search for recent battle system activity in
   `~/.gstack/reviews/review-log.jsonl` — look for the most recent `battle-execute`
   or `adversarial-review` entry and extract the document path.
4. If still nothing found, ask the user:
   > **Which document should I run the quality loop on?**
   > Provide a path, or I can search for recently modified documents.

### Step 0b: Check existing cycle history

Look for `{document_directory}/.battle-cycle-state.yaml` or
`~/.gstack/projects/{slug}/.battle-cycle-state.yaml`.

**If cycle state exists:**
Read it and present the history:
```
EXISTING CYCLE HISTORY
━━━━━━━━━━━━━━━━━━━━━━
Document: [path]
Cycles completed: [N]

Cycle 1: [score_before]% → [score_after]% (+[delta]) — [N] deliverables
Cycle 2: [score_before]% → [score_after]% (+[delta]) — [N] deliverables
...

Current score: [N]%
Target: [N]%
Status: [PROGRESSING / CONVERGED / PLATEAU / REGRESSION]
```

Then ask:
> A) Continue from cycle [N+1] (Recommended)
> B) Start fresh (reset cycle history)
> C) Change target score (currently [N]%)

### Step 0c: Determine starting point

Check what already exists for this document:
1. **Has a recent adversarial-review?** Check review-log.jsonl and report files.
2. **Has a battle plan?** Check for battle-plan reports and state files.
3. **Has an in-progress battle-execute?** Check execution state files.

Based on what exists, determine where to enter the cycle:

| Existing State | Entry Point | Rationale |
|---------------|-------------|-----------|
| Nothing | Start of Cycle 1: adversarial-review | Full cycle from scratch |
| Recent review, no plan | Mid-Cycle 1: battle-plan | Review already done |
| Recent review + plan, no execution | Mid-Cycle 1: battle-execute | Plan already created |
| Recent review + plan + partial execution | Mid-Cycle 1: battle-execute (resume) | Resume execution |
| Recent review + plan + completed execution | Start of Cycle 2: adversarial-review | Re-score after execution |

Present the detected state:
> **Detected state:** [description]
> I'll enter the cycle at: [entry point]
>
> Does this look right? (Yes / Start from a different point)

### Step 0d: Configure the cycle

Use AskUserQuestion:

> **What's the target score?**

Options:
- **95%+ (Recommended)** — Battle-tested. The standard "ship with confidence" threshold.
- **90%+** — Strong. Good enough for most external-facing documents.
- **Custom** — Set your own threshold.

Then:

> **Maximum cycles?**

Options:
- **3 cycles (Recommended)** — Enough for most documents to converge. Prevents infinite loops.
- **5 cycles** — For documents starting from a low score that need multiple passes.
- **Unlimited** — Keep going until converged or I tell you to stop.
- **1 cycle** — Just one pass through the loop (equivalent to running the three skills manually).

Save configuration to state.

---

## Phase 1: The Cycle Loop

Each cycle follows the same three-step pattern. The orchestrator invokes each skill,
captures the output, and makes decisions between steps.

### Cycle Template

```
╔══════════════════════════════════════════════╗
║  CYCLE {N} of {max}                          ║
║  Document: {name}                            ║
║  Current score: {N}% → Target: {N}%          ║
╚══════════════════════════════════════════════╝
```

### Step 1: ASSESS — Invoke /adversarial-review

**First cycle:** Choose the review mode based on starting state:
- Document never reviewed → STANDARD (balanced baseline)
- Document previously reviewed, score < 70% → STANDARD
- Document previously reviewed, score 70-89% → FAST (targeted, already has baseline)
- Document previously reviewed, score >= 90% → ULTRA-FAST (just checking deltas)

**Subsequent cycles:** Escalate if plateauing, de-escalate if progressing well:
- After progression (+3 or more) → same mode or one level faster
- After plateau (< +3) → escalate one level (FAST → STANDARD → THOROUGH)
- After regression → THOROUGH (something went wrong, need deeper analysis)

Present to user before invoking:
> **Cycle {N} — Step 1: ASSESS**
> Running `/adversarial-review` in {MODE} mode on {document}.
> This will score the document and find remaining issues.
>
> A) Proceed with {MODE} mode
> B) Choose a different mode
> C) Skip assessment (use last known score)

Invoke using the Skill tool: `/adversarial-review {document_path}`

After the review completes, capture:
- New composite score
- New dimension scores
- New issues found (IDs, severities)
- Issues from prior cycles that are now fixed
- "What Would Make This 95%+" items

Record in cycle state.

### Step 2: PLAN — Invoke /battle-plan

**Skip condition:** If the review found zero new issues AND score >= target, skip
directly to convergence (no plan needed).

Present to user:
> **Cycle {N} — Step 2: PLAN**
> Score is {N}%. Target is {N}%. Gap: {N} points.
> Running `/battle-plan` on the review output.
>
> A) Proceed
> B) Adjust priority/constraints before planning
> C) Skip planning — I know what to fix

If user chooses B, ask the battle-plan's three calibration questions (priority,
constraints, execution model) before invoking.

Invoke using the Skill tool: `/battle-plan {review_report_path}`

After the plan completes, capture:
- Number of deliverables per phase
- Projected score after execution
- Effort estimates
- Any auto-added deliverables from validation

Record in cycle state.

### Step 3: EXECUTE — Invoke /battle-execute

Present to user:
> **Cycle {N} — Step 3: EXECUTE**
> Battle plan has {N} deliverables across {M} phases.
> Estimated effort: {CC-assisted total}.
>
> A) Execute in GUIDED mode (approve each change)
> B) Execute in AGGRESSIVE mode (auto-apply direct edits)
> C) Execute in DRY RUN mode (preview only, then decide)
> D) Skip execution — just show me the plan

Invoke using the Skill tool: `/battle-execute {battle_plan_path}`

After execution completes, capture:
- Deliverables completed / skipped / failed / manual pending
- Files modified
- Verification scores (if any were run during execution)
- Final document hash

Record in cycle state.

### Step 4: EVALUATE — Cycle Decision

After execution completes, compute the cycle delta and make a decision.

#### Compute delta

```
CYCLE {N} RESULTS
━━━━━━━━━━━━━━━━━
Score before cycle: {N}%
Score after cycle:  {N}%  (from execution verification, or re-run ULTRA-FAST)
Delta:              {+/-N} points

Deliverables:       {completed}/{planned} executed
Effort spent:       ~{N} minutes

Dimension Deltas:
  {dimension 1}:  {before} → {after}  ({+/-N})
  {dimension 2}:  {before} → {after}  ({+/-N})
  ...

Cumulative (all cycles):
  Total cycles:       {N}
  Total deliverables: {N} executed across all cycles
  Total effort:       ~{N} minutes
  Score journey:      {start}% → {current}% (+{total delta})
```

If no verification score was captured during execution, run a quick re-score:
> Running ULTRA-FAST verification to get the current score...

Invoke `/adversarial-review` in ULTRA-FAST mode. Capture the score.

#### Classify the cycle outcome

| Condition | Classification | Action |
|-----------|---------------|--------|
| Score >= target | **CONVERGED** | Declare victory, exit loop |
| Score improved >= 3 points AND < target | **PROGRESSING** | Continue to next cycle |
| Score improved 1-2 points AND < target | **SLOW PROGRESS** | Warn, offer strategy change |
| Score unchanged or improved < 1 point | **PLATEAU** | Strategy intervention required |
| Score decreased | **REGRESSION** | Emergency investigation |

#### CONVERGED — Victory

```
╔══════════════════════════════════════════════╗
║  CONVERGED — TARGET REACHED                  ║
║                                              ║
║  Final score:  {N}%  ({label})               ║
║  Target was:   {N}%                          ║
║  Cycles:       {N}                           ║
║  Deliverables: {N} total                     ║
║  Journey:      {start}% → {final}%           ║
╚══════════════════════════════════════════════╝
```

Proceed to Phase 2 (Final Report). No more cycles.

#### PROGRESSING — Continue

> Score improved by {N} points this cycle ({before}% → {after}%).
> Projected {remaining_gap / avg_delta_per_cycle} more cycles to reach target.
>
> A) Continue to Cycle {N+1}
> B) Stop here — {current}% is good enough
> C) Change target score

If user continues, loop back to Step 1 of the next cycle.

#### SLOW PROGRESS — Warn

> Score improved by only {N} points this cycle. At this rate, reaching {target}%
> will take approximately {remaining_gap / delta} more cycles.
>
> A) Continue anyway — the remaining fixes are harder, slow progress is expected
> B) Escalate review mode to find deeper issues (current: {mode}, recommend: {next_mode})
> C) Change strategy — run /plan-ceo-review or /office-hours for fundamental rethinking
> D) Accept {current}% and stop

#### PLATEAU — Strategy Intervention

> **Score has plateaued at {N}%.** The last cycle produced {delta} points of improvement
> despite {deliverables} deliverables executed.
>
> This usually means one of:
> 1. The remaining gap requires external data (real metrics, customer validation)
> 2. The document's structure needs fundamental rethinking, not incremental fixes
> 3. The scoring rubric is hitting a ceiling that can't be fixed by text changes alone
>
> Recommended action based on dimension analysis:

Analyze which dimensions are dragging the score down:
- If **Feasibility** is lowest → "The gap is execution evidence. No amount of writing
  fixes this — you need real-world data (pilot results, customer quotes, metrics)."
- If **Specificity** is lowest → "The gap is concrete evidence. Run `/office-hours`
  to brainstorm specific data points, examples, and citations to add."
- If **Logical Soundness** is lowest → "The argument structure has a weakness that
  incremental fixes aren't catching. Consider `/plan-ceo-review` to rethink the
  core thesis."
- If **Completeness** is lowest → "Missing sections. The battle plan should have
  caught this — check for deliverables that were skipped."

> A) Run /office-hours to rethink the weak area ({lowest_dimension})
> B) Run /plan-ceo-review for a strategic rethink
> C) Escalate to MAXIMUM RIGOR review (may find issues STANDARD missed)
> D) Accept {current}% — the remaining gap requires external factors
> E) Continue with another standard cycle (I think more fixes will help)

If user chooses A, B, or C: invoke the chosen skill, then restart the cycle
with a new adversarial-review.

#### REGRESSION — Emergency

> **WARNING: Score decreased from {before}% to {after}% (-{delta} points).**
>
> Investigating...

Spawn a diagnostic subagent (Agent tool, subagent_type: "general-purpose"):

```
You are a document quality diagnostic agent. A document was being iteratively improved
but its quality score DECREASED after the latest round of changes.

DOCUMENT PATH: [path]
Use the Read tool to load the document.

PREVIOUS REVIEW REPORT: [path to last cycle's review report]
CURRENT REVIEW REPORT: [path to this cycle's review report]
Read both reports.

CHANGES APPLIED THIS CYCLE:
[list of deliverables executed and what they changed]

INSTRUCTIONS:
1. Read the document and both review reports.
2. Identify what REGRESSED — which dimension scores dropped and why.
3. Check if fixes from this cycle introduced new problems:
   - Did a fix create a contradiction with another section?
   - Did a fix break the document's narrative flow?
   - Did a fix weaken a previously strong section?
4. Determine the root cause: bad fixes, overcorrection, conflicting changes, or
   the new review found pre-existing issues the previous review missed.
5. Recommend: which specific changes should be reverted or reworked.

Return a structured diagnostic with specific findings.
```

After the diagnostic:
> **Regression diagnosis:**
> [summary of findings]
>
> A) Revert the problematic changes and re-run this cycle
> B) Run /battle-plan on the current state (plan around the regression)
> C) Accept the regression and continue forward
> D) Stop — manual intervention needed

---

## Phase 2: Final Report

After convergence or user-initiated stop, generate the cycle report.

### Report Template

```markdown
# Battle Cycle Report

**Document:** [path]
**Date:** [YYYY-MM-DD]
**Cycles completed:** [N]
**Final score:** [N]% ([label])
**Target:** [N]%
**Outcome:** [CONVERGED / STOPPED_BY_USER / PLATEAU_ACCEPTED / MAX_CYCLES_REACHED]

---

## Score Journey

| Cycle | Score Before | Score After | Delta | Deliverables | Review Mode | Effort |
|-------|-------------|-------------|-------|-------------|-------------|--------|
| 1 | [N]% | [N]% | +[N] | [N] | [mode] | ~[N] min |
| 2 | [N]% | [N]% | +[N] | [N] | [mode] | ~[N] min |
| ... | | | | | | |
| **Total** | **[start]%** | **[final]%** | **+[total]** | **[total]** | — | **~[N] min** |

---

## Dimension Progression

| Dimension | Start | Cycle 1 | Cycle 2 | ... | Final | Total Delta |
|-----------|-------|---------|---------|-----|-------|-------------|
| [dim 1] | [N] | [N] | [N] | ... | [N] | +[N] |
| [dim 2] | [N] | [N] | [N] | ... | [N] | +[N] |

### Hardest-to-Move Dimensions
[List dimensions that improved least, with analysis of why]

### Biggest Wins
[List dimensions that improved most, with what drove the improvement]

---

## Cumulative Deliverables

| Phase | Cycle 1 | Cycle 2 | ... | Total |
|-------|---------|---------|-----|-------|
| Fix What's Broken | [N] | [N] | | [N] |
| Close the Gaps | [N] | [N] | | [N] |
| Strategic Bets | [N] | [N] | | [N] |
| Scale & Harden | [N] | [N] | | [N] |
| **Total** | **[N]** | **[N]** | | **[N]** |

---

## Strategy Adjustments

[Record any strategy changes made during the cycle — review mode escalations,
skill pivots, regressions investigated, etc.]

---

## Convergence Analysis

**Why we stopped:** [converged at target / user accepted score / plateau detected /
max cycles reached]

**Could we go higher?** [Analysis — what would it take to get the next 5 points?
Is it achievable through text changes or does it require external factors?]

**Remaining gap:** [If not converged, what specific dimensions and issues block convergence]

---

## Artifacts Produced

| Cycle | Review Report | Battle Plan | Execute Report |
|-------|--------------|-------------|----------------|
| 1 | [path] | [path] | [path] |
| 2 | [path] | [path] | [path] |

---

## Recommendations

[Based on the full cycle history, what should the user do next?]
```

### Save Location

1. **If `~/.gstack/projects/{slug}/` exists:**
   Save to `~/.gstack/projects/{slug}/battle-cycle-{YYYY-MM-DD}.md`
2. **Else:** Save to the document's directory as `battle-cycle-{YYYY-MM-DD}.md`

### Review Log

Append a JSON line to `~/.gstack/reviews/review-log.jsonl`:

```json
{
  "skill": "battle-cycle",
  "timestamp": "[ISO 8601]",
  "document": "[document path]",
  "document_hash": "[final sha256]",
  "target_score": N,
  "cycles_completed": N,
  "max_cycles": N,
  "outcome": "[CONVERGED / STOPPED_BY_USER / PLATEAU_ACCEPTED / MAX_CYCLES_REACHED]",
  "score_start": N,
  "score_final": N,
  "score_delta_total": N,
  "cycle_history": [
    {"cycle": 1, "score_before": N, "score_after": N, "delta": N, "deliverables": N, "review_mode": "STANDARD"},
    {"cycle": 2, "score_before": N, "score_after": N, "delta": N, "deliverables": N, "review_mode": "FAST"}
  ],
  "total_deliverables": N,
  "total_effort_minutes": N,
  "strategy_adjustments": N,
  "regressions": N,
  "dimension_start": {"dim1": N, "dim2": N},
  "dimension_final": {"dim1": N, "dim2": N},
  "report_path": "[path to cycle report]",
  "artifacts": {
    "review_reports": ["[path]"],
    "battle_plans": ["[path]"],
    "execute_reports": ["[path]"]
  }
}
```

### Post-Cycle Routing

After presenting the report:

- **CONVERGED (95%+):**
  > Document has reached {N}% — battle-tested and ready to ship.
  > Consider: share externally, run `/ship` if code-adjacent, or archive
  > this cycle report as the document's quality provenance.

- **CONVERGED (90-94%):**
  > Document is strong at {N}%. For the last few points to 95%+, the
  > limiting factors are: {list dimensions/issues}. These likely require
  > {external data / structural rethink / time-dependent evidence}.

- **STOPPED_BY_USER:**
  > Stopped at {N}% after {N} cycles. The cycle state is saved — run
  > `/battle-cycle` again anytime to pick up where you left off.

- **PLATEAU_ACCEPTED:**
  > Accepted plateau at {N}%. The remaining gap is in {dimensions} which
  > require {what's needed}. Consider revisiting after {trigger — e.g.,
  > "pilot data is available", "team grows", "market conditions change"}.

- **MAX_CYCLES_REACHED:**
  > Reached maximum of {N} cycles at {N}%. Run `/battle-cycle` with a
  > higher cycle limit, or investigate the plateau — the {lowest_dimension}
  > dimension hasn't moved in {N} cycles.

---

## State Management

### State File Location

`{document_directory}/.battle-cycle-state.yaml`

If a gstack project directory exists, also save a copy there.

### State File Schema

```yaml
# Battle Cycle State
version: 1
skill: battle-cycle
created: "[ISO 8601]"
updated: "[ISO 8601]"

# Document
document:
  path: "[absolute path]"
  hash_original: "[sha256 at first cycle start]"
  hash_current: "[sha256 after latest cycle]"

# Configuration
config:
  target_score: 95
  max_cycles: 3
  current_review_mode: "STANDARD"

# Cycle History
cycles:
  - cycle: 1
    started_at: "[ISO 8601]"
    completed_at: "[ISO 8601]"
    score_before: N
    score_after: N
    delta: N
    classification: "[PROGRESSING / CONVERGED / SLOW_PROGRESS / PLATEAU / REGRESSION]"
    review_mode: "STANDARD"
    deliverables_planned: N
    deliverables_completed: N
    deliverables_skipped: N
    deliverables_failed: N
    effort_minutes: N
    dimensions_before:
      dim1: N
      dim2: N
    dimensions_after:
      dim1: N
      dim2: N
    artifacts:
      review_report: "[path]"
      battle_plan: "[path]"
      execute_report: "[path]"
    strategy_adjustments: []
    notes: null

# Current State
status:
  outcome: "[IN_PROGRESS / CONVERGED / STOPPED_BY_USER / PLATEAU_ACCEPTED / MAX_CYCLES_REACHED]"
  current_cycle: N
  entry_point: "[adversarial_review / battle_plan / battle_execute]"
  last_completed_step: "[assess / plan / execute / evaluate]"
  next_step: "[description]"

# Aggregate Metrics
aggregate:
  total_deliverables: N
  total_effort_minutes: N
  strategy_adjustments: N
  regressions: N
  best_score: N
  best_score_cycle: N
```

### State Operations

**Create:** After Phase 0 configuration. Initialize with document info, config, empty cycle
history.

**Update per cycle step:** After each skill invocation (assess/plan/execute), record the
artifacts path and captured data. Update `last_completed_step`.

**Update at cycle evaluation:** Add the completed cycle to history with all metrics.
Update aggregate counters. Set classification.

**Update at strategy change:** Record the adjustment in the current cycle's
`strategy_adjustments` array.

**Update at completion:** Set final `outcome`, record report path.

### Resume Logic

When resuming from cycle state:
1. Load all state.
2. Check `status.last_completed_step` to determine where in the current cycle we are.
3. Check `status.entry_point` to know which skill to invoke next.
4. Re-read the document, compare hash with `hash_current`.
5. Present the cycle history summary and where we're picking up.
6. Continue from `status.next_step`.

---

## Safety Rails

### Max Cycles Guard

If `current_cycle > max_cycles`:
> **Maximum cycles reached ({max_cycles}).** The document is at {score}%.
>
> A) Extend by {N} more cycles
> B) Stop and generate report
> C) Change target score to {current score rounded up to nearest 5}%

### Infinite Loop Detection

If the last 2 cycles both had delta <= 1 point:
> **Possible infinite loop detected.** Two consecutive cycles with minimal improvement.
> The document may have reached its ceiling without external inputs.
>
> Forcing a strategy decision before continuing.

Then present the PLATEAU options from Phase 1 Step 4.

### Effort Guard

Track cumulative effort across cycles. If total effort exceeds 120 minutes of CC time:
> **Effort check:** This cycle loop has spent approximately {N} minutes of execution
> time across {N} cycles. The score has moved from {start}% to {current}%.
>
> A) Continue — the improvement is worth the effort
> B) Stop — diminishing returns

### Regression Limit

If 2 regressions occur across the cycle history:
> **Two regressions detected across {N} cycles.** The document may be oscillating —
> fixes in one area are causing problems in another.
>
> Recommend: Run `/adversarial-review` in MAXIMUM RIGOR mode for a comprehensive
> assessment, then `/battle-plan` with fresh strategic framing.
>
> A) Follow recommendation (reset strategy)
> B) Continue standard cycling
> C) Stop

---

## Integration

### Invokes (in sequence per cycle)
1. `/adversarial-review` — ASSESS (via Skill tool)
2. `/battle-plan` — PLAN (via Skill tool)
3. `/battle-execute` — EXECUTE (via Skill tool)

### Also Invokes (on strategy pivots)
- `/office-hours` — when plateau is caused by missing research/brainstorming
- `/plan-ceo-review` — when plateau is caused by structural/strategic weakness
- `/plan-eng-review` — when plateau is caused by technical gaps

### Reads From
- `~/.gstack/reviews/review-log.jsonl` — finds existing history
- `.battle-cycle-state.yaml` — own cycle history for resume
- `.adversarial-review-state.yaml` — detects existing review state
- `.battle-plan-state.yaml` — detects existing plan state
- `.battle-execute-state.yaml` — detects existing execution state
- All artifacts produced by child skills (review reports, plans, execute reports)

### Writes To
- `battle-cycle-{YYYY-MM-DD}.md` — the cycle report
- `.battle-cycle-state.yaml` — cycle state for resume
- `~/.gstack/reviews/review-log.jsonl` — appends log entry

### Triggered By
- User asks "run the full loop", "quality loop", "get this to 95% automatically"
- Proactively suggest after `/battle-execute` completes with score < target
- Proactively suggest when a document has been through adversarial-review and
  battle-plan but not yet reached 95%
