[SAD](https://docs.google.com/document/d/1RuweuD1FgDD5P_RZ36nxb7By06GhX1JQWOWdlaCRpEw/edit?usp=sharing) 

# Software Architecture Document — Abitur Bot (Telegram + MAX for NSU applicants)

## 0. Authors

- **Marat Timofeev** — Team Lead & Principal Solution Architect; Full-stack Developer; Database Infrastructure Architect; RAG & Graph Memory Architect; Technical Visionary & Innovation Lead.
- **Maxim Vylegzhanin** — Lead DevOps Engineer; Containerization & Orchestration Specialist; Messaging Platforms Integration (Telegram, MAX).
- **Mikhail Deshin** — Backend & Data Architecture Lead; Data Engineer; PostgreSQL Database Administrator; LLM Integration & Multi-Model Orchestrator.
- **Alexander Ermakov** — Data Chunking & Preprocessing Specialist; Knowledge Base Manager; Technical Documentation Lead & Presentation Strategist.

## 1. Goals and limitations

### 1.1 Key functional requirements

- Answer applicants' questions about admission and studying at Novosibirsk State University (NSU).
- Search for information in the NSU knowledge base using a RAG approach (two-layered: vector retrieval over ChromaDB + knowledge graph over LightRAG).
- Track an applicant's position in admission ranking lists by a 7-character applicant identifier.
- Notify users when their position in the ranking changes.
- Allow administrators to update the knowledge base (URL-to-RAG ingestion, file upload, FAQ / abbreviation CRUD).
- Store conversation history and detailed processing logs for analysis.
- Provide an authenticated web admin panel with role-based access (`superadmin` / `admin` / `viewer`).

### 1.2 Non-functional requirements

- **Performance**: Response time within a few seconds (dependent on LLM latency). FAQ matcher provides near-instant responses for known questions.
- **Availability**: 24/7 operation.
- **Reliability**: Graceful degradation when the LLM or NSU website is unavailable (fallback responses).
- **Scalability**: Support for a large number of concurrent users.
- **Extensibility**: Ability to add new data sources, messaging platforms and LLM providers without changing the bot interface.
- **Security**: Proper handling of personal data; JWT-based authentication; one-time invite codes for administrator onboarding.

### 1.3 Architectural goals

- Clear separation into independent modules (bot adapters, RAG, LLM, parser, scheduler, database, testing, admin GUI, auth).
- Ability to replace the LLM provider without major architectural changes.
- Automatic tests of answer relevance.
- Two user-facing interfaces (Telegram, MAX) sharing the same core business logic.

### 1.4 Additional goals, restrictions and preferences

- Use of the Python ecosystem (aiogram, maxapi, FastAPI, SQLAlchemy, LightRAG, LangChain integrations for ChromaDB and embeddings).
- Two end-user interfaces: Telegram and MAX. A web-based admin GUI (Nuxt) is used by staff only.
- Use of publicly available NSU data sources.

## 2. Goals analysis

### 2.1 LLM replaceability

**Goal**: The system must allow fast replacement of the LLM used for answer generation (currently OpenAI and Google Gemini are supported) without changes in the bot interfaces or business logic.

**Possible approaches**:

- Direct integration with a specific LLM API.
- An in-house abstraction layer over multiple providers.

**Analysis**: Direct integration is simple but leads to strong coupling between the core logic and a concrete provider. Any change of the LLM would require modifications across multiple modules. An in-house abstraction layer provides a unified interface for different models and isolates provider-specific logic.

**Decision**: Use an in-house abstraction layer (`llm/base.py::BaseLLMProvider` + `llm/factory.py`) with provider-specific implementations in `llm/providers/openai.py` and `llm/providers/gemini.py`. The active provider is selected through the `LLM_PROVIDER` environment variable. LightRAG is wired through dedicated adapters (`llm/providers/{openai,gemini}_graph_adapters.py`) and its provider is selected independently via `LIGHTRAG_LLM_PROVIDER`. PDF Vision parsing uses a third independent switch (`PDF_PARSER_PROVIDER`).

### 2.2 Automated answer relevance testing

**Goal**: The system must support automatic testing of answer quality and relevance.

**Analysis**: Manual testing does not scale. Automated tests must be executed after LLM changes or knowledge base updates.

**Decision**: A dedicated evaluation module (`evals/evaluator.py` + `evals/judge.py` + `evals/scenarios.yaml`) runs predefined Q/A scenarios independently of the bot interfaces; results are stored and visualized in the admin panel.

### 2.3 Knowledge base administration

**Goal**: Administrators must be able to inspect and update the knowledge base used by the bot.

**Analysis**: CLI tools require programming skills, which is unacceptable for the admission-committee staff. A graphical user interface provides a more accessible and intuitive way to view documents, manage sources, and trigger updates.

**Decision**: A web-based GUI (Nuxt) is provided for knowledge base administration with role-based access.

### 2.4 Efficient Knowledge Retrieval (FAQ vs. RAG)

**Goal**: The system must provide instantaneous and 100% accurate answers for common questions while minimizing LLM API costs.

**Decision**: A Semantic FAQ Cache (`faq/matcher.py`) is checked first; on a high-similarity match the pre-approved answer is returned without invoking the LLM.

### 2.5 Systematic Knowledge Base Expansion

**Goal**: Administrators must be able to ingest both documents and web pages into the RAG module.

**Decision**: A Unified Ingestion Pipeline accessible via the Web GUI supports direct file uploads (PDF, CSV) and a "URL-to-RAG" feature that scrapes, cleans (LLM preprocessor), and indexes web content into ChromaDB and LightRAG.

### 2.6 Transparency and Quality Control (Audit Logs)

**Decision**: A Comprehensive Logging Subsystem (PostgreSQL `message_logs` table) records User ID, session ID, question, bot response, FAQ matches, RAG context used and LLM responses with metadata.

### 2.7 Automated Question Categorization and Analytics

**Decision**: A Classification step (LLM zero-shot) assigns a Topic to each message; aggregated statistics are shown in a Statistics Dashboard in the Web GUI (`api/routes/stats.py`, `api/routes/topic.py`).

### 2.8 Regression Testing and Quality Benchmarking

**Decision**: A Relevance Testing Suite allows administrators to manage a list of "Test Questions + Ideal Answers", run them on demand and inspect a judge-LLM relevance score and test history.

## 3. Solution description

The Abitur Bot system is implemented as a modular multi-process application. Each module has a clearly defined responsibility and interacts with other modules through explicit interfaces. External dependencies (LLM providers, MAX/Telegram APIs, NSU website) are isolated behind specialized modules to reduce coupling and simplify replacement.

### 3.1 Modules and subsystems

**Bot Module** (`bot/`).
Two adapters under a common core (`bot/core.py`):

- Telegram adapter (`bot/telegram_bot.py`, aiogram): commands `/start`, `/track`, `/untrack`, `/reset`, free-text Q&A.
- MAX adapter (`bot/max_bot.py`, maxapi): the same set of commands and Q&A.
Both adapters delegate to the shared business logic and notification subsystem (`bot/notifications.py`).

**FAQ Module** (`faq/`).
Stores curated "Golden Pair" questions and answers. Performs semantic similarity checks before invoking the RAG pipeline. Significantly reduces LLM costs and response latency.

**Abbreviation Expander Module** (`abbrev/`).
Expands domain-specific abbreviations in user queries before retrieval to improve RAG recall.

**Classification Module**.
Automatically assigns topics to user questions; generates statistical reports for administrators; uses the LLM in "cheap" mode (zero-shot classification).

**LLM Module** (`llm/`).
Abstracts concrete LLM providers (currently OpenAI and Google Gemini). Implemented as an in-house abstraction (`llm/base.py`, `llm/factory.py`) with per-provider modules in `llm/providers/`. Maintains task profiles (`llm/profiles.py`: CHAT, GRAPH, PARSER, VISION, INTENT, TITLE, EMBEDDING) with per-task `max_tokens` / `timeout` / `temperature`. Exposes a unified async interface for text generation and embeddings.

**RAG Module** (`rag/`).
Two-layered Retrieval-Augmented Generation: vector retrieval over ChromaDB (`rag/retriever.py`) and a knowledge graph over LightRAG (`rag/graph_memory.py`). Document loader (`rag/loader.py`) handles ingestion (chunking + embedding + graph extraction). Used both in production and in evaluation.

**Knowledge Graph Module (LightRAG)**.
Stores extracted entities and relationships from the knowledge base. Used in parallel with vector retrieval to provide structured context to the LLM.

**Parser Module** (`parser/`).
Retrieves and parses data from the NSU official website (`parser/nsu.py`, `parser/rating.py`). Extracts admission lists and knowledge base documents. PDF documents are parsed via a Vision LLM (`parser/vision.py`, `parser/pdf.py`).

**Scheduler Module** (`scheduler/`).
A separate process that periodically runs the parser to refresh admission lists and triggers user notifications when their position changes.

**Authentication Module** (`api/auth/`).
JWT-based authentication for the admin GUI. Supports three roles (`superadmin`, `admin`, `viewer`) and a one-time invite-code flow for onboarding new administrators.

**Analytics & Logging Module** (`api/routes/{message_log,stats,system_logs,topic}.py`).
Detailed message logs (per-request RAG context, FAQ matches, LLM responses), automatic topic classification, popular-questions and request-rate statistics, system log file access.

**Database Module** (`db/`).
The storage layer is composed of:

- PostgreSQL (SQLAlchemy + Alembic): users (Telegram / MAX IDs, applicant ID), leaderboards, user ratings, messages, detailed message logs, topics, application settings, administrators, invite codes.
- Redis: per-session chat history and transient bot flags (e.g., "awaiting applicant ID").
- ChromaDB: vector index for retrieval.
- LightRAG storage: knowledge graph (entities and relationships) used jointly with vector retrieval.

**Web GUI Module** (`abitur-web` repository).
Provides a graphical interface for administrators with pages for FAQ, abbreviations, RAG documents, messages, topic statistics, system logs, relevance testing, ranking, settings and administrator management. Communicates with the backend via the FastAPI HTTP API.

**Testing / Evaluation Module** (`evals/`).
Executes automated relevance and regression tests; uses predefined question-answer datasets and a judge LLM; invokes the RAG and LLM modules directly; runs independently of the bot interfaces.

### 3.2 Deployment

The system is deployed as five backend processes (orchestrated via Docker Compose):

- `bot`: Telegram and MAX adapters in a single process (`main.py`).
- `api`: FastAPI HTTP service for the admin GUI (`api.main:app`).
- `scheduler`: periodic parsing of admission lists and notification dispatch (`scheduler.main`).
- `postgres`: relational storage.
- `redis`: session storage.

The admin GUI (`abitur-web`) is deployed as a separate Nuxt service. ChromaDB and LightRAG storage live in shared volumes attached to the `bot` and `api` containers.

**External services**: Telegram Bot API, MAX Bot API, OpenAI API, Gemini API, NSU official website.

The architecture allows separation into multiple servers if required.

## 4. Key architectural elements

### 4.1 Retrieval-Augmented Generation pipeline

1. The Bot module receives a user question (Telegram or MAX).
2. The Abbreviation Expander rewrites domain-specific abbreviations in the query.
3. The FAQ matcher checks for a high-similarity match; on hit, the curated answer is returned.
4. The RAG module retrieves relevant content from ChromaDB and LightRAG.
5. The LLM module generates the answer using the active provider and the CHAT profile.
6. The Bot module sends the response and writes a detailed entry to `message_logs`.

### 4.2 Admission ranking parsing and tracking

The scheduler process periodically invokes the parser to fetch admission lists from the NSU website. Parsed data is stored in PostgreSQL (`leaderboard`, `user_rating`). The bot detects user-position changes and pushes notifications via Telegram and MAX.

### 4.3 Automated answer relevance testing

The evaluation module executes predefined questions through the RAG pipeline. Generated answers are scored by a judge LLM and compared against expected results. Results are stored and used to detect regressions after LLM replacement, knowledge base updates or RAG configuration changes.

### 4.4 Knowledge base administration via Web GUI

The Web GUI provides read and control access to the knowledge base. Administrators can inspect documents and sources, trigger parser runs and reindexing, manage FAQ / abbreviations / topics, and inspect message logs and statistics. The GUI interacts with the backend exclusively through the FastAPI HTTP API; access is gated by JWT.

## 5. Platform

- **Server platform**: x86-64, Linux.
- **Client platforms**: Telegram clients (mobile and desktop), MAX clients, Web browser (admin GUI).
- **Programming languages**: Python 3.12 (backend), TypeScript + Vue (admin GUI).
- **Frameworks and libraries**: aiogram, maxapi, FastAPI, uvicorn, SQLAlchemy[asyncio], alembic, LightRAG (lightrag-hku), LangChain integrations, OpenAI SDK, google-genai, pymupdf, pyjwt, bcrypt.
- **Storage**: PostgreSQL, Redis, ChromaDB, LightRAG storage.
- **Frontend stack**: Nuxt 4, Pinia, @nuxt/ui, Tailwind CSS.
- **External services**: Telegram Bot API, MAX Bot API, OpenAI API, Gemini API, NSU official website.

## 6. Token Consumption

- Average per non-cached request ~7000–8000 tokens.
- Average per cached (FAQ-matched) request ~500–1000 tokens.
