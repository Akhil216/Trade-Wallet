# Sequence Diagram — Full Trade Lifecycle

**Diagram:** 02  
**Parent:** [README](../README.md)  
**See also:** [Functional Flow](../docs/05-functional-flow-and-delivery.md)  

---

## Overview

This sequence diagram shows the full interaction between all actors across the complete trade lifecycle, from initiation through to settlement, dispute, and expiry paths.

> **Rendering note:** Mermaid sequence diagrams. Render in any Mermaid-compatible viewer.

---

## Full Trade Lifecycle Sequence

```mermaid
sequenceDiagram
    actor Buyer as 🏢 Buyer
    actor Seller as 🏭 Seller
    participant Platform as 🏦 Bank Platform<br/>(Settlement Engine)
    participant Oracle as 🔗 Oracle Layer<br/>(Logistics / Docs)
    participant LogisticsAPI as 📦 Logistics API
    participant DisputeTeam as 👤 Disputes Team
    participant PayInfra as 💳 Payment Infrastructure

    rect rgb(232, 245, 233)
        Note over Buyer, PayInfra: ── PHASE 1: TRADE INITIATION ──

        Buyer->>Platform: Create trade (value, delivery window, funding mode)
        Platform->>Platform: AML / Sanctions screen (Buyer + Seller)
        Platform->>Platform: Validate funding (balance / facility headroom)
        Platform-->>Buyer: Pre-checks passed — proceed to CPA creation
    end

    rect rgb(227, 242, 253)
        Note over Buyer, PayInfra: ── PHASE 2: FUNDING & CPA CREATION ──

        alt Mode 1: Pre-Funded
            Buyer->>Platform: Transfer funds to wallet
            Platform->>Platform: Wallet credit event recorded
        else Mode 2: Earmarked
            Platform->>Platform: Earmark placed on buyer wallet balance
        else Mode 3: Credit-Backed
            Platform->>Platform: Draw CPC against credit facility
        end

        Platform->>Seller: Invite to acknowledge CPA
        Seller->>Platform: Acknowledge CPA terms
        Platform->>Platform: CPA Created + Activated (DRAFT → FUNDED_RESERVED)
        Platform-->>Buyer: CPA Activated — reference: CPA-2026-XXXXXX
        Platform-->>Seller: CPA Activated — payment guarantee issued ✓
    end

    rect rgb(255, 243, 224)
        Note over Buyer, PayInfra: ── PHASE 3: SHIPMENT ──

        Seller->>Platform: Register shipment + tracking reference
        Platform->>LogisticsAPI: Subscribe to delivery events (tracking ref)
        LogisticsAPI-->>Platform: Subscription confirmed
        Platform->>Platform: CPA State: FUNDED_RESERVED → IN_TRANSIT
        Platform->>Platform: Expiry timer starts
        Platform-->>Buyer: Notification: Shipment dispatched 📦
        Platform-->>Seller: Notification: Shipment registered ✓
    end

    rect rgb(252, 228, 236)
        Note over Buyer, PayInfra: ── PHASE 4: DELIVERY CONFIRMATION ──

        LogisticsAPI-->>Oracle: Webhook: DELIVERED event (HMAC-signed payload)
        Oracle->>Oracle: Validate signature ✓
        Oracle->>Oracle: Check: tracking ref matches CPA ✓
        Oracle->>Oracle: Check: timestamp within delivery window ✓
        Oracle->>Oracle: Deduplicate event ✓
        Oracle->>Platform: Delivery confirmed event (CONFIRMED)
        Platform->>Platform: CPA State: IN_TRANSIT → DELIVERED
        Platform->>Platform: Start dispute window timer (default: 48 hours)
        Platform-->>Buyer: Delivery confirmed — dispute window open until [timestamp]
        Platform-->>Seller: Delivery confirmed — settlement pending dispute window
    end

    alt Happy Path — No Dispute
        rect rgb(232, 245, 233)
            Note over Buyer, PayInfra: ── PHASE 5A: AUTO-SETTLEMENT (HAPPY PATH) ──

            Note over Platform: 48-hour dispute window expires without dispute
            Platform->>Platform: Rules Engine: all conditions met ✓
            Platform->>Platform: CPA State: DELIVERED → RELEASED
            Platform->>PayInfra: Settlement instruction (signed) — credit Seller
            PayInfra-->>Platform: Settlement confirmed ✓
            Platform-->>Seller: Payment settled — £[amount] + reference 💰
            Platform-->>Buyer: Payment released confirmation
        end

    else Dynamic Discount Path
        rect rgb(224, 247, 250)
            Note over Buyer, PayInfra: ── PHASE 5B: DYNAMIC DISCOUNT (EARLY SETTLEMENT) ──

            Seller->>Platform: Offer dynamic discount (e.g., 0.4% for immediate payment)
            Platform-->>Buyer: Dynamic discount offer — accept before [expiry]
            Buyer->>Platform: Accept discount offer ✓
            Platform->>Platform: CPA State: DELIVERED → RELEASED (fast-path)
            Platform->>PayInfra: Settlement instruction at discounted amount
            PayInfra-->>Platform: Settlement confirmed ✓
            Platform-->>Seller: Early payment settled — £[discounted amount] 💰
            Platform-->>Buyer: Discounted settlement complete — £[discount] saving recorded
        end

    else Buyer Raises Dispute
        rect rgb(255, 235, 238)
            Note over Buyer, PayInfra: ── PHASE 5C: DISPUTE WORKFLOW ──

            Buyer->>Platform: Raise dispute (reason + initial evidence)
            Platform->>Platform: Freeze settlement ❄️
            Platform->>Platform: CPA State: DELIVERED → DISPUTE
            Platform-->>DisputeTeam: New dispute case created (SLA: 5 business days)
            Platform-->>Seller: Settlement frozen — dispute raised by buyer

            DisputeTeam->>Platform: Triage dispute — request additional evidence
            Buyer->>Platform: Submit evidence documents
            Seller->>Platform: Submit counter-evidence

            alt Dispute Resolved: Full Release
                DisputeTeam->>Platform: Rule: Full Release (delivery confirmed)
                Platform->>PayInfra: Settlement instruction — full amount
                Platform->>Platform: CPA State: DISPUTE → RELEASED
                Platform-->>Buyer: Dispute resolved — payment released to seller
                Platform-->>Seller: Dispute resolved — full payment settled 💰
            else Dispute Resolved: Full Refund
                DisputeTeam->>Platform: Rule: Full Refund (delivery not confirmed)
                Platform->>Platform: Release earmark / Cancel CPC / Refund wallet
                Platform->>Platform: CPA State: DISPUTE → REFUNDED
                Platform-->>Buyer: Dispute resolved — funds released 🔄
                Platform-->>Seller: Dispute resolved — no payment made
            else Dispute Resolved: Partial Settlement
                DisputeTeam->>Platform: Rule: Partial Settlement (e.g., 60% to seller)
                Platform->>PayInfra: Settlement instruction — partial amount to seller
                Platform->>Platform: Refund remaining 40% to buyer
                Platform->>Platform: CPA State: DISPUTE → PARTIALLY_SETTLED
                Platform-->>Buyer: Partial settlement — [amount] to seller, [amount] returned
                Platform-->>Seller: Partial settlement — [amount] received 💰
            end
        end

    else Delivery Window Expires
        rect rgb(255, 249, 196)
            Note over Buyer, PayInfra: ── PHASE 5D: EXPIRY (NO DELIVERY) ──

            Note over Platform: Expiry Manager fires — delivery window end passed
            Platform->>Platform: CPA State: IN_TRANSIT → EXPIRED
            Platform->>Platform: Execute refund_or_release()
            Note over Platform: Mode 1: Wallet refund<br/>Mode 2: Earmark released<br/>Mode 3: CPC cancelled + facility headroom restored
            Platform-->>Buyer: Trade expired — funds released / commitment cancelled 🔄
            Platform-->>Seller: Trade expired — no payment will be made
        end
    end

    rect rgb(243, 229, 245)
        Note over Buyer, PayInfra: ── ALL PATHS: AUDIT TRAIL CLOSED ──
        Platform->>Platform: Final audit event logged with outcome + hash
        Platform->>Platform: All ledger records marked final
        Platform-->>Buyer: Trade closure notification + summary
        Platform-->>Seller: Trade closure notification + summary
    end
```

---

## Sequence Notes

| Path | Trigger | Outcome |
|---|---|---|
| **Happy Path** | Logistics API delivery event → dispute window expires | Full settlement to seller |
| **Dynamic Discount** | Seller offers discount → buyer accepts | Immediate settlement at reduced amount |
| **Dispute: Full Release** | Buyer raises dispute → team rules in seller's favour | Full settlement to seller |
| **Dispute: Full Refund** | Buyer raises dispute → team rules in buyer's favour | Funds returned to buyer |
| **Dispute: Partial** | Buyer raises dispute → team rules partial delivery confirmed | Split settlement |
| **Expiry** | No delivery event before window end | Funds released / CPC cancelled |

---

*← [Logical Architecture](01-logical-architecture.md) | Back to [README](../README.md) | Next: [State Machine](03-state-machine.md)*
