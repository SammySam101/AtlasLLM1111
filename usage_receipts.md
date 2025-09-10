# Usage Receipts & Settlement

The usage receipt is the foundational data structure that powers XP accrual and billing. It minimises the amount of information recorded while ensuring accountability and auditability.

## Receipt schema

A receipt has the following JSON structure:

```json
{
  "request_id": "<unique identifier>",
  "session_id": "<salted session identifier>",
  "user_id": "<salted user identifier>",
  "app_id": "<operator identifier>",
  "tokens_in": 512,
  "tokens_out": 700,
  "tool_calls": 1,
  "latency_ms": 140,
  "paid_in": "USD1",
  "timestamp": "2025‑09‑10T12:05:30Z",
  "signature": "<cryptographic signature>"
}
```

* `request_id`: unique per request; used for deduplication.
* `session_id`: a salted hash linking all requests from one session; helps group receipts without revealing identity.
* `user_id`: optionally present if the operator passes a user identifier; always salted.
* `app_id`: identifies the operator’s application.
* `tokens_in`/`tokens_out`: counts of input and output tokens.
* `tool_calls`: number of tool calls within the request.
* `latency_ms`: wall‑clock latency; used for SLA monitoring and dXP calculation.
* `paid_in`: indicates whether the operator paid in USD₁ or ATL (which may grant an XP boost).
* `timestamp`: when the request finished.
* `signature`: digital signature from the inference engine to prevent tampering.

## Receipt lifecycle

1. **Generation**: Upon finishing a request, the inference engine emits a receipt and writes it to an append‑only log.
2. **Retrieval**: Operators can fetch receipts via the API for transparency and reconciliation.
3. **Settlement**: At the end of each day, the XP engine reads all receipts since the last settlement, deduplicates and filters anomalies, computes XP and fees, and writes finalised records to the ledger.
4. **Archival**: Receipts are stored long enough for regulatory compliance and dispute resolution, then pruned or compressed.

## Privacy considerations

Receipts avoid storing prompts, responses or tool parameters. Salted identifiers ensure that even if an adversary intercepts the logs, they cannot link them back to an individual without knowing the salt. The digital signature prevents operators or third parties from forging receipts to earn unearned XP or avoid fees. The separation of receipt creation (inference engine) and settlement (XP engine) further reduces risk.