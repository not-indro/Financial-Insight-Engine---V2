# 🤖 Financial Insight Engine — V2

> **Enterprise-grade RAG system for intelligent financial analysis, powered by a hybrid LLM strategy with a fine-tuned Phi-3 model and Google Gemini Pro.**

---

## � Preview

![Financial Insight Engine Interface](Financial%20Analyst%20Assistant%20App.png)

The web interface provides secure authentication, multi-conversation management, and real-time AI-powered chat for financial analysis queries.

---

## ✨ Highlights

| Capability | Details |
|---|---|
| **Architecture** | Microservices backend with FastAPI, domain-driven design, JWT auth, multi-user support |
| **Hybrid LLMs** | Fine-tuned Phi-3 3.8B for financial generation + Gemini Pro for query analysis & reasoning |
| **RAG Pipeline** | LangGraph orchestration · Hybrid retrieval (ChromaDB + BM25) · CrossEncoder reranking · Semantic caching |
| **Infrastructure** | Docker Compose · PostgreSQL · Redis · PgBouncer connection pooling · GPU acceleration |
| **Observability** | End-to-end tracing & monitoring via LangSmith |
| **Concurrency** | Thread-safe GPU resource locking for multi-user performance |

---

## 📊 Model Evaluation

Evaluated using the **Ragas** framework, comparing the fine-tuned Phi-3 model against the base model on a curated financial Q&A dataset.

| Metric | Fine-Tuned | Base | Δ |
|---|---|---|---|
| **Faithfulness** | 0.9458 | 0.8072 | **+17.2%** |
| **Answer Correctness** | 0.5448 | 0.5911 | −7.9% |
| **Answer Relevancy** | 0.9689 | 0.9689 | — |
| **Context Precision** | 1.0000 | 0.9167 | **+9.1%** |
| **Context Recall** | 0.4444 | 0.4444 | — |

> The fine-tuned model shows notable gains in **faithfulness** and **context precision** — critical metrics for financial analysis where accuracy is paramount.

---

## 🏗️ Architecture Overview

### Core Services

| Service | Responsibility |
|---|---|
| **Authentication** | JWT-based user management, bcrypt hashing, secure sessions |
| **Conversation** | Multi-user conversation CRUD, auto-naming, history management |
| **Assistant** | RAG pipeline orchestration via LangGraph with async/sync hybrid processing |
| **Model** | Thread-safe ML model management, GPU locking, inference caching |
| **Retrieval** | Hybrid search (semantic + keyword) with document reranking |
| **Cache** | Redis-based semantic caching with configurable similarity & TTL |

### Database Layer

| Component | Role |
|---|---|
| **PostgreSQL** | Primary store for users, conversations, LangGraph checkpoints |
| **PgBouncer** | Connection pooling with session-level pooling |
| **Redis** | High-performance semantic cache & session management |
| **Alembic** | Schema versioning & migration management |

### Hybrid LLM Strategy

The system pairs two models for optimal performance:

**Google Gemini Pro** — *Query Analysis & Reasoning*
- User intent analysis & query decomposition
- Conversation context resolution
- Structured metadata extraction via Pydantic
- Temperature-controlled deterministic outputs

**Fine-Tuned Phi-3** — *Domain-Specific Generation*
- Context-grounded financial response generation
- Professional financial terminology
- 4-bit quantized local inference (Unsloth-optimized)
- Privacy-preserving — no external API dependency for sensitive data

### LangGraph Workflow

![LangGraph Workflow](Financial%20Analyst%20Assistant%20Graph.png)

```
Query Construction → Cache Check → Hybrid Retrieval → Reranking → Generation → Cache Storage
```

1. **Query Construction** — Gemini-powered intent analysis with conversation context
2. **Semantic Cache Check** — Redis similarity search with threshold-based cache hits
3. **Hybrid Retrieval** — Parallel semantic (ChromaDB) + keyword (BM25) search
4. **Document Reranking** — CrossEncoder relevance scoring & top-k selection
5. **Answer Generation** — Fine-tuned Phi-3 inference with context grounding
6. **Response Caching** — Auto-cache responses for future similarity matching

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| **API** | FastAPI, JWT, Pydantic Settings |
| **Database** | PostgreSQL, PgBouncer, Redis, Alembic |
| **ML / AI** | Fine-tuned Phi-3, Gemini 1.5 Pro, PyTorch, CUDA, Unsloth |
| **Retrieval** | ChromaDB, BM25, CrossEncoder |
| **Orchestration** | LangGraph, LangSmith |
| **Infrastructure** | Docker, Docker Compose |
| **Evaluation** | Ragas framework |

---

## 📋 Prerequisites

### Hardware
- NVIDIA GPU with CUDA 12.1+ and ≥ 6 GB VRAM
- 16 GB RAM minimum
- 10 GB+ available storage

### Software
- Python 3.11+
- Docker & Docker Compose
- Git
- CUDA Toolkit 12.1+

### API Keys
- **Google AI Studio** — Gemini Pro access
- **LangSmith** — Observability & tracing
- **SEC EDGAR API** — Notebook data pipeline
- **OpenRouter** — Evaluation pipeline
- **Hugging Face** — Model access

---

## 🚀 Getting Started

### 1 — Clone the Repository

```bash
git clone https://github.com/not-indro/Financial-Insight-Engine---V2.git
cd Financial-Insight-Engine---V2
```

### 2 — Set Up Python Environment

```bash
python -m venv venv

# Activate
source venv/bin/activate        # macOS / Linux
# .\\venv\\Scripts\\activate      # Windows

pip install -r requirements.txt
```

### 3 — Configure Environment Variables

```bash
cp .env.example .env
```

Open `.env` and fill in your API keys and secrets.

### 4 — Data Pipeline & Model Preparation

Run the notebooks in sequence:

| # | Notebook | Purpose |
|---|---|---|
| 1 | `Data/Knowledge_Base_Construction.ipynb` | Downloads SEC 10-K filings, creates ChromaDB vector store & BM25 index |
| 2 | `Data/Fine-Tuning_Phi-3_for_Financial_QA_with_Unsloth.ipynb` | Fine-tunes Phi-3 with LoRA adapters & 4-bit quantization |
| 3 | `Data/RAG_Pipeline_Evaluation.ipynb` | Evaluates RAG pipeline using Ragas (fine-tuned vs. base model) |

### 5 — Deploy with Docker

```bash
# Build and start all services
docker-compose up -d --build

# Verify everything is healthy
docker-compose ps

# Watch logs
docker-compose logs -f
```

### 6 — Initialize Database

```bash
docker-compose exec app alembic upgrade head
```

### 7 — Access the Application

| Endpoint | URL |
|---|---|
| **Web UI** | `http://localhost:8000` |
| **API Docs** | `http://localhost:8000/docs` |
| **Health Check** | `http://localhost:8000/health` |

| Service | Port |
|---|---|
| FastAPI | 8000 |
| PostgreSQL | 5432 |
| PgBouncer | 6432 |
| Redis | 6379 |

---

## 🔧 Management Commands

```bash
# Stop all services
docker-compose down

# Stop + remove volumes
docker-compose down -v

# Restart a single service
docker-compose restart app

# Monitor resource usage
docker stats
```

---

## 📁 Project Structure

```
├── app/                     # FastAPI application source
│   ├── assistant/           # RAG pipeline & AI services
│   ├── authentication/      # JWT authentication system
│   ├── conversation/        # Multi-user conversation management
│   ├── core/                # Shared models & schemas
│   ├── db/                  # Database config & sessions
│   ├── helpers/             # Utilities & settings
│   └── main.py              # Application entry point
├── web-ui/                  # Frontend interface
│   ├── css/                 # Stylesheets
│   ├── js/                  # Application logic
│   ├── static/              # Static assets
│   └── index.html           # HTML entry point
├── Data/                    # Data processing & model storage
│   ├── chroma_db/           # (Generated) Vector database
│   ├── phi3_finetuned_model/# (Generated) Fine-tuned model
│   ├── bm25_retriever.pkl   # (Generated) BM25 index
│   └── *.ipynb              # Pipeline notebooks
├── migrations/              # Alembic DB migrations
├── docker-compose.yml       # Service orchestration
├── Dockerfile               # Container definition
├── requirements.txt         # Python dependencies
├── alembic.ini              # Migration config
├── .env.example             # Environment template
└── README.md                # This file
```

---

## 🔒 Security

- **Authentication** — Production-grade JWT with secure token handling
- **Authorization** — User-scoped conversation access control
- **Data Privacy** — Local model inference keeps sensitive financial data on-premise
- **API Security** — CORS configuration, rate limiting, input validation
- **Secret Management** — Environment-based config with Pydantic validation
- **Database Security** — Connection pooling with auth & encrypted connections

---

## 📄 License

This project is available for personal and educational use.

---

<p align="center">
  Built with ❤️ using FastAPI, LangGraph, and Fine-Tuned Phi-3
</p>