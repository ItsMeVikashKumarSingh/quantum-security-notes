# NIST Post-Quantum Standards

In August 2024, the National Institute of Standards and Technology (NIST) released its first finalized Federal Information Processing Standards (FIPS) for post-quantum cryptography.

---

## 1. The Finalized Standards

| FIPS Standard | Algorithm Name | Legacy Family | Primary Use Case | Key Size / Signature |
| :--- | :--- | :--- | :--- | :--- |
| **FIPS 203** | **ML-KEM** (Kyber) | Module-LWE Lattice | Key Encapsulation (TLS/SSH tunnels) | 1,184 Bytes (ML-KEM-768 Pub) |
| **FIPS 204** | **ML-DSA** (Dilithium) | Module-SIS/LWE Lattice | Digital Signatures (Certificates/Transactions)| 3,300 Bytes (ML-DSA-65 Signature) |
| **FIPS 205** | **SLH-DSA** (SPHINCS+) | Stateless Hash-Based | Backup Digital Signatures | 7,856 Bytes (SLH-DSA-128s Sig) |

---

## 2. ML-KEM (FIPS 203)
*   **Purpose:** Secure key exchange.
*   **Parameter Sets:**
    *   `ML-KEM-512` (AES-128 security target)
    *   `ML-KEM-768` (AES-192 security target; recommended baseline)
    *   `ML-KEM-1024` (AES-256 security target)
*   **Security Properties:** Protects session handshakes against passive decryption attacks by a quantum computer.

---

## 3. ML-DSA (FIPS 204)
*   **Purpose:** Payload authentication and identity verification.
*   **Parameter Sets:**
    *   `ML-DSA-44` (equivalent to AES-128 security)
    *   `ML-DSA-65` (equivalent to AES-192 security; recommended baseline)
    *   `ML-DSA-85` (equivalent to AES-256 security)
*   **Security Properties:** Prevents forging signatures on transaction requests and software packages.

---

## 4. SLH-DSA (FIPS 205)
*   **Purpose:** Long-term signature validation (e.g., document archival).
*   **Parameter Sets:** SPHINCS+ uses combinations of WOTS+ and SPHINCS structures.
*   **Security Properties:** Relies entirely on the properties of symmetric hash functions (e.g., SHA-256, SHAKE256), making it a robust backup if mathematical lattice assumptions are broken.

---

## 5. References
*   NIST FIPS 203 (2024). *Module-Lattice-Based Key Encapsulation Mechanism Standard*.
*   NIST FIPS 204 (2024). *Module-Lattice-Based Digital Signature Standard*.
*   NIST FIPS 205 (2024). *Stateless Hash-Based Digital Signature Standard*.
