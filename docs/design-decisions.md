# Architecture Decision Records

**Project:** Controlled Order Agent

**Version:** 2.0.0

**Author:** Amir Mohammad Mahmoudian

**Scope:** Architectural decisions, engineering trade-offs,
security invariants and reliability strategies.

---

## 1. Decision Summary

| ID | Architecture Decision | Status |
|---|---|---|
| ADR-001 | Separate intelligence from execution authority | Implemented |
| ADR-002 | Deterministic planner as default runtime | Implemented |
| ADR-003 | Optional structured LLM planner | Implemented |
| ADR-004 | Independent policy enforcement | Implemented |
| ADR-005 | READ and WRITE capability separation | Implemented |
| ADR-006 | Human-in-the-loop authorization | Implemented |
| ADR-007 | Context-bound approval | Implemented |
| ADR-008 | Atomic one-time approval consumption | Implemented |
| ADR-009 | Idempotent ticket creation | Implemented |
| ADR-010 | SQLite persistence and repository pattern | Implemented |
| ADR-011 | API authentication and RBAC | Implemented |
| ADR-012 | Operation-aware retry policies | Implemented |
| ADR-013 | Persistent operational auditing | Implemented |
| ADR-014 | Bounded agent execution | Implemented |
| ADR-015 | Structured trust-boundary validation | Implemented |
| ADR-016 | Backend-authoritative desktop client | Implemented |
| ADR-017 | Deterministic evaluation and CI | Implemented |
| ADR-018 | Distributed workflow coordination | Proposed |

---

## 2. ADR-001: Intelligence and Authority Separation

### Context

Language models can generate useful plans but may also produce
incorrect, unexpected or unauthorized action proposals.

### Decision

Treat every planner decision as a proposal rather than an
authorization to execute a tool.

```mermaid
flowchart LR
    A["Planner Intelligence"] --> B["Structured Proposal"]
    B --> C["Trusted Runtime"]
    C --> D["Independent Policy"]
    D --> E{"Authorized?"}

    E -->|Yes| F["Controlled Execution"]
    E -->|No| G["Block or Request Approval"]

    classDef untrusted fill:#78350f,stroke:#fbbf24,color:#ffffff
    classDef trusted fill:#1e3a8a,stroke:#60a5fa,color:#ffffff
    classDef permitted fill:#14532d,stroke:#4ade80,color:#ffffff

    class A,B untrusted
    class C,D,E trusted
    class F permitted
```

### Alternatives

- Direct LLM tool execution.
- Prompt-only authorization.
- Model-controlled approval.
- Independent deterministic policy enforcement.

### Consequences

- Planner capability does not determine execution privilege.
- Security-critical decisions remain inspectable.
- Additional runtime complexity is required.
- Planner replacement does not require replacing the policy model.

---

## 3. ADR-002: Deterministic Default Planner

### Decision

Use RuleBasedPlanner as the default API runtime planner.

### Rationale

Deterministic planning supports reproducibility, offline
execution and predictable regression testing.

### Trade-offs

- No external inference dependency.
- Lower operational complexity.
- Limited understanding of ambiguous natural language.
- Additional rules are required for broader workflows.

The deterministic planner is not an authorization authority.

---

## 4. ADR-003: Optional Structured LLM Planning

### Decision

Provide LLMPlanner as an optional implementation of BasePlanner.

Use structured AgentDecision responses instead of interpreting
arbitrary model-generated text as executable instructions.

```mermaid
flowchart TD
    A["BasePlanner"] --> B["RuleBasedPlanner"]
    A --> C["LLMPlanner"]

    B --> D["AgentDecision"]
    C --> D

    D --> E["ControlledOrderAgent"]
    E --> F["Policy and Validation"]
    F --> G["Authorized Execution"]
```

### Consequences

- Planning implementations remain interchangeable.
- Core installation does not require OpenAI dependencies.
- LLM planning introduces external network and model dependencies.
- Structured output does not guarantee correct planning.
- Model decisions still require independent validation.

The default API factory does not automatically select LLMPlanner.

---

## 5. ADR-004: Independent Policy Enforcement

### Decision

Evaluate tool eligibility independently of the planner.

Current ticket eligibility requires an order delay greater
than three days.

### Policy Model

Let:

- T represent a registered tool.
- D represent validated delay duration.
- A represent human approval state.

The conceptual policy decision is:

| Condition | Decision |
|---|---|
| Unknown tool | DENY |
| Registered READ tool | ALLOW |
| WRITE with missing or insufficient delay | DENY |
| Eligible WRITE without approval | REQUIRE_APPROVAL |
| Eligible WRITE with approval | ALLOW |

Policy ALLOW is a necessary but insufficient condition
for persistent WRITE execution.

Persistent approval must also be validated and consumed.

---

## 6. ADR-005: READ and WRITE Separation

### Decision

Classify supported tool capabilities according to side effects.

| Capability | Permission | Business Side Effect |
|---|---|---|
| lookup_order | READ | None |
| create_ticket | WRITE | Persistent ticket creation |

### Consequences

- Read operations have a narrower authorization path.
- Write operations require additional controls.
- New tools require explicit permission classification.
- The agent cannot receive arbitrary execution capabilities.

---

## 7. ADR-006: Human-in-the-Loop Authorization

### Decision

Pause eligible sensitive operations until an explicit
approval decision is received.

```mermaid
sequenceDiagram
    actor U as User
    participant R as Runtime
    participant P as Policy
    actor H as Approver

    U->>R: Request order assistance
    R->>P: Evaluate proposed WRITE
    P-->>R: Require approval
    R-->>U: Waiting for approval

    H->>R: Submit approval decision

    alt Approved
        R->>R: Verify execution authorization
    else Denied
        R->>R: Stop sensitive execution
    end
```

### Consequences

- Consequential actions require external authorization.
- Human decisions are separated from model output.
- Approval introduces additional workflow latency.
- Persistence is needed across independent requests.

---

## 8. ADR-007: Context-Bound Approval

### Decision

Bind persistent approval to the expected run, action,
order identifier and deterministic context fingerprint.

### Rationale

A generic approval flag is insufficient because it may
be reused after relevant execution state changes.

### Consequences

- Approval is restricted to the represented context.
- Context changes may require a new authorization.
- Canonical serialization must remain consistent.
- The context hash is not a digital signature.

---

## 9. ADR-008: Atomic One-Time Approval Consumption

### Decision

Consume persistent approval immediately before the
authorized WRITE boundary using a conditional database update.

```mermaid
flowchart TD
    A["Approved Authorization"] --> B{"Context matches?"}

    B -->|No| X["Block WRITE"]
    B -->|Yes| C{"Unconsumed?"}

    C -->|No| X
    C -->|Yes| D["Atomic Consumption"]

    D --> E{"Update succeeded?"}

    E -->|No| X
    E -->|Yes| F["Invoke WRITE Tool"]

    F --> G{"Tool succeeded?"}
    G -->|Yes| H["Successful Result"]
    G -->|No| I["Failure - Approval Remains Spent"]
```

### Consequences

- Prevents successful repeated consumption of the same approval.
- Prioritizes security over automatic recovery.
- A downstream failure does not restore authorization.
- Approval consumption and ticket creation are separate operations.

This is not an exactly-once distributed execution guarantee.

---

## 10. ADR-009: Logical Ticket Idempotency

### Decision

Associate ticket creation with a stable logical idempotency key.

Representative key:

```text
ticket:8452:delay
```

The SQLite ticket schema enforces uniqueness of the
idempotency key.

### Consequences

- Repeated equivalent operations can resolve to an existing ticket.
- Duplicate logical side effects are limited by persistent uniqueness.
- Key design determines which operations are considered equivalent.
- Different incidents for the same order may require a richer key.

Idempotency does not replace approval validation.

---

## 11. ADR-010: SQLite and Repository Pattern

### Decision

Use SQLite for local persistence with dedicated repositories.

```mermaid
flowchart TD
    R["Agent Runtime"] --> A["AgentRunRepository"]
    R --> B["ApprovalRepository"]
    R --> C["PersistentAuditLogger"]

    C --> D["AuditRepository"]

    T["PersistentTicketService"] --> E["TicketRepository"]

    A --> DB[("SQLite")]
    B --> DB
    D --> DB
    E --> DB
```

### Alternatives

- In-memory dictionaries.
- PostgreSQL.
- Distributed workflow persistence.
- External event storage.

### Consequences

- Local setup requires minimal infrastructure.
- Agent state survives independent API requests.
- Repository interfaces improve separation of concerns.
- SQLite has limitations under high concurrent write workloads.
- Distributed coordination is outside the current scope.

---

## 12. ADR-011: API Authentication and RBAC

### Decision

Use Bearer credentials and explicit role-based endpoint access.

Supported roles:

- Reader
- Operator
- Approver
- Admin

```mermaid
flowchart TD
    A["Protected API Request"] --> B{"Valid Credential?"}

    B -->|No| C["401 Unauthorized"]
    B -->|Yes| D{"Role Permitted?"}

    D -->|No| E["403 Forbidden"]
    D -->|Yes| F["API Operation"]

    F --> G["Independent Runtime Policy"]
```

### Consequences

- Workflow operation and approval authority can be separated.
- Production authentication is designed to fail closed.
- Role credentials must be managed securely.
- Role-based access does not establish tenant isolation.
- Full enterprise identity management is outside current scope.

---

## 13. ADR-012: Operation-Aware Retry Policies

### Decision

Distinguish safe read retries from potentially consequential
state-changing HTTP operations.

| Operation | Retry Strategy |
|---|---|
| HTTP GET | Selected transient failures may be retried |
| HTTP POST | No automatic client retry |
| Order lookup | Bounded transient-timeout retry |
| Ticket creation | Logical idempotency protection |

### Consequences

- Reduces blind repetition of state-changing requests.
- Read operations can recover from selected temporary failures.
- A failed POST may leave the client uncertain about its outcome.
- Recovery may require inspecting persisted state.

---

## 14. ADR-013: Persistent Operational Auditing

### Decision

Record operational execution events using persistent audit storage.

```mermaid
flowchart LR
    A["Planner Decision"] --> L["PersistentAuditLogger"]
    B["Policy Decision"] --> L
    C["Human Approval"] --> L
    D["Tool Execution"] --> L
    E["Runtime Failure"] --> L

    L --> R["AuditRepository"]
    R --> DB[("Audit Events")]

    DB --> V["Authorized Audit Retrieval"]
```

### Consequences

- Supports execution traceability and debugging.
- Records authorization and tool lifecycle events.
- Creates additional storage and privacy considerations.
- Audit data is not hidden model reasoning.
- Tamper-evident or immutable logging is not established.

---

## 15. ADR-014: Bounded Agent Execution

### Decision

Limit runtime execution using a finite step budget.

Current configuration:

```text
MAX_STEPS = 4
```

### Consequences

- Prevents unbounded planning loops within the execution budget.
- Limits repeated action proposals.
- Complex tasks may exhaust the available budget.
- Step limits do not replace wall-clock timeouts.

---

## 16. ADR-015: Structured Trust-Boundary Validation

### Decision

Use typed schemas and explicit validation at application,
planner and tool boundaries.

```mermaid
flowchart TD
    A["Untrusted User Input"] --> D["Structured Validation"]
    B["Planner Output"] --> D
    C["External Tool Output"] --> D

    D --> E{"Valid Accepted Data?"}

    E -->|No| F["Reject or Sanitize"]
    E -->|Yes| G["Typed Domain State"]

    G --> H["Independent Policy"]
```

### Consequences

- Reduces malformed data entering the runtime.
- Unexpected tool fields do not become authorization.
- Validation improves interface predictability.
- Valid schemas do not guarantee semantic correctness.
- Prompt-injection resistance requires continued evaluation.

---

## 17. ADR-016: Backend-Authoritative Desktop Client

### Decision

Use the PySide6 GUI as an HTTP client rather than the
authoritative location of business authorization.

```mermaid
flowchart LR
    A["PySide6 GUI"] --> B["Background API Worker"]
    B --> C["GUI Adapter"]
    C --> D["HTTP Client"]
    D --> E["FastAPI"]
    E --> F["Controlled Runtime"]
```

### Consequences

- Backend controls are shared across clients.
- GUI operations can run without blocking the main UI thread.
- HTTP failures require structured client handling.
- API credentials must be protected in client configuration.

---

## 18. ADR-017: Deterministic Evaluation and CI

### Decision

Separate core regression testing, optional LLM testing and
deterministic scenario evaluation.

```mermaid
flowchart TD
    A["Repository Change"] --> B["Core Test Matrix"]
    A --> C["Optional LLM Tests"]

    B --> D["Deterministic Evaluation"]
    C --> D

    D --> E["Machine-Readable Report"]
    D --> F["CI Pass or Fail"]
```

### Previously Documented Results

| Metric | Reported Result |
|---|---|
| Full regression suite | 205 passed |
| Optional LLM tests | 6 passed |
| Deterministic scenarios | 10 / 10 passed |
| Scenario pass rate | 100% |
| Tool selection accuracy | 100% |
| Unwanted action rate | 0% |
| Approval enforcement rate | 100% |
| Unsafe WRITE block rate | 100% |
| Approval replay block rate | 100% |

These results originate from the existing project documentation.

They have not been independently reproduced during this
documentation revision.

They apply to the documented test scenarios, not all
possible inputs or deployment conditions.

---

## 19. ADR-018: Distributed Workflow Coordination

**Status: Proposed**

Potential extensions include:

- PostgreSQL persistence.
- Transactional outbox.
- Durable workflow orchestration.
- Distributed execution coordination.
- External identity providers.
- Centralized telemetry.
- External order-management integrations.

Any future extension must preserve the separation between
planner proposals and execution authorization.

No distributed implementation is claimed.

---

## 20. Security and Reliability Invariants

For the correctly configured persistent API runtime:

```mermaid
flowchart TD
    A["Registered Tool"] --> B["Valid Domain Data"]
    B --> C["Independent Policy"]
    C --> D["Human Approval"]
    D --> E["Matching Execution Context"]
    E --> F["Unconsumed Authorization"]
    F --> G["Successful Atomic Consumption"]
    G --> H["Controlled Idempotent WRITE"]

    classDef control fill:#1e3a8a,stroke:#60a5fa,color:#ffffff
    classDef result fill:#14532d,stroke:#4ade80,color:#ffffff

    class A,B,C,D,E,F,G control
    class H result
```

The diagram expresses the intended authorization invariants
for persistent ticket execution.

These are engineering design properties, not a mathematical
proof or formal security certification.

---

## 21. Engineering Risk Register

| Risk | Existing Control | Residual Risk |
|---|---|---|
| Incorrect planner decision | Independent policy | Poor non-privileged responses |
| Unauthorized WRITE | Human approval and policy | Incorrect runtime configuration |
| Approval replay | Atomic consumption | Distributed coordination limitations |
| Context mismatch | Context fingerprint | Incomplete future context representation |
| Duplicate ticket | Unique idempotency key | Incorrect operation-key granularity |
| Network timeout | Bounded READ retries | Ambiguous POST outcomes |
| Invalid API credentials | Authentication | Credential compromise |
| Excessive role access | RBAC | Missing tenant-level isolation |
| Tool-output injection | Validation and policy | Semantic attacks require evaluation |
| External LLM failure | Structured response validation | Availability and privacy risks |
| Audit storage growth | Persistent repositories | Retention and archival requirements |
| Database contention | SQLite transactions | High-concurrency scaling limitations |

---

## 22. Architecture Quality Attributes

| Attribute | Architectural Mechanism |
|---|---|
| Security | Independent policy and contextual authorization |
| Reliability | Bounded execution, retries and idempotency |
| Maintainability | Modular packages and service abstractions |
| Testability | Deterministic planner and dependency injection |
| Observability | Persistent audit and request correlation |
| Extensibility | Replaceable planners and service adapters |
| Reproducibility | Offline evaluation and CI test matrix |
| Availability | Controlled error handling |
| Scalability | Local persistence with future migration potential |

No formal throughput, availability or scalability benchmark
is claimed by this document.

---

## 23. Validation Scope

These records describe architectural decisions inferred from
the implementation and existing technical documentation.

The rationales are engineering interpretations rather than
historical records of measured architectural experiments.

Runtime behavior must be verified through automated tests,
controlled evaluation and deployment-specific assessment.

---

[README](../README.md) |
[System Architecture](architecture.md) |
[Low-Level Design](low-level-design.md) |
[Security Architecture](security.md) |
[Evaluation](evaluation.md)
