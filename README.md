# UT Dallas Software Engineering Capstone Project
## SE 4485 Group 3 – Fall 2026

# DOE Oracle Instrumentation – Test Harness for the DOE Oracle LLM

> **A Windows 11 test harness that measures the DOE Oracle, Microsoft Copilot, and Google Search on the same 12 combinatorial testing questions**

## Overview

This repository holds two things:

1. **The DOE Oracle LLM** (repository root), the system being measured. It is a research assistant built with **Retrieval-Augmented Generation (RAG)** that answers questions about combinatorial testing using Dr. Wong’s published research papers. It is the sponsor's code (The Fellows Consulting Group) and is kept as received.
2. **The DOE Oracle Test Harness** (`harness/`), the capstone project. It is an Electron desktop app that asks the DOE Oracle, Microsoft Copilot, and Google Search the same questions, times each answer, and exports the results.

A scoring pipeline (`scoring/`) then grades the exported answers against Dr. Wong's answers, and the course deliverables are in [`docs/`](docs/README.md).

The DOE Oracle includes:

- A **CombinatorialExpert** model: `llama3.2` with a custom system prompt, built in Ollama from a Modelfile (a prompt and settings, not a fine-tuned model)
- A vector database (Chroma) created from the research PDFs, using the `nomic-embed-text` embedding model
- A Flask backend + React (Vite) frontend
- Answers with the source paper and page number of the passage they are drawn from

## Key Features
- **Research-Grounded Answers** — Retrieves passages from the three research papers in `instance/research_papers/`
- **Source Citations** — Shows the source paper and page under each answer
- **Specialized Expert Model** — A system prompt tuned for combinatorial testing
- **Fast Local Inference** — Runs on your machine using Ollama
- **Modern UI** — React frontend with chat, voice input (Whisper), and an optional talking avatar (Simli)
- **Test Harness** — Times the Oracle, Copilot, and Google Search on the same questions and exports a TestLogV3 spreadsheet
- **Scoring** — Grades every answer against the expert's answers with code checks and LLM judges

---

# Quick Start Guide

Steps 1–9 set up and run the DOE Oracle. Step 10 runs the test harness. For the full Windows 11 walkthrough used on the reference machine, see [`harness/docs/run-the-oracle.md`](harness/docs/run-the-oracle.md).

## Prerequisites
You must have:
- **Python 3.12** (64-bit). This is the version the Oracle runs on; a newer one may not have every package yet.
- **Git**
- **Node.js 18+ and npm** for the Oracle's frontend. The harness needs **Node.js 26** (the exact version is in `harness/.nvmrc`).
- **Ollama installed**
- **ffmpeg** (for the voice features)
- About 10 GB of free disk space
- The Oracle runs on Windows, macOS, or Linux. The harness is built for Windows 11 and can be developed on macOS.

---

# 1. Clone the Repository
```bash
git clone https://github.com/kylegothman/doe-oracle-instrumentation.git
cd doe-oracle-instrumentation
```

Run every command below from this root folder unless a step says otherwise.

---

# 2. Install Ollama (Critical Requirement)
Download from: https://ollama.com/download

Verify installation:
```bash
ollama --version
```

---

# 3. Download Required Models
```bash
ollama pull llama3.2
ollama pull nomic-embed-text
```

---

# 4. Create the CombinatorialExpert Model (Required)
The backend asks Ollama for a model named `CombinatorialExpert` and cannot answer without it.

```bash
ollama create CombinatorialExpert -f instance/knowledge/CombinatorialExpert_Modelfile
ollama list
```

`ollama list` should show `CombinatorialExpert`, `llama3.2`, and `nomic-embed-text`. You can run `python setup_combinatorial_model.py` instead; it runs the same command and checks that both base models are there.

> **Use `instance/knowledge/CombinatorialExpert_Modelfile`.** The root `CombinatorialExpert.Modelfile` is a different model (`llama3.2:1b` with another system prompt), and nothing in the code uses it. Do not mix the two between test runs.

---

# 5. Set Up Python Environment

### macOS/Linux:
```bash
python3 -m venv venv
source venv/bin/activate
```

### Windows:
```cmd
python -m venv venv
venv\Scripts\activate
```

If PowerShell blocks `Activate.ps1`, skip activation and call the environment's Python directly, for example `venv\Scripts\python.exe -m pip ...`.

---

# 6. Install Dependencies
```bash
pip install -r requirements.txt
pip install openai-whisper torch
```

The second line is **required**: the backend loads Whisper as it starts, and `requirements.txt` does not list `openai-whisper` or `torch`. PyTorch is a large download.

If the backend later stops with `ModuleNotFoundError`, install the module it names (for example `pip install langchain-text-splitters`).

---

# 7. Install ffmpeg
### macOS:
```bash
brew install ffmpeg
```

### Linux (Debian/Ubuntu):
```bash
sudo apt install ffmpeg
```

### Windows:
```cmd
winget install Gyan.FFmpeg
```

ffmpeg is used by speech-to-text and the avatar's speech. Typed questions do not need it.

---

# 8. Start Backend
```bash
flask --app doe run
```

Add `--debug` only for development. Leave it out for timed runs: debug mode loads everything twice and restarts on file changes.

The **first start takes several minutes**: it downloads Whisper's base model and builds the vector store from the research papers ("Vector store not found, loading papers..."). Later starts take a few seconds.

Backend runs at:
```
http://127.0.0.1:5000
```

**macOS:** port 5000 is often taken by AirPlay Receiver. Turn it off in System Settings > General > AirDrop & Handoff > AirPlay Receiver, or start the backend on another port (`flask --app doe run --port 5001`) and set `VITE_API_URL=http://127.0.0.1:5001` in `doe-frontend/.env` so the frontend can find it.

---

# 9. Start Frontend
In a second terminal, go to the frontend folder:
```bash
cd doe-frontend
npm install
npx vite --port 5173 --strictPort
```

Use port **5173**. The backend only accepts requests from a page on port 5173, and `--strictPort` stops Vite from quietly moving to another port (`npm run dev` also works, but may move).

Frontend runs at:
```
http://localhost:5173
```

### Optional: talking avatar
The chat works without it. To turn on the Simli avatar, create `doe-frontend/.env` (never commit it) with:
```
VITE_SIMLI_API_KEY=
VITE_SIMLI_FACE_ID=
```
On Windows and Linux the avatar's speech also needs `pip install pyttsx3`. The same file can hold `VITE_API_URL=` if the backend is not at `http://127.0.0.1:5000`.

---

# 10. Run the Test Harness
In a third terminal, with the Oracle running:
```bash
cd harness
npm install
npm run setup:browser
npm run dev
```

`npm run setup:browser` downloads Playwright's Chromium (about 250 MB), once per Playwright upgrade. The harness looks for the Oracle at `http://localhost:5173` and opens `/chat`. To use another address, set `HARNESS_ORACLE_URL`.

Other harness scripts (run from `harness/`): `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`, and `npm run dist:win` to build the Windows MSI installer. See [`harness/README.md`](harness/README.md).

**Warm up before timed trials:** ask one question first and disregard it. The first answer after Ollama loads the model is much slower, and Ollama unloads the model after 5 idle minutes.

---

# Usage

## Backend Only
```json
POST /api/search
{
  "query": "What is combinatorial testing?"
}
```

Returns `summary` (the answer) and `results` (the source passage, with `source` and `page`).

Other endpoints:
- `POST /api/chat` with `{"message": "..."}`: streams the answer as server-sent events
- `POST /api/generate-test-cases` with `systemName`, `testType`, `requirements`, `constraints`
- `POST /api/stt`: speech-to-text from an uploaded `audio` file
- `POST /api/tts`: text-to-speech for the avatar

## Full Application
- Open **http://localhost:5173/chat**
- Ask questions about combinatorial testing
- See the source paper and page under each answer

## Test Harness
- Start the harness (step 10) and choose **DOE Oracle**, **Microsoft Copilot**, or **Google Search**
- Run the 12 standard questions from `harness/config/questions.json`
- Export the results from the Export page

## Scoring
See [`scoring/README.md`](scoring/README.md). In short, from `scoring/` with Python 3.9+ and Node 20+:
```bash
pip install pyyaml openpyxl
cp .env.example .env    # add the judges' API keys; never commit .env
python3 run_scoring.py path/to/TestLog.csv --dry-run
python3 run_scoring.py path/to/TestLog.csv
```

---

# Project Structure
```
doe-oracle-instrumentation/
├── doe/                              Flask backend (the Oracle)
├── doe-frontend/                     React frontend (the Oracle)
├── instance/
│   ├── research_papers/              the three papers the Oracle answers from
│   ├── vector_store/                 created on first backend start (not committed)
│   └── knowledge/                    CombinatorialExpert_Modelfile
├── harness/                          the test harness (Electron app)
│   ├── config/questions.json         the 12 standard questions
│   └── docs/                         setup, install-test, and run guides
├── scoring/                          grades exported answers against the expert
├── docs/                             course deliverables, presentation, official results
├── rag_system.py                     retrieval and model calls
├── setup_combinatorial_model.py      creates the CombinatorialExpert model
├── CombinatorialExpert.Modelfile     unused alternative (llama3.2:1b)
├── requirements.txt
├── CLAUDE.md                         contributor rules
└── README.md
```

---

# Troubleshooting

### Ollama Not Found / Connection Error on Port 11434
```bash
ollama serve
```

### Model Missing (error naming CombinatorialExpert)
```bash
ollama create CombinatorialExpert -f instance/knowledge/CombinatorialExpert_Modelfile
```

### `ModuleNotFoundError: No module named 'whisper'`
```bash
pip install openai-whisper torch
```

### "Error searching for ... Failed to fetch"
The backend is not running, or the frontend is not on port 5173. Restart the frontend with `npx vite --port 5173 --strictPort`.

### Every Harness Trial Is UNREACHABLE
The frontend is not running, or `HARNESS_ORACLE_URL` points somewhere else. Open `http://localhost:5173/chat` in a browser.

### First Trial After a Pause Is TIMEOUT or Very Slow
The model was unloaded. Ask one warm-up question and run the trial again.

### Virtual Environment Not Activated
```bash
source venv/bin/activate      # macOS/Linux
venv\Scripts\activate         # Windows
```

---

# Success Checklist
- [ ] Ollama installed
- [ ] `llama3.2` and `nomic-embed-text` downloaded
- [ ] CombinatorialExpert model created
- [ ] Virtual environment active, with `openai-whisper` and `torch` installed
- [ ] ffmpeg installed
- [ ] Backend running on port 5000
- [ ] Frontend running on port 5173
- [ ] Harness running and reaching the Oracle (optional)
