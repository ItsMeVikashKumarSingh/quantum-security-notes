# CBDC Quantum Threat Analysis

Central Bank Digital Currencies (CBDCs) represent the next generation of sovereign money. Because CBDCs rely heavily on public-key cryptography to secure transactions, their architectures are highly exposed to quantum computing threats.

---

## 1. CBDC Architecture Models & Vulnerability

We evaluate quantum exposure across the two primary CBDC design models:

```
  Account-Based CBDC                             Token-Based CBDC
 ┌──────────────────────┐                       ┌──────────────────────┐
 │   Central Database   │                       │ Distributed Ledger   │
 │ (Symmetric Auth/TLS) │                       │ (Digital Signatures) │
 └──────────▲───────────┘                       └──────────▲───────────┘
            │                                              │
    [Quantum Exposure:                      [Quantum Exposure:
   TLS Session Decryption]                 Signature Forgery / Key Theft]
```

### Account-Based CBDC
*   **Structure:** Users hold accounts directly with the central bank or intermediary commercial banks. Transactions are verified by authenticating user identities.
*   **Quantum Vulnerability:** Low immediate risk to the core database ledger, which is secured by symmetric encryption (AES-256 remains quantum-resistant). High risk to the network transmission layer (TLS) connecting users to the database.

### Token-Based CBDC
*   **Structure:** Bearer instruments where users store digital tokens in local wallets. Transactions are validated by verifying digital signatures (similar to cryptocurrencies).
*   **Quantum Vulnerability:** Extremely high. If a user's wallet address (derived from a public key) is exposed on a ledger, a quantum computer running Shor's algorithm can derive the corresponding private key, allowing them to forge signatures, steal tokens, and execute double-spending attacks.

---

## 2. Specific Attack Scenarios

### Harvest Now, Decrypt Later (HNDL)
Adversaries record TLS handshakes of CBDC transaction channels today. Once a quantum computer is available, they decrypt the sessions to extract transaction histories, account balances, and API access tokens.

### Key Derivation Attack
In token-based CBDCs using ECDSA, the public key is exposed during transaction broadcasts. A quantum computer can solve the Elliptic Curve Discrete Logarithm Problem (ECDLP) to calculate the private key before the transaction is finalized, intercepting and rerouting the funds.

---

## 3. Recommended Security Mitigations
*   **Deploy Hybrid Key Exchanges:** Upgrade CBDC wallet API communication tunnels to use ECDH + ML-KEM-768 hybrid keys.
*   **Upgrade to ML-DSA:** Replace ECDSA signature algorithms in token-based CBDC ledger nodes with ML-DSA-65 to ensure that token transfers cannot be forged.

---

## 4. References
*   Bank for International Settlements (2022). *Options for access and intermediation in Central Bank Digital Currency*.
*   National Institute of Standards and Technology (2023). *Security of Token-Based Financial Transaction Ledgers*.
