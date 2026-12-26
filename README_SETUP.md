# Recovery Companion v4 - Setup Guide

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Get the Model

Download [recovery_model_v4.pkl](https://github.com/InrVishal/revora/releases/download/model-v4/recovery_model_v4.pkl) into this folder, or train it yourself:

```bash
python run.py
```

This will:
- Generate a dataset of 55,800 patients
- Train the ML model ensemble
- Save the model to `recovery_model_v4.pkl`

### 3. Start the Backend API Server

```bash
python predict_app.py
```

The server will start on `http://localhost:5000`

### 4. Open the Frontend

Open `index.html` in your web browser.

## Features

### ✅ ML Model Integration
- Uses the actual trained GBM ensemble model from `recovery_companion_v4.py`
- Backend API serves predictions via REST endpoint
- 93.28% accuracy, ROC-AUC 0.9526 on held-out synthetic patients

## API Endpoints

`predict_app.py`:

- `POST /predict-risk` - Score a daily check-in with the trained model (503 if the model is not loaded)
- `POST /api/chat/diet` and `POST /api/chat/therapy` - Chatbot replies

`app.py` has the same three, plus:

- `GET /health` - Health check
- `POST /api/predict` - Predict patient risk from a full patient record

## Notes

- The frontend uses a simple extraction fallback if Claude API is not configured
- For production, configure Claude API key for better NLP extraction
- Model must be trained before starting the API server
