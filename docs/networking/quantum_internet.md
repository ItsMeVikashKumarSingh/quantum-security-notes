# The Quantum Internet

## 1. Definition
The Quantum Internet is a network that connects quantum computers, sensors, and repeaters using quantum channels to exchange quantum states, enabling distributed quantum computing, blind computing, and ultra-secure communications.

---

## 2. Core Components & Working Principles

### Quantum Memory
Unlike classical buffers, quantum memory stores fragile quantum states (qubits) without measuring or collapsing them. This is typically achieved using trapped ions, atomic ensembles, or nitrogen-vacancy (NV) centers in diamond.

### Quantum Repeaters
Because quantum states cannot be copied (No-Cloning Theorem), classical optical amplifiers cannot be used to boost signals. Instead, quantum repeaters extend distance using **Entanglement Swapping**:

```mermaid
graph LR
    subgraph Station A
    QA[Qubit A]
    end
    subgraph Repeater Node
    R1[Qubit R1]
    R2[Qubit R2]
    end
    subgraph Station B
    QB[Qubit B]
    end

    QA -. Entangled .- R1
    R2 -. Entangled .- QB
    R1 -- Bell State Measurement --> R2
    QA === Entangled === QB
```

1.  **Segment Entanglement:** Establish entanglement between Alice (A) and Repeater Qubit 1 (R1), and between Repeater Qubit 2 (R2) and Bob (B).
2.  **Bell Measurement:** Perform a Bell State Measurement on R1 and R2 at the repeater node.
3.  **Entanglement Swapping:** The measurement collapses the states such that Alice (A) and Bob (B) become directly entangled, despite never having physically interacted.

---

## 3. Quantum Routing
Quantum routing protocols direct qubits across a mesh network. Because measurements destroy quantum states, routers must use **non-destructive quantum logic** and path-reservation protocols to configure entanglement paths before transmitting payloads.

---

## 4. Advantages & Limitations
*   **Security:** Enables blind quantum cloud computing (where the cloud provider executes an algorithm without knowing the inputs, outputs, or program logic).
*   **Range Limitations:** Entanglement generation rates decay exponentially with distance in optical fibers.

---

## 5. References
*   Kimble, H. J. (2008). *The quantum internet*. Nature, 453.
*   Briegel, H. J., et al. (1998). *Quantum Repeaters: The Role of Imperfect Local Operations in Quantum Communication*. Physical Review Letters.
