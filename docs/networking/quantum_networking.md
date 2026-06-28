# Quantum Networking Architecture

## 1. Definition
Quantum Networking refers to the physical infrastructure, topologies, and link-layer control systems used to distribute entanglement and exchange qubits between nodes in a localized or wide-area network.

---

## 2. Network Architectures & Topologies

```
     Point-to-Point                    Active Star Network
 ┌──────┐      ┌──────┐             ┌──────┐          ┌──────┐
 │Node A├──────┤Node B│             │Node A│          │Node B│
 └──────┘      └──────┘             └───┬──┘          └───┬──┘
                                        │   ┌────────┐    │
                                        └──►│ Switch │◄───┘
                                            └────────┘
```

### Point-to-Point Topology
Direct physical fiber connections linking two nodes. Standard for localized QKD networks.

### Active Star Network
Uses a centralized quantum switch or entangled photon source to distribute entangled states to multiple end-nodes on demand.

---

## 3. Physical Hardware Interfaces
*   **Single-Photon Sources:** Lasers attenuated to emit exactly one photon per pulse, or heralded parametric down-conversion (SPDC) crystals.
*   **Quantum Switches:** Electro-optic switches that route single photons to different output channels without measuring their polarization or phase states.
*   **Superconducting Nanowire Single-Photon Detectors (SNSPDs):** Devices cooled to near absolute zero (< 2K) that transition out of the superconducting state when hit by a single photon, creating an electrical pulse.

---

## 4. Advantages & Limitations
*   **Deterministic Security:** Network breaches can be detected at the physical layer before any payload data is read.
*   **Timing Synchronization:** Distributing entangled photons requires sub-nanosecond synchronization clocks between all nodes to correctly identify correlated photon arrival times.

---

## 5. References
*   Gisin, N., & Thew, R. (2007). *Quantum communication*. Nature Photonics.
*   Castelletto, S., & Fan, J. (2008). *Single-photon sources and detectors*. Journal of Physics B.
