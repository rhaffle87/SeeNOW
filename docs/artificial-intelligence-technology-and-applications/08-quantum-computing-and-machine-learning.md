# Chapter 08: Quantum Computing and Machine Learning

- **Program:** Seeds for the Future / Huawei Talent Official Course
- **Kursus:** Artificial Intelligence Technology and Applications
- **Jumlah Sub-Modul:** 1

---

## Isi Materi & Narasi Pembelajaran

### Modul: 8. Quantum Computing and Machine Learning

#### Course Contents
1. Introduction to Quantum Computing
2. Basic Concepts of Quantum Computing (Qubit, Quantum State, Quantum Gate, Quantum Circuit, Quantum Algorithms)
3. Quantum Machine Learning (QML)
4. Quantum Computing Software

---

#### 1. Classical Physics vs. Quantum Physics

| Property | Classical Physics | Quantum Physics |
|---|---|---|
| **Energy** | Continuous; the system energy can take any arbitrary value. | Quantized; system energy takes discrete values (e.g., harmonic oscillator levels $(n + \frac{1}{2})\hbar\omega$). |
| **State of Motion** | Position and momentum can be determined and predicted simultaneously with certainty. | Governed by Heisenberg's **Uncertainty Principle**; position and momentum cannot both be known with exact precision simultaneously (minimum zero-point energy $\frac{1}{2}\hbar\omega$). |
| **Particle Property** | Microparticles behave strictly as discrete particles. | **Wave-particle duality**: particles exhibit wave superposition and collapse upon measurement. |

---

#### 2. Evolution & Application Scenarios of Quantum Computing
- **Key Milestones:** Quantum mechanics foundations (1935 EPR paradox) $\to$ Feynman's quantum simulation proposal (1980s) $\to$ Shor's factoring algorithm & Grover's search algorithm (1990s) $\to$ Commercial quantum annealers (D-Wave) and NISQ-era superconducting/photonic processors (IBM, Google 53/72-qubit processors, quantum supremacy demonstrations).
- **High-Impact Application Domains:**
  - **Material Simulation & Drug Discovery:** Simulating molecular energy potential surfaces and biological macromolecules with exponential speedup over classical computers.
  - **Cryptography & Security:** Shor's algorithm factors large integers in polynomial time (threatening RSA), while quantum key distribution offers information-theoretic security.
  - **Logistics & Transportation:** **Quantum Approximate Optimization Algorithm (QAOA)** solves combinatorial routing/scheduling problems efficiently.
  - **Fintech & AI:** Quantum optimization accelerates search in exponential parameter spaces using **quantum-classical hybrid architectures** suitable for the **NISQ (Noisy Intermediate-Scale Quantum)** era.

---

#### 3. Basic Concepts of Quantum Computing
- **Qubit (Quantum Bit):** Unlike a classical bit ($0$ or $1$), a qubit exists in a coherent **superposition** of basis states $|0\rangle$ and $|1\rangle$:
  $$|\psi\rangle = \alpha|0\rangle + \beta|1\rangle, \quad |\alpha|^2 + |\beta|^2 = 1$$
  where $|\alpha|^2$ and $|\beta|^2$ are the probabilities of measuring $0$ or $1$.
- **Quantum Entanglement:** Multi-qubit states that cannot be factored into independent single-qubit states; measuring one entangled qubit instantaneously determines the state of its partner.
- **Quantum Gates & Circuits:** Unitary reversible linear transformations acting on qubits:
  - Single-qubit gates: **Pauli-X** (quantum NOT), **Pauli-Y, Pauli-Z**, **Hadamard ($H$)** (creates equal superposition), rotation gates ($R_x, R_y, R_z$).
  - Multi-qubit gates: **CNOT (Controlled-NOT)** for creating entanglement.
- **Quantum Algorithms:**
  - **General-Purpose Algorithms:** Shor's Algorithm (factoring), Grover's Algorithm ($O(\sqrt{N})$ unstructured search).
  - **Variational Quantum Algorithms (VQA):** Hybrid algorithms (**VQE**, **QAOA**) that combine parameterized quantum circuits (ansatz) with classical optimizers for NISQ hardware.

---

#### 4. Quantum Machine Learning (QML) & Software
- **Quantum Machine Learning (QML):** Integrates quantum computing with classical ML by encoding classical data into quantum states (**Quantum Feature Maps**), executing **Parameterized Quantum Circuits (PQC / Quantum Neural Networks)**, and optimizing circuit parameters via classical gradient descent (**Parameter-Shift Rule**).
- **Quantum Computing Software Frameworks:**
  - **MindQuantum** (Huawei's open-source quantum computing framework integrated with **MindSpore** for hybrid quantum-classical neural networks and VQA research).
  - Other ecosystem frameworks include Qiskit, Cirq, and PennyLane.
