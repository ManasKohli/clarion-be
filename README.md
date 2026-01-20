# Clarion Backend 🏢✨  
**AI-powered clarity for rental properties**

Clarion is an AI-first property intelligence platform designed to help landlords understand, manage, and de-risk their rental properties — starting with leases and documents.

This repository contains the **FastAPI backend** for the Clarion MVP.

---

## 🧠 What Clarion Solves

Rental property owners often struggle with:
- Long, confusing lease documents
- Missed deadlines and obligations
- Hidden risks buried in PDFs
- Scattered property information across tools

Clarion brings **clarity** by combining document analysis, AI Q&A, and structured property data in one place.

> Think: *Harvey AI for real estate — starting B2C, built to scale B2B.*

---

## 🚀 MVP Features

- 🔐 User authentication (JWT-based)
- 🏠 Property management (CRUD)
- 📄 Lease & document upload
- 🧠 AI-powered lease Q&A
- ⚠️ Risk & clause detection (rules + AI)
- 📅 Lease timelines & key dates
- 📊 Structured summaries of unstructured PDFs

---

## 🗂️ Project Structure
clarion-be/
│
├── app/
│   ├── main.py                 # FastAPI entry point
│   │
│   ├── api/                    # API route definitions
│   │   ├── auth.py
│   │   ├── properties.py
│   │   ├── documents.py
│   │   ├── chat.py
│   │   └── health.py
│   │
│   ├── core/                   # App-wide config & security
│   │   ├── config.py
│   │   └── security.py
│   │
│   ├── db/                     # Database setup
│   │   ├── base.py
│   │   ├── session.py
│   │   └── init_db.py
│   │
│   ├── models/                 # SQLAlchemy models (DB tables)
│   │   ├── user.py
│   │   ├── property.py
│   │   ├── document.py
│   │   └── lease_summary.py
│   │
│   ├── schemas/                # Pydantic schemas (API I/O)
│   │   ├── user.py
│   │   ├── property.py
│   │   ├── document.py
│   │   └── chat.py
│   │
│   ├── services/               # Business & AI logic
│   │   ├── ai_service.py
│   │   ├── document_parser.py
│   │   ├── risk_engine.py
│   │   └── timeline.py
│   │
│   ├── utils/                  # Helper utilities
│   │   ├── file_storage.py
│   │   └── text_extraction.py
│   │
│   └── tests/                  # Backend tests
│
├── migrations/                 # Alembic migrations (future)
├── venv/                       # Local virtual environment (ignored)
├── .env                        # Environment variables (ignored)
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md

---

## ⚙️ Tech Stack

- **Framework:** FastAPI
- **Language:** Python 3.11
- **Database:** PostgreSQL (SQLite optional for dev)
- **ORM:** SQLAlchemy
- **Validation:** Pydantic
- **Auth:** JWT
- **AI:** LLM integration (OpenAI / Gemini)
- **Infra:** Docker & Docker Compose

---

## 🔐 Environment Variables

Create a `.env` file at the project root:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/clarion
JWT_SECRET=supersecretkey
AI_API_KEY=your_ai_api_key


## 🐍 Local Development (venv)
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload

Open API docs:
http://localhost:8000/docs


🐳 Running with Docker
docker-compose up --build

API will be available at:
http://localhost:8000


🧠 AI Architecture (High-Level)
Clarion’s AI logic lives in app/services/:


Document parsing: PDF → text → structure


LLM Q&A: Natural language lease questions


Risk engine: Flags risky or uncommon clauses


Timeline engine: Extracts key dates & obligations


All AI logic is decoupled from API routes and database models.

⚠️ Disclaimer
Clarion provides informational insights only
It does not provide legal advice.

📈 Roadmap


 Core backend architecture


 Auth & property models


 Document upload & AI Q&A


 Risk scoring & alerts


 Notifications & reminders


 Frontend integration


 B2B expansion (firms & PMs)



👋 About
Clarion is an early-stage project exploring how AI can bring clarity, confidence, and structure to real estate ownership.
Built with scalability in mind — from individual landlords to enterprise users.

---

If you want next, I can:
- Make an **investor-facing README**
- Write **API endpoint documentation**
- Add **architecture diagrams**
- Tighten language for a **demo or pitch**

Just say the word 🚀

