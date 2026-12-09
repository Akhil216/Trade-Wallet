# State Machine — CPA Lifecycle Diagram

**Diagram:** 03  
**Parent:** [README](../README.md)  
**See also:** [Rules Engine](../docs/09-rules-engine.md) | [Functional Flow](../docs/05-functional-flow-and-delivery.md)  

---

## Overview

This diagram shows the complete state lifecycle of a **Conditional Payment Agreement (CPA)**. Every CPA passes through a defined set of states from creation to final closure. No state transition is permitted outside the transitions shown here.

The state machine is enforced by the **CPA Lifecycle Manager** using optimistic concurrency control (version field) to prevent race conditions.

---

## CPA State Machine

```mermaid
stateDiagram-v2
    direction LR

    [*] --> DRAFT : Buyer creates trade\nAML/funding checks pass

    DRAFT --> FUNDED_RESERVED : Seller acknowledges CPA\n+ Funding confirmed\n─────────────────\nMode 1: Wallet funded ✓\nMode 2: Earmark placed ✓\nMode 3: CPC issued ✓

    DRAFT --> CANCELLED : Seller declines / timeout\nOR buyer withdraws\nbefore acknowledgement

    FUNDED_RESERVED --> IN_TRANSIT : Seller registers shipment\n+ Tracking reference\nLogistics API subscription active

    FUNDED_RESERVED --> EXPIRED : Seller fails to register\nshipment before window start

    IN_TRANSIT --> DELIVERED : Delivery confirmed\n─────────────────\nPrimary: Logistics API event\n(signed, validated, in-window)\nSecondary: Validated document

    IN_TRANSIT --> EXPIRED : Delivery window end\npassed without confirmed\ndelivery event

    IN_TRANSIT --> DISPUTE : Compliance / fraud flag\nraised by monitoring system\nbefore delivery confirmation

    DELIVERED --> RELEASED : Dispute window expires\nwithout any dispute raised\n─────────────────\nRules Engine auto-settles\nPayment released to seller

    DELIVERED --> RELEASED : Dynamic discount accepted\nby buyer\n─────────────────\nFast-path: immediate\nsettlement at discount rate

    DELIVERED --> DISPUTE : Buyer raises dispute\nwithin dispute window\n─────────────────\nSettlement frozen ❄️

    DISPUTE --> RELEASED : Disputes Team ruling:\nFull Release\n─────────────────\nDual-sign if above threshold\nFull payment to seller

    DISPUTE --> REFUNDED : Disputes Team ruling:\nFull Refund\n─────────────────\nEarmark released\nCPC cancelled

    DISPUTE --> PARTIALLY_SETTLED : Disputes Team ruling:\nPartial Settlement\n─────────────────\nX% to seller\n(100-X)% to buyer

    EXPIRED --> REFUNDED : Automatic execution\nof refund_or_release()\n─────────────────\nMode 1: Wallet credit\nMode 2: Earmark released\nMode 3: CPC cancelled

    RELEASED --> [*] : Settlement complete\nAudit trail closed\nAll ledger records final

    REFUNDED --> [*] : Funds released\nAudit trail closed\nAll ledger records final

    PARTIALLY_SETTLED --> [*] : Partial release + partial refund\nAudit trail closed

    CANCELLED --> [*] : No funding impact\nAudit trail closed

    note right of DRAFT
        Duration: Minutes to hours
        Awaiting seller acknowledgement
        AML checks complete
        Funding not yet committed
    end note

    note right of FUNDED_RESERVED
        Duration: Hours to days
        Funds secured (earmarked or CPC)
        Awaiting seller shipment registration
        Seller has payment guarantee
    end note

    note right of IN_TRANSIT
        Duration: Hours to weeks
        Logistics API subscription active
        Expiry timer running
        Delivery event awaited
    end note

    note right of DELIVERED
        Duration: Up to 48 hours (configurable)
        Dispute window active
        Settlement queued
        Dynamic discount offer possible
    end note

    note right of DISPUTE
        Duration: 2–5 business days (SLA)
        Settlement frozen
        Evidence collection active
        Disputes team assigned
        Dual-auth required > threshold
    end note
```

---

## State Transition Reference Table

| From State | To State | Trigger | Actor |
|---|---|---|---|
| *(start)* | DRAFT | Buyer creates trade, AML passes | Buyer |
| DRAFT | FUNDED_RESERVED | Seller acknowledges + funding confirmed | Seller + Platform |
| DRAFT | CANCELLED | Seller declines / buyer withdraws / timeout | Seller / Buyer / Platform |
| FUNDED_RESERVED | IN_TRANSIT | Seller registers shipment | Seller |
| FUNDED_RESERVED | EXPIRED | Delivery window start passes without shipment | Platform (Expiry Manager) |
| IN_TRANSIT | DELIVERED | Valid delivery event received and validated | Platform (Oracle + Rules Engine) |
| IN_TRANSIT | EXPIRED | Delivery window end passes without delivery event | Platform (Expiry Manager) |
| IN_TRANSIT | DISPUTE | Compliance/fraud hold raised | Compliance System |
| DELIVERED | RELEASED | Dispute window expires with no dispute | Platform (Rules Engine) |
| DELIVERED | RELEASED | Dynamic discount accepted by buyer | Buyer + Platform |
| DELIVERED | DISPUTE | Buyer raises dispute within dispute window | Buyer |
| DISPUTE | RELEASED | Disputes team rules: Full Release | Disputes Team (dual-auth if high-value) |
| DISPUTE | REFUNDED | Disputes team rules: Full Refund | Disputes Team (dual-auth if high-value) |
| DISPUTE | PARTIALLY_SETTLED | Disputes team rules: Partial Settlement | Disputes Team (dual-auth if high-value) |
| EXPIRED | REFUNDED | Automatic refund/release execution | Platform (Expiry Manager) |
| RELEASED | *(end)* | Audit trail closed | Platform |
| REFUNDED | *(end)* | Audit trail closed | Platform |
| PARTIALLY_SETTLED | *(end)* | Audit trail closed | Platform |
| CANCELLED | *(end)* | Audit trail closed | Platform |

---

## Terminal States

| State | Meaning | Payment Outcome |
|---|---|---|
| **RELEASED** | Fully settled — seller received payment | Seller paid in full (or discounted amount) |
| **REFUNDED** | Not settled — buyer's funds/commitment returned | No payment to seller |
| **PARTIALLY_SETTLED** | Partial settlement — split outcome | Seller receives partial payment; buyer receives remainder |
| **CANCELLED** | Trade never activated | No financial impact |

---

## Invalid Transitions (Enforced by Optimistic Locking)

The following transitions are explicitly **not permitted**. Any attempt to execute them returns a conflict error:

- `RELEASED` → any state (terminal — cannot be reopened)
- `REFUNDED` → any state (terminal)
- `CANCELLED` → any state (terminal)
- `FUNDED_RESERVED` → `DELIVERED` (must pass through IN_TRANSIT)
- `DRAFT` → `IN_TRANSIT` (must go via FUNDED_RESERVED)
- `DELIVERED` → `EXPIRED` (once delivered, cannot expire)

---

*← [Sequence Diagram](02-sequence-diagram.md) | Back to [README](../README.md) | Next: [Solution Flow Overview](04-solution-flow-overview.md)*
