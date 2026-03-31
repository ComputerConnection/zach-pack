# Zach Pack

A collection of 59 custom Claude Code skills covering the full software development lifecycle — from idea expansion to code quality loops to production deployment.

Built for [Claude Code](https://claude.com/claude-code) by [@ComputerConnection](https://github.com/ComputerConnection).

## What's Inside

### Commands (`commands/`)

13 heavyweight skill files that use Claude Code's `commands/` system. These are the deep, multi-phase workflows with subagent orchestration, judge validation, and composite scoring.

#### Document Quality Loop
| Skill | Description |
|-------|-------------|
| `adversarial-review` | Multi-round adversarial review with 6 lenses, judge validation, and composite confidence scoring |
| `battle-plan` | Converts review findings into a multi-layered, self-validating roadmap |
| `battle-execute` | Walks through battle-plan deliverables in dependency order |
| `battle-forge` | Deep project analysis producing the initial strategic document |
| `battle-cycle` | Meta-orchestrator running the full quality loop until convergence |

#### Code Quality Loop
| Skill | Description |
|-------|-------------|
| `code-forge` | Deep codebase analysis with automated metrics + 6-lens structural review |
| `code-audit` | Multi-pass audit combining automated tools + AI review for a 0-100 quality score |
| `code-plan` | Converts audit findings into phased fix roadmap |
| `code-execute` | Applies fixes with Edit-Verify cycle and atomic commits |
| `code-cycle` | Meta-orchestrator running audit → plan → execute → re-score until convergence |

#### Specialized Deep Audits
| Skill | Description |
|-------|-------------|
| `security-deep` | 8-subagent security audit (threat modeling, attack paths, crypto, infra). Produces SP-Score 0-100 |
| `perf-audit` | 8-subagent performance audit (profiling, queries, bundles, caching). Produces PP-Score 0-100 |
| `scope-max` | 8-subagent idea expansion with 4 layered gates. Produces SM-Score 0-100 |

### Skills (`skills/`)

46 skill directories using Claude Code's `skills/` system. These range from lightweight utilities to full workflow orchestrators.

#### Development Workflow
| Skill | What it does |
|-------|-------------|
| `architect` | System architecture design for features and refactors |
| `brainmap` | Deep technical brain mapping of a project's logic web |
| `debug` | Systematic debugging workflow |
| `design` | Product design deep-dive — features, user journeys, UX, MVPs |
| `docs` | Generate missing documentation |
| `explain` | Explain code or concepts clearly |
| `logic` | Business logic modeling — state machines, validation rules, flows |
| `onboard` | Generate onboarding docs for new team members |
| `poc` | Rapidly scaffold proof of concepts |
| `review` | Thorough code review workflow |
| `scope-check` | Anti-drift guard — validates work against original intent |
| `sprint-planner` | Full product strategy pipeline: audit → roadmap → sprint plan |

#### Session Management
| Skill | What it does |
|-------|-------------|
| `closing-statements` | End-of-session wrap-up with telemetry and handoff |
| `decision` | Log decisions with rationale for future reference |
| `handoff` | Session handoff document for continuity |
| `resume` | Pick up exactly where you left off |

#### Browser & QA (gstack)
| Skill | What it does |
|-------|-------------|
| `gstack` / `gstack-browse` | Headless browser for QA testing and site dogfooding |
| `gstack-qa` | Systematically QA test a web app and fix bugs found |
| `gstack-qa-only` | QA testing — report only, no fixes |
| `gstack-design-review` | Visual QA — finds spacing issues, hierarchy problems, AI slop |
| `gstack-design-consultation` | Full design system creation with font+color previews |
| `gstack-setup-browser-cookies` | Import real browser cookies for authenticated testing |
| `gstack-connect-chrome` | Launch real Chrome controlled by gstack |
| `gstack-benchmark` | Performance regression detection with baselines |
| `gstack-canary` | Post-deploy canary monitoring |

#### Plan Review (gstack)
| Skill | What it does |
|-------|-------------|
| `gstack-plan-ceo-review` | CEO/founder-mode plan review — 10-star product thinking |
| `gstack-plan-eng-review` | Engineering manager plan review — architecture, edge cases |
| `gstack-plan-design-review` | Designer's eye plan review — rates each dimension 0-10 |
| `gstack-office-hours` | YC Office Hours — startup mode or builder mode brainstorming |
| `gstack-autoplan` | Auto-review pipeline running CEO + design + eng reviews sequentially |

#### Code & PR Workflow (gstack)
| Skill | What it does |
|-------|-------------|
| `gstack-review` | Pre-landing PR review for SQL safety, LLM trust boundaries |
| `gstack-ship` | Ship workflow: tests, review, VERSION bump, CHANGELOG, PR |
| `gstack-land-and-deploy` | Post-ship: merge PR, wait for CI, verify production health |
| `gstack-document-release` | Post-ship documentation updates |
| `gstack-retro` | Weekly engineering retrospective with trend tracking |
| `gstack-codex` | OpenAI Codex CLI wrapper — review, challenge, consult modes |
| `gstack-investigate` | Root cause investigation — no fixes without understanding |

#### Safety & Security (gstack)
| Skill | What it does |
|-------|-------------|
| `gstack-careful` | Safety guardrails for destructive commands |
| `gstack-freeze` | Restrict edits to a specific directory |
| `gstack-guard` | Full safety mode: careful + freeze combined |
| `gstack-unfreeze` | Remove edit restrictions |
| `gstack-cso` | Chief Security Officer mode — infrastructure security audit |

#### Deployment & Ops (gstack)
| Skill | What it does |
|-------|-------------|
| `gstack-setup-deploy` | Configure deployment settings |
| `gstack-upgrade` | Upgrade gstack to latest version |

#### Personal & Domain-Specific
| Skill | What it does |
|-------|-------------|
| `vision` | Personal AI command center |
| `zach` | Identity and preferences context loader |
| `cc-platform-context` | Computer Connection platform repo map |
| `ollama` | Local AI integration patterns using Ollama |
| `tauri` | Tauri-specific development patterns |
| `pitch` | Pitch document creation |
| `store-sop` | Store standard operating procedures |

## Install

### Quick Install (symlink into Claude Code)

```bash
git clone https://github.com/ComputerConnection/zach-pack.git ~/.zach-pack

# Install commands (slash commands like /security-deep, /code-audit, etc.)
ln -sf ~/.zach-pack/commands/*.md ~/.claude/commands/

# Install skills
for dir in ~/.zach-pack/skills/*/; do
  name=$(basename "$dir")
  mkdir -p ~/.claude/skills/"$name"
  ln -sf "$dir"* ~/.claude/skills/"$name"/
done
```

### Manual Install

Copy specific skills you want:

```bash
# Just the code quality loop
cp commands/code-audit.md ~/.claude/commands/
cp commands/code-plan.md ~/.claude/commands/
cp commands/code-execute.md ~/.claude/commands/
cp commands/code-cycle.md ~/.claude/commands/

# Just the security audit
cp commands/security-deep.md ~/.claude/commands/
```

### Update

```bash
cd ~/.zach-pack && git pull
```

Symlinks mean updates are instant — no re-copying needed.

## Architecture

The skills are designed as composable pipelines:

```
IDEA PHASE
  scope-max → office-hours → battle-forge

DOCUMENT QUALITY LOOP
  adversarial-review → battle-plan → battle-execute → (repeat via battle-cycle)

CODE QUALITY LOOP
  code-forge → code-audit → code-plan → code-execute → (repeat via code-cycle)

SPECIALIZED AUDITS
  security-deep → code-plan (SECURITY-DRIVEN) → code-execute
  perf-audit → code-plan (PERFORMANCE-DRIVEN) → code-execute

SHIP
  gstack-review → gstack-ship → gstack-land-and-deploy → gstack-canary → gstack-document-release
```

Each audit skill produces a score (0-100) and routes to the appropriate next skill based on the result.

## Requirements

- [Claude Code](https://claude.com/claude-code) CLI
- gstack skills require [gstack](https://github.com/ComputerConnection/gstack) for browser automation features

## License

MIT
