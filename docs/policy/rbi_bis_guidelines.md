# RBI & BIS Regulatory Guidelines

Central banks and international regulatory bodies are actively establishing frameworks to guide financial institutions through the quantum transition. This document outlines key guidance from the **Reserve Bank of India (RBI)** and the **Bank for International Settlements (BIS)**.

---

## 1. Reserve Bank of India (RBI) Guidance

The RBI recognizes quantum computing as a dual-impact technology: an opportunity for advanced financial simulation and a significant risk to banking cybersecurity.

### Core Security Directives
*   **Infrastructure Audit Mandates:** Financial entities must catalog active cryptographic assets, with specific focus on HSMs (Hardware Security Modules), TLS endpoints, and databases.
*   **Transition to Crypto-Agility:** Financial systems must be designed to support the swap of cryptographic primitives without requiring core logic redesigns.
*   **QKD Pilot Implementations:** Encourages the exploration of Quantum Key Distribution (QKD) to secure metropolitan-area communication channels connecting bank data centers.

---

## 2. Bank for International Settlements (BIS) - Project Leap

The BIS Innovation Hub, in collaboration with central banks, launched **Project Leap** to test PQC integration on financial transaction systems (specifically interbank wire settlements).

```
                      Project Leap Phase Blueprint
 ┌──────────────────────┐      ┌────────────────────────┐      ┌─────────────────────┐
 │  Phase 1: Inventory  ├─────►│ Phase 2: Hybrid Tunnel ├─────►│ Phase 3: Pure PQC   │
 │ Catalog Legacy APIs  │      │ Deploy ECDH + ML-KEM   │      │ Deprecate Classical │
 └──────────────────────┘      └────────────────────────┘      └─────────────────────┘
```

### Key Findings & Best Practices
1.  **Hybrid Encryption is Mandatory:** During the transition, tunnels must operate in hybrid mode (e.g., combining classical Curve25519 with post-quantum ML-KEM). This mitigates risks in the event that new vulnerabilities are discovered in early lattice algorithms.
2.  **Hardware Lifecycle Preparation:** Legacy HSMs cannot support the larger key sizes and computation overhead of lattice-based schemes. Hardware procurement cycles must immediately prioritize PQC-compatible upgrades.
3.  **Data Priority Categorization:** Focus first on data with a confidentiality shelf-life exceeding 10 years to prevent "Harvest Now, Decrypt Later" exploits.

---

## 3. Comparative Regulatory Recommendations

| Regulatory Body | Key Focus Area | Mandatory Action | Preferred Algorithm | Recommended Timeline |
| :--- | :--- | :--- | :--- | :--- |
| **RBI** | Cybersecurity & QKD | Cryptographic asset inventory | NIST FIPS Standardized (ML-KEM/ML-DSA) | 2026-2028 |
| **BIS** | Interbank Tunnels | Hybrid mode key exchange | ECDH + ML-KEM-768 | Staged pilots active |
| **NIST / NSA** | Commercial Security | Software update agility | ML-KEM, ML-DSA | Transition by 2030 |

---

## 4. References
*   Bank for International Settlements (2023). *Project Leap: Preparing financial systems for the quantum threat*. BIS Innovation Hub Report.
*   Reserve Bank of India (2022). *Cyber Security Framework for Banks*. RBI Circulars.
