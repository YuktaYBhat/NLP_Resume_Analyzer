# NLP Resume Analyzer

A web app that scores resumes against job descriptions. Students can check a resume and see missing skills; recruiters can rank multiple resumes for a role.

## Features

- Upload resumes and job descriptions as PDF, DOCX or TXT (scanned PDFs are not supported)
- ATS-style score with matched skills and improvement suggestions
- Bulk candidate ranking with CSV export
- Student and recruiter accounts

## Scoring

| Factor | Weight |
|---|---|
| Skill match (with synonyms) | 40% |
| Keyword similarity (TF-IDF, cosine) | 35% |
| Experience match | 15% |
| Resume completeness | 10% |

## Tech Stack

- **Backend:** Python, FastAPI, spaCy, scikit-learn, SQLite
- **Frontend:** React, Vite, Tailwind CSS, Recharts

## Run Locally

Backend (http://127.0.0.1:8000):

```bash
cd backend
pip install -r requirements.txt
python -m spacy download en_core_web_sm
python run_backend.py
```

Frontend (http://localhost:5173), in a second terminal:

```bash
cd frontend
npm install
npm run dev
```
