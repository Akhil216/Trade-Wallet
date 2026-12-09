# Comparative Analysis, Assumptions, Open Questions & Final Recommendation

**Section:** 12  
**Parent:** [README](../README.md)  
**Classification:** Internal — Confidential  

---

## 26. Why This Is Better Than Traditional LC

| Dimension | Traditional LC | Programmable Trade Wallet |
|---|---|---|
| **Settlement trigger** | Document presentation (manual) | Trusted delivery event (automated, real-time) |
| **Cycle time** | 7–21 days | < 48 hours (MVP); hours at scale |
| **Delivery assurance** | Document-based — can be defrauded by false documents | Logistics API primary — delivery event from independent third party |
| **First-time settlement rate** | 20–50% (discrepancy-driven delays) | > 85% automated (MVP target) |
| **Buyer working capital** | Full LC facility utilised on issuance | Three funding modes; credit-backed preserves capital until delivery |
| **Status visibility** | Opaque — no real-time tracking | Real-time dashboard for both parties |
| **Amendment process** | Manual, bilateral, slow (3–7 days) | Digital, bilateral, auditable, same-day |
| **Dispute resolution** | ICC UCP 600 arbitration — weeks to months | Bank-mediated structured workflow — days |
| **Cost** | 0.5–2.0% of trade value (fees + operations) | Platform fee (lower, transparent) + reduced ops cost |
| **Operational overhead** | High — specialist trade operations teams | Low — rules engine handles majority of cases |
| **Audit trail** | Paper-based, fragmented across parties | Digital, immutable, unified, regulator-accessible |
| **Scalability** | Linear cost scaling (staff-dependent) | Near-zero marginal cost per transaction at scale |
| **Document fraud risk** | High — payment triggered by documents regardless of actual delivery | Significantly lower — logistics oracle is independent of both parties |

---

## 27. Why This Is Better Than a Simple Wallet-Only Idea

A simple wallet-only solution — where the buyer transfers money to the seller's wallet directly — solves nothing that a standard bank transfer does not already solve. The core trust problem remains entirely unaddressed:

| Dimension | Simple Wallet Transfer | Programmable Trade Wallet |
|---|---|---|
| **Payment conditionality** | None — money moves immediately | Full — payment only moves on confirmed delivery |
| **Seller payment guarantee** | None — seller ships on good faith | Bank-backed guarantee (equivalent to LC) |
| **Buyer delivery protection** | None — buyer has no recourse if goods not delivered | Rules engine holds funds until delivery confirmed |
| **Dispute mechanism** | None — no structured recovery process | Structured bank-mediated dispute workflow |
| **Liquidity benefit** | None — still requires prepayment or trust | Three-mode model; Mode 3 defers payment to post-delivery |
| **Audit trail** | Basic transaction log | Immutable full lifecycle audit |
| **Working capital optimisation** | None | Mode 3 gives buyer maximum working capital benefit |
| **Delivery fraud protection** | None | Logistics oracle + document validation |

**The wallet is the plumbing. The programmable settlement engine is the product.**

The Programmable Trade Wallet is not a wallet with a transfer button. Its value lies in the rules engine, the delivery oracle integration, the three-mode funding model, and the structured dispute management — none of which exist in a simple wallet solution.

---

## 28. Why Dynamic Discounting Is a Better Differentiator Than Cashback

**Cashback** is a retail consumer construct. It has no application in enterprise trade finance:

| Dimension | Cashback | Dynamic Discounting |
|---|---|---|
| **Target audience** | Retail consumers | Corporate treasury / CFO / procurement |
| **Buyer benefit** | Small consumption reward (often < 1%) | Measurable P&L improvement (negotiated discount income) |
| **Seller benefit** | None | Working capital — early cash access on seller's own terms |
| **Bank revenue** | Programme cost (bank funds the reward) | Discount spread if bank-funds early payment |
| **Strategic depth** | Loyalty programme — easily replicated | Embeds bank directly in client supply chain finance |
| **CFO/Treasurer relevance** | Zero | High — DPO optimisation, working capital management |
| **Commercial credibility** | None in B2B context | Proven enterprise product (Kyriba, Taulia, C2FO, SAP Ariba) |

**The commercial model for dynamic discounting:**

```
Seller offers:  "Pay me today, I'll accept 0.4% less (£2,000 on a £500k trade)"
Buyer earns:    £2,000 P&L improvement (return on 1-day early payment)
OR
Bank funds:     Bank pays £498,000 to seller; collects £500,000 from buyer on original due date
Bank earns:     £2,000 yield on 1-day capital deployment (annualised: very attractive)
```

Dynamic discounting is already a **$1 trillion+ market** through existing supply chain finance platforms. Building it natively into a programmable settlement platform is a significant structural advantage — the settlement mechanism is already in place, so triggering early payment is a configuration, not a new capability.

---

## 29. Assumptions

| # | Assumption | Risk if Wrong |
|---|---|---|
| A-01 | Platform is operated by a single bank for MVP. No multi-bank participation in scope. | Low — this is a design constraint, not a risk |
| A-02 | MVP is domestic GBP only. No FX or cross-border settlement. | Low — explicitly scoped out |
| A-03 | The bank already has compliant KYC/CDD, AML, and sanctions screening infrastructure. The platform integrates — it does not replace. | High — if no existing infrastructure, significant additional build required |
| A-04 | The bank has existing payment infrastructure (FPS, CHAPS) capable of receiving settlement instructions from the platform. | High — if not, payment rail build is a separate large programme |
| A-05 | Buyers and sellers are corporate entities (not retail consumers). Wholesale regulatory framework applies. | Medium — if retail-facing, significant additional regulatory requirements |
| A-06 | Logistics API providers for MVP offer webhook-based delivery notifications with signed payloads. | Medium — if not, document validation and manual review become primary paths, reducing automation benefit |
| A-07 | The Conditional Payment Commitment (CPC) can be structured as a bank product under existing trade finance framework, not as a regulated financial instrument under FSMA/MiFID II. | High — requires legal sign-off; incorrect assumption could trigger major regulatory programme |
| A-08 | The bank has appetite to offer Trade Wallet Credit Facilities (Mode 3) under existing credit frameworks. | High — if no credit appetite, Mode 3 is unavailable and the commercial proposition weakens significantly |
| A-09 | Data residency requirement is UK-only for MVP. | Low — explicitly scoped |
| A-10 | DLT/blockchain is not required for MVP. A bank-operated centralised rules engine is sufficient and proportionate. | Low — this is a deliberate architectural choice |
| A-11 | Settlement finality is provided by existing payment infrastructure. Platform does not need to guarantee finality independently. | Medium — requires confirmation from payments architecture team |

---

## 30. Open Questions / Decisions Required from Architects

| # | Question | Recommended Position | Decision Owner | Priority |
|---|---|---|---|---|
| OQ-01 | **CPC legal classification:** Is the CPC a regulated financial instrument, a bank guarantee, or an internal product liability? | Engage external legal counsel before MVP design freeze. Recommend structuring as bank product under existing trade finance framework. | Legal / Regulatory | **CRITICAL** |
| OQ-02 | **Wallet regulatory perimeter:** Is the platform wallet a payment account under PSD2/PSR? Does it require FCA authorisation as an e-money product? | Legal analysis required. Likely structure as a segregated bank account to avoid separate authorisation. | Legal / Finance | **CRITICAL** |
| OQ-03 | **Dispute window default:** 24 hours vs. 48 hours vs. 72 hours? | Recommend 48 hours default, configurable per client segment. | Product / Commercial | Medium |
| OQ-04 | **Partial delivery in MVP:** Enabled by default or opt-in per CPA? | Recommend opt-in for MVP. Reduces complexity without removing the option. | Product | Medium |
| OQ-05 | **High-value dual-auth threshold:** What monetary value triggers dual-sign for rulings and overrides? | Recommend £250,000 initial threshold, reviewed quarterly. | Risk / Operations | Medium |
| OQ-06 | **Logistics provider onboarding process:** Who approves new logistics providers joining the whitelist? | Define a process: security review → contractual terms → integration testing → risk sign-off. | Architecture / Risk | Medium |
| OQ-07 | **Mode 3 credit product design:** New product approval required, or fits existing trade finance/guarantee facility framework? | Engage product and credit risk. Likely fits existing framework. | Credit Risk / Product | **CRITICAL** |
| OQ-08 | **DLT evaluation:** Should a permissioned DLT be evaluated even for MVP? | No for MVP. Add to Phase 3 evaluation backlog. Centralised bank-operated ledger is sufficient. | Architecture | Low |
| OQ-09 | **ISO 20022 from day one?** Or simplified internal format for MVP with migration later? | Recommend ISO 20022 alignment from MVP. Migration debt is expensive. | Architecture / Payments | High |
| OQ-10 | **Cross-border architecture constraints:** What MVP design decisions must be made now to avoid blocking Phase 3? | Key decisions: multi-currency data model (even if GBP-only for MVP); entity model supports multiple banks; CPA references multiple jurisdictions in schema. | Architecture | High |

---

## 31. Final Recommendation

The Programmable Trade Wallet is a **commercially credible, architecturally sound, and strategically differentiated** platform for a Lloyds-style enterprise bank. The concept addresses a genuine, well-understood problem in trade finance with a realistic technical approach, a commercially viable funding model, and a clear three-phase implementation path.

### The five design decisions that must not be compromised:

**1. Three-mode funding model is non-negotiable.**  
A platform requiring full pre-funding will not achieve commercial traction with corporate treasury teams. Mode 3 (bank-backed credit commitment) is the mode that large corporate buyers will actually use. Removing it weakens the buyer proposition fatally.

**2. Logistics API is the primary delivery oracle.**  
Document-only confirmation replicates the core weakness of the traditional LC. The platform's differentiation depends on event-driven, real-time delivery confirmation from an independent, trusted logistics provider.

**3. Bank is the trust anchor.**  
This is a bank-operated platform, not a permissionless protocol. The bank's regulatory standing, dispute authority, and credit backing are the foundations of seller certainty. Do not design this as a peer-to-peer system.

**4. Dynamic discounting is the commercial differentiator.**  
This is a proven enterprise treasury product embedded in a novel settlement mechanism. It creates genuine value for buyers, sellers, and the bank. Replacing it with cashback destroys the commercial credibility.

**5. Start simple, design for scale.**  
MVP must be domestic, GBP, single-bank. But the data model, event architecture, and integration patterns must be designed from day one to support Phase 2 and Phase 3 extension without a re-build.

### What needs to happen next:

| Action | Owner | Timing |
|---|---|---|
| Legal sign-off on CPC classification | Legal / Compliance | Before Phase 1 design freeze |
| Product and credit risk approval for Mode 3 facility | Product / Credit Risk | Before Phase 1 design freeze |
| Architecture Authority approval for platform design | Enterprise Architecture | Phase 1 initiation |
| Pilot client engagement (5–10 target corporates identified) | Relationship Banking / Product | Phase 1 initiation |
| Logistics API provider engagement (DHL, FedEx, Royal Mail) | Technology / Partnerships | Phase 1 build |
| Programme funding approval | Finance / Exec Sponsor | Programme initiation |

**The platform is deliverable. The architecture is realistic. The commercial model is sound. Proceed to architecture review and design authority approval.**

---

## 32. One-Page Executive Summary

### Programmable Trade Wallet — Executive Summary

**The problem:** Traditional Letters of Credit are slow (7–21 days), expensive, document-driven (not delivery-driven), and operationally intensive. Buyers bear liquidity cost; sellers bear payment uncertainty; banks bear operational cost.

**What we are building:** A bank-operated **Programmable Trade Wallet** — a digital conditional settlement platform. A rules engine releases payment automatically when confirmed delivery is received. It is a digital escrow, programmable by both parties, backed by the bank's credit standing, governed by the bank's dispute authority.

**How it works:**
1. Buyer and seller agree trade terms in a **Conditional Payment Agreement (CPA)**.
2. Funds secured via buyer's preferred funding mode: pre-funded wallet, earmarked balance, or bank-backed credit commitment.
3. Seller ships goods. Platform subscribes to delivery events from the logistics provider's API.
4. On confirmed delivery, the rules engine evaluates all conditions and automatically releases payment.
5. If delivery fails or the window expires, the reservation is released — no payment made.
6. Disputes are handled through a structured bank-mediated workflow.

**Three funding modes preserve buyer liquidity:**
- Mode 1: Pre-funded (cash in wallet).
- Mode 2: Earmarked (blocked existing balance).
- Mode 3: Bank credit commitment (payment guaranteed by bank; buyer settles on delivery — best for working capital).

**Why it is better than the status quo:**
- Settlement in hours, not weeks.
- Delivery-event-driven, not document-driven — harder to defraud.
- 80%+ reduction in manual operations.
- Buyer working capital preserved through three-mode model.
- Dynamic discounting enables early payment at seller-set discount — better than invoice discounting.

**Build approach:**
- **Phase 1 (MVP, 9 months):** Domestic GBP, closed-loop, 2–3 logistics API integrations, full dispute workflow.
- **Phase 2 (Pilot, 18 months):** ERP integration, multi-currency, advanced fraud monitoring.
- **Phase 3 (Scale, 36 months):** Multi-bank, cross-border, DLT evaluation, open API.

**What does success look like?**
Trade cycle time reduced from 21 days to under 48 hours. First-time settlement rate above 85%. Dispute rate below 3%. Seller NPS above 40. Zero regulatory findings. A defensible, revenue-generating digital trade platform for the bank.

**What is needed to proceed:**
Legal sign-off on CPC classification; credit risk approval for Mode 3 facility; Architecture Authority approval; pilot client engagement; programme funding.

---

*← [Roadmap & Integration](11-roadmap-and-integration.md) | Back to [README](../README.md)*  
*See also: [Solution Flow Overview Diagram](../diagrams/04-solution-flow-overview.md)*
