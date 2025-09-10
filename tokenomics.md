# Tokenomics & Emissions

## Supply and allocation

The total supply of ATL is **1 000 000 000** tokens. The supply is fixed; there is no minting or burning beyond the planned emission schedule. At launch, tokens are allocated as follows:

| Bucket                         | Percent | Tokens           | Purpose                                                      |
| ------------------------------ | -------:| ----------------:| ------------------------------------------------------------ |
| Protocol‑owned liquidity (POL) | 60 %    | 600 000 000 ATL | Seed deep, stable liquidity in ATL–USD₁ pools; LP tokens are locked for 24 months. |
| Public sale                    | 10 %    | 100 000 000 ATL | Broad distribution via ICO‑style sale at a \$10 M FDV, raising \$1 M. |
| Core contributors (team)       | 12 %    | 120 000 000 ATL | Rewards to founders and core contributors with a 12‑month cliff and 36‑month linear vest. |
| Ecosystem & grants             | 10 %    | 100 000 000 ATL | Incentives for operators, publishers, curators and dXP; vested over 36 months. |
| Treasury & operations          | 6 %     | 60 000 000 ATL  | Reserve for audits, security, emergency liquidity; controlled via governance. |
| Advisors                       | 2 %     | 20 000 000 ATL  | Compensate advisors; 6‑month cliff and 24‑month vest. |
| **Total**                      | **100 %** | **1 000 000 000 ATL** | — |

### Rationale

* **POL (60 %)**: A large protocol‑owned liquidity pool ensures ATL–USD₁ markets are deep and stable. The LP position is non‑withdrawable for two years, aligning long‑term interests. Additional liquidity may be added from buybacks funded by protocol revenue.
* **Public sale (10 %)**: An accessible sale invites a broad user base. Per‑wallet caps prevent concentration. Funds raised seed development and the seasonal rewards pool.
* **Core contributors (12 %) & Advisors (2 %)**: These allocations vest over multi‑year periods, incentivising long‑term commitment. Unvested tokens are clawed back if contributors leave.
* **Ecosystem & grants (10 %)**: Supports operators, publishers, dXP incentives and third‑party integrations. Grants are governed by on‑chain proposals with transparent schedules.
* **Treasury & operations (6 %)**: Pays for audits, legal, marketing and emergency provisions. Treasury usage requires governance approval.

## Emission schedule

Unlike many networks that mint new tokens to pay rewards, Atlas uses a **release schedule** from the Ecosystem & grants allocation plus recycled tokens. Let:

* \(E_k\) – total ATL allocated for era \(k\) (starting with \(100\,000\,000\) ATL for the first era);
* \(e_k\) – emission per season (initially \(6\,250\,000\) ATL); and
* \(N\) – number of seasons per era (\(N=8\)).

Then \(E_k = N \times e_k\). After each era, \(e_{k+1} = e_k / 2\); that is, emissions **halve** every eight seasons. However, the halving can be **delayed** by recycling:

* ATL paid for protocol fees (registration, upgrades) goes into a recycling buffer \(R\).
* At season close, \(R\) is moved into the emission schedule and reduces the tokens released from the Ecosystem & grants pool by \(R\); equivalently, the next halving is delayed by \(\lceil R / e_k \rceil\) seasons.
* If liquidity is thin, governance may divert part of \(R\) to deepen POL instead of delaying emissions.

This mechanism tightens near‑term float (by removing ATL during the season) while preserving long‑run supply integrity. There is no net minting—only timing shifts.

## Fee recycling and buyback

Protocol fees paid in ATL are recycled rather than burned. Fees paid in USD₁ are split: a proportion buys and burns ATL, a proportion replenishes the XP rewards pool and a proportion funds MCP royalties. Governance sets the split percentages. This ensures that ATL accrues value as network usage grows and that USD₁ rewards remain sustainable.

## Circulating supply and vesting

At genesis, only the public sale tokens (10 %) and the active POL deposit (10 %) circulate. Core contributor and advisor allocations vest over four years with cliffs. Ecosystem & grants tokens are streamed gradually. The remaining POL (50 %) remains inactive until paired with future USD₁ revenues or buybacks. Circulating supply thus grows slowly and predictably.

## Risk and compliance

Atlas keeps rewards in USD₁ to avoid creating a circular economy of ATL emissions. All token transfers and balances are publicly auditable. Regulatory obligations (e.g., tax, KYC/AML) depend on jurisdiction and may require identity verification for USD₁ payouts. Atlas includes circuit breakers to pause emissions and rewards in case of emergencies or regulatory changes.