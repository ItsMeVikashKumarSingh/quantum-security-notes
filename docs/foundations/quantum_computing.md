# Quantum Computing Foundations

## 1. Definition
Quantum Computing is a paradigm that leverages the principles of quantum mechanics—such as superposition, entanglement, and interference—to process information in ways that classical computers cannot. 

---

## 2. Working Principle & Mathematical Model

### The Qubit
A classical bit can exist in a state of $0$ or $1$. A quantum bit (qubit) is represented as a state vector in a two-dimensional Hilbert space. The state of a qubit $|\psi\rangle$ is expressed as a linear combination (superposition) of the basis states $|0\rangle$ and $|1\rangle$:

$$|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$$

Where $\alpha, \beta \in \mathbb{C}$ are probability amplitudes, satisfying the normalization condition:

$$|\alpha|^2 + |\beta|^2 = 1$$

When measured in the computational basis, the qubit collapses to state $|0\rangle$ with probability $|\alpha|^2$, or state $|1\rangle$ with probability $|\beta|^2$.

### The Bloch Sphere
The state of a single qubit can be visualized as a point on the surface of a three-dimensional unit sphere, known as the **Bloch Sphere**. By reparameterizing $\alpha$ and $\beta$, we can write:

$$|\psi\rangle = \cos\left(\frac{\theta}{2}\right)|0\rangle + e^{i\phi}\sin\left(\frac{\theta}{2}\right)|1\rangle$$

Where:
*   $\theta \in [0, \pi]$ represents the polar angle.
*   $\phi \in [0, 2\pi]$ represents the azimuthal phase angle.

```
            +z (|0>)
              |   .  (|ψ>)
              |  /
              | / \ theta
              |/   \
  -y ---------+--------- +y
             /|
            / |
           /  |
        +x    -z (|1>)
```

---

## 3. Superposition and Entanglement
*   **Superposition:** Allows quantum registers to evaluate multiple computation states simultaneously. An $n$-qubit register can represent $2^n$ states in superposition:
    $$|\Psi\rangle = \sum_{x=0}^{2^n-1} c_x |x\rangle$$
*   **Entanglement:** A uniquely quantum correlation where the state of multiple qubits cannot be factored into product states of individual qubits. The canonical entangled state is the Bell state $|\Phi^+\rangle$:
    $$|\Phi^+\rangle = \frac{|00\rangle + |11\rangle}{\sqrt{2}}$$
    Measuring the first qubit immediately determines the state of the second qubit, regardless of distance.

---

## 4. Advantages
*   **Exponential Parallelism:** Processes $2^n$ state spaces simultaneously with $n$ physical qubits.
*   **Efficient Simulation:** Models quantum chemical reactions and molecular bonds that classical computers find intractable.

---

## 5. Limitations
*   **Quantum Decoherence:** Environmental noise causes quantum states to decay into classical states.
*   **High Error Rates:** Gates require physical error correction (needing thousands of physical qubits to represent one logical qubit).

---

## 6. Real-World Applications in Banking
*   **Stochastic Pricing:** Optimizing path-dependent Monte Carlo pricing of derivatives.
*   **Credit Portfolio Scoring:** Rapid combinatorial search for multi-asset risk optimization.

---

## 7. References
*   Nielsen, M. A., & Chuang, I. L. (2010). *Quantum Computation and Quantum Information*. Cambridge University Press.
*   Preskill, J. (2018). *Quantum Computing in the NISQ era and beyond*. Quantum, 2, 79.
