# Governance Model

The governance system is designed to be transparent, predictable and responsive. Below is a more detailed outline of the mechanics introduced in the previous page.

## Proposal lifecycle

1. **Submission**: Proposals must include the parameter changes or actions to be executed, a rationale and any relevant code. The proposer locks a non‑refundable deposit in ATL, refunded if the proposal passes quorum.
2. **Discussion period**: A minimum discussion window (e.g., seven days) allows the community to debate the proposal. During this period, off‑chain forums or integrated comment systems host the conversation. Amendments can be suggested and incorporated.
3. **Voting period**: After discussion, the proposal moves to a formal vote. Voting lasts a fixed number of blocks or days. Voters can assign their weight and adjust their vote until the period ends.
4. **Quorum and threshold**: For a proposal to pass, a quorum (minimum percentage of total locked ATL) must participate, and a majority (e.g., 50%+1) must approve. Parameters may vary for critical proposals (e.g., emission changes require supermajority).
5. **Execution**: If passed, the proposal enters a timelock (e.g., 48 hours) before execution. This acts as a last line of defence against malicious or ill‑advised changes. After the timelock, the smart contract executes the specified actions.

## Delegation and representation

Users may delegate their voting power to trusted representatives. Delegation allows passive participants to contribute to governance indirectly and fosters the emergence of knowledgeable delegates. Delegation is revocable at any time.

## Categories of proposals

* **Parameter adjustments**: change XP rates, thresholds, season lengths, fee splits or emission settings.
* **Admission/Removal**: accept or remove operators, publishers or MCPs from allowlists based on reputation and performance.
* **System upgrades**: modify the inference engine, system prompt or privacy controls.
* **Treasury operations**: approve spending from the Treasury & operations bucket for audits, marketing or legal.
* **Emergency actions**: pause emissions, halt rewards or institute circuit breakers in response to technical or regulatory shocks.

## Governance security

Atlas governance is protected by:

* **Smart contract enforcement**: proposals are executed by immutable code, reducing human error and censorship.
* **Multisig veto**: a small multisig of trusted signers can veto clearly malicious proposals during the timelock, subject to a unanimous vote. This is intended for early stages and can be removed later.
* **Audits and bug bounties**: governance contracts are audited and subject to continuous bug bounty programs.

By empowering the community while embedding safeguards, Atlas governance seeks to remain agile yet robust.