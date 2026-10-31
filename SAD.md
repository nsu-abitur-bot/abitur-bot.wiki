# Software Architecture Document — Abitur Bot (Telegram + MAX for NSU applicants)

## 0. Authors

- **Marat Timofeev** — technical architecture and integration decisions.
- **Maxim Vylegzhanin** — deployment, infrastructure and Telegram/MAX integration.
- **Mikhail Deshin** — backend, API and PostgreSQL data access.
- **Alexander Ermakov** — knowledge preparation and quality checks for data and answers.

## 1. Goals and limitations

This 2026–2027 academic-year revision follows [Vision](Vision), [SRS](Software-Requirements-Specification), [Risk-table](Risk-table) and the [Release plan](План-релиза). Release 1 serves applicants in Telegram/MAX and staff through the administration panel. Release 2 adds the extended content/operations workflow and historical-score comparison; an nsu.ru widget requires agreement with the website owners.

**Source review (2026-10-31)**: backend [`ba4f931`](https://github.com/nsu-abitur-bot/abitur-bot/tree/ba4f9315d4d2ef4da2a2bb45c3983a953cc4446a), scoped to indexing, document persistence, cache loading, answer routing and Compose. Frontend observations retain the earlier [`31b5536`](https://github.com/nsu-abitur-bot/abitur-web/tree/31b5536ebd5fc33d0fa3bb50d14bec325d65631d) review from 2026-10-24. Implemented behaviour below is source evidence; the selected publication protocol and deployment diagrams specify work to deliver by the indicated release. Runtime behaviour and production deployment were not tested in this review.

### 1.1 Key functional requirements

- Grounded answers about NSU admission and the first weeks after enrolment in Telegram and MAX (Release 1).
- Procedural knowledge collected from responsible university staff, with provenance, confirmation and expiry; hand-offs only through current confirmed routing records (Release 1).
- Basic staff-panel corrections of confirmed sources, visible in both messengers without a code release (Release 1); in-application drafts, approval, version history and content rollback (Release 2).
- Answer policies with recorded sources and `confirmed`, `observed practice` and `proposed` statuses; a versioned in-application registry is Release 2. The confirmed programme-choice rule prohibits recommending which programme to choose.
- Product-pipeline evaluation, feedback and measured quality/usage information (Release 1).
- Personal historical-score comparison with clarifying questions (Release 2); an embedded nsu.ru widget only after agreement with the website owners.
- Admission-list tracking by 7-character applicant ID and change notifications (Release 3).
- Staff authentication and existing roles (Release 1); content-only editor permissions (Release 2).

### 1.2 Non-functional requirements

- **Performance**: SRS NFR-2 sets 30 seconds per public response and one hour for Release 3 notifications. NFR-4 sets a draft cap of 3 provider calls per question, including embeddings, CRAG, retries and auxiliary work; record tokens and provider quotas separately.
- **Availability**: Target 99.0% per calendar month for public channels, with documented probes and aggregation rules.
- **Reliability**: SRS NFR-6 sets draft RTO <=4 hours and RPO <=24 hours for the accepted release. Release 1 uses manual recovery and matching SQL/LightRAG backups; one-command rollback and verified index rebuilding belong to Release 2.
- **Scalability**: Demonstrate launch and campaign capacity separately; shared storage and process-local state are explicit constraints.
- **Extensibility**: Channel/provider adapters reuse common answer and policy logic.
- **Security**: Server-side authorisation, controlled staff onboarding, isolated conversations and defined personal-data handling.
- **Operability**: A responsible operator, basic health/error inspection, backups and documented manual deployment/recovery (Release 1). Automated delivery, expanded monitoring/alerts, two alert recipients, one-command rollback and recovery exercises are Release 2.

### 1.3 Architectural goals

- Support messenger answers and basic staff content corrections in Release 1; extend the content lifecycle in Release 2. A website widget is conditional on website-owner agreement.
- Make confirmed source records authoritative and retrieval indexes rebuildable derivatives.
- Keep product orchestration above retrieval, FAQ, data services and providers; evaluate the same orchestration used by the channels.
- Make content/policy publication visible to every serving process, with failure reporting and recovery.
- Keep unfinished Release 2/3 features from blocking the first off-season public launch.

### 1.4 Additional goals, restrictions and preferences

- Use the existing Python/FastAPI/SQLAlchemy/LightRAG backend and Nuxt web application. Active retrieval uses LightRAG's graph and built-in vector index, not a separate ChromaDB layer.
- Cover admission, early-enrolment procedures, master's admission and open days. Museum, courses and partners remain outside scope.
- Confirmation comes from each procedure owner, rather than an assumed universal expert; public sources alone are insufficient.
- Not recommending a programme is confirmed by the admissions office. Historical comparison without prediction is the conservative product scope; exact warnings and compulsory paid-enrolment suggestions are not separately approved policy.
- Preserve FR/NFR and UC references. Release 1 scope and requirements freeze on 13 November 2026; record draft criteria, verification methods and remaining work with owners/target dates. Implementation completion and launch are separate milestones.

## 2. Goals analysis

### 2.1 LLM replaceability

**Goal**: Replace generation, retrieval or PDF-vision providers without rewriting channels or business rules (SRS FR-1, UC-1, NFR-8).

**Possible approaches**:

- Direct integration with a particular provider SDK.
- A shared provider interface, specialised adapters and task profiles.

**Analysis**: An abstraction reduces coupling but does not guarantee equivalent output, tools or accounting across providers.

**Decision**: Retain `llm/base.py::BaseLLMProvider`, `llm/factory.py` and `llm/providers/`. `LLM_PROVIDER`, `LIGHTRAG_LLM_PROVIDER` and `PDF_PARSER_PROVIDER` select providers independently; `llm/profiles.py` defines task parameters. Changes require appropriate golden-dataset/tool checks. Operational fallback is a target procedure to exercise, not a capability proven by a configuration switch.

### 2.2 Automated answer relevance testing

**Goal**: Accumulate verified improvements after application, model and content changes (SRS FR-8, UC-8, NFR-3/NFR-4).

**Analysis**: Retrieval-only tests miss FAQ, abbreviation expansion, tools and policy. Offline integration checks do not establish live-model quality or expert approval.

**Decision**: Use the implemented `evals/` framework around `pipeline.llm_client.ask_local_llm`: YAML v1 scenarios, assertions, optional rubric-based judge, bounded concurrency/timeouts and reviewed baseline. CI includes an isolated offline gate. SRS NFR-3 defines a draft 50-question manifest and 90% pass threshold, with actual reviewer/date/source and confirmation level. The temporary team-review policy in #346 is internal; expert/owner confirmation is recorded separately when obtained. A target size or a written plan does not establish dataset readiness or live quality.

### 2.3 Knowledge base administration

**Goal**: University staff correct answers/routes without developers (SRS FR-4/FR-5/FR-9, UC-4/UC-5/UC-9).

**Analysis**: CRUD screens do not provide provenance, confirmation, expiry, history or a content-only role. SQL persistence alone does not complete publication across LightRAG and process-local caches.

**Release 1**: Staff correct confirmed sources through the panel, record source/confirmation/validity and verify the result in both messengers. Confirmation can be recorded alongside the source.

**Decision**: Store immutable confirmed source revisions in PostgreSQL, prepare the index before activating a publication and make the active version explicit to bot/API. Section 4.4 specifies editorial states, process refresh and failure recovery. This gives staff a traceable correction/rollback path and keeps unfinished content out of answers; the full workflow is Release 2.

### 2.4 Efficient Knowledge Retrieval (FAQ vs. RAG)

**Goal**: Return suitable curated answers quickly and reduce cost without substituting a neighbouring answer (SRS FR-2, UC-2, NFR-2/NFR-4).

**Decision**: Preserve abbreviation expansion and semantic FAQ matching before RAG/generation. FAQ hits skip generation but may require embeddings. A similarity threshold does not guarantee 100% accuracy. Target eligibility checks exclude expired/unapproved procedural records from FAQ and retrieval, and policy checks apply across paths. Matching failures, low similarity and dependency outages have distinct outcomes.

### 2.5 Systematic Knowledge Base Expansion

**Goal**: Add public documents and procedural knowledge without losing confirmed work (SRS FR-4/FR-6, UC-4/UC-6).

**Decision**: Extraction creates a candidate for review. Release 1 uses confirmed sources and controlled updates; Release 2 builds isolated index generations from an approved manifest. The implemented indexer from PR #340 preserves old document references on add/readiness failure and safely handles shared chunks. Section 4.4 defines the publication boundary and durable recovery still to implement.

### 2.6 Transparency and Quality Control (Audit Logs)

**Decision**: Keep request/message logs and add target linkage to serving content/policy revisions, publication history and evaluation configuration. Measure latency, failures and full model usage without treating partial counts as billing totals. Minimise personal data and protect raw traces. Release 1 needs a responsible operator with basic inspection and manual recovery access; Release 2 adds two alert recipients and recovery exercises (SRS FR-7, UC-7, NFR-5/NFR-6).

### 2.7 Automated Question Categorization and Analytics

**Decision**: Reuse topic classification/statistics and inspect feedback/unanswered questions in Release 1. Release 2 adds the dedicated editor queue and one-action feedback. Define weekly unique users, real-question count, unanswered rate and feedback rate before launch. Anonymised, confirmed real questions expand content and the dataset. Acceptance requires actual usage and staff corrections (SRS FR-1/FR-7, UC-1/UC-7).

### 2.8 Regression Testing and Quality Benchmarking

**Decision**: Version reference scenarios/baselines and associate runs with application/content/model configuration. Only confirmed answer-policy rules become mandatory policy assertions; factual checks, unsafe-routing cases, expiry and failure behaviour still need coverage. Retain actual per-case outcomes and distinguish offline integration from live quality. The frontend review from 2026-10-24 found incompatible report fields and fixed fallback metrics. Validate the active frontend revision against actual report data before using it as release evidence.

Trace checks to SRS: UC-1/UC-2 cover answers, onboarding and policy; UC-4/UC-5/UC-6 cover publication, expiry and rollback; UC-9/UC-10 cover access; UC-7/UC-8 cover feedback/evaluation; UC-3 belongs to Release 3. Release 1 checks basic staff corrections, confirmed answers and quality reports. Full content approval/history/rollback and automated content/model gates belong to Release 2, together with comparison and the conditional widget; ranking belongs to Release 3. Offline CI already exists; automatic production promotion is Release 2 work.

## 3. Solution description

The current system has separate bot, API and scheduler processes, shared PostgreSQL/Redis and LightRAG storage, and a Nuxt administration application. Release 2 adds a versioned content/policy workflow and, if agreed with the website owners, an nsu.ru widget. Process separation alone does not establish security isolation or transactional consistency across stores.

### 3.1 Modules and subsystems

**Bot Module** (`bot/`).
Telegram (`bot/telegram_bot.py`, aiogram) and MAX (`bot/max_bot.py`, maxapi) delegate commands/questions to `bot/core.py`; adapters handle delivery/formatting. Commands include `/start`, `/track`, `/untrack`, `/reset` and `/feedback`. Release 1 onboarding exposes released capabilities; tracking is enabled for Release 3. If agreed for Release 2, widget requests reuse product orchestration through a dedicated API boundary without staff JWT credentials.

**FAQ Module** (`faq/`).
Current matching returns curated answers before retrieval/generation. FAQ changes currently reload only the API process handling the mutation. The selected revision check in section 4.4.2 refreshes every serving process and excludes expired/unconfirmed procedural content.

**Abbreviation Expander Module** (`abbrev/`).
Current expansion precedes FAQ/retrieval and supports domain matching. API mutations reload the local expander; bot/API startup loads separate SQL snapshots. Cross-process revision checks follow section 4.4.2.

**Classification Module**.
Current model-assisted classification assigns topics to input logs. A topic classification does not confirm an answer or contact route.

**LLM Module** (`llm/`).
Provider implementations and profiles (`CHAT`, `GRAPH`, `PARSER`, `VISION`, `INTENT`, `TITLE`, `EMBEDDING`) are separate from product logic. **Product orchestration** is in `pipeline/llm_client.py`, versioned prompts in `pipeline/prompts.py`, and tools in `pipeline/tools/`. The existing SQL admission-score tool is a foundation for Release 2, not the complete comparison/clarification experience. Target policy records resolve to a known serving version; maintaining response rules must not require ad hoc developer prompt edits.

**RAG Module** (`rag/`).
`rag/retriever.py` wraps LightRAG with optional Corrective RAG in `rag/crag.py`. CRAG uses faculty/programme reference data, filters/grades evidence and can retry a reformulated query. `rag/loader.py` handles ingestion; `api/services/document_indexer.py` coordinates version replacement for uploads/updates. Retrieval failure differs from an empty result. There is no active parallel ChromaDB retrieval path; leftover dependencies are not architecture.

**Knowledge Graph Module (LightRAG)**.
`rag/graph_memory.py` manages graph and built-in vector storage. Default storage is file-backed; optional `LIGHTRAG_STORAGE=postgres` moves KV/document-status data to PostgreSQL, while graph/vectors remain files. The chosen source-revision store is authoritative; section 4.4 specifies generation rebuilding and visibility. Current code has process-local locks and file-signature/cache-marker refresh, which do not establish cross-process publication isolation. Keep SQL and file backups until rebuilding is verified.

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

Release 1 retains source/confirmation/validity information for procedures, routes and policies. Release 2 adds immutable revision/approval records and publication/index state. Exact migrations/API schemas are implementation work. Retention/deletion must cover operational and derived data; rebuilding indexes must not reintroduce deleted or ineligible records.

**Web GUI Module** (`abitur-web` repository).
Current Nuxt pages serve administration of content, references, conversations, feedback, statistics, settings and evaluations. `/rating` provides synthetic ranking support, not applicant chat. Release 1 retains the authenticated staff panel. Release 2 adds extended content-workflow screens and may add a widget on nsu.ru after website-owner agreement. The widget would expose applicant operations through a separate boundary. Backend contracts and frontend generated/local types must evolve together.

**Testing / Evaluation Module** (`evals/`).
Current evaluation invokes product `ask_local_llm`, including FAQ/abbreviation/tool paths. YAML v1, assertions, optional judge, baseline and offline CI exist. API-triggered evaluation is live and uses configured services; offline fixtures run in a separate process. Eight current cases lack owner confirmation. Target evidence requires confirmed coverage, correct UI reporting and checks for content/model changes as well as code.

#### 3.1.1 Component diagram

The diagram shows the selected publication design. The publication worker, version registry and revision-aware caches are additions; the messenger adapters, answer pipeline, staff API and stores already exist.

```mermaid
flowchart TB
    Applicants["Applicants: Telegram / MAX"] --> Bot["Messenger adapters and BotCore"]
    Bot --> Answers["Answer pipeline"]
    Staff["University staff"] --> Panel["Nuxt staff panel"]
    Panel --> API["FastAPI: authentication and content"]
    API --> SQL[("PostgreSQL: content, confirmations and published revision")]
    API -. "publication job: Release 2" .-> Worker["Publication worker"]
    Worker --> SQL
    Worker --> Snapshots[("LightRAG workspaces: serving and staging")]
    Worker --> Models
    Answers --> Cache["Local FAQ, abbreviations and policy snapshot"]
    Cache -. "revision check: design" .-> SQL
    Answers --> Retrieval["Retrieval and CRAG"]
    Retrieval --> Snapshots
    Answers --> Models["Model and embedding providers"]
    Answers --> Tools["Structured-data tools"]
    Tools --> SQL
    Answers --> Redis[("Redis: conversation context")]
    Answers --> SQL
```

### 3.2 Deployment

Backend Compose defines `bot`, `api`, `scheduler`, `postgres`, `redis`; Nuxt is separate. These are three application processes plus two data services. Bot bootstrap performs schema/migration/seed work; deployment must control ordering instead of assuming safe independent initialisation by every process.

**Target release topology**:

- Telegram/MAX use outbound polling, with one polling owner per bot token.
- Nuxt serves the staff UI through protected HTTPS administrative routes in Release 1. An nsu.ru widget and its approved HTTPS route are conditional Release 2 work.
- FastAPI retains staff endpoints. A narrowly scoped widget interface reusing the answer pipeline is conditional Release 2 work.
- PostgreSQL/Redis remain internal. Bot/API share LightRAG storage as required; additional replicas need demonstrated cache/storage coordination.
- Release 1 uses documented manual deployment/recovery and smoke/quality checks. Release 2 adds outbound retrieval of deployment jobs/artifacts, automatic promotion after checks, a separate test environment and one-command rollback.
- Scheduler/ranking activation is required for Release 3; Release 1 content maintenance, expiry and messenger answers operate independently.
- Release 2 adds a publication worker consuming durable SQL jobs, with one fenced writer per knowledge base and versioned workspaces on the shared volume. It runs independently of the seasonal ranking scheduler.

**Current limitations**: Compose publishes `8000:8000` on host interfaces. Protected administrative HTTPS and basic recovery need launch verification; widget topology and automatic production delivery belong to Release 2. PostgreSQL/Redis have no host-published ports. The reviewed backend workflow performs PR checks, including offline evals; it is not a production deployment pipeline. Actual deployment health, network approvals, restore and alert ownership remain launch checks.

#### 3.2.1 Deployment diagram

This is the selected deployment layout. Existing Compose defines bot/API/scheduler, PostgreSQL and Redis and shares the data directory between bot and API. Protected HTTPS and the Release 2 publication worker are deployment work; actual server exposure has not been checked.

```mermaid
flowchart TB
    Messengers["Telegram / MAX APIs"] <--> Bot
    Staff["Staff browser"] --> HTTPS["HTTPS proxy: deployment requirement"]
    HTTPS --> UI["Nuxt staff panel"]
    HTTPS --> API
    subgraph Server["University server: application and storage boundary"]
        HTTPS
        UI
        subgraph App["Application processes"]
            Bot["bot: one polling owner per token"]
            API["api: FastAPI"]
            Scheduler["scheduler: rankings, Release 3"]
            Worker["publication worker: Release 2"]
        end
        SQL[("PostgreSQL: internal network")]
        Redis[("Redis: internal network")]
        Volume[("Shared LightRAG volume: versioned workspaces")]
        Bot --> SQL
        API --> SQL
        Scheduler --> SQL
        Worker --> SQL
        Bot --> Redis
        API --> Redis
        Bot --> Volume
        API --> Volume
        Worker --> Volume
    end
    Bot --> Providers["External model / embedding providers"]
    API --> Providers
    Worker --> Providers
```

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

#### 4.1.1 Question-to-answer diagram

The existing abbreviation → FAQ → retrieval/CRAG → generation/tools path is retained. Version checks and pinned publication snapshots below specify the selected serving protocol; they are not yet implemented in the reviewed pipeline.

```mermaid
sequenceDiagram
    actor User as Applicant
    participant Bot as Messenger / pipeline
    participant SQL as PostgreSQL registry
    participant Cache as Local content snapshot
    participant History as Redis context
    participant RAG as LightRAG / CRAG
    participant LLM as Model provider
    participant Tools as Data tools
    User->>Bot: Question
    Bot->>Bot: Validate input and request limits
    Bot->>SQL: Read published revision and validity
    alt Registry unavailable or snapshot revoked
        Bot-->>User: Explain temporary limitation
    else Eligible published revision
        Bot->>Cache: Reuse or load the matching revision
        Bot->>History: Read optional conversation context
        History-->>Bot: Context or unavailable
        Bot->>Cache: Expand abbreviations and match eligible FAQ
        alt Suitable FAQ hit
            Cache-->>Bot: Confirmed answer
        else Retrieval or structured facts needed
            Bot->>RAG: Query the pinned serving workspace
            RAG-->>Bot: Evidence, no match or retrieval failure
            Bot->>LLM: Question, evidence or tools-only mode, policy
            opt Model requests an allowed tool
                LLM-->>Bot: Tool call and arguments
                Bot->>Tools: Validated query
                Tools->>SQL: Read domain data
                SQL-->>Tools: Facts or missing data
                Tools-->>Bot: Tool result
                Bot->>LLM: Tool result
            end
            LLM-->>Bot: Answer or provider failure
            Bot->>Bot: Check grounding or use an honest limitation and eligible route
        end
        Bot->>SQL: Recheck expiry and withdrawals before delivery
        Bot->>Bot: Discard an ineligible answer or apply safe fallback
        Bot-->>User: Formatted answer or limitation
        opt History storage is available
            Bot->>History: Store conversation context
        end
    end
```

### 4.2 Admission ranking parsing and tracking

Subscription → source fetch/parse → comparison with the last successful snapshot → SQL commit for positions/outbox → messenger delivery → sent/failed update. Failed fetches must not replace valid snapshots with empty lists. Durable retry exists, but send-then-mark crashes and concurrent workers may duplicate delivery; exactly-once semantics are not claimed.

Release 3 measures the whole source-update-to-notification interval, including polling and retries. The synthetic Nuxt endpoint is a test source, not an authoritative admission feed. Supplying an applicant ID requests tracking but does not verify ownership of that identity.

### 4.3 Automated answer relevance testing

The evaluator selects static YAML scenarios, runs the product pipeline with bounded concurrency/timeouts, applies assertions and optionally calls a judge. Reports retain `total`, `passed_perfectly`, `rag_results`, `faq_results` and add `results`, `mode`, `pass_rate`, `skipped_ids`. Baseline/threshold violations fail the CLI gate. Offline CI substitutes external dependencies; live evaluation uses models/stores and can persist logs/history.

Quality checks link anonymised real questions, actual review metadata/confirmation level and policy status to the release dataset (SRS FR-8/NFR-3). The draft gate is 50 reviewed cases and at least 90% passing, with a separate critical-safety gate. Controlled live runs assess answer quality and NFR-4's draft maximum of 3 provider calls per question; offline results remain separate. Record dataset/model/application/content revisions and compare compatible configurations.

The historical frontend check found `/testing` fields and positive fallbacks inconsistent with the evaluator report. Check the active frontend revision before acceptance and display measured report values. Durable run history and safe concurrent-start control need separate validation.

### 4.4 Knowledge base administration via Web GUI

The selected lifecycle separates editorial approval, index construction and the version served to applicants. The decision is to store authoritative source text, provenance, confirmation, validity and publication metadata in PostgreSQL, with LightRAG workspaces as rebuildable search derivatives. Persisting canonical source revisions and the publication registry requires new schema and service work.

Release 1 keeps administrator-operated confirmed corrections and basic propagation to both messengers. Release 2 adds the full lifecycle, immutable source history, isolated index generations and automatic recovery described below.

#### 4.4.1 Content states and responsibility

In the full Release 2 workflow each edit creates a new immutable revision; the last eligible published revision remains available while its replacement is prepared.

| State | Who changes it and under what condition | Serving effect |
| --- | --- | --- |
| `draft` | Administrator, or content editor in Release 2, records text and provenance | Hidden from applicant answers |
| `in_review` | Author submits a complete revision to the procedure owner | Hidden; correction returns it to draft |
| `approved` | Procedure owner confirms substance and validity; authorised administrator records approval | Eligible for publication preparation |
| `published` | Publisher activates a verified index/content snapshot after access and validity checks | Available through the active publication |
| `superseded` | Successful replacement activates a newer revision | Retained as history; new requests use the replacement |
| `expired` | Validity deadline passes; the serving check enforces it even if a worker is delayed | Excluded until a new confirmation and publication |
| `withdrawn` | Authorised administrator revokes content or confirmation with a reason | Revocation blocks affected serving snapshots immediately |

The procedure owner supplies domain confirmation; the administrator performs the authorised application action. A rejection returns the submitted revision to `draft` with a reason. Editing an approved revision creates a new draft and requires renewed confirmation. Rechecking expired content creates a new confirmed revision. A rollback publishes a still-valid historical source revision through the same checks and creates a new publication number and fresh workspace; a workspace awaiting deletion is never reactivated.

Index jobs have separate states: `queued`, `indexing`, `ready`, `failed`; obsolete artifacts can additionally await cleanup. An index failure does not revoke the last valid published content or falsely label a draft as published. The current `Document.status` strings describe operational document checks/indexing; they do not implement these editorial states.

**Alternatives considered:** direct overwrite is simple but loses confirmation/history; in-place drafts can leak into serving. Separate source revisions and an explicit publication action preserve both auditability and the last working answer.

#### 4.4.2 Propagation to bot and API

**Decision:** PostgreSQL is the durable publication registry. Each published content change advances a monotonic revision in the same SQL transaction as the source/pointer update. Before answering, each bot/API process reads that revision and reuses only a matching local snapshot. A changed revision triggers a consistent SQL reload of FAQ, abbreviations, reference/policy data and a fresh graph handle as applicable. The loader must distinguish an empty dataset from a database failure; the current low-level `get_all` methods can return an empty list after an error. Load into a new object, then swap the local reference; each request pins one snapshot for its lifetime. Record the served revision with the answer trace.

The initial Release 1 implementation can use this registry for confirmed mutable SQL rows and a controlled RAG-update gate. The Release 2 registry points to immutable content manifests and isolated graph workspaces. These are selected additions; current FAQ/abbreviation CRUD refreshes only its own API singleton, and bot/API preload separate objects at startup. Graph file-signature checks and the cache-clear marker already help graph refresh but do not acknowledge a published revision across every process.

Direct API-local reload, mandatory process restarts and Redis Pub/Sub alone were considered. Reading the durable revision before a request avoids a lost-notification gap and does not require Redis for content correctness. Pub/Sub may later be a wake-up optimisation. On restart a process loads the latest publication from SQL; its acknowledgment records the revision and last success. The panel distinguishes SQL activation from acknowledgment by each registered serving process. A stale or failed process must reload successfully before serving a new request.

If SQL cannot establish the current eligible revision or snapshot loading fails, explain temporary unavailability instead of claiming a cached revision is current. Redis failure can remove optional dialog history while the content registry remains available. Treat dialog history as conversational context; discard earlier assistant evidence tied to withdrawn/expired revisions. Recheck confirmation expiry and withdrawals before delivery; discard answers made ineligible during processing.

**Release 1 RAG update rule:** serialise writes for each knowledge base, close its RAG-serving gate and drain in-flight RAG requests across bot/API before modifying the shared workspace. Use the indexer, reconcile any failed mutation, reload both processes and check the changed answer before reopening. Eligible FAQ responses may remain available. The cross-process gate, acknowledgments and write lease require implementation; current process-local graph locks do not provide them. Until they exist, source inspection alone cannot establish safe concurrent content publication.

#### 4.4.3 PostgreSQL and LightRAG consistency

**Implemented baseline:** [PR #340](https://github.com/nsu-abitur-bot/abitur-bot/pull/340) adds the shared `api/services/document_indexer.py` used by document uploads and updates:

1. Add content under a new unique `rag_doc_id`.
2. Wait for the status of that exact document. The current code accepts `processed` or `preprocessed`; `failed` and a readiness timeout prevent switching.
3. Commit the new `Document.rag_doc_id`, hash and indexed status in PostgreSQL.
4. Remove the old document using `delete_doc_safe`, preserving shared chunks and repairing their remaining ownership.

This improves failure preservation but leaves publication boundaries to implement. Both candidate and old data can exist in the shared workspace before SQL switching; retrieval does not pin an editorially approved publication. There is no distributed transaction between SQL and files, durable publication-job ledger, cross-process writer lease or compare-and-swap of a source revision in the reviewed indexer.

**Release 2 decision:** apply add → verify → switch → delete to an isolated knowledge-base generation. Keep the currently served workspace immutable. Build a separate workspace from the complete approved source manifest; reference data, FAQ and policy snapshots carry the same publication identifier. Namespace every graph/vector/KV/status store by that workspace, including optional PostgreSQL-backed LightRAG stores. Pass the resolved workspace through retrieval instead of relying on the current fixed `DEFAULT_GRAPH_ID`. Full generation rebuilds cost extra storage, indexing time and model calls, but prevent pending documents or merged graph entities from leaking into answers. Per-chunk filtering in a mutable shared graph cannot establish that isolation.

A durable SQL publication job records the manifest, expected current publication, workspace ID, attempts and failure stage. One worker owns a fenced lease per knowledge base. Build and verify the new workspace outside the SQL transaction, requiring completed `processed` records, expected manifest membership and retrieval/quality checks. `preprocessed` alone is insufficient for the selected publication gate. FAQ-only changes may reuse a valid immutable workspace when its complete graph-source manifest is unchanged; a graph-source change builds a fresh workspace. Activate the immutable manifest/workspace with a SQL compare-and-swap against the expected publication and approved source versions; a conflicting edit requires a new manifest/job. Commit the new pointer, content states, registry revision and cleanup job together.

Readers resolve the workspace through the SQL registry for the whole request. Drain or retain reader leases before removing an obsolete workspace and check every live publication reference to a reused workspace; worker and reader leases have fencing/expiry rules. Route activation and destructive cleanup through a coordinator that validates the current lease and active pointer; an expired worker loses write permission to serving artifacts. Keep workspace paths unique and immutable. Revalidate source eligibility immediately before activation and delivery. A generation expires no later than its earliest included confirmation deadline; a withdrawal makes affected generations ineligible immediately. Build a replacement excluding those sources; until then refuse RAG answers from an invalid generation.

#### 4.4.4 Recovery and verification

The publication worker replays the durable SQL job by its ID and manifest hash. The active SQL pointer and reader/writer leases are checked before every cleanup; retrying a stage must preserve the same logical operation.

| Failure point | Required action |
| --- | --- |
| Add fails or remains pending | Keep the existing active pointer; mark/retry the job. Retire failed staging artifacts only after its writer is stopped or fenced |
| New index is ready but SQL activation fails or the process crashes | Keep it staged; reconcile against the SQL job and current publication before retrying activation or cleanup |
| Another revision wins the compare-and-swap | Leave the winning publication untouched; rebuild/revalidate the pending change against its new base |
| SQL activates the new generation but cleanup fails | Serve the new generation; retain the old workspace and retry recorded cleanup after readers release it |
| One serving process misses the change | Its next request reads the registry and reloads the named snapshot; failed reload blocks that process from stale serving |
| Active index files are missing/corrupt or SQL and files were restored to different points | Close RAG serving for that knowledge base; rebuild a staged generation from the authoritative confirmed sources and activate it after checks |
| Content expires or is withdrawn during an answer | Block delivery of affected content, re-evaluate an eligible route/FAQ or return an honest limitation |

Keep SQL and LightRAG backups until rebuilding is demonstrated. Restoration respects source deletion, withdrawal and expiry, and verifies that the manifest, graph IDs, source hashes and confirmation metadata agree before reopening serving. SRS NFR-6 sets draft RTO <=4 hours and RPO <=24 hours and defines isolated recovery measurements; these goals are not verified by publishing this design. Record failure stage and publication IDs without storing credentials or unnecessary personal data.

Acceptance covers a confirmed correction observed in both messengers and API, a missed notification/process restart, each failure stage above, concurrent edits, shared-chunk preservation, withdrawal/expiry and restoration. Verify the Release 1 controlled update separately from the Release 2 isolated-generation workflow. These checks define implementation acceptance; this document change does not execute them.

## 5. Platform

- **Server platform**: Linux x86-64 in the target university deployment, approved outbound provider/messenger access and protected HTTPS for the staff panel; widget access requires website-owner agreement in Release 2.
- **Client platforms**: Telegram/MAX clients and staff browser UI. An embedded nsu.ru widget is conditional Release 2 scope.
- **Programming languages**: Python >=3.12 (reviewed CI: 3.13), TypeScript/Vue; pin the release runtime, with Node.js 24 for the web environment.
- **Frameworks and libraries**: aiogram, maxapi, FastAPI/uvicorn, SQLAlchemy/asyncpg, Alembic, Redis client, LightRAG, relevant embedding integrations, OpenAI/Gemini SDKs, PyMuPDF, PyJWT and bcrypt.
- **Storage**: PostgreSQL, Redis, LightRAG graph/vector files and optional PostgreSQL KV/document status. Legacy Chroma package declarations do not describe active retrieval.
- **Frontend stack**: Nuxt 4, Pinia, Nuxt UI, Tailwind CSS; pnpm 9.15.4 in the manifest.
- **External services**: Telegram/MAX APIs, selected model/embedding providers and NSU sources; choices are recorded per release.

## 6. Token Consumption

- Previous figures of “7000–8000 tokens per uncached request” and “500–1000 per FAQ request” are not validated current averages or acceptance limits.
- Account for the full request: embeddings, CRAG grading/reformulation, generation/tools, retries and auxiliary classification where applicable. Record judge/ingestion costs separately from interactive answers.
- FAQ skips generation but may require embeddings. Concurrency and per-call limits do not establish a request-wide budget.
- Risk-table records quota exhaustion from 11+ calls on a question. SRS NFR-4 fixes the draft request-wide cap at 3 provider calls, including embeddings, CRAG, generation/tools, retries and attributable auxiliary work. Measure at provider boundaries; partial logged totals do not establish compliance.
- Exercise limited operation, provider switching and recovery under quota exhaustion. Record measured token totals, configured execution limits and provider quotas by operation; judge/ingestion/indexing are separately labelled costs. The 13 November 2026 requirements freeze records draft goals and verification/remaining work, not an achieved budget or a completed implementation.

## 7. Security

Security controls apply to the functions and data exposed by each release. Release 1 retains staff authentication, conversation isolation, confirmation/validity checks, personal-data controls and recoverable backups. Editor approval/history, widget boundaries and expanded operational controls are Release 2 scope. This document does not certify deployed security.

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
- A conditional Release 2 nsu.ru widget needs scoped sessions without exposing/reusing staff tokens. Exact session/API contracts require website-owner agreement and implementation work.
- Target conversation identities distinguish channel and user/session. Current constructions differ between channels/groups, so Redis alone does not prove isolation. Test collisions, group behaviour and feedback attribution; account linking requires verification.
- Define token expiry/rotation/invalidation and deactivation behaviour operationally. Clearing a browser cookie is not server-side revocation.

### 7.3 Authorization and role-based access control

Target responsibilities follow SRS actors:

- **`superadmin`** — staff account, role and invitation management plus administrative access.
- **`admin`** — authorised content/reference management, publication, evaluation and settings.
- **`viewer`** — authorised read access; no content/account/operational mutations.
- **Content editor (Release 2)** — drafts, review submissions and permitted content-history operations, without credential/account/infrastructure control. Publication requires recorded domain confirmation and an authorised publishing action.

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
- Apply the source-confirmation, publication and revocation checks in section 4.4 before activation and delivery. Extraction creates a candidate for authorised review.
- Validate ingestion URLs/file types/sizes and restrict unsafe network access before processing; module separation is not a parser sandbox.
- Test session isolation, tool arguments and authorisation against adversarial inputs. Supplement profile limits with the request-wide budget in section 6.

### 7.8 Operational security and updates

- Review Alembic migrations and coordinate bootstrap/deployment; concurrent starts cannot be assumed safe. Pin artifacts/dependencies and retain a recoverable revision.
- Release 1 uses manual deployment/recovery and recorded smoke/quality checks. Release 2 adds automatic delivery, promotion gates and an independent auditable content-publication/recovery cycle.
- In Release 1 back up confirmed sources and LightRAG files and verify SQL/file restoration; Release 2 adds verified index rebuilding. Measure against SRS NFR-6's draft RTO <=4 hours and RPO <=24 hours. Optional PostgreSQL LightRAG mode does not eliminate file backups until recovery is proven.
- Before Release 1 appoint a responsible operator, verify backup/recovery access and basic failure inspection. Release 2 adds two or more alert recipients and limited-mode/provider-switching/rollback exercises. Repair times depend on an assigned responsible person.
- Use release-specific SRS quality, availability and usage evidence. Historical risks and current mitigations differ: history-loss handling and offline CI exist in source; complete resilience, expert-confirmed coverage and target operational/content workflows remain to be verified.
