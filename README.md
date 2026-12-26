# Recovery Companion — VS Code Setup Guide

## 📁 Project Structure
```
recovery-companion/
├── recovery_companion_v4.py          ← ML training pipeline (20 diseases)
├── index.html                        ← Web UI
├── recovery_model_v4.pkl             ← Trained model (71 MB, download separately)
├── run.py                            ← Quick launcher
├── requirements.txt                  ← Dependencies
└── README.md                         ← This file
```

## ⚡ Quick Start (VS Code Terminal)

```bash
# Step 1: Install dependencies
pip install -r requirements.txt

# Step 2: Download the trained model into this folder (71 MB)
curl -L -o recovery_model_v4.pkl https://github.com/InrVishal/revora/releases/download/model-v4/recovery_model_v4.pkl

# Step 3: Run sample predictions with the downloaded model
python run.py --load

# OR: Train the model yourself instead of downloading it
python run.py

# OR: Just open the HTML UI
python run.py --ui
```

## 📦 Trained model

The trained model is too large to keep in the repo. Download [recovery_model_v4.pkl](https://github.com/InrVishal/revora/releases/download/model-v4/recovery_model_v4.pkl) from the [model-v4 release](https://github.com/InrVishal/revora/releases/tag/model-v4) and put it next to `app.py`.

## 🧠 Model Details
- **Dataset**: 55,800 synthetic patients across 20 disease categories
- **Algorithm**: Calibrated GBM + Extra Trees + Logistic Regression (Soft Vote)
- **Accuracy**: 93.28% | **ROC-AUC**: 0.9526 (on 11,160 held-out synthetic patients)
- **Input modes**: Tabular, Text (NLP), Audio (Web Speech API)

## 🏥 Disease Categories (20 total)
| System | Diseases |
|--------|---------|
| Cardiovascular | Acute MI, Heart Failure |
| Oncology | Solid Tumor, Metastatic Cancer, Hematologic |
| Neurological | Stroke |
| Orthopedic | Hip/Knee Replacement, Spinal Surgery |
| Respiratory | Pneumonia, COPD, Pulmonary Embolism |
| Endocrine | Diabetic Ketoacidosis |
| Renal | Chronic Kidney Disease |
| GI/Hepatic | GI Surgery, Liver Cirrhosis |
| Infectious | Sepsis, Post-COVID |
| Mental Health | Psychiatric Crisis |
| Geriatric | Frailty Syndrome |
| Trauma | Traumatic Injury |

## 🎙 Using the Multimodal UI
1. Open `index.html` in **Chrome or Edge**
2. Choose **Text** or **Audio** input mode
3. Type or speak a patient description in plain English
4. Click **Analyze** — Claude NLP extracts vitals, model predicts risk

## ⚕ Disclaimer
This is a **research/hackathon prototype only**.
NOT intended for clinical use or medical diagnosis.
Always consult a licensed healthcare professional.
