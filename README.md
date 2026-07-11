# CareerLens

An AI powered resume analyzer that matches your resume against a job description.

## Features

- Upload PDF resume
- Paste job description
- TF-IDF cosine similarity match score
- Skill extraction (matching + missing)
- Strengths & improvement suggestions

## Stack

- **Frontend**: Vite + React + TypeScript + Tailwind CSS
- **Backend**: Node.js + Express + TypeScript + Multer
- **AI**: Python (pdfplumber, scikit-learn, spaCy)

## Setup

### 1. Python environment# CareerLens 2

AI-powered resume and job match analytics.

**Live demo:**

---

## What it does

- Upload a PDF resume
- Paste a job description
- Computes TF-IDF cosine similarity match score
- Extracts matched and missing skills
- Generates strengths and improvement suggestions
- Provides plain-English feedback for career fit

---

## Stack

| Layer    | Tech                                    |
| -------- | --------------------------------------- |
| Frontend | React, TypeScript, Vite, Tailwind CSS   |
| Backend  | Node.js, Express, TypeScript, Multer    |
| AI       | Python, pdfplumber, scikit-learn, spaCy |

## Notes

- Frontend typically runs on `http://localhost:5173`
- Backend typically runs on `http://localhost:5000`
- Resume analysis uses Python NLP and TF-IDF scoring to compare resume content with a job posting

### 2. Backend

```bash
cd server
npm install
npm run dev
```

### 3. Frontend

```bash
cd client
npm install
npm run dev
```

Frontend runs on http://localhost:5173  
Backend runs on http://localhost:5000
