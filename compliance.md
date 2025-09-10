# Compliance & Privacy

Atlas sits at the intersection of AI, data privacy and financial regulation. The platform is designed to meet key compliance obligations without sacrificing usability or innovation.

## Data protection

Atlas’s privacy model aligns with principles found in data protection regimes such as the EU’s GDPR and the California Consumer Privacy Act:

* **Data minimisation**: Atlas stores only the information needed for rewards and auditing. Prompts, responses and other personal data are not persisted.
* **Purpose limitation**: Usage receipts are used solely to compute XP, charge fees and detect abuse.
* **Right to deletion**: Users can request removal of their account and associated receipts once statutory retention periods lapse.
* **Privacy by design**: Structural mitigations reduce the risk of leakage through side channels.

## Financial regulation

USD₁ is intended to be a regulated stablecoin. Users redeem USD₁ for dollars 1:1, subject to know‑your‑customer (KYC) and anti‑money‑laundering (AML) checks. Atlas delegates KYC/AML to compliant service providers, and users may need to verify their identity before receiving payouts. Operators and publishers handling USD₁ must ensure they comply with local money services laws.

## Content moderation

Operators are responsible for moderating user content in their applications. Atlas provides tooling and guidelines to help enforce acceptable use policies. If illegal or harmful content is detected, the operator’s bond may be slashed and access to the API revoked. Publishers must ensure their modules do not violate licensing or intellectual property rights.

## Sanctions and geofencing

Atlas may restrict access to users or entities in sanctioned jurisdictions or subject to export controls. Governance can update the list of restricted territories and persons. Geofencing is enforced at the API and wallet levels.

## Dispute resolution

Disputes over XP calculations, payouts or slashing events can be raised through a dedicated channel. Users have a fixed window (e.g., seven days) to file disputes. Governance or a designated arbitrator reviews evidence and issues a binding decision. All steps are recorded on‑chain for transparency.

By embedding compliance and privacy into the core design rather than as an afterthought, Atlas aims to build a resilient platform acceptable to mainstream users and enterprise partners alike.