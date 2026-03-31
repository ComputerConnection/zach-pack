# POC Templates for Brain Mapping

## Quick Win POCs (1-2 hours)

### Add Caching Layer
**Problem**: Slow repeated queries
**Pattern**:
```
Before: Request → DB Query → Response
After:  Request → Cache Check → (miss) → DB Query → Cache Set → Response
                            → (hit) → Response
```
**Implementation**:
1. Add cache client (Redis/memory)
2. Wrap repository method with cache check
3. Set TTL based on data freshness needs
4. Add cache invalidation on writes

**Files to create**:
- `src/cache/client.ts`
- `src/cache/decorators.ts`

---

### Add Request Logging
**Problem**: No visibility into API usage
**Pattern**:
```
Request → Logger Middleware → Handler → Response → Logger
             │                                        │
             └──────────► Log Store ◄─────────────────┘
```
**Implementation**:
1. Create logging middleware
2. Capture: method, path, duration, status, user
3. Output to structured JSON logs

---

### Add Health Check Endpoint
**Problem**: No way to verify service health
**Pattern**:
```
GET /health → Check DB → Check Redis → Check External APIs → Return Status
```
**Implementation**:
```typescript
// health.ts
export async function healthCheck() {
  return {
    status: 'healthy',
    timestamp: new Date().toISOString(),
    checks: {
      database: await checkDB(),
      cache: await checkRedis(),
      external: await checkAPIs()
    }
  }
}
```

---

## Medium Effort POCs (4-8 hours)

### Extract Service Module
**Problem**: Monolithic code with tangled dependencies
**Pattern**:
```
Before:
┌────────────────────────────────────┐
│           Big Module               │
│  ┌──────┐ ┌──────┐ ┌──────┐       │
│  │Logic1│ │Logic2│ │Logic3│       │
│  └──────┘ └──────┘ └──────┘       │
└────────────────────────────────────┘

After:
┌──────────┐  ┌──────────┐  ┌──────────┐
│ Service1 │  │ Service2 │  │ Service3 │
│ ┌──────┐ │  │ ┌──────┐ │  │ ┌──────┐ │
│ │Logic1│ │  │ │Logic2│ │  │ │Logic3│ │
│ └──────┘ │  │ └──────┘ │  │ └──────┘ │
└──────────┘  └──────────┘  └──────────┘
```
**Steps**:
1. Identify boundaries (what calls what)
2. Create interface for the extracted piece
3. Move code to new module
4. Update imports
5. Verify no circular deps

---

### Add Event Emitter Pattern
**Problem**: Tight coupling between components
**Pattern**:
```
Before: A.doThing() → B.react() → C.react()

After:  A.doThing() → emit('thing-done')
                           │
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
    B.onThingDone()   C.onThingDone()   D.onThingDone()
```
**Implementation**:
```typescript
// events.ts
class EventBus {
  private handlers = new Map<string, Function[]>();

  on(event: string, handler: Function) {
    const handlers = this.handlers.get(event) || [];
    handlers.push(handler);
    this.handlers.set(event, handlers);
  }

  emit(event: string, data: any) {
    const handlers = this.handlers.get(event) || [];
    handlers.forEach(h => h(data));
  }
}
```

---

### Add Background Job Queue
**Problem**: Long-running tasks block requests
**Pattern**:
```
Before: Request → Long Task (30s) → Response

After:  Request → Queue Job → Response (immediate)
                     │
                     ▼
              Worker picks up → Processes → Notifies
```
**Technologies**: Bull, BullMQ, Celery, Sidekiq
**Implementation**:
1. Set up queue (Redis-backed)
2. Create job processor
3. Replace sync code with queue.add()
4. Add job status endpoint

---

### Implement CQRS for Complex Reads
**Problem**: Complex queries slow down writes
**Pattern**:
```
Commands (writes) ──► Write Model ──► Primary DB
                                          │
                                    Event/Trigger
                                          │
                                          ▼
Queries (reads)   ◄── Read Model  ◄── Read DB/Cache
```
**Implementation**:
1. Create separate read model/view
2. Populate on write via events or DB trigger
3. Query read model for complex reads
4. Keep write path simple

---

## Larger POCs (1-3 days)

### Add API Gateway
**Problem**: No unified entry point, auth scattered
**Pattern**:
```
┌─────────────────────────────────────────────────────┐
│                   API Gateway                       │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐            │
│  │  Auth   │  │  Rate   │  │ Routing │            │
│  │Validate │  │ Limiting│  │         │            │
│  └─────────┘  └─────────┘  └─────────┘            │
└───────────────────────┬─────────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
   ┌─────────┐    ┌─────────┐    ┌─────────┐
   │Service A│    │Service B│    │Service C│
   └─────────┘    └─────────┘    └─────────┘
```

---

### Add Real-time Updates
**Problem**: Users need to poll for updates
**Pattern**:
```
Client ◄───WebSocket───► Server
           │                │
           │   subscribe    │
           │───────────────►│
           │                │
           │   event        │
           │◄───────────────│
           │                │
           │   event        │
           │◄───────────────│
```
**Technologies**: Socket.io, ws, Pusher, Ably
**Implementation**:
1. Set up WebSocket server
2. Create subscription manager
3. Emit events on state changes
4. Client reconnection handling

---

### Implement Circuit Breaker
**Problem**: External service failures cascade
**Pattern**:
```
        ┌─────────────────────────────────────┐
        │         Circuit Breaker             │
        │                                     │
        │  ┌────────┐   ┌────────┐   ┌────┐  │
        │  │ Closed │──►│  Open  │──►│Half│  │
        │  │(normal)│   │(failing)│   │Open│  │
        │  └───▲────┘   └────────┘   └─┬──┘  │
        │      │                       │      │
        │      └───────────────────────┘      │
        │            success                  │
        └─────────────────────────────────────┘

Request → CB Check → (closed) → Try Request → Track Result
                  → (open)   → Return Fallback
                  → (half)   → Try One Request → Decide State
```

---

### Add Feature Flags
**Problem**: All-or-nothing deployments
**Pattern**:
```
if (featureFlags.isEnabled('new-checkout', user)) {
  return newCheckoutFlow();
} else {
  return oldCheckoutFlow();
}
```
**Technologies**: LaunchDarkly, Unleash, custom
**Implementation**:
1. Create flag store (DB or config)
2. Create flag evaluation service
3. Add user/context-based targeting
4. Wrap features in flag checks

---

## AI/ML POCs

### Add Semantic Search
**Problem**: Keyword search misses intent
**Pattern**:
```
Document → Embedding Model → Vector → Vector DB
                                         │
Query → Embedding Model → Vector ────────┼──► Similarity Search
                                         │
                                         ▼
                                    Top K Results
```
**Technologies**: OpenAI embeddings, Pinecone, Weaviate, pgvector

---

### Add LLM-Powered Feature
**Problem**: Need intelligent text processing
**Pattern**:
```
Input → Prompt Template → LLM API → Parse Response → Output
              │
        System Context
        + User Input
        + Examples
```
**Considerations**:
- Cost per request
- Latency (1-5s typical)
- Rate limits
- Fallback for failures
- Caching similar requests

---

### Add Classification/Categorization
**Problem**: Manual categorization doesn't scale
**Pattern**:
```
Input Text → Feature Extraction → Classifier → Category
                                      │
                              ┌───────┴───────┐
                              ▼               ▼
                         LLM-based      Traditional ML
                         (few-shot)     (trained model)
```

---

## POC Evaluation Criteria

### Should We Build This POC?

| Factor | Score (1-5) | Weight |
|--------|-------------|--------|
| Pain Level | _ | 3x |
| User Impact | _ | 3x |
| Technical Fit | _ | 2x |
| Learning Value | _ | 1x |
| Time to Build | _ | 2x |
| Risk Level | _ | 2x |

**Total**: Sum(score × weight)
- **> 40**: Strong candidate
- **30-40**: Worth considering
- **< 30**: Probably skip

### POC Success Criteria Template

```markdown
## POC: [Name]

### Hypothesis
If we [action], then [expected outcome] because [reasoning].

### Success Metrics
- [ ] Metric 1: [baseline] → [target]
- [ ] Metric 2: [baseline] → [target]

### Minimum Viable Test
The smallest thing we can build to validate/invalidate this:
1. [step]
2. [step]
3. [step]

### Decision Point
After POC, we will:
- ✅ Proceed to production if [criteria]
- ❌ Kill if [criteria]
- 🔄 Iterate if [criteria]
```
