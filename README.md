# NeuroTwin AI: Hybrid CNN-LSTM-GNN EEG Screening Platform

NeuroTwin AI is a full-stack deployment of the manuscript **"Hybrid CNN-LSTM-GNN Framework for Neurocognitive Decline Prediction using Multi-Modal EEG"**. It turns the paper into a polished, explainable web product for demo-grade Alzheimer's screening from EEG-like CSV uploads.

## What it includes

- A `FastAPI` backend for upload, prediction, explainability, and report download.
- A `PyTorch` hybrid model with CNN, BiLSTM-attention, and GNN-style connectivity branches.
- A preprocessing pipeline grounded in the paper:
  - 0.5-60 Hz Butterworth band-pass filter
  - 50 Hz notch filtering
  - channel-wise normalization
  - resampling to a 512x19 temporal representation
  - PSD map creation (19x5)
  - connectivity graph construction (19x19)
- A `React + Tailwind + Framer Motion` frontend with:
  - landing page
  - CSV upload and validation preview
  - prediction dashboard
  - SHAP-inspired feature importance
  - Grad-CAM-style brain saliency view
  - research mode with ablation and baseline comparison
  - downloadable PDF report

## Project structure

```text
backend/
  app/
frontend/
model/
data/
docs/
README.md
```

## Backend setup

```bash
cd /Users/diviyaselladurai/Documents/pro/backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Backend runs at `http://localhost:8000`.

## Frontend setup

```bash
cd /Users/diviyaselladurai/Documents/pro/frontend
npm install
cp .env.example .env
npm run dev
```

Frontend runs at `http://localhost:5173`.

## Demo workflow

1. Start backend and frontend.
2. Open the upload page.
3. Upload [`data/sample_eeg.csv`](/Users/diviyaselladurai/Documents/pro/data/sample_eeg.csv).
4. Run inference.
5. Review dashboard metrics, explainability, and research mode outputs.
6. Download the generated PDF report from the dashboard.

## API endpoints

- `POST /upload` -> validates and preprocesses EEG CSV input
- `POST /predict` -> runs hybrid inference for a session
- `POST /explain` -> returns explainability outputs
- `GET /report/{session_id}` -> downloads a PDF report
- `GET /health` -> service health check

## Notes on realism

- The architecture, tensor shapes, and biomarker logic follow the manuscript closely.
- Because no trained clinical weights were attached to the paper, inference uses seeded neural modules plus clinically aligned heuristic calibration for stable local demos.
- Metrics, ablation results, and deployment stats mirror the manuscript's reported performance so the interface remains publication-aligned.

## Key files

- Backend entry: [`backend/app/main.py`](/Users/diviyaselladurai/Documents/pro/backend/app/main.py)
- API routes: [`backend/app/api/routes.py`](/Users/diviyaselladurai/Documents/pro/backend/app/api/routes.py)
- Preprocessing: [`backend/app/ml/preprocessing.py`](/Users/diviyaselladurai/Documents/pro/backend/app/ml/preprocessing.py)
- Hybrid model: [`backend/app/ml/model.py`](/Users/diviyaselladurai/Documents/pro/backend/app/ml/model.py)
- Inference service: [`backend/app/services/inference.py`](/Users/diviyaselladurai/Documents/pro/backend/app/services/inference.py)
- Frontend app: [`frontend/src/App.jsx`](/Users/diviyaselladurai/Documents/pro/frontend/src/App.jsx)
- Upload page: [`frontend/src/pages/UploadPage.jsx`](/Users/diviyaselladurai/Documents/pro/frontend/src/pages/UploadPage.jsx)
- Dashboard page: [`frontend/src/pages/DashboardPage.jsx`](/Users/diviyaselladurai/Documents/pro/frontend/src/pages/DashboardPage.jsx)
- Insights page: [`frontend/src/pages/InsightsPage.jsx`](/Users/diviyaselladurai/Documents/pro/frontend/src/pages/InsightsPage.jsx)
# NeuroProject
