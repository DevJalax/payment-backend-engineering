[README.md](https://github.com/user-attachments/files/36866905/README.md)
# Payment Switch Architecture

## Architecture decision

**Recommended approach: a modular monolith for the real-time payment-processing core, with selectively extracted supporting microservices.**

The objective is to keep the critical financial transaction lifecycle tightly controlled while allowing workloads such as notifications, reconciliation, and reporting to scale and deploy independently.

## Architecture diagram

The diagram below is written in Mermaid. GitHub and many Markdown viewers render it directly.

```mermaid
flowchart TB
    C["Client Channels<br/>Mobile · Web · POS · Partner APIs"]
    G["API Gateway & Security<br/>Authentication · RBAC · Rate Limiting · mTLS"]

    subgraph CORE["PAYMENT SWITCH CORE — MODULAR MONOLITH"]
      direction TB
      O["Transaction Orchestrator"]
      S["Transaction State Manager"]
      I["Idempotency Manager"]
      V["Payment Validator<br/>Limits · Account · PIN / Risk checks"]
      R["Routing Engine"]
      T["Request Transformer<br/>Canonical model · Protocol mapping"]
      A["Integration Adapters<br/>CBS · NPCI · External banks"]
      REV["Reversal & Recovery Coordinator"]

      O --> S
      O --> I
      O --> V
      O --> R
      R --> T
      T --> A
      S <--> REV
      A --> S
    end

    DB[("Core Transaction Database<br/>ACID state · Idempotency keys · Audit records")]
    MQ[["Event Broker<br/>Durable events · Retry / DLQ"]]

    subgraph SERVICES["INDEPENDENT SUPPORTING SERVICES"]
      direction LR
      N["Notification Service<br/>SMS · Email · Push"]
      REC["Reconciliation Service<br/>Switch · CBS · Network"]
      REP["Reporting / Analytics<br/>Read models · MIS"]
    end

    EXT["External Systems<br/>CBS · NPCI / Payment Networks · HSM"]

    subgraph OPS["CROSS-CUTTING OPERATIONS"]
      direction LR
      OBS["Observability<br/>Logs · Metrics · Traces · Alerts"]
      SEC["Security & Key Management<br/>HSM · Secrets · Key rotation"]
      DR["Resilience & DR<br/>Backups · Replication · Recovery"]
    end

    C --> G --> O
    A <--> EXT
    CORE <--> DB
    CORE --> MQ
    MQ --> N
    MQ --> REC
    MQ --> REP
    DB -. "Read-only / controlled extracts" .-> REC
    DB -. "Read models / replicas" .-> REP
    CORE -.-> OBS
    SERVICES -.-> OBS
    G -.-> SEC
    CORE -.-> SEC
    DB -.-> DR

    classDef channel fill:#eaf2ff,stroke:#3973b9,color:#15365b,stroke-width:1.5px;
    classDef core fill:#eaf4ff,stroke:#2563eb,color:#15365b,stroke-width:1.5px;
    classDef support fill:#eaf8ef,stroke:#27945b,color:#164b2d,stroke-width:1.5px;
    classDef data fill:#fff4df,stroke:#c58b22,color:#65420b,stroke-width:1.5px;
    classDef ops fill:#f3edff,stroke:#7953b5,color:#38245f,stroke-width:1.5px;
    class C,G channel;
    class O,S,I,V,R,T,A,REV core;
    class N,REC,REP support;
    class DB,MQ,EXT data;
    class OBS,SEC,DR ops;
```

A standalone copy of the diagram source is available in [`payment-switch-hybrid-architecture.mmd`](./payment-switch-hybrid-architecture.mmd).

## Component responsibilities

### 1. Client channels
Accepts requests from mobile, web, POS, and partner channels. Channel-specific request validation should happen at the edge, but business and financial validation remains in the core.

### 2. API gateway and security
Provides API authentication, authorization, rate limiting, request-size controls, transport security, and routing. Service-to-service identity and authorization are required in addition to end-user authentication.

### 3. Payment switch core — modular monolith
The core is one deployable application with strict internal module boundaries.

| Module | Responsibility |
|---|---|
| Transaction orchestrator | Coordinates the transaction workflow |
| Transaction state manager | Enforces valid state transitions |
| Idempotency manager | Prevents duplicate processing for the same business request |
| Payment validator | Applies account, limit, credential, and risk checks |
| Routing engine | Selects the appropriate network, bank, or adapter |
| Request transformer | Maps channel/canonical messages to external protocols |
| Integration adapters | Encapsulates CBS, NPCI, and bank-specific interfaces |
| Reversal and recovery coordinator | Coordinates recovery for uncertain or failed outcomes |

The modules should communicate through explicit interfaces. Avoid unrestricted cross-module table access and circular dependencies.

### 4. Core transaction database
Stores durable transaction state, idempotency records, and audit information. Keep state changes and the corresponding idempotency decision atomic where they belong to the same local transaction.

The diagram shows one logical core database, not necessarily one physical database instance. Partitioning, replication, and high availability are deployment decisions.

### 5. Event broker
Publishes durable events for work that does not need to block the synchronous payment response. Use delivery guarantees appropriate to the broker and consumers, idempotent consumers, bounded retries, and a dead-letter queue (DLQ).

The broker is not a substitute for the authoritative transaction record.

### 6. Independent supporting services

- **Notification service:** sends SMS, email, and push notifications. Notification failure must not change the financial outcome.
- **Reconciliation service:** compares switch records with CBS, network, and settlement records; identifies breaks and tracks resolution.
- **Reporting / analytics:** serves MIS and analytical workloads using read models, replicas, or controlled extracts rather than putting reporting load on the transaction path.

These services should own their data where practical. They should not directly update core transaction tables.

### 7. Cross-cutting operations

- **Observability:** structured logs, metrics, distributed traces, dashboards, and actionable alerts.
- **Security and key management:** HSM-backed cryptographic operations where required, secrets management, key rotation, encryption, and audit.
- **Resilience and disaster recovery:** backups, replication, tested restoration, recovery objectives, and documented failover procedures.

## Example transaction flow

1. A channel submits a payment request through the API gateway.
2. The gateway authenticates and authorizes the caller, applies edge controls, and forwards the request.
3. The orchestrator validates the request and obtains or creates an idempotency record.
4. The core persists the transaction and moves it through explicitly permitted states.
5. The routing engine selects an adapter. The transformer maps the canonical request to the required external format.
6. The adapter communicates with CBS, NPCI, or another external system.
7. The core records the response and returns the appropriate result to the channel.
8. The core publishes events for notification, reconciliation, and reporting.
9. If the response is ambiguous because of a timeout, the transaction is treated as **PENDING / UNKNOWN** until its outcome is established. It must not be assumed to have failed.
10. Recovery, status inquiry, reversal, and reconciliation follow defined business and network rules.

## Key design rules

1. **Do not equate timeout with failure.** A timeout means the caller did not receive a timely response; the external financial operation may still have succeeded.
2. **Make retries safe.** Use stable transaction identifiers, idempotency controls, and external-system support for duplicate detection where available. Never blindly retry a debit.
3. **Define a transaction state machine.** Specify allowed transitions, ownership, concurrency controls, terminal states, and recovery transitions.
4. **Keep the critical path lean.** Avoid unnecessary synchronous calls to notification, reporting, or other non-critical services.
5. **Use asynchronous events carefully.** Design for duplicate delivery, consumer retries, ordering requirements, poison messages, and replay.
6. **Reconcile independently.** Compare switch, CBS, network, and settlement records; provide exception queues and operational resolution workflows.
7. **Protect sensitive data.** Minimize storage of credentials and sensitive authentication data; use approved cryptographic and HSM controls.
8. **Design for failure.** Apply timeouts, circuit breakers, bulkheads, bounded retries, backpressure, and graceful degradation.
9. **Measure before extracting services.** Split a module when independent scaling, release cadence, fault isolation, ownership, or technology needs justify the operational cost.
10. **Do not share database writes across services.** Supporting services should consume events or use controlled read models; the core owns core transaction state.

## Why not make every component a microservice?

Turning every validator, transformer, and transaction step into a network service adds latency, deployment complexity, distributed tracing requirements, and more failure points. It can also make transaction consistency harder.

A modular monolith keeps closely related transaction operations in one process and allows local database transactions where appropriate. Selectively extracted services provide independent scaling and deployment for workloads with different operational needs.

## When to extract a core module

Consider extraction only when there is a demonstrated need, such as:

- materially different scaling requirements;
- a separate team and clear service ownership;
- an independent release cadence;
- a meaningful fault-isolation boundary;
- a different technology or runtime requirement.

Before extraction, define the service API, data ownership, event contracts, failure behavior, observability, and operational support model.

## Important assumptions and limitations

This is a **logical reference architecture**, not a complete production design or a prescribed deployment topology. It does not specify TPS, latency SLOs, availability targets, data-retention rules, network-specific message formats, settlement rules, or regulatory controls. Those must be established from the payment scheme, bank, and business requirements.

In particular, the exact reversal, inquiry, duplicate-detection, and reconciliation behavior must follow the applicable network and CBS specifications. Do not infer that a generic retry or reversal policy is safe for every payment rail.

## Suggested implementation stack (illustrative)

| Concern | Possible technology |
|---|---|
| Core application | Java + Spring Boot, modular package boundaries |
| Persistence | Oracle or another supported relational database |
| Messaging | RabbitMQ or Kafka, selected against delivery and ordering needs |
| Resilience | Resilience4j plus explicit timeout and retry policies |
| Observability | OpenTelemetry, Prometheus, Grafana, centralized logs |
| Deployment | Containers and an orchestrator where operationally justified |
| Cryptography | Bank-approved HSM and key-management integration |

Technology selection should follow the bank's standards, network certification requirements, operational capabilities, and measured workload.

## Review checklist

- [ ] Transaction state machine and legal transitions documented
- [ ] Idempotency key scope, retention, and duplicate behavior defined
- [ ] Timeout and UNKNOWN/PENDING handling documented
- [ ] Reversal and status inquiry rules aligned with each payment rail
- [ ] Database transaction boundaries and concurrency controls defined
- [ ] Event delivery, retry, ordering, replay, and DLQ behavior defined
- [ ] CBS/network reconciliation and exception operations designed
- [ ] Security, key management, audit, and sensitive-data controls reviewed
- [ ] HA, backup, disaster recovery, and failover tested
- [ ] TPS, latency, availability, and recovery objectives agreed
