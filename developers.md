# Developers

Atlas is designed for builders as much as for end‑users. Developers—termed **operators**—integrate the platform into their products via APIs. This section outlines the mechanics of access, bonding, API usage and settlement.

## Operator onboarding

1. **Registration**: Operators create an account by signing a transaction and posting an **Operator bond** in ATL. The bond secures their throughput and multiplier tier and can be slashed for abusive behaviour or prolonged downtime.
2. **Tier selection**: Each operator chooses a throughput tier dictating the maximum tokens per second and connection limits. Higher tiers require larger bonds and yield higher XP multipliers for their users.
3. **API keys**: Onboarding generates API credentials. These keys identify operator traffic and meter usage for billing and XP distribution.

## Using the API

Operators can access:

* **Chat endpoint** – a streaming interface for natural language completion. Requests include the prompt, optional system instructions and tool calls. Responses stream tokens back to the client with minimal latency. A usage receipt is created per request.
* **Tool calling** – a mechanism to invoke external tools (e.g., web search, code execution) within a conversation. Tool calls incur additional XP and may carry separate rate limits.

All API calls must include a signature verifying that the operator’s bond is intact and that the request falls within their tier limits.

## Metering and billing

Usage is metered based on tokens in and out and the number of tool calls. At the end of each day, the system calculates the operator’s fees:

\[ \text{Fee} = \gamma \times \text{tokens} + \delta \times \text{tool calls} \]

where \(\gamma\) and \(\delta\) are fee coefficients set via governance. Fees are payable in USD₁. An optional discount applies if paid in ATL. A portion of the fees is automatically routed to buy and burn ATL; another portion funds the XP pool; the rest pays MCP royalties.

## Usage receipts API

The usage receipt is central to auditing and rewards. Operators retrieve receipts via an API call such as:

```http
GET /usage_receipts?since=2025‑09‑01T00:00:00Z&page=0
Authorization: Bearer <API_KEY>
```

Responses contain an array of receipts with fields described earlier. Operators should store these receipts for their own accounting and to verify XP credited to their users.

## Settlement and payouts

At daily settlement, the system aggregates receipts, applies anti‑abuse filters, and finalises XP and USD₁ payouts. Operators see a ledger entry with:

* Total tokens processed,
* Tool calls counted,
* XP credited (including multipliers),
* Fees due (USD₁ and optionally ATL),
* USD₁ rewards credited to end‑users,
* ATL burned and royalty amounts to MCP hosts.

Settlement records are immutable and published on‑chain. Any disputes must be raised within a seven‑day window.