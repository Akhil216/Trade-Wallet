# Rules Engine & Smart Contract Logic

**Section:** 09  
**Parent:** [README](../README.md)  
**Classification:** Internal — Confidential  

---

## 20. Rules / Smart Contract Logic

### 20.1 Design Philosophy

The Programmable Trade Wallet uses a **bank-operated rules engine**, not a distributed smart contract on a public blockchain. This is a deliberate architectural choice:

| Dimension | Bank Rules Engine | Public Smart Contract |
|---|---|---|
| **Regulatory standing** | Bank-regulated; operates under existing banking licence | Uncertain regulatory status |
| **Dispute resolution** | Bank adjudicates — legally enforceable | No court-recognised dispute authority |
| **Auditability** | Complete, bank-controlled audit trail | Immutable but requires blockchain expertise to audit |
| **Performance** | Sub-second evaluation | Block confirmation latency |
| **Mutability** | Rules can be updated (with four-eyes approval + audit) | Code is immutable — bugs require migration |
| **Enterprise adoption** | Familiar to corporate treasury teams | Requires new mental model |
| **Cost** | Standard cloud infrastructure cost | Gas fees; validator costs |

**The rules engine is the "smart contract" — it is just operated by a trusted bank rather than a permissionless network.**

---

### 20.2 Plain English Description of Core Rules

The Rules Evaluation Engine applies the following rules in priority order when a trigger event is received:

**Rule 1 — Expiry Check (Highest Priority)**
If the delivery window has expired and delivery has not been confirmed, the CPA is expired and the buyer's funds are returned. No payment is made. This rule runs first on every trigger to prevent stale processing.

**Rule 2 — Compliance/Fraud Hold**
If any compliance or fraud monitoring system has placed a hold on the CPA, all settlement is frozen regardless of delivery status. The case is routed to the disputes team.

**Rule 3 — Delivery Event Evaluation**
When a delivery event is received from the Oracle Layer, it is validated against the CPA terms:
- Is the event's signature authentic?
- Does the tracking reference match the CPA's registered shipment?
- Did the delivery occur within the agreed delivery window?
- Is the delivery location consistent with the CPA's destination?
- Has this event already been processed (duplicate check)?

If all checks pass → `CONFIRMED`. If any check fails decisively → `REJECTED`. If checks produce conflicting or ambiguous signals → `INCONCLUSIVE` (escalate to manual review).

**Rule 4 — Dispute Window Management**
After a confirmed delivery event, a dispute window timer starts. During this window, the buyer may raise a dispute. If no dispute is raised and the window expires, automatic settlement proceeds.

**Rule 5 — Settlement Trigger**
When the dispute window expires without a dispute, all CPA conditions are met. The Settlement Orchestrator is instructed to release payment.

**Rule 6 — Dynamic Discount Shortcut**
If a dynamic discount agreement has been accepted by the buyer, settlement is triggered immediately at the discounted amount, bypassing the remaining dispute window. This is a deliberate fast-path for agreed early settlements.

---

### 20.3 Rules Engine Pseudocode

```
FUNCTION evaluate_cpa(cpa_id, trigger_event):

    cpa = load_cpa(cpa_id)
    current_time = NOW()

    // Guard: CPA must be in a state that allows evaluation
    IF cpa.state NOT IN [FUNDED_RESERVED, IN_TRANSIT, DELIVERED]:
        LOG "Evaluation skipped — CPA not in active state: " + cpa.state
        RETURN NO_ACTION

    // ─────────────────────────────────────────────────────────
    // RULE 1: Expiry Check (highest priority — always run first)
    // ─────────────────────────────────────────────────────────
    IF current_time > cpa.delivery_window_end AND cpa.state != DELIVERED:
        TRANSITION cpa → EXPIRED
        EXECUTE refund_or_release(cpa)
        NOTIFY buyer, seller "Trade expired — delivery window passed without confirmed delivery"
        LOG audit_event(cpa_id, "CPA_EXPIRED", "Delivery window end exceeded")
        RETURN EXPIRED

    // ─────────────────────────────────────────────────────────
    // RULE 2: Compliance / Fraud Hold
    // ─────────────────────────────────────────────────────────
    IF compliance_hold_exists(cpa_id):
        TRANSITION cpa → DISPUTE (if not already)
        CREATE dispute_case(cpa_id, raised_by = COMPLIANCE, reason = "Compliance or fraud flag")
        FREEZE settlement
        NOTIFY disputes_team, buyer, seller
        LOG audit_event(cpa_id, "COMPLIANCE_FREEZE", ...)
        RETURN FROZEN

    // ─────────────────────────────────────────────────────────
    // RULE 3: Delivery Event Evaluation
    // ─────────────────────────────────────────────────────────
    IF trigger_event.event_type == DELIVERED:

        validation_result = validate_delivery_event(trigger_event, cpa)
        // Returns: CONFIRMED | INCONCLUSIVE | REJECTED

        IF validation_result == REJECTED:
            LOG audit_event(cpa_id, "DELIVERY_EVENT_REJECTED",
                            "Event: " + trigger_event.id + " Reason: " + validation_result.reason)
            RETURN NO_ACTION  // Wait for a valid event or expiry

        IF validation_result == INCONCLUSIVE:
            TRANSITION cpa → DISPUTE
            CREATE dispute_case(cpa_id, raised_by = SYSTEM, reason = "Inconclusive delivery event")
            FREEZE settlement
            NOTIFY disputes_team, buyer, seller
            LOG audit_event(cpa_id, "DELIVERY_INCONCLUSIVE", trigger_event.id)
            RETURN FROZEN

        IF validation_result == CONFIRMED:
            TRANSITION cpa → DELIVERED
            START dispute_window_timer(cpa, duration_hours = cpa.dispute_window_hours)
            NOTIFY buyer  "Delivery confirmed — dispute window open until " + window_expiry
            NOTIFY seller "Delivery confirmed — settlement pending dispute window expiry"
            LOG audit_event(cpa_id, "DELIVERY_CONFIRMED", trigger_event.id)
            RETURN AWAITING_DISPUTE_WINDOW

    // ─────────────────────────────────────────────────────────
    // RULE 4: Dispute Window Expiry → Release
    // ─────────────────────────────────────────────────────────
    IF cpa.state == DELIVERED AND trigger_event.event_type == DISPUTE_WINDOW_EXPIRED:

        IF dispute_exists_for(cpa_id):
            // Dispute was already raised — dispute gateway handles this path
            RETURN NO_ACTION

        // All conditions met — proceed to settlement
        TRANSITION cpa → RELEASED
        EXECUTE release_settlement(cpa, amount = cpa.trade_value)
        NOTIFY buyer, seller "Payment settlement complete"
        LOG audit_event(cpa_id, "SETTLEMENT_RELEASED", "Automatic — dispute window expired without dispute")
        RETURN RELEASED

    // ─────────────────────────────────────────────────────────
    // RULE 6: Dynamic Discount Fast-Path
    // ─────────────────────────────────────────────────────────
    IF trigger_event.event_type == DYNAMIC_DISCOUNT_ACCEPTED AND cpa.state == DELIVERED:

        discounted_amount = cpa.trade_value * (1 - cpa.dynamic_discount_rate)
        TRANSITION cpa → RELEASED
        EXECUTE release_settlement(cpa, amount = discounted_amount,
                                   type = DISCOUNT_SETTLEMENT)
        NOTIFY buyer, seller "Early settlement completed at discounted amount"
        LOG audit_event(cpa_id, "DISCOUNT_SETTLEMENT_RELEASED", ...)
        RETURN RELEASED

    RETURN NO_ACTION


// ─────────────────────────────────────────────────────────────
FUNCTION validate_delivery_event(event, cpa):
// Returns: CONFIRMED | INCONCLUSIVE | REJECTED
// ─────────────────────────────────────────────────────────────

    // Check 1: Signature validation
    IF NOT verify_hmac_signature(event.payload, event.signature, logistics_provider_secret(cpa.logistics_provider_id)):
        RETURN REJECTED with reason = "Invalid payload signature"

    // Check 2: Tracking reference match
    IF event.tracking_reference != cpa.shipment_tracking_ref:
        RETURN REJECTED with reason = "Tracking reference mismatch"

    // Check 3: Duplicate event detection
    IF delivery_event_already_processed(event.provider_reference, cpa.cpa_id):
        RETURN REJECTED with reason = "Duplicate event — already processed"

    // Check 4: Delivery within window
    IF event.event_timestamp < cpa.delivery_window_start:
        RETURN REJECTED with reason = "Delivery timestamp before window start"

    IF event.event_timestamp > cpa.delivery_window_end:
        LOG "Delivery timestamp outside agreed window — escalating"
        RETURN INCONCLUSIVE with reason = "Delivery outside delivery window"

    // Check 5: Location plausibility (if provided)
    IF event.location IS NOT NULL:
        IF NOT location_matches_destination(event.location, cpa.destination_location, tolerance_km = 50):
            LOG "Delivery location inconsistent with CPA destination"
            RETURN INCONCLUSIVE with reason = "Location mismatch"

    // All checks passed
    RETURN CONFIRMED


// ─────────────────────────────────────────────────────────────
FUNCTION release_settlement(cpa, amount, type = FULL):
// ─────────────────────────────────────────────────────────────

    idempotency_key = generate_idempotency_key(cpa.cpa_id, type, amount)

    // Idempotency guard — prevent double settlement
    IF settlement_already_executed(idempotency_key):
        LOG "Settlement instruction already executed — skipping duplicate"
        RETURN

    instruction = CREATE settlement_instruction(
        cpa_id          = cpa.cpa_id,
        idempotency_key = idempotency_key,
        type            = type,
        amount          = amount,
        currency        = cpa.currency,
        debtor          = cpa.buyer_wallet_id,
        creditor        = cpa.seller_wallet_id,
        triggered_by    = RULES_ENGINE
    )

    // Sign the instruction
    instruction.signature = HSM.sign(instruction.canonical_form())

    // Submit to payment infrastructure
    IF cpa.funding_mode == PRE_FUNDED OR EARMARKED:
        DEBIT  wallet(cpa.buyer_wallet_id,  amount)
        CREDIT wallet(cpa.seller_wallet_id, amount)
        RELEASE earmark(cpa.earmark_id) if applicable

    IF cpa.funding_mode == CREDIT_BACKED:
        EXECUTE bank_payment_to(cpa.seller_wallet_id, amount)
        DRAWDOWN credit_facility(cpa.buyer_entity_id, amount, cpc_id = cpa.cpc_id)

    RECORD settlement_instruction(instruction)


// ─────────────────────────────────────────────────────────────
FUNCTION refund_or_release(cpa):
// ─────────────────────────────────────────────────────────────

    IF cpa.funding_mode == PRE_FUNDED:
        CREDIT buyer_wallet(cpa.buyer_wallet_id, cpa.trade_value)
        LOG audit_event(cpa_id, "WALLET_REFUND", "Pre-funded amount returned to buyer")

    IF cpa.funding_mode == EARMARKED:
        RELEASE earmark(cpa.earmark_id)
        LOG audit_event(cpa_id, "EARMARK_RELEASED", "Earmark released to available balance")

    IF cpa.funding_mode == CREDIT_BACKED:
        CANCEL cpc(cpa.cpc_id)
        RESTORE facility_headroom(cpa.buyer_entity_id, cpa.trade_value)
        LOG audit_event(cpa_id, "CPC_CANCELLED", "Credit commitment cancelled — headroom restored")

    NOTIFY buyer "Trade expired or refunded — funds released / commitment cancelled"
    NOTIFY seller "Trade expired or refunded — no payment will be made"
```

---

### 20.4 Rule Configuration and Governance

The Rules Evaluation Engine supports configurable parameters that can be adjusted per client segment without code changes:

| Parameter | Default | Configurable? | Change Control |
|---|---|---|---|
| `dispute_window_hours` | 48 | Yes (per CPA) | Buyer sets at CPA creation within bank-defined bounds |
| `min_dispute_window_hours` | 24 | Yes (platform-level) | Four-eyes approval + Architecture review |
| `max_dispute_window_hours` | 168 (7 days) | Yes (platform-level) | Four-eyes approval |
| `location_tolerance_km` | 50 | Yes (platform-level) | Four-eyes approval |
| `dual_auth_threshold_gbp` | 250,000 | Yes (platform-level) | Risk + Architecture approval |
| `anomaly_escalation_enabled` | true | Yes | Four-eyes approval |
| `partial_delivery_enabled` | false | Yes (per CPA) | Buyer opts in at CPA creation |

All configuration changes are logged to the Audit Event Store with before/after values and approver identities.

---

### 20.5 Error and Exception Handling

| Scenario | Platform Behaviour |
|---|---|
| Payment infrastructure unavailable | Settlement instruction queued with retry (exponential backoff, max 3 retries). Alert to operations team if all retries fail. CPA remains in `RELEASED` state; settlement in `PENDING`. |
| Logistics API intermittently unavailable | Circuit breaker opens; fallback to document validation for in-flight CPAs. Alert to operations team. |
| Rules engine internal error | Transaction rolled back; error logged; alert to operations team. CPA state unchanged — no partial state corruption. |
| Concurrent state transition conflict | Optimistic lock conflict detected; transaction rejected and retried once. If still conflicting, alert to operations team for manual review. |
| Settlement instruction duplicate | Idempotency key prevents double settlement. Duplicate instruction is silently discarded and logged. |

---

*← [Data Model](08-data-model.md) | Back to [README](../README.md) | Next: [Security & Risk](10-security-and-risk.md) →*
