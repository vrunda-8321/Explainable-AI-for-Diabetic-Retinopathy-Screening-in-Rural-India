# RetinaSight AI — Deployment & Setup Guide

This guide provides instructions to run the full-stack **RetinaSight AI** system (FastAPI backend + PostgreSQL database + React/Vite tele-ophthalmology frontend).

---

## Option 1: Quickstart with Docker Compose (Recommended)

Docker Compose automatically provisions PostgreSQL 16, builds the Python 3.10 FastAPI backend container with OpenCV & PyTorch, and builds the Vite frontend.

### Prerequisites
- Docker Engine 24+
- Docker Compose v2.20+

### Steps:
1. From the project root, start all containers:
   ```bash
   docker compose up --build -d
   ```

2. Verify container statuses:
   ```bash
   docker compose ps
   ```

3. Access the services:
   - **Frontend UI**: [http://localhost:3000](http://localhost:3000)
   - **FastAPI Interactive Docs (Swagger UI)**: [http://localhost:8000/docs](http://localhost:8000/docs)
   - **System Healthcheck**: [http://localhost:8000/api/health](http://localhost:8000/api/health)
   - **PostgreSQL Database**: Port `5432` (`retinasight_user` / `retinasight_secure_pass` / `retinasight_db`)

4. View backend logs:
   ```bash
   docker compose logs -f backend
   ```

---

## Option 2: Local Development Setup

### 1. Start PostgreSQL
Ensure PostgreSQL is running locally on port 5432, or use a Docker container:
```bash
docker run --name retinasight-postgres -e POSTGRES_USER=retinasight_user -e POSTGRES_PASSWORD=retinasight_secure_pass -e POSTGRES_DB=retinasight_db -p 5432:5432 -d postgres:16-alpine
```

### 2. Configure Backend
1. Open the `backend/` folder:
   ```bash
   cd backend
   ```
2. Create and activate a Python virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Run Alembic database migrations:
   ```bash
   alembic upgrade head
   ```
5. Seed initial clinical reference data:
   ```bash
   python -m app.db.seed
   ```
6. Start the FastAPI development server:
   ```bash
   uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
   ```

### 3. Start Frontend
1. Open the project root directory in a second terminal:
   ```bash
   npm install
   ```
2. Start the Vite development server on port 3000:
   ```bash
   npm run dev
   ```
3. Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 3. Running Automated Tests

The test suite validates the OpenCV quality gate, PyTorch classification inference, Grad-CAM generation, and the end-to-end clinical workflow.

Run tests using pytest:
```bash
cd backend
pytest tests/ -v
```

---

## 4. End-to-End API Workflow Verification (cURL)

### Step 1: Check System Health
```bash
curl -X GET http://localhost:8000/api/health
```

### Step 2: Upload a Fundus Image
```bash
curl -X POST http://localhost:8000/api/screenings/upload \
  -F "file=@/path/to/retina.jpg" \
  -F "patient_name=Rameshwar Patil" \
  -F "age=58" \
  -F "gender=Male" \
  -F "eye=OD" \
  -F "diabetes_duration=11 years"
```
*Note the returned `screening_id` (e.g., `SCN-2026-A1B2`).*

### Step 3: Run AI Inference & Grad-CAM
```bash
curl -X POST http://localhost:8000/api/screenings/SCN-2026-A1B2/analyze
```

### Step 4: Submit Clinician Review / Confirmation
```bash
curl -X POST http://localhost:8000/api/screenings/SCN-2026-A1B2/review \
  -H "Content-Type: application/json" \
  -d '{
    "decision": "Accept",
    "finalDrLevel": 2,
    "doctorNotes": "Verified microaneurysms along superior temporal arcade. Confirmed moderate NPDR.",
    "reviewerName": "Dr. Vikramaditya Joshi, MS (Ophth)",
    "registrationNumber": "MCI-48920-MH"
  }'
```

### Step 5: Retrieve Official Clinical Tele-Screening Report
```bash
curl -X GET http://localhost:8000/api/screenings/SCN-2026-A1B2/report
```

---

## 5. Medical Safety & Clinical Disclaimer

1. **Intended Use**: RetinaSight AI is a clinical decision-support and triage assistance system designed for rural primary health centers (PHCs).
2. **Regulatory Positioning**: It does **not** provide independent medical prescriptions or autonomous diagnosis.
3. **Doctor in the Loop**: All AI classifications and Grad-CAM visual attention maps must be reviewed and confirmed by a certified ophthalmic practitioner or tele-ophthalmologist.
