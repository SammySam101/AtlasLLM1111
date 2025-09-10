# Utility of ATL Token

The **ATL** token is not the payout currency for Atlas; rather, it underpins the platform’s access model, security and governance. Its utilities are grouped below.

## Access & control

1. **Micro‑stake to enter**: every user locks a small amount of ATL to start using Atlas. This bond can be withdrawn if the user decides to leave.
2. **Platform tiers**: users can pay ATL to unlock higher tiers, each providing larger context windows, higher rate limits and faster response times. Tier pricing is predetermined by governance and may follow a simple step function.
3. **Protected mode**: users lock ATL for a short period to activate enhanced privacy settings, including increased padding and randomisation.

## Operators (builders)

1. **Operator bond**: builders post an ATL bond to secure throughput and an XP multiplier for their users. Bonds are slashed for abuse (e.g., generating spam) or SLA violations.
2. **Fee discounts and boosts**: operators can optionally pay API fees in ATL, which may apply a discount and an XP boost for their users.
3. **Revenue split hooks**: a portion of operators’ USD₁ revenue is automatically used to buy and burn ATL; another portion funds the XP reward pool; a final portion pays MCP royalties. Governance sets the split.

## Publishers (MCP hosts)

1. **Publisher bond**: to list an MCP, a publisher stakes ATL. The bond is slashed if the module behaves maliciously or violates terms.
2. **Royalties**: when operators call their MCPs, publishers receive royalties in USD₁. These royalties are funded from the revenue split.

## Curation & discovery

1. **Curator staking**: ATL holders can stake on high‑quality MCPs, boosting their visibility in the marketplace. Curators earn a portion of the MCP’s royalties while their stake is active.
2. **Reputation badges**: verified providers can obtain badges by staking ATL, signalling trustworthiness to users.

## Governance

ATL holders vote on:

* XP rates, threshold ladders and season lengths.
* Privacy profiles and protected mode parameters.
* Fee splits (USD₁ vs. ATL vs. royalties) and emission settings.
* Admissions and allowlists for operators and publishers.
* Changes to the system prompt and any upgrades to the privacy architecture.

Proposal deposits in ATL deter spam. Voting weights may be proportional to time‑locked ATL (e.g., vote‑escrow models).

## Fee recycling

When users or operators pay protocol fees in ATL (e.g., registration fees, tier upgrades), those tokens go into a **recycling buffer**. At the end of each season, the buffer’s ATL is reintroduced into the emission schedule, delaying the next halving. This mechanism tightens near‑term supply while preserving long‑term token scarcity.