# Functional & Non-Functional Requirements

**Section:** 06  
**Parent:** [README](../README.md)  
**Classification:** Internal — Confidential  

---

## 13. Functional Requirements

### FR-01: Wallet Management

| ID | Requirement |
|---|---|
| FR-01.1 | Platform shall issue a digital wallet to each onboarded corporate buyer and seller. |
| FR-01.2 | Wallet shall support GBP denomination for MVP. |
| FR-01.3 | Wallet shall support balance enquiry, transaction history, and statement export. |
| FR-01.4 | Wallet shall support earmarking of funds against a specific CPA. |
| FR-01.5 | Earmarked funds shall not be available for any other transaction while the earmark is active. |
| FR-01.6 | Wallet shall support linkage to a bank-issued credit facility for Mode 3 funding. |

---

### FR-02: Conditional Payment Agreement

| ID | Requirement |
|---|---|
| FR-02.1 | Platform shall allow a buyer to create a CPA specifying trade terms, delivery conditions, and funding mode. |
| FR-02.2 | CPA shall require digital acknowledgement from both buyer and seller before activation. |
| FR-02.3 | CPA shall record all conditions, funding mode, delivery window, dispute window, and dynamic discount terms. |
| FR-02.4 | CPA amendments shall be subject to bilateral agreement and shall generate a new immutable version in the audit trail. |
| FR-02.5 | CPA shall have a unique human-readable reference number (e.g., `CPA-2026-XXXXXX`). |
| FR-02.6 | CPA state transitions shall be logged to the immutable audit trail with timestamp and actor identity. |

---

### FR-03: Funding Mode Support

| ID | Requirement |
|---|---|
| FR-03.1 | Platform shall support Mode 1 (pre-funded), Mode 2 (earmarked), and Mode 3 (credit-backed) funding. |
| FR-03.2 | Mode 3 shall integrate with the bank's credit facility management system to validate headroom and draw commitments. |
| FR-03.3 | Platform shall display funding mode and current status to both buyer and seller in the trade dashboard. |
| FR-03.4 | Platform shall prevent CPA activation if funding validation fails (insufficient balance / insufficient headroom). |

---

### FR-04: Delivery Confirmation

| ID | Requirement |
|---|---|
| FR-04.1 | Platform shall integrate with at least two logistics API providers for MVP (primary oracle). |
| FR-04.2 | Platform shall support document upload and automated validation as a secondary confirmation method. |
| FR-04.3 | Platform shall support manual bank review as a tertiary confirmation fallback. |
| FR-04.4 | Delivery confirmation events shall be recorded immutably with source, timestamp, validation result, and payload hash. |
| FR-04.5 | Platform shall reject delivery events with invalid or missing signatures. |
| FR-04.6 | Platform shall detect and reject duplicate delivery events for the same tracking reference / CPA. |
| FR-04.7 | Platform shall flag and escalate delivery events with anomalous geographic or timing data. |

---

### FR-05: Settlement

| ID | Requirement |
|---|---|
| FR-05.1 | Platform shall automatically release settlement upon confirmation of all CPA conditions and expiry of dispute window. |
| FR-05.2 | Settlement shall complete within 60 seconds of all conditions being met (for automated flows). |
| FR-05.3 | Platform shall automatically refund/release earmark upon CPA expiry without confirmed delivery. |
| FR-05.4 | Platform shall support partial settlement as defined in Section 12.5. |
| FR-05.5 | All settlement instructions shall be cryptographically signed by the settlement engine before submission to payment infrastructure. |
| FR-05.6 | Settlement instructions shall be idempotent — duplicate instructions shall be detected and rejected. |

---

### FR-06: Dispute Management

| ID | Requirement |
|---|---|
| FR-06.1 | Platform shall provide a structured dispute workflow with defined states, escalation paths, and SLA tracking. |
| FR-06.2 | Disputes team shall have a case management interface with SLA tracking and evidence management. |
| FR-06.3 | All dispute actions (freeze, ruling, override) shall be logged with authorised user identity and timestamp. |
| FR-06.4 | Disputes team shall be able to release (full/partial) or refund from the case management interface. |
| FR-06.5 | High-value dispute rulings (above configurable threshold) shall require dual authorisation. |
| FR-06.6 | Platform shall provide configurable dispute window duration (default: 48 hours; min: 24 hours; max: 7 days). |

---

### FR-07: Dynamic Discounting

| ID | Requirement |
|---|---|
| FR-07.1 | Seller shall be able to initiate a dynamic discount offer against an active CPA after delivery is confirmed. |
| FR-07.2 | Buyer shall receive notification of discount offer and shall be able to accept or decline within a response window. |
| FR-07.3 | Accepted discount offer triggers immediate settlement at the discounted amount, bypassing the remaining dispute window. |
| FR-07.4 | Discount offer shall expire if buyer does not respond within the configured response window. |

---

### FR-08: Notifications

| ID | Requirement |
|---|---|
| FR-08.1 | Platform shall send notifications to buyer and seller at each key CPA lifecycle event. |
| FR-08.2 | Notifications shall be delivered via secure in-portal message and email. |
| FR-08.3 | Notification templates shall be configurable by the bank operations team. |
| FR-08.4 | Bank operations team shall receive real-time alerts for dispute escalations, SLA breaches, and compliance flags. |

---

### FR-09: Reporting and Audit

| ID | Requirement |
|---|---|
| FR-09.1 | Platform shall maintain an immutable, tamper-evident audit trail of all events. |
| FR-09.2 | Platform shall provide operational dashboards for bank operations and management. |
| FR-09.3 | Platform shall support export of transaction data for regulatory reporting (CSV/JSON minimum). |
| FR-09.4 | Audit logs shall be accessible for regulatory inspection within 24 hours of a request. |
| FR-09.5 | Audit logs shall be retained for a minimum of 7 years. |

---

### FR-10: Onboarding

| ID | Requirement |
|---|---|
| FR-10.1 | Platform shall support KYC/AML onboarding for new corporate wallet holders, integrated with the bank's existing KYC/CDD processes. |
| FR-10.2 | Wallet activation shall be gated on KYC approval — no trading capability until KYC passes. |
| FR-10.3 | Platform shall support invitation of new counterparties by existing wallet holders (seller onboarding via buyer invitation). |
| FR-10.4 | Platform shall screen all parties against sanctions lists at onboarding, at trade initiation, and on a scheduled periodic re-screen. |

---

## 14. Non-Functional Requirements

### NFR-01: Security

| Requirement | Target |
|---|---|
| Authentication | MFA mandatory for all users; FIDO2/WebAuthn preferred for portal; TOTP as minimum |
| Authorisation | RBAC with principle of least privilege; no shared accounts |
| Key management | All signing keys held in FIPS 140-2 Level 3 HSM; no keys in application memory |
| Encryption in transit | TLS 1.3 minimum; mTLS for all API-to-API communication |
| Encryption at rest | AES-256 for all sensitive data at rest |
| API security | OAuth 2.0 / OIDC; signed request payloads for settlement instructions |
| Vulnerability management | Annual external penetration test; quarterly internal vulnerability scanning |
| OWASP compliance | All APIs and web interfaces tested against OWASP Top 10 |

---

### NFR-02: Availability

| Requirement | Target |
|---|---|
| Platform availability | 99.95% (≈ 4.4 hours downtime per year) |
| Critical settlement services | 99.99% |
| Planned maintenance window | Off-peak; maximum 2 hours per window; advance notice to clients |
| RTO (Recovery Time Objective) | < 2 hours |
| RPO (Recovery Point Objective) | < 5 minutes |

---

### NFR-03: Resilience

| Requirement | Detail |
|---|---|
| Multi-AZ deployment | Active-active across at least two availability zones |
| Circuit breakers | All external integrations (logistics APIs, document services) must have circuit breaker pattern |
| Graceful degradation | If logistics API unavailable, platform falls back to document validation without user-visible failure |
| Independent scalability | All critical services must be independently scalable and independently deployable |
| Chaos engineering | Phase 2: introduce structured failure injection testing |

---

### NFR-04: Auditability

| Requirement | Detail |
|---|---|
| Complete event logging | Every state change, user action, system action, and external event logged with: timestamp, actor identity, action, before state, after state, correlation ID |
| Immutability | Audit logs are write-once, tamper-evident (append-only log storage with periodic Merkle tree checkpointing) |
| Retention | Minimum 7 years (PRA/FCA requirement) |
| Accessibility | Audit logs accessible for regulatory inspection within 24 hours of request |
| Isolation | Audit logs replicated to separate, isolated storage to prevent tampering even on platform compromise |

---

### NFR-05: Scalability

| Requirement | Target |
|---|---|
| Architecture pattern | Horizontal scaling for all stateless services |
| Database | Read replicas and partitioning for high-volume event logs |
| MVP capacity | 1,000 active CPAs concurrently |
| Phase 3 capacity | 100,000 active CPAs concurrently |
| Settlement burst handling | 500 concurrent settlement evaluations without degradation |

---

### NFR-06: Privacy

| Requirement | Detail |
|---|---|
| UK GDPR compliance | Personal data (corporate user profiles) stored and processed in compliance with UK GDPR |
| Data isolation | Trade data isolated between clients — no cross-client data visibility |
| Right to erasure | Implemented for personal data, consistent with financial record-keeping obligations |
| Data residency | All data held within UK jurisdiction for MVP |

---

### NFR-07: Performance

| Operation | Target (P95) |
|---|---|
| CPA creation (including all pre-checks) | < 10 seconds |
| Delivery event processing to settlement trigger | < 60 seconds |
| Portal page load | < 3 seconds |
| REST API response time | < 500 ms |
| Dispute case creation | < 5 seconds |
| Sanctions screening per entity | < 2 seconds |

---

*← [Functional Flow & Delivery](05-functional-flow-and-delivery.md) | Back to [README](../README.md) | Next: [Architecture Overview](07-architecture-overview.md) →*
