# Architecture and operating controls

## 1. Decision and event flow

```mermaid
flowchart LR
    A[Payment event] --> B[Validate and deduplicate]
    B --> C[Resolve payment state and failure reason]
    C --> D[Eligibility and policy guardrails]
    D --> E[Allowed recovery actions]
    E --> F[Expected incremental net value]
    F --> G{Evidence and policy gate}
    G -->|Approved policy| H[Execute one action]
    G -->|Shadow or fallback| I[Rules or human review]
    H --> J[Provider events and settlement]
    I --> J
    J --> K[Reconcile ledger and outcome]
    K --> L[Audit, monitoring, evaluation]
```

The model proposes or ranks actions; a versioned policy layer enforces eligibility, customer safeguards, commercial constraints, and deterministic fallback behavior. A model score must never directly mutate a balance or bypass required authentication, dispute, fraud, or vulnerability handling.

## 2. Canonical episode and state

Create one recovery episode per payment obligation, linked to immutable provider events. Keep these concepts separate:

- **Intent:** amount, currency, due date, customer reference, idempotency key.
- **Attempt:** rail, provider/acquirer, timestamp, request correlation ID, response/return code, and retry ordinal.
- **Settlement:** submitted, accepted, settled, reversed/returned, or unresolved; retain the provider's source and effective time.
- **Recovery action:** retry, credential refresh, customer-initiated Pay by Bank link, mandate repair, case-management contact, or no action.
- **Ledger posting:** balanced debit/credit entries tied to settlement evidence; never infer settlement from authorization alone.

Representative state path:

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> Attempted
    Attempted --> PendingSettlement
    Attempted --> Failed
    PendingSettlement --> Settled
    PendingSettlement --> Returned
    Settled --> ReconciliationException
    Returned --> Failed
    Failed --> RecoveryDecision
    RecoveryDecision --> Attempted: allowed automated action
    RecoveryDecision --> HumanReview: exception or override
    RecoveryDecision --> Closed: no action or exhausted policy
    HumanReview --> RecoveryDecision
```

State transitions must be idempotent and tolerate duplicate, delayed, and out-of-order callbacks. Do not collapse a BACS return cycle into a card-style decline or assume every payment-initiation confirmation is final ledger settlement.

## 3. Failure taxonomy and allowed-action matrix

| Signal family | Candidate actions | Key controls |
| --- | --- | --- |
| Card soft decline / authentication required | Stop, schedule only when allowed, request customer authentication, or use an eligible alternative | Respect issuer response, authentication requirements, credential status, acquirer configuration, and current network/program rules |
| Card credential expired or replaced | Token/account updater or customer credential repair, then re-evaluate | Provider eligibility and consent; never retry stale credentials blindly |
| UK Direct Debit return or mandate change | Update mandate state, notify or request repair, schedule only under approved collection rules | BACS event type, submission/return timing, mandate authority, and collection calendar |
| Pay by Bank link not completed | Remind or offer an alternate authorized path | Customer consent, link expiry, provider fee, fraud/APP risk, accessibility, and protections |
| Hard decline, suspected fraud, dispute, vulnerability | Stop automated recovery and route to the relevant specialist process | Non-model policy override; preserve dispute and customer-protection workflow |
| Duplicate, missing, or unmatched settlement event | Reconciliation exception | Idempotency, suspense account, source evidence, and resolution SLA |

The matrix is a policy template. Exact response-code mapping and retry eligibility must be configured for the relevant processor, acquirer, scheme, geography, customer mandate, and contract. An attempt cap can be a sensible product guardrail, but this case study makes no universal “three retries” scheme-rule claim.

## 4. Causal evaluation design

### Unit and treatment

Define the unit as a payment obligation or recovery episode, not an individual callback. Specify a single decision timestamp and prevent post-decision fields from entering features. Treat each materially different action as a distinct treatment; do not combine card retries, account-to-account prompts, and human plans into one opaque treatment label.

### Outcome and economics

Pre-register the outcome window (for example, paid and reconciled within 30 days) and outcome attribution rules. Calculate net value using observed provider fees and servicing costs, plus a clearly documented expected-loss treatment. Report the result per £100 of eligible failed volume and per eligible episode, with total counts and uncertainty.

### Identification and validation

- Prefer randomized assignment among eligible actions where consent, customer safety, operations, and policy allow.
- If evaluating historical policy, document why treatment was selected and what drives both selection and outcome. A doubly robust/CATE method does not by itself remove unmeasured confounding.
- Use cross-fitting and pre-treatment features; report overlap/common support, effective sample size, missingness, and subgroup stability.
- Hold out a later time period; tune no policy threshold on the final holdout.
- Compare the causal policy with a fixed operational baseline and a random/standard policy at the same capacity and budget.
- Report policy value, calibration where relevant, ranking/Qini diagnostics, confidence intervals, and guardrail outcomes. Include a null or negative result honestly.

The supplied chart drafts mention Double Machine Learning and CATE comparisons, but no input data, code, split specification, or outputs are included. This repository therefore presents the evaluation design only; it does not endorse those draft metrics.

## 5. Service, security, and governance boundaries

- Keep PAN and sensitive authentication data inside PCI-scoped payment components; analytics should use tokenized references and the minimum necessary customer data.
- Separate orchestration, model scoring, policy enforcement, provider adapters, case management, and ledger responsibilities.
- Authenticate provider callbacks, verify signatures, validate replay windows, deduplicate on stable event identifiers, and retain source payload hashes plus normalized event versions.
- Version features, model, policy, reason-code maps, provider configuration, and decision explanations together.
- Log the input snapshot, allowed actions, chosen action, rule/model versions, reason, override, and eventual reconciled outcome.
- Provide kill switches by rail, action, model version, provider, and cohort. Support deterministic rollback without waiting for model retraining.
- Apply retention, access, consent, vulnerability, complaints, and data-subject controls according to the client's legal and regulatory obligations.

## 6. Rollout gates

| Stage | Gate to progress |
| --- | --- |
| Discovery | Confirm rails, geographies, processor/acquirer contracts, customer obligations, event quality, ledger model, and baseline costs |
| Offline evaluation | Reconcile labels to settlement; freeze definitions; use temporal holdout; document uncertainty and identification limits |
| Shadow | Capture decisions without changing customer treatment; verify latency, event ordering, audit completeness, and fallback behavior |
| Controlled pilot | Randomize or use a defensible comparison among eligible cases; set exposure and stop rules; monitor customer and financial guardrails |
| Scale | Demonstrate positive net value with uncertainty, stable subgroup behavior, operational capacity, reconciled accounting, and approvals |

Numerical SLAs, p99 latency targets, exposure percentages, retry schedules, and success thresholds should be set from the client's actual volume, provider contracts, and operating model; they are intentionally not invented here.

## 7. Executive scorecard

**Primary:** incremental reconciled net recovery per £100 eligible failed volume.

**Decision quality:** incremental recovery by action and cohort; policy value at fixed budget/capacity; uncertainty; overlap; share of population receiving each action.

**Financial and customer guardrails:** processing and provider cost; reversals/returns; complaints and contact burden; vulnerability overrides; dispute/fraud outcomes; accessibility failures.

**Operational controls:** duplicate ledger postings, unmatched settlement, callback latency/order, exception age, SLA attainment, manual override rate, and kill-switch/rollback readiness.
