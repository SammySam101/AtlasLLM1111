# Product & Privacy

Atlas is a full‑stack AI platform built with user privacy and incentivisation at its core. The product exposes a general‑purpose chat interface, developer APIs and a marketplace for modules and data providers. This section provides a high‑level overview of user‑facing features and the mechanisms that underpin Atlas’s privacy guarantees.

## User experience

For end‑users, Atlas is a conversational assistant. Users connect their wallet, stake a small amount of ATL to unlock access and begin chatting. Every message they send and every tool they invoke generates XP, which is visible in real time. Users can view their progress towards milestones and redeem USD₁ rewards as soon as thresholds are crossed. The platform offers optional *quests*—contextual tasks like summarising an article or researching a topic—that boost XP for those who want additional engagement. A **seasonal** cadence (monthly) resets high‑value quests and rewards, keeping the system fresh.

Users who require heightened protection can enable **protected mode**. By locking a small amount of ATL, they activate stronger padding and randomisation, further reducing the risk of side‑channel leakage. Protected mode is reversible; once disabled, the locked ATL returns to the user after a defined cool‑down period.

## Developer APIs

Atlas exposes APIs that allow developers—called **operators**—to embed the LLM into their own applications. Operators register by posting an ATL bond and selecting a throughput tier. API usage is metered in tokens and tool calls, and fees are charged in USD₁. Operators can pass through XP to their end‑users, earning multipliers based on their performance (uptime, latency and volume). The developer portal provides documentation, code samples and a dashboard to monitor usage, earnings and tier status.

## Marketplace for modules and data

Atlas supports third‑party **Publishers** who host MCPs—custom modules, adapters or retrieval tools. Publishers stake ATL to list their offerings. When operators invoke these MCPs, Publishers receive royalties in USD₁. A curation system allows ATL holders to stake on high‑quality MCPs, boosting their discovery and sharing in a portion of the revenue. This creates an open marketplace where expertise can be monetised without central gatekeeping.

## Privacy by design

Unlike traditional AI services that rely on terms of service and privacy policies, Atlas implements privacy at the architectural level. Expert scheduling noise, decoy computation and memory isolation reduce the attack surface of MoE inference. Usage receipts contain no content and are salted to prevent linkage. XP and USD₁ payouts are computed deterministically from these receipts. By combining structural mitigations with cryptographic accountability, Atlas offers verifiable privacy to both users and enterprises.