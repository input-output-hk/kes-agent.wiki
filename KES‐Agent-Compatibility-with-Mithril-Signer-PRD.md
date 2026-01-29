# Product Requirements Document (PRD) Work-in-progress

This PRD is based on a summary of GitHub Issue #56 in the input-output-hk/kes-agent repository: "Compatibility with Mithril" (https://github.com/input-output-hk/kes-agent/issues/56). It captures the problem statement, proposed solutions, technical discussions, and open items from the issue description and all comments. This serves as the initial foundation for the project proposal, focusing on secure integration to avoid direct KES key handling by the Mithril signer.

## 1. Problem Statement
The Mithril signer requires access to KES (Key Evolving Signature) keys to sign a verification key every epoch. Currently, it directly accesses the KES.skey file from disk, which poses security risks related to key handling and exposure.

**User Persona Perspective**: As a Stake Pool Operator (SPO) or Mithril node operator in the Cardano ecosystem, I need a secure way to integrate the Mithril signer with the KES-Agent without compromising key security. Direct disk access is insecure, and alternatives like having Mithril manage mlocked KES keys are complex. A solution is needed now to support upcoming Cardano features (e.g., CIP-0137 for message authentication) and ensure compatibility without introducing vulnerabilities, especially as Mithril adoption grows for faster blockchain snapshots and verifications.

**Why Now?**: With Mithril's role in Cardano's scalability and governance (e.g., stake-based signatures), integration must be addressed promptly to avoid delays in node operations, ensure backward compatibility, and align with Cardano's 2030 strategy for infrastructure excellence and ecosystem resilience. Delays could impact SPO participation and network reliability.

## 2. Proposed Solution
- **Core Idea**: Add a signing service within the KES-Agent to handle signing requests from the Mithril signer. The Mithril signer sends a message (e.g., verification key) to the KES-Agent via a socket, and the agent signs it without exposing the KES key.
- **Feasibility Exploration**: Preferred over Mithril handling keys directly, as signing is sporadic (every epoch for VK, ~10 minutes for single signatures). Allows co-existence by running KES-Agent alongside the Mithril node.
- **Implementation Changes**:
  - **KES-Agent**: Expand the control socket API to support bidirectional communication for signing predetermined data packets. Include integrity checks to prevent signing arbitrary data (e.g., domain separation to avoid misuse in other contexts like Cardano block signing).
  - **Mithril Code**: Create a new KesSigner implementation that connects to the KES-Agent socket (potentially using Pallas n2c local state query protocol). Forward structured data for signing.
- **Data to Sign**:
  - Bytes encoding of the Mithril Verification Key (VK) with Proof of Possession (PoP) – signed once per epoch.
  - Bytes encoding of the Mithril Single Signature – signed every ~10 minutes, using a key registered 2 epochs earlier.
- **Key Considerations**:
  - Handle small delays (e.g., on reboot) as acceptable.
  - Ensure signatures are over exact raw bytes from `to_bytes` functions to maintain backward compatibility.
  - Validate payloads in KES-Agent (e.g., parse bytes, check BLS points, PoP).
  - Potential Structured Request: CBOR-hex encoded with type (VK or single signature), raw bytes, and verification ranges to reduce coupling.
  - Domain Separation: Use context hashing (e.g., H(context || raw bytes)) but avoid breaking changes. Mithril uses "PoP" as DST for PoP; suggest unique DST to avoid conflicts with Leios.
- **Alternatives Explored**: Adding mlocked KES key storage to Mithril (more involved, rejected as primary).

## 3. Discussion Summary
The discussion focuses on technical feasibility, security, compatibility, and implementation details:
- **Main Themes**:
  - Security: Prevent key leakage and arbitrary signing through structured data, domain separation, and payload validation.
  - Timing and Operations: Signatures are de-correlated; handle KES rotations using periods; accept minor delays.
  - Compatibility: Must sign exact raw bytes to avoid breaking existing certificates and protocol.
  - Coupling: High dependency between components; mitigate with structured requests and parsing.
  - Risks: Assess odds of malicious valid payloads; ensure PoP follows IETF draft (confirmed with "PoP" DST).
- **Agreements**:
  - Signing via KES-Agent socket is preferred.
  - Delays are tolerable.
  - Need for validation in KES-Agent.
- **Disagreements/Open Debates**:
  - How to implement domain separation without breaking changes.
  - Exact validation method (parsing vs. structured requests).
  - DST choice for PoP to avoid future conflicts.
- **Technical Details**:
  - KES rotation: Old keys deleted; use signing period for verification.
  - PoP Verification: Sigma is not always valid for the same VK; independent checks needed.
  - Signing Frequency: VK per epoch; single sigs frequent but with lagged keys.

## 4. Requirements and Deliverables
Based on the discussion, high-level requirements:
- **Functional**:
  - KES-Agent signing endpoint for Mithril-specific payloads.
  - Integrity checks (e.g., BLS point validation, PoP checks).
  - Support for structured requests to minimize coupling.
- **Non-Functional**:
  - Backward compatible with existing Mithril certificates.
  - Secure: No key exposure; domain-separated signing.
  - Resilient: Handle reboots with minimal delay.

## 5. Open Items and Next Steps
- Finalize payload validation approach (parsing raw bytes vs. structured requests).
- Assess security risks of signing without additional hashing.
- Decide on DST for PoP to differentiate from Leios.
- Potential Action Items: Prototype the socket integration; review with Mithril team for compatibility.

- **Related Links**:
  - Mithril Signer Deployment Model: https://mithril.network/doc/manual/operate/run-signer-node#mithril-signer-deployment-model
  - KES-Agent FAQ: https://github.com/input-output-hk/kes-agent/blob/master/doc/faq.markdown#why-not-do-the-signing-on-the-kes-agent-wouldnt-that-be-better-because-it-means-the-key-never-needs-to-leave-the-agent-at-all
  - KES-Agent Control Socket API: https://github.com/input-output-hk/kes-agent/blob/ccd461615b195de95979e7995c51b8102e29c100/kes-agent/src/Cardano/KESAgent/Processes/ControlClient.hs#L280
  - Mithril KesSigner Interface: https://github.com/input-output-hk/mithril/blob/main/mithril-common/src/crypto_helper/cardano/kes/interface.rs#L12
  - Mithril Verification Key with PoP: https://github.com/input-output-hk/mithril/blob/main/mithril-stm/src/bls_multi_signature/verification_key.rs#L178
  - Mithril Single Signature: https://github.com/input-output-hk/mithril/blob/main/mithril-stm/src/single_signature/signature.rs#L74-L75
  - Other Mithril code references: Various links to specific lines in mithril-stm and mithril-common repositories for signatures, PoP, and DST.
  - IETF BLS Signature Draft: https://www.ietf.org/archive/id/draft-irtf-cfrg-bls-signature-05.html#name-proof-of-possession

This PRD will evolve with further discussions and alignments to Cardano's Strategy 2030 (e.g., Pillar 1: Infrastructure & Research Excellence for secure interoperability; Pillar 5: Ecosystem Sustainability).
