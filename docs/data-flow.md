# Data Flow and Execution Lifecycle

**Project:** Controlled Order Agent

**Version:** 2.0.0

**Author:** Amir Mohammad Mahmoudian

**Scope:** Application data flow, authorization lifecycle,
persistent state, service interactions and failure recovery.

---

## 1. End-to-End Data Flow

```mermaid
flowchart TB

    subgraph CLIENT["01 - Client Layer"]
        USER["User Request"]
        GUI["PySide6 Desktop Client"]
        HTTP["HTTP Client"]
        USER --> GUI --> HTTP
    end

    subgraph ACCESS["02 - API Trust Boundary"]
        API["FastAPI"]
        AUTH["Bearer Authentication"]
        RBAC["Role Authorization"]
        VALID["Request Schema Validation"]
        API --> AUTH --> RBAC --> VALID
    end

    subgraph ENGINE["03 - Agent Execution"]
        RUNTIME["ControlledOrderAgent"]
        STATE["AgentState"]
        PLANNER["Planning Strategy"]
        DECISION["AgentDecision"]
        POLICY["Independent Policy"]
        ACTION{"Action Type?"}

        RUNTIME --> STATE
        STATE --> PLANNER
        PLANNER --> DECISION
        DECISION --> RUNTIME
        RUNTIME --> POLICY --> ACTION
    end

    subgraph READ["04 - READ Execution"]
        ID["Order ID Validation"]
        LOOKUP["Order Lookup"]
        SERVICE["Mock Order Service"]
        OUTPUT["Tool Output Validation"]

        ID --> LOOKUP --> SERVICE --> OUTPUT
    end

    subgraph WRITE["05 - WRITE Authorization"]
        ELIGIBLE{"Eligible Order?"}
        APPROVAL["Human Approval"]
        CONTEXT["Context Verification"]
        CONSUME["One-Time Consumption"]
        TICKET["Idempotent Ticket Service"]

        ELIGIBLE -->|Yes| APPROVAL
        APPROVAL --> CONTEXT --> CONSUME --> TICKET
    end

    subgraph STORE["06 - Persistent Storage"]
        RUNS[("Agent Runs")]
        APPROVALS[("Approvals")]
        TICKETS[("Tickets")]
        AUDIT[("Audit Events")]
    end

    subgraph RESPONSE["07 - Response Layer"]
        RESULT["Structured AgentRunResponse"]
        DISPLAY["GUI State and Audit View"]
        RESULT --> DISPLAY
    end

    HTTP --> API
    VALID --> RUNTIME

    ACTION -->|READ| ID
    ACTION -->|WRITE| ELIGIBLE
    ACTION -->|Respond or Stop| RESULT

    OUTPUT --> STATE

    ELIGIBLE -->|No| RESULT
    TICKET --> RESULT

    STATE --> RUNS
    APPROVAL --> APPROVALS
    CONSUME --> APPROVALS
    TICKET --> TICKETS

    RUNTIME --> AUDIT
    POLICY --> AUDIT
    CONSUME --> AUDIT

    classDef client fill:#334155,stroke:#94a3b8,color:#ffffff
    classDef access fill:#1e3a8a,stroke:#60a5fa,color:#ffffff
    classDef runtime fill:#4c1d95,stroke:#a78bfa,color:#ffffff
    classDef read fill:#164e63,stroke:#22d3ee,color:#ffffff
    classDef write fill:#78350f,stroke:#fbbf24,color:#ffffff
    classDef storage fill:#14532d,stroke:#4ade80,color:#ffffff

    class USER,GUI,HTTP client
    class API,AUTH,RBAC,VALID access
    class RUNTIME,STATE,PLANNER,DECISION,POLICY,ACTION runtime
    class ID,LOOKUP,SERVICE,OUTPUT read
    class ELIGIBLE,APPROVAL,CONTEXT,CONSUME,TICKET write
    class RUNS,APPROVALS,TICKETS,AUDIT,RESULT,DISPLAY storage
```

This diagram represents logical data flow rather than
independently deployed microservices.

The persistent API runtime is the primary application profile.

---

## 2. Application Data Contracts

| Contract | Producer | Consumer |
|---|---|---|
| CreateAgentRunRequest | HTTP client | FastAPI routes |
| AgentInputRequest | HTTP client | Resume workflow |
| AgentApprovalRequest | Authorized API client | Approval workflow |
| AgentState | Runtime and persistence | Planner and runtime |
| AgentDecision | Planner | ControlledOrderAgent |
| LookupOrderInput | Runtime | Order tool |
| LookupOrderOutput | Validated order service | Runtime |
| CreateTicketInput | Runtime | Ticket tool |
| CreateTicketOutput | Ticket service | Runtime |
| AgentRunResponse | API response mapper | HTTP client |
| AuditEvent | Runtime audit logger | Audit repository |
| AuditEventResponse | API layer | Authorized audit client |

Pydantic schemas define structured boundaries between
application components.

The public API response is distinct from the internal
runtime state.

---

## 3. API Request Lifecycle

```mermaid
sequenceDiagram

    actor C as Client
    participant API as FastAPI
    participant AUTH as Authentication
    participant ROLE as Role Authorization
    participant R as Agent Runtime
    participant DB as SQLite

    C->>API: HTTP request

    API->>API: Establish request correlation
    API->>AUTH: Validate credential

    alt Invalid credential
        AUTH-->>C: 401 Unauthorized
    else Authenticated
        AUTH->>ROLE: Resolve permitted role

        alt Insufficient role
            ROLE-->>C: 403 Forbidden
        else Authorized
            ROLE->>R: Authorized domain request
            R->>DB: Read or persist execution state
            R-->>API: Domain result
            API-->>C: Structured response and request ID
        end
    end
```

Authentication, role authorization and business policy
address different security responsibilities.

Production authentication is designed to fail closed.

Development configuration may permit unauthenticated
access when credentials are not configured.

---

## 4. Agent Run Initialization

```mermaid
flowchart TD

    A["POST /agent/runs"] --> B["Request Validation"]
    B --> C["Construct AgentState"]
    C --> D["Assign Run Identity"]
    D --> E["Persist Initial State"]
    E --> F["Controlled Execution"]
    F --> G{"Execution Outcome"}

    G -->|Additional input required| H["WAITING_FOR_INPUT"]
    G -->|Approval required| I["WAITING_FOR_APPROVAL"]
    G -->|Successful completion| J["DONE"]
    G -->|Failure| K["FAILED"]
    G -->|Execution limit| L["ESCALATED"]

    H --> M["Persist Resulting State"]
    I --> M
    J --> M
    K --> M
    L --> M

    M --> N["AgentRunResponse"]
```

Every run has an associated execution state.

The state records relevant order information, execution
progress, approval requirements and final outcome.

---

## 5. Multi-Turn Input Lifecycle

```mermaid
sequenceDiagram

    actor U as User
    participant API as FastAPI
    participant R as Runtime
    participant P as Planner
    participant DB as AgentRunRepository

    U->>API: Where is my order?
    API->>R: Create run
    R->>P: Decide next action
    P-->>R: Request missing order ID
    R->>DB: Save waiting state
    R-->>U: Additional input required

    U->>API: Submit order ID
    API->>DB: Load existing run
    API->>R: Resume with user input
    R->>P: Decide next action
    P-->>R: Propose order lookup
    R->>R: Validate and execute
    R->>DB: Save resulting state
    R-->>U: Order information
```

The run identifier connects independent API requests
to the same persistent workflow.

The diagram is illustrative and does not represent
a newly executed test.

---

## 6. Planner Data Flow

```mermaid
flowchart LR

    A["AgentState"] --> B{"Configured Planner"}

    B -->|Default| C["RuleBasedPlanner"]
    B -->|Optional| D["LLMPlanner"]

    D --> E["Restricted State Projection"]
    E --> F["OpenAI Responses API"]
    F --> G["Structured Response Parsing"]

    C --> H["AgentDecision"]
    G --> H

    H --> I["Controlled Runtime"]
    I --> J["Policy and Validation"]
```

The default API runtime uses RuleBasedPlanner.

LLMPlanner is an optional alternative requiring
explicit construction and configuration.

Planner output does not confer execution authority.

---

## 7. READ Tool Data Flow

```mermaid
flowchart TD

    A["Lookup Order Proposal"]
    A --> B["Tool Allowlist"]
    B --> C["READ Policy"]
    C --> D["Validate Order Identifier"]
    D --> E["LookupOrderInput"]
    E --> F["Order Service"]
    F --> G["Raw Service Result"]
    G --> H["Sanitize and Validate Output"]

    H --> I{"Accepted Output?"}

    I -->|Yes| J["LookupOrderOutput"]
    I -->|No| K["Controlled Failure"]

    J --> L["Update AgentState"]
    L --> M["Continue Planning"]

    K --> N["Failure or Escalation"]
```

The READ workflow retrieves order information without
creating persistent business tickets.

Runtime state and operational audit records may still
be updated during READ execution.

---

## 8. WRITE Policy Data Flow

```mermaid
flowchart TD

    A["Ticket Creation Proposal"]
    A --> B{"Registered WRITE Tool?"}

    B -->|No| DENY["DENY"]
    B -->|Yes| C{"Validated delay greater than 3 days?"}

    C -->|No| DENY
    C -->|Yes| D{"Human approval available?"}

    D -->|No| WAIT["REQUIRE_APPROVAL"]
    D -->|Yes| ALLOW["Policy ALLOW"]

    ALLOW --> E{"Persistent authorization valid?"}

    E -->|No| BLOCK["Block WRITE"]
    E -->|Yes| F["Consume Approval"]

    F --> G{"Consumption successful?"}

    G -->|No| BLOCK
    G -->|Yes| H["Execute Ticket Tool"]

    classDef deny fill:#7f1d1d,stroke:#f87171,color:#ffffff
    classDef wait fill:#78350f,stroke:#fbbf24,color:#ffffff
    classDef allow fill:#14532d,stroke:#4ade80,color:#ffffff

    class DENY,BLOCK deny
    class WAIT wait
    class ALLOW,H allow
```

A policy ALLOW decision alone does not replace
persistent approval verification and consumption.

This flow describes the correctly configured
persistent runtime.

---

## 9. Context-Bound Approval Data

Persistent approval records contain the information
required to associate human authorization with an
execution context.

Representative fields:

| Field | Responsibility |
|---|---|
| approval_id | Authorization record identity |
| run_id | Associated agent execution |
| action | Authorized capability |
| order_id | Associated order |
| context_hash | Deterministic context fingerprint |
| approved | Recorded human decision |
| requested_at | Approval request timestamp |
| decided_at | Decision timestamp |
| consumed_at | Authorization consumption timestamp |

The runtime reconstructs the expected context before
the sensitive WRITE boundary.

Context matching is distinct from API role authorization.

---

## 10. Approval Consumption Lifecycle

```mermaid
flowchart TD

    A["Approved Record"]
    A --> B["Match Run"]
    B --> C["Match Action"]
    C --> D["Match Order"]
    D --> E["Match Context Fingerprint"]
    E --> F["Check Unconsumed State"]
    F --> G["Conditional Database Update"]

    G --> H{"Authorization consumed?"}

    H -->|Yes| I["Proceed to WRITE"]
    H -->|No| J["Reject Execution"]
```

Successful authorization consumption is a one-time operation.

A downstream ticket-creation failure does not
automatically restore the approval.

---

## 11. Approval Replay Protection

```mermaid
sequenceDiagram

    participant R1 as Execution Attempt 1
    participant R2 as Execution Attempt 2
    participant A as ApprovalRepository
    participant DB as SQLite

    R1->>A: Consume matching authorization
    A->>DB: Conditional update
    DB-->>A: Successful consumption
    A-->>R1: Authorized

    R2->>A: Reuse same authorization
    A->>DB: Conditional update
    DB-->>A: No eligible unconsumed record
    A-->>R2: Rejected
```

The diagram describes the intended one-time
consumption behavior.

It does not establish an exactly-once guarantee
for the complete distributed business operation.

---

## 12. Ticket Idempotency Data Flow

```mermaid
flowchart TD

    A["Authorized Ticket Request"]
    A --> B["Logical Idempotency Key"]
    B --> C["TicketRepository"]

    C --> D{"Existing Equivalent Ticket?"}

    D -->|Yes| E["Retrieve Existing Ticket"]
    D -->|No| F["Attempt Persistent Creation"]

    F --> G[("Unique Idempotency Constraint")]

    G --> H["Resolve Ticket Result"]
    E --> H

    H --> I["CreateTicketOutput"]
    I --> J["Update AgentState"]
```

A representative logical key is:

```text
ticket:8452:delay
```

Approval replay protection prevents reuse of authorization.

Ticket idempotency prevents repeated creation of an
equivalent logical ticket.

These are complementary but distinct controls.

---

## 13. Persistence Architecture

```mermaid
flowchart LR

    STATE["AgentState"] --> RUN["AgentRunRepository"]
    APPROVAL["Approval Context"] --> APP["ApprovalRepository"]
    TICKET["Ticket Data"] --> TKT["TicketRepository"]
    EVENT["AuditEvent"] --> AUD["AuditRepository"]

    RUN --> DB[("SQLite Database")]
    APP --> DB
    TKT --> DB
    AUD --> DB

    DB --> RELOAD["Run Reconstruction"]
    RELOAD --> STATE
```

The persistence layer supports independent HTTP requests
within the same logical agent workflow.

Persistent application state does not imply distributed
workflow orchestration or automatic crash recovery.

---

## 14. Persistent Audit Data Flow

```mermaid
flowchart TD

    A["Request Received"] --> L["Audit Logger"]
    B["Planner Decision"] --> L
    C["Policy Evaluation"] --> L
    D["Tool Invocation"] --> L
    E["Approval Decision"] --> L
    F["Approval Consumption"] --> L
    G["Execution Result"] --> L
    H["Runtime Failure"] --> L

    L --> R["AuditRepository"]
    R --> DB[("Audit Events")]

    DB --> API["Authorized Audit Endpoint"]
    API --> VIEW["Client Audit View"]
```

Audit events support operational traceability.

The audit mechanism records application events rather
than private model reasoning.

The database is not established as immutable or
cryptographically tamper-evident storage.

---

## 15. Failure Recovery Architecture

```mermaid
flowchart TD

    A["Execution Failure"] --> B{"Failure Type"}

    B -->|Transient READ failure| C{"Retry budget available?"}
    B -->|Invalid input| D["Reject or Request Input"]
    B -->|Invalid authorization| E["Block WRITE"]
    B -->|Provider failure| F["Controlled Failure"]
    B -->|Execution budget exhausted| G["Escalate"]

    C -->|Yes| H["Bounded Retry"]
    C -->|No| F

    H --> I["Re-evaluate Result"]

    D --> J["Persist Resulting State"]
    E --> J
    F --> J
    G --> J
    I --> J
```

HTTP POST operations are not automatically retried
by the client.

If a network failure makes a POST outcome uncertain,
the caller may need to inspect persisted run state.

---

## 16. HTTP Endpoint Data Ownership

| Endpoint | Primary Responsibility | Persistent Data |
|---|---|---|
| GET /health | Process health | None required |
| GET /ready | Dependency readiness | Database readiness |
| POST /agent/runs | Create and execute run | Agent state |
| GET /agent/runs/{run_id} | Retrieve execution state | Agent state |
| POST /agent/runs/{run_id}/input | Resume workflow | Updated state |
| POST /agent/runs/{run_id}/approval | Record approval and resume | Approval and run state |
| GET /agent/runs/{run_id}/audit | Retrieve operational trace | Audit events |

The endpoint matrix describes primary ownership.

Runtime execution may additionally create audit events,
approval records and authorized ticket records.

---

## 17. Data Trust Boundaries

| Data Source | Required Control |
|---|---|
| User input | Structured request validation |
| HTTP credential | Authentication |
| Requested endpoint | Role authorization |
| Planner decision | Runtime policy |
| Order identifier | Identifier validation |
| External tool output | Sanitization and schema validation |
| Human approval | Context-bound authorization |
| Approved WRITE | One-time persistent consumption |
| Ticket creation | Logical idempotency |
| Audit retrieval | Authorized API access |

The system reduces trust in upstream proposals by
applying independent downstream controls.

---

## 18. External Provider Data Flow

The optional OpenAI planner receives a restricted
projection of operational state.

```mermaid
flowchart LR

    subgraph LOCAL["Local Application"]
        STATE["AgentState"]
        SAFE["Restricted Projection"]
        DECISION["AgentDecision"]
        RUNTIME["Trusted Runtime"]

        STATE --> SAFE
        DECISION --> RUNTIME
    end

    subgraph REMOTE["External Service"]
        LLM["OpenAI Responses API"]
    end

    SAFE -->|"Selected operational fields"| LLM
    LLM -->|"Structured planning response"| DECISION
```

Service objects, database connections and repository
objects are excluded from the intended model payload.

User messages and operational identifiers may still
contain sensitive information.

External provider use therefore requires an appropriate
data-handling policy.

---

## 19. Data Integrity and Reliability Boundaries

| Property | Mechanism | Limitation |
|---|---|---|
| Schema integrity | Pydantic validation | Semantic correctness not guaranteed |
| Run continuity | SQLite persistence | No distributed orchestration |
| Approval binding | Context fingerprint | Limited to represented fields |
| Replay protection | Conditional consumption | Depends on persistent runtime wiring |
| Ticket uniqueness | Idempotency constraint | Logical key granularity |
| API access | Bearer credentials and RBAC | No established tenant isolation |
| Auditability | Persistent operational events | Not immutable storage |
| Recovery | Bounded retries and state inspection | Ambiguous external failures |

---

## 20. Source Traceability

| Data Flow | Source File |
|---|---|
| Application routes | src/controlled_agent/api/routes/agent.py |
| API schemas | src/controlled_agent/api/schemas.py |
| Runtime execution | src/controlled_agent/runtime/agent.py |
| Domain contracts | src/controlled_agent/domain/schemas.py |
| State management | src/controlled_agent/domain/state.py |
| Business policy | src/controlled_agent/policy/engine.py |
| Input and output validation | src/controlled_agent/security/validation.py |
| Approval data | src/controlled_agent/persistence/repositories/approval.py |
| Ticket data | src/controlled_agent/persistence/repositories/ticket.py |
| Run persistence | src/controlled_agent/persistence/repositories/agent_run.py |
| Audit persistence | src/controlled_agent/persistence/repositories/audit.py |
| Database schema | src/controlled_agent/persistence/schema.py |
| Client operations | src/controlled_agent/client/api_client.py |

---

## 21. Validation Scope

This document is based on the supplied implementation
and existing project documentation.

The diagrams represent logical component interactions
and are not captured runtime traces.

No new benchmark, throughput measurement or formal
security guarantee is claimed.

---

[README](../README.md) |
[System Architecture](architecture.md) |
[Low-Level Design](low-level-design.md) |
[Engineering Decisions](design-decisions.md) |
[Security Architecture](security.md) |
[Evaluation](evaluation.md)
