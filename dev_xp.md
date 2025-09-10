# Development XP (dXP)

Atlas acknowledges that the platform’s success hinges on continuous improvement. To reward those who maintain and extend Atlas, we introduce **development XP (dXP)**. Like user XP, dXP converts into USD₁ when thresholds are crossed, but it is non‑transferable and accrues only from documented contributions.

## Task receipts

Contributions are represented as **task receipts** with the following fields:

* `task_id` – a unique identifier for the contribution.
* `repo/tag` – the repository and version affected.
* `type` – one of: `code`, `infra`, `security`, `docs`, `bugfix`.
* `weight` – a numerical weight reflecting complexity (1, 2, 3, 5, 8 or 13).
* `reviewers` – a list of peers who reviewed the change.
* `merged_at` – timestamp when merged to main.
* `release_tag` – optional tag if tied to a release.

When a task closes, a smart contract mints a receipt and assigns dXP based on:

\[ \text{dXP} = \alpha_{\text{dev}} \times w \times M \]

where \(w\) is the weight, \(M\) is a category multiplier (security ×2.0, infra/platform ×1.5, docs/SDK ×1.0, bugfix P1/P2/P3 ×1.5/1.2/1.0) and \(\alpha_{\text{dev}}\) is a base factor (e.g., 100). dXP splits: 50% to the primary contributor(s), 25% to reviewers and 25% to QA/test authors.

## Redemption and caps

dXP thresholds mirror user XP thresholds or may be scaled slightly higher. At each season close, contributors redeem their accumulated dXP for USD₁. A per‑developer cap (e.g., USD₁ 2,500 per season) prevents a single entity from draining the pool. Excess dXP carries forward with no expiry. Funds for developer payouts come from the Ecosystem & Grants allocation and a small portion of protocol fees. If claims exceed the developer pool, a scaler reduces payouts proportionally.

## Anti‑abuse measures

To maintain integrity:

* Pull requests must pass CI and be reviewed by at least two maintainers.
* Duplicate or trivial changes do not qualify; semantic diff thresholds apply.
* Reviewers and QA testers may have their stake slashed for rubber‑stamping or negligence.
* All receipts, dXP scores and payouts are posted on‑chain for transparency.

dXP aligns the interests of contributors with the broader ecosystem by providing predictable, dollar‑denominated compensation for meaningful work.