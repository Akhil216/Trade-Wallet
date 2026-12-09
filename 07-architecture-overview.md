# Architecture Overview — Seven-Layer Design

**Section:** 07  
**Parent:** [README](../README.md)  
**Classification:** Internal — Confidential  
**See also:** [Logical Architecture Diagram](../diagrams/01-logical-architecture.md)  

---

## 15. Architecture Overview

The Programmable Trade Wallet platform is structured in **seven logical layers**. Each layer has a defined, single responsibility and communicates with adjacent layers via well-defined, versioned interfaces. No layer has direct knowledge of another layer's internals.

This design allows individual layers to be scaled, replaced, or extended independently — a critical property for a platform expected to evolve from a domestic MVP to a cross-border, multi-bank network over three phases.

---

### Layer 1: Channel Layer

**Responsibility:** All user-facing interfaces and external API access points. This layer handles authentication, input validation, rate limiting, and routing — nothing else.

**Components:**

| Component | Description |
|---|---|
| **Corporate Portal (Web)** | Browser-based interface for buyers, sellers, and bank operations teams. Single-page application (React/Angular), served via CDN. Responsive design — tablet/desktop. |
| **Bank Operations Portal** | Dedicated internal portal for disputes team, compliance officers, and management reporting. Separate authentication domain from corporate portal. |
| **Corporate API Gateway** | REST API for ERP/procurement system integration. OAuth 2.0 Client Credentials flow for machine-to-machine authentication. Versioned API endpoints (`/v1/`, `/v2/`). |
| **Webhook Delivery Service** | Sends platform events to client systems (trade status changes, settlement notifications). Signed payloads; retry with exponential backoff; dead-letter queue for undeliverable events. |

**Security boundary:** All inbound traffic terminates at this layer. No external caller reaches internal services directly. Input validation and sanitisation performed here.

---

### Layer 2: Wallet Layer

**Responsibility:** Issue, manage, and transact wallet accounts. Enforce balance integrity. The wallet layer owns the source of truth for all wallet balances — it does not know about trade conditions.

**Components:**

| Component | Description |
|---|---|
| **Wallet Account Service** | Creates and manages wallet records per corporate entity. Wallet lifecycle: PENDING → ACTIVE → SUSPENDED → CLOSED. |
| **Balance Management Engine** | Enforces the available / earmarked / committed balance ledger. Double-entry accounting principle: every debit has a corresponding credit. |
| **Earmark Engine** | Places, modifies, and releases earmarks against wallet balances. Earmarks are atomic — a partial earmark failure rolls back completely. |
| **Credit Commitment Registry** | Records and manages bank-backed Conditional Payment Commitments (CPCs). Integrates with credit facility management system for headroom validation. |

**Invariant:** `total_balance = available_balance + earmarked_balance`. This invariant must hold at all times. Any operation that would violate it is rejected.

---

### Layer 3: Conditional Settlement Engine

**Responsibility:** The core product engine. Evaluates trade conditions and drives CPA state transitions. The "smart contract" equivalent — implemented as a bank-operated, configurable, auditable rules engine. This is the most critical component in the platform.

**Components:**

| Component | Description |
|---|---|
| **CPA Lifecycle Manager** | Creates, activates, amends, and terminates Conditional Payment Agreements. Owns the CPA state machine (see [State Machine diagram](../diagrams/03-state-machine.md)). |
| **Rules Evaluation Engine** | Evaluates all CPA conditions against confirmed delivery events. Pluggable rule definitions — new condition types can be added without re-deploying the core engine. |
| **Expiry Manager** | Background service that monitors all active CPAs for delivery window expiry. Fires expiry events to the Rules Engine on schedule. |
| **Settlement Orchestrator** | Instructs payment execution upon condition satisfaction. Generates signed, idempotent settlement instructions passed to the payment infrastructure. |
| **Dispute Gateway** | Intercepts settlement if a dispute flag is raised. Routes to Dispute Management Service. Acts as a circuit breaker on the settlement path. |

**Concurrency control:** All CPA state transitions use optimistic locking (version field). A stale version triggers a conflict error — not a data corruption.

---

### Layer 4: Integration / Oracle Layer

**Responsibility:** Trusted integration with external data sources. Validates and normalises external events **before** they reach the Settlement Engine. The Oracle Layer is the trust boundary between the external world and the platform's internal logic.

**Components:**

| Component | Description |
|---|---|
| **Logistics API Adapter Service** | Manages connections to logistics provider APIs. Validates webhook signatures (HMAC-SHA256), normalises events to a common internal schema, deduplicates, enriches with CPA context. Separate adapter per logistics provider — new providers added without changing the gateway. |
| **Document Validation Service** | Receives document uploads, performs integrity checks (SHA-256 hash), extracts structured data (OCR / structured parse), checks compliance with CPA terms, and calls the document authority service if available. |
| **Oracle Validation Gateway** | Central validation point — all external events pass through signature and authenticity checks before entering the Settlement Engine. Anomaly detection runs here. Events that fail validation are rejected and logged; they do not proceed to the rules engine. |

**Key principle:** The Oracle Layer never trusts external inputs. Every event is treated as potentially malicious until validated.

---

### Layer 5: Ledger / System-of-Record Layer

**Responsibility:** Immutable, persistent record of all platform events and state. The ledger layer is the ground truth — all other layers may be rebuilt from it.

**Components:**

| Component | Description |
|---|---|
| **Trade Ledger** | Immutable append-only record of all CPA lifecycle events. Implemented as an event-sourced log. Current CPA state is derived from event replay. |
| **Wallet Ledger** | Double-entry ledger for all wallet transactions. Every debit has a credit. Supports balance reconstruction from transaction history. |
| **Settlement Ledger** | Record of all settlement instructions, execution results, and payment infrastructure references. |
| **Audit Event Store** | Tamper-evident log of all system and user actions. Periodic Merkle tree checkpointing for integrity proof. Separate from business data stores. |
| **Document Store** | Secure, encrypted storage for uploaded trade documents. Indexed by document hash for integrity verification. |

**Immutability mechanism:** Records are written with a sequence number, previous record hash, and timestamp. Any tampering breaks the hash chain and is immediately detectable.

---

### Layer 6: Risk / Compliance Layer

**Responsibility:** Real-time and batch risk and compliance controls. This layer operates as a cross-cutting concern — it can intercept and hold transactions across any other layer.

**Components:**

| Component | Description |
|---|---|
| **AML/Sanctions Screening Service** | Integrates with the bank's existing sanctions and AML engines. Screens all parties on onboarding and on trade initiation. Does not duplicate the bank's screening infrastructure — it integrates with it. |
| **Fraud Monitoring Engine** | Real-time transaction monitoring for anomalous patterns (value, geography, frequency, counterparty). Alerts fed to the operations team. |
| **Credit Risk Service** | Validates Mode 3 facility headroom; monitors utilisation vs. approved limits; triggers alerts on limit approach. |
| **Compliance Rules Engine** | Configurable rule set for transaction limits, restricted commodities, restricted jurisdictions. Rule changes require four-eyes approval. |

---

### Layer 7: Notification / Reporting Layer

**Responsibility:** Communicate platform events to users and provide operational intelligence.

**Components:**

| Component | Description |
|---|---|
| **Notification Service** | Sends email and in-portal notifications for all CPA lifecycle events. Templates configurable by operations team. Delivery guaranteed via message queue. |
| **Reporting Service** | Provides operational dashboards, management reports, and regulatory data exports. Read-only access to ledger layer. No write path. |
| **Alert Service** | Generates real-time alerts for the operations team: SLA breaches, dispute escalations, compliance flags, settlement failures. PagerDuty / OpsGenie integration for critical alerts. |

---

### 15.1 Inter-Layer Communication Principles

| Principle | Detail |
|---|---|
| **Synchronous APIs for commands** | Channel Layer → other layers via synchronous REST for user-initiated commands |
| **Asynchronous events for state changes** | State transition events published to internal message bus (e.g., Kafka); downstream layers subscribe |
| **No layer skipping** | The Channel Layer never calls the Ledger Layer directly; it always goes via the Settlement Engine or Wallet Layer |
| **Idempotency** | All command APIs are idempotent — retrying a command produces the same result |
| **Versioned interfaces** | Breaking changes in any layer require API version increment with defined deprecation period |

---

### 15.2 Technology Choices (Indicative for MVP)

| Layer | Indicative Technology |
|---|---|
| Channel | React SPA + Node.js BFF; Kong / AWS API Gateway |
| Wallet | Java / Spring Boot microservice; PostgreSQL (double-entry ledger) |
| Settlement Engine | Java / Spring Boot; event-sourced with Apache Kafka |
| Oracle / Integration | Python / Go adapters; Apache Kafka for event ingestion |
| Ledger | PostgreSQL (primary); S3/Azure Blob (audit log archival); Kafka (event stream) |
| Risk / Compliance | Integration via bank's existing APIs (Actimize / Fircosoft / existing AML platform) |
| Notifications | SendGrid (email); internal message bus; Twilio (SMS optional) |
| Infrastructure | AWS / Azure; Kubernetes (EKS/AKS); Terraform IaC |
| Security | AWS KMS / Azure Key Vault backed by HSM; HashiCorp Vault for secrets |

> **Note:** Technology choices are indicative. Final decisions subject to bank's technology standards, existing estate, and architecture authority approval.

---

*← [Requirements](06-requirements.md) | Back to [README](../README.md) | Next: [Data Model](08-data-model.md) →*  
*See also: [Logical Architecture Diagram](../diagrams/01-logical-architecture.md)*
