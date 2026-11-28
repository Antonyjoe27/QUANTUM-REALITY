# QUANTUM REALITY
### *Decoherence Study of a Quantum Walk*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python: 3.11](https://img.shields.io/badge/python-3.11-blue.svg)](https://www.python.org/)
[![React: 18](https://img.shields.io/badge/react-18.x-61dafb.svg)](https://reactjs.org/)
[![Qiskit: 2.x](https://img.shields.io/badge/qiskit-2.x-6929C4.svg)](https://qiskit.org/)

**QUANTUM REALITY** is an interactive 3D simulation workbench and scientific instrument exploring the quantum-to-classical transition. By introducing phase damping (dephasing) noise to the coin operation of a discrete-time quantum walk (DTQW) on a 1D line, this project demonstrates and quantifies how the probability distribution evolves from quantum ballistic spreading (two peaks) to classical Gaussian diffusion.

---

## 🔬 Scientific Model & Mathematics

### 1. Quantum Walk Model
A discrete-time quantum walk (DTQW) on a one-dimensional integer lattice where the coin state space is spanned by $\{|0\rangle, |1\rangle\}$.

- **Hadamard Coin Operation**:
```text
          1   [ 1   1 ]
H_coin = ---  [       ]
         √2   [ 1  -1 ]
```

- **Conditional Shift Operator**:
```text
S = ∑_x ( |x+1⟩⟨x| ⊗ |0⟩⟨0| + |x-1⟩⟨x| ⊗ |1⟩⟨1| )
```

---

### 2. Decoherence & Noise Channel
After each coin operation, phase damping (dephasing noise) with strength **γ ∈ [0, 1]** is applied to the coin qubit:

```text
E(ρ) = (1 - γ) ρ + γ (Z ρ Z)
```
- **γ = 0.0**: Pure coherent quantum walk (zero noise).
- **γ = 1.0**: Complete dephasing at every step (classical random walk limit).

---

### 3. Statistical Quantities & Analysis

| Quantity | Formula | Physical Meaning |
| :--- | :--- | :--- |
| **Position Probability** | `P(x, t) = Tr( |x⟩⟨x| · ρ(t) )` | Probability of finding the walker at site `x` at timestep `t` |
| **Mean Position** | `μ(t) = ∑ x · P(x, t)` | Center of mass of the probability wavepacket |
| **Standard Deviation** | `σ(t) = √[ ∑ (x - μ(t))² · P(x, t) ]` | Spatial spread and dispersion of the walk |
| **Classical Reference** | `σ_classical(t) = √t` | Baseline standard deviation for an unbiased classical random walk |

---

### 4. Diffusion Regimes

- **Coherent Quantum Regime (γ = 0)**:
  - Spreading: **Ballistic** (`σ(t) ∝ t`)
  - Shape: Characteristic **two-peaked wavefront** spreading rapidly away from origin.
- **Decohered Classical Regime (γ → 1)**:
  - Spreading: **Diffusive** (`σ(t) ∝ √t`)
  - Shape: Symmetrical **Gaussian bell curve** centered around origin.

---

## 🎨 Design System

Styled according to the **Obsidian & Champagne Gold** aesthetic:

| Token | Hex Code | Purpose |
| :--- | :--- | :--- |
| **Obsidian** | `#101112` | Canvas and background |
| **Deep Graphite** | `#1B1A18` | Container panels |
| **Graphite Panels** | `#272625` | Card backgrounds and borders |
| **Champagne Gold** | `#C6A66B` | Primary metrics and wave height accents |
| **Highlight Gold** | `#D9BD87` | Active controls and focal highlights |
| **Warm Ivory** | `#F0E9DB` | Primary text and labels |
| **Secondary Text** | `#A9A196` | Subtitles and axis descriptions |

---

## 🏗️ Architecture & Tech Stack

```text
QUANTUM-REALITY/
├── backend/
│   ├── app/
│   │   ├── quantum_walk/        # Qiskit simulation engines & analytical models
│   │   │   ├── dephasing_engine.py
│   │   │   ├── simulator.py
│   │   │   └── analytical.py
│   │   ├── api/                 # FastAPI routes & endpoints
│   │   └── main.py
│   ├── tests/                   # Pytest suite for quantum numerics & APIs
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/          # 3D canvas, scientific SVG charts, timeline scrubbers
│   │   ├── services/            # API client
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── package.json
│   └── vite.config.ts
└── README.md
```

- **Frontend**: React 18, TypeScript, Vite, Three.js / React Three Fiber, Drei.
- **Backend**: Python 3.11, FastAPI, Uvicorn, Qiskit & Qiskit Aer, NumPy.
- **Asset Pipeline**: Blender 5.2.2 LTS (GLB format).

---

## 🚀 Getting Started

### Prerequisites

- **Python**: 3.11+
- **Node.js**: 18+ and `npm`
- **Git**

---

### Backend Setup

1. Open a terminal and navigate to the backend folder:
   ```bash
   cd backend
   ```

2. Create and activate a Python virtual environment:
   - **Windows (PowerShell)**:
     ```powershell
     python -m venv .venv
     .venv\Scripts\Activate.ps1
     ```
   - **macOS / Linux**:
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```

3. Install backend dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Launch the FastAPI server:
   ```bash
   python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
   ```
   The backend API documentation will be available at `http://127.0.0.1:8000/docs`.

---

### Frontend Setup

1. Open a second terminal and navigate to the `frontend` directory:
   ```bash
   cd frontend
   ```

2. Install npm packages:
   ```bash
   npm install
   ```

3. Start the Vite development server:
   ```bash
   npm run dev
   ```
   Open your browser at `http://localhost:5173`.

---

## 📊 Interactive Features

- **3D Quantum Lattice Workbench**: Real-time 3D visualization showing walker site states and probability bars.
- **Dual Scientific Charts**:
  - **Probability Distribution P(x, t)**: Comparative curves for Ideal Quantum, Noisy, and Classical walks.
  - **Standard Deviation vs Time σ(t)**: Empirical tracking against `σ_classical = √t` to visualize ballistic vs diffusive transition.
- **Interactive Scrubber & Playback**: Timeline slider with automatic play/pause loop to observe walk dynamics over time.
- **Preset Scenarios**: One-click scientific scenarios (Pure Coherent, Weak Noise, Intermediate Decoherence, and Full Classical Limit).

---

## 🧪 Testing & Verification

Run backend unit tests:
```bash
cd backend
.venv\Scripts\python -m pytest
```

Run frontend verification build:
```bash
cd frontend
npm run build
```

---

## 📜 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
