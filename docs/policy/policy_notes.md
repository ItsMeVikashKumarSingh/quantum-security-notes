# Executive Policy & Migration Notes

This document provides executive-level summaries, technology comparisons, and implementation checklists to guide the transition of financial infrastructure to post-quantum standards.

---

## 1. Executive Summary: The Quantum Threat to Finance
The financial sector relies on public-key cryptography (RSA, ECDSA, ECDH) to secure digital transactions, protect communications, and authenticate identities. Shor's algorithm running on a cryptanalytically relevant quantum computer (CRQC) will break these mathematical systems, leading to:
*   Total loss of confidentiality for recorded interbank traffic.
*   Forged signatures on payment clearances and wire transfers.
*   Systemic instability across digital currencies and centralized ledgers.

Organizations must transition immediately to a **dual-cryptography hybrid state** to secure operations against Harvest Now, Decrypt Later (HNDL) attacks.

---

## 2. Technology Comparison: QKD vs. PQC

When hardening communication channels, organizations must choose between physical and mathematical security models:

| Dimension | Quantum Key Distribution (QKD) | Post-Quantum Cryptography (PQC) |
| :--- | :--- | :--- |
| **Security Foundation** | Physical laws of quantum mechanics (No-Cloning) | Mathematical hardness of lattice problems (LWE) |
| **Hardware Required** | Specialized quantum hardware (lasers, SNSPDs, fibers) | Standard classical computers and network cards |
| **Implementation Complexity**| High (requires new physical fiber infrastructure) | Low (deployed via software library updates) |
| **Transmission Range** | Limited ($\approx 100\text{ km}$ without repeaters) | Unlimited (runs over standard IP routing) |
| **Cost** | High capital expenditure | Low (software integration costs) |
| **Deployment Recommendation** | High-security backbones connecting local data centers | Universal software stack (web APIs, mobile apps) |

---

## 3. Staged Transition Checklist

Financial institutions should execute the transition using the following checklist:

### Phase 1: Cryptographic Discovery
*   `[ ]` Catalog all active encryption, hashing, and digital signature algorithms.
*   `[ ]` Identify all hardware modules (HSMs) running legacy RSA/ECC keys.
*   `[ ]` Map data assets with a confidentiality lifespan exceeding 10 years.

### Phase 2: Staged Staging Builds
*   `[ ]` Integrate hybrid key exchanges (ECDH + ML-KEM) on internal staging APIs.
*   `[ ]` Deploy dual signature schemas (ECDSA + ML-DSA) on testing ledgers.
*   `[ ]` Test network packet sizes to identify fragmentation issues.

### Phase 3: Production Migration
*   `[ ]` Swap TLS tunnels connecting critical nodes to hybrid mode.
*   `[ ]` Upgrade database column encryptions using derived hybrid keys.
*   `[ ]` Deprecate legacy short-key certificates (e.g., RSA-1024, SHA-1).
