# Payment Recovery Orchestration

**A design case study for multi-rail payment recovery**  
Decisioning across card, UK Direct Debit, Pay by Bank, and human-assisted recovery.

> **Evidence status:** This is a sanitized reference design using illustrative scenarios. The supplied visual drafts do not include the source notebook, dataset, or evaluation outputs needed to reproduce their figures. No live deployment, measured uplift, scheme approval, or client outcome is claimed here. Treat the percentages in draft charts as unverified and do not use them in a commercial proposal.

## Executive view

A payment recovery system should decide what action is likely to recover value **incrementally**, then account for rail cost, customer effort, operational capacity, and policy constraints. A retry is an intervention with a cost and a customer impact; a high predicted probability of payment alone does not prove the retry caused recovery.

This reference design separates three decisions:

1. **Payment mechanics:** Is the event eligible for a safe retry, credential refresh, or another rail?
2. **Recovery policy:** Which action has the strongest expected net value for this payment episode?
3. **Exception operations:** Which cases require a human, and under what SLA and audit trail?

## Buyer problem

Static retry schedules and undifferentiated queues can spend processing cost where recovery would have happened anyway, miss customers who need a different payment path, and obscure whether the intervention caused the outcome. Meanwhile, delayed settlement and duplicate notifications can make recovery appear complete before the ledger is reconciled.

The design addresses this as a **decisioning and control problem** across payment orchestration, recovery analytics, and exception management. It is intended as a discovery and architecture starting point, not a drop-in gateway or a claim of production readiness.

## Target operating model

- **Card:** classify the issuer response; use configured credential-update and authentication paths where eligible; apply an acquirer- and region-approved retry policy.
- **UK Direct Debit:** model BACS submission, return, and mandate-change events as asynchronous state transitions; do not treat them like synchronous card declines.
- **Pay by Bank:** offer an account-to-account route when the customer, payment purpose, provider, and risk policy make it appropriate. Model provider fees and payment protections explicitly.
- **Human recovery:** prioritize cases by expected incremental net value and service obligations; vulnerability, dispute, fraud, and customer-protection rules can override the score.
- **Ledger and reconciliation:** use immutable payment events, idempotent postings, and explicit suspense/exception states.

## Decision policy

For each eligible episode, estimate the expected outcome under each allowed action and choose the action with the best **incremental net value** versus a documented baseline:

`net value = recovered amount − rail/provider fees − retry cost − servicing cost − expected loss`

The policy must not assume that all observed recoveries were caused by the selected treatment. Where historical treatment assignment is confounded, use a causal design only when its assumptions and data support it. Prefer a randomized holdout or staged experiment for policy validation. Until evidence passes review, run in shadow mode or use deterministic rules with a human-approved fallback.

## Architecture and controls

See [Architecture and operating controls](architecture.md) for the flow, states, data boundaries, model evaluation, and rollout gates.

## What a buyer can commission

A bounded engagement can start with a payment-flow and data audit, then deliver a decline/return taxonomy, routing and case-management policy, target-state architecture, evaluation plan, and an implementation backlog. Production model development or gateway integration should be scoped only after the client's rails, provider contracts, event data, ledger, and scheme/acquirer requirements are reviewed.

## Evidence required before quoting performance

The visual drafts describe useful hypotheses—confounding, heterogeneous treatment effects, rail economics, and retry decay—but their source data and execution are not present in this repository. Before any figures are published or used to price a project, add:

- a reproducible notebook or pipeline with pinned inputs and code;
- cohort definitions, treatment assignment, outcome windows, exclusions, and cost assumptions;
- time-based holdout results with uncertainty intervals and overlap diagnostics;
- a source for every scheme, legal, or provider rule, validated for the target market and contract;
- chart values regenerated directly from the saved outputs.

## Reference material

- [Visa Acquirer Monitoring Program overview and 2025 factsheet](https://corporate.visa.com/content/dam/VCOM/corporate/visa-perspectives/security-and-trust/documents/visa-acquirer-monitoring-program-facts-sheet-2025.pdf)
- [Mastercard Payment Optimization Platform](https://www.mastercard.com/global/en/business/payments/merchant-cloud/payment-optimization.html)
- [UK Payment Systems Regulator: account-to-account payments](https://www.psr.org.uk/our-work/account-to-account-payments/)
- [UK Payment Systems Regulator: ways of paying](https://www.psr.org.uk/information-for-consumers/ways-of-paying/)
- [UK Open Banking Standards: payment status](https://standards.openbanking.org.uk/customer-experience-guidelines/appendices/info-flow-payment-status-2/latest/)

These links provide context, not a substitute for current scheme rules, acquirer/provider contracts, legal advice, or market-specific approval.
