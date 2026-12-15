# Quantum Computing with Qiskit

A structured, hands-on lab series that takes you from single-qubit gates to the algorithms at the heart of quantum computing, including Deutsch–Jozsa, Grover's search, the Quantum Fourier Transform, and Quantum Phase Estimation. Every lab is a self-contained Jupyter notebook that pairs theory with runnable [Qiskit](https://www.ibm.com/quantum/qiskit) code, circuit diagrams, and simulation results.

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Qiskit](https://img.shields.io/badge/Qiskit-1.2.4-6929C4)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626)
![Status](https://img.shields.io/badge/Simulation-Qiskit%20Aer-success)

---

## Table of Contents

- [Overview](#overview)
- [Learning Path](#learning-path)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Topics Covered](#topics-covered)
- [Reference Material](#reference-material)
- [Tech Stack](#tech-stack)
- [Contributing](#contributing)
- [Acknowledgements](#acknowledgements)

---

## Overview

This project is a progressive curriculum in quantum computing. The labs build on one another: early notebooks introduce the programming environment and basic gates, middle notebooks explore entanglement and quantum communication, and later notebooks implement landmark quantum algorithms.

All circuits run on **Qiskit Aer** simulators, so no quantum hardware or cloud account is required.

**Key features**

- Nine sequential labs, each with explanations, code, and visual output
- Multiple simulation modes: statevector, unitary, and shot-based (QASM-style) measurement
- Rich visualizations: circuit diagrams, histograms, Bloch spheres, Q-spheres, and state-city plots
- Reusable helper functions (e.g. run-and-plot, QFT, inverse QFT, QPE)
- Bundled textbooks for deeper theoretical study

## Learning Path

| Lab | Notebook | Topic | What you will learn |
|:---:|----------|-------|---------------------|
| 1 | `Quantum_Gates.ipynb` | Qiskit setup & single-qubit gates | Environment setup, circuits, Pauli gates (X, Y, Z), three simulation methods |
| 2 | `Quantum_Circuits.ipynb` | Building quantum circuits | GHZ states, measuring in different bases, SWAP via CNOT gates |
| 3 | `Entanglement.ipynb` | Entanglement | Creating and analysing Bell states and correlated qubits |
| 4 | `Superdense_Coding.ipynb` | Quantum communication | Sending two classical bits using one qubit and a shared entangled pair |
| 5 | `Deutsch_Algorithm.ipynb` | Deutsch algorithm | A first look at quantum speedup with constant and balanced oracles |
| 6 | `Deutsh-Jozsa_Algorithm.ipynb` | Deutsch–Jozsa algorithm | Generalising to n qubits and distinguishing constant from balanced functions |
| 7 | `Grover_Search_Algorithm.ipynb` | Grover's search | Oracles, amplitude amplification, and quadratic search speedup |
| 8 | `Quantum_Fourier_Transform.ipynb` | Quantum Fourier Transform | The QFT circuit, controlled phase rotations, and the Fourier basis |
| 9 | `Quantum_Phase_Estimation.ipynb` | Quantum Phase Estimation | Inverse QFT and extracting eigenphases of unitary operators |

> **Recommended order:** work through the labs in numerical order. Later labs assume the concepts and helper code from earlier ones.

## Repository Structure

```
Quantum_Computing/
├── Quantum_Gates.ipynb                  # Lab 1
├── Quantum_Circuits.ipynb               # Lab 2
├── Entanglement.ipynb                   # Lab 3
├── Superdense_Coding.ipynb              # Lab 4
├── Deutsch_Algorithm.ipynb              # Lab 5
├── Deutsh-Jozsa_Algorithm.ipynb         # Lab 6
├── Grover_Search_Algorithm.ipynb        # Lab 7
├── Quantum_Fourier_Transform.ipynb      # Lab 8
├── Quantum_Phase_Estimation.ipynb       # Lab 9
├── Chuang-Nielsen-QuantumInformation-Textbook (1).pdf
└── Problems and Solutions in Quantum Computing and Quantum Information
    [Willi-Hans Steeb & Yorick Hardy] (2018).pdf
```

## Getting Started

### Prerequisites

- Python 3.9 or newer
- `pip` (or `conda`)
- Jupyter Notebook, JupyterLab, or VS Code with the Jupyter extension

### Installation

1. **Clone or download** this repository and move into the project folder:

   ```bash
   cd Quantum_Computing
   ```

2. **Create and activate a virtual environment** (recommended):

   ```bash
   python -m venv .venv

   # macOS / Linux
   source .venv/bin/activate

   # Windows
   .venv\Scripts\activate
   ```

3. **Install the dependencies:**

   ```bash
   pip install qiskit==1.2.4 qiskit-aer matplotlib numpy pylatexenc jupyter
   ```

   > The notebooks were developed with **Qiskit 1.2.4**. Newer releases may work but can change APIs and circuit-drawing behaviour. `pylatexenc` is needed for Qiskit's `mpl` circuit drawer.

4. **Verify the installation:**

   ```bash
   python -c "import qiskit; print(qiskit.__version__)"
   ```

## Usage

Launch Jupyter and open the first lab:

```bash
jupyter notebook Quantum_Gates.ipynb
```

Then run the cells from top to bottom. Each notebook is self-contained, so the imports and any helper functions it needs are defined inside it.

A few tips:

- Use **Kernel → Restart & Run All** to reproduce a notebook end to end.
- Where a notebook sets a random seed, results are reproducible; otherwise, shot-based counts will vary slightly between runs.
- Change the oracle, input state, or number of qubits in the exercises and re-run to see how the results respond. Several notebooks invite this directly (for example, marking different states in Grover's oracle).

## Topics Covered

**Foundations**
- Quantum registers, classical registers, and circuit construction
- Pauli gates, Hadamard, and phase gates
- Statevector, unitary, and measurement-based simulation

**Entanglement & Communication**
- Bell and GHZ states
- Basis changes and measurement in the X and Z bases
- Superdense coding

**Quantum Algorithms**
- Deutsch and Deutsch–Jozsa (oracle-based speedup)
- Grover's search with a custom oracle and diffusion operator
- Quantum Fourier Transform (QFT) and its inverse
- Quantum Phase Estimation (QPE)

**Visualization**
- Circuit diagrams, probability histograms
- Bloch spheres, Q-spheres, and density-matrix (state-city) plots

## Reference Material

Two textbooks are included for further reading:

- **Quantum Computation and Quantum Information** — Michael A. Nielsen & Isaac L. Chuang. The standard reference for the field.
- **Problems and Solutions in Quantum Computing and Quantum Information** — Willi-Hans Steeb & Yorick Hardy (2018). Worked problems to practise the concepts from the labs.

> **Note:** These PDFs are copyrighted works by their respective authors and publishers. If you plan to publish this repository publicly, remove them and link to legitimate sources instead.

## Tech Stack

| Tool | Purpose |
|------|---------|
| [Python](https://www.python.org/) | Programming language |
| [Qiskit](https://github.com/Qiskit/qiskit) | Quantum circuit construction and tooling |
| [Qiskit Aer](https://github.com/Qiskit/qiskit-aer) | High-performance quantum simulators |
| [NumPy](https://numpy.org/) | Numerical computation |
| [Matplotlib](https://matplotlib.org/) | Plotting and visualization |
| [Jupyter](https://jupyter.org/) | Interactive notebook environment |

## Contributing

Contributions, corrections, and new labs are welcome.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-lab`)
3. Commit your changes (`git commit -m "Add Lab 10: Shor's algorithm"`)
4. Push to the branch (`git push origin feature/new-lab`)
5. Open a pull request

Please keep notebooks clean (restart and run all before committing) and follow the existing lab format: introduction, setup, step-by-step implementation, and visual results.

## Acknowledgements

- The [Qiskit](https://www.ibm.com/quantum/qiskit) team and community for the open-source framework
- Nielsen & Chuang, and Steeb & Hardy, for the reference texts

## License

Add a license of your choice (for example, MIT) in a `LICENSE` file and reference it here.

---

<p align="center">Happy quantum computing! ⚛️</p>
