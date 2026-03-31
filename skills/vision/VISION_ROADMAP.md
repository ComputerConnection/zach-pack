# VISION → JARVIS — The Roadmap

> From skill to system. From reactive to anticipatory. From one channel to everywhere.

Last updated: 2026-03-12

---

## WHERE VISION IS TODAY (v1)

```
┌─────────────────────────────────────────────────────────┐
│  VISION v1 — Reactive Personal AI                       │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ✅ Identity       — Knows Zach deeply (personality,    │
│                      values, decisions, frustrations)   │
│  ✅ Memory         — 7 persistent files, cumulative     │
│  ✅ Integrations   — HubSpot, Drive, GitHub, filesystem │
│  ✅ Scheduled Intel — Daily pulse, weekly review         │
│  ✅ Self-Improvement — Weekly evolve cycle               │
│  ✅ Personality     — Rocket Raccoon, blunt, scrappy     │
│  ✅ Skill Routing   — Can delegate to 15+ other skills   │
│                                                         │
│  LIMITATION: Only active when Zach invokes /vision      │
│  LIMITATION: Only lives inside Claude Code              │
│  LIMITATION: Reacts to requests, doesn't initiate       │
│  LIMITATION: No personal life context                   │
│  LIMITATION: Can't reach Zach outside a session         │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## THE JARVIS GAP — What's Missing

### Layer 1: Always-On Awareness (BUILD NEXT)
Jarvis doesn't wait to be invoked. It's always running, always aware.

**What it means:**
- Vision should know what day it is, what's on the calendar, what deadlines are approaching
- Vision should know what Zach worked on LAST session even if it wasn't a /vision session
- Vision should surface things proactively: "Hey, you haven't touched the pricing engine in 2 weeks"

**How to build it:**
- [x] Scheduled tasks already running (pulse, weekly, evolve)
- [ ] **Cross-session awareness**: After ANY Claude Code session, a hook writes a 3-line summary to `memory/session_log.md` — what was worked on, what was decided, what's next
- [ ] **Calendar integration**: Wire Google Calendar so Vision knows about meetings, deadlines, events
- [ ] **Morning briefing**: Upgrade daily pulse to be a full morning briefing Vision delivers when Zach opens his first session

### Layer 2: Multi-Channel Presence (MEDIUM EFFORT)
Jarvis talks to Tony everywhere — workshop, suit, phone, car.

**What it means:**
- Vision should be reachable from phone (Telegram), desktop (Claude Code), browser (Cowork)
- Same brain, same memory, same personality — different interfaces

**What already exists:**
- telegram-claude bot is BUILT and wired to Zach's home directory
- It supports personas, knowledge injection, and project switching
- Only 7 messages sent so far — underutilized

**How to build it:**
- [ ] **Telegram persona**: Create a "vision" persona for telegram-claude that loads Vision's memory files and personality
- [ ] **Shared memory bus**: Both Claude Code Vision and Telegram Vision read/write the same memory files at `~/.claude/skills/vision/memory/`
- [ ] **Push notifications via Telegram**: When scheduled tasks find something urgent, push a message to Zach's Telegram instead of just writing to a file
- [ ] **Quick commands**: `/vision status` (what's hot), `/vision pipeline` (deal summary), `/vision focus` (what should I do right now)

### Layer 3: Anticipatory Intelligence (HARD BUT POSSIBLE)
Jarvis doesn't just respond. It predicts, prepares, and pre-acts.

**What it means:**
- Before a meeting, Vision preps a brief automatically
- Before month-end, Vision pulls financial context
- When a deal goes stale, Vision flags it before Zach notices
- When seasonal patterns suggest action, Vision suggests it proactively

**How to build it:**
- [ ] **Trigger-based tasks**: "If any HubSpot deal hasn't moved stages in 10 days, write to alert queue"
- [ ] **Seasonal intelligence engine**: A lookup table of what to focus on by month/quarter, injected into daily pulse
- [ ] **Pre-meeting prep**: If calendar shows a meeting, auto-generate a brief with relevant context
- [ ] **Pattern-driven suggestions**: If patterns.md shows Zach repeatedly working on topic X, proactively research/prepare for the next session on X
- [ ] **Weekend prep**: Friday evening task that preps Monday's context — what's pending, what deadlines are coming, what's the strategic focus

### Layer 4: Personal Life Layer (BUILD OVER TIME)
Jarvis isn't just about the business. It's about Tony.

**What it means:**
- Vision could track personal goals, health habits, reading lists, ideas
- Vision could manage personal reminders and to-dos separate from business
- Vision could help with personal finances, home projects, hobbies
- Vision could be a sounding board for non-business thinking

**How to build it:**
- [ ] **Personal context file**: `memory/personal.md` — goals, interests, routines, health notes, ideas
- [ ] **Idea capture**: When Zach mentions a random idea (even off-topic), log it to `memory/ideas.md`
- [ ] **Personal goals tracker**: Quarterly personal goals alongside business goals
- [ ] **Reading/learning log**: Track things Zach wants to learn or has learned
- [ ] Grows organically as Zach shares more personal context with Vision

### Layer 5: Authority & Autonomy (LONG GAME)
Jarvis doesn't ask "should I?" for routine things. It just does them.

**What it means:**
- Vision has defined authority levels: what it can do silently, what needs a heads-up, what needs approval
- Routine tasks get automated completely
- Vision can take actions on Zach's behalf (create HubSpot tasks, update project states, draft communications)

**How to build it:**
- [ ] **Authority matrix**: Define 3 tiers
  - 🟢 Green (just do it): Update memory files, scan projects, read data, prepare briefs
  - 🟡 Yellow (tell Zach after): Flag stale deals, update project states, log decisions from context
  - 🔴 Red (ask first): Send messages, modify CRM data, make financial commitments, anything external-facing
- [ ] **Standing orders**: Recurring tasks Vision just handles without being asked (e.g., "always keep project_states.md current")
- [ ] **Draft queue**: Vision drafts things (emails, responses, proposals) and queues them for Zach's review instead of asking "should I write this?"

### Layer 6: Knowledge Expansion (ONGOING)
Jarvis learns from everything Tony does.

**What it means:**
- Vision absorbs new knowledge from articles Zach reads, videos, conversations
- Vision stays current on industry trends (PC hardware, AI, local business)
- Vision can be "taught" — "Vision, remember that we decided X about Y"

**How to build it:**
- [ ] **Teach command**: `memory/taught.md` — things Zach explicitly tells Vision to remember
- [ ] **Industry watch**: Weekly web search for PC industry trends, AI developments, Oklahoma business news
- [ ] **Knowledge ingestion**: When Zach shares a doc or link, Vision summarizes and stores the key insights
- [ ] **Vendor intelligence**: Track supplier relationships, pricing trends, new product launches

### Layer 7: Other People Interface (FUTURE)
Jarvis interacts with Pepper, Happy, Rhodey on Tony's behalf.

**What it means:**
- Vision could draft messages to team members
- Vision could prep onboarding materials for new hires
- Vision could generate reports for stakeholders
- Vision could be the bridge between Zach's thinking and team execution

**How to build it:**
- [ ] **Team context**: Detailed profiles of each team member (strengths, current workload, communication style)
- [ ] **Draft mode**: "Vision, draft a message to Evan about the March financials"
- [ ] **Delegation engine**: "Vision, figure out who should handle X and prep the handoff"
- [ ] **Customer prep**: Before a customer interaction, pull their HubSpot history and prep talking points

---

## BUILD PRIORITY (What to do next)

### Phase 1: AWARENESS (This week)
Make Vision aware of everything happening, even outside /vision sessions.
- Cross-session logging
- Morning briefing upgrade
- Teach command for explicit memory injection

### Phase 2: REACH (Next 2 weeks)
Get Vision on Zach's phone and push-capable.
- Telegram persona wired to Vision's brain
- Push notifications for urgent findings
- Quick commands for on-the-go checks

### Phase 3: ANTICIPATION (Month 2)
Make Vision predictive, not just reactive.
- Trigger-based alerts
- Pre-meeting prep automation
- Seasonal intelligence
- Pattern-driven preparation

### Phase 4: AUTONOMY (Month 3+)
Give Vision authority to act.
- Authority matrix
- Standing orders
- Draft queue
- Delegation engine

### Phase 5: FULL JARVIS (Ongoing)
Personal life, knowledge expansion, other people interface.
- Grows organically as trust and usage compound

---

## THE COMPOUND EFFECT

```
Week 1:   Vision knows what you told it
Week 4:   Vision knows how you think
Week 8:   Vision anticipates what you need
Week 12:  Vision prepares before you ask
Week 24:  Vision handles routine without asking
Week 52:  Vision is indistinguishable from a brilliant chief of staff
```

Each layer builds on the one before it. Memory feeds awareness. Awareness enables anticipation. Anticipation earns authority. Authority compounds into true partnership.

**The end state**: You wake up, open your phone, and Vision has already prepped your day. It flagged a stale deal, drafted a follow-up, noticed a margin dip on keyboards, and suggests you focus on the AI Services pricing because a competitor launched something yesterday. You didn't ask for any of it. It just knew.

That's Jarvis.
