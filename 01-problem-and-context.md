# Problem Statement & Current-State Analysis

**Section:** 01  
**Parent:** [README](../README.md)  
**Classification:** Internal — Confidential  

---

## 2. Problem Statement in Trade Finance Terms

Trade finance exists to solve a fundamental trust and timing problem:

- **The buyer** wants assurance that goods will be delivered before committing payment.
- **The seller** wants assurance that payment is guaranteed before shipping goods.
- Neither party trusts the other to act first.

The Letter of Credit was invented to bridge this gap: the buyer's bank guarantees payment to the seller's bank once specific documents are presented. This mechanism has existed in substantially the same form for over a century.

### Why the Traditional Model Is Broken for Modern Commerce

| Pain Point | Detail |
|---|---|
| **Document dependency** | Payment is triggered by documents (bill of lading, commercial invoice, inspection certificate), not by actual delivery of goods. Fraudulent or incorrect documents can trigger wrongful payments. |
| **Manual processing** | Document checking is largely manual, requiring specialist trade operations staff. Error rates in first-presentation documents are estimated at 50–80% globally. |
| **Speed** | A traditional LC lifecycle — from application to settlement — can take 5–30 days. For fast-moving supply chains, this is commercially unacceptable. |
| **Cost** | LC issuance fees, amendment fees, discrepancy fees, and correspondent banking charges make traditional LC expensive — often pricing out SME exporters. |
| **Opacity** | Status of an LC mid-flight is opaque to the beneficiary. There is no real-time tracking. |
| **Dispute resolution** | Disputes are slow, expensive, and often favour whichever party can present more paperwork. |
| **Interbank friction** | Correspondent banking relationships, SWIFT messaging delays, and nostro/vostro reconciliation add cost and settlement lag. |

The market is ready for a bank-operated digital alternative that preserves the trust guarantee of an LC while eliminating the manual, document-heavy, slow operating model.

---

## 3. Current-State / As-Is Process

### 3.1 Traditional LC Process Flow

```
Buyer (Importer)                   Buyer's Bank (Issuing Bank)
       |                                       |
  1. Requests LC                               |
  ─────────────────────────────────────────────>
                                          2. Issues LC
                                               |
                                     ──────────────────────>
                                          Seller's Bank (Advising Bank)
                                               |
                                     3. Advises LC to Seller
                                               |
                                     <──────────────────────
                       Seller ships goods → presents documents
                                               |
                                     4. Bank checks documents
                                               |
                                (5-10 business days, manual review)
                                               |
                             If compliant → payment released to Seller
                             If discrepant → rejection / amendment cycle
```

---

### 3.2 As-Is Pain Points — Detailed

#### Manual Operations
- Document checking (typically 5–7 business days by UCP 600 standard) is performed by specialist trade operations staff.
- Each discrepancy triggers a manual loop between buyer, seller, and both banks.
- Approximately 50–80% of LC document presentations contain discrepancies on first submission.
- Amendment requests require formal written instructions, bilateral agreement, and re-issuance — each step adding days to the cycle.

#### Speed and Delay
- End-to-end settlement: 10–30 days from shipment.
- Amendments (e.g., delivery date extensions) require formal requests, bank review, and bilateral agreement — often 3–7 additional days.
- SWIFT messaging (MT700 series) introduces additional latency and transformation overhead.
- In cross-border trades, correspondent bank processing adds further lag.

#### Trust Gaps
- LC is fundamentally document-based, not delivery-based. A fraudulent bill of lading can trigger payment even if goods were never shipped.
- The bank is checking **document compliance**, not **trade performance**.
- Sellers cannot see real-time buyer creditworthiness; buyers cannot see real-time shipment status.
- Neither party has a unified, real-time view of where the transaction stands.

#### Dispute Issues
- Disputes are governed by ICC Uniform Customs and Practice (UCP 600), which is a slow arbitration process.
- Frozen funds during dispute periods cause severe working capital pressure on both parties.
- No structured digital audit trail — disputes rely on paper records and email chains.
- Resolution can take weeks to months; arbitration adds further cost.

#### Interbank Complexity
- Correspondent banking relationships add cost layers and introduce settlement risk.
- Nostro accounts require pre-positioning of funds, creating additional liquidity drag.
- Cross-currency settlement adds FX risk and further delay.
- SWIFT gpi has improved tracking but has not eliminated the underlying operational complexity.

---

### 3.3 Quantified Impact — Industry Benchmarks

| Metric | Traditional LC |
|---|---|
| Average cycle time (issuance to settlement) | 7–21 days |
| First-presentation error rate | ~50–80% |
| Average LC cost (as % of transaction) | 0.5–2.0% |
| Operational staff cost per transaction | High — specialist teams required |
| Buyer working capital impact | High — funds committed early |
| Dispute resolution time | Weeks to months |
| Real-time status visibility | None |
| Digital audit trail | Fragmented / paper-based |

---

### 3.4 The Root Cause

The root cause of all these problems is a single architectural decision made over a century ago: **the trust mechanism is the document, not the event**.

By relying on paper (or electronic) documents as proxies for real-world delivery events, the entire trade finance system inherits the cost, delay, and fraud risk of manual document processing.

The Programmable Trade Wallet addresses this at the root: **the trust mechanism is the delivery event, confirmed by a trusted logistics oracle**.

Documents remain as a secondary confirmation path. The primary trigger is a cryptographically-signed, real-time event from the logistics provider's own system.

---

*← Back to [README](../README.md) | Next: [Solution Overview](02-solution-overview.md) →*
