# Mixture‑of‑Experts Privacy Model

Atlas deploys a mixture‑of‑experts (MoE) architecture for scalability and efficiency. In an MoE, each token is processed by a small subset of experts chosen by a routing network. While this conditional computation cuts cost and improves performance, it introduces a unique privacy challenge: **the pattern of expert activation depends on the input**.

## Understanding the risk

Recent research demonstrates that an adversary with physical proximity to the inference hardware can infer expert activations by measuring side‑channel signals—e.g., cache usage, memory bus contention or electromagnetic emissions. By correlating these signals with known prompts, attackers can reconstruct sensitive inputs【188771893244543†L20-L33】. Even without direct hardware access, a co‑tenant in a multi‑tenant cloud can observe differences in shared resource usage that reveal which experts fired【989282403934617†L94-L115】. These attacks exploit fundamental aspects of MoE and cannot be mitigated by policies alone.

## Our threat model

Atlas assumes two potential adversaries:

* **Local adversary**: malware or a hostile process running on the same hardware. It can read timing and cache data but cannot access raw prompts.
* **Co‑tenant adversary**: another customer’s workload on the same cloud host. It can infer memory bus and interconnect contention.

Atlas does **not** assume that the cloud provider is malicious. Instead, we treat operators as honest‑but‑curious: they abide by policies but cannot prevent hardware‑level leakage.

## Mitigation strategies

1. **Constant‑rate expert masks**: For each MoE layer, Atlas allocates a fixed number of expert slots per token. If the router selects fewer experts, dummy computation fills the remainder. This prevents an observer from inferring which expert was chosen based on load.
2. **Schedule randomisation**: We group tokens into windows and randomise the order in which experts are executed. Timing differences no longer map directly to the sequence of experts.
3. **Memory isolation**: We use process namespaces, CPU affinity and separate memory pools to prevent cross‑tenant interference. Operators can choose single‑tenant or protected modes for sensitive workloads.
4. **Coarsened telemetry**: Non‑essential debug and performance logs are aggregated and emitted after decoding, reducing exposure during inference.
5. **Protected mode**: For the highest privacy, users can engage protected mode by locking ATL. This mode increases dummy work, randomises more aggressively and disables certain performance features to minimise leakage.

## Residual risk and future work

While these mitigations substantially reduce side‑channel signals, absolute elimination may not be feasible on shared hardware. Atlas thus provides configuration tiers—standard or protected—so users can select the level of privacy appropriate for their workload. We continue to monitor advances in hardware isolation and zero‑knowledge inference and plan to integrate them as they mature.