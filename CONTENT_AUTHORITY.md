# TOS Blockchain Homepage Content Authority

This website explains the TOS blockchain: consensus, security, privacy, execution, contracts, developer tools, token configuration, and node operation. Agentic Internet describes the intended application context. Separate service protocols, model runtimes, edge devices, and application products are outside the primary site narrative.

## Evidence

- Protocol behavior is controlled by the exact in-tree specification and implementation revision.
- Source implementation, local validation, independent reproduction, public-network activation, and production acceptance are distinct claims.
- Active network versions, validator sets, balances, deployment identities, and performance require verification of the selected network; canonical genesis is a template, not proof of current deployment.
- ML-DSA-44 is the consensus signature suite admitted by default. ML-DSA-65 and ML-DSA-87 validator signatures are implemented in source and are admitted only by a governance policy (ConfigParam 49, bits 0, 1 and 2 for ML-DSA-44, ML-DSA-87 and ML-DSA-65) from protocol version 17; each validator descriptor records its suite, so a committee may mix admitted suites; a network at version 16 admits ML-DSA-44 only. Algorithm-tagged credentials and stable validator identity support future cryptographic evolution; another PQ suite requires implementation, validation, and coordinated protocol activation, not a runtime toggle.
- Post-quantum consensus and note authorization do not make pairing-based Groth16 proofs, every wallet, transport, or administrative path post-quantum.
- Shielded-pool activation requires the frozen profile's acceptance gates and verified production ceremony artifacts. Known-seed development keys must not protect real funds.
- A configured target is not a measured performance guarantee. Issuance policy targets are not automatic transitions or supply caps.
- Agent accounts enforce delegated permissions and spending policy. Model output is not account authority or proof of task quality.

## Content baseline

Reviewed on 2026-10-02 against `tosnetwork/tos@d6465d81239524780fc54ff133450c798713834d`. This is the content review input, not a permanent protocol pin. The validator signature suites were rechecked on 2026-12-12 against `tosnetwork/tos@43dfbbea5a7aa0f029038b200105229a964a2c0c`. Material updates must recheck their controlling source and deployment evidence.

English HTML is the default; Chinese, Japanese, and Korean dictionaries must convey the same claims. Navigation, metadata, technical links, and language variants are reviewed together.
