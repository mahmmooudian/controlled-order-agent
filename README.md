<div align="center">

# Controlled Order Agent

### Governed Agentic AI | Policy-Controlled Execution | Human-in-the-Loop

![Python](https://img.shields.io/badge/Python-3.10--3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge)
![OpenAI](https://img.shields.io/badge/OpenAI-Optional-412991?style=for-the-badge&logo=openai)
![Qt](https://img.shields.io/badge/PySide6-41CD52?style=for-the-badge&logo=qt&logoColor=white)

![Version](https://img.shields.io/badge/version-2.0.0-blue)
![Architecture](https://img.shields.io/badge/architecture-governed_agent-purple)
![License](https://img.shields.io/github/license/mahmmooudian/controlled-order-agent)
![CI](https://github.com/mahmmooudian/controlled-order-agent/actions/workflows/ci.yml/badge.svg)

**Intelligence without unrestricted authority.**

A production-oriented reference implementation of a governed AI
agent featuring independent policy enforcement, context-bound
human authorization, persistent execution state, replay protection,
idempotency, role-based API access and operational auditability.

[Architecture](#high-level-architecture) |
[Security](#security-architecture) |
[API](#api-reference) |
[Evaluation](#evaluation-and-testing) |
[Documentation](#engineering-documentation) |
[Installation](#quick-start)

</div>

---

## Executive Summary

Controlled Order Agent demonstrates how an AI agent can interact
with application tools while maintaining explicit boundaries
between reasoning, authorization and execution.

The system is built around a fundamental architectural principle:

> The planner proposes. The runtime authorizes and executes.

The project implements an order-support workflow in which
an agent retrieves order information and may propose a
support ticket for an eligible delayed order.

Sensitive WRITE operations require human approval and,
in the persistent API runtime, context verification and
one-time authorization consumption.

### Core Engineering Capabilities

| Capability | Implementation |
|---|---|
| Agent orchestration | ControlledOrderAgent runtime |
| Planning | Deterministic and optional LLM planners |
| API | FastAPI |
| Authentication | Bearer credentials |
| Authorization | Role-based access control |
| Governance | Independent deterministic policy |
| Human oversight | Context-bound approval |
| Replay protection | Atomic approval consumption |
| Idempotency | Unique logical ticket key |
| Persistence | SQLite repositories |
| Observability | Persistent audit events |
| Desktop application | PySide6 HTTP client |
| Evaluation | Deterministic scenario runner |
| Continuous integration | GitHub Actions |

---

## Engineering Problem

Unrestricted tool-calling agents can introduce significant
application risks:

- Unauthorized state changes.
- Incorrect or malicious planner decisions.
- Replayed human approvals.
- Duplicate business operations.
- Unbounded execution loops.
- Malformed external tool results.
- Unobservable execution failures.
- Excessive application privileges.

Controlled Order Agent addresses these risks through
independent runtime controls rather than relying exclusively
on language-model instructions.

```mermaid
flowchart LR
    subgraph BASIC["Unrestricted Agent Pattern"]
        A["User"] --> B["LLM"]
        B --> C["Direct Tool Execution"]
    end

    subgraph CONTROLLED["Governed Agent Pattern"]
        D["User"] --> E["Planner"]
        E --> F["Structured Proposal"]
        F --> G["Policy and Validation"]
        G --> H["Authorization"]
        H --> I["Controlled Execution"]
        I --> J["Audit"]
    end

    classDef unsafe fill:#7f1d1d,stroke:#f87171,color:#ffffff
    classDef safe fill:#14532d,stroke:#4ade80,color:#ffffff

    class C unsafe
    class G,H,I,J safe
```

The goal is bounded, useful autonomy rather than maximum autonomy.

---

## High-Level Architecture

```mermaid
flowchart TB

    subgraph CLIENT["01 - Client Layer"]
        USER["User"]
        GUI["PySide6 Desktop Application"]
        WORKER["Background API Worker"]
        CLIENTAPI["HTTP Client"]

        USER --> GUI --> WORKER --> CLIENTAPI
    end

    subgraph API["02 - Application Trust Boundary"]
        FASTAPI["FastAPI"]
        AUTH["Bearer Authentication"]
        RBAC["Role-Based Authorization"]
        ROUTES["Agent Run Endpoints"]

        FASTAPI --> AUTH --> RBAC --> ROUTES
    end

    subgraph PLANNER["03 - Planning Layer"]
        BASE["BasePlanner"]
        RULE["RuleBasedPlanner - Default"]
        LLM["LLMPlanner - Optional"]
        DECISION["Structured AgentDecision"]

        BASE --> RULE
        BASE --> LLM
        RULE --> DECISION
        LLM --> DECISION
    end

    subgraph RUNTIME["04 - Trusted Execution Runtime"]
        AGENT["ControlledOrderAgent"]
        STATE["AgentState"]
        POLICY["Independent Policy Engine"]
        VALIDATE["Structured Validation"]
        BUDGET["Bounded Execution Budget"]

        AGENT --> STATE
        AGENT --> POLICY
        AGENT --> VALIDATE
        AGENT --> BUDGET
    end

    subgraph GOVERNANCE["05 - Tool Governance"]
        ACTION{"Action Classification"}
        READ["READ - lookup_order"]
        ELIGIBLE{"WRITE Eligibility"}
        HUMAN["Human Approval"]
        CONTEXT["Approval Context Verification"]
        CONSUME["Atomic Approval Consumption"]
        WRITE["WRITE - create_ticket"]
        BLOCK["Blocked Execution"]

        ACTION -->|READ| READ
        ACTION -->|WRITE| ELIGIBLE

        ELIGIBLE -->|Eligible| HUMAN
        ELIGIBLE -->|Ineligible| BLOCK

        HUMAN --> CONTEXT
        CONTEXT --> CONSUME
        CONSUME -->|Authorized| WRITE
        CONSUME -->|Rejected| BLOCK
    end

    subgraph SERVICES["06 - Service Adapters"]
        ORDER["MockOrderService"]
        TICKET["PersistentTicketService"]
        AUDIT["PersistentAuditLogger"]
    end

    subgraph DATA["07 - Persistence Layer"]
        RUNS[("Agent Runs")]
        APPROVALS[("Approvals")]
        TICKETS[("Tickets")]
        EVENTS[("Audit Events")]
        DB[("SQLite")]

        RUNS --> DB
        APPROVALS --> DB
        TICKETS --> DB
        EVENTS --> DB
    end

    subgraph EXTERNAL["Optional External Provider"]
        OPENAI["OpenAI Responses API"]
    end

    CLIENTAPI --> FASTAPI
    ROUTES --> AGENT

    AGENT --> BASE
    DECISION --> AGENT

    LLM <-->|Structured planning| OPENAI

    POLICY --> ACTION
    VALIDATE --> ACTION

    READ --> ORDER
    ORDER --> VALIDATE

    WRITE --> TICKET
    TICKET --> STATE

    AGENT --> RUNS
    HUMAN --> APPROVALS
    CONSUME --> APPROVALS
    TICKET --> TICKETS

    AGENT --> AUDIT
    AUDIT --> EVENTS

    classDef client fill:#334155,stroke:#94a3b8,color:#ffffff
    classDef api fill:#1e3a8a,stroke:#60a5fa,color:#ffffff
    classDef planner fill:#164e63,stroke:#22d3ee,color:#ffffff
    classDef runtime fill:#4c1d95,stroke:#a78bfa,color:#ffffff
    classDef governance fill:#78350f,stroke:#fbbf24,color:#ffffff
    classDef storage fill:#14532d,stroke:#4ade80,color:#ffffff
    classDef blocked fill:#7f1d1d,stroke:#f87171,color:#ffffff

    class USER,GUI,WORKER,CLIENTAPI client
    class FASTAPI,AUTH,RBAC,ROUTES api
    class BASE,RULE,LLM,DECISION,OPENAI planner
    class AGENT,STATE,POLICY,VALIDATE,BUDGET runtime
    class ACTION,READ,ELIGIBLE,HUMAN,CONTEXT,CONSUME,WRITE governance
    class ORDER,TICKET,AUDIT,RUNS,APPROVALS,TICKETS,EVENTS,DB storage
    class BLOCK blocked
```

The architecture represents logical application components,
not independently deployed microservices.

The default API runtime uses the deterministic planner
and persistent SQLite adapters.

[Detailed System Architecture](docs/architecture.md) |
[Low-Level Design](docs/low-level-design.md)

---

## Agent Execution Model

```mermaid
flowchart LR
    A["Reason"] --> B["Propose"]
    B --> C["Validate"]
    C --> D["Authorize"]
    D --> E["Execute"]
    E --> F["Observe"]
    F --> G["Respond"]
    G --> H["Record"]
```

| Stage | Responsibility |
|---|---|
| Reason | Interpret the user request |
| Propose | Construct a structured AgentDecision |
| Validate | Enforce accepted data contracts |
| Authorize | Evaluate policy and approval |
| Execute | Invoke the permitted capability |
| Observe | Process tool results |
| Respond | Return structured execution state |
| Record | Preserve operational audit events |

Audit events are recorded throughout execution,
not exclusively after the final response.

---

## Planner Architecture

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
    }

    class ControlledOrderAgent {
        +run()
        +load_run()
        +resume_with_user_input()
        +resume_with_approval()
    }

    class AgentDecision
    class AgentState

    BasePlanner <|-- RuleBasedPlanner
    BasePlanner <|-- LLMPlanner

    ControlledOrderAgent --> BasePlanner
    ControlledOrderAgent --> AgentState
    BasePlanner ..> AgentDecision
```

### Deterministic Planner

RuleBasedPlanner is the default planning implementation.

It supports offline execution, predictable behavior
and reproducible security evaluation.

### Optional LLM Planner

LLMPlanner uses the OpenAI Responses API to produce
structured AgentDecision objects.

Its responsibilities are limited to planning.

The external model does not directly receive database
connections, repository objects or tool execution authority.

The optional planner requires explicit configuration.

Providing an OpenAI API key does not automatically change
the default planner selected by the API factory.

---

## Tool Governance

The runtime exposes two representative capabilities.

| Tool | Permission | Purpose |
|---|---|---|
| lookup_order | READ | Retrieve order information |
| create_ticket | WRITE | Create a support ticket |

READ operations do not create business tickets, although
they may update execution state and operational audit records.

WRITE operations require stronger authorization controls.

### Business Policy

| Condition | Policy Outcome |
|---|---|
| Unknown tool | DENY |
| Registered READ operation | ALLOW |
| Missing order delay | DENY WRITE |
| Order delayed by 3 days or less | DENY WRITE |
| Delay greater than 3 days without approval | REQUIRE_APPROVAL |
| Eligible delay with approval | ALLOW, subject to further runtime checks |

```mermaid
flowchart TD

    A["Tool Proposal"] --> B{"Registered Tool?"}

    B -->|No| DENY["DENY"]
    B -->|Yes| C{"READ or WRITE?"}

    C -->|READ| R["Validate and Retrieve"]
    C -->|WRITE| D{"Delay greater than 3 days?"}

    D -->|No| DENY
    D -->|Yes| E{"Human Approval?"}

    E -->|No| WAIT["Request Approval"]
    E -->|Yes| F["Verify Persistent Context"]

    F --> G{"Consume Authorization?"}
    G -->|No| DENY
    G -->|Yes| W["Idempotent Ticket Creation"]

    classDef denied fill:#7f1d1d,stroke:#f87171,color:#ffffff
    classDef allowed fill:#14532d,stroke:#4ade80,color:#ffffff

    class DENY denied
    class R,W allowed
```

A policy ALLOW decision does not replace persistent
approval-context verification or consumption.

---

## Human-in-the-Loop Authorization

The persistent runtime binds approval to the associated
execution context.

```mermaid
stateDiagram-v2
    [*] --> Pending

    Pending --> Approved: Explicit human approval
    Pending --> Denied: Explicit human denial

    Approved --> Consumed: Valid context and atomic update

    Denied --> [*]
    Consumed --> [*]
```

### Context Binding

Approval records associate:

- Run identifier.
- Authorized action.
- Order identifier.
- Context fingerprint.
- Human decision.
- Request and decision timestamps.
- Consumption timestamp.

The context fingerprint is derived using SHA-256 over
a deterministic serialized representation.

$$
H=SHA256(UTF8(CanonicalJSON(Context)))
$$

The run identifier is verified separately.

A context fingerprint is not a digital signature.

### Consume-Before-WRITE

```mermaid
sequenceDiagram

    actor H as Human Approver
    participant API as FastAPI
    participant R as Runtime
    participant P as Policy
    participant A as ApprovalRepository
    participant T as TicketService
    participant DB as SQLite

    H->>API: Submit approval
    API->>API: Authenticate and authorize
    API->>R: Resume existing run

    R->>A: Persist decision
    R->>P: Evaluate WRITE eligibility

    P-->>R: Policy decision

    alt Policy allows WRITE

        R->>A: Verify exact execution context
        R->>A: Consume matching authorization
        A->>DB: Conditional atomic update

        alt Authorization consumed
            R->>T: Create idempotent ticket
            T->>DB: Persist or retrieve ticket
            T-->>R: Ticket result
        else Invalid or replayed approval
            R->>R: Block WRITE
        end

    else Policy denies WRITE
        R->>R: Block WRITE
    end

    R-->>API: Persisted run outcome
    API-->>H: Structured response
```

The approval is consumed before the side effect.

If the downstream operation fails, the approval remains
spent rather than automatically becoming reusable.

This design prioritizes authorization safety over
automatic execution recovery.

It does not provide an exactly-once distributed transaction.

---

## Persistent Execution State

```mermaid
stateDiagram-v2

    [*] --> Received

    Received --> Planning

    Planning --> WaitingForInput
    WaitingForInput --> Planning: Additional input

    Planning --> LookingUpOrder
    LookingUpOrder --> ValidatingToolOutput
    ValidatingToolOutput --> Planning

    Planning --> WaitingForApproval
    WaitingForApproval --> Planning: Approved
    WaitingForApproval --> Done: Denied

    Planning --> CreatingTicket
    CreatingTicket --> Done

    Planning --> Done
    Planning --> Failed
    Planning --> Escalated

    CreatingTicket --> Failed

    Done --> [*]
    Failed --> [*]
    Escalated --> [*]
```

This is a simplified logical representation of the
AgentStatus lifecycle.

The SQLite persistence layer allows independent HTTP
requests to continue the same agent run.

---

## Persistence Architecture

```mermaid
flowchart TB

    A["ControlledOrderAgent"] --> B["AgentRunRepository"]
    A --> C["ApprovalRepository"]
    A --> D["PersistentAuditLogger"]

    D --> E["AuditRepository"]

    F["PersistentTicketService"] --> G["TicketRepository"]

    B --> H[("agent_runs")]
    C --> I[("approvals")]
    E --> J[("audit_events")]
    G --> K[("tickets")]

    H --> DB[("SQLite Database")]
    I --> DB
    J --> DB
    K --> DB
```

| Entity | Responsibility |
|---|---|
| agent_runs | Persistent workflow state |
| approvals | Context-bound authorization records |
| tickets | Idempotent business operations |
| audit_events | Operational execution records |

Default database path:

```text
data/controlled_agent.db
```

Configurable through `CONTROLLED_AGENT_DB`.

### Repository Pattern

Dedicated repositories isolate persistence responsibilities
from runtime orchestration and service abstractions.

The current backend is SQLite.

Distributed database coordination and high-concurrency
production scaling remain outside the current scope.

---

## Reliability Engineering

### Idempotency

Ticket creation derives a stable logical operation key.

```text
ticket:8452:delay
```

The persistence schema enforces uniqueness of the key.

```mermaid
flowchart TD

    A["Authorized Ticket Request"] --> B["Logical Idempotency Key"]

    B --> C{"Existing Logical Ticket?"}

    C -->|Yes| D["Return Existing Ticket"]
    C -->|No| E["Create Persistent Ticket"]

    E --> F[("Unique Key Constraint")]
    F --> G["Ticket Result"]

    D --> G
```

Approval replay protection and idempotency address
different failure classes.

Replay protection prevents repeated authorization consumption.

Idempotency prevents duplicate equivalent business tickets.

### Operation-Aware Retries

| Operation | Reliability Strategy |
|---|---|
| HTTP GET | Selected transient failures may retry |
| HTTP POST | No automatic client retry |
| Order lookup | Bounded retry for transient timeout |
| Ticket creation | Persistent idempotency |
| Approval consumption | Conditional atomic update |
| Runtime loop | Finite execution budget |

### Execution Budget

```text
MAX_STEPS = 4
```

The runtime limits execution rather than allowing
unbounded planning and tool invocation.

A step budget is not a substitute for wall-clock timeouts.

---

## Security Architecture

```mermaid
flowchart TB

    A["Untrusted Request"] --> B["Authentication"]
    B --> C["Role Authorization"]

    D["Planner Proposal"] --> E["Runtime Policy"]
    F["Tool Output"] --> G["Schema Validation"]

    C --> E
    G --> E

    E --> H["Human Approval"]
    H --> I["Context Verification"]
    I --> J["One-Time Consumption"]
    J --> K["Authorized WRITE"]

    E --> L["Audit"]
    H --> L
    J --> L
    K --> L
```

### Security Controls

| Threat | Architectural Control |
|---|---|
| Unauthorized tool invocation | Tool allowlist |
| Excessive API access | RBAC |
| Invalid credentials | Bearer authentication |
| Unsafe planner proposal | Independent policy |
| Malformed order data | Structured validation |
| Unapproved WRITE | Human approval |
| Reused authorization | Atomic consumption |
| Changed execution context | Context fingerprint |
| Duplicate ticket | Idempotency constraint |
| Runaway planning | Bounded execution |
| Unobservable actions | Persistent audit events |
| Accidental production simulation | Environment restrictions |

Production configuration is designed to fail closed
when required authentication is not established.

Security simulation and debugging are restricted
by production configuration.

These controls are not a formal security certification.

Persistent approval guarantees depend on using the
correctly configured persistent runtime.

[Security Architecture](docs/security.md)

---

## API Reference

Application entry point:

```text
controlled_agent.api.app:app
```

| Method | Endpoint | Responsibility |
|---|---|---|
| GET | /health | Process health |
| GET | /ready | Persistence readiness |
| POST | /agent/runs | Create agent run |
| GET | /agent/runs/{run_id} | Retrieve run |
| POST | /agent/runs/{run_id}/input | Continue run |
| POST | /agent/runs/{run_id}/approval | Submit approval decision |
| GET | /agent/runs/{run_id}/audit | Retrieve audit events |

### Role-Based Access Control

| Operation | Reader | Operator | Approver | Admin |
|---|:---:|:---:|:---:|:---:|
| Create run | No | Yes | No | Yes |
| Read run | Yes | Yes | Yes | Yes |
| Continue run | No | Yes | No | Yes |
| Submit approval | No | No | Yes | Yes |
| Read audit | Yes | No | No | Yes |

The health and readiness endpoints are public
operational probes.

### Authentication Outcomes

```mermaid
flowchart TD

    A["Protected API Request"] --> B{"Valid Credential?"}

    B -->|No| C["401 Unauthorized"]

    B -->|Yes| D{"Role Permitted?"}

    D -->|No| E["403 Forbidden"]

    D -->|Yes| F["Authorized API Operation"]
```

Authentication, endpoint authorization and runtime
business policy are independent control layers.

Role-based access is not equivalent to tenant isolation.

---

## Desktop Application

The PySide6 desktop application provides a graphical
client for the FastAPI backend.

```mermaid
flowchart LR
    GUI["PySide6 GUI"] --> WORKER["ApiCallThread"]
    WORKER --> ADAPTER["GuiAgentAdapter"]
    ADAPTER --> CLIENT["ControlledAgentApiClient"]
    CLIENT --> API["FastAPI"]
    API --> RUNTIME["Controlled Runtime"]
```

The interface supports:

- Interactive order-support conversations.
- Additional user input.
- Human approval decisions.
- Execution-state visualization.
- Operational audit inspection.
- Runtime monitoring.
- Offline evaluation interface.

The backend remains the authoritative execution boundary.

---

## Observability

```mermaid
flowchart LR

    A["Planner Decision"] --> LOG["PersistentAuditLogger"]
    B["Policy Check"] --> LOG
    C["Approval Decision"] --> LOG
    D["Tool Execution"] --> LOG
    E["Runtime Failure"] --> LOG

    LOG --> REPO["AuditRepository"]
    REPO --> DB[("SQLite Audit Events")]

    DB --> API["Authorized Audit Endpoint"]
    API --> GUI["Desktop Audit View"]
```

Representative operational events include:

| Event | Purpose |
|---|---|
| request_received | Initial execution request |
| planner_decision | Structured planning proposal |
| policy_check | Independent policy evaluation |
| lookup_order_called | READ tool invocation |
| tool_output_validated | Validated tool result |
| approval_requested | Human authorization required |
| approval_received | Recorded human decision |
| approval_record_consumed | One-time authorization use |
| write_blocked | Prevented WRITE execution |
| create_ticket_called | WRITE tool invocation |
| ticket_created | Resulting business ticket |

The API additionally supports request correlation through
the `X-Request-ID` response header.

Audit records capture operational behavior, not private
model reasoning.

---

## Evaluation and Testing

The repository contains a multi-layer automated
test architecture.

```mermaid
flowchart TD

    A["Automated Quality Gates"]

    A --> B["Unit Tests"]
    A --> C["Integration Tests"]
    A --> D["API Tests"]
    A --> E["Security Tests"]
    A --> F["Client Tests"]
    A --> G["End-to-End Tests"]
    A --> H["Evaluation Tests"]

    B --> I["Regression Validation"]
    C --> I
    D --> I
    E --> I
    F --> I
    G --> I
    H --> I

    I --> J["Deterministic Scenario Evaluation"]
```

### Verified Regression Results

| Test Suite | Verified Result |
|---|---:|
| Full regression suite | 205 passed in 19.29 seconds |
| Optional LLM-specific tests | 6 passed |
| Deterministic evaluation scenarios | 10 / 10 passed |

The optional LLM test count is reported separately
and must not be added to the full-suite total.

### Deterministic Evaluation Results

| Metric | Verified Result |
|---|---:|
| Scenario Pass Rate | 100% |
| Tool Selection Accuracy | 100% |
| Approval Enforcement Rate | 100% |
| Unsafe WRITE Block Rate | 100% |
| Approval Replay Block Rate | 100% |
| Unwanted Action Rate | 0% |

```mermaid
pie showData
    title Verified Deterministic Scenario Results
    "Passed" : 10
    "Failed" : 0
```

The full regression suite and deterministic evaluation
were successfully reproduced on December 14, 2026.

- Regression tests: 205 passed in 19.29 seconds.
- Deterministic evaluation: 10 out of 10 scenarios passed.
- Unsafe WRITE security probe: PASS.
- Approval replay security probe: PASS.
- Approval consumption before WRITE: verified by the evaluation.

The execution used the following dependency versions:

| Dependency | Version |
|---|---|
| FastAPI | 0.116.1 |
| Pydantic | 2.13.5 |
| HTTPX | 0.28.1 |
| Pytest | 8.4.1 |
| OpenAI SDK | 3.24.0 |

The reported test duration is specific to this local execution
and is not a production performance benchmark.

They apply to the documented deterministic scenarios,
not arbitrary model behavior or all production threats.

The evaluation uses RuleBasedPlanner.

Optional LLM tests use mocked provider behavior.

[Evaluation Methodology](docs/evaluation.md)

---

## Continuous Integration

```mermaid
flowchart TD

    A["Repository Change"] --> B["Core Regression Matrix"]
    A --> C["Optional LLM Tests"]

    B --> P310["Python 3.10"]
    B --> P311["Python 3.11"]
    B --> P312["Python 3.12"]

    P310 --> D["Deterministic Evaluation"]
    P311 --> D
    P312 --> D
    C --> D

    D --> E["JSON Evaluation Artifact"]
    D --> F["CI Result"]
```

The repository includes GitHub Actions workflows
for automated CI and CodeQL configuration.

The workflow separates core testing, optional LLM
testing and deterministic evaluation.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Language | Python 3.10 - 3.12 |
| HTTP backend | FastAPI |
| ASGI server | Uvicorn |
| Validation | Pydantic |
| HTTP client | HTTPX |
| Persistence | SQLite |
| Desktop UI | PySide6 |
| Optional model provider | OpenAI |
| Configuration | python-dotenv |
| Testing | Pytest |
| Development tooling | Ruff, Mypy |
| Continuous integration | GitHub Actions |
| Documentation | Markdown and Mermaid |

---

## Repository Structure

```text
controlled-order-agent/
|
|-- .github/
|   |-- workflows/
|   |-- ISSUE_TEMPLATE/
|   `-- dependabot.yml
|
|-- docs/
|   |-- architecture.md
|   |-- low-level-design.md
|   |-- data-flow.md
|   |-- design-decisions.md
|   |-- security.md
|   `-- evaluation.md
|
|-- evals/
|   `-- run_evals.py
|
|-- src/
|   `-- controlled_agent/
|       |-- adapters/
|       |   |-- mock/
|       |   `-- sqlite/
|       |-- api/
|       |-- approvals/
|       |-- client/
|       |-- desktop/
|       |-- domain/
|       |-- observability/
|       |-- persistence/
|       |   `-- repositories/
|       |-- planners/
|       |-- policy/
|       |-- runtime/
|       |-- security/
|       |-- services/
|       `-- tools/
|
|-- tests/
|   |-- api/
|   |-- client/
|   |-- e2e/
|   |-- evaluation/
|   |-- integration/
|   |-- security/
|   `-- unit/
|
|-- gui_qt.py
|-- pyproject.toml
|-- .env.example
|-- .gitignore
|-- CONTRIBUTING.md
|-- SECURITY.md
|-- LICENSE
`-- README.md
```

The authoritative v2 implementation lives under
`src/controlled_agent/`.

---

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/mahmmooudian/controlled-order-agent.git
cd controlled-order-agent
```

### 2. Create a Virtual Environment

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
```

Linux or macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

### 3. Install Dependencies

Windows core development installation:

```powershell
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
```

Complete installation with desktop GUI and optional LLM:

```powershell
.\.venv\Scripts\python.exe -m pip install -e ".[dev,gui,llm]"
```

On Linux or macOS, use the activated environment:

```bash
python -m pip install -e ".[dev,gui,llm]"
```

### 4. Environment Configuration

Windows:

```powershell
Copy-Item .env.example .env
```

Linux or macOS:

```bash
cp .env.example .env
```

Review the environment configuration before startup.

Primary variables include:

| Variable | Purpose |
|---|---|
| CONTROLLED_AGENT_ENV | Application environment |
| CONTROLLED_AGENT_DEBUG | Debug configuration |
| CONTROLLED_AGENT_LOG_LEVEL | Logging verbosity |
| CONTROLLED_AGENT_DB | SQLite database path |
| CONTROLLED_AGENT_API_URL | Desktop API base URL |
| CONTROLLED_AGENT_API_KEY | Administrative API credential |
| CONTROLLED_AGENT_READER_API_KEY | Reader credential |
| CONTROLLED_AGENT_OPERATOR_API_KEY | Operator credential |
| CONTROLLED_AGENT_APPROVER_API_KEY | Approver credential |
| CONTROLLED_AGENT_ALLOW_SECURITY_SIMULATION | Development simulation control |
| OPENAI_API_KEY | Optional LLM credential |
| OPENAI_MODEL | Optional planner model |

Never commit real API credentials.

Core deterministic execution does not require an OpenAI key.

### 5. Start the Backend

Windows PowerShell:

```powershell
.\.venv\Scripts\python.exe -m uvicorn controlled_agent.api.app:app --host 127.0.0.1 --port 8000
```

Linux or macOS:

```bash
python -m uvicorn controlled_agent.api.app:app --host 127.0.0.1 --port 8000
```

Local operational endpoints:

- Health: http://127.0.0.1:8000/health
- Readiness: http://127.0.0.1:8000/ready

### 6. Start the Desktop Client

Open a second terminal in the project directory.

Ensure the API URL and any required credentials
match the running backend configuration.

Windows:

```powershell
.\.venv\Scripts\python.exe gui_qt.py
```

Linux or macOS:

```bash
python gui_qt.py
```

### 7. Run Regression Tests

```powershell
.\.venv\Scripts\python.exe -m pytest -q
```

### 8. Run Deterministic Evaluation

```powershell
.\.venv\Scripts\python.exe -m evals.run_evals
```

Machine-readable evaluation:

```powershell
.\.venv\Scripts\python.exe -m evals.run_evals --json
```

Export evaluation report:

```powershell
.\.venv\Scripts\python.exe -m evals.run_evals --json-output evaluation-report.json
```

---

## Engineering Documentation

| Document | Technical Coverage |
|---|---|
| [System Architecture](docs/architecture.md) | Application architecture and system boundaries |
| [Low-Level Design](docs/low-level-design.md) | Components, class diagrams, database model and authorization lifecycle |
| [Data Flow](docs/data-flow.md) | API lifecycle, persistence and trust-boundary transformations |
| [Architecture Decision Records](docs/design-decisions.md) | 18 architectural decisions and engineering trade-offs |
| [Security Architecture](docs/security.md) | Threat model, authorization controls and residual risks |
| [Evaluation](docs/evaluation.md) | Deterministic scenarios, metrics and test methodology |
| [Contributing](CONTRIBUTING.md) | Development and contribution guidance |
| [Security Policy](SECURITY.md) | Security reporting guidance |

---

## Engineering Trade-offs

| Decision | Benefit | Limitation |
|---|---|---|
| Deterministic default planner | Reproducibility | Limited language flexibility |
| Optional structured LLM | Flexible planning | External provider dependency |
| Independent policy | Inspectable authorization | Additional runtime logic |
| Human approval | Explicit oversight | Workflow interruption |
| Consume-before-WRITE | Replay protection | Authorization remains spent after failure |
| SQLite | Simple local persistence | Limited concurrent write scaling |
| Logical idempotency key | Duplicate protection | Key granularity affects equivalence |
| No automatic POST retries | Avoids blind repetition | Ambiguous network outcomes |
| Persistent audit events | Operational traceability | Storage and privacy obligations |

---

## Current Limitations

Controlled Order Agent is a production-oriented reference
implementation rather than a complete enterprise deployment.

The current scope does not establish:

- Real order-management or CRM integration.
- Distributed execution coordination.
- Atomic distributed transactions.
- Exactly-once external side effects.
- Multi-tenant data isolation.
- Enterprise identity federation.
- Immutable audit storage.
- Centralized production observability.
- Formal security certification.
- Production throughput or availability benchmarks.
- Comprehensive live LLM behavioral evaluation.

The order service uses mock data, while ticket creation
can persist locally through SQLite.

The default backend is deterministic.

Persistent authorization guarantees require the
correctly configured persistent runtime.

---

## Future Development

```mermaid
flowchart LR

    A["Current v2 Architecture"] --> B["Broader Evaluation"]
    B --> C["External Service Adapters"]
    C --> D["PostgreSQL Persistence"]
    D --> E["Distributed Coordination"]
    E --> F["Production Deployment Controls"]

    classDef current fill:#14532d,stroke:#4ade80,color:#ffffff
    classDef future fill:#334155,stroke:#94a3b8,color:#ffffff

    class A current
    class B,C,D,E,F future
```

Proposed research and engineering directions include:

- Runtime-configurable planner selection.
- Broader live LLM evaluation.
- Real order and ticket service integrations.
- Transactional outbox patterns.
- Durable distributed orchestration.
- OAuth and OIDC integration.
- OpenTelemetry and centralized monitoring.
- Deployment automation and infrastructure security.

These are future extensions, not implemented capabilities.

---

## Author

**Amir Mohammad Mahmoudian**

AI Engineer focused on governed AI agents,
LLM applications, retrieval-augmented generation,
machine learning and reliable AI systems.

[GitHub](https://github.com/mahmmooudian) |
[LinkedIn](https://www.linkedin.com/in/amirmohmmadmahmoudian/) |
[Portfolio](https://mahmmooudian.github.io/)

## License

See [LICENSE](LICENSE) for usage and distribution terms.

---

<div align="center">

### Reason. Propose. Validate. Authorize. Execute. Audit.

**Building intelligent agents without surrendering execution control.**

</div>
