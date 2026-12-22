# Intelligent Healthcare Document Assistant

An end-to-end medical document processing system providing multi-format text extraction with OCR fallback, clinical document classification, biomedical entity recognition, summarization, risk & drug-interaction decision support, Qdrant-backed RAG Q&A, multilingual translation, annotations, and PDF report generation — exposed through both a **Streamlit** dashboard and a **FastAPI** REST service.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?logo=qdrant&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![spaCy](https://img.shields.io/badge/spaCy-09A3D5?logo=spacy&logoColor=white)
![Transformers](https://img.shields.io/badge/%F0%9F%A4%97%20Transformers-FFD21E)

> **Disclaimer:** For educational and development use only. This software is not a certified medical device or clinical diagnostic tool, and no HIPAA Business Associate Agreement (BAA) is configured for external LLM/vector API calls.

---

## Overview

The application processes digital and scanned healthcare documents through a multi-stage NLP pipeline (`pipeline.py`) and serves results through two synchronized interfaces sharing local storage folders:

1. **Interactive Dashboard (`app.py`)** — A phase-organized Streamlit UI with Plotly charts, multi-file image uploads (combined in page order), interactive Q&A, translation, annotations, semantic search, and PDF downloads.
2. **REST API (`api.py`)** — A FastAPI backend exposing the same ingestion, RAG, translation, library management, and PDF report capabilities for programmatic integration.

---

## Key Features

- **Multi-Format Ingestion & OCR Fallback:** Accepts `.pdf`, `.docx`, `.jpg`, `.jpeg`, and `.png`. Supports multi-file uploads in Streamlit to combine multi-page photos into a single document, using `pdfplumber` / `pypdfium2` / `python-docx` with `pytesseract` (`tesseract-ocr`) OCR fallback for scanned files.
- **Text Cleaning & Statistics:** Normalizes extracted text, saves cleaned text snapshots (`extracted_text/`), and computes token, character, and sentence statistics via NLTK (`punkt`, `punkt_tab`).
- **Document Classification & Specialty Extraction:** Classifies documents across `Discharge Summary`, `General Medicine`, `Laboratory Report`, `Radiology Report` (MRI/CT), and `Cardiology Report`, routing each type to its corresponding structured extractor.
- **Biomedical NER:** Runs both `spaCy` (`en_core_web_sm`) and HuggingFace `transformers` medical entity extraction with post-processing.
- **Clinical Summarization & Decision Support:** Generates structured summaries, computes overall risk (`Low` / `Moderate` / `High`), flags clinical risk indicators, and identifies drug interactions and guideline referrals.
- **Multi-Document RAG & Semantic Search:** Embeds and indexes documents into Qdrant (`sentence-transformers` + `qdrant-client`) for document-scoped Q&A and cross-document semantic search, with deletion support (`DELETE /api/documents/{document_id}` and Phase 10 UI).
- **Multilingual Medical Translation:** Translates documents into `English`, `Hindi`, `Kannada`, `Tamil`, `Telugu`, `Malayalam`, `Marathi`, `Bengali`, and `Gujarati` while preserving clinical terminology and dosages.
- **Annotations & PDF Reports:** Supports severity-flagged clinical annotations (`Critical`, `Important`, etc.) and generates downloadable PDF reports via ReportLab.

---

## Repository Structure

```text
.
├── api.py                             # FastAPI REST API server (port 8000)
├── app.py                             # Streamlit interactive dashboard (port 8501)
├── pipeline.py                        # Shared ingestion & Phases 1-6 pipeline logic
├── classifier_evaluation_results.csv  # Evaluation results across 180 MTSamples records
├── requirements.txt                   # Python dependencies
├── Dockerfile.api                     # Container image for FastAPI service
├── Dockerfile.streamlit               # Container image for Streamlit UI
├── docker-compose.yml                 # Multi-container setup sharing runtime volumes
├── .dockerignore                      # Docker build exclusions
└── .gitignore                         # Ignores venv/, .env, caches, uploads/, .qdrant/, etc.
```

> **Note on `src/` package:** `app.py`, `api.py`, and `pipeline.py` import internal modules under `src/` (`src.extraction`, `src.processors`, `src.nlp`, `src.clinical`, `src.reports`, `src.search`, and `src.storage`). Those `src/` modules are not included in this repository checkout and must be supplied before running the application or building the containers.

---

## Application Phases (`app.py`)

| Phase | Section | Capabilities |
|---|---|---|
| Home | Upload Document | Upload `.pdf`, `.docx`, `.jpg`, `.jpeg`, `.png` (single or multi-page images) |
| Phase 1 | PDF Processing | Upload status, extraction method, raw extracted text |
| Phase 2 | Text Cleaning & Statistics | Word/character/sentence metrics and cleaned text view |
| Phase 3 | Classification & Extraction | Document class, spaCy & biomedical NER, structured clinical fields |
| Phase 4 | Summarization | Generated clinical summary |
| Phase 5 | Interactive Q&A (RAG) | Qdrant indexing status and document-grounded question answering |
| Phase 6 | Risk & Decision Support | Overall risk level and interactive risk breakdown |
| Phase 7 | Dashboard | Plotly overview charts, pipeline status, and metadata |
| Phase 8 | OCR Support | Normal vs. scanned PDF/image OCR workflow details |
| Phase 9 | Multilingual Translation | Translation across 9 supported languages |
| Phase 10 | Document Library & Search | List, delete, and semantically search across indexed documents |
| Phase 12 | Enhanced Decision Support | Drug interaction alerts and clinical referrals |
| Phase 13 | Downloadable PDF Reports | Generate and download combined clinical PDF reports |
| Phase 14 | Annotations & Flagging | Add, summarize, and manage flagged section annotations |
| Raw Data | Raw & Structured Data | Inspect underlying raw text and extracted JSON structures |

---

## REST API Endpoints (`api.py`)

Interactive OpenAPI/Swagger documentation is available at `http://localhost:8000/docs` when the API server is running.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Health check (`{"status": "ok"}`) |
| `POST` | `/api/documents/upload` | Upload a document and run extraction, classification, summarization, RAG indexing, and decision support |
| `GET` | `/api/documents` | List all documents indexed in the library |
| `GET` | `/api/documents/{document_id}` | Retrieve stored processing results for a document |
| `DELETE` | `/api/documents/{document_id}` | Delete a document from both the search library and local storage |
| `POST` | `/api/documents/{document_id}/ask` | Ask a RAG question (`{"question": "..."}`) against a processed document |
| `POST` | `/api/documents/{document_id}/translate` | Translate document text (`{"target_language": "..."}`) |
| `GET` | `/api/documents/{document_id}/report` | Generate and download a PDF clinical report |

---

## Getting Started

### Prerequisites

- **Python 3.11** (matching the container runtime; 3.10+ compatible)
- **Tesseract OCR** (`tesseract-ocr` system binary on `PATH` for `pytesseract`)
- **Groq API key** and **Qdrant URL / API key**
- **Docker & Docker Compose** (optional, for containerized deployment)

### Environment Variables

Create a `.env` file in the project root (ignored by `.gitignore`):

```env
GROQ_API_KEY=your_groq_api_key
QDRANT_URL=your_qdrant_url
QDRANT_API_KEY=your_qdrant_api_key
```

### Local Installation & Run

```bash
git clone https://github.com/Shivansh07-stack/Healthcare-Intelligent-Document-Assistent.git
cd Healthcare-Intelligent-Document-Assistent
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

Start the FastAPI server (`http://localhost:8000`):

```bash
uvicorn api:app --reload --port 8000
```

Start the Streamlit UI (`http://localhost:8501`):

```bash
streamlit run app.py
```

### Docker Compose Deployment

`docker-compose.yml` builds `Dockerfile.api` and `Dockerfile.streamlit`, injects `.env`, and mounts shared directories (`./uploads`, `./extracted_text`, `./annotations`, `./api_documents`) across both services:

```bash
docker compose up --build
```

- Streamlit Dashboard: `http://localhost:8501`
- FastAPI Service & Docs: `http://localhost:8000/docs`

---

## Classifier Evaluation Summary

`classifier_evaluation_results.csv` records a baseline evaluation of the document classifier across **180** MTSamples records (`83 / 180` correct, **46.1%** accuracy):

| Expected Label | Correct / Total |
|---|---|
| Radiology Report | 23 / 30 |
| Discharge Summary | 14 / 30 |
| General Medical Document | 27 / 60 |
| General Medicine | 12 / 30 |
| Cardiology Report | 7 / 30 |

---

## Tech Stack

- **Web & API:** Streamlit (`>=1.35`), FastAPI (`>=0.111`), Uvicorn (`>=0.30`), Pydantic, Plotly (`>=5.22`), Pandas (`>=2.2`)
- **Document & OCR Processing:** `pdfplumber`, `pypdfium2`, `pytesseract` (`tesseract-ocr`), `python-docx`
- **NLP, Embeddings & LLM:** `transformers`, `torch`, `spacy` (`en_core_web_sm`), `sentence-transformers`, `nltk`, `sentencepiece`, `groq`
- **Vector Store & Reports:** `qdrant-client`, `reportlab`
- **Deployment:** Docker, Docker Compose

---

## Limitations

- **Research / Educational Scope:** Outputs (summaries, NER entities, risk flags, drug interactions, referrals) are not clinically validated and must not be used for medical decision-making.
- **Compliance:** External API calls (Groq / Qdrant) are not backed by a HIPAA BAA in this setup; only de-identified or synthetic documents should be used.
- **Classification Accuracy:** The baseline rule-based classifier shows notable confusion across overlapping specialties (`46.1%` overall on the 180-record evaluation CSV), especially in Cardiology Report and General Medicine categories.

---
