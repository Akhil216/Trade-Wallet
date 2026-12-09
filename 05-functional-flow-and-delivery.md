# Functional Flow, Delivery Confirmation & Dispute Management

**Section:** 05  
**Parent:** [README](../README.md)  
**Classification:** Internal — Confidential  

---

## 10. Detailed Functional Flow

### 10.1 Phase 1: Trade Initiation

1. **Buyer accesses Programmable Trade Wallet portal** (web or API integration with their ERP/procurement system).
2. **Buyer creates a new trade record**, specifying:
   - Counterparty (seller — must be an onboarded wallet holder or invited to onboard).
   - Trade value and currency (GBP for MVP).
   - Goods/services description and commodity code.
   - Delivery location and expected delivery window (start date, end date).
   - Delivery confirmation method preference (logistics API / document / both).
   - Logistics provider and shipment reference (or placeholder for later).
   - Funding mode selection (Pre-Funded / Earmarked / Credit-Backed).
3. **Platform performs pre-initiation checks:**
   - AML/sanctions screening on buyer and seller.
   - Credit facility validation (if Mode 3 — checks headroom).
   - Wallet balance sufficiency check (if Mode 1 or 2).
4. **Buyer submits trade initiation.** Trade moves to `DRAFT` state.

---

### 10.2 Phase 2: Wallet Linking and Funding

**Mode 1 — Pre-Funded:**
- Buyer transfers funds to Programmable Trade Wallet from linked current account.
- Platform records wallet credit event with timestamp and reference.
- On CPA creation, funds are ringfenced for the specific trade.

**Mode 2 — Earmarked:**
- Platform places earmark on buyer's existing wallet balance equal to trade value.
- Earmark is recorded as a hold event; available balance is reduced accordingly.
- Seller receives confirmation that earmark is in place (visible in trade dashboard).

**Mode 3 — Credit-Backed:**
- Platform checks buyer's Trade Wallet Credit Facility (available headroom).
- On CPA creation, a Conditional Payment Commitment (CPC) is issued and recorded.
- Seller receives CPC instrument reference — this is the bank-backed guarantee.
- Facility headroom is reduced by the commitment amount.

---

### 10.3 Phase 3: Trade Condition Capture

The buyer and seller agree on conditions for payment release. Conditions are captured in the **Conditional Payment Agreement (CPA)**:

| Condition Field | Description | Example |
|---|---|---|
| Primary confirmation | Logistics API delivery event | DHL `DELIVERED` webhook |
| Secondary confirmation | Validated document | Signed delivery receipt |
| Delivery window | Not-before / not-after dates | 15 Jun – 30 Jun 2026 |
| Partial delivery rules | Whether partial delivery triggers partial payment | Optional, disabled by default |
| Dispute window | Period after delivery during which buyer can raise dispute | Default: 48 hours |
| Dynamic discount terms | Early payment discount rate and timeline | Optional — seller configures |

---

### 10.4 Phase 4: Conditional Payment Agreement Generation

1. Platform generates a CPA (immutable digital record).
2. CPA is **digitally acknowledged** by both buyer and seller (platform signature, or separate e-sign if required by jurisdiction).
3. CPA reference number assigned (e.g., `CPA-2026-001234`).
4. CPA is linked to: wallet entries, credit commitments, and shipment record.
5. **Seller receives CPA confirmation** — this is the seller's payment guarantee.
6. Audit event logged: `CPA_CREATED`, signed by both parties, with CPA hash.
7. Trade moves from `DRAFT` to `FUNDED_RESERVED` state.

---

### 10.5 Phase 5: Shipment Creation

1. Seller creates a shipment record, specifying:
   - Logistics provider (from the platform's approved provider list).
   - Shipment/AWB/BL reference.
   - Expected dispatch date and expected arrival date.
   - Document references (if document-based confirmation required).
2. Platform activates logistics API polling / webhook subscription for the shipment reference.
3. Trade moves to **`IN_TRANSIT`** state.
4. Expiry timer starts.
5. Buyer receives notification: *Shipment dispatched.*

---

### 10.6 Phase 6: Delivery Confirmation

Governed by the Delivery Confirmation Model (Section 11 below). In summary:

1. Logistics API fires a delivery event with confirmation code, timestamp, and GPS/location data.
2. Platform receives and validates the event (signature check, reference match, timestamp within delivery window).
3. Document validation (if required): Seller uploads document; platform validates hash, issuer, and compliance.
4. Rules engine evaluates all conditions.
5. If all conditions satisfied and no dispute → proceed to settlement.
6. If conditions not met or conflicting data → freeze and raise dispute.

---

### 10.7 Phase 7: Settlement Release / Refund / Dispute

**Automatic Settlement (Happy Path):**
- Rules engine confirms delivery.
- Dispute window expires without buyer raising a dispute.
- Platform instructs settlement: transfer funds / execute credit drawdown to seller.
- Settlement confirmation sent to both parties.
- Audit trail closed.

**Expiry / Non-Delivery:**
- Delivery window expires without confirmed delivery.
- Platform automatically cancels the CPA.
- Mode 1/2: Earmark released; funds return to buyer available balance.
- Mode 3: CPC cancelled; facility headroom restored.
- Both parties notified.

**Dispute:**
- Buyer raises dispute during dispute window, or compliance flags the trade.
- Platform freezes settlement.
- Dispute workflow invoked (Section 12).

**Dynamic Discount (Early Settlement):**
- Seller offers discount; buyer accepts.
- Immediate settlement at discounted amount triggered, bypassing remaining dispute window.

---

## 11. Delivery Confirmation Model

### 11.1 The Problem with Document-Only Confirmation

Traditional LC payment is triggered by document presentation, not by actual goods delivery. This creates:

- **Documentary fraud risk:** A fraudulent bill of lading can trigger payment even if goods were never shipped.
- **Discrepancy delays:** Minor document errors trigger rejection and delay, even when goods were delivered correctly.
- **No real-time visibility:** Neither party knows the delivery status until documents are presented — sometimes days after actual delivery.

The Programmable Trade Wallet moves beyond document-only confirmation by establishing a **hierarchy of delivery confirmation methods**.

---

### 11.2 Confirmation Method Hierarchy

#### Primary: Logistics API / Tracking System Integration

**What it is:** Direct integration with logistics providers via their APIs. A delivery event (e.g., "Delivered" status with timestamp, location, and recipient signature) is received as a signed webhook or polled API response.

**Why it is the best primary source:**
- Machine-readable, auditable, and timestamped.
- Delivered by the logistics operator independent of the buyer or seller.
- Difficult to forge without compromising the logistics provider's system.
- Enables real-time settlement triggering without any manual step.

**Implementation:**
- Platform maintains an integration registry of supported logistics API providers.
- On shipment creation, platform registers a delivery event subscription against the tracking reference.
- On delivery event receipt, platform validates the payload signature (HMAC or OAuth-signed webhook), checks the shipment reference matches the CPA, and checks the delivery timestamp is within the agreed window.

**Supported event types:**

| Event | Platform Action |
|---|---|
| `DELIVERED` | Primary trigger for settlement evaluation |
| `ATTEMPTED_DELIVERY` | No settlement; flag for review; buyer notified |
| `CUSTOMS_HELD` | Flag; buyer notification; potential extension request |
| `LOST_IN_TRANSIT` | Automatic dispute workflow trigger |
| `IN_TRANSIT` | Status update only; no action |

---

#### Secondary: Digital Document Validation

**What it is:** Seller uploads a signed delivery receipt, bill of lading, or inspection certificate. Platform validates the document's authenticity, integrity (SHA-256 hash check), issuer identity, and compliance with CPA terms.

**When used:**
- Logistics API integration is unavailable for the specific provider.
- Goods are delivered via non-standard channels (e.g., bulk cargo, direct collection, air freight with limited API).
- As a supplementary confirmation alongside logistics API (dual confirmation mode for high-value trades).

**Limitation:** Document validation does not confirm actual physical delivery — only that a compliant document was presented. This limitation is explicitly noted in the audit trail.

---

#### Tertiary / Fallback: Manual Review and Bank Adjudication

**What it is:** Where neither logistics API nor document validation can provide conclusive confirmation, the matter is escalated to the bank's trade operations team for manual review and adjudication.

**When triggered:**
- Logistics API confirmation received but buyer disputes validity.
- Document submitted but automated validation fails.
- Conflicting signals: logistics API says delivered; buyer disputes receipt.
- Logistics provider not on platform's approved integration list.
- Any delivery event flagged as anomalous by fraud monitoring.

---

### 11.3 Recommended Hybrid Approach for MVP

```
Priority 1: Logistics API Event
           ↓ if unavailable or inconclusive
Priority 2: Validated Digital Document
           ↓ if inconclusive or disputed
Priority 3: Manual Bank Review (SLA: 2 business days)
```

**MVP logistics provider targets:** DHL (Express API), FedEx (Track API), Royal Mail (Click & Drop / Tracking API). All three support webhook delivery notifications.

---

### 11.4 Oracle Hardening and Anti-Fraud Controls

- All logistics API integrations must use **mutual TLS (mTLS)** or **signed webhook payloads** (HMAC-SHA256).
- Platform maintains a **whitelist of approved logistics providers** — no unapproved sources accepted.
- **Duplicate delivery event detection** — same shipment reference cannot trigger settlement twice.
- **Anomaly detection:** Delivery events received outside plausible geographic or timing windows are flagged.
- Logistics provider credentials rotated on schedule and stored in HSM-protected secrets vault.
- All inbound webhook payloads are validated before any business logic executes.

---

## 12. Dispute Management Model

### 12.1 Dispute Triggers

A dispute can be raised by the buyer during the dispute window (default: 48 hours post-delivery confirmation) or by the bank's fraud/compliance monitoring system.

| Trigger | Description |
|---|---|
| Buyer disputes delivery | Buyer claims goods not received or received in incorrect condition |
| Conflicting delivery signals | Logistics API says delivered; buyer denies receipt |
| Document discrepancy | Documents do not match CPA terms |
| Logistics provider fraud flag | Logistics provider reports shipment compromised |
| Compliance/AML flag | Compliance system flags transaction for review |
| Partial delivery dispute | Goods partially delivered; dispute over partial payment |
| Force majeure | External event (e.g., port closure, customs seizure) prevents delivery |

---

### 12.2 Freeze Conditions

On any dispute trigger, the platform **immediately**:

1. **Freezes settlement** — no payment proceeds until dispute is resolved.
2. **Locks the CPA** — no amendments, cancellations, or modifications permitted during dispute.
3. **Notifies both parties** — buyer and seller receive dispute notification with reference number and SLA deadline.
4. **Notifies disputes team** — case is created and assigned with SLA clock started.
5. **Records freeze event** — immutable audit log entry with timestamp, trigger reason, and initiating user/system.

---

### 12.3 Manual Review Process

| Step | Timing | Action |
|---|---|---|
| Case Triage | T+0 to T+4 hours | Disputes team reviews available evidence; determines dispute category; may request additional evidence |
| Evidence Collection | T+4 hours to T+2 days | Structured evidence submission via portal; logistics provider contacted if necessary |
| Adjudication | T+2 to T+5 business days | Ruling issued with documented reasoning; dual-sign for high-value disputes above threshold |

**Ruling options:**
- **Full Release:** Delivery confirmed; payment released to seller in full.
- **Partial Release:** Partial delivery confirmed; partial payment released; remainder refunded to buyer.
- **Full Refund:** Delivery not confirmed; funds refunded / reservation released to buyer.
- **Extended Investigation:** Referred to senior operations or external authority (rare; reserved for complex fraud cases).

---

### 12.4 Override Logic

| Override Type | Who Can Invoke | Controls Required |
|---|---|---|
| System override (manual settlement/refund) | Bank operations team | Dual authorisation + documented reason |
| Emergency freeze | Compliance or risk team | Senior sign-off within 4 hours |
| Regulatory hold | Authorised personnel only | Court order / regulator instruction required |

All overrides generate a permanent, signed audit log entry. No override can be performed without leaving a complete trail.

---

### 12.5 Partial Settlement

Partial settlement is supported in the following cases:

- **Partial delivery confirmed:** Logistics API or documents confirm delivery of a defined portion of goods.
- **Agreement reached in dispute:** Both parties agree to a partial settlement via the platform portal.
- **Disputes team ruling:** Adjudicator determines partial settlement is appropriate.

**Mechanics:** Settlement instruction is split — portion X released to seller; portion Y refunded to buyer. Both transactions are logged as separate settlement events with linked CPA reference. Dynamic discounting, if applicable, is applied proportionally.

---

*← [Commercial Design](04-commercial-design.md) | Back to [README](../README.md) | Next: [Requirements](06-requirements.md) →*
