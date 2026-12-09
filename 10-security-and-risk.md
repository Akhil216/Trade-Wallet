# Security & Control Design / Risk Register

**Section:** 10  
**Parent:** [README](../README.md)  
**Classification:** Internal — Confidential  

---

## 21. Security & Control Design

### 21.1 HSM / Key Custody

All cryptographic keys are generated and stored in a **FIPS 140-2 Level 3 Hardware Security Module**. This is non-negotiable for a platform that issues bank-backed payment commitments and signs settlement instructions.

| Key Type | Purpose | Rotation Schedule |
|---|---|---|
| Settlement Signing Key | Signs all settlement instructions before submission to payment infrastructure | Annual |
| API Signing Key | Signs outbound webhook payloads to clients | Quarterly |
| Document Hash Key | Derives document integrity hashes | Annual |
| Data Encryption Keys (DEK) | Encrypts sensitive data at rest | Annual |
| Key Encryption Keys (KEK) | Encrypts DEKs (Key hierarchy) | Per PKI schedule |

**Key management hierarchy:** Root Key (HSM-held) → Key Encryption Keys → Data Encryption Keys. Keys never leave the HSM in plaintext. All signing operations execute within the HSM boundary.

---

### 21.2 Multi-Factor Authentication

| User Type | MFA Standard | Preferred Method |
|---|---|---|
| Corporate users (buyers/sellers) | TOTP (minimum) | FIDO2/WebAuthn device authenticator |
| Bank operations team | FIDO2/WebAuthn hardware token (mandatory) | YubiKey or equivalent |
| Disputes adjudicators | FIDO2/WebAuthn hardware token (mandatory) | Hardware token |
| Platform administrators | FIDO2/WebAuthn hardware token (mandatory) + step-up for config changes | Hardware token |

**Step-up authentication** required for:
- High-value transaction approvals (above dual-auth threshold).
- Dispute rulings.
- Platform configuration changes.
- Override actions.

---

### 21.3 Transaction Signing

Every settlement instruction is cryptographically signed before submission to the payment infrastructure:

**Signed payload fields:**
- `cpa_id`
- `settlement_type`
- `amount`
- `currency`
- `debtor_wallet_id`
- `creditor_wallet_id`
- `idempotency_key`
- `instructed_at` (timestamp)

**Signature scheme:** ECDSA with P-256 curve, SHA-256 digest. Payment infrastructure validates the signature on receipt and rejects unsigned or invalidly signed instructions.

This ensures that even if an internal service is compromised, it cannot generate valid settlement instructions without access to the HSM-held signing key.

---

### 21.4 Immutable Audit Trail

| Control | Implementation |
|---|---|
| Append-only storage | Audit log storage configured as write-once. No UPDATE or DELETE operations permitted. |
| Hash chain | Each audit event includes a SHA-256 hash of the previous event, forming an unbreakable chain. |
| Merkle checkpointing | Periodic Merkle tree root hash computed and stored externally (e.g., timestamped external storage). Enables rapid integrity verification without replaying the entire log. |
| Isolated storage | Audit logs replicated to a separate storage account with independent access controls. Even a platform compromise cannot retroactively alter the audit log. |
| Retention | 7 years minimum (PRA/FCA). Long-term cold storage with retrieval SLA of 24 hours. |
| Access | Read-only for auditors and compliance. No platform user has write access to the audit store. |

---

### 21.5 Role-Based Access Control (RBAC)

| Role | Permissions Summary |
|---|---|
| **Buyer User** | View own trades; initiate trades; raise disputes; accept/decline discount offers |
| **Seller User** | View own trades; create shipments; upload documents; initiate discount offers |
| **Bank Operations** | View all trades; manage disputes (within authority level); initiate manual overrides (dual-auth required) |
| **Disputes Adjudicator** | Full dispute case management; issue rulings (dual-sign above threshold) |
| **Compliance Officer** | View all trade data; raise compliance holds; access AML screening results; read audit trail |
| **Platform Administrator** | System configuration; user management; integration management (all changes audit-logged; four-eyes for config changes) |
| **Auditor** | Read-only access to all audit logs and trade data. Zero write permissions. |

**Principle of least privilege:** Every role has only the permissions necessary for its function. Permission reviews conducted quarterly.

**Segregation of duties:** No single user can both initiate a trade and approve a high-value settlement override.

---

### 21.6 AML / KYC / Sanctions

| Control | Detail |
|---|---|
| Onboarding screen | All corporate entities screened via bank's existing KYC/CDD process before wallet activation |
| Trade initiation screen | Buyer and seller screened at every new CPA creation |
| Periodic re-screen | All active wallet holders re-screened on a regular schedule |
| Sanctions lists covered | OFAC, HM Treasury (UK), EU Consolidated List, UN Consolidated List |
| High-risk hold | Trades above configurable value threshold, involving restricted jurisdictions, or sensitive commodity codes are held for manual compliance review before CPA activation |
| AML monitoring | All trade values and settlement flows pass through bank's existing AML transaction monitoring engine |

**Critical design principle:** The platform does **not** build parallel AML/KYC infrastructure. It integrates with the bank's existing, regulated systems. This ensures compliance with PRA/FCA requirements without creating duplicate, potentially inconsistent controls.

---

### 21.7 Fraud Monitoring

Real-time fraud rules applied to all trade activity:

| Rule | Description |
|---|---|
| Velocity check | Multiple CPAs created in a short window by the same buyer or seller → flag for review |
| Value anomaly | Trade value significantly above historical average for that counterparty pair → flag |
| New counterparty + high value | First transaction with a new counterparty above threshold → flag |
| Logistics reference reuse | Same tracking reference used across multiple CPAs → reject and alert |
| Geographic implausibility | Delivery event timestamp implies impossible transit time → flag as anomalous |
| Round-amount pattern | Unusual clustering of round-number trade values → flag for investigation |

Fraud alerts pause automated settlement and create an operations alert. The operations team reviews and approves, or routes to disputes.

---

### 21.8 Oracle Hardening

The Oracle Layer is a primary attack surface — a compromised oracle could trigger wrongful settlement.

| Control | Detail |
|---|---|
| mTLS for all logistics API connections | Mutual TLS ensures both the platform and the logistics provider authenticate to each other |
| Webhook payload signing | HMAC-SHA256 signed payloads mandatory; unsigned payloads rejected at ingress without processing |
| IP allowlisting | Logistics provider API sources allowlisted where provider supports fixed IP ranges |
| Credential rotation | Logistics provider API credentials rotated on schedule; stored in HSM-backed secrets management |
| Rate limiting | Inbound webhook rate limiting prevents denial-of-service via webhook flooding |
| Duplicate event detection | Provider event reference + CPA ID must be unique; duplicate combinations are rejected |
| Anomaly detection | Delivery events with implausible location or timing data are escalated rather than auto-processed |
| Provider whitelist | Only approved logistics providers on the platform's whitelist can trigger settlement events |

---

### 21.9 Secure API Design

| Control | Detail |
|---|---|
| Authentication | OAuth 2.0 Client Credentials (M2M); Authorisation Code + PKCE (user-facing) |
| Input validation | All inputs validated at API Gateway layer before reaching internal services. Reject on schema violation. |
| Error responses | Sanitised — no stack traces, internal references, database errors, or sensitive data in error responses |
| Rate limiting | All public API endpoints rate-limited. Abuse patterns trigger temporary blocks and alerts. |
| API versioning | Breaking changes require new version (`/v2/`); old versions deprecated with defined sunset |
| CORS policy | Strict origin allowlisting for browser-based API calls |
| Security headers | HSTS, CSP, X-Frame-Options, X-Content-Type-Options on all web responses |
| Dependency management | All third-party dependencies tracked; security patches applied within defined SLA (critical: 24 hours) |

---

## 22. Risk Register

### 22.1 Commercial Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Low buyer adoption due to perceived liquidity impact | Medium | High | Three-mode funding model preserves working capital; clear buyer education at onboarding |
| Low seller adoption if payment guarantee is not credible | Medium | High | Mode 3 (bank-backed CPC) provides bank-grade guarantee equivalent to traditional LC |
| Pricing pressure from lower-cost competitors | Low | Medium | Differentiate on cycle time reduction, operational savings, and dynamic discounting |
| Platform dependency on small number of pilot clients | Medium | High | Design for multi-client scalability from MVP; target diversified pilot cohort |

---

### 22.2 Regulatory Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| FCA/PRA classification of CPC as a regulated financial instrument | Medium | High | Engage legal counsel early; design CPC as a bank product under existing trade finance framework |
| GDPR compliance breach in trade data handling | Low | High | Data residency controls; data classification; regular GDPR assessment |
| AML/sanctions failure for a screened transaction | Low | Critical | Integrate with existing bank AML infrastructure; do not build parallel screening |
| Changes in trade finance regulations (UCP 600 revision, MLETR) | Low | Medium | Monitor ICC/UNCITRAL developments; ensure architecture can adapt without core redesign |

---

### 22.3 Smart Contract / Rules Logic Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Rules engine bug causes incorrect settlement | Low | Critical | Comprehensive test coverage; dual-authorisation for rule changes; shadow mode testing before production |
| Race condition in concurrent CPA state transitions | Medium | High | Optimistic locking (version field on CPA); idempotent settlement instructions |
| Rules configuration error by operations team | Medium | Medium | Rule changes require four-eyes approval; change management process; full audit trail |
| Settlement instruction replay attack | Low | Critical | Idempotency keys; settlement instruction signing; duplicate detection |

---

### 22.4 Delivery Fraud Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Compromised logistics API fires fraudulent delivery event | Low | Critical | mTLS; payload signing; anomaly detection; dual confirmation for high-value trades |
| Seller collusion with logistics provider to fake delivery | Low | High | Cross-reference logistics event with document validation; manual review above value threshold |
| Document forgery (secondary confirmation route) | Medium | High | Document integrity hash; issuer validation; document authority integration |
| Buyer fraudulently raising dispute on genuine delivery | Medium | Medium | Evidence-based adjudication; documented SLA; costs of abusive disputes may be charged to disputing party |

---

### 22.5 Adoption Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Target sellers not onboarded to platform | Medium | High | Bank-led seller onboarding programme; buyer-driven seller invitation workflow |
| Logistics API coverage gaps for target corridors | Medium | Medium | Pre-integrate top 3–5 providers before MVP; document validation as fallback for all others |
| ERP integration complexity delays corporate adoption | Medium | Medium | Web portal as primary channel for MVP; ERP API connectors as Phase 2 |

---

### 22.6 Interoperability Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Cross-border trades require correspondent bank (out of MVP scope) | High (for cross-border) | High | Explicitly scope MVP to domestic GBP; design data model to support multi-bank extension from day one |
| Counterparty's bank not on platform | High | Medium | Closed-loop design for MVP; seller does not need own bank if wallet-native |
| Future DLT integration breaks current settlement model | Low | Medium | Architecture decouples settlement from channel; DLT layer can be added without re-architecting core |

---

### 22.7 Risk Treatment Summary

| Risk Category | Residual Risk | Risk Owner |
|---|---|---|
| Commercial | Medium | Product & Commercial |
| Regulatory | Low (with legal sign-off) | Legal & Compliance |
| Rules Logic | Low (with testing controls) | Engineering & Architecture |
| Delivery Fraud | Low (with oracle hardening) | Security & Architecture |
| Adoption | Medium | Product & Client Success |
| Interoperability | Low (MVP-scoped) | Architecture |

---

*← [Rules Engine](09-rules-engine.md) | Back to [README](../README.md) | Next: [Roadmap & Integration](11-roadmap-and-integration.md) →*
