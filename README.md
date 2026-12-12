# 🎓 EduAI

> AI-powered information & learning assistant for institutes, offices, and students.

EduAI centralizes institutional notices, documents, and academic updates into one
intelligent platform. Admins publish verified content, and students/staff get instant,
grounded answers through a RAG-based AI assistant — no hallucinations, no digging
through PDFs.

---

##  Features

### For Institutes & Offices
-  Centralized notice & circular board with AI summaries
-  Document Q&A (upload policies, circulars → ask questions)
-  Workflow automation (leave requests, approvals, reporting)
-  Analytics dashboard (engagement, compliance, trends)

### For Students
-  AI study assistant (notes, explanations, practice questions)
-  Personalized update feed (exams, deadlines, scholarships)
-  Career & course guidance chatbot
-  Subject-specific doubt solving with RAG

### Shared
-  Role-based access control (Admin / Staff / Student)
-  Multilingual support
-  Mobile-first responsive design
-  Grounded AI answers (no hallucination — answers cite source docs)

---

##  Architecture
┌─────────────────────────────────────────────────────────────┐
│ CLIENT LAYER │
│ Next.js Web App │ React Native Mobile │ Admin Panel │
└──────────────────────────────┬──────────────────────────────┘
│ HTTPS / REST
┌──────────────────────────────▼──────────────────────────────┐
│ API GATEWAY (FastAPI) │
│ Auth (JWT/RBAC) │ Rate Limiting │ Request Validation │
└───────┬───────────────────┬───────────────────┬─────────────┘
│ │ │
┌───────▼──────┐ ┌────────▼────────┐ ┌───────▼──────────┐
│ Core API │ │ RAG Service │ │ Notification │
│ (Users, │ │ (Embeddings, │ │ Service │
│ Notices, │ │ Vector Search, │ │ (Email/Push) │
│ Docs, etc.) │ │ LLM Chain) │ │ │
└───────┬──────┘ └────────┬────────┘ └───────┬──────────┘
│ │ │
┌───────▼───────────────────▼───────────────────▼───────────┐
│ DATA LAYER │
│ PostgreSQL │ Qdrant/Pinecone │ Redis │ S3/MinIO │
│ (metadata) │ (vector store) │ (cache) │ (documents) │
└────────────────────────────────────────────────────────────┘
text


---

## 📁 Project Structure

eduai/
├── README.md
├── LICENSE
├── .gitignore
├── .env.example
├── docker-compose.yml
│
├── backend/
│ ├── app/
│ │ ├── main.py # FastAPI entrypoint
│ │ ├── config.py # Settings (Pydantic)
│ │ ├── database.py # DB session
│ │ ├── models/ # SQLAlchemy models
│ │ │ ├── user.py
│ │ │ ├── notice.py
│ │ │ ├── document.py
│ │ │ └── chat.py
│ │ ├── schemas/ # Pydantic schemas
│ │ ├── routers/
│ │ │ ├── auth.py
│ │ │ ├── users.py
│ │ │ ├── notices.py
│ │ │ ├── documents.py
│ │ │ ├── chat.py # RAG endpoint
│ │ │ └── analytics.py
│ │ ├── services/
│ │ │ ├── auth_service.py
│ │ │ ├── rag_service.py # Chunking, embedding, retrieval
│ │ │ ├── llm_service.py # LLM calls
│ │ │ ├── doc_parser.py # PDF/DOCX extraction
│ │ │ └── notification_service.py
│ │ ├── core/
│ │ │ ├── security.py # JWT, password hashing
│ │ │ └── deps.py # Dependencies (get_current_user)
│ │ └── utils/
│ ├── tests/
│ ├── requirements.txt
│ └── Dockerfile
│
├── frontend/
│ ├── src/
│ │ ├── app/ # Next.js App Router
│ │ │ ├── (auth)/
│ │ │ │ ├── login/
│ │ │ │ └── register/
│ │ │ ├── (dashboard)/
│ │ │ │ ├── admin/
│ │ │ │ ├── student/
│ │ │ │ └── layout.tsx
│ │ │ └── page.tsx
│ │ ├── components/
│ │ │ ├── ui/ # Buttons, cards, etc.
│ │ │ ├── chat/ # Chat widget
│ │ │ ├── notices/ # Notice board
│ │ │ └── documents/ # Uploader, list
│ │ ├── lib/
│ │ │ ├── api.ts # API client
│ │ │ ├── auth.ts
│ │ │ └── i18n.ts
│ │ └── styles/
│ ├── package.json
│ └── Dockerfile
│
├── mobile/ # (Phase 2) React Native app
│
├── ai/
│ ├── embeddings/
│ │ └── embedder.py
│ ├── prompts/
│ │ ├── study_assistant.txt
│ │ ├── doc_qa.txt
│ │ └── career_guide.txt
│ └── eval/
│ └── rag_eval.py
│
├── infra/
│ ├── nginx.conf
│ ├── docker/
│ │ ├── postgres/
│ │ ├── qdrant/
│ │ └── redis/
│ └── k8s/
│
└── docs/
├── API.md
├── CONTRIBUTING.md
├── ARCHITECTURE.md
└── ROADMAP.md
