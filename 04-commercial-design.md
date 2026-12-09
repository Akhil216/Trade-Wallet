# Commercial Design — Three-Mode Funding Model

**Section:** 04  
**Parent:** [README](../README.md)  
**Classification:** Internal — Confidential  
**Priority:** CRITICAL — This section must be read by all product, commercial, and architecture stakeholders.

---

## 9. Commercial Design — Funding Model

### 9.1 The Working Capital Problem

A critical commercial insight that must drive all funding model decisions:

> **Buyers in trade finance are acutely sensitive to working capital.**

Corporate treasury teams optimise **Days Payable Outstanding (DPO)** — they want to pay as late as possible while preserving supplier relationships and maintaining creditworthiness. Asking a buyer to fully pre-fund a wallet for every transaction:

- Increases working capital tied up in the platform.
- Reduces the buyer's ability to deploy capital in their core business.
- Creates a cash flow mismatch — they commit cash before goods are received.
- Destroys the commercial proposition for any buyer with a credit facility or overdraft.
- Positions the product as a **prepayment model**, which most corporate buyers will reject for large transactions.

A platform that requires full pre-funding is **commercially equivalent to requiring buyers to pay upfront before goods ship** — this defeats the entire purpose of the platform and would result in buyer non-adoption.

This is why the **three-mode funding model** is a non-negotiable design requirement, not a nice-to-have feature.

---

### 9.2 Three-Mode Funding Model

The platform supports three funding modes, giving buyers the flexibility to choose based on their treasury strategy, transaction size, and credit relationship with the bank.

---

#### Mode 1: Pre-Funded Wallet

**Description:**  
The buyer transfers funds directly into their Programmable Trade Wallet before initiating the trade. Funds are held in the wallet until settlement or refund.

**Commercial profile:**
- Highest certainty for seller — funds are demonstrably held.
- Poorest for buyer working capital — cash is out of buyer's account immediately.
- Suitable for: buyers with surplus cash positions, very small transactions, or where the buyer has agreed a specific prepayment commercial arrangement with the seller.

**Mechanics:**
1. Buyer initiates transfer from corporate current account to wallet.
2. Platform records wallet credit event with timestamp and reference.
3. On CPA creation, funds are ringfenced against the specific trade.
4. Settlement debits wallet; unmatched balance remains available for reuse.
5. On expiry/refund, funds return to available wallet balance.

**Bank risk profile:** Zero credit risk. Funds held are bank liability (deposit). Standard safeguarding rules apply.

**Buyer treasury impact:** Working capital reduction equal to full trade value from point of wallet funding.

---

#### Mode 2: Earmarked / Blocked Wallet Balance

**Description:**  
The buyer has an existing wallet balance (from prior transactions, inbound payments, or a standing wallet deposit). On trade initiation, a defined amount is **earmarked** (blocked) against the specific trade. The buyer cannot use those funds for any other purpose until settlement or release.

**Commercial profile:**
- Better for buyer working capital than pre-funding — funds already held, just earmarked.
- Seller has visibility of earmarked amount and bank confirmation.
- Suitable for: recurring buyers with standing wallet balances, buyers who receive inbound payments through the platform, buyers who maintain a trade settlement float.

**Mechanics:**
1. On CPA creation, platform places a hold/lien on the buyer's wallet balance equal to the trade value.
2. Held amount is visible to seller as "confirmed earmarked."
3. Buyer's available balance is reduced; earmarked balance is increased.
4. On delivery confirmation, earmarked funds are transferred to seller wallet.
5. On expiry/refund, hold is released and funds return to buyer available balance.

**Bank risk profile:** Low credit risk — funds are proven to exist. Bank must enforce the hold robustly (no circumvention path).

**Buyer treasury impact:** Working capital reduction equal to full trade value from point of earmark placement. Better than Mode 1 if buyer already maintains a wallet balance for trade settlement purposes.

---

#### Mode 3: Bank-Backed Credit Commitment / Tokenised Deposit-Backed Commitment

**Description:**  
The buyer does **not** pre-fund or earmark cash. Instead, the bank issues a **bank-backed Conditional Payment Commitment (CPC)** — a binding obligation by the bank to pay the seller upon confirmed delivery. This is analogous to the bank guarantee / LC mechanism but in digital, programmable form.

**Commercial profile:**
- Best for buyer working capital — no cash leaves buyer until delivery is confirmed and settlement executes.
- Seller receives a bank-grade payment guarantee — equal or superior in certainty to a traditional LC.
- Buyer draws on a pre-approved credit facility or eligible collateral.
- Suitable for: large transactions, buyers with strong credit relationships with the bank.

**Mechanics:**
1. Buyer holds a pre-approved **Trade Wallet Credit Facility** (similar in structure to an LC facility).
2. On trade initiation, buyer draws down a Conditional Payment Commitment (CPC) against the facility.
3. The CPC is a bank-issued digital instrument — not a wallet balance, but a binding bank commitment.
4. Seller receives CPC instrument reference — this is the bank-backed guarantee. Seller has the same certainty as holding a traditional LC.
5. On delivery confirmation, bank executes payment to seller (from bank's own funds), and simultaneously debits buyer's credit facility / current account.
6. On expiry/failure, the CPC is cancelled and no payment is made. Facility headroom is restored.

**Bank risk profile:** Standard credit risk — identical to LC facility risk. Requires credit assessment, facility agreement, covenant monitoring, and limit management.

**Buyer treasury impact:** Zero impact on working capital until delivery is confirmed and payment executes. Optimal for large corporate buyers.

**Fee model:** Commitment fee charged on CPC (similar to LC issuance fee structure). Drawn facilities accrue interest from drawdown date.

---

### 9.3 Funding Mode Comparison Matrix

| Dimension | Mode 1: Pre-Funded | Mode 2: Earmarked | Mode 3: Credit-Backed |
|---|---|---|---|
| **Buyer working capital impact** | High (worst) | Medium | Low (best) |
| **Seller certainty** | Highest | High | Highest (bank guarantee) |
| **Bank credit risk** | None | None | Standard LC risk |
| **Suitable transaction size** | Small–medium | Medium | Medium–large |
| **Buyer preference (treasury)** | Low | Medium | High |
| **Setup complexity** | Low | Low | Medium (credit facility required) |
| **Interest / fee bearing** | No (for buyer) | No (for buyer) | Yes (commitment fee) |
| **Speed to activate** | Immediate | Immediate | Subject to facility approval |
| **Buyer cash flow impact** | Immediate outflow | Earmark on existing cash | Deferred until settlement |

---

### 9.4 Dynamic Discounting Integration with Funding Model

Across all three modes, the seller can initiate a **Dynamic Discount Offer** at any point after delivery is confirmed:

**Offer structure:**
- Seller proposes an early settlement discount (e.g., "release payment today in exchange for a 0.5% discount").
- Buyer is notified and can accept or decline within a defined response window.
- Discount rate is set by the seller — they decide what early cash is worth to them.

**Mechanics by funding mode:**

| Mode | Early Settlement Mechanics |
|---|---|
| Mode 1 | Wallet debit at discounted amount; seller credited immediately. |
| Mode 2 | Earmarked funds released at discounted amount; remainder returned to buyer available balance. |
| Mode 3 | Bank executes early payment at discounted amount; facility drawn down at discounted value. |

**Bank participation option:**
The bank can optionally fund the early payment itself and capture the discount yield:
- Bank pays seller in full at discounted amount.
- Bank holds the buyer obligation until original payment date.
- Bank earns the discount spread as return on capital.
- This is, in effect, **Supply Chain Finance (reverse factoring)** embedded at the trade level.

---

### 9.5 Why Dynamic Discounting Is Superior to Cashback

This platform is explicitly **not** a retail cashback product. Dynamic discounting serves a fundamentally different commercial purpose:

| Dimension | Cashback | Dynamic Discounting |
|---|---|---|
| **Target audience** | Retail consumers | Corporate treasury / procurement |
| **Benefit to buyer** | Small reward for spending | Measurable P&L improvement (discount income) |
| **Benefit to seller** | None | Working capital — early cash access |
| **Bank revenue** | Programme cost | Discount spread (if bank-funded) |
| **Strategic value** | Loyalty / retention | Embeds bank in client supply chain |
| **CFO / Treasurer relevance** | None | High — DPO optimisation, working capital |

See [Analysis & Final Recommendation](12-analysis-and-final-recommendation.md) for the full comparative analysis.

---

### 9.6 Commercial Positioning Summary

The Programmable Trade Wallet is positioned as:

> **A bank-operated, programmable trade escrow platform — the digital successor to the Letter of Credit — with a commercially credible funding model that respects the working capital realities of corporate treasury.**

It is not a:
- Retail payment wallet
- Prepayment scheme
- Cryptocurrency platform
- Peer-to-peer lending product

It competes with:
- Traditional LC (primary displacement target)
- Open Account trade with invoice discounting/factoring (secondary target)
- Supply chain finance platforms (Taulia, C2FO, Kyriba) in the dynamic discounting space

---

*← [Actors & Scope](03-actors-and-scope.md) | Back to [README](../README.md) | Next: [Functional Flow & Delivery](05-functional-flow-and-delivery.md) →*
