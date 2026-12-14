# Low-Level System Design

**Project:** Controlled Order Agent

**Version:** 2.0.0

**Author:** Amir Mohammad Mahmoudian

**Architecture:** Policy-Controlled Agentic System

---

## 1. Component Architecture

```mermaid
flowchart TB

    subgraph CLIENT["Presentation Layer"]
        GUI["PySide6 Desktop GUI"]
        WORKER["ApiCallThread"]
        ADAPTER["GuiAgentAdapter"]
        HTTP["ControlledAgentApiClient"]

        GUI --> WORKER
        WORKER --> ADAPTER
        ADAPTER --> HTTP
    end

    subgraph API["Application Interface"]
        FAST["FastAPI"]
        AUTH["Bearer Authentication"]
        RBAC["Role Authorization"]
        ROUTES["Agent Run Routes"]
        DI["Dependency Construction"]

        FAST --> AUTH --> RBAC --> ROUTES
        ROUTES --> DI
    end

    subgraph RUNTIME["Trusted Execution Boundary"]
        AGENT["ControlledOrderAgent"]
        STATE["AgentState"]
        POLICY["Policy Engine"]
        VALIDATE["Structured Validation"]
        APPROVAL["Approval Lifecycle"]
        LIMIT["Execution Step Budget"]

        AGENT --> STATE
        AGENT --> POLICY
        AGENT --> VALIDATE
        AGENT --> APPROVAL
        AGENT --> LIMIT
    end

    subgraph PLANNING["Planning Boundary"]
        BASE["BasePlanner"]
        RULE["RuleBasedPlanner"]
        LLM["Optional LLMPlanner"]
        DECISION["AgentDecision"]

        BASE --> RULE
        BASE --> LLM
        RULE --> DECISION
        LLM --> DECISION
    end

    subgraph TOOLS["Tool Execution"]
        LOOKUP["lookup_order - READ"]
        CREATE["create_ticket - WRITE"]
        ORDER["MockOrderService"]
        TICKET["PersistentTicketService"]

        LOOKUP --> ORDER
        CREATE --> TICKET
    end

    subgraph STORAGE["Persistence Layer"]
        RUNREPO["AgentRunRepository"]
        APPREPO["ApprovalRepository"]
        TICKETREPO["TicketRepository"]
        AUDITREPO["AuditRepository"]
        DB[("SQLite Database")]

        RUNREPO --> DB
        APPREPO --> DB
        TICKETREPO --> DB
        AUDITREPO --> DB
    end

    HTTP --> FAST
    DI --> AGENT

    AGENT --> BASE
    DECISION --> AGENT

    VALIDATE --> LOOKUP
    POLICY --> APPROVAL
    APPROVAL -->|"Authorized WRITE"| CREATE

    AGENT --> RUNREPO
    AGENT --> AUDITREPO
    APPROVAL --> APPREPO
    TICKET --> TICKETREPO

    classDef client fill:#334155,stroke:#94a3b8,color:#ffffff
    classDef api fill:#1e3a8a,stroke:#60a5fa,color:#ffffff
    classDef runtime fill:#4c1d95,stroke:#a78bfa,color:#ffffff
    classDef planner fill:#164e63,stroke:#22d3ee,color:#ffffff
    classDef tools fill:#78350f,stroke:#fbbf24,color:#ffffff
    classDef storage fill:#14532d,stroke:#4ade80,color:#ffffff

    class GUI,WORKER,ADAPTER,HTTP client
    class FAST,AUTH,RBAC,ROUTES,DI api
    class AGENT,STATE,POLICY,VALIDATE,APPROVAL,LIMIT runtime
    class BASE,RULE,LLM,DECISION planner
    class LOOKUP,CREATE,ORDER,TICKET tools
    class RUNREPO,APPREPO,TICKETREPO,AUDITREPO,DB storage
```

The API dependency factory constructs a persistent runtime
using RuleBasedPlanner.

LLMPlanner is an optional alternative implementation.
It is not the default planner selected by the API factory.

---

## 2. Package Responsibilities

| Package | Responsibility |
|---|---|
| api | HTTP interface, authentication, authorization |
| runtime | Controlled execution orchestration |
| domain | Typed decisions and execution state |
| planners | Interchangeable decision strategies |
| policy | Deterministic authorization rules |
| security | Input and output validation |
| tools | Controlled capability execution |
| services | Service interface abstractions |
| adapters | Mock and SQLite service implementations |
| persistence | Database and repository operations |
| observability | Operational audit events |
| client | HTTP client and GUI adaptation |
| desktop | Background API worker |

---

## 3. Planner Class Architecture

```mermaid
classDiagram

    class BasePlanner {
        <<abstract>>
        +decide(state) AgentDecision
    }

    class RuleBasedPlanner {
        +decide(state) AgentDecision
    }

    class LLMPlanner {
        +decide(state) AgentDecision
        -_safe_state(state) dict
        -_system_prompt() str
    }

    class ControlledOrderAgent {
        +run(user_message) AgentState
        +load_run(run_id)
        +resume_with_user_input(state, user_input)
        +resume_with_approval(state, approved)
        -_execute(state) AgentState
        -_persist_state(state)
        -_build_approval_context_hash(state)
        -_ensure_pending_approval(state)
        -_consume_write_approval(state)
    }

    class AgentDecision
    class AgentState

    BasePlanner <|-- RuleBasedPlanner
    BasePlanner <|-- LLMPlanner

    ControlledOrderAgent --> BasePlanner
    ControlledOrderAgent --> AgentState
    BasePlanner ..> AgentDecision
```

The planner produces a structured decision.

The runtime retains responsibility for execution,
policy enforcement, persistence and authorization.

---

## 4. Runtime Execution Model

```mermaid
flowchart TD

    A["Create or Resume Agent Run"] --> B["Load AgentState"]
    B --> C{"Execution budget available?"}

    C -->|No| ESC["Escalated"]
    C -->|Yes| D["Planner Decision"]

    D --> E{"Agent Action"}

    E -->|Request input| INPUT["Waiting for Input"]
    E -->|Lookup order| READ["READ Policy and Validation"]
    E -->|Request approval| APP["Approval Workflow"]
    E -->|Create ticket| WRITE["WRITE Policy and Authorization"]
    E -->|Respond or stop| DONE["Completed"]
    E -->|Escalate| ESC

    READ --> SERVICE["Order Service"]
    SERVICE --> VALID["Validate Tool Output"]
    VALID --> C

    APP --> WAIT["Waiting for Approval"]
    WRITE --> CHECK{"Authorization valid?"}

    CHECK -->|No| BLOCK["Blocked or Failed"]
    CHECK -->|Yes| CONSUME["Consume Approval"]
    CONSUME --> TICKET["Idempotent Ticket Creation"]
    TICKET --> DONE

    INPUT --> PERSIST["Persist State"]
    WAIT --> PERSIST
    DONE --> PERSIST
    BLOCK --> PERSIST
    ESC --> PERSIST
```

This diagram summarizes logical control paths.
It does not imply that every branch is a separate process.

The current maximum execution step budget is four.

---

## 5. Domain State Model

```mermaid
stateDiagram-v2

    [*] --> Received

    Received --> Planning

    Planning --> WaitingForInput
    WaitingForInput --> Planning: Additional input

    Planning --> ValidatingInput
    ValidatingInput --> LookingUpOrder
    LookingUpOrder --> ValidatingToolOutput
    ValidatingToolOutput --> Planning

    Planning --> WaitingForApproval

    WaitingForApproval --> Planning: Approved
    WaitingForApproval --> Done: Denied

    Planning --> CreatingTicket
    CreatingTicket --> Done

    Planning --> Done
    Planning --> Escalated
    Planning --> Failed

    CreatingTicket --> Failed

    Done --> [*]
    Failed --> [*]
    Escalated --> [*]
```

The state diagram is a simplified logical representation
of the AgentStatus lifecycle.

Persistent state enables workflows to continue across
independent API requests.

---

## 6. API Authorization Matrix

| Endpoint | Reader | Operator | Approver | Admin |
|---|---|---|---|---|
| POST /agent/runs | No | Yes | No | Yes |
| GET /agent/runs/{run_id} | Yes | Yes | Yes | Yes |
| POST /agent/runs/{run_id}/input | No | Yes | No | Yes |
| POST /agent/runs/{run_id}/approval | No | No | Yes | Yes |
| GET /agent/runs/{run_id}/audit | Yes | No | No | Yes |

Public operational probes:

- GET /health
- GET /ready

Authentication and role authorization are independent
from the runtime business policy.

Development mode may allow unauthenticated access when
credentials are not configured.

Production mode applies fail-closed authentication.

---

## 7. Persistent Data Model

```mermaid
erDiagram

    AGENT_RUNS ||--o{ APPROVALS : contains
    AGENT_RUNS ||--o{ AUDIT_EVENTS : records

    AGENT_RUNS {
        text run_id PK
        text user_message
        text latest_user_message
        text order_id
        text order_status
        integer days_delayed
        integer awaiting_approval
        integer human_approved
        text ticket_id
        integer steps
        text status
        integer finished
        integer awaiting_user_input
        text final_message
        text created_at
        text updated_at
    }

    APPROVALS {
        text approval_id PK
        text run_id FK
        text action
        text order_id
        text context_hash
        integer approved
        text requested_at
        text decided_at
        text consumed_at
    }

    TICKETS {
        text ticket_id PK
        text order_id
        text reason
        text idempotency_key UK
        text status
        text created_at
    }

    AUDIT_EVENTS {
        integer id PK
        text run_id FK
        integer step
        text event
        text detail
        text timestamp
    }
```

The current schema contains four persistent tables.

Approvals and audit events reference agent runs through
foreign keys with cascading deletion.

The ticket idempotency key has a unique constraint.

The agent run ticket_id is a logical reference.
The current schema does not declare it as a ticket foreign key.

---

## 8. Context-Bound Authorization

Approval context is represented by a deterministic
SHA-256 fingerprint.

The canonical payload contains:

```json
{
  "version": 1,
  "action": "create_ticket",
  "order_id": "8452",
  "order_status": "delayed",
  "days_delayed": 5
}
```

This payload is illustrative.

The implementation serializes the context using:

- Sorted JSON keys.
- Compact separators.
- ASCII escaping.
- UTF-8 encoding.
- SHA-256 hashing.

Mathematically:

$$
H=SHA256(UTF8(CanonicalJSON(Context)))
$$

The run identifier is checked separately by the approval
repository and is not included in this hash payload.

The fingerprint binds approval to the represented
execution context. It is not a digital signature.

---

## 9. Persistent Approval Lifecycle

```mermaid
stateDiagram-v2

    [*] --> Pending

    Pending --> Approved: Human approval
    Pending --> Denied: Human denial

    Approved --> Consumed: Valid context and atomic update

    Denied --> [*]
    Consumed --> [*]
```

These states are derived from approval fields and
timestamps rather than a separate status enum.

An approval cannot be consumed successfully unless
it is approved, context-matched and unconsumed.

---

## 10. Atomic Approval Consumption

The persistent authorization boundary uses a
conditional database update.

```sql
UPDATE approvals
SET consumed_at = CURRENT_TIMESTAMP
WHERE approval_id = ?
  AND run_id = ?
  AND action = ?
  AND order_id = ?
  AND context_hash = ?
  AND approved = 1
  AND consumed_at IS NULL;
```

A successful update consumes the authorization once.

If no matching row is updated, consumption fails.

The runtime blocks ticket creation when persistent
authorization cannot be validated or consumed.

This one-time database update does not constitute a
distributed transaction covering subsequent tool execution.

---

## 11. Controlled WRITE Sequence

```mermaid
sequenceDiagram

    actor H as Human Approver
    participant API as FastAPI
    participant R as Agent Runtime
    participant P as Policy Engine
    participant A as Approval Repository
    participant T as Ticket Service
    participant DB as SQLite

    H->>API: Submit approval decision
    API->>API: Authenticate and authorize role
    API->>R: Resume existing agent run

    R->>A: Persist approval decision
    A->>DB: Update approval record

    R->>P: Evaluate WRITE policy
    P-->>R: Policy decision

    alt Policy allows WRITE
        R->>R: Reconstruct context hash
        R->>A: Find approved unconsumed authorization
        R->>A: Consume matching approval
        A->>DB: Conditional atomic update

        alt Consumption succeeds
            R->>T: Create ticket with idempotency key
            T->>DB: Persist or retrieve logical ticket
            T-->>R: Ticket result
            R-->>API: Completed or failed state
        else Consumption fails
            R-->>API: Blocked WRITE
        end

    else Policy denies WRITE
        R-->>API: Controlled non-execution
    end

    API-->>H: Structured run response
```

The runtime consumes approval before ticket creation.

A later tool failure does not automatically restore
the spent approval.

---

## 12. Policy Decision Table

| Tool | Delay | Human Approval | Policy Decision |
|---|---|---|---|
| lookup_order | Any | Any | ALLOW |
| create_ticket | Missing | Any | DENY |
| create_ticket | 3 days or less | Any | DENY |
| create_ticket | More than 3 days | Missing or false | REQUIRE_APPROVAL |
| create_ticket | More than 3 days | True | ALLOW |
| Unknown tool | Any | Any | DENY |

ALLOW is not sufficient by itself to execute a persistent
WRITE operation.

The runtime must also satisfy validation and persistent
approval-consumption requirements.

---

## 13. Idempotency Design

Ticket creation derives a logical operation key:

```text
ticket:{order_id}:delay
```

The SQLite ticket schema enforces uniqueness of the key.

```mermaid
flowchart TD

    A["Authorized Ticket Request"] --> B["Derive Idempotency Key"]
    B --> C["Ticket Repository"]

    C --> D{"Existing Logical Ticket?"}

    D -->|Yes| E["Return Existing Ticket"]
    D -->|No| F["Create Ticket"]

    F --> G[("Unique Idempotency Key")]
    G --> H["Return Ticket Result"]
    E --> H
```

Approval consumption and ticket idempotency address
different failure classes.

Approval consumption prevents authorization reuse.

Idempotency prevents repeated creation of the same
logical ticket.

The key is based on order and issue type rather than
a unique request identifier.

---

## 14. Optional LLM Planning Boundary

```mermaid
flowchart LR

    subgraph LOCAL["Local Runtime"]
        STATE["AgentState"]
        SAFE["Safe-State Projection"]
        PARSE["Structured AgentDecision"]
        POLICY["Independent Runtime Policy"]

        STATE --> SAFE
        PARSE --> POLICY
    end

    subgraph EXTERNAL["Optional External Provider"]
        OPENAI["OpenAI Responses API"]
    end

    SAFE --> OPENAI
    OPENAI --> PARSE

    POLICY --> DECISION["Controlled Execution Decision"]
```

The optional planner calls the OpenAI Responses API
using structured AgentDecision output.

The default API runtime uses RuleBasedPlanner.

The restricted model payload includes user_message,
order_id, order_status, days_delayed, awaiting_approval,
human_approved, ticket_id, steps and status.

Internal service objects and repository objects
are excluded from this projection.

User messages and operational identifiers may still
contain sensitive business information.

The optional provider must not be treated as a
fully local execution environment.

---

## 15. Failure Semantics

| Failure | Control |
|---|---|
| Invalid API credential | Authentication rejection |
| Insufficient role | Authorization rejection |
| Unsupported tool | Policy denial |
| Invalid order identifier | Structured validation |
| Invalid order data | Output validation |
| Missing user input | Pause for additional input |
| Missing approval | Pause or block WRITE |
| Context mismatch | Reject persistent authorization |
| Consumed approval | Reject replay |
| Downstream WRITE failure | Mark failure without restoring approval |
| Execution budget exhausted | Escalation |
| Missing structured LLM decision | Planner failure |
| Transient READ failure | Bounded retry behavior |

---

## 16. Runtime Dependency Profiles

### Persistent API Runtime

The default API dependency factory constructs:

- RuleBasedPlanner.
- AgentRunRepository.
- ApprovalRepository.
- AuditRepository.
- TicketRepository.
- PersistentAuditLogger.
- PersistentTicketService.
- ControlledOrderAgent.

This is the main application profile.

### Direct Runtime Construction

ControlledOrderAgent can also be constructed without
a persistent approval repository.

In that configuration, the persistent consumption
helper does not enforce database-backed replay protection.

The persistent guarantees documented here therefore
apply to the correctly wired persistent runtime.

### Optional LLM Runtime

LLMPlanner implements the same planner interface.

It requires optional dependencies and explicit
configuration.

The default API factory does not automatically switch
to LLMPlanner merely because an API key is available.

---

## 17. Engineering Invariants

The persistent application is designed to enforce:

1. Planner proposals do not grant execution authority.
2. Unknown tools are denied.
3. READ and WRITE permissions are distinct.
4. WRITE eligibility is independently evaluated.
5. Sensitive WRITE operations require human approval.
6. Persistent approval must match execution context.
7. Approval consumption is one-time.
8. Ticket creation uses logical idempotency.
9. Runtime execution is bounded.
10. Operational events are auditable.

These are design invariants, not a formal security proof.

---

## 18. Known Architectural Limitations

- SQLite is the current persistence backend.
- External order retrieval uses a mock service.
- Ticket creation is a local persistent operation.
- Distributed workflow coordination is not implemented.
- Approval consumption and ticket creation are separate operations.
- Role authorization is not equivalent to full multi-tenant isolation.
- The API factory uses the deterministic planner by default.
- Optional LLM planning introduces external data transmission.
- Persistent authorization guarantees depend on runtime wiring.
- Production infrastructure security requires additional controls.

---

## 19. Source Traceability

| Design Area | Source |
|---|---|
| Runtime | src/controlled_agent/runtime/agent.py |
| Domain state | src/controlled_agent/domain/state.py |
| Domain contracts | src/controlled_agent/domain/schemas.py |
| API endpoints | src/controlled_agent/api/routes/agent.py |
| Authentication | src/controlled_agent/api/auth.py |
| Dependency wiring | src/controlled_agent/api/dependencies.py |
| Business policy | src/controlled_agent/policy/engine.py |
| Approval persistence | src/controlled_agent/persistence/repositories/approval.py |
| Ticket persistence | src/controlled_agent/persistence/repositories/ticket.py |
| Database schema | src/controlled_agent/persistence/schema.py |
| LLM integration | src/controlled_agent/planners/llm.py |
| HTTP reliability | src/controlled_agent/client/api_client.py |

This document is based on static source inspection.

No new regression-test results, load-test measurements,
or formal security guarantees are claimed.

---

[README](../README.md) |
[System Architecture](architecture.md) |
[Security Architecture](security.md) |
[Evaluation](evaluation.md)
