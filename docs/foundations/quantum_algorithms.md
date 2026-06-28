# Quantum Algorithms

## 1. Definition
Quantum algorithms are step-by-step procedures designed to run on quantum computers, using quantum mechanical properties like superposition and interference to solve mathematical problems faster than classical algorithms.

---

## 2. Shor's Factoring Algorithm

### Definition & Threat
Shor's algorithm finds the prime factors of an integer $N$ in polynomial time $O((\log N)^3)$, compared to the best classical algorithm (General Number Field Sieve) which runs in sub-exponential time.

### Working Principle
Factorization is reduced to finding the period (order) $r$ of a function $f(x) = a^x \pmod N$:
1.  **State Preparation:** Create a superposition of inputs in the first register:
    $$\frac{1}{\sqrt{Q}} \sum_{x=0}^{Q-1} |x\rangle |0\rangle$$
2.  **Modular Exponentiation:** Compute $a^x \pmod N$ in the second register:
    $$\frac{1}{\sqrt{Q}} \sum_{x=0}^{Q-1} |x\rangle |a^x \pmod N\rangle$$
3.  **Quantum Fourier Transform (QFT):** Apply the QFT to the first register. The QFT maps the periodic state to peaks corresponding to multiples of $1/r$:
    $$\text{QFT}|x\rangle = \frac{1}{\sqrt{N}} \sum_{y=0}^{N-1} e^{2\pi i x y / N} |y\rangle$$
4.  **Measurement:** Measure the register, extract $r$ using continued fractions, and compute the factors using the greatest common divisor $\gcd(a^{r/2} \pm 1, N)$.

---

## 3. Grover's Search Algorithm

### Definition
Grover's algorithm searches an unstructured database of $N$ items in $O(\sqrt{N})$ steps, providing a quadratic speedup over classical linear search ($O(N)$).

### Working Principle (Amplitude Amplification)
```
     Oracle (Flip Target)        Diffusion (Reflect about Mean)
     ┌──────────────────┐             ┌─────────────────────┐
───► │  |ψ> --> -|w>    ├───────────► │  2|s><s| - I        │ ───►
     └──────────────────┘             └─────────────────────┘
```

1.  **Initialize Superposition:** Start in the uniform superposition $|s\rangle$:
    $$|s\rangle = \frac{1}{\sqrt{N}} \sum_{x=0}^{N-1} |x\rangle$$
2.  **Apply Oracle ($U_w$):** Flip the sign of the target marked state $|w\rangle$:
    $$U_w |x\rangle = \begin{cases} -|x\rangle & \text{if } x = w \\ |x\rangle & \text{if } x \neq w \end{cases}$$
3.  **Apply Diffusion Operator ($U_s$):** Reflect the amplitudes about the average (mean) amplitude:
    $$U_s = 2|s\rangle\langle s| - I$$
4.  **Iteration:** Repeat steps 2 and 3 approximately $R \approx \frac{\pi}{4}\sqrt{N}$ times before measuring.

---

## 4. Variational Solvers (VQE & QAOA)

### Variational Quantum Eigensolver (VQE)
VQE is a hybrid quantum-classical algorithm designed to find the ground state energy of a Hamiltonian $H$.
*   **Mathematical Base:** Uses the variational principle:
    $$\langle H \rangle_\theta = \frac{\langle \psi(\theta) | H | \psi(\theta) \rangle}{\langle \psi(\theta) | \psi(\theta) \rangle} \ge E_0$$
*   **Execution Loop:**
    1.  A quantum simulator evaluates the expectation value $\langle H \rangle_\theta$ for a parameterized state (ansatz) $|\psi(\theta)\rangle$.
    2.  A classical optimizer (e.g., COBYLA, SPSA) updates the parameters $\theta$ to minimize this value.

### Quantum Approximate Optimization Algorithm (QAOA)
A specific subclass of VQE designed for combinatorial optimization problems. It applies alternating layers of problem Hamiltonians ($H_C$) and mixing Hamiltonians ($H_M$):
$$|\gamma, \beta\rangle = e^{-i \beta_p H_M} e^{-i \gamma_p H_C} \dots e^{-i \beta_1 H_M} e^{-i \gamma_1 H_C} |s\rangle$$

---

## 5. Advantages & Limitations
*   **Shor's:** Breaks RSA/ECC. However, it requires millions of physical qubits with high gate fidelities (exceeding current NISQ capabilities).
*   **VQE/QAOA:** Runs on modern noisy NISQ hardware, but is susceptible to **Barren Plateaus** (where optimization gradients vanish exponentially as qubit size increases).

---

## 6. References
*   Shor, P. W. (1994). *Algorithms for quantum computation: discrete logarithms and factoring*. IEEE.
*   Grover, L. K. (1996). *A fast quantum mechanical algorithm for database search*. ACM.
