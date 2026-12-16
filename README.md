# Explainable-AI-for-Diabetic-Retinopathy-Screening-in-Rural-India
RetinaAI — Full-stack Explainable AI (XAI) Diabetic Retinopathy screening platform with automated retinal image quality gating, lesion segmentation, ICDR severity grading, Grad-CAM visual heatmaps, and a clinician review workflow.

RetinaAI — Explainable Diabetic Retinopathy Screening Module

RetinaAI is an end-to-end clinical decision support and telemedicine screening platform designed for early detection of **Diabetic Retinopathy (DR)**. Built with a React + TypeScript frontend and a Python FastAPI + ML backend, the system combines automated fundus image quality control, deep learning severity grading, lesion analysis, and visual explainability (Grad-CAM) to assist clinicians in rapid, transparent screening.



Key Features

1. Automated Image Quality Assessment & Capture Guidance
Evaluates uploaded retinal fundus images for adequacy (focus, illumination, field of view) before running diagnostic inference (`quality_checker.py`, `ImageQualityCard.jsx`).
Provides real-time recapture guidance and network status monitoring for field screening environments (`CaptureGuidance.jsx`, `NetworkStatus.jsx`)[cite: 8].

2. Deep Learning Classification & Lesion Analysis
ICDR Severity Grading:** Classifies retinal scans across the 5-stage International Clinical Diabetic Retinopathy scale (Levels 0–4) with confidence distribution metrics (`ConfidenceDistribution.jsx`, `SeverityScale.jsx`)[cite: 8].
Retinal Structure & Lesion Detection:** Analyzes retinal layers and detects microaneurysms, hemorrhages, and exudates (`StructureLayers.jsx`, `LesionAnalysis.jsx`, `lesion_service.py`)[cite: 8].

3. Explainable AI (XAI) & Clinical Trust
Grad-CAM Heatmaps:** Generates visual attention maps highlighting the exact retinal regions driving the model's prediction (`gradcam.py`, `ExplainabilityViewer.jsx`)[cite: 8].
Interactive Clinical Viewer:** Side-by-side comparison tools, focus mode, uncertainty panels, and evidence galleries for transparent verification (`FundusClinicalViewer.jsx`, `CompareViewer.jsx`, `UncertaintyPanel.jsx`)[cite: 8].
Patient-Friendly Summaries:** Translates clinical findings into accessible explanations (`PatientFriendlyExplanation.jsx`)[cite: 8].

4. Human-in-the-Loop Clinician Dashboard & Reporting
Dedicated **Doctor Dashboard** (`DoctorDashboard.jsx`) and **Screening Report Page** (`ReportPage.jsx`) with audit timelines, previous screening history, and review confirmation workflows (`DoctorReview.jsx`, `AuditTimeline.jsx`)[cite: 8].
Built-in print and report export utilities (`printUtility.js`, `report_service.py`)[cite: 8].



Tech Stack

Frontend:** React, TypeScript/JavaScript, Vite, CSS (`src/App.tsx`, `vite.config.ts`)[cite: 8]
Backend:** Python, FastAPI, SQLAlchemy, Alembic (`backend/app/main.py`, `backend/alembic/`)[cite: 8]
Machine Learning & Computer Vision:** Retina preprocessing transforms, custom quality checks, deep learning classification, and Grad-CAM explainability (`backend/app/ml/`)[cite: 8]
Deployment & Testing:** Docker, Docker Compose, Pytest (`docker-compose.yml`, `Dockerfile.frontend`, `backend/tests/`)[cite: 8]



Project Structure

text
├── src/                        # React + Vite Frontend
│   ├── components/             # Clinical viewers, XAI overlays, quality cards, uploaders
│   ├── pages/                  # DoctorDashboard & ReportPage views
│   ├── services/               # API clients for screening & reports
│   └── utils/                  # Image analysis & print utilities
├── backend/                    # Python FastAPI Backend & ML Engine
│   ├── app/
│   │   ├── api/endpoints/      # REST APIs (patients, screening, doctor_review, report, health)
│   │   ├── ml/                 # Preprocessing, quality_checker, classification, gradcam
│   │   ├── db/                 # Database models, session, and seed scripts
│   │   └── services/           # Business logic for AI, lesions, explainability & reports
│   ├── alembic/                # Database schema migrations
│   └── tests/                  # Automated API and quality module tests
├── docker-compose.yml          # Multi-container orchestration
└── SETUP_INSTRUCTIONS.md       # Local setup & environment guide
