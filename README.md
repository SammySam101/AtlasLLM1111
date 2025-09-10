# Atlas GitBook

Welcome to the documentation for **Atlas**, a privacy‑native AI platform that realigns how value flows in the era of large language models (LLMs). Atlas is built to operate as the default LLM within the World Liberty Finance (WLFI) ecosystem and pays users for real usage in **USD₁**—a U.S. dollar‑pegged stable asset introduced by WLFI. This GitBook outlines the motivation, architecture, incentives, governance and economic model behind Atlas, presenting a clear blueprint for builders, regulators, contributors and stakeholders.

Atlas addresses a largely unacknowledged structural vulnerability in modern mixture‑of‑experts (MoE) neural networks: **hardware side‑channel leakage**. Even trustworthy operators can unintentionally leak traces of user prompts through patterns of expert activation. Atlas combines **structural privacy controls**, **minimal usage receipts**, and **fair economic incentives** to create a secure, rewarding and compliant AI platform.

The documentation is structured into the following sections:

* **Overview** – summarises what Atlas is, why it matters and how it fits into the WLFI ecosystem.
* **Product & Privacy** – details user‑facing features, the underlying MoE privacy model and the rationale behind our structural mitigations.
* **XP & Rewards** – explains the hybrid XP system used to convert usage into USD₁ rewards and describes the companion development XP (dXP) system.
* **Developers** – provides specifications for the usage receipts API, settlement engine and system prompt ensuring reproducible and auditable rewards.
* **Token Utility & Tokenomics** – outlines the purpose of the **ATL** token, the 60/40 supply split, the recycling‑based emission schedule and other economic levers.
* **Economy & Marketplace** – covers the roles of operators and publishers, royalty mechanics, and how the overall flywheel generates growth and value capture.
* **Governance & Compliance** – defines how ATL holders set system parameters and addresses compliance considerations for privacy and financial regulation.
* **Team & Roadmap** – introduces the core team and provides a high‑level roadmap for Atlas.

Throughout the GitBook, citations refer to reputable sources explaining MoE side‑channel vulnerabilities【188771893244543†L20-L33】【989282403934617†L94-L115】, definitions of side‑channel attacks【108028593567063†L161-L169】, and the properties of USD₁【451042678266999†L194-L196】. We link to these references in the last section for readers seeking deeper context.