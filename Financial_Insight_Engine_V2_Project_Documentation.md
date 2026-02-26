# Financial Insight Engine — V2
## Complete Project Documentation & Interview Preparation Guide

---

# PART 1: PROJECT OVERVIEW

## 1.1 What Is This Project?

Financial Insight Engine V2 is a **production-ready, enterprise-grade Retrieval-Augmented Generation (RAG) system** designed for intelligent financial analysis. It provides AI-powered analysis of the latest SEC 10-K filings from five major technology companies — Apple (AAPL), Microsoft (MSFT), Google/Alphabet (GOOG), Amazon (AMZN), and Meta (META).

The system features a **hybrid LLM architecture**: a locally-hosted, fine-tuned **Phi-3 3.8B** model for domain-specific financial response generation and **Google Gemini Pro** for intelligent query understanding and reasoning. Users interact through a web-based chat interface with multi-conversation support, secure authentication, and real-time AI responses.

## 1.2 What Problem Does It Solve?

Analyzing SEC 10-K filings is a time-intensive task that requires financial expertise. These filings are dense, often exceeding 100+ pages, and contain critical information about a company's risk factors, management discussions, and financial position.

This system allows users to:
- Ask natural language questions about any of the five tech companies' 10-K filings
- Get AI-generated, context-grounded answers with professional financial terminology
- Maintain multiple conversation threads for different research topics
- Benefit from semantic caching that makes repeated or similar queries near-instant

## 1.3 Who Is It For?

Financial analysts, investment professionals, researchers, students, and anyone who needs to quickly extract insights from complex SEC filings without reading hundreds of pages of regulatory documents.

---

# PART 2: WHAT I BUILT — DETAILED TECHNICAL BREAKDOWN

## 2.1 System Architecture (Microservices Design)

I designed the backend using a **microservices-style architecture** with FastAPI, following **domain-driven design** (DDD) principles. The application is decomposed into six core services, each with a single responsibility:

### Authentication Service
- Implemented **JWT (JSON Web Token)** authentication with bcrypt password hashing
- Built a complete user lifecycle: registration, login, and logout endpoints
- Created a `get_current_user` dependency using FastAPI's dependency injection to protect all API routes
- Used the `python-jose` library for JWT encoding/decoding
- Implemented bearer token scheme via FastAPI's `HTTPBearer` security

### Conversation Service
- Built full **CRUD** (Create, Read, Update, Delete) operations for conversations
- Each conversation is tied to a user via a foreign key, enabling multi-user isolation
- Implemented **auto-naming**: when a user starts a new chat, the first message is sent to Gemini to generate a concise 4-word title (capped via `max_output_tokens=20`)
- Conversations support renaming via PATCH endpoint and deletion via DELETE endpoint
- On conversation deletion, I also clean up the associated LangGraph checkpoint data from PostgreSQL using raw SQL via `psycopg`

### Assistant Service (RAG Pipeline)
- This is the core intelligence of the system — a **LangGraph-orchestrated workflow** that processes user queries through multiple nodes
- Designed as a `StateGraph` with typed state (`FinancialAnalysisState`) flowing through the pipeline
- Implemented conditional edges (cache hit/miss) for optimal efficiency
- The entire synchronous pipeline runs in a **worker thread** via `asyncio.to_thread()` to keep FastAPI's async event loop non-blocking

### Model Service
- Manages all ML model operations: Phi-3 (local), Gemini (cloud), and CrossEncoder (reranking)
- Implements **thread-safe GPU access** using `threading.Lock()` for both Phi-3 inference and document reranking — this prevents race conditions when multiple users hit the system concurrently
- Phi-3 is loaded with **4-bit quantization** using Unsloth's `FastLanguageModel` for memory-efficient inference
- Gemini is initialized with all safety settings disabled for unrestricted financial content analysis
- Structured output from Gemini is enforced using `.with_structured_output(QueryConstruct)`, which leverages Pydantic models

### Retrieval Service
- Implements **hybrid search**: combining semantic search (ChromaDB vector store) with keyword search (BM25)
- Semantic search uses the `BAAI/bge-small-en-v1.5` embedding model via FastEmbed
- Results from both search strategies are **deduplicated** by content to avoid redundancy
- ChromaDB queries support metadata filtering (by company ticker and document category)

### Cache Service
- Built a **semantic caching layer** using Redis with vector search capabilities (`langchain-redis`)
- Queries are embedded and compared against cached queries using cosine similarity
- Cache hit threshold is set to **0.90** — meaning if a new query is ≥90% similar to a cached query, the cached response is returned instantly
- Cache entries have a **24-hour TTL** (`3600 * 24` seconds) for freshness

## 2.2 The RAG Pipeline (LangGraph Workflow)

The pipeline flows through these nodes:

```
User Query → Query Construction → Cache Check → [Cache Hit? → Return] → Hybrid Retrieval → Reranking → Answer Generation → Cache Storage → Return
```

### Node 1: Query Construction
- Takes the user's raw query and recent conversation context (last 2–3 messages)
- Sends both to **Gemini** with a carefully crafted system prompt
- Gemini returns a `QueryConstruct` Pydantic object containing:
  - `filter`: extracted company ticker (e.g., "AAPL") and category (e.g., "risks")
  - `refined_query`: a rewritten, self-contained question optimized for vector search
- This resolves pronouns and follow-up questions (e.g., "What about their risks?" → "What are the risk factors mentioned in Apple's 10-K filing?")

### Node 2: Cache Check
- Embeds the `refined_query` and performs a similarity search against Redis
- If similarity ≥ 0.90, returns the cached response immediately (skips retrieval and generation)
- If miss, continues to retrieval

### Node 3: Hybrid Retrieval
- **Semantic Search**: Queries ChromaDB with the refined query and optional metadata filter, returning top-3 documents
- **Keyword Search**: Queries the BM25 index with the same query, returning top-3 documents
- Results are combined and deduplicated by content

### Node 4: Document Reranking
- All retrieved documents are passed through a **CrossEncoder** (`ms-marco-MiniLM-L-6-v2`)
- The CrossEncoder scores each (query, document) pair for relevance
- Top-2 documents are selected for context

### Node 5: Answer Generation
- The top-2 documents are concatenated as context
- The user's original query + context are formatted into a chat template
- **Fine-tuned Phi-3** generates the response locally on the GPU
- Inference runs with `torch.no_grad()` for memory efficiency
- The response is cleaned (strip special tokens) and returned

### Node 6: Cache Storage
- The refined query and generated answer are stored in Redis for future cache hits

## 2.3 The Hybrid LLM Strategy

I chose a **dual-LLM architecture** for deliberate performance optimization:

**Google Gemini Pro (Cloud)** handles:
- Query understanding and decomposition — this requires broad language understanding
- Structured output generation — Gemini reliably produces Pydantic-compatible JSON
- Conversation title generation — a lightweight task that benefits from Gemini's general knowledge

**Fine-Tuned Phi-3 3.8B (Local)** handles:
- Financial response generation — this is the domain-specific task
- The model was fine-tuned on a curated financial Q&A dataset with LoRA adapters
- Runs locally with 4-bit quantization, meaning sensitive financial data never leaves the server
- Provides consistent financial terminology and professional tone

This separation means the expensive cloud API is only used for lightweight reasoning tasks, while the heavy-lifting generation runs locally for free after initial setup.

## 2.4 Data Pipeline (Jupyter Notebooks)

### Knowledge Base Construction
- Downloads SEC 10-K filings using the SEC EDGAR API
- Processes filings for five companies: AAPL, MSFT, GOOG, AMZN, META
- Chunks documents with optimized size and overlap settings
- Creates a **ChromaDB** vector store with embeddings from `BAAI/bge-small-en-v1.5`
- Builds a **BM25** keyword search index and serializes it as a pickle file

### Model Fine-Tuning
- Fine-tuned the **Phi-3 3.8B** model using **Unsloth** for efficient training
- Applied **LoRA (Low-Rank Adaptation)** adapters to reduce trainable parameters
- Trained on a curated financial Q&A dataset specifically crafted for this domain
- Exported the model with **4-bit quantization** for deployment-ready inference

### RAG Pipeline Evaluation
- Used the **Ragas** evaluation framework to benchmark the pipeline
- Compared the fine-tuned model against the base Phi-3 model on:
  - Faithfulness (+17.2% improvement)
  - Answer Correctness
  - Answer Relevancy
  - Context Precision (+9.1% improvement)
  - Context Recall

## 2.5 Database Architecture

### PostgreSQL
- Primary database for storing `users` and `conversations` tables
- Also stores **LangGraph checkpoint data** (`checkpoints` and `checkpoint_writes` tables) — this enables conversation persistence across server restarts
- Schema managed via **Alembic** migrations for version control

### PgBouncer
- Connection pooling middleware sitting between the app and PostgreSQL
- Configured with **session-level pooling**, max 1000 client connections, and 100 max DB connections
- Prevents connection exhaustion under concurrent load

### Redis (with Vector Search)
- Runs `redis/redis-stack` image which includes the **RediSearch** module for vector similarity search
- Stores semantic cache entries with embeddings + metadata (the cached response text)
- Cosine distance metric for similarity matching

## 2.6 Production Infrastructure

### Docker Compose Orchestration
The entire stack runs as four containerized services:
1. **app** — FastAPI application with NVIDIA GPU passthrough
2. **postgres** — PostgreSQL 16 with health checks
3. **redis** — Redis Stack with health checks
4. **pgbouncer** — PgBouncer connection pooler

### GPU Acceleration
- The Docker Compose file includes NVIDIA GPU reservation (`driver: nvidia, count: 1, capabilities: [gpu]`)
- The Dockerfile is based on `nvidia/cuda:12.1.1-runtime-ubuntu22.04`
- PyTorch is installed with CUDA 12.1 support

### Service Dependencies
- The app service waits for `postgres` (healthy) and `redis` (healthy) before starting
- PgBouncer waits for `postgres` health before starting
- All services are on a shared Docker bridge network (`financial-analyst-net`)

## 2.7 Frontend (Web UI)

- Built with vanilla **HTML, CSS, and JavaScript** (no framework)
- Uses the **Inter** font from Google Fonts for clean typography
- Features:
  - Authentication screen (login/register toggle)
  - Multi-conversation sidebar with create, rename (context menu), and delete
  - Real-time chat interface with user/AI message bubbles
  - Modal dialogs for conversation renaming
- Communicates with the FastAPI backend via REST API calls with JWT bearer tokens

## 2.8 Configuration Management

- All settings are managed via a `.env` file
- Loaded at runtime using **Pydantic Settings** (`pydantic_settings.BaseSettings`)
- Configuration is type-safe and validated — invalid or missing environment variables cause a startup error immediately
- Includes database URLs, API keys, JWT secrets, and LangSmith tracing settings

---

# PART 3: MODEL EVALUATION RESULTS

| Metric | Fine-Tuned Phi-3 | Base Phi-3 | Change |
|---|---|---|---|
| Faithfulness | 0.9458 | 0.8072 | **+17.2%** |
| Answer Correctness | 0.5448 | 0.5911 | −7.9% |
| Answer Relevancy | 0.9689 | 0.9689 | — |
| Context Precision | 1.0000 | 0.9167 | **+9.1%** |
| Context Recall | 0.4444 | 0.4444 | — |

**Key Takeaways:**
- The fine-tuned model is significantly more **faithful** (less hallucination) — critical for financial analysis
- Context precision is perfect (1.0), meaning every retrieved context used in generation was relevant
- The slight drop in answer correctness is a trade-off for the much higher factual grounding

---

# PART 4: PROBABLE INTERVIEW QUESTIONS & ANSWERS

## Section A: Project Overview & Motivation

### Q1: Can you give a brief overview of this project?
**A:** Financial Insight Engine V2 is a production-ready RAG (Retrieval-Augmented Generation) system that lets users ask natural language questions about SEC 10-K filings from five major tech companies — Apple, Microsoft, Google, Amazon, and Meta. It uses a hybrid LLM strategy: Google Gemini for query understanding and a fine-tuned Phi-3 3.8B model running locally for generating domain-specific financial responses. The entire system is containerized with Docker Compose and includes PostgreSQL, Redis caching, JWT authentication, and LangGraph workflow orchestration.

### Q2: Why did you choose to build a RAG system instead of just using an LLM directly?
**A:** LLMs alone suffer from hallucination and lack real-time knowledge. SEC filings are factual documents — we can't afford inaccurate answers. RAG grounds the model's responses in actual retrieved documents, dramatically reducing hallucination. My evaluation showed that the fine-tuned model achieved 0.9458 faithfulness score, meaning 94.5% of generated claims were supported by the provided context. Without RAG, the model would fabricate financial figures.

### Q3: Why these five companies specifically?
**A:** I focused on the five largest technology companies (Apple, Microsoft, Google, Amazon, Meta) because they represent a significant portion of the market and their 10-K filings cover diverse risk factors and business segments. It also made the dataset manageable for fine-tuning while still being comprehensive enough to demonstrate the system's capabilities.

### Q4: What would you do differently if you were to rebuild this project?
**A:** I would consider adding streaming responses using Server-Sent Events (SSE) for a better user experience, implement a proper token blocklist in Redis for JWT invalidation, add rate limiting at the API level, expand the knowledge base to more companies and filing types (10-Q, 8-K), and potentially use a larger model like Phi-3-medium or Llama-3 for even better generation quality.

---

## Section B: RAG Pipeline & Architecture

### Q5: Walk me through the RAG pipeline step by step.
**A:** The pipeline has six nodes orchestrated by LangGraph:
1. **Query Construction**: Gemini analyzes the user's query with conversation context, resolves pronouns, and produces a refined query optimized for vector search, plus extracted metadata filters (company ticker, filing category).
2. **Cache Check**: The refined query is embedded and compared against Redis semantic cache. If similarity ≥ 0.90, the cached response is returned immediately.
3. **Hybrid Retrieval**: On a cache miss, we run parallel semantic search (ChromaDB) and keyword search (BM25), then deduplicate results.
4. **Reranking**: A CrossEncoder model rescores all documents for relevance and selects the top 2.
5. **Answer Generation**: The fine-tuned Phi-3 generates a response using the top documents as context.
6. **Cache Storage**: The query-response pair is cached in Redis for future use.

### Q6: Why did you use hybrid retrieval (semantic + keyword) instead of just semantic search?
**A:** Semantic search excels at understanding meaning and context, but it can miss exact keyword matches — especially important for financial terms, company names, and specific metrics. BM25 keyword search catches these exact matches. By combining both and deduplicating, I get the best of both worlds: semantic understanding plus precise keyword matching. This is a well-established pattern in production RAG systems.

### Q7: What is a CrossEncoder and why did you use it for reranking?
**A:** A CrossEncoder takes a (query, document) pair as input and outputs a single relevance score. Unlike bi-encoders (which embed query and document separately), CrossEncoders process both together, allowing deeper interaction modeling. This makes them more accurate for relevance scoring but slower. I use it as a second-stage reranker on a small set (6 documents max) returned by the hybrid retrieval, so the speed trade-off is negligible. I selected `ms-marco-MiniLM-L-6-v2` because it's lightweight yet effective.

### Q8: How does your semantic caching work?
**A:** I use Redis with the RediSearch module for vector-based similarity search. When a new query comes in, I embed it using the same `BAAI/bge-small-en-v1.5` model and search Redis for the most similar cached query. If the cosine similarity is ≥ 0.90 (my threshold), I return the cached response, completely bypassing retrieval and generation. Cached entries have a 24-hour TTL to prevent stale responses. This dramatically reduces latency for frequently asked or rephrased questions.

### Q9: Why did you choose LangGraph over a simple sequential pipeline?
**A:** LangGraph gives me three critical advantages: (1) **Conditional routing** — I use it to skip retrieval and generation entirely on cache hits, (2) **State management** — the typed `FinancialAnalysisState` ensures type safety and clarity as data flows through nodes, and (3) **Persistence** — LangGraph's PostgreSQL checkpoint system enables conversation persistence, meaning users can continue conversations even after server restarts without losing history.

### Q10: How do you handle conversation context for follow-up questions?
**A:** In the Query Construction node, I pass the last 2–3 messages from the conversation history along with the current query to Gemini. Gemini resolves pronouns and references — for example, if the user asks "What about their risks?" after discussing Apple, Gemini rewrites it as "What are the key risk factors in Apple Inc.'s latest 10-K filing?" This refined, self-contained query is then used for retrieval, ensuring accurate results.

---

## Section C: LLMs & Model Fine-Tuning

### Q11: Why did you choose a dual-LLM approach instead of using one model for everything?
**A:** Each model is optimized for its specific task. Gemini excels at structured reasoning, query decomposition, and producing reliable JSON output — but it's a cloud API with latency and cost. The fine-tuned Phi-3 is specialized for financial language and runs locally, meaning zero API cost for generation and no data privacy concerns (sensitive financial data never leaves the server). Using Gemini for the lightweight query analysis and Phi-3 for the heavy generation gives the best performance at the lowest operational cost.

### Q12: What is LoRA and why did you use it for fine-tuning?
**A:** LoRA (Low-Rank Adaptation) is a parameter-efficient fine-tuning technique. Instead of updating all 3.8 billion parameters of Phi-3, LoRA freezes the original weights and adds small trainable matrices (low-rank decomposition) to specific layers. This means training requires significantly less GPU memory and time while achieving comparable performance. I can fine-tune a 3.8B model on a single GPU that would otherwise be impossible to fully fine-tune.

### Q13: What is 4-bit quantization and why did you use it?
**A:** Quantization reduces the precision of model weights from 32-bit floating point to lower bit-widths. 4-bit quantization (via Unsloth and bitsandbytes) reduces the model's memory footprint by approximately 8x, allowing the 3.8B parameter Phi-3 to fit comfortably in ~2GB VRAM instead of ~15GB. The quality trade-off is minimal — the Ragas evaluation showed strong performance metrics even with quantization.

### Q14: How do you ensure thread safety for the local model inference?
**A:** I use Python's `threading.Lock()` for both the Phi-3 model and the CrossEncoder reranker. When a request arrives for Phi-3 inference, it acquires the `_phi3_lock`. Any concurrent requests will block until the lock is released. This prevents two threads from simultaneously accessing the GPU, which would cause CUDA errors or corrupted outputs. Gemini doesn't need a lock because it's a cloud API that handles concurrency internally.

### Q15: What embedding model did you use and why?
**A:** I used `BAAI/bge-small-en-v1.5` via FastEmbed. It's a compact embedding model (33M parameters) that produces 384-dimensional vectors. I chose it because: (1) it ranks highly on the MTEB benchmark for its size class, (2) FastEmbed runs it efficiently on CPU without requiring a GPU, (3) the small dimensionality reduces storage costs in ChromaDB and Redis, and (4) it's fast enough for real-time embedding during both indexing and query time.

### Q16: How did you evaluate your RAG pipeline?
**A:** I used the **Ragas** framework, which provides automated evaluation metrics specifically designed for RAG systems. I evaluated on five metrics: Faithfulness (do generated answers stick to the context?), Answer Correctness (do answers match ground truth?), Answer Relevancy (are answers relevant to the question?), Context Precision (are retrieved contexts relevant?), and Context Recall (do we retrieve all necessary information?). The fine-tuned model showed 17.2% improvement in faithfulness over the base model.

---

## Section D: Backend & API Design

### Q17: Why did you choose FastAPI over Django or Flask?
**A:** FastAPI provides: (1) **Native async support** — critical for a system that needs to handle concurrent users while running blocking GPU operations in threads, (2) **Automatic API documentation** via Swagger/OpenAPI, (3) **Pydantic integration** for request/response validation, (4) **Dependency injection** — I use this extensively for authentication (`get_current_user`) and database sessions (`get_session`), and (5) **High performance** — FastAPI is one of the fastest Python web frameworks.

### Q18: How do you handle the blocking ML operations in an async FastAPI application?
**A:** ML operations (model inference, retrieval) are inherently synchronous and CPU/GPU-bound. Running them directly in async handlers would block the entire event loop. I use `asyncio.to_thread()` to offload the entire synchronous `process_sync()` method to a worker thread. This keeps the main event loop responsive for handling other HTTP requests, health checks, and authentication while the ML pipeline runs in a separate thread.

### Q19: Explain your JWT authentication flow.
**A:** The flow works as follows:
1. **Registration**: User submits email, username, names, and password. The password is hashed using **bcrypt** and stored in PostgreSQL.
2. **Login**: User submits email and password. The server verifies the password hash, then generates a JWT token containing the user's UUID as the `sub` (subject) claim. The token has a configurable expiry (default 60 minutes).
3. **Protected Requests**: The client includes the JWT in the `Authorization: Bearer <token>` header. The `get_current_user` dependency decodes the JWT, extracts the user ID, looks up the user in the database, and injects the user object into the route handler.
4. **Authorization**: Each conversation endpoint verifies that the requesting user's ID matches the `user_id` on the conversation record — preventing users from accessing each other's data.

### Q20: How does your database session management work?
**A:** I use SQLAlchemy's async engine (`create_async_engine`) connected to PgBouncer (not directly to PostgreSQL). Sessions are created via an `async_sessionmaker` factory. The `get_session()` function is an async generator that yields a session and automatically closes it when the request completes. FastAPI's `Depends()` injects this into every route handler. The `pool_pre_ping=True` setting ensures stale connections are detected and recycled.

### Q21: Why do you have two separate database URLs in your configuration?
**A:** The async URL (`postgresql+asyncpg://...@pgbouncer:6432/...`) is used by SQLAlchemy/SQLModel for all FastAPI route operations — user queries, conversation management, etc. The sync URL (`postgresql://...@pgbouncer:6432/...`) is used by LangGraph's `PostgresSaver` checkpoint system, which requires a synchronous psycopg connection. LangGraph doesn't support async database connections, so I maintain both.

---

## Section E: Infrastructure & DevOps

### Q22: Walk me through your Docker architecture.
**A:** The system runs four containers via Docker Compose:
1. **app**: Built from a multi-stage Dockerfile based on `nvidia/cuda:12.1.1-runtime-ubuntu22.04`. It installs Python 3.11, copies requirements, installs dependencies with CUDA PyTorch, and runs Uvicorn. It has GPU passthrough enabled via Docker's `deploy.resources.reservations.devices`.
2. **postgres**: PostgreSQL 16 with a health check that runs `pg_isready`. Data persists via a named Docker volume.
3. **redis**: Redis Stack 7.2 (includes RediSearch for vector ops). Health check via `redis-cli ping`.
4. **pgbouncer**: Bitnami PgBouncer image configured with session-level pooling, connecting to the postgres service.

All services share a bridge network (`financial-analyst-net`) and have `restart: unless-stopped` for resilience.

### Q23: Why did you use PgBouncer?
**A:** Without connection pooling, each concurrent request to PostgreSQL opens a new database connection. Under load, this exhausts PostgreSQL's connection limit (default 100). PgBouncer acts as a lightweight proxy that maintains a pool of reusable connections. I configured it with session-level pooling, max 1000 client connections, and 100 max database connections. This means 1000 concurrent application connections share only 100 actual PostgreSQL connections.

### Q24: How do you handle database migrations?
**A:** I use **Alembic** for schema versioning. The migration files are stored in the `migrations/versions/` directory. When deploying, I run `docker-compose exec app alembic upgrade head` to apply all pending migrations. This creates the `users` and `conversations` tables (and any future schema changes). Alembic tracks which migrations have been applied in a `alembic_version` table to prevent duplicate execution.

---

## Section F: Security

### Q25: What security measures did you implement?
**A:**
- **Authentication**: JWT tokens with configurable expiry and HS256 signing
- **Password Hashing**: bcrypt with automatic salt generation
- **Authorization**: Every conversation endpoint verifies ownership (user_id matches)
- **Data Privacy**: Phi-3 runs locally — sensitive financial queries and responses never leave the infrastructure
- **CORS**: Configured to only allow specific origins (localhost:3000, 127.0.0.1:3000, localhost:8080)
- **Input Validation**: Pydantic models validate all request bodies and path parameters
- **Secret Management**: All secrets are in environment variables, never hardcoded
- **Connection Security**: Database connections go through PgBouncer with authentication

### Q26: What are the limitations of your current JWT implementation?
**A:** The current logout endpoint is purely client-side — it returns a success message but doesn't invalidate the token server-side. In production, I would implement a **token blocklist** in Redis: on logout, add the token's `jti` (JWT ID) to a Redis set with a TTL matching the token's remaining lifetime. The `get_current_user` dependency would check this blocklist on every request. This prevents stolen tokens from being used after the user logs out.

---

## Section G: Performance & Scalability

### Q27: How does your system handle concurrent users?
**A:** Multiple layers work together:
1. **FastAPI's async architecture** handles thousands of concurrent HTTP connections
2. **asyncio.to_thread()** offloads blocking ML operations to worker threads
3. **threading.Lock()** on GPU resources prevents race conditions
4. **PgBouncer** pools database connections to prevent exhaustion
5. **Redis semantic cache** reduces load by returning cached responses for similar queries
6. **MAX_CONCURRENT_REQUESTS** setting (default 3) limits simultaneous ML operations

### Q28: What is the latency profile of your system?
**A:**
- **Cache hit**: ~50-100ms (just embedding + Redis similarity search)
- **Full pipeline** (cache miss): ~3-8 seconds depending on:
  - Gemini API latency for query construction (~500ms-1s)
  - ChromaDB + BM25 retrieval (~200-500ms)
  - CrossEncoder reranking (~100-300ms)
  - Phi-3 inference (~2-5s depending on response length and GPU)
- **Authentication operations**: <50ms

### Q29: How would you scale this system for production?
**A:** Several strategies:
1. **Horizontal scaling**: Run multiple FastAPI instances behind a load balancer (NGINX/Traefik)
2. **GPU scaling**: Distribute Phi-3 across multiple GPUs using model parallelism or run multiple model instances
3. **Caching**: Lower the cache threshold from 0.90 to increase hit rates
4. **Read replicas**: Add PostgreSQL read replicas for conversation history queries
5. **CDN**: Serve the static frontend via a CDN
6. **Kubernetes**: Migrate from Docker Compose to K8s for auto-scaling and self-healing

---

## Section H: Design Decisions & Trade-offs

### Q30: Why did you use ChromaDB instead of Pinecone, Weaviate, or FAISS?
**A:** ChromaDB is an open-source, self-hosted vector database that runs locally with zero external dependencies. This was important for my privacy requirement (keeping all data on-premise). It also integrates seamlessly with LangChain. For production at scale, I might consider Pinecone for managed infrastructure or Milvus for higher throughput, but ChromaDB is perfect for this use case with ~5 companies' worth of filings.

### Q31: Why did you use FastEmbed instead of OpenAI embeddings?
**A:** FastEmbed runs locally on CPU, meaning zero API costs and no data leaving the infrastructure. The `bge-small-en-v1.5` model is highly efficient and performs well on financial text. Using OpenAI embeddings would add latency, cost per API call, and require sending all document chunks to an external service — violating the data privacy principle of this project.

### Q32: What was the hardest technical challenge you faced?
**A:** The hardest challenge was managing the async/sync boundary. FastAPI runs asynchronously, but ML inference (PyTorch/CUDA), LangGraph checkpointing (psycopg), and retrieval (ChromaDB, BM25) are all synchronous. I had to carefully architect the system so that synchronous operations run in worker threads via `asyncio.to_thread()` without blocking the event loop, while also ensuring thread-safe GPU access through explicit locking. Getting this wrong would either freeze the server or cause CUDA race conditions.

### Q33: Why did you choose to fine-tune Phi-3 instead of using GPT-4 or a larger model?
**A:** Three reasons: (1) **Cost** — GPT-4 API calls for every user query would be expensive at scale, while Phi-3 runs for free after fine-tuning, (2) **Privacy** — financial analysis queries may contain sensitive information that shouldn't be sent to external APIs, and (3) **Customization** — fine-tuning allowed me to optimize the model specifically for financial terminology and tone, which a general-purpose model wouldn't match. The Ragas evaluation confirmed that fine-tuning improved faithfulness by 17.2%.

---

## Section I: Behavioral / Discussion Questions

### Q34: How did you approach testing this system?
**A:** I used the Ragas evaluation framework for end-to-end pipeline testing against a curated financial Q&A dataset. For the API, I relied on FastAPI's built-in Swagger UI (`/docs`) for manual testing of endpoints. In a production setting, I would add pytest-based unit tests for each service, integration tests for the full pipeline, and load testing with Locust to validate concurrent user handling.

### Q35: If the Gemini API goes down, what happens?
**A:** The system has a fallback: if structured query generation fails, the `analyze_query_sync` method catches the exception and returns a `QueryConstruct` with the original query as-is (no metadata filter, no refinement). The pipeline continues with the raw query, which may produce less optimal retrieval results but won't crash. For conversation naming, a failure simply means the conversation keeps its default name "New Conversation."

### Q36: How do you monitor this system in production?
**A:** I integrated **LangSmith** for end-to-end observability of the RAG pipeline. Every LangGraph invocation is traced, including: query construction inputs/outputs, cache hit/miss decisions, retrieved documents, reranking scores, and generated answers. LangSmith provides latency breakdowns per node, error tracking, and the ability to replay failed runs. Additionally, Python's `logging` module is used throughout all services for application-level logging.

### Q37: What would you add to make this system truly enterprise-ready?
**A:** Key additions would be:
- **Streaming responses** (SSE) for real-time generation feedback
- **Token blocklist** in Redis for proper JWT invalidation
- **Rate limiting** per user to prevent abuse
- **API key management** for programmatic access
- **Automated testing** (unit, integration, e2e)
- **CI/CD pipeline** for automated deployment
- **Kubernetes** for orchestration and auto-scaling
- **Monitoring dashboard** (Grafana + Prometheus) for infrastructure metrics
- **Audit logging** for compliance
- **Multi-tenancy** with organization-level access control

### Q38: How does LangGraph's checkpoint system work in your application?
**A:** LangGraph's `PostgresSaver` checkpointer persists the state graph's state (all messages, structured queries, etc.) after each node execution. When a user sends a follow-up message to an existing conversation, LangGraph loads the previous state from the `checkpoints` table using the `thread_id` (which maps to the conversation UUID). This means the full conversation history is automatically available to every node. When a conversation is deleted, I explicitly clean up both the `checkpoints` and `checkpoint_writes` tables to prevent orphaned data.

### Q39: Explain the Pydantic Settings pattern you used for configuration.
**A:** I created a `Settings` class inheriting from `pydantic_settings.BaseSettings`. It defines every configuration variable as a typed field (str, int, AnyHttpUrl). Pydantic Settings automatically loads values from the `.env` file and validates them at startup. If any required variable is missing or has the wrong type, the application fails immediately with a clear error message — fail-fast principle. I create a single `settings = Settings()` instance that's imported throughout the application, ensuring consistent configuration access.

### Q40: How do you handle errors and edge cases in the pipeline?
**A:** Error handling is layered:
- **Model Service**: Each inference call is wrapped in try/except. Phi-3 errors return a user-friendly apology message. Reranking errors return neutral scores (0.5) so the pipeline continues.
- **Query Construction**: Gemini failures fall back to using the original query without refinement.
- **Retrieval**: If no documents are found, the context is set to "No relevant documents were found" and the model generates a best-effort response.
- **Cache**: Cache failures are silently logged — the pipeline simply proceeds without caching.
- **Authentication**: Invalid/expired tokens return HTTP 401 with clear error messages.
- **Authorization**: Accessing another user's conversation returns HTTP 404 (not 403) to prevent user enumeration.

### Q41: Why do you return 404 instead of 403 for unauthorized conversation access?
**A:** Returning HTTP 403 ("Forbidden") would confirm that the conversation exists but the user doesn't have access. This leaks information — an attacker could enumerate valid conversation IDs. By returning 404 ("Not Found"), unauthorized users can't distinguish between a non-existent conversation and one they don't own. This is a common security best practice called "information hiding."

### Q42: What is the difference between semantic search and keyword search, in the context of your project?
**A:** Semantic search (ChromaDB) converts text to dense vector embeddings and finds documents with similar meaning, even if different words are used. For example, searching "company financial risks" would match documents about "threats to business operations." Keyword search (BM25) matches based on exact word overlap and frequency. Searching "AAPL revenue" would find documents containing those exact terms. Together, they complement each other — semantic catches meaning, keyword catches precision.

---

# PART 5: QUICK REFERENCE — KEY TECHNOLOGIES USED

| Technology | Purpose |
|---|---|
| FastAPI | Async API framework |
| PostgreSQL 16 | Primary database |
| PgBouncer | Connection pooling |
| Redis Stack | Semantic caching with vector search |
| Docker Compose | Container orchestration |
| Phi-3 3.8B | Local LLM for financial generation |
| Gemini 1.5 Pro | Cloud LLM for query analysis |
| Unsloth | Efficient model fine-tuning & inference |
| LoRA | Parameter-efficient fine-tuning |
| ChromaDB | Vector database for semantic search |
| BM25 | Keyword search index |
| CrossEncoder | Document reranking |
| LangGraph | RAG workflow orchestration |
| LangSmith | Pipeline observability & tracing |
| LangChain | LLM application framework |
| FastEmbed + BGE | Text embeddings |
| Alembic | Database migrations |
| SQLModel | ORM (SQLAlchemy + Pydantic) |
| JWT + bcrypt | Authentication & password security |
| Pydantic Settings | Configuration management |
| Ragas | RAG evaluation framework |
| PyTorch + CUDA 12.1 | ML framework with GPU acceleration |

---

*Document prepared for project reference and interview preparation.*
*Project: Financial Insight Engine — V2*
