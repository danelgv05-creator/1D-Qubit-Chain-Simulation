# Time Evolution of the Transverse Field Ising Model (TFIM)

**Author:** Danel Gallastegi                                                                                                                                                                                    
**Topic:** Non-Equilibrium Quantum Dynamics / Quantum Simulation  
**Tools:** Qiskit, Python, NumPy

![Simulation Results](simulation_plot.png)
*(Figure: Comparison between Exact Diagonalization (Blue) and Quantum Simulation using Trotterization (Red) for N=3 qubits).*

## 1. Project Overview
This project simulates the time evolution of a 1D spin chain governed by the **Transverse Field Ising Model (TFIM)**. The goal is to study the non-equilibrium dynamics of a quantum many-body system following a quantum quench.

The project compares two simulation approaches:
1.  **Classical Exact Diagonalization:** Solving the Schrödinger equation numerically (limited to small $N$).
2.  **Digital Quantum Simulation:** Implementing the **First-Order Trotter-Suzuki decomposition** on a quantum circuit using IBM's Qiskit framework.

## 2. Theoretical Background
The system is described by the Hamiltonian:

$$H = -J \sum_{i=0}^{N-2} Z_i Z_{i+1} - h \sum_{i=0}^{N-1} X_i$$

Where:
* $J$ represents the nearest-neighbor interaction strength.
* $h$ represents the external transverse magnetic field.
* $Z_i, X_i$ are the Pauli operators acting on site $i$.

The time evolution of the state $|\psi(t)\rangle$ is unitary:
$$|\psi(t)\rangle = e^{-iHt} |\psi(0)\rangle$$

## 3. Methodology

### Exact Diagonalization (Benchmark)
For small systems ($N=3$), we construct the full $2^N \times 2^N$ Hamiltonian matrix and compute the matrix exponential $U(t) = e^{-iHt}$ using `scipy.linalg.expm`. This serves as the ground truth.

### Trotterization (Quantum Algorithm)
Since the interaction term ($H_{ZZ}$) and the field term ($H_X$) do not commute, we approximate the evolution operator using Trotterization:

$$e^{-i(H_{ZZ} + H_X)t} \approx \left( e^{-i H_{ZZ} \frac{t}{n}} e^{-i H_X \frac{t}{n}} \right)^n$$

* **Circuit Implementation:** The evolution is mapped to a sequence of $R_x(\theta)$ gates and $R_{zz}(\theta)$ gadgets (implemented via CNOT-$R_z$-CNOT).
* **Dynamic Step Count:** To maintain accuracy over long simulation times ($t=10$), the number of Trotter steps $n$ is scaled dynamically with time ($n \propto t$) to keep the Trotter error bounded.

## 4. Key Results & Observations
* **Short-Time Dynamics:** For $t < 2$, the quantum simulation matches the exact dynamics with high fidelity.
* **Long-Time Dynamics:** Without dynamic step scaling, the Trotter error accumulates ($\epsilon \propto t^2/n$), causing deviations. By implementing a dynamic step count (`steps_per_unit_time = 20`), the simulation recovers the correct quasi-periodic oscillations even at long times.
* **Scalability:** While the classical method hits an exponential memory bottleneck ($2^N$), the Trotterized quantum circuit scales polynomially with $N$, demonstrating the potential of quantum processors for simulating large-scale many-body physics.

## 5. Usage
To run this simulation locally:

```bash
# Clone the repository
git clone [https://github.com/](https://github.com/)[YourUsername]/quantum-dynamics-ising.git

# Install dependencies
pip install qiskit numpy matplotlib scipy

# Run the notebook
jupyter notebook simulation.ipynb
