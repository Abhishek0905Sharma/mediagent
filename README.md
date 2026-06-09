# 🩺 MediAgent v3 — Clinical Multi-Agent Diagnostic System

> **7-agent sequential AI pipeline that delivers a formal medical diagnostic report from symptoms and/or medical images.**

[![Python](https://img.shields.io/badge/Python-3.11-blue)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-green)](https://fastapi.tiangolo.com)
[![Claude](https://img.shields.io/badge/Claude-Sonnet_4-purple)](https://anthropic.com)
[![OpenFDA](https://img.shields.io/badge/OpenFDA-Live_API-orange)](https://open.fda.gov)
[![PubMed](https://img.shields.io/badge/PubMed-Live_API-red)](https://pubmed.ncbi.nlm.nih.gov)

---

## 🎯 What it does

MediAgent runs a **sequential 7-agent clinical pipeline** where each specialist agent:
1. Reads the **previous agent's findings** before analysing
2. Writes a **structured handoff** to the next agent
3. Shows its full **reasoning chain** (auditable, not a black box)

The result: a **formal, printable medical diagnostic report** — in 60 seconds.

---

## 🏗️ Architecture

```
Patient Input (symptoms + optional image)
        │
        ▼
┌─────────────────┐
│  Intake Agent   │  Triage level, organ systems, red flags
└────────┬────────┘
         │ handoff brief
         ▼
┌─────────────────┐
│ Cardiology Agent│  Cardiac risk, reads intake brief
└────────┬────────┘
         │ cardiac findings
         ▼
┌─────────────────┐
│ Neurology Agent │  Neuro risk, reads cardiology findings
└────────┬────────┘
         │ neuro + cardiac synthesis
         ▼
┌──────────────────────┐
│ General Medicine Agent│  Systemic, reads all previous
└────────┬─────────────┘
         │ full clinical picture
         ▼
┌─────────────────┐     ┌──────────────────┐
│ Radiology Agent │◄────│  Medical Image   │  X-ray/MRI/CT
│  (if image)     │     │  (optional)      │
└────────┬────────┘     └──────────────────┘
         │ imaging findings
         ▼
┌──────────────────────────────────────┐
│ Pharmacology Agent                   │  Drug interactions
│ + Real OpenFDA API + PubMed search   │  via live FDA data
└────────┬─────────────────────────────┘
         │ all findings + drug data
         ▼
┌─────────────────┐
│  Chief Agent    │  Consolidated assessment → JSON report
└────────┬────────┘
         │
         ▼
  Formal Printable Medical Report (PDF-ready)
```

---

## ✨ Key features

| Feature | Details |
|---|---|
| **Sequential agent handoffs** | Each agent reads the previous agent's output — not parallel isolated calls |
| **Live reasoning trace** | Every agent's step-by-step thinking logged in real time |
| **Agent-to-agent comm feed** | Live message board showing handoffs as they happen |
| **OpenFDA integration** | Real drug interaction data from the US FDA database |
| **PubMed integration** | Clinical literature search for symptom context |
| **Multimodal image analysis** | X-ray, MRI, CT, ECG, skin photos — dedicated Radiology Agent |
| **Case memory** | Stores past diagnoses, surfaces similar past cases |
| **Secure backend** | API key never in browser — all calls server-side |
| **Formal report** | Printable PDF-ready medical report with audit log |

---

## 🚀 Quick start

### 1. Clone & install

```bash
git clone https://github.com/yourusername/mediagent
cd mediagent/backend
pip install -r requirements.txt
```

### 2. Set your API key

```bash
cp .env.example .env
# Edit .env and add your ANTHROPIC_API_KEY
```

### 3. Run the backend

```bash
uvicorn main:app --reload
# API running at http://localhost:8000
# Docs at http://localhost:8000/docs
```

### 4. Open the frontend

Open `frontend/index.html` in your browser — or serve it:

```bash
cd frontend && python -m http.server 3000
# Visit http://localhost:3000
```

---

## ☁️ Deploy to Railway (free)

1. Push to GitHub
2. Go to [railway.app](https://railway.app) → New Project → Deploy from GitHub
3. Add environment variable: `ANTHROPIC_API_KEY=your_key`
4. Deploy — live URL in 2 minutes

---

## 🔌 API reference

### `POST /api/diagnose`

```json
{
  "name": "Ravi Kumar",
  "age": "45",
  "sex": "male",
  "duration": "2 days",
  "history": "hypertension",
  "meds": "Amlodipine 5mg",
  "symptoms": "chest pain radiating to left arm...",
  "image_b64": "base64string...",
  "image_type": "image/jpeg"
}
```

Returns: full agent pipeline results + structured report JSON.

### `GET /api/health`

```json
{ "status": "ok", "version": "3.0.0", "agents": 7 }
```

---

## 🛠️ Tech stack

- **Backend**: Python 3.11, FastAPI, Uvicorn
- **AI**: Anthropic Claude Sonnet (claude-sonnet-4-20250514)
- **Real data**: OpenFDA API, PubMed E-utilities
- **Frontend**: Vanilla JS, HTML5, CSS3 — zero framework dependencies
- **Deploy**: Railway / Render / Heroku

---

## ⚠️ Disclaimer

This is an educational project demonstrating multi-agent AI architecture. It is **not** a substitute for real medical advice. Always consult a qualified physician.

---

## 📄 License

MIT — free to use, fork, and build on.
