# Architecture Patterns Reference

## Structural Patterns

### Layered (N-Tier)
```
┌─────────────────────┐
│   Presentation      │  UI, API controllers
├─────────────────────┤
│   Application       │  Use cases, orchestration
├─────────────────────┤
│   Domain            │  Business logic, entities
├─────────────────────┤
│   Infrastructure    │  DB, external services
└─────────────────────┘
```
**Use when**: Clear separation of concerns needed, team familiarity

### Hexagonal (Ports & Adapters)
```
              ┌─────────────┐
   Adapters   │             │   Adapters
  (Driving)   │    Core     │  (Driven)
     ──────►  │   Domain    │  ◄──────
  HTTP, CLI   │             │  DB, APIs
              └─────────────┘
```
**Use when**: Need to swap implementations, heavy testing, complex domain

### Microservices
```
┌─────────┐  ┌─────────┐  ┌─────────┐
│Service A│  │Service B│  │Service C│
└────┬────┘  └────┬────┘  └────┬────┘
     │            │            │
     └────────────┼────────────┘
                  │
            Message Bus
```
**Use when**: Independent scaling, team autonomy, polyglot needs

### Modular Monolith
```
┌─────────────────────────────────┐
│           Monolith              │
│  ┌───────┐ ┌───────┐ ┌───────┐  │
│  │Module │ │Module │ │Module │  │
│  │   A   │ │   B   │ │   C   │  │
│  └───────┘ └───────┘ └───────┘  │
│         Shared Kernel           │
└─────────────────────────────────┘
```
**Use when**: Want modularity without distributed system complexity

## Data Patterns

### Repository
```typescript
interface UserRepository {
  findById(id: string): Promise<User | null>
  save(user: User): Promise<void>
  delete(id: string): Promise<void>
}
```
**Use when**: Abstracting data access, enabling testing

### CQRS (Command Query Responsibility Segregation)
```
Commands ──► Write Model ──► Event Store
                                  │
Queries  ◄── Read Model  ◄────────┘
```
**Use when**: Different read/write scaling needs, complex queries

### Event Sourcing
```
Events: [Created, Updated, Updated, Deleted]
           │
           ▼
Current State = replay(events)
```
**Use when**: Audit trail required, temporal queries, undo capability

## Communication Patterns

### Synchronous (Request/Response)
```
Service A ────REST/gRPC────► Service B
          ◄───Response────
```
**Use when**: Immediate response needed, simple flows

### Asynchronous (Event-Driven)
```
Service A ──Event──► Queue ──Event──► Service B
                         ──Event──► Service C
```
**Use when**: Decoupling, resilience, eventual consistency OK

### Saga (Distributed Transactions)
```
Step 1 ──► Step 2 ──► Step 3
  │          │          │
  ▼          ▼          ▼
Compensate Compensate Compensate
(rollback)  (rollback) (rollback)
```
**Use when**: Multi-service transactions, need compensation logic

## API Patterns

### API Gateway
```
Clients ──► Gateway ──► Service A
                   ──► Service B
                   ──► Service C
```
**Use when**: Unified entry point, cross-cutting concerns

### BFF (Backend for Frontend)
```
Web App ──► Web BFF ──┐
Mobile  ──► Mobile BFF├──► Services
CLI     ──► CLI BFF ──┘
```
**Use when**: Different clients need different API shapes

## Resilience Patterns

### Circuit Breaker
```
Closed ──(failures)──► Open ──(timeout)──► Half-Open
   ▲                                           │
   └────────────(success)──────────────────────┘
```

### Bulkhead
Isolate failures to prevent cascade:
```
┌─────────┬─────────┬─────────┐
│ Pool A  │ Pool B  │ Pool C  │  Isolated resources
└─────────┴─────────┴─────────┘
```

### Retry with Backoff
```
Attempt 1 ──fail──► wait 1s
Attempt 2 ──fail──► wait 2s
Attempt 3 ──fail──► wait 4s
Attempt 4 ──success──► done
```
