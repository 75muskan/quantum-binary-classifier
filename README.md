# quantum-binary-classifier
# ⚛️ Quantum Binary Classifier using PennyLane

A hybrid Quantum-Classical Machine Learning project implementing a **Variational Quantum Classifier (VQC)** to classify non-linear two-dimensional data (`make_moons` dataset) using **PennyLane** and **Python**.

---

## 📌 Project Overview
Classical linear classifiers struggle to separate non-linear patterns without complex feature transformations. This project demonstrates how a **2-Qubit Parameterized Quantum Circuit (PQC)** can learn non-linear decision boundaries by encoding classical data into quantum states and optimizing circuit parameters via gradient descent.

---

## 🧠 Quantum Architecture & Workflow

1. **Data Preprocessing:**
   - Generated a synthetic non-linear dataset (`make_moons`, 100 samples, noise = `0.1`).
   - Normalized features using `StandardScaler` to map inputs appropriately for quantum rotation gates.
   - Converted class labels from `{0, 1}` to `{-1, +1}` to align with the expectation values of the `PauliZ` observable.

2. **Quantum Circuit (`QNode`):**
   - **Quantum Simulator:** `default.qubit` configured with **2 wires (qubits)**.
   - **Data Encoding:** `qml.AngleEmbedding` maps classical 2D feature vectors into quantum rotation angles.
   - **Variational Ansatz:** 3 layers of `qml.BasicEntanglerLayers` apply parameterized single-qubit rotations (`RX`) and entangling `CNOT` gates.
   - **Measurement:** `qml.expval(qml.PauliZ(0))` extracts continuous predictions in the range `[-1, 1]`.

3. **Classical Optimization:**
   - **Loss Function:** Mean Squared Error (MSE).
   - **Optimizer:** `qml.GradientDescentOptimizer` (`stepsize = 0.1`) trained over **40 epochs**.

---

## 🛠️ Tech Stack
- **Quantum Framework:** PennyLane
- **Scientific Computing & ML:** NumPy, Scikit-Learn
- **Visualization:** Matplotlib
- **Environment:** Google Colab / Jupyter Notebook

---

## 📊 Results
- Successfully minimized training loss over 40 epochs using parameter-shift gradient descent.
- Achieved strong classification accuracy on non-linear decision boundaries using only **2 qubits** and **3 variational layers**.
- Visualized the convergence curve (`Training Loss vs. Epochs`) to verify model learning.

---

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com
   cd quantum-binary-classifier
   ```
2. Install the required dependencies:
   ```bash
   pip install pennylane scikit-learn matplotlib
   ```
3. Open `Quantum_Binary_Classifier.ipynb` in Jupyter Notebook or Google Colab and run all cells.

---

## 🔮 Future Improvements
- Compare quantum model performance directly against classical baselines (Logistic Regression & Multi-Layer Perceptron).
- Experiment with different encoding strategies (`AmplitudeEmbedding`) and ansätze (`StronglyEntanglingLayers`).
- Scale the architecture to real-world FinTech fraud detection datasets.

---

### 👩‍💻 Author
**Muskan Verma**  
B.Tech AI & ML Student | Aspiring Quantum Machine Learning Researcher  
[GitHub Profile](https://github.com/75muskan)
