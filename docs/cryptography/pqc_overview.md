# Post-Quantum Cryptography (PQC) Overview

## 1. Definition
Post-Quantum Cryptography (PQC) refers to cryptographic algorithms (usually public-key) designed to be secure against both quantum and classical computers. Unlike QKD, PQC runs on standard classical computers and networks.

---

## 2. Mathematical Families of PQC

### Lattice-Based Cryptography
*   **Mathematical Foundation:** Based on the hardness of high-dimensional geometric lattice problems, such as the **Shortest Vector Problem (SVP)** and the **Learning With Errors (LWE)** problem.
*   **LWE Formulation:** Given a secret vector $\mathbf{s} \in \mathbb{Z}_q^n$, a matrix $\mathbf{A} \in \mathbb{Z}_q^{m \times n}$, and an error vector $\mathbf{e} \in \mathbb{Z}_q^m$, find $\mathbf{s}$ from:
    $$\mathbf{b} = \mathbf{A}\mathbf{s} + \mathbf{e} \pmod q$$
    Without knowing the errors $\mathbf{e}$, finding $\mathbf{s}$ is computationally intractable for both classical and quantum systems.
*   **Standardization:** This is the most popular PQC family and forms the basis of NIST's standardized algorithms (Kyber, Dilithium).

### Code-Based Cryptography
*   **Mathematical Foundation:** Based on the difficulty of decoding a general linear error-correcting code (e.g., McEliece cryptosystem using Goppa codes).
*   **Status:** Extremely secure and long-tested, but suffers from very large public key sizes (often hundreds of kilobytes).

### Hash-Based Signatures
*   **Mathematical Foundation:** Built solely on the security of cryptographic hash functions (e.g., XMSS, LMS, SPHINCS+).
*   **Status:** Minimal security assumptions (does not rely on number theory), but signatures are large and stateful signatures require careful tracking of key usage state.

---

## 3. Advantages & Limitations
*   **Integration:** Can be deployed as standard software libraries within existing TCP/IP and database stacks (as demonstrated in our `pqc_sdk`).
*   **Overhead:** Larger key sizes and signature sizes compared to RSA/ECC, causing packet fragmentation in network handshakes.

---

## 4. References
*   Bernstein, D. J. (2009). *Introduction to Post-Quantum Cryptography*. Springer.
*   Regev, O. (2009). *On lattices, learning with errors, random linear codes, and cryptography*. Journal of the ACM.
