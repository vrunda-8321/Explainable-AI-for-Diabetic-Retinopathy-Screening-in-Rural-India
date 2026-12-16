# Explainable-AI-for-Diabetic-Retinopathy-Screening-in-Rural-India
RetinaAI — Full-stack Explainable AI (XAI) Diabetic Retinopathy screening platform with automated retinal image quality gating, lesion segmentation, ICDR severity grading, Grad-CAM visual heatmaps, and a clinician review workflow.

RetinaAI — Explainable Diabetic Retinopathy Screening Module

RetinaAI is an end-to-end clinical decision support and telemedicine screening platform designed for early detection of **Diabetic Retinopathy (DR)**. Built with a React + TypeScript frontend and a Python FastAPI + ML backend, the system combines automated fundus image quality control, deep learning severity grading, lesion analysis, and visual explainability (Grad-CAM) to assist clinicians in rapid, transparent screening.



Key Features

1. Automated Image Quality Assessment & Capture Guidance
Evaluates uploaded retinal fundus images for adequacy (focus, illumination, field of view) before running diagnostic inference (`quality_checker.py`, `ImageQualityCard.jsx`).
Provides real-time recapture guidance and network status monitoring for field screening environments (`CaptureGuidance.jsx`, `NetworkStatus.jsx`)

2. Deep Learning Classification & Lesion Analysis
ICDR Severity Grading:** Classifies retinal scans across the 5-stage International Clinical Diabetic Retinopathy scale (Levels 0–4) with confidence distribution metrics (`ConfidenceDistribution.jsx`, `SeverityScale.jsx`)
Retinal Structure & Lesion Detection:** Analyzes retinal layers and detects microaneurysms, hemorrhages, and exudates (`StructureLayers.jsx`, `LesionAnalysis.jsx`, `lesion_service.py`)

3. Explainable AI (XAI) & Clinical Trust
Grad-CAM Heatmaps:** Generates visual attention maps highlighting the exact retinal regions driving the model's prediction (`gradcam.py`, `ExplainabilityViewer.jsx`)
Interactive Clinical Viewer:** Side-by-side comparison tools, focus mode, uncertainty panels, and evidence galleries for transparent verification (`FundusClinicalViewer.jsx`, `CompareViewer.jsx`, `UncertaintyPanel.jsx`)
Patient-Friendly Summaries:** Translates clinical findings into accessible explanations (`PatientFriendlyExplanation.jsx`)

4. Human-in-the-Loop Clinician Dashboard & Reporting
Dedicated **Doctor Dashboard** (`DoctorDashboard.jsx`) and **Screening Report Page** (`ReportPage.jsx`) with audit timelines, previous screening history, and review confirmation workflows (`DoctorReview.jsx`, `AuditTimeline.jsx`)
Built-in print and report export utilities (`printUtility.js`, `report_service.py`)



## Tech Stack

- **Frontend:** React, TypeScript/JavaScript, Vite, CSS
- **Backend:** Python, FastAPI, SQLAlchemy, Alembic
- **Machine Learning:** Retina preprocessing, quality gating, DR classification, Grad-CAM

## Project Structure

```text
├── src/                        # React + Vite Frontend
│   ├── components/             # Clinical viewers, XAI overlays, quality cards
│   ├── pages/                  # DoctorDashboard & ReportPage views
│   ├── services/               # API clients for screening & reports
│   └── utils/                  # Image analysis & print utilities
├── backend/                    # Python FastAPI Backend & ML Engine
│   ├── app/
│   │   ├── api/endpoints/      # REST APIs (patients, screening, review, report)
│   │   ├── ml/                 # Preprocessing, quality checker, model, Grad-CAM
│   │   ├── db/                 # Database models & migrations
│   │   └── services/           # Business logic for AI, lesions & reports
│   └── tests/                  # Automated API and quality tests
├── docker-compose.yml          # Multi-container setup
└── SETUP_INSTRUCTIONS.md       # Local setup guide
