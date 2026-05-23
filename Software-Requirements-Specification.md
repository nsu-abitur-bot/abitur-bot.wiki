[Сертификация](https://docs.google.com/document/d/1ll_FkpLtuwWBNXrrYOEBC1WNUCCXZyoGGKJTP7rPLHk/edit?tab=t.0#heading=h.3lgk81i00wrc)

# Software Requirements Specification for project "Abitur Bot"

## 1. Authors

Marat Timofeev, Maxim Vylegzhanin, Mikhail Deshin, Alexander Ermakov

## 2. Introduction

Abitur Bot is a multi-platform chatbot (Telegram and MAX) intended to assist applicants to Novosibirsk State University (NSU). It answers admission- and study-related questions through a three-tier pipeline (semantic FAQ matcher → LightRAG knowledge graph → LLM) and helps applicants track their position in admission lists by a 7-character applicant identifier, reducing anxiety during the application process. The system also provides a web-based admin panel for managing the knowledge base, FAQ, abbreviations and viewing analytics.

## 3. Glossary

- **NSU** — Novosibirsk State University.
- **Applicant** — a person applying for admission to NSU.
- **Telegram Bot** — a software program that interacts with users via the Telegram Bot API.
- **MAX** — a Russian messaging platform with a Bot API analogous to Telegram's.
- **Admission list** — a ranked list of applicants competing for admission.
- **Applicant ID** — a 7-character identifier used by an applicant to track their position in NSU admission lists. (Replaces the previously used SNILS identifier.)
- **FAQ matcher** — a semantic similarity layer that returns a curated answer without invoking the LLM when a question matches a known one.
- **RAG** — Retrieval-Augmented Generation. In this system, two-layered: vector search (ChromaDB) + knowledge graph (LightRAG).

## 4. Actors

1. **Applicant** — the primary user (in Telegram or MAX) who seeks answers about admission and wants to track their ranking.
2. **Viewer** — a system role with read-only access to analytics, message logs and statistics.
3. **Administrator** — manages the knowledge base, FAQ, abbreviations, topics, and runs relevance tests.
4. **Superadministrator** — additionally manages other administrators (creates / deactivates accounts, issues one-time invite codes).

## 5. Functional requirements

### 5.1 Strategic Use-cases

- **UC-S-1**: Applicant support (Q&A in Telegram and MAX).
- **UC-S-2**: Admission ranking tracking by applicant ID.
- **UC-S-3**: Knowledge base management (documents, URLs, FAQ, abbreviations).
- **UC-S-4**: Quality control (automated relevance testing, message logs, topic analytics).
- **UC-S-5**: Access control (administrator authentication and onboarding via invite codes).

### 5.2 Use-cases for Applicant

#### 5.2.1 UC-1-1: Get Admission Information

- **Actors**: Applicant.
- **Goals**: Obtain accurate information about programs, deadlines, and admission requirements.
- **Trigger**: Applicant asks a question in the chat.
- **Main success scenario**:
  1. Applicant sends a free-form question.
  2. Bot searches for related information in the knowledge base.
  3. Bot uses the retrieved information to generate an answer and sends it to the user.
  4. The applicant reads the response.
- **Alternative scenario (A1: LLM endpoint unavailable)**: Bot cannot find related information and suggests asking another question.

#### 5.2.2 UC-1-2: Track Admission Ranking

- **Actors**: Applicant.
- **Goals**: Receive updates about their position in NSU admission lists.
- **Preconditions**: Applicant has a valid 7-character applicant identifier present in NSU public lists.
- **Trigger**: Applicant issues the `/track` command (available in both Telegram and MAX bots) and provides their identifier.
- **Main success scenario**:
  1. Applicant invokes `/track` (available in both Telegram and MAX bots).
  2. Bot requests the 7-character applicant identifier and stores it in the user profile.
  3. Bot periodically checks NSU public lists (scheduler) and allows on-demand checks.
  4. Bot compares the latest position with the previously recorded one.
  5. Bot sends a notification to the applicant with the current position and the delta (if any).
- **Extensions**:
  - UC-1-2-EXT-Notify: Applicant can enable notifications to receive proactive updates.
  - UC-1-2-EXT-Unsubscribe: Applicant can stop tracking via the `/untrack` command.
- **Alternative scenario (B1: Identifier not found)**: Bot informs the applicant that the identifier was not found and prompts to recheck.
- **Alternative scenario (B2: Source temporarily unavailable)**: Bot informs about temporary unavailability and retries later.

#### 5.2.3 UC-2-1: Knowledge Base Update

- **Actors**: Administrator.
- **Goals**: Save the latest information from the NSU website in the knowledge base.
- **Main success scenario**:
  1. Administrator triggers parsing from the admin web panel (URL-to-RAG flow) or uploads a file (PDF/CSV).
  2. The parser retrieves and cleans the content; the document is chunked, embedded and indexed.
  3. The processed content is stored in ChromaDB (vector) and LightRAG (graph).

#### 5.2.4 UC-3-1: FAQ-based answer

- **Actors**: Applicant.
- **Trigger**: Applicant asks a question that semantically matches an entry in the curated FAQ database.
- **Main scenario**: The FAQ matcher returns the pre-approved answer without invoking the LLM. The answer is logged.

#### 5.2.5 UC-4-1: Administrator login

- **Actors**: Administrator / Viewer / Superadministrator.
- **Trigger**: User opens the admin web panel.
- **Main scenario**: User submits username and password; the backend issues a JWT; further requests use the JWT.

#### 5.2.6 UC-4-2: Invite new administrator

- **Actors**: Superadministrator.
- **Main scenario**: Superadmin generates a one-time invite code with a role. The new user registers using the code and a password.

#### 5.2.7 UC-2-2: Manage FAQ / abbreviations / RAG documents

- **Actors**: Administrator.
- **Main scenario**: Administrator creates / updates / deletes entries via the web panel; the changes are persisted and immediately used by the bot.

#### 5.2.8 UC-2-3: Upload document or URL to RAG

- **Actors**: Administrator.
- **Main scenario**: Administrator uploads a file or submits a URL; the system parses, chunks, embeds and indexes the content into ChromaDB and LightRAG.

#### 5.2.9 UC-5-1: View message logs and topic analytics

- **Actors**: Viewer / Administrator.
- **Main scenario**: User opens the analytics dashboard; the system aggregates messages by topic (automatically categorized) and shows popular questions, request statistics and individual message traces (with RAG context used).

#### 5.2.10 UC-5-2: Run relevance tests

- **Actors**: Administrator.
- **Main scenario**: Administrator triggers the eval suite on a golden dataset; a judge LLM scores each answer; results are stored and shown.

## 6. System-wide functional requirements

- Conversation history stored in Redis (per-session).
- Persistent message storage in PostgreSQL.
- Detailed processing logs in PostgreSQL (`message_logs`): user input, RAG context used, FAQ matches, LLM responses, automatic topic categorization.
- Automatic abbreviation expansion before RAG retrieval.
- Multi-channel support: a single user record can be linked to a Telegram ID and / or a MAX ID.

## 7. Non-functional requirements

### 7.1 Environment

- **Runtime**: Python 3.12; Node.js 24 (for the admin web panel).
- **Backend libraries**: aiogram (Telegram), maxapi (MAX), FastAPI, uvicorn, SQLAlchemy[asyncio], alembic, asyncpg, redis, chromadb, lightrag-hku, langchain (chroma / openai / huggingface / text-splitters), google-genai, openai SDK, pymupdf, pyjwt, bcrypt.
- **Frontend stack**: Nuxt 4, Pinia, @nuxt/ui, Tailwind CSS.
- **External dependencies**: Telegram Bot API, MAX Bot API, OpenAI API, Gemini API, NSU official website.

### 7.2 Performance

Response time depends on the LLM endpoint latency. Under normal conditions, the bot should respond within a few seconds. Where possible, prompt and message routing should be lightweight to minimize overhead. The FAQ matcher bypasses the LLM for frequent questions, providing near-instant responses.

### 7.3 Reliability

The service should be available 24/7. In case of failures (e.g., LLM endpoint down), the bot returns a fallback message and logs the error. Automatic restarts and health checks are recommended for production deployment.

### 7.4 Extensibility

Planned enhancements include further improvements to the NSU data scraping, persistent subscription storage and proactive notifications. These should be added as separate modules without changing the public bot interface.
