# verifier

Deterministic transaction verification.

`verifier` evaluates an executed transaction against a declared transaction specification and produces an immutable, replayable **Transaction Receipt**.

The receipt explains **what was checked**, **what failed**, and **why**, using a deterministic engine with stable, versioned semantics.

This project is designed for **shadow-mode verification** of automated or agent-driven transactions.

---

## What this is

- A **deterministic verification engine**
- A **single verification call**: input → receipt
- Explainable, replayable, versioned
- Safe to run in production **without gating transactions**

You provide:
- what was supposed to happen (transaction spec)
- what actually happened (execution record)

You receive:
- a verdict: `PASS | WARN | FAIL`
- a confidence score: `0.0 – 1.0`
- structured explanations
- a stable, content-addressed receipt ID

---

## What this is NOT

`verifier` does **not**:

- block or authorize transactions
- enforce policy
- control agents
- verify identity
- train or run ML models
- customize scoring logic per customer

This system does not decide *what should be allowed*.

It only evaluates **what happened** relative to **what was declared**.

---

## Core concept: Transaction Receipt

The **Transaction Receipt** is the product.

A receipt is:

- immutable
- deterministic
- replayable
- versioned
- safe to store long-term

Example (truncated):

```json
{
  "receipt_id": "K6ZQJ5ZQ2F4YJ...",
  "customer_txn_id": "txn_123",
  "engine_version": "1.0.0",
  "truth_anchor": "DECLARED_SPEC_VS_CUSTOMER_EXECUTION_SOR",
  "verdict": "PASS",
  "confidence": 0.94,
  "explanations": [
    {
      "dimension": "temporal_validity",
      "status": "PASS",
      "score": 1,
      "weight": 0.15,
      "contribution": 0,
      "message": "Execution timestamp within spec validity window."
    }
  ],
  "replay_hash": "MZXW6YTBOI...",
  "created_at": "2025-12-25T00:00:00Z"
}
