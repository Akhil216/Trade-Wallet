# Key Personas, Scope & Core Product Principles

**Section:** 03  
**Parent:** [README](../README.md)  
**Classification:** Internal — Confidential  

---

## 6. Key Personas / Actors

### 6.1 Buyer (Corporate Importer / Purchasing Entity)

**Profile:** Corporate treasury or procurement team at a mid-to-large enterprise. Has working capital constraints and cash flow cycles to manage.

**Goals:**
- Guarantee delivery before payment leaves their control.
- Preserve liquidity — avoid pre-funding large amounts upfront.
- Reduce administrative burden of LC application.
- Gain visibility into shipment status in real time.

**Pain Points:**
- Traditional LC requires upfront cash deposit or credit facility utilisation before goods even ship.
- Manual amendment process is slow when trade terms change.
- Limited real-time visibility into where the transaction stands.
- Discrepancy fees and amendment charges create unpredictable costs.

**Key Interaction Points:** Trade initiation, funding mode selection, condition setting, dispute escalation, settlement confirmation.

**Buyer's success metric:** Working capital neutral or positive vs. traditional LC, with improved visibility.

---

### 6.2 Seller (Corporate Exporter / Supplier / Beneficiary)

**Profile:** Corporate supplier or exporter — may range from a large manufacturer to a mid-market supplier. Highly sensitive to payment certainty and working capital speed.

**Goals:**
- Receive guaranteed payment upon delivery of goods.
- Reduce time between shipment and settlement.
- Access early payment options (dynamic discounting) if advantageous.
- Minimise document preparation and correction overhead.

**Pain Points:**
- Traditional LC discrepancy rejection causes payment delays — often due to minor formatting errors, not genuine delivery failures.
- No visibility into buyer creditworthiness or payment status.
- Long payment cycles damage working capital and force expensive invoice discounting.
- Correction of discrepant documents is time-consuming and sometimes impossible before expiry.

**Key Interaction Points:** Trade acknowledgement, shipment creation, delivery confirmation trigger, dynamic discount offer, settlement receipt.

**Seller's success metric:** Payment received within 48 hours of confirmed delivery, with bank-grade payment guarantee.

---

### 6.3 Issuing Bank / Platform Bank (Lloyds-Style Enterprise Bank)

**Profile:** The bank operates the Programmable Trade Wallet platform. Serves both buyer and seller in a closed-loop or semi-open ecosystem.

**Goals:**
- Generate fee income (platform fees, commitment fees, dynamic discounting spread).
- Deepen client relationships through value-added trade services.
- Reduce operational cost of trade operations centre.
- Maintain regulatory compliance and risk controls.
- Build a defensible digital trade platform.

**Responsibilities:**
- Issue wallets and manage KYC/AML onboarding.
- Operate the conditional settlement engine.
- Act as the trusted dispute resolution authority.
- Provide credit commitment facilities for credit-backed funding mode.
- Maintain immutable audit trail.

**Bank's success metric:** Increased trade finance revenue per client; reduced operations cost per transaction; zero regulatory findings.

---

### 6.4 Logistics Provider / Tracking System

**Profile:** Third-party logistics companies (e.g., DHL, Maersk, DB Schenker), freight forwarders, or customs authorities providing electronic proof-of-delivery or shipment tracking.

**Role in the Platform:**
- Acts as a **trusted oracle** — the primary source of delivery confirmation events.
- Provides signed, timestamped delivery confirmation events via API.
- May provide in-transit status updates (in transit, customs cleared, delivered).

**Integration Pattern:** REST/webhook or EDI API. Events are cryptographically signed or delivered over mTLS-authenticated channels.

**Key constraint:** The logistics provider is an independent third party with no financial interest in the trade outcome — this is what makes them a credible oracle.

---

### 6.5 Document Validation Service

**Profile:** A trusted third-party or bank-operated service that validates trade documents (bills of lading, inspection certificates, customs entries) for authenticity and compliance.

**Role in the Platform:**
- Acts as a **secondary oracle** when logistics API confirmation is insufficient or unavailable.
- Validates document integrity (hash, signature, issuer).
- Performs structured compliance checks against trade contract terms.

**Examples:** Bolero, essDOCS, ICC Digital Standards Initiative (DSI) compliant document platforms, or the bank's own document processing service.

**Key constraint:** Document validation confirms document compliance, not physical delivery. This limitation is always noted explicitly in the audit trail.

---

### 6.6 Compliance / Operations / Disputes Team

**Profile:** Internal bank teams responsible for AML/KYC, regulatory compliance, trade operations, and exception handling.

**Sub-roles:**

| Team | Role |
|---|---|
| **Compliance Team** | Screens trades against sanctions lists, performs AML monitoring, approves high-value or high-risk transactions. |
| **Operations Team** | Manages exception cases, manual overrides, and escalations that cannot be resolved automatically. |
| **Disputes Team** | Reviews and adjudicates disputes raised by buyer or seller. Has authority to release, freeze, partially settle, or refund. |

**Key constraint:** This team is a **last resort**, not the primary process. The design goal is for 90%+ of trades to settle automatically without human intervention.

---

## 7. Scope

### 7.1 In Scope for MVP

| # | Capability |
|---|---|
| S-01 | Bank-issued digital wallet for corporate buyers and sellers (GBP, domestic) |
| S-02 | Three-mode funding model: pre-funded, earmarked, and bank credit-backed |
| S-03 | Conditional Payment Agreement (CPA) creation and lifecycle management |
| S-04 | Integration with at least one logistics tracking API (primary oracle) |
| S-05 | Document validation (secondary oracle) via structured document upload |
| S-06 | Automated settlement release on confirmed delivery |
| S-07 | Automatic refund / reservation release on expiry |
| S-08 | Structured dispute workflow with bank mediation |
| S-09 | Immutable audit trail for all events |
| S-10 | AML/KYC/sanctions screening integration |
| S-11 | Role-based access control for bank operations and dispute teams |
| S-12 | Dynamic discounting offer workflow (seller-initiated, buyer-approved) |
| S-13 | Notification services (email, secure message) for key lifecycle events |
| S-14 | Management reporting and operational dashboard |

### 7.2 Out of Scope for MVP

| # | Capability | Future Phase |
|---|---|---|
| OS-01 | Multi-bank / correspondent bank participation | Phase 3 |
| OS-02 | Cross-border / foreign currency settlement | Phase 2/3 |
| OS-03 | Secondary market trading of conditional payment agreements | Phase 3 |
| OS-04 | Distributed ledger / DLT network integration | Phase 3 |
| OS-05 | Full self-service amendment flows (complex conditions) | Phase 2 |
| OS-06 | Automated FX hedging integration | Phase 2 |
| OS-07 | Open API / third-party bank onboarding | Phase 3 |
| OS-08 | Mobile app for corporate users | Phase 2 |
| OS-09 | Insurance integration (trade credit insurance) | Phase 2 |
| OS-10 | Commodity-specific oracle integrations (e.g., IoT, temperature monitoring) | Phase 2 |

---

## 8. Core Product Principles

### P-01: Payment Certainty for Sellers
The seller must have a binding, bank-backed assurance that payment will be released upon confirmed delivery. The platform's value to sellers depends entirely on the strength of this guarantee. Anything that weakens this guarantee weakens the commercial proposition.

### P-02: Liquidity Preservation for Buyers
The platform must not require buyers to pre-fund every transaction in full. Multiple funding modes allow buyers to choose the model that best fits their treasury strategy. A commercially weak liquidity model kills buyer adoption. See [Commercial Design](04-commercial-design.md) for full detail.

### P-03: Reduced Manual Intervention
Conditions should be evaluated and settled automatically in the majority of cases. Manual intervention is reserved for exception handling only. The operations team is a last resort, not the primary process. Target: >90% straight-through processing.

### P-04: Configurable Risk Controls
The bank must be able to configure risk controls by client segment, transaction size, geography, and commodity type. Risk appetite is not one-size-fits-all. Rule changes require four-eyes approval and are fully audited.

### P-05: Programmable Settlement
Settlement is event-driven, not time-driven or document-driven by default. The rules engine evaluates real-world events and triggers payment automatically.

### P-06: Enterprise-Grade Controls
Every aspect of the platform must meet enterprise banking standards: PRA/FCA regulatory compliance, GDPR data protection, ISO 27001 information security, SOC 2 operational controls, and full audit capability.

### P-07: Bank as Trusted Intermediary
The bank is the trust anchor, dispute authority, and liquidity provider. The platform does not disintermediate the bank — it gives the bank a superior digital operating model.

### P-08: Simplicity of Integration
Corporate clients should be able to integrate via standard REST APIs or use the bank's web portal. Integration should not require specialist blockchain skills.

---

*← [Solution Overview](02-solution-overview.md) | Back to [README](../README.md) | Next: [Commercial Design](04-commercial-design.md) →*
