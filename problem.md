# The Problem

Atlas was conceived in response to three intertwined problems that plague current AI offerings.

## 1. Extractive data economics

Commercial AI systems often adopt an extractive model: users supply prompts, feedback and behavioural data; providers harvest those interactions to train models and improve proprietary products; yet users rarely receive any share of the value they create. This misalignment of incentives limits adoption and entrenches a one‑way flow of data and profit.

## 2. Structural leakage from MoE models

Modern large language models increasingly rely on mixture‑of‑experts (MoE) architectures for efficiency and scale. Instead of running a single dense feed‑forward network, MoE layers choose a subset of experts per token. This **conditional computation** accelerates inference but leaves a side effect: **activation patterns depend on the input**. Research shows that an adversary sharing the same hardware can infer which experts were selected by measuring cache timings or electromagnetic emanations【188771893244543†L20-L33】【989282403934617†L94-L115】. Such side‑channel attacks are not bugs; they are inherent to conditional routing and remain exploitable even if the operator follows best practices and never looks at logs. In other words, privacy cannot rely on trust alone; it must be enforced at the architectural level.

## 3. “Trust us” is brittle

Providers often assert that encryption, access control and privacy policies keep user data safe. While these measures protect against some threats, they do not prevent structural leaks or guarantee against future misuse. Data breaches, insider threats and evolving regulation mean that a “trust us” model is fragile. Users and enterprises deserve verifiable guarantees that their queries and interactions remain private regardless of the operator’s behaviour or future business decisions.