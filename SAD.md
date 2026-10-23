# Software Architecture Document — Abitur Bot (Telegram + MAX for NSU applicants)

## 0. Authors

- **Marat Timofeev** — Team Lead & Principal Solution Architect; Full-stack Developer; Database Infrastructure Architect; RAG & Graph Memory Architect; Technical Visionary & Innovation Lead.
- **Maxim Vylegzhanin** — Lead DevOps Engineer; Containerization & Orchestration Specialist; Messaging Platforms Integration (Telegram, MAX).
- **Mikhail Deshin** — Backend & Data Architecture Lead; Data Engineer; PostgreSQL Database Administrator; LLM Integration & Multi-Model Orchestrator.
- **Alexander Ermakov** — Data Chunking & Preprocessing Specialist; Knowledge Base Manager; Technical Documentation Lead & Presentation Strategist.

## 1. Goals and limitations

This 2026–2027 academic-year revision follows [Vision](Vision), [SRS](Software-Requirements-Specification), [Risk-table](Risk-table) and the [Release plan](План-релиза). The original document structure is retained. The historical title names the existing messenger channels; the target architecture also includes applicant-facing web chat.

**Implementation baseline (2026-10-24)**: backend [`859d4d6`](https://github.com/nsu-abitur-bot/abitur-bot/tree/859d4d65050f224ae63d7dd921c2c78960e46251), web [`31b5536`](https://github.com/nsu-abitur-bot/abitur-web/tree/31b5536ebd5fc33d0fa3bb50d14bec325d65631d). “Current” below means present in reviewed source, not verified in production. “Target” denotes the design required by this year's releases. Publishing this document does not implement those capabilities.

### 1.1 Key functional requirements

- Grounded answers about NSU admission and the first weeks after enrolment in Telegram, MAX and a standalone web channel (Release 1).
- Procedural knowledge collected from responsible university staff, with provenance, confirmation and expiry; hand-offs only through current confirmed routing records (Release 1).
- Staff-operated content drafts, approval, publication, version history and rollback without an application release (Release 1).
- Versioned answer policies with `confirmed`, `observed practice` and `proposed` statuses. The confirmed programme-choice rule prohibits recommending which programme to choose.
- Product-pipeline evaluation, feedback and measured quality/usage information (Release 1).
- Embedded nsu.ru widget and personal historical-score comparison, with clarifying questions and no admission prediction (Release 2).
- Admission-list tracking by 7-character applicant ID and change notifications (Release 3).
- Staff authentication and content-only permissions, separate from public applicant access.

### 1.2 Non-functional requirements

- **Performance**: Public responses over 30 seconds are failures. Measure the agreed load profile and request-wide model-call/token budget; Release 3 notifications arrive within one hour of the source-list update.
- **Availability**: Target 99.0% per calendar month for public channels, with documented probes and aggregation rules.
- **Reliability**: Grounded limited operation or honest refusal on dependency failure; tested rollback and content/index restoration.
- **Scalability**: Demonstrate launch and campaign capacity separately; shared storage and process-local state are explicit constraints.
- **Extensibility**: Channel/provider adapters reuse common answer and policy logic.
- **Security**: Server-side authorisation, controlled staff onboarding, isolated conversations and defined personal-data handling.
- **Operability**: Automated delivery, quality gates and at least two appointed alert recipients with exercised recovery access before launch; no assumed continuous developer staffing.

### 1.3 Architectural goals

- Extend the modular multi-process core with public web chat and a staff-operated content lifecycle.
- Make confirmed source records authoritative and retrieval indexes rebuildable derivatives.
- Keep product orchestration above retrieval, FAQ, data services and providers; evaluate the same orchestration used by the channels.
- Make content/policy publication visible to every serving process, with failure reporting and recovery.
- Keep unfinished Release 2/3 features from blocking the first off-season public launch.

### 1.4 Additional goals, restrictions and preferences

- Use the existing Python/FastAPI/SQLAlchemy/LightRAG backend and Nuxt web application. Active retrieval uses LightRAG's graph and built-in vector index, not a separate ChromaDB layer.
- Cover admission, early-enrolment procedures, master's admission and open days. Museum, courses and partners remain outside scope.
- Confirmation comes from each procedure owner, rather than an assumed universal expert; public sources alone are insufficient.
- Not recommending a programme is confirmed by the admissions office. Historical comparison without prediction is the conservative product scope; exact warnings and compulsory paid-enrolment suggestions are not separately approved policy.
- Preserve section/UC references. Record still-unspecified release thresholds, recovery objectives and infrastructure decisions before the corresponding freeze.

## 2. Goals analysis

### 2.1 LLM replaceability

**Goal**: Replace generation, retrieval or PDF-vision providers without rewriting channels or business rules (SRS UC-1-1, section 7.4).

**Possible approaches**:

- Direct integration with a particular provider SDK.
- A shared provider interface, specialised adapters and task profiles.

**Analysis**: An abstraction reduces coupling but does not guarantee equivalent output, tools or accounting across providers.

**Decision**: Retain `llm/base.py::BaseLLMProvider`, `llm/factory.py` and `llm/providers/`. `LLM_PROVIDER`, `LIGHTRAG_LLM_PROVIDER` and `PDF_PARSER_PROVIDER` select providers independently; `llm/profiles.py` defines task parameters. Changes require appropriate golden-dataset/tool checks. Operational fallback is a target procedure to exercise, not a capability proven by a configuration switch.

### 2.2 Automated answer relevance testing

**Goal**: Accumulate verified improvements after application, model and content changes (SRS UC-5-2).

**Analysis**: Retrieval-only tests miss FAQ, abbreviation expansion, tools and policy. Offline integration checks do not establish live-model quality or expert approval.

**Decision**: Use the implemented `evals/` framework around `pipeline.llm_client.ask_local_llm`: YAML v1 scenarios, assertions, optional rubric-based judge, bounded concurrency/timeouts and reviewed baseline. CI includes an isolated offline gate. Target release checks add owner-confirmed real questions, controlled live evaluation and release thresholds. All eight current scenarios have null confirmation metadata; the framework exists, but the expert-confirmed release dataset remains work to complete.

### 2.3 Knowledge base administration

**Goal**: University staff correct answers/routes without developers (SRS UC-2-1, UC-2-2, UC-4-1).

**Analysis**: CRUD screens do not provide provenance, confirmation, expiry, history or a content-only role. SQL persistence alone does not complete publication across LightRAG and process-local caches.

**Decision**: Extend Nuxt/FastAPI with the target lifecycle: draft → confirmation/approval → publication → indexing → visible serving revision, with history and rollback. Persist authoritative sources and immutable revision history in PostgreSQL, retaining enough material to rebuild indexes. Procedure/route records include owner/source, confirmer/date and validity. Enforce content permissions and publication state in the API. These are target capabilities, not existing model/table claims.

### 2.4 Efficient Knowledge Retrieval (FAQ vs. RAG)

**Goal**: Return suitable curated answers quickly and reduce cost without substituting a neighbouring answer (SRS UC-3-1, section 7.2).

**Decision**: Preserve abbreviation expansion and semantic FAQ matching before RAG/generation. FAQ hits skip generation but may require embeddings. A similarity threshold does not guarantee 100% accuracy. Target eligibility checks exclude expired/unapproved procedural records from FAQ and retrieval, and policy checks apply across paths. Matching failures, low similarity and dependency outages have distinct outcomes.

### 2.5 Systematic Knowledge Base Expansion

**Goal**: Add public documents and procedural knowledge without losing confirmed work (SRS UC-2-1, UC-2-3).

**Decision**: Keep URL/file parsing as a candidate-content producer. Target extraction creates drafts/proposals and never overwrites a human-confirmed revision. Publication updates LightRAG from versioned sources. Persist index-update state separately, preserve the last usable source revision on failure and support retry/rebuild. SQL and file-backed LightRAG are not one transaction; existing failure handling does not prove this complete recovery workflow.

### 2.6 Transparency and Quality Control (Audit Logs)

**Decision**: Keep request/message logs and add target linkage to serving content/policy revisions, publication history and evaluation configuration. Measure latency, failures and full model usage without treating partial counts as billing totals. Minimise personal data and protect raw traces. Before launch two appointed recipients must be able to receive critical alerts and use the recovery runbook (SRS UC-5-1, sections 6 and 7.3).

### 2.7 Automated Question Categorization and Analytics

**Decision**: Reuse topic classification/statistics; extend them with the unanswered-question/editor queue and one-action feedback. Define weekly unique users, real-question count, unanswered rate and feedback rate before launch. Anonymised, confirmed real questions expand content and the dataset. Acceptance requires actual usage and staff corrections, not merely a dashboard (SRS UC-1-1, UC-5-1).

### 2.8 Regression Testing and Quality Benchmarking

**Decision**: Version reference scenarios/baselines and associate runs with application/content/model configuration. Only confirmed answer-policy rules become mandatory policy assertions; factual checks, unsafe-routing cases, expiry and failure behaviour still need coverage. Retain actual per-case outcomes and distinguish offline integration from live quality. The current evaluation page uses incompatible fields and fixed fallback metrics; align it with the report before using it as release evidence.

Trace checks to SRS: UC-1-1/UC-3-1 cover answers, onboarding and policy; UC-2-1/UC-2-2/UC-2-3 cover publication, expiry and rollback; UC-4-1/UC-4-2 cover access; UC-5-1/UC-5-2 cover feedback/evaluation; UC-1-2 belongs to Release 3. Release 2 comparison/widget and Release 3 ranking do not gate Release 1. Offline CI exists; production promotion, content-change gates and live quality coverage are target release work.

## 3. Solution description

The current system has separate bot, API and scheduler processes, shared PostgreSQL/Redis and LightRAG storage, and a Nuxt administration application. The target adds applicant web chat and a versioned content/policy workflow. Process separation alone does not establish security isolation or transactional consistency across stores.

### 3.1 Modules and subsystems

**Bot Module** (`bot/`).
Telegram (`bot/telegram_bot.py`, aiogram) and MAX (`bot/max_bot.py`, maxapi) delegate commands/questions to `bot/core.py`; adapters handle delivery/formatting. Commands include `/start`, `/track`, `/untrack`, `/reset` and `/feedback`. Release 1 onboarding exposes released capabilities; tracking is enabled for Release 3. Target web requests reach the same product orchestration through a dedicated API boundary without staff JWT credentials.

**FAQ Module** (`faq/`).
Current matching returns curated answers before retrieval/generation. Target publication propagates eligible revisions to every serving process and excludes expired/unconfirmed procedural content. Reloading the API singleton alone does not refresh the bot singleton.

**Abbreviation Expander Module** (`abbrev/`).
Current expansion precedes FAQ/retrieval and supports domain matching. Published changes require cross-process refresh under the target workflow.

**Classification Module**.
Current model-assisted classification assigns topics to input logs. A topic classification does not confirm an answer or contact route.

**LLM Module** (`llm/`).
Provider implementations and profiles (`CHAT`, `GRAPH`, `PARSER`, `VISION`, `INTENT`, `TITLE`, `EMBEDDING`) are separate from product logic. **Product orchestration** is in `pipeline/llm_client.py`, versioned prompts in `pipeline/prompts.py`, and tools in `pipeline/tools/`. The existing SQL admission-score tool is a foundation for Release 2, not the complete comparison/clarification experience. Target policy records resolve to a known serving version; maintaining response rules must not require ad hoc developer prompt edits.

**RAG Module** (`rag/`).
`rag/retriever.py` wraps LightRAG with optional Corrective RAG in `rag/crag.py`. CRAG uses faculty/programme reference data, filters/grades evidence and can retry a reformulated query. `rag/loader.py` handles ingestion. Retrieval failure differs from an empty result. There is no active parallel ChromaDB retrieval path; leftover dependencies are not architecture.

**Knowledge Graph Module (LightRAG)**.
`rag/graph_memory.py` manages graph and built-in vector storage. Default storage is file-backed; optional `LIGHTRAG_STORAGE=postgres` moves KV/document-status data to PostgreSQL, while graph/vectors remain files. Target confirmed source records are authoritative and indexes must be rebuildable. Until recovery is demonstrated, back up both SQL data and LightRAG files.

**Parser Module** (`parser/`).
Sources include NSU pages, rankings, historical passing scores and PDF/vision extraction. Target parser output is a reviewable proposal. Ranking parsing is required for Release 3; other parsers develop according to selected topics rather than blocking all Release 1 work.

**Scheduler Module** (`scheduler/`).
Current ranking updates persist changed positions and notification-outbox rows in one SQL transaction. Delivery and sent/failed updates occur later; retries do not prove exactly-once delivery. Release 3 needs fetch-failure, retry, concurrency, unsubscribe and latency checks. Target content-expiry enforcement must operate without enabling the seasonal ranking scheduler.

**Authentication Module** (`api/auth/`).
Current JWT/bcrypt authentication supports `superadmin`, `admin`, `viewer`, invitations and initial-account bootstrap. Content-only editing is a target permission boundary, not a current enum value. Procedure-owner confirmation and API permission to publish are separate requirements; see section 7.

**Analytics & Logging Module** (`api/routes/{message_log,stats,system_logs,topic}.py`).
Current logs, topics, popular-question clustering and statistics support inspection. Target editor queues, complete accounting, one-action feedback and critical alerts extend this into an operational quality loop. Existing logs alone do not establish these capabilities.

**Database Module** (`db/`).
Current storage comprises:

- PostgreSQL (SQLAlchemy/Alembic): users, rankings/subscriptions, notification outbox, messages/logs, feedback, FAQ/abbreviations, faculties/programmes, historical scores, topics, settings, staff accounts and invitations.
- Redis: conversation history, dialog/transient flags and evaluation status.
- LightRAG files: graph, vectors and default KV/document status, with optional PostgreSQL KV/status.

The target adds source/revision/approval records for procedures, routes and policies, including expiry and publication/index status. Exact migrations/API schemas are implementation work. Retention/deletion must cover operational and derived data; rebuilding indexes must not reintroduce deleted or ineligible records.

**Web GUI Module** (`abitur-web` repository).
Current Nuxt pages serve administration of content, references, conversations, feedback, statistics, settings and evaluations. `/rating` provides synthetic ranking support, not applicant chat. Target Release 1 adds standalone applicant chat and content-workflow screens; Release 2 embeds the same chat on nsu.ru. Public chat exposes applicant operations, while staff APIs remain authenticated. Backend contracts and frontend generated/local types must evolve together.

**Testing / Evaluation Module** (`evals/`).
Current evaluation invokes product `ask_local_llm`, including FAQ/abbreviation/tool paths. YAML v1, assertions, optional judge, baseline and offline CI exist. API-triggered evaluation is live and uses configured services; offline fixtures run in a separate process. Eight current cases lack owner confirmation. Target evidence requires confirmed coverage, correct UI reporting and checks for content/model changes as well as code.

### 3.2 Deployment

Backend Compose defines `bot`, `api`, `scheduler`, `postgres`, `redis`; Nuxt is separate. These are three application processes plus two data services. Bot bootstrap performs schema/migration/seed work; deployment must control ordering instead of assuming safe independent initialisation by every process.

**Target release topology**:

- Telegram/MAX use outbound polling, with one polling owner per bot token.
- Nuxt serves staff UI and Release 1 public chat; an HTTPS reverse proxy exposes necessary web/chat and protected administrative routes.
- FastAPI retains staff endpoints and adds a narrowly scoped public chat interface reusing the answer pipeline. No public chat route is established in the reviewed baseline.
- PostgreSQL/Redis remain internal. Bot/API share LightRAG storage as required; additional replicas need demonstrated cache/storage coordination.
- The university server obtains deployment jobs/artifacts through outbound connectivity. Required checks after merge promote a tested revision automatically, using a separate test environment, smoke checks and a documented rollback command.
- Scheduler/ranking activation is required for Release 3; Release 1 content maintenance, expiry and chat operate independently.

**Current limitations**: Compose publishes `8000:8000` on host interfaces. HTTPS/proxy/public-chat topology and automatic production delivery are target work. PostgreSQL/Redis have no host-published ports. The reviewed backend workflow performs PR checks, including offline evals; it is not a production deployment pipeline. Actual deployment health, network approvals, restore and alert ownership remain launch checks.

## 4. Key architectural elements

### 4.1 Retrieval-Augmented Generation pipeline

1. A channel adapter validates input and resolves conversation identity; target identity includes channel/user/session boundaries.
2. `pipeline.llm_client.ask_local_llm` expands abbreviations and checks FAQ first.
3. On a suitable eligible FAQ hit, return the curated answer without answer generation.
4. Otherwise retrieve with LightRAG and optional CRAG evidence filtering/grading. History is auxiliary and the current question is added explicitly.
5. Generate with the selected provider and tools; historical scores come from SQL. Target Release 2 comparison clarifies missing context and computes historical differences without predicting admission.
6. Target record/policy checks enforce valid procedural evidence and applicable confirmed rules. If evidence is absent, offer only a current confirmed route, or state that both answer and route are unknown.
7. Format/deliver the result and record trace, feedback context and usage. Target traces identify serving content/policy versions.

**Current versus target failure handling**: pipeline history reads/writes catch Redis failures, so the older Risk-table statement that every answer necessarily fails without Redis no longer describes this layer accurately. Bot commands/session resolution, API status and other dependencies need separate failure checks. Retrieval outage has a distinct code path, but checking tool invocation alone does not prove a successfully grounded tool answer. Complete graceful degradation, confirmation/expiry enforcement and safe FAQ-only operation require release validation.

### 4.2 Admission ranking parsing and tracking

Subscription → source fetch/parse → comparison with the last successful snapshot → SQL commit for positions/outbox → messenger delivery → sent/failed update. Failed fetches must not replace valid snapshots with empty lists. Durable retry exists, but send-then-mark crashes and concurrent workers may duplicate delivery; exactly-once semantics are not claimed.

Release 3 measures the whole source-update-to-notification interval, including polling and retries. The synthetic Nuxt endpoint is a test source, not an authoritative admission feed. Supplying an applicant ID requests tracking but does not verify ownership of that identity.

### 4.3 Automated answer relevance testing

The evaluator selects static YAML scenarios, runs the product pipeline with bounded concurrency/timeouts, applies assertions and optionally calls a judge. Reports retain `total`, `passed_perfectly`, `rag_results`, `faq_results` and add `results`, `mode`, `pass_rate`, `skipped_ids`. Baseline/threshold violations fail the CLI gate. Offline CI substitutes external dependencies; live evaluation uses models/stores and can persist logs/history.

Target quality checks link anonymised real questions, owner confirmations and policy status to the release dataset. Controlled live runs assess model/content quality and budgets. Record dataset/model/application/content revisions and compare compatible configurations.

Current web `/testing` expects `accuracy`, `recall`, `avg_latency`, `summary` and inserts fixed positive fallbacks; these are not measurements. Align this contract and remove misleading defaults before using the page for acceptance. Durable run history and safe concurrent-start control are target work, not guarantees of current Redis last-result/background-task handling.

### 4.4 Knowledge base administration via Web GUI

Target flow: editor correction/parser proposal → versioned draft → procedure-owner confirmation and authorised approval → publication → index update → propagation to all serving processes → measured answer change. Rollback restores a valid source version and updates indexes/caches. Extraction cannot overwrite human-confirmed content.

Procedural/route records carry source, owner/confirmer, dates and validity. Expired records return for rechecking and are excluded as confirmed even if background refresh is delayed. Policies retain status/version history; publication mechanics do not make unconfirmed wording mandatory policy.

Current CRUD, SQL metadata, local FAQ/abbreviation reload and LightRAG updates are building blocks, not the whole workflow. Persist publication/index state, retry failures and expose the serving revision. Verify the full cycle with a university editor and a second serving process; HTTP success alone is insufficient.

## 5. Platform

- **Server platform**: Linux x86-64 in the target university deployment, approved outbound provider/messenger access and inbound HTTPS for web/chat.
- **Client platforms**: Telegram/MAX clients, public web chat and staff browser UI; embedded nsu.ru widget in Release 2.
- **Programming languages**: Python >=3.12 (reviewed CI: 3.13), TypeScript/Vue; pin the release runtime, with Node.js 24 for the web environment.
- **Frameworks and libraries**: aiogram, maxapi, FastAPI/uvicorn, SQLAlchemy/asyncpg, Alembic, Redis client, LightRAG, relevant embedding integrations, OpenAI/Gemini SDKs, PyMuPDF, PyJWT and bcrypt.
- **Storage**: PostgreSQL, Redis, LightRAG graph/vector files and optional PostgreSQL KV/document status. Legacy Chroma package declarations do not describe active retrieval.
- **Frontend stack**: Nuxt 4, Pinia, Nuxt UI, Tailwind CSS; pnpm 9.15.4 in the manifest.
- **External services**: Telegram/MAX APIs, selected model/embedding providers and NSU sources; choices are recorded per release.

## 6. Token Consumption

- Previous figures of “7000–8000 tokens per uncached request” and “500–1000 per FAQ request” are not validated current averages or acceptance limits.
- Account for the full request: embeddings, CRAG grading/reformulation, generation/tools, retries and auxiliary classification where applicable. Record judge/ingestion costs separately from interactive answers.
- FAQ skips generation but may require embeddings. Concurrency and per-call limits do not establish a request-wide budget.
- Risk-table records quota exhaustion from 11+ calls on a question. Before freeze, set a numeric budget against selected provider quotas and load, measure it and fail the gate on excess. Current logged totals are not proof of complete accounting.
- Exercise limited operation, provider switching and recovery under quota exhaustion; do not report it as missing knowledge. Exact budgets and measured baselines are release artifacts to establish.

## 7. Security

This section distinguishes source-supported controls from target safeguards requiring implementation or demonstration before public launch. It does not certify deployed security.

### 7.1 Threat model and assets

**Protected assets**:

- Staff accounts, JWTs, invitations and publication permissions.
- Applicant/channel identifiers, histories, feedback and dataset candidates.
- Confirmed content, provenance, route/policy versions, approvals and recovery history.
- Provider/bot credentials, databases, backups and indexes.

**Considered threat actors**:

- Anonymous attackers against login, public chat and ingestion.
- Users submitting prompt injection, abusive requests or misleading identity claims.
- Compromised staff accounts attempting privilege escalation or unauthorised publication.
- Untrusted source content and accidental overwrites, stale routes or credential disclosure.

Public chat adds an external input boundary; editor permissions and approval add internal boundaries. Processes sharing stores/credentials are not automatically separate security domains.

### 7.2 Authentication and session management

- Current staff authentication uses JWTs/bcrypt and API checks of active accounts. Frontend cookie presence is only a navigation aid.
- Registration permits first-account superadministrator bootstrap, then requires invitations. Target setup controls this before public exposure and tests concurrent bootstrap/invite reuse; “all registration is exclusively invited” would misdescribe current code.
- Telegram/MAX use polling with bot credentials; no webhook-signature control is claimed for that topology.
- Public web chat needs scoped sessions without exposing/reusing staff tokens. Exact session/API contracts remain implementation work.
- Target conversation identities distinguish channel and user/session. Current constructions differ between channels/groups, so Redis alone does not prove isolation. Test collisions, group behaviour and feedback attribution; account linking requires verification.
- Define token expiry/rotation/invalidation and deactivation behaviour operationally. Clearing a browser cookie is not server-side revocation.

### 7.3 Authorization and role-based access control

Target responsibilities follow SRS actors:

- **`superadmin`** — staff account, role and invitation management plus administrative access.
- **`admin`** — authorised content/reference management, publication, evaluation and settings.
- **`viewer`** — authorised read access; no content/account/operational mutations.
- **Content editor** — drafts, review submissions and permitted content-history operations, without credential/account/infrastructure control. Publication requires recorded domain confirmation and an authorised publishing action.

Current code has only the first three enum roles. Several content reads require admin; feedback status mutation accepts any authenticated staff member, including viewer. The target read-only/editor matrix is therefore not already implemented. Validate every role/action server-side, including future public-chat/publication routes; hiding controls is insufficient.

### 7.4 Secret management

- Credentials come from runtime configuration; local environment files must not be committed or exposed through logs, generated artifacts or public-content backups.
- Target production uses protected deployment configuration/storage. A managed secret store or Docker Compose secrets deployment is not established by the reviewed Compose environment-file references.
- Rotate provider/bot/signing credentials through documented procedures, including JWT invalidation and affected-process handling.
- Secret-file contents and effective production values were not inspected; absence of secrets from all logs/images/history is not asserted without an audit.

### 7.5 Transport and network security

- Target web/chat and staff traffic use HTTPS through a reverse proxy with explicit origin/route policies; remove or restrict direct backend exposure as part of that change.
- Current Compose publishes API port 8000 on host interfaces. PostgreSQL/Redis have no host-published ports; actual deployment exposure still needs verification.
- Messenger polling requires outbound access, without webhook ports; target deployment-job retrieval also uses outbound connectivity.
- Restrict storage/data-service permissions. Shared networks/volumes alone do not contain a compromised process.

### 7.6 Personal data and logging

- Before launch define collected fields, external-LLM transfers, anonymisation, retention and deletion for identifiers, histories, logs, feedback and datasets. Clean real questions before adding them to the golden dataset.
- Restrict raw traces/backups while retaining necessary provenance/audit records.
- Applicant ID is not identity proof. `/untrack` stops tracking and `/reset` changes dialog state; neither demonstrates deletion of all SQL logs, backups or derived data.
- Test target deletion/restoration procedures so rebuilds/backups do not reintroduce deleted personal data. Endpoint names do not prove compliance with retention rules.
- Exclude credentials and minimise sensitive input in logs. Existing detailed logging does not establish this requirement is already satisfied.

### 7.7 Input validation and abuse prevention

- Current schemas, message/file limits and bot rate limits provide controls. Target public chat, uploads and the whole service need validated per-user/global budgets, timeouts and load tests.
- Treat user/source text as untrusted. Prompt separation and FAQ matching do not prove injection resistance or prevent fabricated routes by themselves.
- Confirmation, expiry, policy checks and approval add publication/serving controls. Extraction remains a proposal until authorised publication.
- Validate ingestion URLs/file types/sizes and restrict unsafe network access before processing; module separation is not a parser sandbox.
- Test session isolation, tool arguments and authorisation against adversarial inputs. Supplement profile limits with the request-wide budget in section 6.

### 7.8 Operational security and updates

- Review Alembic migrations and coordinate bootstrap/deployment; concurrent starts cannot be assumed safe. Pin artifacts/dependencies and retain a recoverable revision.
- Target automatic delivery checks changes before promotion, then runs smoke/quality checks with a documented rollback path. Content has an independent auditable publication/recovery cycle.
- Back up confirmed sources and current LightRAG files; test SQL restore and index rebuild, recording recovery objectives/results. Optional PostgreSQL LightRAG mode does not eliminate file backups until recovery is proven.
- Before launch appoint two or more alert recipients, verify permissions and exercise limited mode/provider switching/rollback without assuming continuous developer presence. Repair times depend on an assigned responsible person.
- Use release-specific SRS quality, availability and usage evidence. Historical risks and current mitigations differ: history-loss handling and offline CI exist in source; complete resilience, expert-confirmed coverage and target operational/content workflows remain to be verified.
