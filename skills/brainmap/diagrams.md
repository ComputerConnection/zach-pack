# Brain Map Diagram Templates

## Component Relationship Diagrams

### Simple Flow
```
A ──► B ──► C ──► D
```

### Bidirectional
```
A ◄──► B ◄──► C
```

### Fan Out
```
      ┌──► B
A ────┼──► C
      └──► D
```

### Fan In
```
A ───┐
B ───┼──► D
C ───┘
```

### Pipeline with Branches
```
     ┌──► B ──┐
A ───┤        ├──► E
     └──► C ──┘
          │
          ▼
          D
```

## Layer Diagrams

### Three-Tier
```
┌─────────────────────────┐
│      Presentation       │  UI / API
├─────────────────────────┤
│      Business Logic     │  Services
├─────────────────────────┤
│      Data Access        │  Repositories
└─────────────────────────┘
```

### Hexagonal
```
         ┌─────────────────────────┐
Driving  │                         │  Driven
Adapters │       Core Domain       │  Adapters
   ───►  │                         │  ◄───
HTTP,CLI │    (Business Logic)     │  DB,APIs
         └─────────────────────────┘
```

### Microservices
```
┌───────┐  ┌───────┐  ┌───────┐  ┌───────┐
│ Svc A │  │ Svc B │  │ Svc C │  │ Svc D │
└───┬───┘  └───┬───┘  └───┬───┘  └───┬───┘
    │          │          │          │
    └──────────┴──────────┴──────────┘
                    │
              Message Bus
```

## Data Flow Diagrams

### Request/Response
```
┌────────┐         ┌────────┐         ┌────────┐
│ Client │──req───►│ Server │──query─►│   DB   │
│        │◄──res───│        │◄─data───│        │
└────────┘         └────────┘         └────────┘
```

### Event-Driven
```
┌──────────┐      ┌───────────┐      ┌──────────┐
│ Producer │─────►│   Queue   │─────►│ Consumer │
└──────────┘      └───────────┘      └──────────┘
     │                                     │
     └──────────── Events ─────────────────┘
```

### Pub/Sub
```
Publishers              Subscribers
┌───┐                      ┌───┐
│ A │───┐              ┌───│ X │
└───┘   │   ┌──────┐   │   └───┘
┌───┐   ├──►│ Topic│───┤   ┌───┐
│ B │───┤   └──────┘   ├───│ Y │
└───┘   │              │   └───┘
┌───┐   │              │   ┌───┐
│ C │───┘              └───│ Z │
└───┘                      └───┘
```

## State Diagrams

### Simple State Machine
```
         ┌─────────────┐
         │   INITIAL   │
         └──────┬──────┘
                │ create
         ┌──────▼──────┐
    ┌────│   PENDING   │────┐
    │    └──────┬──────┘    │
    │ cancel    │ approve   │ reject
┌───▼────┐ ┌────▼─────┐ ┌───▼────┐
│CANCELED│ │ APPROVED │ │REJECTED│
└────────┘ └────┬─────┘ └────────┘
                │ complete
         ┌──────▼──────┐
         │  COMPLETED  │
         └─────────────┘
```

### Lifecycle
```
Created ──► Active ──► Suspended ──► Archived
              │            │
              └────────────┘
                 reactivate
```

## Dependency Diagrams

### Module Dependencies
```
┌─────────────────────────────────────────┐
│              Application                │
├─────────────────────────────────────────┤
│   ┌─────┐   ┌─────┐   ┌─────┐          │
│   │ Mod │   │ Mod │   │ Mod │          │
│   │  A  │──►│  B  │◄──│  C  │          │
│   └──┬──┘   └──┬──┘   └──┬──┘          │
│      │         │         │              │
│      └─────────┼─────────┘              │
│                ▼                        │
│          ┌─────────┐                    │
│          │  Core   │                    │
│          │ Shared  │                    │
│          └─────────┘                    │
└─────────────────────────────────────────┘
```

### Circular Dependency (Anti-pattern)
```
    ┌───────────────┐
    │               │
    ▼               │
┌───────┐       ┌───┴───┐
│   A   │──────►│   B   │
└───────┘       └───────┘
    ▲               │
    │               │
    └───────────────┘
      ⚠️ CIRCULAR!
```

## Sequence Patterns

### Basic Sequence
```
User      API       Service     DB
  │        │           │         │
  │──req──►│           │         │
  │        │──call────►│         │
  │        │           │──query─►│
  │        │           │◄─data───│
  │        │◄─result───│         │
  │◄─res───│           │         │
  │        │           │         │
```

### Async with Callback
```
Client    Server    Worker    Webhook
  │         │         │          │
  │──req───►│         │          │
  │◄─ack────│         │          │
  │         │──job───►│          │
  │         │         │──work    │
  │         │         │──done───►│
  │◄────────callback──┼──────────│
  │         │         │          │
```

## Infrastructure Diagrams

### Basic Web App
```
┌──────────┐     ┌──────────┐     ┌──────────┐
│  Client  │────►│   CDN    │────►│  Origin  │
│ Browser  │     │Cloudflare│     │  Server  │
└──────────┘     └──────────┘     └────┬─────┘
                                       │
                      ┌────────────────┼────────────────┐
                      │                │                │
                 ┌────▼────┐     ┌─────▼────┐    ┌─────▼────┐
                 │  Cache  │     │ Database │    │  Object  │
                 │  Redis  │     │ Postgres │    │  Store   │
                 └─────────┘     └──────────┘    └──────────┘
```

### Container Architecture
```
┌─────────────────────────────────────────────────────┐
│                    Kubernetes                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │
│  │   Pod: API  │  │  Pod: Worker│  │  Pod: Web   │ │
│  │ ┌─────────┐ │  │ ┌─────────┐ │  │ ┌─────────┐ │ │
│  │ │Container│ │  │ │Container│ │  │ │Container│ │ │
│  │ └─────────┘ │  │ └─────────┘ │  │ └─────────┘ │ │
│  └─────────────┘  └─────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────┘
```

## Decision Trees

### POC Decision Matrix
```
                    High Impact
                        │
         ┌──────────────┼──────────────┐
         │              │              │
         │   DO FIRST   │   CONSIDER   │
Low ─────┼──────────────┼──────────────┼───── High
Effort   │              │              │    Effort
         │   QUICK WIN  │   BACKLOG    │
         │              │              │
         └──────────────┼──────────────┘
                        │
                    Low Impact
```

### Complexity Assessment
```
┌─────────────────────────────────────────┐
│           COMPLEXITY MATRIX             │
├───────────┬───────────┬─────────────────┤
│           │ Few Deps  │ Many Deps       │
├───────────┼───────────┼─────────────────┤
│ Small     │ ✅ Easy   │ ⚠️ Moderate     │
│ Codebase  │           │                 │
├───────────┼───────────┼─────────────────┤
│ Large     │ ⚠️ Moderate│ 🔴 Complex     │
│ Codebase  │           │                 │
└───────────┴───────────┴─────────────────┘
```
