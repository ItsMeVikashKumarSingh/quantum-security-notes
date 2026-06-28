# Quantum Communication

## 1. Definition
Quantum Communication is the transfer of quantum information (qubits) between physically separated locations, utilizing quantum mechanics to secure or transmit data.

---

## 2. The No-Cloning Theorem

### Definition
It is impossible to create an identical copy of an arbitrary unknown quantum state. This is the fundamental physical principle underlying the security of Quantum Key Distribution (QKD).

### Mathematical Proof
Suppose there exists a unitary operator $U$ capable of copying any quantum state $|\psi\rangle$ onto a target state $|e\rangle$:

$$U |\psi\rangle |e\rangle = |\psi\rangle |\psi\rangle$$

Now suppose we apply this same cloning operator to another state $|\phi\rangle$:

$$U |\phi\rangle |e\rangle = |\phi\rangle |\phi\rangle$$

Taking the inner product of the two equations:

$$\langle \psi | \langle e | U^\dagger U | \phi \rangle | e \rangle = (\langle \psi | \phi \rangle) (\langle \psi | \phi \rangle)$$

Since $U$ is unitary, $U^\dagger U = I$. The left side simplifies:

$$\langle \psi | \phi \rangle \langle e | e \rangle = (\langle \psi | \phi \rangle)^2$$

Since $|e\rangle$ is normalized, $\langle e | e \rangle = 1$, which gives:

$$\langle \psi | \phi \rangle = (\langle \psi | \phi \rangle)^2$$

This equation $x = x^2$ has only two solutions:
1.  $\langle \psi | \phi \rangle = 0$ (the states are orthogonal)
2.  $\langle \psi | \phi \rangle = 1$ (the states are identical)

Therefore, a general cloning operator cannot exist. You can only clone states that are already known to be identical or completely orthogonal.

---

## 3. Quantum Teleportation

### Definition
Quantum Teleportation transmits the state of a qubit (rather than the physical qubit itself) from one location to another using shared entanglement and classical communication.

### Protocol Flow
1.  **Entanglement Sharing:** Alice and Bob share an entangled Bell pair $|\Phi^+\rangle_{AB} = \frac{|00\rangle + |11\rangle}{\sqrt{2}}$.
2.  **Bell State Measurement:** Alice performs a Bell measurement on the qubit to be teleported $|\psi\rangle_C$ and her half of the entangled pair $A$.
3.  **Classical Transmission:** Alice sends the 2-bit classical measurement outcome (00, 01, 10, or 11) to Bob.
4.  **Unitary Correction:** Bob applies classical conditional Pauli operations ($I$, $X$, $Z$, or $ZX$) to his qubit $B$ to recover the exact state $|\psi\rangle$.

```
 Alice (Has |ψ>)                            Bob (Receives |ψ>)
 ┌───────────┐                              ┌────────────────┐
 │  |ψ>   A  │                              │       B        │
 └───┬────┬──┘                              └───────▲────────┘
     │    │                                         │
     ▼    ▼                                         │
  [Bell Measurement]                                │
     │    │                                         │
     │ 2 Classical Bits                             │
     └────┼─────────────────────────────────────────┘
          └──────────► [Apply Pauli Gates] ─────────┘
```

---

## 4. Advantages & Limitations
*   **Security:** Eavesdropping on a quantum channel collapses the wave function, alerting the communicators.
*   **Decoherence:** Photons traveling through fiber optic cables suffer attenuation and phase errors, limiting range without repeaters.

---

## 5. References
*   Wootters, W. K., & Zurek, W. H. (1982). *A single quantum cannot be cloned*. Nature, 299.
*   Bennett, C. H., et al. (1993). *Teleporting an unknown quantum state via dual classical and Einstein-Podolsky-Rosen channels*. Physical Review Letters.
