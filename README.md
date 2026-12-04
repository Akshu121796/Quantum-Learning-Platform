# ⚛️ Quantum Learning Platform

**An Interactive Quantum Computing Education Platform with a Multi-Backend Circuit Simulator**

🏆 **Built for the Smart India Hackathon (SIH) 2026**

## 📖 Overview

Quantum Learning Platform is an interactive web platform that helps students learn quantum computing by doing. Learners work through short lessons, build quantum circuits on a drag-and-drop canvas, and run them on a real simulator through a FastAPI backend.

Unlike tools tied to a single framework, the platform runs the same circuit on **Qiskit Aer**, **PennyLane** and **Cirq**, so learners can compare how each framework describes and executes it. A context-aware tutor explains circuits, gates and results as they work.

## ✨ Features

| Category | Capability |
|---|---|
| 🧪 Circuit Lab | Drag-and-drop gate canvas with a qubit and step grid |
| ⚙️ Multi-Backend Simulation | Run circuits on Qiskit Aer, PennyLane or Cirq |
| 📊 Results | Measurement counts, probabilities and state-vector view |
| 📚 Lessons | Seven modules from Fundamentals to Grover search |
| 🎯 Challenges | Guided tasks: superposition, Bell state, X gate, GHZ state |
| 🧩 Preset Circuits | Bell, GHZ, SWAP and teleportation-prep circuits in one click |
| 💻 Code View | See any circuit as Qiskit, PennyLane and Cirq code |
| 🤖 Tutor | Explains circuits, gates and results, finds mistakes, gives hints, suggests optimisations and recommends the next lesson |
| 📈 Progress | Student progress tracking page |
| 👩‍🏫 Instructor View | Separate dashboard for instructors |
| 🔐 Roles | Student and Instructor sign-in |

## 🏗️ System Architecture

```
          Student (Browser)
                  │
                  ▼
     React + TypeScript Frontend
  Lessons • Circuit Lab • Tutor • Progress
                  │
                  ▼   POST /api/simulate
            FastAPI Backend
                  │
                  ▼
           Backend Manager
        ┌─────────┼─────────┐
        ▼         ▼         ▼
   Qiskit Aer  PennyLane   Cirq
        └─────────┼─────────┘
                  ▼
   Counts • Probabilities • Execution Time
```

## 🛠 Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19 · TypeScript · Vite · Tailwind CSS 4 · Recharts · Lucide React |
| Backend | Python · FastAPI · Pydantic · Uvicorn |
| Quantum Simulators | Qiskit + Qiskit Aer · PennyLane · Cirq |

## 📂 Project Structure

```
Quantum-Learning-Platform/
│
├── backend/
│   ├── main.py                    # FastAPI app, CORS, health check
│   ├── api/
│   │   └── simulation.py          # POST /api/simulate
│   ├── models/
│   │   └── circuit.py             # Request / response schemas
│   ├── quantum/
│   │   ├── base.py                # Backend interface
│   │   ├── manager.py             # Chooses the backend per request
│   │   ├── qiskit_backend.py
│   │   ├── pennylane_backend.py
│   │   └── cirq_backend.py
│   └── requirements.txt
│
└── frontend/
    ├── src/
    │   ├── pages/                 # Dashboard, Learn, Lab, Challenges, Progress, Login, Instructor
    │   ├── components/            # Circuit canvas, gate palette, results, tutor, layout
    │   ├── services/              # Backend API, tutor and auth services
    │   ├── data/                  # Lessons, challenges and preset circuits
    │   └── types/
    ├── public/
    └── package.json
```

## ⚙️ Installation

Requires **Python 3.10+** and **Node.js 20+**.

### 1. Clone the Repository

```bash
git clone https://github.com/Akshu121796/Quantum-Learning-Platform.git
cd Quantum-Learning-Platform
```

### 2. Run the Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pip install cirq pennylane
uvicorn main:app --reload
```

The API runs at `http://127.0.0.1:8000`, with interactive docs at `http://127.0.0.1:8000/docs`.

### 3. Run the Frontend

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

### 4. Configure the API URL (optional)

The frontend uses `http://127.0.0.1:8000` by default. To point it elsewhere, create `frontend/.env`:

```
VITE_API_URL=http://your-backend-host:8000
```

### 5. Sign In

Enter any email and password, choose **Student** or **Instructor**, or use the demo-fill buttons on the login page.

## 🧭 Application Modules

- Dashboard
- Learn
- Quantum Lab
- Challenges
- Progress
- Instructor Dashboard

## 🔄 Demo Workflow

1. Sign in as a student
2. Open a lesson from the Learn page
3. Load a preset circuit, or build one on the Quantum Lab canvas
4. Choose a backend (Qiskit Aer, PennyLane or Cirq) and the number of shots
5. Run the simulation and read the counts, probabilities and state vector
6. Ask the tutor to explain the result or suggest improvements
7. Complete a challenge and check your progress

## 🔌 API

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Service status |
| `GET` | `/api/health` | Health check |
| `POST` | `/api/simulate` | Run a circuit on the chosen backend |

**Request**

```json
{
  "backend": "qiskit_aer",
  "qubits": 2,
  "shots": 1000,
  "gates": [
    { "type": "H",  "targets": [0] },
    { "type": "CX", "targets": [0, 1] }
  ]
}
```

- `backend`: `qiskit_aer` (default), `pennylane` or `cirq`
- `qubits`: 1–20 (default 2)
- `shots`: 1–10,000 (default 1000)
- `gates`: `type` is one of `H`, `X`, `Y`, `Z`, `S`, `T`, `CX`, `SWAP`, `M`, with a list of `targets` (two qubits for `CX` and `SWAP`)

**Response** (counts vary from run to run)

```json
{
  "backend": "qiskit_aer",
  "shots": 1000,
  "counts": { "00": 507, "11": 493 },
  "probabilities": { "00": 0.507, "11": 0.493 },
  "execution_time_ms": 12.4
}
```

## 🗺️ Future Roadmap

- [ ] Real authentication and a database for user progress
- [ ] LLM-powered tutor
- [ ] More algorithms (Deutsch–Jozsa, QFT, VQE)
- [ ] Noise models
- [ ] Real quantum hardware backends
- [ ] Docker setup for one-command start

## If u find this intersting, Hit a Star ⭐, Thankyouu!!
[GitHub](https://github.com/Akshu121796) · [LinkedIn](https://www.linkedin.com/in/akshata-chettiar)

---

⚛️ **Quantum Learning Platform — Learn Quantum by Building It.**
