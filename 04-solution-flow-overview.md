# Solution Flow Overview — End-to-End Architecture Diagram

**Diagram:** 04 — START HERE for a holistic understanding of the solution  
**Parent:** [README](../README.md)  
**Purpose:** A single, comprehensive diagram showing how the entire Programmable Trade Wallet solution works from onboarding through to final settlement — across all actors, all funding modes, and all outcome paths.

---

## How to Read This Diagram

This diagram is designed to be the **single-page visual explanation** of the solution. It shows:

- The **five stages** of the platform journey (colour-coded by subgraph)
- All **six actor groups** and where they interact
- All **three funding modes** and their decision point
- All **four settlement outcomes** (happy path, dynamic discount, dispute, expiry)
- The **oracle confirmation hierarchy** (logistics API → document → manual)
- The **security and compliance controls** as cross-cutting concerns

> **Rendering note:** Mermaid flowchart. Render in any Mermaid-compatible viewer. For best results, use **Mermaid Live Editor** (mermaid.live) or the VS Code Mermaid Preview extension.

---

## End-to-End Solution Flow

```mermaid
flowchart TD
    %% ─────────────────────────────────────────────
    %% STAGE 0: PLATFORM ONBOARDING
    %% ─────────────────────────────────────────────
    subgraph ONBOARD["🏦  STAGE 0 — Platform Onboarding"]
        direction TB
        O1["Corporate Buyer\napplies for wallet"] & O2["Corporate Seller\napplies for wallet"]
        O1 & O2 --> O3{"KYC / AML\nSanctions Screening\n(via Bank's existing systems)"}
        O3 -->|"✅ Approved"| O4["Wallets issued\n& activated"]
        O3 -->|"❌ Failed"| O5(["Onboarding rejected\nNo wallet issued"])

        O4 --> O6{"Buyer requests\nMode 3 facility?"}
        O6 -->|"Yes"| O7["Credit assessment\nFacility agreement\nTrade Wallet Credit Facility issued"]
        O6 -->|"No"| O8["Wallet ready\nMode 1 or 2 only"]
        O7 --> O8
    end

    %% ─────────────────────────────────────────────
    %% STAGE 1: TRADE SETUP
    %% ─────────────────────────────────────────────
    subgraph SETUP["📋  STAGE 1 — Trade Setup & CPA Creation"]
        direction TB
        S1["Buyer initiates trade\n(portal or ERP API)"]
        S1 --> S2["Specify:\n• Trade value & currency\n• Delivery window\n• Logistics provider\n• Confirmation method"]

        S2 --> S3{"Select\nFunding Mode"}

        S3 -->|"Mode 1\nPre-Funded"| S4A["Transfer cash\nto wallet\n💸 Cash out now"]
        S3 -->|"Mode 2\nEarmarked"| S4B["Block existing\nwallet balance\n🔒 Cash locked"]
        S3 -->|"Mode 3\nCredit-Backed"| S4C["Draw CPC against\ncredit facility\n📄 Bank guarantee"]

        S4A & S4B & S4C --> S5["CPA created\nConditions defined\nBoth parties sign"]
        S5 --> S6{"Seller\nacknowledges?"}
        S6 -->|"✅ Yes"| S7["CPA ACTIVE\nCPA-2026-XXXXXX\nSeller has bank-backed\npayment guarantee"]
        S6 -->|"❌ No / Timeout"| S8(["Trade CANCELLED\nFunds released\nNo payment"])
    end

    %% ─────────────────────────────────────────────
    %% STAGE 2: SHIPMENT
    %% ─────────────────────────────────────────────
    subgraph SHIPMENT["🚢  STAGE 2 — Shipment & Live Tracking"]
        direction TB
        SH1["Seller ships goods\nRegisters tracking reference\n(AWB / BL / tracking no.)"]
        SH1 --> SH2["Platform subscribes\nto Logistics Provider API\n(webhook / polling)"]
        SH2 --> SH3["CPA: IN TRANSIT\nExpiry countdown active\nBoth parties notified"]

        SH3 --> SH4{{"Expiry reached\nbefore delivery?"}}
        SH4 -->|"⏰ Yes"| SH5(["CPA EXPIRED\nAuto-refund / release"])
    end

    %% ─────────────────────────────────────────────
    %% STAGE 3: DELIVERY CONFIRMATION (Oracle Layer)
    %% ─────────────────────────────────────────────
    subgraph DELIVERY["✅  STAGE 3 — Delivery Confirmation (Oracle Hierarchy)"]
        direction TB

        D0["Delivery event\nreceived"]

        D0 --> D1["PRIMARY\n📦 Logistics API\nSigned webhook from\nDHL / FedEx / Maersk"]
        D1 --> D2{"Signature valid?\nRef matches CPA?\nIn delivery window?\nNot duplicate?"}

        D2 -->|"✅ All pass"| D5["DELIVERY CONFIRMED\nSource: Logistics API\n(highest trust)"]
        D2 -->|"❌ Signature fail\nor ref mismatch"| D2X(["Event REJECTED\nLogged & discarded"])
        D2 -->|"⚠️ Anomalous\nor out-of-window"| D3

        D3["SECONDARY\n📄 Document Validation\nSeller uploads signed\ndelivery receipt / BL"]
        D3 --> D4{"Document hash valid?\nIssuer verified?\nMatches CPA terms?"}

        D4 -->|"✅ Validated"| D5
        D4 -->|"❌ Failed"| D6["TERTIARY\n👤 Manual Bank Review\nDisputes Team\nSLA: 2 business days"]
        D4 -->|"⚠️ Inconclusive"| D6

        D6 --> D7{"Team\nadjudication"}
        D7 -->|"✅ Confirms\ndelivery"| D5
        D7 -->|"❌ Cannot\nconfirm"| D8(["Escalate to\nDispute"])
    end

    %% ─────────────────────────────────────────────
    %% STAGE 4: SETTLEMENT ENGINE
    %% ─────────────────────────────────────────────
    subgraph SETTLEMENT["💰  STAGE 4 — Conditional Settlement Engine"]
        direction TB

        SE1["Rules Engine evaluates\nall CPA conditions\n(automated, seconds)"]
        SE1 --> SE2["Dispute window starts\nDefault: 48 hours\nBoth parties notified"]

        SE2 --> SE3{"Events during\ndispute window?"}

        SE3 -->|"✅ No dispute\nWindow expires"| SE4["ALL CONDITIONS MET\nAuto-settlement triggered\n(no human needed)"]
        SE3 -->|"💬 Seller offers\nearly discount"| SE5["Dynamic Discount\noffer sent to buyer"]
        SE3 -->|"🚨 Buyer raises\ndispute"| SE7["Settlement FROZEN ❄️\nDispute case created"]

        SE5 --> SE6{"Buyer\naccepts?"}
        SE6 -->|"✅ Yes"| SE4A["Immediate settlement\nat discounted amount\nFast-path bypass"]
        SE6 -->|"❌ No / Expires"| SE3

        SE4 --> SEX1["Settlement instruction\n(HSM-signed)"]
        SE4A --> SEX1

        SEX1 --> SEX2{"Funding\nmode?"}
        SEX2 -->|"Mode 1/2"| SEX3["Wallet debit + credit\n(buyer → seller)"]
        SEX2 -->|"Mode 3"| SEX4["Bank pays seller\nFacility drawn down"]
        SEX3 & SEX4 --> SEX5(["✅ SETTLED\nSeller receives payment\nAudit trail closed"])
    end

    %% ─────────────────────────────────────────────
    %% STAGE 5: DISPUTE MANAGEMENT
    %% ─────────────────────────────────────────────
    subgraph DISPUTE["⚖️  STAGE 5 — Dispute Management (Exception Path)"]
        direction TB

        DIS1["Disputes Team\nevidence collection\nSLA: 5 business days"]
        DIS1 --> DIS2["Buyer submits evidence\nSeller submits counter-evidence\nLogistics provider queried"]
        DIS2 --> DIS3{"Disputes Team\nruling\n(dual-sign if > £250k)"}

        DIS3 -->|"✅ Full Release"| DISR1(["✅ SETTLED\nFull payment to seller\nSeller wins"])
        DIS3 -->|"❌ Full Refund"| DISR2(["🔄 REFUNDED\nFunds returned to buyer\nBuyer wins"])
        DIS3 -->|"⚖️ Partial"| DISR3(["⚖️ PARTIALLY SETTLED\nX% to seller\nY% returned to buyer"])
    end

    %% ─────────────────────────────────────────────
    %% CROSS-CUTTING: Security & Compliance
    %% ─────────────────────────────────────────────
    subgraph CONTROLS["🛡️  Cross-Cutting Controls (Active Throughout All Stages)"]
        direction LR
        C1["AML / Sanctions\nScreening"] -.-> C2["Fraud\nMonitoring"]
        C2 -.-> C3["Immutable\nAudit Trail"]
        C3 -.-> C4["HSM-Signed\nInstructions"]
        C4 -.-> C5["RBAC\nAccess Control"]
        C5 -.-> C6["Notification\nService"]
    end

    %% ─────────────────────────────────────────────
    %% STAGE CONNECTIONS
    %% ─────────────────────────────────────────────
    O8 --> S1
    S7 --> SH1
    SH4 -->|"No — still active"| D0
    D5 --> SE1
    D8 --> SE7
    SE7 --> DIS1

    %% ─────────────────────────────────────────────
    %% STYLING
    %% ─────────────────────────────────────────────
    style ONBOARD fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    style SETUP fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    style SHIPMENT fill:#fff8e1,stroke:#f57f17,color:#e65100
    style DELIVERY fill:#fce4ec,stroke:#880e4f,color:#880e4f
    style SETTLEMENT fill:#e8eaf6,stroke:#283593,color:#1a237e
    style DISPUTE fill:#ffebee,stroke:#b71c1c,color:#b71c1c
    style CONTROLS fill:#f3e5f5,stroke:#4a148c,color:#4a148c

    style O5 fill:#ef9a9a,stroke:#c62828,color:#000
    style S8 fill:#ef9a9a,stroke:#c62828,color:#000
    style SH5 fill:#ffcc02,stroke:#f57f17,color:#000
    style D2X fill:#ef9a9a,stroke:#c62828,color:#000
    style D8 fill:#ffcc02,stroke:#f57f17,color:#000
    style SEX5 fill:#a5d6a7,stroke:#2e7d32,color:#000
    style DISR1 fill:#a5d6a7,stroke:#2e7d32,color:#000
    style DISR2 fill:#ef9a9a,stroke:#c62828,color:#000
    style DISR3 fill:#ffcc80,stroke:#e65100,color:#000
    style SE4A fill:#80cbc4,stroke:#00695c,color:#000
```

---

## Reading the Diagram — Five-Stage Summary

| Stage | What Happens | Key Actor(s) |
|---|---|---|
| **Stage 0: Onboarding** | Buyer and seller KYC'd and wallets issued. Buyer optionally establishes a Trade Wallet Credit Facility for Mode 3. | Bank, Buyer, Seller |
| **Stage 1: Trade Setup** | Buyer creates the Conditional Payment Agreement. Funding mode selected. Seller acknowledges and receives bank-backed payment guarantee. | Buyer, Seller, Bank |
| **Stage 2: Shipment** | Seller ships goods and registers the tracking reference. Platform subscribes to live logistics events. Expiry timer starts. | Seller, Logistics Provider |
| **Stage 3: Delivery Confirmation** | Oracle hierarchy validates delivery: Logistics API (primary) → Document Validation (secondary) → Manual Review (tertiary). | Logistics Provider, Oracle Layer, Disputes Team |
| **Stage 4: Settlement Engine** | Rules engine evaluates all conditions. Dispute window opens. Outcome: auto-settle, early-settle (dynamic discount), or freeze for dispute. | Platform Rules Engine, Buyer (optional dispute) |
| **Stage 5: Dispute** | Bank-mediated dispute with evidence collection, adjudication, and four possible rulings. Exception path only. | Disputes Team, Buyer, Seller |

---

## Outcome Summary

| Outcome | Path | Who Wins |
|---|---|---|
| ✅ **Full Settlement (Auto)** | Stage 3 confirmation → Stage 4 dispute window expires | Seller receives full payment |
| ✅ **Discounted Settlement** | Seller offers discount → Buyer accepts | Seller receives payment sooner; Buyer earns discount |
| ✅ **Full Settlement (Dispute: Release)** | Dispute raised → Bank rules in seller's favour | Seller receives full payment |
| 🔄 **Full Refund** | No delivery / Expiry / Dispute: Bank rules for buyer | Buyer's funds returned |
| ⚖️ **Partial Settlement** | Partial delivery confirmed or dispute partial ruling | Both parties receive proportionate outcome |

---

## Why This Design Works

```
Trust problem:        Buyer won't pay; Seller won't ship
                                   ↓
Platform solution:    Bank holds/guarantees funds (Seller can ship safely)
                      Funds only move on confirmed delivery (Buyer is protected)
                                   ↓
Oracle innovation:    Real-world delivery event (not a document) triggers payment
                      Logistics API is independent — neither party controls it
                                   ↓
Liquidity solution:   Three funding modes — buyer chooses what fits their treasury
                      Mode 3 (credit-backed) = zero working capital impact until delivery
                                   ↓
Commercial layer:     Dynamic discounting — sellers get early cash; buyers earn discounts
                      Bank intermediates for yield — embedded supply chain finance
                                   ↓
Safety net:           Bank-operated dispute workflow — exception handling with SLA
                      Immutable audit trail — everything is provable and auditable
```

---

*← [State Machine](03-state-machine.md) | Back to [README](../README.md)*  
*This diagram is the recommended starting point for all audiences.*
