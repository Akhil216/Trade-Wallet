# Data Model — Key Entities

**Section:** 08  
**Parent:** [README](../README.md)  
**Classification:** Internal — Confidential  

---

## 19. Data Model / Key Entities

This section defines the core data entities in the Programmable Trade Wallet platform. These form the canonical data model for the system of record.

> **Note on IDs:** All primary keys are UUIDs (v4). Human-readable reference numbers (e.g., `CPA-2026-001234`) are generated separately and stored alongside the UUID.

---

### Entity Relationship Overview

```
Wallet ─────────────────────────────────────────────┐
  │ (buyer_wallet_id, seller_wallet_id)              │
  ▼                                                  │
Trade Contract (CPA) ──────── CreditCommitment (CPC) │
  │                                                  │
  ├──── Shipment                                     │
  │       │                                          │
  │       └──── DeliveryEvent(s)                     │
  │                                                  │
  ├──── DisputeCase (0..1)                           │
  │                                                  │
  └──── SettlementInstruction(s)                     │
           │                                         │
           └──► Wallet Ledger entries ───────────────┘
```

---

### 19.1 Wallet

The core account entity. Each onboarded corporate entity holds one or more wallets.

| Field | Type | Nullable | Description |
|---|---|---|---|
| `wallet_id` | UUID (PK) | No | Unique wallet identifier |
| `entity_id` | UUID (FK) | No | Owning corporate entity |
| `entity_name` | String(200) | No | Corporate legal name |
| `currency` | ISO 4217 | No | Currency code (`GBP` for MVP) |
| `total_balance` | Decimal(18,2) | No | Total wallet balance |
| `available_balance` | Decimal(18,2) | No | Balance available for new trades |
| `earmarked_balance` | Decimal(18,2) | No | Sum of all active earmarks |
| `credit_facility_id` | UUID (FK) | Yes | Linked credit facility (Mode 3; nullable if not applicable) |
| `wallet_status` | Enum | No | `ACTIVE` / `SUSPENDED` / `CLOSED` |
| `kyc_status` | Enum | No | `VERIFIED` / `PENDING` / `FAILED` |
| `created_at` | Timestamp | No | |
| `updated_at` | Timestamp | No | |
| `version` | Integer | No | Optimistic concurrency control |

**Business invariant:** `total_balance = available_balance + earmarked_balance` at all times.

---

### 19.2 Trade Contract (Conditional Payment Agreement — CPA)

The central entity. Represents the programmable payment agreement between buyer and seller.

| Field | Type | Nullable | Description |
|---|---|---|---|
| `cpa_id` | UUID (PK) | No | Unique CPA identifier |
| `cpa_reference` | String(20) | No | Human-readable reference (e.g., `CPA-2026-001234`) |
| `buyer_wallet_id` | UUID (FK) | No | Buyer wallet |
| `seller_wallet_id` | UUID (FK) | No | Seller wallet |
| `trade_value` | Decimal(18,2) | No | Gross trade value |
| `currency` | ISO 4217 | No | Currency |
| `funding_mode` | Enum | No | `PRE_FUNDED` / `EARMARKED` / `CREDIT_BACKED` |
| `earmark_id` | UUID (FK) | Yes | Earmark reference (Modes 1/2; nullable for Mode 3) |
| `cpc_id` | UUID (FK) | Yes | Credit Commitment ID (Mode 3; nullable for Modes 1/2) |
| `delivery_window_start` | DateTime | No | Earliest valid delivery timestamp |
| `delivery_window_end` | DateTime | No | Expiry — latest valid delivery timestamp |
| `dispute_window_hours` | Integer | No | Hours post-delivery during which buyer can dispute (default: 48) |
| `confirmation_method` | Enum | No | `LOGISTICS_API` / `DOCUMENT` / `BOTH` |
| `logistics_provider_id` | UUID (FK) | Yes | Approved logistics provider (nullable if document-only) |
| `shipment_tracking_ref` | String(100) | Yes | Logistics tracking reference (null until shipment registered) |
| `dynamic_discount_enabled` | Boolean | No | Whether dynamic discounting is enabled on this CPA |
| `dynamic_discount_rate` | Decimal(5,4) | Yes | Seller-offered discount rate (e.g., `0.0050` = 0.50%) |
| `state` | Enum | No | See state values below |
| `state_updated_at` | Timestamp | No | Timestamp of last state change |
| `created_by` | UUID (FK) | No | User who created the CPA |
| `seller_acknowledged_at` | Timestamp | Yes | Timestamp of seller acknowledgement (null until acknowledged) |
| `created_at` | Timestamp | No | |
| `version` | Integer | No | Optimistic concurrency control |

**CPA State values:**
`DRAFT` → `FUNDED_RESERVED` → `IN_TRANSIT` → `DELIVERED` → `RELEASED`  
`IN_TRANSIT` → `EXPIRED` → `REFUNDED`  
`DELIVERED` → `DISPUTE` → `RELEASED` / `REFUNDED` / `PARTIALLY_SETTLED`  
`DRAFT` → `CANCELLED`

---

### 19.3 Credit Commitment (CPC)

A bank-issued payment commitment for Mode 3 funding.

| Field | Type | Nullable | Description |
|---|---|---|---|
| `cpc_id` | UUID (PK) | No | Unique CPC identifier |
| `cpa_id` | UUID (FK) | No | Linked CPA |
| `facility_id` | UUID (FK) | No | Buyer's credit facility |
| `commitment_amount` | Decimal(18,2) | No | Committed amount |
| `currency` | ISO 4217 | No | |
| `issued_at` | Timestamp | No | When the commitment was issued |
| `expires_at` | Timestamp | No | CPC expiry (aligned to CPA delivery window end) |
| `cpc_status` | Enum | No | `ACTIVE` / `DRAWN` / `CANCELLED` / `EXPIRED` |
| `drawn_at` | Timestamp | Yes | Timestamp of settlement drawdown |
| `cancelled_at` | Timestamp | Yes | |

---

### 19.4 Shipment

Represents the physical shipment linked to a CPA.

| Field | Type | Nullable | Description |
|---|---|---|---|
| `shipment_id` | UUID (PK) | No | |
| `cpa_id` | UUID (FK) | No | Linked CPA |
| `logistics_provider_id` | UUID (FK) | No | Approved logistics provider |
| `tracking_reference` | String(100) | No | Provider tracking number / AWB / BL |
| `dispatch_date` | DateTime | No | |
| `expected_arrival_date` | DateTime | No | |
| `origin_location` | String(200) | No | |
| `destination_location` | String(200) | No | |
| `goods_description` | String(500) | No | |
| `quantity` | Decimal(12,3) | Yes | |
| `unit` | String(20) | Yes | e.g., `kg`, `units`, `TEU` |
| `shipment_status` | Enum | No | `REGISTERED` / `IN_TRANSIT` / `CUSTOMS_HOLD` / `DELIVERED` / `LOST` / `DISPUTED` |
| `created_at` | Timestamp | No | |
| `created_by` | UUID (FK) | No | Seller user who registered shipment |

---

### 19.5 Delivery Event

Immutable record of every delivery confirmation event received, regardless of validation outcome.

| Field | Type | Nullable | Description |
|---|---|---|---|
| `delivery_event_id` | UUID (PK) | No | |
| `shipment_id` | UUID (FK) | No | Linked shipment |
| `cpa_id` | UUID (FK) | No | Linked CPA |
| `event_source` | Enum | No | `LOGISTICS_API` / `DOCUMENT` / `MANUAL` |
| `event_type` | String(50) | No | `DELIVERED` / `ATTEMPTED` / `CUSTOMS_HELD` / `LOST` |
| `event_timestamp` | DateTime | No | When event occurred (provider-reported time) |
| `received_timestamp` | DateTime | No | When platform received the event |
| `source_payload_hash` | String(64) | No | SHA-256 hash of raw source payload |
| `source_signature_valid` | Boolean | No | Signature validation result |
| `provider_reference` | String(100) | Yes | Provider's own event reference |
| `location` | String(200) | Yes | Delivery location (if provided) |
| `recipient_name` | String(100) | Yes | Delivery recipient (if provided) |
| `validation_result` | Enum | No | `CONFIRMED` / `REJECTED` / `INCONCLUSIVE` |
| `validation_notes` | String(1000) | Yes | Reason for rejection or inconclusive result |

**Note:** All delivery events are stored, including rejected ones. This is required for audit and dispute resolution purposes.

---

### 19.6 Dispute Case

| Field | Type | Nullable | Description |
|---|---|---|---|
| `dispute_id` | UUID (PK) | No | |
| `cpa_id` | UUID (FK) | No | Linked CPA |
| `raised_by` | Enum | No | `BUYER` / `COMPLIANCE` / `SYSTEM` |
| `raised_by_user_id` | UUID (FK) | Yes | User who raised dispute (null if system-raised) |
| `raised_at` | Timestamp | No | |
| `dispute_reason` | Enum | No | `NON_DELIVERY` / `GOODS_CONDITION` / `DOCUMENT_DISCREPANCY` / `FRAUD_SUSPECTED` / `COMPLIANCE_FLAG` / `OTHER` |
| `dispute_description` | String(2000) | Yes | Free-text reason |
| `assigned_to` | UUID (FK) | Yes | Disputes team member |
| `sla_deadline` | Timestamp | No | SLA deadline for resolution |
| `dispute_status` | Enum | No | `OPEN` / `EVIDENCE_COLLECTION` / `UNDER_REVIEW` / `RESOLVED` |
| `ruling` | Enum | Yes | `FULL_RELEASE` / `PARTIAL_RELEASE` / `FULL_REFUND` / `REFERRED` |
| `ruling_notes` | String(2000) | Yes | Documented reasoning for ruling |
| `ruling_authorised_by` | UUID (FK) | Yes | Primary authoriser of ruling |
| `second_authoriser` | UUID (FK) | Yes | Second authoriser (required for high-value disputes) |
| `resolved_at` | Timestamp | Yes | |

---

### 19.7 Settlement Instruction

Immutable record of every settlement instruction issued by the platform.

| Field | Type | Nullable | Description |
|---|---|---|---|
| `settlement_id` | UUID (PK) | No | |
| `idempotency_key` | String(100) | No | Unique key to prevent duplicate execution |
| `cpa_id` | UUID (FK) | No | |
| `settlement_type` | Enum | No | `FULL` / `PARTIAL` / `REFUND` / `DISCOUNT_SETTLEMENT` |
| `amount` | Decimal(18,2) | No | Settlement amount |
| `currency` | ISO 4217 | No | |
| `debtor_wallet_id` | UUID (FK) | No | Source of funds |
| `creditor_wallet_id` | UUID (FK) | No | Destination of funds |
| `payment_reference` | String(100) | Yes | Bank payment system reference |
| `instructed_at` | Timestamp | No | When instruction was generated |
| `executed_at` | Timestamp | Yes | When payment infrastructure confirmed execution |
| `settlement_status` | Enum | No | `PENDING` / `EXECUTED` / `FAILED` |
| `triggered_by` | Enum | No | `RULES_ENGINE` / `DISPUTES_TEAM` / `DYNAMIC_DISCOUNT` |
| `authorised_by` | UUID (FK) | Yes | Required for manually-triggered settlements |
| `instruction_signature` | String(512) | No | Cryptographic signature of instruction payload |

---

### 19.8 Audit Event

Every significant event in the system is written to this immutable log.

| Field | Type | Description |
|---|---|---|
| `audit_event_id` | UUID (PK) | |
| `correlation_id` | UUID | Links related events across services |
| `event_type` | String(100) | e.g., `CPA_CREATED`, `DELIVERY_CONFIRMED`, `SETTLEMENT_RELEASED` |
| `actor_type` | Enum | `USER` / `SYSTEM` / `EXTERNAL` |
| `actor_id` | UUID | User ID, service ID, or external system ID |
| `entity_type` | String(50) | e.g., `CPA`, `WALLET`, `DISPUTE` |
| `entity_id` | UUID | ID of the affected entity |
| `before_state` | JSON | Entity state before the event (nullable for creation events) |
| `after_state` | JSON | Entity state after the event |
| `timestamp` | Timestamp | Event occurrence timestamp |
| `sequence_number` | BigInt | Monotonically increasing; used for ordering and integrity |
| `previous_event_hash` | String(64) | SHA-256 hash of previous audit event (hash chain) |
| `this_event_hash` | String(64) | SHA-256 hash of this event's content |

---

*← [Architecture Overview](07-architecture-overview.md) | Back to [README](../README.md) | Next: [Rules Engine](09-rules-engine.md) →*
