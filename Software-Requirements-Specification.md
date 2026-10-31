# Software Requirements Specification for project "Abitur Bot"

## 1. Authors

Marat Timofeev, Maxim Vylegzhanin, Mikhail Deshin, Alexander Ermakov

## 2. Introduction

Abitur Bot answers questions about NSU admission and the first weeks after enrolment through Telegram and MAX. University staff maintain its content through a separate web administration panel. Topics include admission paperwork, dormitory check-in, the organisation of studies, master's admission and open days.

The specification follows [Vision](Vision), [Risk-table](Risk-table) and the [Release plan](План-релиза). Admissions consultation calls in summer 2026 showed that many procedural answers are absent from the NSU website. The team collects these answers from the employees responsible for each procedure and records their confirmation.

The first release aims to reach real users before the admission campaign and let staff correct answers without a code release. Requirements describe the planned product; the reviewed implementation baseline is recorded in [SAD](SAD).

### Release 1 — first public use

- Telegram and MAX: a clear `/start`, questions, grounded answers and feedback.
- Confirmed content for selected topics; an honest refusal or a current confirmed contact route when evidence is missing.
- An authenticated staff panel for basic FAQ, abbreviation and knowledge-source corrections that reach both messengers.
- A reference-question check before launch and after relevant corrections, with measured results.
- Restricted access, defined personal-data handling, basic failure inspection, backups and a documented manual recovery procedure.

### Release 2 — content workflow and operations

Add in-application drafts and approval, content versions and rollback, a content-only editor role, a versioned policy registry, review queues and expanded analytics. Add automatic deployment, automated quality gates for content/model changes, expanded monitoring and alerting, one-command rollback and recovery exercises.

Add personal comparison with historical passing scores and clarifying questions. An embedded widget on nsu.ru is conditional on agreement with the website owners. Public applicant channels for Release 1 remain Telegram and MAX.

### Release 3 — admission campaign

Add admission-ranking tracking and notifications, the ranking parser, updated admission-year facts and campaign-load validation. Functions assigned to later releases are checked when that release is accepted.

Each freeze records the included scenarios, content and policy confirmations, model configuration and acceptance results. Numeric targets and freeze dates are maintained separately. Museum, courses and partner services are outside the agreed scope.

## 3. Glossary

- **NSU** — Novosibirsk State University.
- **Applicant** — a person asking about admission or the first weeks after enrolment.
- **Telegram / MAX** — the applicant-facing messenger channels.
- **Staff panel** — the authenticated web interface for university employees.
- **Admission list** — a ranked list of applicants competing for admission.
- **Applicant ID** — the 7-character identifier used to find an applicant in admission lists; ownership requires separate verification.
- **FAQ matcher** — a semantic matching layer returning a curated answer on a suitable match. It can use embeddings and skips answer-generation calls on a hit.
- **RAG** — retrieval-augmented generation using LightRAG's graph and built-in vector index; Corrective RAG filters and grades retrieved evidence.
- **Procedure owner** — the employee or department confirming an answer or contact route.
- **Confirmed record** — content with a source, confirmer, confirmation date and validity period. Expired content requires rechecking before use.
- **Routing record** — a topic, responsible department or role, contact channel and current confirmation.
- **Answer-policy status** — `confirmed`, `observed practice` or `proposed`. Confirmed rules govern answers and policy checks.
- **Golden dataset** — versioned, anonymised real questions, confirmed reference answers and explicit checks.

## 4. Actors

1. **Applicant** — asks questions and gives feedback; compares historical scores in Release 2 and tracks rankings in Release 3.
2. **Administrator** — maintains content, handles feedback and runs quality checks.
3. **Viewer** — reads authorised request traces and aggregates.
4. **Superadministrator** — manages staff accounts, roles and invitations.
5. **Procedure owner** — confirms domain answers and routes. Confirmation may be recorded alongside the source in Release 1.
6. **Content editor (Release 2)** — prepares corrections and works with approval/history through content-only permissions.
7. **Operations responsible person** — has access to failure inspection, backups and the recovery procedure.

## 5. Functional requirements

### 5.1 Strategic use-cases

- **UC-S-1**: Applicant support in Telegram/MAX (Release 1), historical-score comparison and a conditional nsu.ru widget (Release 2).
- **UC-S-2**: Admission-ranking tracking and notifications (Release 3).
- **UC-S-3**: Staff content maintenance (Release 1), extended with approval, version history and content rollback (Release 2).
- **UC-S-4**: Confirmed reference questions, feedback and quality checks (Release 1), extended with automated content/model gates and review queues (Release 2).
- **UC-S-5**: Staff authentication and account management (Release 1), extended with content-only editor permissions (Release 2).

### 5.2 Applicant use-cases

#### 5.2.1 UC-1: Get admission information

- **Actor / release**: Applicant; Release 1.
- **Goal / trigger**: Open the bot or send a question to obtain a grounded answer.
- **Actions**:
  1. `/start` explains the supported topics, available actions and feedback.
  2. The applicant sends a question; the system validates input and applies limits.
  3. The system expands abbreviations, checks FAQ and retrieves evidence or structured data as needed.
  4. The system answers from applicable evidence and confirmed procedural records. It explains programme differences without recommending which programme to choose.
  5. The applicant can send feedback; staff inspect unanswered or disputed questions.
- **Exceptions**: On missing evidence or expired content, state the limitation and offer only a current confirmed route. If the route is unknown, say so. On a dependency outage, use an available safe answer path or report temporary unavailability.
- **Release 2 extension**: Ask for missing scores/programme/year/study-form context and show differences from historical passing scores. Predictions or qualitative chances require separate agreed criteria.
- **Acceptance**: Demonstrate onboarding, grounded answers, unknown/expired-content handling, unavailable dependencies and feedback in both messengers. Check comparison and missing-data cases in Release 2.

#### 5.2.2 UC-2: Get a FAQ answer

- **Actor / release**: Applicant; Release 1.
- **Goal / trigger**: Receive a curated answer to a question matching an eligible FAQ entry.
- **Actions**: Return the confirmed answer, apply policy/validity checks and record the FAQ match for quality measurement.
- **Exceptions**: A weak or ambiguous match continues to retrieval or an honest refusal.
- **Acceptance**: Check correct matches, neighbouring meanings, expired entries and absence of answer-generation/tool-loop calls on a hit. Account for embedding work separately.

#### 5.2.3 UC-3: Track admission ranking

- **Actor / release**: Applicant; Release 3.
- **Goal / trigger**: Use `/track` to receive changes in admission-list position.
- **Actions**:
  1. Validate the supplied 7-character identifier and create a subscription.
  2. Retrieve source lists and compare with the last successful snapshot.
  3. Persist changed positions and pending notifications.
  4. Deliver changes within one hour of the source-list update. `/untrack` stops future notifications.
- **Exceptions**: Ask the applicant to check an identifier absent from the list. On a source outage, retain the last valid snapshot and retry.
- **Acceptance**: Check valid/missing IDs, change/no-change, retry, unsubscribe and end-to-end notification latency under the agreed campaign load.

### 5.3 Staff use-cases

#### 5.3.1 UC-4: Collect and publish confirmed knowledge

- **Actors / release**: Administrator and Procedure owner; Release 1. Content editor joins in Release 2.
- **Goal / trigger**: Resolve a frequent unanswered question or correct a procedural answer.
- **Actions**:
  1. Identify the responsible procedure owner and obtain the answer.
  2. Record the source, confirmer, dates and validity; record any contact route separately.
  3. An authorised administrator checks the confirmation and saves the correction through the staff panel.
  4. Update retrieval data and verify the corrected answer in both messengers.
- **Exceptions**: Keep unconfirmed content out of authoritative answers; recheck expired records. On a failed update, preserve the last valid source and report the failure.
- **Release 2 extension**: In-application draft → approval → publication, immutable history and restoration of a valid previous revision.
- **Acceptance**: A university staff member corrects a confirmed answer without a code release and observes it in Telegram/MAX. Check the full approval/history/rollback cycle in Release 2.

#### 5.3.2 UC-5: Manage FAQ, abbreviations and knowledge sources

- **Actors / release**: Administrator; Release 1. Content editor and extended workflow in Release 2.
- **Goal / trigger**: Correct content through the staff panel.
- **Actions**: Edit authorised FAQ, abbreviations, source content and procedural/routes data; check required confirmations and verify that updates reach every serving process.
- **Policy**: Record each rule's source and status. The confirmed rule prohibits recommending a programme. Additional warning wording and score-triggered paid-enrolment recommendations require confirmation.
- **Release 2 extension**: Versioned policy registry, publication history, content-only permissions and content rollback.
- **Acceptance**: Check permissions, source/confirmation/expiry and visibility in both messengers. Reject unauthorised changes and exclude unconfirmed/expired content from authoritative answers.

#### 5.3.3 UC-6: Add a document or URL

- **Actors / release**: Administrator; Release 1 for sources needed by selected topics. Content editor and workflow integration in Release 2.
- **Goal / trigger**: Submit a supported PDF/CSV file or URL as a knowledge source.
- **Actions**: Parse and inspect the extracted text, record provenance and required confirmation, then ingest the accepted content into LightRAG.
- **Exceptions**: Report invalid input, extraction or indexing failures with a recoverable state; preserve the last usable confirmed source. Extracted text requires review before replacing confirmed content.
- **Acceptance**: Check input types/limits, review and confirmation, failed updates and an answer using the accepted source. Develop additional parsers as release topics require them.

#### 5.3.4 UC-7: Inspect feedback and request statistics

- **Actors / release**: Viewer / Administrator; Release 1. Content editor review queue in Release 2.
- **Goal / trigger**: Inspect authorised questions, feedback and quality/usage information.
- **Actions**: Review unanswered/disputed questions and measured usage, latency and errors; minimise personal data. Record weekly unique users, real-question count, unanswered rate and feedback rate with an observation window.
- **Release 2 extension**: Dedicated editor queue, one-action feedback, expanded dashboards and alerting.
- **Acceptance**: Check access restrictions and measured values; display missing measurements as unavailable. Confirm real public use against targets recorded before launch, including a user count greater than one.

#### 5.3.5 UC-8: Check answer quality

- **Actors / release**: Administrator; Procedure owner confirms reference answers; Release 1. Automated content/model gates expand in Release 2.
- **Goal / trigger**: Check selected topics before launch and after relevant corrections.
- **Actions**:
  1. Maintain versioned anonymised questions, stable IDs, topics, sources and confirmed reference answers.
  2. Run the product pipeline, including abbreviation, FAQ, retrieval and tool paths.
  3. Apply deterministic assertions and an LLM judge where specified.
  4. Compare with the reviewed baseline/threshold and retain case outcomes, errors and dataset/model/content configuration.
- **Release 2 extension**: Automatic checks on each content/model change and promotion blocked by regression.
- **Acceptance**: Record actual results; count dependency failures, malformed judge output and exceeded budgets as failures. Distinguish offline integration checks from controlled live-quality evaluation. A command-line report is sufficient for Release 1; dashboards must display actual report values when used.

### 5.4 Staff access management use-cases

#### 5.4.1 UC-9: Sign in to the staff panel

- **Actors / release**: Administrator / Viewer / Superadministrator; Release 1. Content editor in Release 2.
- **Goal / trigger**: Open the panel and authenticate to perform authorised work.
- **Actions**: Validate an active account, issue a JWT and enforce role permissions on API operations.
- **Exceptions**: Reject invalid credentials, expired tokens and deactivated accounts.
- **Acceptance**: Check successful/failed login, server-side permissions and denial of mutations to viewers. Check editor restrictions when that role is introduced in Release 2.

#### 5.4.2 UC-10: Invite a staff member

- **Actor / release**: Superadministrator; Release 1.
- **Goal / trigger**: Provide a colleague with an account and an allowed role.
- **Actions**: Issue a one-time invitation; the invitee registers with the code and password.
- **Precondition**: Provision the initial superadministrator under controlled setup before public access.
- **Exceptions**: Reject used, expired and invalid invitations; prevent concurrent invitation reuse or initial-account creation.
- **Acceptance**: Check role assignment, invitation expiry/reuse and protected bootstrap, including concurrent attempts.

## 6. System-wide functional requirements

- **Answer behaviour**: Telegram and MAX share the product pipeline and rules. Isolate conversation identities by channel/user/session; verify any cross-channel account linking.
- **Knowledge storage**: Use PostgreSQL for domain/message data, Redis for transient context and LightRAG for retrieval. In Release 1 retain confirmed sources and their provenance and back up SQL and LightRAG files. Release 2 adds immutable revision/approval history and verified index rebuilds.
- **Grounding and routes**: Apply confirmation/expiry and policy checks to FAQ, retrieval and hand-offs.
- **Access and policy**: Enforce existing staff permissions server-side in Release 1. Release 2 adds content-only permissions and policy-version audit history.
- **Feedback**: Inspect feedback and unanswered questions in Release 1. Admit anonymised real questions to the dataset after reference-answer confirmation; add dedicated editor queues in Release 2.
- **Delivery and inspection**: Release 1 requires a repeatable manual deployment/recovery procedure, basic health/error inspection and a quality report. Release 2 adds automated promotion, content/model gates, expanded monitoring/alerts and one-command rollback.
- **Release evidence**: Record included scenarios, confirmed sources/routes, policy status, model configuration and actual checks for the accepted release.
- **Data protection**: Before launch define collected fields, external-LLM transfer rules, retention/deletion and access to histories, feedback, datasets and backups. Verify deletion for the data collected in that release.

## 7. Non-functional requirements

### 7.1 Environment

- **Runtime**: Python 3.12 or newer for the backend (reviewed CI: 3.13); Node.js 24 for the staff frontend. Pin the selected release versions/dependencies.
- **Backend libraries**: aiogram, maxapi, FastAPI, uvicorn, SQLAlchemy/asyncpg, Alembic, Redis client, LightRAG, embedding integrations, OpenAI/Gemini SDKs, PyMuPDF, PyJWT and bcrypt.
- **Frontend**: Nuxt 4, TypeScript/Vue, Pinia, Nuxt UI, Tailwind CSS and pnpm 9.15.4 in the reviewed manifest.
- **Deployment**: Linux x86-64, bot/API processes, PostgreSQL, Redis, LightRAG storage and the staff panel. Enable the ranking scheduler for Release 3. Protect staff HTTP traffic with HTTPS and controlled access; keep PostgreSQL/Redis internal.
- **Dependencies**: Telegram/MAX APIs, selected model/embedding services and authorised NSU sources. Messenger polling uses outbound connections. A future nsu.ru widget requires website-owner agreement and an approved HTTPS/session boundary.

### 7.2 Performance

- Responses over **30 seconds** count as failures under the Release plan. Measure completion time and failure rates per messenger against the release load profile.
- Account for FAQ embeddings and auxiliary work in latency/cost measurements.
- Before freeze record a per-question model-call/token budget covering CRAG, retries, embeddings and auxiliary tasks; measure it against provider quotas and expected load.
- Release 1 includes basic load and Telegram/MAX smoke checks; Release 3 validates campaign load.
- Release 3 notifications arrive within **one hour** of the source-list update, including detection and delivery.

### 7.3 Reliability

- Target availability is **99.0% per calendar month** for applicant channels. Define probes, observation windows and aggregation per messenger; use basic inspection in Release 1 and expanded monitoring/alerts in Release 2.
- Failure signals include responses over 30 seconds, backend 5xx, measured quality regressions and generic error replies instead of substantive answers or honest refusals.
- In Release 1 check safe limited operation on dependency failure, preservation of valid data and behaviour without conversation history. Use FAQ fallback only when its dependencies are available.
- Before Release 1 appoint a responsible operator with access to backups and a documented manual recovery procedure. Verify restoration of SQL and the LightRAG file volume.
- Release 2 adds one-command rollback, provider-switching/recovery exercises, at least two alert recipients and verified rebuilding of indexes from authoritative sources. Record recovery time/data-loss objectives for the relevant release.
- Acceptance includes real usage and a staff-operated content correction. After the campaign, assess emergency releases caused by gaps in normal content/routing/configuration maintenance.

### 7.4 Extensibility

Keep messenger adapters, provider integrations, retrieval, tools and content maintenance behind explicit interfaces. Reuse the answer service and policy checks for any agreed nsu.ru widget. Extend the dataset and acceptance checks when adding topics, tools or channels; keep staff API contracts consistent with the panel.
