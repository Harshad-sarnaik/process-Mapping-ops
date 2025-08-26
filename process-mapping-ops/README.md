# Process Mapping & Swimlanes

Mermaid diagrams for BA scenarios (GitHub renders Mermaid in Markdown).

## Order Lifecycle
```mermaid
flowchart LR
  A[Browse] --> B[Add to Basket]
  B --> C[Checkout]
  C --> D[Payment Authorised]
  D --> E[Accepted] --> F[Preparing] --> G[Picked Up] --> H[Delivered]
  D -.-> X[Declined] -.-> C
```

## Support → Engineering Handoff
```mermaid
sequenceDiagram
  participant User
  participant Support
  participant BA
  participant Eng
  User->>Support: Report issue
  Support->>BA: Triage & categorise
  BA->>Eng: Repro steps + AC
  Eng-->>BA: Fix PR + notes
  BA-->>Support: UAT & signoff
  Support-->>User: Resolution
```

## Incident Lifecycle
```mermaid
stateDiagram-v2
  [*] --> Detect
  Detect --> Triage
  Triage --> Mitigate
  Mitigate --> Monitor
  Monitor --> RCA
  RCA --> [*]
```
