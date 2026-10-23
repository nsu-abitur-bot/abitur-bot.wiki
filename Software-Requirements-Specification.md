# Software Requirements Specification for project "Abitur Bot"

## 1. Authors

Marat Timofeev, Maxim Vylegzhanin, Mikhail Deshin, Alexander Ermakov

## 2. Introduction

Abitur Bot is a consultant for NSU applicants and first-year students, available through Telegram, MAX and a public web channel, with a separate administration interface for university staff. It covers admission and the first weeks after enrolment: paperwork, dormitory check-in and the organisation of studies, as well as master's admission and open days within the agreed topic scope.

The 2026–2027 academic-year specification follows [Vision](Vision), [Risk-table](Risk-table) and the [Release plan](План-релиза). During the team's admissions consultation calls in summer 2026, roughly half of the questions had no answer on the NSU website. The product must therefore support collecting and confirming procedural knowledge with the staff who own each procedure, as well as retrieving published information.

The intended result is a publicly used service running before the admission campaign, with content corrected by university staff without developer intervention and answer quality checked automatically after changes. A list of implemented endpoints does not establish that this result has been achieved.

Requirements below describe the target product. They do not certify the current implementation or deployment; the implementation baseline and remaining architectural work are identified in [SAD](SAD). The release boundaries are:

- **Release 1**: public launch outside the campaign season in Telegram, MAX and a standalone web channel; onboarding, grounded answers, confirmed procedural knowledge and routes, content editing/approval/version history, answer-policy records, evaluation, automated deployment, observability and recovery.
- **Release 2**: an embedded widget on nsu.ru, personal comparison with historical passing scores, clarifying questions for this comparison, and expanded coverage driven by real unanswered questions.
- **Release 3**: admission-ranking tracking and notifications, the ranking parser, updated admission-year facts and campaign load readiness. Existing tracking code does not make tracking a prerequisite for Release 1.

Each release has its own freeze and acceptance scope. Museum, courses and partner services are outside this specification. The number and list of initial supported scenarios, evaluation thresholds, load profile, LLM budget and adoption targets must be recorded before the corresponding freeze or launch; unspecified values must not be presented as achieved results.

## 3. Glossary

- **NSU** — Novosibirsk State University.
- **Applicant** — a person seeking admission information; the supported audience also includes students dealing with the first weeks after enrolment.
- **Telegram Bot** — a software program interacting with users through the Telegram Bot API.
- **MAX** — a messaging platform providing a Bot API.
- **Public web channel** — applicant-facing chat, distinct from the staff administration panel; standalone in Release 1 and embedded on nsu.ru in Release 2.
- **Admission list** — a ranked list of applicants competing for admission.
- **Applicant ID** — the 7-character identifier used to find an applicant in NSU admission lists; it is not SNILS and does not itself authenticate the person supplying it.
- **FAQ matcher** — a semantic matching layer returning a curated answer without answer-generation LLM calls on a suitable match; embeddings may still be required.
- **RAG** — Retrieval-Augmented Generation. LightRAG provides the knowledge graph and built-in vector index; Corrective RAG filters and grades retrieved evidence. ChromaDB is not an active retrieval component.
- **Procedure owner** — the university employee or department responsible for confirming a procedural answer or contact route.
- **Confirmed record** — content with provenance, an identified confirmer, confirmation date and validity period; an expired record is not usable as confirmed until rechecked.
- **Routing record** — a topic-to-department/role/contact mapping with source, confirmation and expiry, used for a grounded hand-off.
- **Answer-policy status** — `confirmed`, `observed practice` or `proposed`; only confirmed policy rules become mandatory answer-policy assertions.
- **Golden dataset** — versioned scenarios derived from anonymised real questions, with reference answers confirmed by the relevant procedure owners and explicit checks. An unapproved test fixture is not an expert-confirmed answer.

## 4. Actors

1. **Applicant** — asks questions in Telegram, MAX or the web channel; in Release 2 compares scores with historical data; in Release 3 tracks admission-list positions.
2. **Viewer** — reads authorised analytics and message traces; the target role does not modify content, accounts or operational settings.
3. **Administrator** — manages knowledge and reference data, reviews/publishes authorised content, handles feedback and runs evaluations.
4. **Superadministrator** — additionally manages staff accounts, roles and one-time invitations.
5. **Content editor** — university staff member with content-only permissions to prepare corrections, submit them for approval and inspect content versions; does not administer accounts, credentials or infrastructure. Publication requires recorded confirmation by the responsible procedure owner and an authorised publishing action.
6. **Procedure owner** — confirms the substance and validity of answers and routes in their area. This is a domain responsibility, not necessarily an application account or a new technical role.
7. **Operations responsible person** — receives critical alerts and can follow the recovery procedure. Before public launch at least two people must be appointed and their recovery access exercised; their availability is not assumed from the authors list.

## 5. Functional requirements

### 5.1 Strategic Use-cases

- **UC-S-1**: Applicant support: onboarding and grounded Q&A in Telegram, MAX and the standalone web channel (Release 1); embedded chat and personal historical-score comparison (Release 2).
- **UC-S-2**: Admission ranking tracking by applicant ID and change notifications (Release 3).
- **UC-S-3**: Knowledge base management: collection of procedural knowledge, documents/URLs, FAQ, abbreviations, confirmed routes, approval, publication, version history and rollback (Release 1 for its selected topics).
- **UC-S-4**: Quality control: owner-confirmed reference scenarios, deterministic checks, LLM judging, feedback, unanswered-question handling and measured analytics (Release 1, extended with each release).
- **UC-S-5**: Access control: staff authentication, content-only editing permissions and onboarding through invitations (Release 1).

### 5.2 Use-cases for Applicant

The existing use-case identifiers below are retained, including the staff use-cases historically grouped under this heading. Unless explicitly assigned to Release 2 or 3, a scenario applies to Release 1.

#### 5.2.1 UC-1-1: Get Admission Information

- **Actors**: Applicant.
- **Goals**: Obtain grounded answers about admission and the first weeks after enrolment, or an honest statement that the answer is unknown.
- **Trigger**: The applicant opens the chat or sends a question.
- **Main success scenario**:
  1. `/start` in the messengers, or the equivalent web entry, explains the supported topics, available actions and how to ask a question. Tracking is advertised as a released capability only in Release 3.
  2. The applicant sends a free-form question. The system validates the input and applies request limits.
  3. The system expands relevant abbreviations, checks the curated FAQ and, when needed, retrieves knowledge and uses structured-data tools before generating an answer.
  4. The response is grounded in applicable evidence and current confirmed procedural records. The bot explains differences between programmes without recommending which programme to choose.
  5. The applicant receives the answer and can give one-action feedback or submit a more detailed report; unanswered or disputed questions enter the content-review queue.
- **Alternative scenario (A1: LLM endpoint unavailable)**: Use a safe available path, such as a suitable curated FAQ answer when its matching dependencies are available; otherwise explain temporary unavailability. Do not describe a dependency failure as proof that no relevant knowledge exists.
- **Alternative scenario (A2: No grounded answer or expired procedural record)**: State the limitation. Offer a hand-off only through a confirmed, unexpired routing record; if no such record exists, explicitly state that the route is unknown. An expired record returns for rechecking.
- **Extension (Release 2: personal score comparison)**: Ask for missing scores and relevant programme/year/study-form context; query historical passing scores and show the year and score differences. Do not predict admission or label chances high/low without separately agreed criteria and wording. Paid enrolment may be described where supported by data, without a mandatory score-triggered recommendation.
- **Acceptance**: Selected channel scenarios demonstrate onboarding, FAQ and grounded-answer paths, refusal/unknown-route behaviour, expired-record handling and feedback. Release 2 adds ambiguous-input, missing-data and historical-comparison cases. No unsupported route or programme recommendation is accepted.

#### 5.2.2 UC-1-2: Track Admission Ranking

- **Actors**: Applicant.
- **Release**: 3.
- **Goals**: Receive updates about their position in NSU admission lists.
- **Preconditions**: Tracking is enabled for the campaign and the applicant supplies a valid 7-character identifier present in the relevant public lists.
- **Trigger**: The applicant uses `/track` in Telegram/MAX or an equivalent control in a channel supporting tracking.
- **Main success scenario**:
  1. The system requests and validates the identifier and records the subscription.
  2. The scheduler retrieves the current admission lists and compares the position with the previous successful snapshot.
  3. Position changes and pending notifications are recorded durably.
  4. The applicant receives their current position and the change, where applicable, within one hour of the source-list update.
- **Extensions**:
  - UC-1-2-EXT-Notify: The applicant enables change notifications through the tracking subscription.
  - UC-1-2-EXT-Unsubscribe: `/untrack`, or an equivalent control, stops future tracking notifications.
- **Alternative scenario (B1: Identifier not found)**: Report that the identifier was not found and ask the applicant to check it.
- **Alternative scenario (B2: Source temporarily unavailable)**: Preserve the last valid snapshot, report temporary unavailability where requested and retry; do not treat a failed fetch as a valid empty list.
- **Acceptance**: Exercise valid/missing identifiers, change/no-change, source failure, retry and unsubscription. Measure the one-hour source-update-to-notification target under the agreed campaign load; identify unsupported channel delivery explicitly.

#### 5.2.3 UC-2-1: Knowledge Base Update

- **Actors**: Content editor / Administrator / Procedure owner.
- **Goals**: Obtain and publish correct knowledge, including answers absent from public sources.
- **Main success scenario**:
  1. Select a frequent unanswered question and identify its procedure owner.
  2. Obtain the answer and record provenance, the confirmer, confirmation date and validity period; record a contact route separately when needed.
  3. Save a draft, submit it for approval and record the confirmation. Missing confirmation remains visible as a gap.
  4. An authorised user publishes the confirmed version; the retrieval index is updated and the current answer changes.
  5. Keep previous versions and support restoring a valid earlier version with a corresponding index update.
- **Alternative scenario**: Automatic extraction proposes a draft or fills an empty record but never overwrites a human-confirmed version. Expired content cannot be published or served as currently confirmed without rechecking.
- **Acceptance**: A university staff member completes draft → approval → publication → index update → changed answer → version history → rollback without a code release or developer intervention. Restored content must still pass validity and authorisation checks.

#### 5.2.4 UC-3-1: FAQ-based answer

- **Actors**: Applicant.
- **Trigger**: A question semantically matches a valid curated FAQ entry.
- **Main scenario**: The matcher returns the approved answer, subject to applicable policy and validity checks, without invoking answer generation. The FAQ match is recorded for quality measurement.
- **Alternative scenario**: A weak/ambiguous match or ineligible record falls through to grounded retrieval or an honest refusal; it must not force a convenient but unrelated answer.
- **Acceptance**: Scenarios verify the selected FAQ answer, rejection of neighbouring meanings, and absence of answer-generation/tool-loop calls on a FAQ hit. Embedding work is accounted for separately.

#### 5.2.5 UC-4-1: Administrator login

- **Actors**: Content editor / Administrator / Viewer / Superadministrator.
- **Trigger**: The user opens the staff administration panel.
- **Main scenario**: The user submits credentials; the backend validates the active account and issues a JWT. Subsequent operations enforce server-side role permissions.
- **Alternative scenario**: Invalid credentials, an expired token or a deactivated account do not grant access. A browser cookie alone does not authorise API operations.
- **Acceptance**: Check login and rejection paths and the role matrix, including denial of account/infrastructure operations to content editors and mutations to viewers. Public applicant chat must not require staff credentials.

#### 5.2.6 UC-4-2: Invite new administrator

- **Actors**: Superadministrator.
- **Main scenario**: The superadministrator issues a one-time invitation carrying an allowed role; the invitee registers with that code and a password.
- **Preconditions**: Initial superadministrator provisioning is completed under controlled setup before public access. The first-account bootstrap must not expose account takeover or permit multiple initial superadministrators through concurrent registration.
- **Alternative scenario**: Used, expired or invalid invitations are rejected; concurrent reuse must not create additional accounts.
- **Acceptance**: Verify role assignment, one-time use, expiry and protected bootstrap, including concurrency-sensitive cases.

#### 5.2.7 UC-2-2: Manage FAQ / abbreviations / RAG documents

- **Actors**: Content editor / Administrator; Procedure owner where confirmation is required.
- **Main scenario**: Authorised staff edit FAQ, abbreviations, document content, procedural/routing records and answer-policy records through the content workflow. Published revisions propagate to every serving process; version history records authorship and approval, and a valid previous revision can be restored.
- **Answer policy**: Store each rule's version, source and status (`confirmed`, `observed practice`, `proposed`), with confirmer/date where applicable. Not recommending a programme is confirmed. Historical comparison without predictions is the conservative product scope; exact warning wording and compulsory mention of paid enrolment are not approved mandatory assertions.
- **Acceptance**: Check permissions, provenance, expiry, audit history and cross-process visibility after publication/rollback. Unapproved or expired records cannot silently become authoritative through FAQ or indexing. Updating content must not require a code release.

#### 5.2.8 UC-2-3: Upload document or URL to RAG

- **Actors**: Content editor / Administrator.
- **Main scenario**: The user submits a supported file (PDF/CSV) or URL. Parsing and preprocessing produce a reviewable draft with provenance. After required review/confirmation and publication, LightRAG updates its graph and vector index.
- **Alternative scenario**: Invalid input, failed extraction or indexing is reported with a recoverable state. A failed update must not be reported as successfully published or destroy the last usable confirmed source version.
- **Acceptance**: Check supported input types, limits, failure handling and non-overwrite of confirmed content. Parsers are required when their output supports the selected release topics; improving every parser is not a universal Release 1 blocker.

#### 5.2.9 UC-5-1: View message logs and topic analytics

- **Actors**: Viewer / Administrator; Content editor for their authorised review queue.
- **Main scenario**: The user views authorised request traces and aggregates: topics, popular questions, response time, unanswered questions, feedback and model usage. Questions without grounded answers and disputed answers are made available to the content workflow with personal data minimised.
- **Acceptance**: Report weekly unique users, real-question count, unanswered rate and feedback rate with explicit definitions and observation windows. Record Release 1 targets before launch, including a minimum user count greater than one. Restrict raw logs and distinguish incomplete token data from full usage. Missing measurements must appear as unavailable, never as fixed positive metrics.

#### 5.2.10 UC-5-2: Run relevance tests

- **Actors**: Administrator; automated release/CI process; Procedure owner for reference-answer confirmation.
- **Main scenario**:
  1. Maintain versioned, anonymised real questions with stable IDs, topics, sources and owner-confirmed reference answers.
  2. Run the relevant scenarios through the product answer pipeline, including abbreviation expansion, FAQ, retrieval and tools.
  3. Apply deterministic checks and, where specified, an LLM judge using explicit criteria. Only confirmed policy rules become mandatory answer-policy assertions; factual/scenario checks and safety failure cases remain necessary.
  4. Compare with the reviewed baseline and release threshold; retain per-case outcomes, errors, run mode and model/content configuration.
  5. Show the measured results and use regressions to block promotion of a failing revision.
- **Acceptance**: Changes trigger automated checks; dependency failures, malformed judge results and exceeded budgets do not count as passes. Offline fixtures test integration deterministically, while controlled live evaluation tests model/content quality. Neither an offline pass nor unapproved scenarios establish expert-confirmed quality. Displayed values must come from the actual report.

## 6. System-wide functional requirements

- **Shared answer behaviour**: Telegram, MAX and public web use the same product rules and pipeline. Conversation/session identities must distinguish channels and users; the same numeric messenger ID must not cause cross-channel history sharing. Cross-channel account linking requires explicit verification rather than ID coincidence.
- **Data and knowledge lifecycle**: Store domain records and message data in PostgreSQL, transient conversation context in Redis, and retrieval data in LightRAG. Confirmed source content with provenance, approval and version history is the authority; graph/vector indexes must be rebuildable from it. Until rebuilding is verified, back up both SQL data and the LightRAG file volume.
- **Grounding and routing**: Expand abbreviations before retrieval. Apply confirmation/expiry rules consistently to FAQ, retrieval and hand-offs; do not invent a route when there is no current confirmed record.
- **Policy and access**: Maintain policy statuses and audit changes. Enforce permissions server-side, including content-only editing and separation from account/infrastructure management.
- **Feedback and improvement**: Support detailed feedback and one-action answer feedback; route gaps to editors and admit real questions into the golden dataset only after anonymisation and reference-answer confirmation.
- **Delivery and observability**: Provide a test environment, automatic promotion after required checks on merged changes, health/quality monitoring and a documented one-command rollback. Content publication is independent of application releases and has its own quality checks and recovery path.
- **Release evidence**: Each freeze records included scenarios, confirmed content/routes and validity, policy statuses, model/provider configuration, evaluation results and required recovery/access checks. Release 2/3-only requirements do not block Release 1.
- **Data protection**: Before launch define the collected fields, external-LLM transfer rules, retention and deletion for applicant identifiers, histories, feedback and datasets. Restrict logs/backups and test deletion. Resetting a chat or unsubscribing is not evidence that all stored personal data has been deleted.

## 7. Non-functional requirements

### 7.1 Environment

- **Runtime**: Python 3.12 or newer for the backend (the reviewed CI uses 3.13); Node.js 24 for the web build/runtime. Pin the selected production versions and dependencies for each release.
- **Backend libraries**: aiogram, maxapi, FastAPI, uvicorn, SQLAlchemy/asyncpg, Alembic, Redis client, LightRAG, relevant embedding integrations, OpenAI/Gemini SDKs, PyMuPDF, PyJWT and bcrypt. Legacy Chroma-related dependency declarations do not make ChromaDB a deployed retrieval subsystem.
- **Frontend stack**: Nuxt 4, TypeScript/Vue, Pinia, Nuxt UI and Tailwind CSS; pnpm 9.15.4 in the reviewed manifest.
- **Deployment**: Linux x86-64, separate bot/API/scheduler processes, PostgreSQL, Redis, LightRAG storage and Nuxt. Scheduler/ranking readiness is required for Release 3. Public web/chat traffic uses HTTPS through a reverse proxy; PostgreSQL and Redis have no public host ports.
- **External dependencies**: Telegram/MAX APIs, selected model/embedding services and authorised NSU sources. Messenger polling and deployment-job retrieval use outbound connections; public web/chat needs an approved inbound HTTPS route.

### 7.2 Performance

- A public request taking more than **30 seconds** is a failure under the Release plan. Measure completion time and failure rates for each channel under the load profile fixed before the relevant freeze; the target is not established by configuration alone.
- FAQ hits avoid answer-generation calls; embeddings and auxiliary work remain part of latency/cost measurements.
- Before each freeze set a numeric per-question budget for model calls and tokens, including CRAG, retries, embeddings and auxiliary tasks as applicable. Measure against the selected providers' quotas and expected load; exceeding the budget fails the gate. No universal token average is assumed.
- Release 3 notifications arrive within **one hour of the admission-list source update**. Include polling/detection and delivery latency in the measurement.
- The campaign load profile and pass criteria must be recorded and exercised before Release 3; basic load and channel smoke checks are required for Release 1.

### 7.3 Reliability

- Target availability is **99.0% per calendar month for public channels**. Before launch fix the monitoring probes, measurement window and aggregation rules per channel so the value is reproducible.
- Failure signals include responses over 30 seconds, backend 5xx, detected quality regression and generic error replies instead of substantive answers or honest refusals. Grounded refusal is valid behaviour; fabricated facts or routes are not.
- Degrade safely on model, retrieval, NSU-source or auxiliary-service failure. Use available FAQ/limited functionality, preserve valid data and make the limitation explicit. Test provider switching, disabling a failing component and operation with unavailable conversation history; do not assume an embedding-dependent FAQ remains available during every model outage.
- Before public launch appoint at least two critical-alert recipients, verify their access to the runbook and recovery controls, and exercise rollback/limited mode. No continuous developer presence or unconditional one-day repair promise is assumed.
- Verify backup restoration of confirmed content and rebuilding of derived indexes. Record recovery timing and acceptable data loss before freeze and validate them in the exercise; values are not invented by this specification.
- Acceptance includes real public usage and staff-operated content correction. After the campaign, assess whether emergency application releases were needed because content, routing or configuration could not be corrected normally. Independent infrastructure failures are assessed separately through availability and recovery.

### 7.4 Extensibility

Keep messenger/web adapters, provider integrations, retrieval, structured-data tools and content workflow behind explicit interfaces. The standalone web channel and embedded widget must share the same answer service and policy checks; new providers must not duplicate business rules. Extend the golden dataset and release-scoped acceptance checks when adding topics, tools or channels. Changes to API contracts must keep the web client and backend consistent. Features outside the stated NSU applicant/early-enrolment scope require a separate product decision.
