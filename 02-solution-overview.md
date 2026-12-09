# Solution Overview & Business Objectives

**Section:** 02  
**Parent:** [README](../README.md)  
**Classification:** Internal — Confidential  

---

## 4. Proposed Solution Overview

### 4.1 What Is the Programmable Trade Wallet?

The **Programmable Trade Wallet** is a bank-operated platform that provides:

1. **A digital wallet layer** — buyer and seller each hold a bank-issued digital wallet linked to their corporate bank account. Wallets hold real bank money (or bank-backed credit commitments), not crypto tokens.

2. **A conditional settlement engine** — a bank-operated rules engine (not a permissionless blockchain) that holds, earmarks, or commits funds and releases payment automatically when defined trade conditions are satisfied.

3. **A delivery confirmation integration layer** — integrates with logistics APIs (e.g., DHL, Maersk, DB Schenker), track-and-trace systems, and document validation services to confirm actual delivery events.

4. **A dispute and override workflow** — a structured bank-mediated dispute management process with defined escalation paths, freeze conditions, and partial settlement capability.

The platform does **not** require a public blockchain. It is a **bank-operated, auditable, permissioned rules engine** that enforces programmable payment conditions.

---

### 4.2 How It Acts as a Digital Escrow / Programmable LC

| Traditional LC Function | Programmable Trade Wallet Equivalent |
|---|---|
| Bank issues LC as payment guarantee | Bank creates a Conditional Payment Agreement (CPA) in the platform |
| Buyer's bank holds/blocks buyer funds | Wallet holds, earmarks, or issues credit-backed commitment |
| Seller presents documents | Logistics API + document validator confirms delivery |
| Bank checks documents (5–7 days) | Rules engine evaluates conditions (seconds to minutes) |
| Bank releases payment to seller | Settlement engine auto-releases funds to seller wallet |
| Amendment request and review | Configurable condition amendment with digital audit trail |
| ICC dispute arbitration | Bank-mediated structured dispute workflow |

---

### 4.3 Key Design Philosophy

| Principle | Rationale |
|---|---|
| **Bank is the trusted operator** | Not a smart contract on a permissionless chain. Critical for regulatory credibility and enterprise adoption. |
| **Conditions are explicit** | Agreed at trade initiation, not inferred post-hoc. Both parties sign the CPA. |
| **Delivery confirmation is event-driven** | From trusted logistics oracles, not document-driven. Harder to defraud. |
| **Buyer liquidity is preserved** | Three-mode funding model (see [Commercial Design](04-commercial-design.md)). |
| **Every action generates an immutable audit trail** | Suitable for regulatory review and dispute resolution. |
| **Platform does not disintermediate the bank** | It gives the bank a superior digital operating model and new fee income. |

---

### 4.4 What This Is Not

To avoid scope drift, it is important to clearly state what the Programmable Trade Wallet is **not**:

- **Not a retail cashback wallet.** This is an enterprise product for corporate treasury and procurement teams.
- **Not a blockchain/DLT product.** No public blockchain, no crypto, no tokens. Bank-operated rules engine.
- **Not a replacement for all payment types.** It is specifically for conditional trade finance settlements.
- **Not a prepayment product.** The three-mode funding model explicitly avoids forcing buyers to pre-pay.
- **Not a new payment rail.** It instructs the bank's existing payment infrastructure. It does not replace FPS, CHAPS, or SWIFT.

---

### 4.5 Scenario Walkthrough — Happy Path

> **Scenario:** UK manufacturing buyer purchases £500,000 of industrial components from a UK supplier.

1. Both parties are onboarded wallet holders. Buyer selects **Mode 3 (credit-backed)** — no cash leaves buyer's account yet.
2. Buyer creates a trade on the platform: £500,000, delivery expected by 30 June, logistics via DHL.
3. Platform draws a **Conditional Payment Commitment** against buyer's trade finance credit facility (headroom reduced by £500k).
4. Seller receives the CPA and the bank-backed payment guarantee. Seller ships goods with DHL reference AWB-123456.
5. Platform subscribes to DHL's delivery webhook for AWB-123456.
6. DHL delivers goods on 28 June. DHL's system fires a signed webhook to the platform: `DELIVERED`, timestamp 28 June 14:32.
7. Platform validates: signature valid, tracking reference matches CPA, delivery within window.
8. **Dispute window opens: 48 hours.** Buyer and seller are notified.
9. 30 June 14:32 — dispute window expires. No dispute raised.
10. **Rules engine fires:** All conditions met. Settlement instruction sent.
11. Bank credits seller's wallet £500,000. Buyer's credit facility is drawn down £500,000.
12. **Cycle time: 2 days from delivery. Traditional LC equivalent: 10–21 days.**

---

### 4.6 Scenario Walkthrough — Dynamic Discounting

> **Scenario:** Same trade. Seller has a cash flow need and initiates a dynamic discount.

After step 7 (delivery confirmed), the seller offers: **"Accept 0.4% discount (£2,000) for immediate settlement rather than waiting 48 hours."**

- Buyer's treasury team receives the offer notification.
- Buyer accepts — £2,000 discount improves buyer's P&L.
- Platform immediately triggers settlement at **£498,000**.
- Seller receives cash today instead of in 48 hours.
- Both parties benefit. Bank may optionally fund the early payment and earn the discount yield.

---

## 5. Business Objectives

| # | Objective | Success Indicator |
|---|---|---|
| BO-01 | Reduce trade settlement cycle time by at least 70% vs. traditional LC | Cycle time < 48 hours for standard transactions |
| BO-02 | Reduce manual document review operations by 80% | Operations headcount per transaction ratio |
| BO-03 | Provide payment certainty for sellers without destroying buyer working capital | Seller NPS > 75; buyer liquidity metrics stable |
| BO-04 | Reduce dispute rate and dispute resolution time | Dispute rate < 2%; resolution time < 5 business days |
| BO-05 | Create a scalable, bank-operated platform generating fee revenue | Platform fee income per transaction |
| BO-06 | Achieve regulatory compliance for a PRA/FCA-regulated environment | Zero regulatory findings at internal audit |
| BO-07 | Enable dynamic discounting as a value-added commercial lever | Dynamic discount programme adoption rate |
| BO-08 | Build a foundation for future cross-border, multi-bank extensibility | Architecture supports multi-entity model |

---

### 5.1 Commercial Value Model

The platform generates revenue through multiple mechanisms:

| Revenue Stream | Description | Phase |
|---|---|---|
| **Platform transaction fee** | Per-CPA fee (basis points on trade value) | Phase 1 |
| **Commitment fee (Mode 3)** | Annualised fee on credit-backed CPA facility headroom | Phase 1 |
| **Dynamic discounting yield** | Bank-funded early settlement — bank earns discount spread | Phase 1 |
| **Premium SLA tier** | Faster dispute resolution for high-value clients | Phase 2 |
| **API access fees** | Third-party bank/ERP integrations | Phase 3 |
| **Supply chain finance** | Full reverse factoring programme built on top of platform | Phase 3 |

---

*← [Problem & Context](01-problem-and-context.md) | Back to [README](../README.md) | Next: [Actors & Scope](03-actors-and-scope.md) →*
