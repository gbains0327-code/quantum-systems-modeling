# quantum-systems-modeling
Python simulations of open quantum systems, thermal decoherence, and quantum circuits using QuTiP and IBM Qiskit.

# Quantum Systems & Decoherence Modeling

**Author:** Gurmehar Bains  
**Background:** BEng (Hons) Mechanical Engineering, London South Bank University (LSBU)  

### Overview
This repository bridges mechanical engineering fundamentals (system dynamics, differential equations, and thermodynamics) with quantum physics and quantum computing through numerical simulations in **QuTiP** and **IBM Qiskit**.

### Repository Contents

1. **[`01_damped_quantum_oscillator.ipynb`](01_damped_quantum_oscillator.ipynb)**  
   Models an open quantum harmonic oscillator coupled to a finite-temperature bath via the Lindblad master equation (**QuTiP**). Compares energy dissipation and thermal excitation in a cryogenic dilution refrigerator regime ($n_{th} = 0.02$) against elevated thermal noise ($n_{th} = 0.60$).

2. **[`02_bell_state_entanglement_and_noise.ipynb`](02_bell_state_entanglement_and_noise.ipynb)**  
   Constructs a two-qubit entangled Bell state ($|\Phi^+\rangle$) in **IBM Qiskit** and benchmarks ideal noiseless execution against a realistic $T_1/T_2$ thermal relaxation noise model.

### Tools Used
* Python 3, NumPy, Matplotlib
* **QuTiP** (Quantum Toolbox in Python)
* **IBM Qiskit** & Qiskit Aer
