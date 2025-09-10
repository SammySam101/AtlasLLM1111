# Hybrid XP Payout Model

Designing an incentive mechanism requires balancing ease of understanding, fairness and sustainability. Atlas considered several ways to convert XP into USD₁:

1. **Fixed rate** – each XP yields the same USD₁ reward. This approach is simple but offers little motivation to continue after earning a small amount.
2. **Tiered blocks** – XP is grouped into brackets; higher brackets pay a higher rate. This rewards dedication but introduces discontinuities that may feel arbitrary.
3. **Threshold bonuses** – crossing milestones grants lump‑sum bonuses. This creates clear targets but could feel “all or nothing” if thresholds are too far apart.
4. **Pro‑rata pool share** – each user receives a share of the reward pool proportional to their XP. While this ensures the pool is never exceeded, it obscures how much an individual should expect.
5. **Hybrid** – combining a fixed (linear) payout with milestone bonuses.

Atlas adopts the **hybrid model**. Users see small USD₁ accruals on every interaction and larger bonuses when they reach milestones. The formula is:

\[ \text{USD₁ payout} = k \times \left( r \times \text{XP} + \sum_{\{n \mid \text{XP} \geq T_n\}} B_n \right) \]

where:

* \(r\) – the base USD₁ per XP rate,
* \(T_n\) – milestone thresholds,
* \(B_n\) – bonus payouts triggered at each threshold,
* \(k\) – the season scaler ensuring total payouts respect the pool.

Governance sets \(r\), the \(T_n\) ladder and \(B_n\) values. During early phases, \(r\) may be low and \(B_n\) high to encourage exploration; later the mix can shift to stable linear rewards. A dynamic scaler \(k\) protects the pool: if total payouts exceed the pool budget, all payouts are proportionally reduced. Unused pool funds roll over to future seasons or fund development incentives.