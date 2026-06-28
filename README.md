# Quantum Security & Policy Notes

[![Docs Site](https://img.shields.io/badge/Docs%20Site-GitHub%20Pages-orange)](https://itsmevikashkumarsingh.github.io/quantum-security-notes/)

A research-oriented technical knowledge base and emerging policy portal compiling research on quantum computing foundations, communication protocols (QKD), hardware sensors, and regulatory frameworks (BIS/RBI CBDC assessments).

---

## 📁 Repository Structure

```
quantum-security-notes/
├── README.md (GitHub landing page)
└── docs/
    ├── index.html (Docsify portal with LaTeX and Mermaid)
    ├── _sidebar.md (Sidebar navigation)
    ├── README.md (Portal home)
    ├── foundations/
    │   ├── quantum_computing.md (Qubits, Bloch Sphere math)
    │   └── quantum_algorithms.md (Shor's, Grover's, VQE/QAOA)
    ├── networking/
    │   ├── quantum_communication.md (No-Cloning, Teleportation)
    │   ├── quantum_internet.md (Quantum repeaters, routing)
    │   ├── quantum_networking.md (Architectures, hardware)
    │   └── qkd_protocols.md (BB84, E91, decoy states)
    ├── hardware/
    │   └── quantum_sensors.md (SQUIDs, atomic clocks)
    ├── cryptography/
    │   ├── pqc_overview.md (Lattice-based, LWE math)
    │   └── nist_standards.md (FIPS 203/204/205)
    └── policy/
        ├── rbi_bis_guidelines.md (RBI directives & Project Leap)
        ├── cbdc_quantum_threats.md (CBDC ledger vulnerability)
        └── policy_notes.md (Executive checklists and comparisons)
```

---

## 🛠️ Local Execution

To preview the documentation portal locally with fully rendered diagrams and LaTeX equations:

1.  Navigate to the repository:
    ```bash
    cd quantum-security-notes
    ```
2.  Start Python's built-in HTTP server:
    ```bash
    python -m http.server 8004 --directory docs
    ```
3.  Open your browser and navigate to `http://localhost:8004`.
