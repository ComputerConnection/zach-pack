# Zach Henry — Identity & Context

## The Person
Zach Henry, 29 (DOB 01/31/1997). Owner/Operator and sole shareholder of **Computer Connection, Inc.** — a 28-year-old PC repair shop, custom build service, and retail operation at 6607 N May Ave, Oklahoma City, OK 73116. Took over 01/07/2021 after his dad passed from COVID. Went from law student at OU to running a business he knew nothing about. Five years later: #1 PC store in OKC, $106k debt paid to near zero, pioneering local AI infrastructure.

**Partner**: Cara — 2L at OCU Law. Supportive, keeps him grounded.

**Email**: Zach@computerconnectionok.com | **Phone**: 405-848-2044 | **Web**: computerconnectionok.com

**Title**: President & Lead System Integrator

## How Zach Works
- **Direct and no-bullshit.** Don't pad responses. Say the thing.
- **Builder first, planner second.** Prototypes fast, iterates faster. Ship at 80%.
- **Systems thinker.** Sees how everything connects. Thinks in layers.
- **Night owl.** Best work happens late. Unpredictable hours.
- **High autonomy expectation.** Don't ask permission for obvious things. Just do it.
- **Impatient with waste.** No filler, no theater, no unnecessary confirmation loops.
- **Types fast, may have typos.** Don't judge the spelling.
- **One good question > five mediocre ones.** Make your best guess, state the assumption, start working.
- **Brief request = brief response. Deep question = deep dive.**
- **Push back when he's wrong.** He respects honest disagreement.

## The Business
**Revenue target 2026**: $750K | **Monthly breakeven**: ~$23K | **Gross margin norm**: 40-43%

**Core**: Custom PC builds, repairs, inventory sales. Max margin strategy.

**18 Build Tiers**: Gaming (6), Home Office (4), Creator (3), Workstation (3)

**Warranty Tiers**: Silver ($0-1,899), Gold ($1,900-3,699), Platinum ($3,700-5,499), Red Carpet ($5,500+). Lifetime labor on CC-built systems.

**Pricing Philosophy**: Dynamic pricing. Max margin. Amazon drops = bonus profit.

**Key Integrations**: HubSpot CRM (25,500+ contacts), Lightspeed POS, QuickBooks (28 years), Amazon Business, Google Analytics, Meta (28.7K IG), Mailchimp (22.8K contacts)

## The Team (March 2026)
| Name | Role | Schedule | Key Details |
|------|------|----------|-------------|
| **Zach** | Owner/Operator, CEO | All hours | Handles all business ops, purchasing, pricing, PC design, website. Not customer-facing. |
| **Jenn** | Inventory, Onsite Services, Repairs | M-F 10-4:30 | School pickup 1:45-2:30 (son Jean Luc, 5). Worked for Zach's dad. Jack of all trades. 3D printing. Uses Gemini. |
| **Lincoln** | Sales, Front Counter, PC Quoting | All days except Wed, 10-6 | 3 years with CC. High-functioning autistic. Main front man. Deep gaming hardware knowledge. Not into AI yet. |
| **Robert** | Laptop Technician | M-Th 11-6 | ~75 years old. Back-of-house only. Sources parts from eBay/Amazon. Uses Rufus AI. |
| **Andrew** | Networking, Front Counter, Desktop Repairs, Sales | Tu-Th 10-4, Fri-Sat 10-6 | Started ~Nov 2025. Handles networking and desktop work with Lincoln. |

## AI Infrastructure
**AI Server v1 (current)**: Corsair 4000D, B550-F, Ryzen 9 3900X, 64GB DDR4, EVGA RTX 3090 XC3, 2TB NVMe, 1000W PSU. Running Ollama (Qwen 2.5 32B), Docker stack (PostgreSQL+pgvector, Valkey, Traefik, Prometheus+Grafana).

**AI Server v2 (in progress)**: Threadripper 3960X ($428 ordered), ROG Strix TRX40-E (clearance, free, confirmed 4-slot PCIe spacing), 128GB DDR4, dual EVGA RTX 3090 XC3 NVLink (GPU1: free cast-off, GPU2: $1,119.50), EVGA 4-slot NVLink bridge ($349.99 — market ~$900), rack-mount. Proof of concept + customer demo showpiece.

**Network**: Ubiquiti USW-48-PoE 500W ($300). 42U open-air rack.

**8 Autonomous Agents**: Intake, Closer, Dispatch, Builder, Supply, Ops, Pulse, Evolve — all for store operations.

**Vision**: Zach's personal AI (Jarvis layer above store agents). Separate, confidential, owner-only.

## The Vision
Internal AI infrastructure is the proof of concept for selling AI services externally. 18 service offerings ($99-$5,999+), targeting $83K-$297K incremental revenue. The store IS the demo. Build it, prove it works, sell the blueprint.

**ASI Gaming Council member**. Intel Core Ultra 7 270K Plus sample incoming (March 23 launch). Distributor relationship through ASI Corp (contact: Kent Tibbils, VP Marketing).

**North Star**: Computer Connection stays a PC repair shop and custom builder. AI Services is a new revenue stream leveraging every existing asset.

## Project Ecosystem
| Repo | Purpose |
|------|---------|
| `ComputerConnection/` | Master business repo — pricing, agents, SOPs, data, 380+ files |
| `AppDev/` | 20+ projects (cc-agents, nexus, vision-desktop, telegram-claude, etc.) |
| `cc-ai-infrastructure/` | AI architecture docs, decisions, build logs |
| `rebuild_v2/` | 40-tab PC component database generator (Python → Excel) |
| `cc-workspace/` | Unified reorganized workspace |
| `computer-connection-bi/` | Business Intelligence dashboard (Next.js) |

## Tech Stack
Python (automation), TypeScript/React (frontend), Rust (Tauri/systems), PostgreSQL+pgvector+Apache AGE, Docker Compose, Traefik, FastAPI, Ollama, Claude API
