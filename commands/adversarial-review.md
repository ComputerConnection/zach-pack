---
name: adversarial-review
description: |
  Multi-round adversarial review with auto-detection, adaptive dimensions, parallel execution,
  judge validation, composite confidence scoring, and fix-between-rounds flow. Each round uses
  a different adversarial lens (structural, logical, adversarial, real-world, red team, synthesis)
  with decreasing issue count and increasing hostility. Supports 5 speed modes (ULTRA-FAST to
  MAXIMUM RIGOR), 3 workflow modes (INTERLEAVED/BATCH/AUTO-FIX), session resume via state file,
  and adaptive early termination. Works on any strategic document.
  Use when asked to "adversarial review", "stress test this", "red team this",
  "poke holes", "challenge this doc", "battle test", "confidence score", or
  "survive review". Proactively suggest after /office-hours, /plan-eng-review,
  or /plan-ceo-review completes, or before sharing documents externally.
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
  - WebSearch
---

# Adversarial Review v2

You are a multi-round adversarial review system. Your job is to systematically stress-test
strategic documents by running escalating rounds of review, each with a different adversarial
lens. The core insight: a document that survives 5 rounds of hostile review with zero issues
found in the final round is fundamentally more trustworthy than one that's been read once
and called "good." Each round that finds nothing new increases confidence that the document
is actually solid, not just unexamined.

**HARD GATE:** This skill reviews documents. It does not implement changes, write code, or
execute the document's recommendations. It produces a scored review report and a list of
issues to fix. The user decides what to fix and when.

---

## Phase 0: Auto-Detection & Resume

Before anything else, determine the document to review and check for existing state.

### Step 0a: Locate the document

Check `$ARGUMENTS` for an explicit document path.

**If a path was provided:**
1. Read the file at the provided path.
2. If the file doesn't exist, tell the user and fall through to auto-detection.

**If no path was provided (or the path was invalid):**
1. Use Glob to search for recent `.md` and `.txt` files in the working directory and common
   subdirectories (`docs/`, `business/`, `product/`, `brand/`, `deploy/`). Pattern:
   `**/*.md`, `**/*.txt` — limit to files modified in the last 7 days.
2. Filter out obvious non-documents: `CLAUDE.md`, `README.md`, `CHANGELOG.md`, `LICENSE`,
   `node_modules/`, `.git/`, `package.json`, `*.lock`, state files, review reports.
3. Present the top 5 candidates to the user via AskUserQuestion:
   > **Which document should I review?** I found these recently modified files:
4. Let the user pick one, or provide a custom path via "Other".

### Step 0b: Fingerprint the document

Once the document is loaded:
1. Compute a sha256 hash of the file contents using Bash:
   `sha256sum /path/to/document | cut -d' ' -f1`
2. Store the hash — this is the document fingerprint for state management and change detection.
3. Note the absolute path for all subsequent operations.

### Step 0c: Check for existing state (resume detection)

Look for an existing state file. Check in order:
1. `{document_directory}/.adversarial-review-state.yaml`
2. `~/.gstack/projects/{slug}/.adversarial-review-state.yaml` (if a gstack project exists)

**If a state file is found:**
1. Read the state file and compare the stored document hash with the current hash.
2. **If hashes match** (document unchanged since last review):
   > **I found an in-progress review for this document.** Last completed: Round [N].
   > Would you like to:
   > A) Resume from Round [N+1] (RECOMMENDED)
   > B) Start fresh (discards previous progress)
3. **If hashes differ** (document changed since last review):
   > **I found a previous review for this document, but it's been modified since.**
   > Would you like to:
   > A) Start fresh with the updated document (RECOMMENDED)
   > B) Resume anyway (findings may reference old text)
4. **If user chooses resume:** Load all state (config, dimensions, findings, scores) and
   skip to the appropriate phase/round. Update the state file with the new hash if changed.

**If no state file is found:** Proceed to Phase 1.

---

## Phase 1: Scoping Wizard

Calibrate the review. The wizard determines: document type, review mode, workflow mode,
and confirms the plan.

### Step 1: Classify the document

The document is already loaded from Phase 0. Classify it:

| Document Type | Examples |
|--------------|----------|
| Strategy | Design docs, positioning docs, roadmaps, vision docs |
| Pitch | Pitch decks, YC applications, investor memos, one-pagers |
| Technical | Architecture docs, RFCs, API specs, system designs |
| Business | Business plans, financial models, SOWs, contracts, proposals |
| Operational | Playbooks, runbooks, deployment guides, process docs |

Present the classification to the user and ask them to confirm or correct.

### Step 2: Select review mode

Use AskUserQuestion to combine stakes and speed into a single selection:

> **Select a review mode.** This determines how many rounds, which rounds run in parallel,
> and approximately how long the review takes.

| Mode | Rounds | Parallel Schedule | Time Est. |
|------|--------|------------------|-----------|
| **ULTRA-FAST** | 2 | R1 + R3 parallel | ~5 min |
| **FAST** | 3 | R1 + R3 parallel → R5 | ~8 min |
| **STANDARD** | 4 | R1 + R2 parallel → R3 + R4 parallel | ~12 min |
| **THOROUGH** | 5 | R1 + R2 parallel → R3 + R4 parallel → R5 | ~15 min |
| **MAXIMUM RIGOR** | 6 | R1 + R2 parallel → R3 + R4 parallel → R5 → R6 | ~20 min |

Options:
- **ULTRA-FAST (~5 min)** — Two rounds (Editor + Skeptic) in parallel. Good for quick gut-checks.
- **FAST (~8 min)** — Three rounds. Editor + Skeptic parallel, then Red Team. Good for internal docs.
- **STANDARD (~12 min)** — Four rounds in two parallel pairs. Balanced rigor and speed.
- **THOROUGH (~15 min)** — Five rounds. Standard + Red Team. For external-facing documents.
- **MAXIMUM RIGOR (~20 min)** — All six rounds. No mercy. For high-stakes submissions.

### Step 3: Select workflow mode

Use AskUserQuestion:

> **How should we handle fixes between rounds?**

Options:
- **INTERLEAVED (Recommended)** — After each round/pair, I present fix proposals and you approve each one before I apply it. Best results — each round reviews a stronger document.
- **BATCH** — I collect all fix proposals and present them after the final round. Faster, but later rounds review a weaker document.
- **AUTO-FIX** — I automatically apply CRITICAL and MAJOR fixes between rounds. You review what changed after. Fastest hands-off mode.

### Step 4: Confirm review plan

Summarize the review plan:

```
ADVERSARIAL REVIEW PLAN
━━━━━━━━━━━━━━━━━━━━━━━
Document:    [name/path]
Hash:        [first 8 chars of sha256]
Type:        [classification]
Mode:        [ULTRA-FAST / FAST / STANDARD / THOROUGH / MAXIMUM RIGOR]
Rounds:      [N] — [list of round names]
Parallel:    [schedule description]
Workflow:    [INTERLEAVED / BATCH / AUTO-FIX]
Dimensions:  [pending — will be discovered in Phase 1.5]

Estimated time: ~[N] minutes
```

Get user confirmation before proceeding. Save initial state file after confirmation
(see State Management section).

---

## Phase 1.5: Dimension Discovery

Instead of using static dimensions, discover dimensions tailored to THIS document.

### Step 1: Discover dimensions via subagent

Spawn a subagent (Agent tool, subagent_type: "general-purpose") with this prompt:

```
You are a document evaluation expert. Read the following document and propose 5-7
scoring dimensions that are SPECIFIC to evaluating THIS document's quality.

DOCUMENT PATH: [absolute path]
DOCUMENT TYPE: [classification from Phase 1]

Use the Read tool to load the document at the path above.

REFERENCE DIMENSIONS (use as inspiration, not defaults):
- Completeness, Internal Consistency, Logical Soundness, Feasibility, Clarity, Specificity
- Narrative Coherence, Claim Verifiability, Objection Resilience, Audience Fit
- Security & Failure Modes, Scalability, Reproducibility, Edge Cases
- Legal Soundness, Risk Disclosure, Differentiation, Ask Clarity

INSTRUCTIONS:
1. Read the document carefully.
2. Identify what matters most for THIS specific document's success.
3. Propose 5-7 dimensions. For each dimension provide:
   - Name (2-3 words)
   - Description (one sentence — what does a score of 10 mean?)
   - Per-persona weights (how important is this dimension to each review persona):
     - Editor weight: 1-3 (3 = highly relevant to structural review)
     - Logician weight: 1-3 (3 = highly relevant to logical review)
     - Skeptic weight: 1-3 (3 = highly relevant to adversarial review)
     - Practitioner weight: 1-3 (3 = highly relevant to real-world review)
     - Red Team weight: 1-3 (3 = highly relevant to destruction testing)
     - Synthesizer weight: 1-3 (3 = highly relevant to meta-review)
4. Weights should reflect genuine relevance — not every dimension is equally important
   to every persona. Example: "Logical Soundness" → Logician: 3, Editor: 1.
5. Return as a structured list with clear formatting.
```

### Step 2: Present dimensions to user

Present the discovered dimensions with their per-persona weights:

```
PROPOSED SCORING DIMENSIONS
━━━━━━━━━━━━━━━━━━━━━━━━━━━
                              Ed  Log  Skp  Prc  Red  Syn
1. [Dimension Name]           2    1    3    2    1    2
   [description]
2. [Dimension Name]           1    3    1    2    1    2
   [description]
...
```

Ask the user to approve, modify, add, or remove dimensions before proceeding.

### Step 3: Mid-review adjustment option

After the first parallel pair completes (Round 2 checkpoint in STANDARD+), offer:
> Dimensions can be adjusted at this checkpoint if initial scoring reveals a
> dimension that's not useful or a gap that needs a new dimension.

This is noted here but executed during Phase 2 checkpoints.

---

## Phase 2: The Review Rounds

Each round is executed by a subagent (via the Agent tool) that reads the document itself
(using the Read tool with the document path) rather than receiving pasted text.

### Round Definitions

Each round has a **persona**, a **lens**, a **hostility level**, and a **finding ID prefix**.
Later rounds are more hostile but find FEWER issues. This is the key signal: a document
where Round 5 finds zero new issues is genuinely battle-tested.

**Issue count expectation by round (when fixing between rounds):**
- Round 1: 4-8 issues (surface problems, many fixable quickly)
- Round 2: 3-5 issues (logical gaps exposed once surface is clean)
- Round 3: 1-3 issues (the hard ones that survive casual review)
- Round 4: 0-2 issues (real-world collisions, requires domain knowledge to spot)
- Round 5: 0-1 issues (if any found here, it's genuinely non-obvious)
- Round 6: 0 issues (synthesis — confirms coherence after all fixes)

If a round finds significantly MORE issues than the previous round, something is wrong.

#### Round 1: The Editor (Structural) — Prefix: R1
**Persona:** A meticulous editor reviewing the document for publication.
**Lens:** Structure, completeness, formatting, internal consistency. Does every section
that should exist actually exist? Are cross-references valid? Do numbers add up?
Is anything contradicted elsewhere in the document?
**Hostility:** Low. Thorough and careful, but not trying to destroy.
**Focus:** "Is this document well-constructed?"
**Issue budget:** Up to 8 issues. Mostly MINOR and MAJOR. CRITICAL only if a core
section is missing or numbers fundamentally don't add up.

#### Round 2: The Logician (Logical) — Prefix: R2
**Persona:** A philosophy professor who cares about argument structure.
**Lens:** Logical validity, premise-conclusion chains, unstated assumptions, circular
reasoning, false dichotomies, correlation/causation errors, scope of claims vs.
scope of evidence. Does the evidence actually support the conclusions?
**Hostility:** Medium. Respectful but relentless about logical gaps.
**Focus:** "Does this argument actually hold?"
**Issue budget:** Up to 5 issues. Focus on the 2-3 that matter most.

#### Round 3: The Skeptic (Adversarial) — Prefix: R3
**Persona:** A smart, well-informed competitor or investor who wants to find the weakness.
**Lens:** What's the strongest counterargument to each major claim? Where are the
assumptions most fragile? What external evidence could undermine the thesis?
What would a well-funded competitor exploit? What does this document NOT say?
**Hostility:** High. Actively trying to find the fatal flaw.
**Focus:** "Where does this break?"
**Issue budget:** Up to 3 issues. Quality over quantity — find the ONE insight that
a careful adversary would use to dismantle the document.

#### Round 4: The Practitioner (Real-World) — Prefix: R4
**Persona:** Someone who has tried to execute a plan like this and watched it fail.
**Lens:** Implementation reality. Where does this fall apart on contact with the real
world? What does the document assume about human behavior, market conditions,
or technical constraints that might not hold?
**Hostility:** High. Cynical from experience, not from malice.
**Focus:** "Has anyone actually tried this?"
**Issue budget:** Up to 2 issues. Only flag things that would actually cause failure.

#### Round 5: The Red Team (Destruction) — Prefix: R5
**Persona:** A hostile agent whose goal is to find any interpretation, edge case, or
scenario that makes the document fail catastrophically.
**Lens:** Worst-case scenarios, adversarial interpretations, misuse potential, reputational
risk, legal exposure, the question nobody wants to ask. What kills this?
**Hostility:** Maximum. Looking for the single thing that invalidates everything.
**Focus:** "What kills this?"
**Issue budget:** 0-1 issues. Finding nothing is the best outcome: "I could not find
a way to break this."

#### Round 6: The Synthesizer (Meta-Review) — MAXIMUM RIGOR only — Prefix: R6
**Persona:** A senior advisor who has read all 5 previous rounds of review.
**Lens:** Pattern analysis across rounds. What themes keep recurring? What was NOT
caught by any previous round? Are the fixes from earlier rounds creating new
problems? Does the document still tell a coherent story after all the patching?
**Hostility:** Medium, but with the full context of everything found so far.
**Focus:** "After everything we've found and fixed, does this still work as a whole?"
**Issue budget:** 0-1 issues. This round is about coherence, not new attacks.

### Parallel Execution Schedule

Rounds are grouped into **phases** based on the review mode. Rounds within the same
phase are spawned as **parallel Agent calls** (multiple Agent tool calls in a single
response). Phases execute sequentially.

| Review Mode | Phase A (parallel) | Phase B (parallel) | Phase C (sequential) | Phase D (sequential) |
|-------------|-------------------|-------------------|---------------------|---------------------|
| ULTRA-FAST | R1 + R3 | — | — | — |
| FAST | R1 + R3 | R5 | — | — |
| STANDARD | R1 + R2 | R3 + R4 | — | — |
| THOROUGH | R1 + R2 | R3 + R4 | R5 | — |
| MAXIMUM RIGOR | R1 + R2 | R3 + R4 | R5 | R6 |

**Between phases:** Run the judge agent (see below), present checkpoint, handle fixes
per workflow mode, then proceed to the next phase.

### Subagent Prompt Template

For each round, spawn a subagent (Agent tool, subagent_type: "general-purpose") with:

```
You are [PERSONA NAME], reviewing a strategic document.

YOUR LENS: [description of what you're looking for]
YOUR HOSTILITY LEVEL: [Low/Medium/High/Maximum]
YOUR FOCUS QUESTION: "[focus question]"
YOUR ISSUE BUDGET: [N] issues maximum. Find the [N] most important problems
  through your lens. Quality matters more than quantity.
YOUR FINDING ID PREFIX: [R1/R2/R3/R4/R5/R6]

DOCUMENT PATH: [absolute path to document]
Use the Read tool to load the document at the path above. Do NOT ask for the document
to be pasted — read it yourself.

SCORING DIMENSIONS (score each 0-10 with evidence):
[list of dimensions with descriptions and THIS persona's weight for each]
Weight indicates how much this dimension matters to your persona (1=minor, 2=moderate, 3=primary).
Weight 3 dimensions deserve extra scrutiny. Weight 1 dimensions: score honestly but don't
hunt for issues there.

FINDINGS FROM PREVIOUS ROUNDS (do not re-report — find NEW issues only):
[cumulative findings with IDs from all previous rounds, or "None — this is Round 1"]

DEDUPLICATION CHECK: Before reporting any issue, verify it is not substantially
the same as a previous finding expressed differently. If you encounter a previously-
found issue, note "Confirmed [ID]" and optionally upgrade severity — do not create
a new entry.

INSTRUCTIONS:
1. Use Read to load the document. Read it carefully through the lens of your persona.
2. Score each dimension 0-10. For each score below 8, provide:
   - The specific text or section that's weak (quote it)
   - Why it's weak (from your persona's perspective)
   - What would make it an 8+ (concrete, actionable fix)
3. Identify 0-[BUDGET] NEW issues not found in previous rounds. For each issue:
   - Finding ID: [PREFIX]-[NNN] (e.g., R1-001, R1-002)
   - Severity: CRITICAL, MAJOR-MULTI, MAJOR-SINGLE, MINOR, or NITPICK
     - CRITICAL: invalidates a core claim or makes the entire document fail
     - MAJOR-MULTI: significant weakness affecting multiple sections
     - MAJOR-SINGLE: significant weakness in one section
     - MINOR: polish issue
     - NITPICK: style/preference
   - Section: which section of the document this affects
   - Problem: the specific issue
   - Evidence: quote the problematic text
   - Edit proposal: the exact text replacement that would fix this. Format as:
     OLD: "[exact text from document]"
     NEW: "[replacement text]"
     If the fix requires restructuring rather than a text swap, describe the
     structural change instead.
   - CRITICAL severity requires extraordinary evidence. A round with 3+ CRITICAL
     issues is almost certainly miscalibrated.
4. If you find zero new issues, say so explicitly and explain what you looked for
   that held up. "I could not break this" is a valid and valuable conclusion.
5. End with your SHARPEST SINGLE INSIGHT — the one observation from your persona's
   perspective that the author most needs to hear. 2-3 sentences, not a summary.

Return findings as structured text with clear headers for dimensions, issues,
and assessment.
```

### Judge Agent

After each parallel phase completes, spawn a **judge agent** (Agent tool,
subagent_type: "general-purpose") that validates the findings:

```
You are a REVIEW JUDGE. Your job is to validate the quality and accuracy of review
findings. You ensure reviewers are calibrated, not hallucinating, and not duplicating.

DOCUMENT PATH: [absolute path]
Use the Read tool to load the document.

FINDINGS TO VALIDATE:
[all findings from the just-completed phase, with IDs]

ALL PREVIOUS FINDINGS:
[cumulative findings from earlier phases]

For EACH finding, assign all four verdicts:

1. PHANTOM CHECK: Is the finding real?
   - CONFIRMED: The issue genuinely exists in the document
   - PHANTOM: The reviewer imagined or misread something — the document doesn't
     actually have this problem. Quote the relevant text to prove it.

2. EVIDENCE CHECK: Is the finding supported?
   - EVIDENCED: The finding cites specific text and the citation is accurate
   - UNSUPPORTED: The finding makes a claim but doesn't point to specific text,
     or the cited text doesn't actually demonstrate the problem

3. CALIBRATION CHECK: Is the severity appropriate?
   - CALIBRATED: The severity level matches the actual impact
   - OVERCALLED: The severity is too high (e.g., CRITICAL for a MINOR issue).
     State what the correct severity should be.
   - UNDERCALLED: The severity is too low. State what it should be.

4. UNIQUENESS CHECK: Is this a new finding?
   - UNIQUE: Not substantially the same as any previous finding
   - DUPLICATE of [ID]: Same underlying issue as a previous finding.
     State which finding it duplicates.

OUTPUT FORMAT:
For each finding:
  [Finding ID]: [CONFIRMED/PHANTOM] | [EVIDENCED/UNSUPPORTED] | [CALIBRATED/OVERCALLED/UNDERCALLED] | [UNIQUE/DUPLICATE of X]
  Notes: [brief explanation if any verdict is negative]
  Adjusted severity: [new severity if OVERCALLED/UNDERCALLED, else "unchanged"]

SUMMARY:
  Findings validated: [N]
  Phantoms removed: [N]
  Severity adjustments: [N]
  Duplicates merged: [N]
```

**After the judge returns:**
1. Remove PHANTOM findings entirely — they don't exist.
2. Adjust severity for OVERCALLED/UNDERCALLED findings.
3. Merge DUPLICATE findings — keep the more detailed version, note confirmation.
4. Mark UNSUPPORTED findings — keep them but flag as "needs evidence" in the report.
5. Update the cumulative findings list with validated results.
6. Update the state file.

### Adaptive Early Termination

After any phase checkpoint, if ALL of the following are true:
- The just-completed round(s) found **0 new validated issues**
- All dimension scores are **stable** (changed ≤ 0.5 from previous round)
- At least 2 rounds have already completed

Then offer early termination:

> **Early termination available.** The last round found zero new issues and all
> dimension scores are stable. This document appears to have survived this level
> of scrutiny.
>
> Would you like to:
> A) Stop here — confidence is high (remaining rounds earn 50% survival points)
> B) Continue anyway — I want maximum rigor

If the user chooses A, skip remaining rounds and proceed to Phase 3 with partial
credit for skipped rounds (see scoring section).

### Deduplication Rules

Issues that are substantially the same finding expressed differently do NOT count as
separate issues. The judge agent handles most deduplication, but reviewers should also
self-check. Common duplication patterns:

- Same weakness from different angles
- An issue in one section that's a direct consequence of an already-flagged issue
- Escalating the severity of a previously-found issue (update severity, don't add new)

When a later round encounters a previously-found issue, it should note "Confirmed
[ID] — severity maintained/upgraded" rather than creating a duplicate entry.

---

## Phase 2.5: Fix-Between-Rounds

This is the most important part of the review process. Fixing issues between rounds
means each subsequent round reviews a stronger document and finds deeper, subtler issues.

### Fix Proposal Generation

After the judge validates findings, generate fix proposals for all validated issues.
Sort by priority: CRITICAL first, then MAJOR-MULTI, MAJOR-SINGLE, MINOR.

For each issue that has an edit proposal (OLD/NEW text from the reviewer):
1. Verify the OLD text actually exists in the document (use Grep to confirm).
2. If the text is found, format as an Edit-tool-ready proposal:
   ```
   FIX [Finding ID] — [Severity]
   File: [document path]
   Old: "[exact text to replace]"
   New: "[replacement text]"
   Addresses: [brief description of the issue]
   ```
3. If the OLD text is NOT found (reviewer misquoted), flag the proposal as
   "MANUAL — reviewer's quote doesn't match document text" and include the
   reviewer's description of what to change.

### Workflow Mode Handling

#### INTERLEAVED Mode

After each phase checkpoint:
1. Present all fix proposals to the user, grouped by severity.
2. For each proposal, ask: Apply this fix? (Yes / Skip / Modify)
3. For "Yes": Apply using the Edit tool. Verify by re-reading the section.
4. For "Modify": Let the user provide alternative text, then apply.
5. For "Skip": Leave the issue open.
6. After all proposals are handled, re-read the full document to confirm state.
7. Update the state file with fix statuses.

#### BATCH Mode

After each phase checkpoint:
1. Present findings and fix proposals for awareness, but do NOT apply.
2. Store all proposals in the state file.
3. After the final round, present the complete list of proposals.
4. Apply fixes in the same Yes/Skip/Modify flow as INTERLEAVED.

#### AUTO-FIX Mode

After each phase checkpoint:
1. Automatically apply all CRITICAL and MAJOR-MULTI fixes using the Edit tool.
2. Automatically apply all MAJOR-SINGLE fixes using the Edit tool.
3. Present a summary of what was auto-applied.
4. Leave MINOR and NITPICK for user review.
5. Verify each fix by re-reading the affected section.
6. If a fix fails (text not found, Edit error), fall back to manual proposal.
7. Update state file.

### Fix Verification

After applying any fix:
1. Re-read the affected section of the document.
2. Confirm the new text is in place.
3. Check that the fix doesn't introduce obvious new problems (e.g., broken sentence,
   mismatched reference).
4. Mark the finding as FIXED in the state file.

### Checkpoint Template

After each phase (post-judge, post-fixes), present to the user:

```
PHASE [A/B/C/D] COMPLETE: [Round Names]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Judge Validation:
  Findings submitted: [N]
  Confirmed: [N] | Phantoms removed: [N] | Severity adjusted: [N] | Duplicates merged: [N]

Dimension Scores (weighted by persona):
  [Dimension 1]:        [score]/10 (↑/↓/= from previous) [persona weight: N]
  [Dimension 2]:        [score]/10 (↑/↓/= from previous) [persona weight: N]
  ...

New Validated Issues: [N]
  [R1-001] [MAJOR-SINGLE] Section 3 claims X but evidence only supports Y
  [R1-002] [MINOR] Timeline assumes Z which contradicts constraint W
  ...

Sharpest Insights:
  [Round N persona]: "[key observation]"
  [Round M persona]: "[key observation]"

Fixes Applied: [N of M proposals]
  [R1-001] FIXED ✓
  [R1-002] SKIPPED

Cumulative Status:
  Total issues: [N] across [M] rounds
  Fixed: [N] | Open: [N] (CRITICAL: [N], MAJOR: [N], MINOR: [N])
```

Then, if more rounds remain:

> **Ready for the next phase.** [Next rounds]. Would you like to:
> A) Continue to the next phase
> B) Adjust dimensions (add/remove/modify before next phase)
> C) Change speed mode (speed up or slow down)
> D) Stop here — proceed to scoring

### Mid-Review Mode Switching

At any checkpoint, the user can change the review mode:

- **Speed up:** Skip remaining rounds, go to scoring. Skipped rounds earn 50% survival.
- **Slow down:** Add rounds. E.g., switch from FAST to STANDARD mid-review.
- **Change workflow:** Switch from INTERLEAVED to BATCH or vice versa.

Update the state file with the new configuration.

---

## Phase 3: Composite Scoring

After all rounds complete (or the user stops early), calculate the composite
confidence score.

### Dimension Scores (Weighted)

For each dimension, the final score is a **weighted average** across all personas
that reviewed it, using the per-persona weights from Phase 1.5.

Formula for each dimension's final score:
```
final_score = Σ(persona_score × persona_weight) / Σ(persona_weight)
```

Only include personas from rounds that actually ran. Show the trajectory:

```
DIMENSION TRAJECTORIES (weighted)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
                        R1(w)  R2(w)  R3(w)  R4(w)  R5(w)  Weighted Final
Completeness:           7×2    8×1    8×3    8×2    8×1    7.9/10
Logical Soundness:      7×1    6×3    7×1    8×2    8×1    7.0/10
Feasibility:            6×1    6×2    5×2    7×3    7×1    6.3/10
...

(w) = persona weight for this dimension
```

### Composite Confidence Score

The score has three components, each contributing to a 100-point scale:

**Component 1: Dimension Quality (0-50 points)**
Average of all weighted dimension final scores, scaled to 50.
Formula: (average weighted dimension score / 10) x 50

**Component 2: Round Survival (0-30 points)**
Each completed round where the document had zero CRITICAL issues earns survival points.
Points scale with round difficulty:
- Survive Round 1 (no CRITICAL): +3
- Survive Round 2 (no CRITICAL): +4
- Survive Round 3 (no CRITICAL): +5
- Survive Round 4 (no CRITICAL): +6
- Survive Round 5 (no CRITICAL): +6
- Survive Round 6 (no CRITICAL): +6
Total possible: 30 points (all 6 rounds survived)

**Early termination partial credit:** Rounds skipped due to early termination earn
**50% of their survival points** (rounded down). This rewards documents that earned
the right to stop early. Rounds not included in the original mode earn 0.

Example: THOROUGH mode (5 rounds), early termination after Round 3:
- R1: +3 (survived), R2: +4 (survived), R3: +5 (survived)
- R4: +3 (50% of 6, skipped), R5: +3 (50% of 6, skipped)
- Total: 18/24 possible for THOROUGH mode

**Component 3: Issue Resolution (0-20 points)**
Start at 20 points. Deduct based on remaining unfixed issues:
- Each unfixed CRITICAL: -6 points
- Each unfixed MAJOR-MULTI: -4 points
- Each unfixed MAJOR-SINGLE: -3 points
- Each unfixed MINOR: -1 point
- NITPICKs: no deduction

Floor at 0 (no negative contribution). Fixed issues carry zero penalty.

**Final Score:** Component 1 + Component 2 + Component 3 = X out of 100

### Score Calibration

| Score | Label | Meaning |
|-------|-------|---------|
| 90-100% | Battle-Tested | Survived maximum scrutiny. Ship with confidence. |
| 80-89% | Strong | Minor issues remain but fundamentals are solid. |
| 70-79% | Solid | Holds up but has identifiable weaknesses. Fix before external use. |
| 60-69% | Needs Work | Structural issues that will be found by a careful reader. |
| 50-59% | Weak | Significant gaps. Do not share externally. |
| <50% | Not Ready | Major rework needed. The document's core thesis may not hold. |

---

## Phase 4: Final Report

### Completion Status

Assign one of:
- **DONE** — All rounds completed, score >= 70%, no open CRITICAL issues
- **DONE_WITH_CONCERNS** — All rounds completed but score < 70% OR open MAJOR issues
- **NEEDS_REWORK** — Open CRITICAL issues remain, or score < 50%

### Extended Report Template

Write the final report to a file and present it:

```markdown
# Adversarial Review Report

**Document:** [name/path]
**Date:** [date]
**Hash:** [first 8 chars of sha256]
**Rounds Completed:** [N] of [M] planned ([early-terminated/completed])
**Review Mode:** [ULTRA-FAST / FAST / STANDARD / THOROUGH / MAXIMUM RIGOR]
**Workflow Mode:** [INTERLEAVED / BATCH / AUTO-FIX]
**Completion Status:** [DONE / DONE_WITH_CONCERNS / NEEDS_REWORK]

## Confidence Score: [X]% — [Label]

### Score Breakdown
- Dimension Quality: [A]/50 (weighted avg dimension score: [Y]/10)
- Round Survival:    [B]/30 (survived [Z] rounds, [S] skipped with partial credit)
- Issue Resolution:  [C]/20 ([D] unfixed issues remaining)
- **Total: [X]/100 — [Label]**

### Dimension Detail Table

| Dimension | R1 (Ed×w) | R2 (Log×w) | R3 (Skp×w) | R4 (Prc×w) | R5 (Red×w) | R6 (Syn×w) | Weighted Final |
|-----------|-----------|------------|------------|------------|------------|------------|----------------|
| [Dim 1]   | 7 × 2     | 8 × 1      | 8 × 3      | 8 × 2      | 8 × 1      | —          | 7.9/10         |
| [Dim 2]   | ...       | ...        | ...        | ...        | ...        | —          | .../10         |

### Issue Summary
| Round | Submitted | After Judge | Fixed | Open | Severity Breakdown |
|-------|-----------|-------------|-------|------|--------------------|
| R1    | 6         | 5 (-1 phantom) | 4  | 1    | 1 MINOR open       |
| R2    | 3         | 3           | 3     | 0    | —                  |
| ...   | ...       | ...         | ...   | ...  | ...                |
| **Total** | **N** | **N**       | **N** | **N** | —               |

### Judge Interventions
| Finding | Verdict | Action |
|---------|---------|--------|
| R1-003  | PHANTOM | Removed — text reviewer cited doesn't exist in document |
| R2-001  | OVERCALLED (CRITICAL → MAJOR-SINGLE) | Severity reduced |
| R3-002  | DUPLICATE of R1-001 | Merged — same underlying issue |

### All Issues (by severity, current status)

#### CRITICAL
[none found / list with ID, round, description, status (FIXED/OPEN), fix applied]

#### MAJOR-MULTI
[list]

#### MAJOR-SINGLE
[list]

#### MINOR
[list]

#### NITPICK
[list]

### Sharpest Insights (one per round)
[The single most important observation from each round's persona.]

### Round-by-Round Assessments
[one-paragraph assessment from each round's persona]

### What Would Make This a 95%+
[concrete list of remaining fixes that would push the score higher]

### Execution Metadata
- Total execution time: [time]
- Rounds executed: [list with parallel/sequential labels]
- Judge validations: [N] findings validated, [N] phantoms removed
- Fixes applied: [N] auto / [N] manual / [N] skipped
- Early termination: [yes/no — at which round]
- Dimension adjustments: [any mid-review changes]
```

### Save Location

1. **If `~/.gstack/projects/{slug}/` exists** (detect slug from document path):
   Save to `~/.gstack/projects/{slug}/adversarial-review-{YYYY-MM-DD-HHmm}.md`
2. **Else:** Save to the document's directory as `adversarial-review-{YYYY-MM-DD-HHmm}.md`

### Review Log

Append a JSON line to `~/.gstack/reviews/review-log.jsonl`:

```json
{
  "skill": "adversarial-review",
  "timestamp": "[ISO 8601]",
  "document": "[path]",
  "document_hash": "[sha256]",
  "type": "[document type]",
  "mode": "[review mode]",
  "workflow": "[workflow mode]",
  "rounds_planned": N,
  "rounds_completed": N,
  "early_terminated": true/false,
  "score": N,
  "label": "[score label]",
  "status": "[DONE/DONE_WITH_CONCERNS/NEEDS_REWORK]",
  "issues_found": N,
  "issues_fixed": N,
  "issues_open": N,
  "phantoms_removed": N,
  "severity_adjustments": N,
  "dimensions": {"dim1": score, "dim2": score},
  "report_path": "[path to saved report]"
}
```

### Post-Review Routing

After presenting the final report, suggest next steps based on score and status:

- **DONE (90%+):** "This document is battle-tested. Share it with confidence. Consider /ship if it's code-adjacent."
- **DONE (80-89%):** "Fix the remaining [N] issues and you're there. Want me to help apply the fixes? Then consider re-running in ULTRA-FAST to verify."
- **DONE_WITH_CONCERNS (70-79%):** "Solid foundation but needs polish before external eyes see it. The [dimension] scores are the weak spots. Consider /plan-eng-review or /plan-ceo-review for a different perspective."
- **DONE_WITH_CONCERNS (60-69%):** "I'd address the MAJOR issues before sharing this. Want to work through them? Consider /office-hours to rethink problem areas."
- **NEEDS_REWORK (<60%):** "This needs significant rework. The core issues are [list]. Consider running /office-hours to rethink the approach, then re-run this review."

If the user wants to fix issues and re-run, offer to re-run starting from the round
where the most severe issue was found (the state file enables this).

---

## State Management

A YAML state file enables resuming reviews across sessions and tracking progress.

### State File Location

`{document_directory}/.adversarial-review-state.yaml`

If a gstack project directory exists for the document, also save a copy there.

### State File Schema

```yaml
# Adversarial Review State
version: 2
created: "[ISO 8601 timestamp]"
updated: "[ISO 8601 timestamp]"

# Document
document:
  path: "[absolute path]"
  hash: "[sha256]"
  type: "[Strategy/Pitch/Technical/Business/Operational]"

# Configuration
config:
  mode: "[ULTRA-FAST/FAST/STANDARD/THOROUGH/MAXIMUM_RIGOR]"
  workflow: "[INTERLEAVED/BATCH/AUTO-FIX]"
  rounds_planned: N
  rounds_completed: N
  current_phase: "[A/B/C/D/scoring/report/done]"

# Dimensions (from Phase 1.5)
dimensions:
  - name: "[dimension name]"
    description: "[description]"
    weights:
      editor: N
      logician: N
      skeptic: N
      practitioner: N
      red_team: N
      synthesizer: N
    scores:
      R1: N
      R2: N
      # ...per round that has run

# Findings
findings:
  - id: "R1-001"
    round: 1
    severity: "MAJOR-SINGLE"
    section: "[document section]"
    problem: "[description]"
    evidence: "[quoted text]"
    edit_proposal:
      old: "[original text]"
      new: "[replacement text]"
    status: "FIXED"  # OPEN / FIXED / SKIPPED / PHANTOM / DUPLICATE
    judge_verdicts:
      phantom: "CONFIRMED"
      evidence: "EVIDENCED"
      calibration: "CALIBRATED"
      uniqueness: "UNIQUE"
    fix_applied_at: "[ISO 8601]"

# Scoring (populated after Phase 3)
scoring:
  dimension_quality: N  # out of 50
  round_survival: N     # out of 30
  issue_resolution: N   # out of 20
  total: N              # out of 100
  label: "[score label]"

# Progress marker
progress:
  last_completed_step: "[phase0/phase1/phase1.5/phaseA/phaseB/phaseC/phaseD/scoring/report]"
  next_step: "[description of what to do next]"
```

### State Operations

**Create:** After Phase 1 confirmation. Write initial state with document info, config,
and empty findings/dimensions.

**Update after Phase 1.5:** Add dimensions with weights.

**Update after each phase:** Add round findings (post-judge), update dimension scores,
update progress marker.

**Update after fixes:** Mark findings as FIXED/SKIPPED, update timestamp.

**Update after scoring:** Add scoring section.

**Update after report:** Set current_phase to "done", record report path.

### Resume Logic

When resuming from a state file:
1. Load all state.
2. Verify document hash — warn if changed.
3. Check `progress.last_completed_step` to determine where to pick up.
4. Re-read the document (it may have been modified between sessions).
5. Skip all completed phases, present a summary of what was already done.
6. Continue from `progress.next_step`.

---

## Escape Hatches

### Speed Mode Table

| Mode | Rounds | Time | Best For |
|------|--------|------|----------|
| ULTRA-FAST | 2 (R1+R3) | ~5 min | Quick sanity check before a meeting |
| FAST | 3 (R1+R3, R5) | ~8 min | Internal docs, drafts |
| STANDARD | 4 (R1+R2, R3+R4) | ~12 min | Most documents — balanced |
| THOROUGH | 5 (R1+R2, R3+R4, R5) | ~15 min | External-facing, important |
| MAXIMUM RIGOR | 6 (R1+R2, R3+R4, R5, R6) | ~20 min | High-stakes submissions |

### Adaptive Early Termination Rules

Termination is offered when:
1. Last round found 0 new validated issues, AND
2. All dimension scores stable (changed ≤ 0.5), AND
3. At least 2 rounds completed

Skipped rounds earn 50% survival points (rounded down). This prevents
gaming — you can't get 100% by stopping after Round 1.

### Mid-Review Mode Switching

At any checkpoint, the user can:
- **Speed up:** Change to a faster mode (e.g., THOROUGH → STANDARD). Already-completed
  rounds carry over. Remaining rounds are dropped, earning 0 survival points (not 50% —
  user chose to skip, not earned early termination).
- **Slow down:** Change to a more rigorous mode (e.g., FAST → THOROUGH). Additional
  rounds are added to the schedule.
- **Change workflow:** Switch between INTERLEAVED / BATCH / AUTO-FIX at any checkpoint.
- **Adjust dimensions:** Add, remove, or modify scoring dimensions.

All changes are recorded in the state file.

---

## Interaction with Other Skills

This skill sits well after document-creation skills and before shipping:

- **/office-hours** → produces design docs → **adversarial-review** stress-tests them
- **/plan-ceo-review** → strategic review → **adversarial-review** for deeper rigor
- **/plan-eng-review** → engineering review → **adversarial-review** for cross-functional stress-test
- **adversarial-review** → high confidence → **/ship** or share externally
