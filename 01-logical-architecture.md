# Logical Architecture Diagram

**Diagram:** 01  
**Parent:** [README](../README.md)  
**See also:** [Architecture Overview](../docs/07-architecture-overview.md)  

---

## Overview

This diagram shows the seven-layer logical architecture of the Programmable Trade Wallet platform. Each box represents a service or component; each subgraph represents one of the seven architectural layers. Arrows show the direction of data flow and service calls.

> **Rendering note:** This diagram uses Mermaid. Render in any Mermaid-compatible viewer (GitHub, VS Code Mermaid Preview extension, Mermaid Live Editor at mermaid.live).

---

## Logical Architecture

```mermaid
graph TB
    subgraph EXT["External Actors & Systems"]
        BUYER["🏢 Corporate Buyer\n(Portal / API)"]
        SELLER["🏭 Corporate Seller\n(Portal / API)"]
        OPSUSER["👤 Bank Operations Team\n(Operations Portal)"]
        LAPI["📦 Logistics Provider APIs\n(DHL / FedEx / Maersk)"]
        DOCAUTH["📄 Document Authority\n(Bolero / essDOCS / ICC DSI)"]
        KYCEXT["🔍 Bank KYC / AML\n(Existing Systems)"]
        PAYINFRA["💳 Payment Infrastructure\n(FPS / CHAPS / Bank Core)"]
        ERPEXT["⚙️ Client ERP Systems\n(SAP / Oracle Fusion)"]
        CREDITEXT["📊 Credit Facility System\n(Bank Credit / Limits)"]
    end

    subgraph CHANNEL["─── Layer 1: Channel ───"]
        CP["Corporate Portal\n(Web SPA)"]
        OP["Operations Portal\n(Internal Web)"]
        AG["API Gateway\n(OAuth 2.0 / Rate Limiting / Validation)"]
        WH["Webhook Delivery Service\n(Signed Outbound Events)"]
    end

    subgraph WALLET["─── Layer 2: Wallet ───"]
        WAS["Wallet Account Service\n(Issue / Manage Wallets)"]
        BME["Balance Management Engine\n(Available / Earmarked / Committed)"]
        EE["Earmark Engine\n(Atomic Hold / Release)"]
        CCR["Credit Commitment Registry\n(CPC Issue / Track / Cancel)"]
    end

    subgraph CSE["─── Layer 3: Conditional Settlement Engine ───"]
        CPA["CPA Lifecycle Manager\n(Create / Activate / Terminate)"]
        REE["Rules Evaluation Engine\n(Condition Evaluation → State Transitions)"]
        EM["Expiry Manager\n(Background Timer Service)"]
        SO["Settlement Orchestrator\n(Sign + Instruct Payments)"]
        DG["Dispute Gateway\n(Intercept + Route to Disputes)"]
    end

    subgraph ORACLE["─── Layer 4: Integration / Oracle ───"]
        LA["Logistics API Adapter\n(Per-Provider Adapters\nSignature Validation)"]
        DVS["Document Validation Service\n(Hash Check / OCR / Compliance)"]
        OVG["Oracle Validation Gateway\n(Anomaly Detection / Dedupe\nTrust Boundary)"]
    end

    subgraph LEDGER["─── Layer 5: Ledger / System of Record ───"]
        TL["Trade Ledger\n(Immutable CPA Event Log)"]
        WL["Wallet Ledger\n(Double-Entry Accounts)"]
        SL["Settlement Ledger\n(Instruction + Outcome Log)"]
        AES["Audit Event Store\n(Tamper-Evident Hash Chain)"]
        DS["Document Store\n(Encrypted / Hash-Indexed)"]
    end

    subgraph RISK["─── Layer 6: Risk / Compliance ───"]
        AML["AML / Sanctions Screening\n(Integration with Bank AML)"]
        FM["Fraud Monitoring Engine\n(Real-Time Rules + ML Phase 2)"]
        CRS["Credit Risk Service\n(Facility Headroom / Limits)"]
        CRE["Compliance Rules Engine\n(Configurable Transaction Controls)"]
    end

    subgraph NOTIFY["─── Layer 7: Notification / Reporting ───"]
        NS["Notification Service\n(Email + In-Portal)"]
        RS["Reporting Service\n(Dashboards + Regulatory Exports)"]
        AS["Alert Service\n(Ops Team Real-Time Alerts)"]
    end

    %% External → Channel
    BUYER --> CP
    SELLER --> CP
    OPSUSER --> OP
    ERPEXT --> AG
    CP --> AG
    OP --> AG

    %% Channel → Settlement + Wallet
    AG --> CPA
    AG --> WAS
    AG --> DG
    WH --> BUYER
    WH --> SELLER
    WH --> ERPEXT

    %% Wallet Layer internal
    WAS --> BME
    BME --> EE
    BME --> CCR
    CCR --> CREDITEXT

    %% Settlement Engine internal
    CPA --> REE
    EM --> REE
    REE --> SO
    REE --> DG
    REE --> CPA

    %% Oracle → Settlement
    OVG --> REE
    LA --> OVG
    DVS --> OVG
    LA --> LAPI
    DVS --> DOCAUTH
    DVS --> DS

    %% Settlement → Ledger + Payment
    SO --> SL
    SO --> WL
    SO --> PAYINFRA
    CPA --> TL
    REE --> AES
    AG --> AES

    %% Risk → Settlement (cross-cutting)
    AML --> CPA
    AML --> KYCEXT
    CRS --> CCR
    FM --> TL
    CRE --> REE
    CRE --> CPA

    %% Notification layer
    REE --> NS
    CPA --> NS
    DG --> NS
    NS --> WH
    TL --> RS
    WL --> RS
    CPA --> AS
    DG --> AS

    %% Styling
    style EXT fill:#f8f9fa,stroke:#dee2e6,color:#495057
    style CHANNEL fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    style WALLET fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    style CSE fill:#fff3e0,stroke:#e65100,color:#bf360c
    style ORACLE fill:#fce4ec,stroke:#880e4f,color:#880e4f
    style LEDGER fill:#f3e5f5,stroke:#4a148c,color:#4a148c
    style RISK fill:#ffebee,stroke:#b71c1c,color:#b71c1c
    style NOTIFY fill:#e0f7fa,stroke:#006064,color:#006064
```

---

## Layer Responsibilities at a Glance

| Layer | Key Responsibility | Never Does |
|---|---|---|
| **Channel** | Auth, input validation, routing | Business logic |
| **Wallet** | Balance integrity, earmarks, CPCs | Trade condition evaluation |
| **Settlement Engine** | CPA lifecycle, rules evaluation, settlement instruction | Direct payment execution |
| **Oracle** | External event validation, trust boundary | Settlement decisions |
| **Ledger** | Immutable records of all events | Processing or evaluation |
| **Risk/Compliance** | Cross-cutting controls | Wallet or settlement operations |
| **Notification** | Outbound communication, reporting | Any write operations on core data |

---

*← Back to [README](../README.md) | Next Diagram: [Sequence Diagram](02-sequence-diagram.md)*
