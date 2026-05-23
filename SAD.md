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

## 7. Security

This section describes the security model of the Abitur Bot system: how authentication, authorization, secret management, data protection, transport security, network exposure and abuse-prevention are implemented across the modules described in sections 3 and 4.

### 7.1 Threat model and assets

**Protected assets**:

- Administrator accounts of the admin GUI (credentials, JWT tokens, invite codes).
- Personal data of applicants: Telegram / MAX user identifiers, the 7-character applicant ID, conversation history and message logs.
- Knowledge base content and ingestion pipeline (must not be corrupted by an attacker).
- LLM provider API keys (OpenAI, Gemini) and bot tokens (Telegram, MAX).
- Database contents (PostgreSQL, Redis, ChromaDB, LightRAG storage).

**Considered threat actors**:

- External anonymous attackers attempting brute-force, credential stuffing or token theft against the admin GUI.
- Malicious bot users attempting prompt injection, knowledge base poisoning (via ingestion abuse), or denial-of-service through traffic flooding.
- A compromised administrator account with a lower role (`viewer` / `admin`) attempting privilege escalation to `superadmin`.
- Leakage of secrets through source control, logs or container images.

### 7.2 Authentication and session management

- The admin GUI uses **JWT-based authentication** issued by the FastAPI backend (`api/auth/`). Tokens are signed with a server-side secret loaded from environment variables (never committed to the repository).
- Administrator passwords are hashed with **bcrypt** (the `bcrypt` library is listed in section 5); plain-text passwords are never stored or logged.
- New administrators are onboarded exclusively via a **one-time invite code** flow: a `superadmin` issues a code, the new administrator uses it once to register, after which the code is invalidated. This avoids open self-registration to the admin panel.
- End users of the Telegram and MAX bots are identified by their messenger-issued user ID; authentication for messenger interactions is delegated to the messenger platform and verified via the platform's bot token / webhook signature.
- Session state for the bots is stored in Redis (per-session chat history and transient flags). Sessions are scoped to the messenger user ID and are not shared across users.

### 7.3 Authorization and role-based access control

The admin GUI enforces three roles defined in the Authentication Module (`api/auth/`):

- **`superadmin`** — full access, including administrator management (issuing invite codes, deleting / demoting administrators) and changing application settings.
- **`admin`** — operational access: knowledge base management (FAQ, abbreviations, URL-to-RAG ingestion, document uploads), message logs, statistics, relevance testing, ranking management.
- **`viewer`** — read-only access to logs, statistics and the knowledge base.

Role checks are enforced server-side on every protected FastAPI route; the frontend role gating is treated as a UX convenience and is not a security boundary.

### 7.4 Secret management

- All secrets (LLM provider API keys, bot tokens, JWT signing secret, database credentials, Redis credentials) are supplied through environment variables / `.env` files and Docker Compose secrets. The repository contains only `*.example` templates.
- `.env` files are excluded from version control via `.gitignore`.
- Container images do not bake secrets in at build time; secrets are injected at runtime by the orchestrator.
- Rotation of bot tokens and LLM API keys is supported without code changes by updating the environment and restarting the relevant process.

### 7.5 Transport and network security

- The admin GUI is served over HTTPS at the edge (reverse proxy / load balancer terminates TLS); the FastAPI backend listens on an internal network and is not exposed directly to the public Internet.
- Telegram and MAX adapters communicate with their respective platform APIs over HTTPS using the official SDKs (aiogram, maxapi).
- Outbound calls to LLM providers (OpenAI, Gemini) and to the NSU official website are made over HTTPS.
- In the Docker Compose deployment described in section 3.2, only the `api` (behind the GUI proxy) and the bot process (for messenger webhooks, if used) are exposed externally; `postgres`, `redis`, ChromaDB and LightRAG storage are reachable only through the internal Docker network.

### 7.6 Personal data and logging

- Personal data collected from applicants is limited to what is necessary for the bot's functionality: messenger user ID, optional 7-character applicant ID, conversation history, and a record of user-position changes in the ranking.
- Detailed `message_logs` entries (see section 4.1 and the Analytics & Logging Module) store the question, bot response, FAQ matches, RAG context and LLM metadata. Access to these logs is restricted to authenticated administrators per the RBAC scheme above.
- The 7-character applicant ID is treated as identifying information: it is bound to a single messenger account and the `/untrack` and `/reset` bot commands allow the user to detach it and clear their session state.
- System log files exposed through `api/routes/system_logs.py` are gated by JWT and by role; raw secrets are never written to logs.

### 7.7 Input validation and abuse prevention

- All FastAPI endpoints validate input using Pydantic schemas; malformed or oversized payloads are rejected before reaching business logic.
- The knowledge base ingestion pipeline (URL-to-RAG, file upload) is restricted to authenticated `admin` / `superadmin` users to prevent knowledge base poisoning. Uploaded files are type-checked (PDF, CSV) and processed in isolated module boundaries.
- LLM-side prompt-injection risk is reduced by separating retrieved context from user input in the CHAT profile prompts, and by maintaining a curated FAQ layer that short-circuits common questions before any LLM call (`faq/matcher.py`).
- LLM task profiles (`llm/profiles.py`) define per-task `max_tokens` and `timeout` limits, bounding the cost and duration of a single user-triggered LLM call.
- Bot adapters apply per-user session state via Redis, which prevents one user's conversation context from leaking into another's.

### 7.8 Operational security and updates

- Database schema changes are applied through Alembic migrations, providing an auditable history and a controlled rollout path.
- The five-process Docker Compose deployment (section 3.2) isolates failure domains: a compromise of the parser or scheduler does not directly grant access to the API or database processes beyond what is granted by network policy.
- Dependencies are pinned and updated through the standard Python packaging workflow; security-relevant updates (FastAPI, pyjwt, bcrypt, aiogram, SQLAlchemy) are tracked alongside the rest of the dependency set.
- The Automated Relevance Testing Suite (section 4.3) serves as a regression safeguard after LLM changes or knowledge base updates, indirectly catching cases where a change degrades safety-relevant answer behavior.
