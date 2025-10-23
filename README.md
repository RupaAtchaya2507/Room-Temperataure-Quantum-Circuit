# 🧠 Room-Temperature Quantum Computer Simulation Using the Deutsch–Jozsa Algorithm

## ⚙️ Objectives
- To simulate the working of a room-temperature quantum computer.  
- To implement the Deutsch–Jozsa algorithm using Qiskit’s modern API (`Sampler` from `qiskit_aer.primitives`).  
- To compare the results of constant and balanced oracle functions.  
- To visualize the quantum circuits and probability distributions that reflect the algorithm’s outcome.  

---

## 🔬 Theoretical Background
In the **Deutsch–Jozsa problem**, we are given a function  
\( f(x): \{0,1\}^n \rightarrow \{0,1\} \)  
which is guaranteed to be either:

- **Constant:** the same output for all inputs, or  
- **Balanced:** outputs 0 for exactly half of the inputs and 1 for the other half.  

The task is to determine the nature of \( f(x) \).  
Classically, this would require checking multiple inputs — potentially up to \( 2^{n-1} + 1 \).  

However, **quantum mechanics** allows the use of **superposition** and **interference**, so that the Deutsch–Jozsa algorithm can solve this with just **one oracle evaluation**.

This simulation recreates the process using:
- **Hadamard gates (H)** to create and collapse superposition states.  
- **CNOT gates (CX)** to define a balanced oracle.  
- **Measurement operations** to reveal the nature of the oracle function.  

---

## 🧩 Implementation Details

### Quantum Circuit Setup
A 3-qubit circuit is created — two input qubits and one ancilla qubit initialized to \(|1⟩\).  

### Superposition Creation
Hadamard gates are applied to all qubits to generate uniform superposition.  

### Oracle Definition
- **Constant Oracle:** No operation on the ancilla qubit (function always returns the same output).  
- **Balanced Oracle:** Applies controlled-NOT gates based on input qubits (output flips depending on input).  

### Interference and Measurement
Another layer of Hadamard gates is applied on input qubits, followed by measurement.  
The output determines whether the function is constant or balanced.  

### Simulation & Visualization
The circuit is executed using **Qiskit Aer’s Sampler backend** with 1024 shots.  
The results are visualized as **bar charts** comparing constant vs balanced oracles.  

---

## 📊 Results and Interpretation

| Oracle Type | Measurement Output | Interpretation |
|--------------|--------------------|----------------|
| Constant | `00` | Function is constant |
| Balanced | `01`, `10`, or `11` | Function is balanced |

- The **constant oracle** collapses all probability to the \(|00⟩\) state.  
- The **balanced oracle** produces non-zero probabilities for states with 1s, indicating a balanced function.  

These results align with the **quantum theoretical prediction** and show the **computational advantage** of quantum algorithms.  

---

## 🧰 Tools and Technologies
- **Qiskit** (Quantum circuit creation and simulation)  
- **Qiskit Aer Sampler API** (backend for sampling quasi-distributions)  
- **NumPy** (probability distribution handling)  
- **Matplotlib** (visualization of results and circuits)  
- **Python 3.x**  

---

## 🚀 How to Run the Simulation

### 1. Install dependencies
```bash
pip install qiskit matplotlib
