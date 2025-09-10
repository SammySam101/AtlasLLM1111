# XP & Rewards

Atlas translates user and builder activity into a quantifiable reward system. The design balances motivation with sustainability, ensuring that neither the platform nor token holders are diluted by emissions. XP is the core metric around which USD₁ payouts are calculated.

## XP accrual

Every user request mints a **minimal usage receipt** containing:

* a salted request identifier and session identifier,
* token counts in and out,
* the number of tool calls,
* latency measures,
* a flag indicating whether the fee was paid in ATL or USD₁.

The receipt contains no content; it is signed and stored in an append‑only ledger. XP is computed per receipt as:

\[ \text{XP} = \alpha \times \frac{\text{tokens in} + \text{tokens out}}{1000} + \beta \times \text{tool calls} + \sum_{q \in Q} w_q \times \text{quest}_q \]

where \(\alpha\) and \(\beta\) are policy parameters and \(w_q\) weights quest bonuses. Builders receive multipliers based on their tier. XP accrues provisionally per prompt and is finalised once per day after anti‑abuse checks (duplicate detection, cooldowns, rate limits). This hybrid schedule provides immediate feedback while preserving budget integrity.

## Thresholds and USD₁ payouts

Users and builders earn USD₁ when their cumulative XP crosses predefined thresholds \(T_1, T_2, \ldots, T_n\). Thresholds are spaced to deliver a quick first reward and progressively larger bonuses for sustained engagement. Payouts follow a **hybrid model**:

* **Linear component**: a constant rate \(r\) (USD₁ per XP) applied to all XP; and
* **Bonus component**: lump‑sum payments \(B_n\) released when thresholds are exceeded.

All payouts are multiplied by a season‑level scaler \(k\) so that total USD₁ distributed does not exceed the pool. For example, with a pool of \$50{,}000 USD₁ and expected claims of \$55{,}000, \(k = 50{,}000 / 55{,}000 \approx 0.91\). The scaler adjusts automatically and transparently.

## Seasons and quests

XP resets only between seasons. A **season** lasts approximately one month. At season close, unclaimed XP carries over but bonus structures and pool sizes reset. Quests provide daily, weekly and seasonal objectives—for example, “Write a research report” or “Ask about USD₁” (see the screenshot in the introduction). Completion triggers extra XP and fosters exploration of new features. Season reports summarise total XP, claims, pool usage and any integrity actions.

## Developer XP (dXP)

Atlas also rewards those who build and maintain the platform. A **development XP (dXP)** track issues non‑transferable points for verifiable contributions such as merged pull requests, shipped services, security fixes and documentation updates. Each task carries a weight and category multiplier (e.g., security ×2, platform ×1.5). dXP accrues per contributor, reviewer and QA tester and is redeemable in USD₁ via the same threshold schedule, subject to per‑dev caps. Funds come from the Ecosystem & Grants allocation and a slice of protocol fees.

By aligning both user and developer incentives around XP, Atlas fosters a healthy community where improvements are rewarded and usage benefits everyone.