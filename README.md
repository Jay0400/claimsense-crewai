# claimsense-crewai

4-agent CrewAI adjudication workflow with typed Pydantic schemas, audit logs, and confidence-gated human-in-the-loop review

> **Status:** early scaffold. The architecture below is the plan; components are built and verified phase by phase.

## Planned architecture

```mermaid
flowchart LR
    C[Claim submission] --> I[Intake agent<br/>extract and validate]
    I --> V[Coverage agent<br/>policy rules check]
    V --> F[Fraud and risk agent<br/>anomaly signals]
    F --> A[Adjudicator agent<br/>decision + rationale]
    A --> G{Confidence gate}
    G -->|high confidence| D[Automated decision]
    G -->|low confidence| H[Human review queue]
    H --> D
    I & V & F & A -.->|typed Pydantic outputs| L[(Audit log)]
```

## Repository layout

```
src/claimsense/          # Application package
src/claimsense/agents/   # The four CrewAI agents
src/claimsense/schemas/  # Typed Pydantic schemas passed between agents
tests/                   # Unit and workflow tests
```
