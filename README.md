# QUANTUM REALITY
### *Decoherence Study of a Quantum Walk*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python: 3.11](https://img.shields.io/badge/python-3.11-blue.svg)](https://www.python.org/)
[![React: 18](https://img.shields.io/badge/react-18.x-61dafb.svg)](https://reactjs.org/)
[![Qiskit: 2.x](https://img.shields.io/badge/qiskit-2.x-6929C4.svg)](https://qiskit.org/)

**QUANTUM REALITY** is an interactive scientific instrument and 3D simulation workbench investigating quantum-to-classical transition phenomena. By introducing phase damping (dephasing) noise to the coin operation of a discrete-time quantum walk (DTQW) on a 1D lattice, this application demonstrates how the probability distribution transitions from coherent quantum spreading (two-peaked, ballistic expansion) to classical behavior (Gaussian diffusion), quantified rigorously via standard deviation analysis.

---

## 🔬 Scientific Foundations

1. **Model**: Discrete-time quantum walk (DTQW) on a 1D lattice with a Hadamard coin:
   $$\hat{H} = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$$
2. **Noise Model**: Phase damping / dephasing channel parameterized by $\gamma \in [0, 1]$ applied to the coin state after each coin toss:
   $$\mathcal{E}(\rho) = (1 - \gamma)\rho + \gamma Z \rho Z$$
3. **Statistical Indicators**:
   - Position probability: $P(x, t) = \operatorname{Tr}(\vert x \rangle \langle x \vert \, \rho(t))$
   - Mean position: $\mu(t) = \sum_x x \cdot P(x, t)$
   - Standard deviation: $\sigma(t) = \sqrt{\sum_x (x - \mu(t))^2 \cdot P(x, t)}$
4. **Diffusion Regimes**:
   - **Ballistic (Ideal Quantum)**: $\sigma(t) \propto t$ (quadratic speedup, two-peaked wavefront)
   - **Diffusive (Strongly Decohered / Classical)**: $\sigma(t) \propto \sqrt{t}$ (Gaussian central limit profile)

---

## 🎨 Design System

Styled according to the **Obsidian & Champagne Gold** aesthetic:
- **Obsidian**: `#101112`
- **Deep Graphite**: `#1B1A18`
- **Graphite Panels**: `#272625`
- **Champagne Gold**: `#C6A66B`
- **Highlight Gold**: `#D9BD87`
- **Warm Ivory**: `#F0E9DB`
- **Secondary Text**: `#A9A196`

---

## 🏗️ Architecture & Tech Stack

```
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

3. Install the dependencies:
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

2. Install npm dependencies:
   ```bash
   npm install
   ```

3. Start the Vite development server:
   ```bash
   npm run dev
   ```
   Open your browser and navigate to `http://localhost:5173`.

---

## 📊 Features

- **Interactive 3D Workbench**: Real-time rendering of the 1D quantum walk lattice with state heights and coin representations.
- **Scientific Visualization**: Dynamic dual-panel charts displaying:
  - Spatial Probability Distribution $P(x, t)$ comparison (Ideal vs Noisy vs Classical).
  - Standard Deviation vs Time $\sigma(t)$ tracking ballistic ($\propto t$) versus diffusive ($\propto \sqrt{t}$) scaling.
- **Timestep Scrubber**: Interactive step-by-step navigation and smooth playback across timesteps.
- **Scientific Presets**: Instant experimentation with preset configurations (Pure Coherent, Weak Noise, Intermediate Decoherence, and Classical Limit).

---

## 🧪 Testing

Run backend tests:
```bash
cd backend
.venv\Scripts\python -m pytest
```

Build and verify the frontend:
```bash
cd frontend
npm run build
```

---

## 📜 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
