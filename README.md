# Verity

Verity is a real-time fact-checking tool: record live audio from any tab, and it transcribes the speech, extracts and decomposes the factual claims being made, retrieves evidence for each one, and returns a confidence-scored verdict with citations — while you're still talking.

**Live:** frontend on Vercel, backend on Render ([see Deployment](#deployment)).

## What it does

1. **Transcribe** — streamed audio is buffered and transcribed in near real time over a WebSocket.
2. **Extract** every discrete, verifiable factual claim from the transcript.
3. **Decompose** complex claims into atomic, independently checkable subclaims.
4. **Retrieve** real evidence for each subclaim via web search.
5. **Evaluate** each subclaim against that evidence (supported / contradicted / inconclusive) with a confidence score and plain-English reasoning.
6. **Calibrate** that confidence score against a held-out accuracy curve, so "80% confident" actually means ~80% likely to be correct (see [Confidence calibration](#confidence-calibration)).

Every verdict surfaces its sources, so it's traceable rather than just asserted.

## Architecture

```
getDisplayMedia (tab audio, webm/opus)
            │
            ▼
   WebSocket (FastAPI) — receive loop
            │
            ▼
     ~20s rolling buffer
            │
            ▼
  asyncio.create_task() ─── non-blocking background transcription
            │
            ▼
   faster-whisper (tiny, CPU)
       transcript text ──────────────► streamed to client live
            │
            ▼
      (on "stop")
            │
            ▼
    claim extractor (LLM)
            │
            ▼
   claim decomposer (LLM)
         subclaims[]
            │
            ▼
   Serper API (3 sources per subclaim, concurrent)
            │
            ▼
    claim evaluator (LLM)
 verdict + raw confidence + reasoning + sources
            │
            ▼
  isotonic calibration map
   calibrated confidence
            │
            ▼
   websocket.send_text() → JSON to client
            │
            ▼
         Supabase
 transcripts → claims → subclaim_evaluations
```

## Tech stack

| Layer | Tech |
|---|---|
| LLM | OpenRouter (Gemini 3.5 Flash) — direct API calls |
| Transcription | faster-whisper (`tiny`, CPU) |
| Evidence retrieval | Serper API |
| Backend | FastAPI, WebSockets |
| Database | Supabase (Postgres) |
| Frontend | React 19 + Vite + Tailwind |
| Deployment | Render (backend, Docker), Vercel (frontend) |

## Confidence calibration

LLM self-reported confidence scores are typically overconfident and don't track real accuracy. `backend/api/ece_calibration/` measures this with Expected Calibration Error (ECE) against a scraped PolitiFact ground-truth dataset, fits an isotonic regression correction, and cross-validates it:

- Raw (uncalibrated): **ECE 0.1084**
- 5-fold cross-validated, held-out calibrated: **ECE 0.0638**

The fitted calibration map is applied live in `evaluate_claim` (`backend/api/llm.py`) — both the raw and calibrated confidence are stored, so recalibration always refits against the model's true self-reported scores.

```
python -m backend.api.ece_calibration.calibrate       # fit the calibration map
python -m backend.api.ece_calibration.cross_validate   # 5-fold held-out ECE report
```

## Project structure

```
backend/
  api/
    routes.py              # FastAPI app, /ws websocket endpoint
    llm.py                 # claim extraction/decomposition/evaluation pipeline
    search.py              # Serper retrieval
    whisper_model.py       # faster-whisper transcription + webm->wav
    database/load_db.py    # Supabase persistence
    ece_calibration/       # ECE measurement, isotonic fit, cross-validation
    eval_dataset/          # PolitiFact scraper for calibration ground truth
    prompts/                # LLM prompt templates
frontend/
  src/
    hooks/useFactCheckSession.ts   # screen/tab audio capture + websocket client
    components/                    # UI
```

## Running locally

### Backend

```bash
cd backend
python -m venv ../.venv && ../.venv/Scripts/activate   # or source ../.venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` in the repo root with:

```
OPENROUTER_API_KEY=
SERPER_API_KEY=
SUPABASE_URL=
SUPABASE_KEY=
```

Run the server:

```bash
uvicorn api.routes:app --reload
```

### Frontend

```bash
cd frontend
npm install
```

Set `VITE_WS_URL` in `frontend/.env` to point at your backend (`ws://127.0.0.1:8000/ws` for local dev), then:

```bash
npm run dev
```

## Deployment

- **Backend** — Dockerized FastAPI app deployed on Render. Environment variables (`OPENROUTER_API_KEY`, `SERPER_API_KEY`, `SUPABASE_URL`, `SUPABASE_KEY`) are set in Render's dashboard, not via `.env` (which is gitignored and never reaches the deployed container).
- **Frontend** — deployed on Vercel. `VITE_WS_URL` is baked in at build time, so it must point at the Render `wss://` URL in production.

## Known limitations

- Runs on Render's free tier, which spins down after inactivity — the first request after idling will be slow while it cold-starts.
- `faster-whisper tiny` trades transcription accuracy for the lower memory footprint needed to fit Render's free-tier RAM limit.
- LLM model availability on OpenRouter shifts over time; `backend/api/llm.py`'s model string may need updating if a model is deprecated upstream.
