# Software Requirements Specification for project "Abitur Bot"

## 1. Authors

Marat Timofeev, Maxim Vylegzhanin, Mikhail Deshin, Alexander Ermakov

## 2. Introduction

Abitur Bot answers questions about NSU admission and the first weeks after enrolment through Telegram and MAX. University staff maintain its content through a separate web administration panel. Topics include admission paperwork, dormitory check-in, the organisation of studies, master's admission and open days.

The specification follows [Vision](Vision), [Risk-table](Risk-table) and the [Release plan](План-релиза). Admissions consultation calls in summer 2026 showed that many procedural answers are absent from the NSU website. The team collects these answers from the employees responsible for each procedure and records their confirmation.

The first release aims to reach real users before the admission campaign and let staff correct answers without a code release. Requirements describe the planned product; the reviewed implementation baseline is recorded in [SAD](SAD). Sections 2–5 describe scope and scenarios; sections 6–7 identify the acceptance requirements as FR/NFR.

### Release 1 — first public use

- Telegram and MAX: a clear `/start`, questions, grounded answers and feedback (FR-1/FR-2/FR-7).
- Confirmed content for selected topics; an honest refusal or a current confirmed contact route when evidence is missing (FR-1/FR-4/FR-5).
- An authenticated staff panel for basic FAQ, abbreviation and knowledge-source corrections that reach both messengers (FR-4/FR-5/FR-6/FR-9/FR-10).
- A reference-question check before launch and after relevant corrections, with measured results (FR-8, NFR-3/NFR-4).
- Restricted access, defined personal-data handling, basic failure inspection, backups and a documented manual recovery procedure (NFR-1/NFR-5/NFR-6/NFR-7/NFR-8).

### Release 2 — content workflow and operations

Add in-application drafts and approval, content versions and rollback, a content-only editor role, a versioned policy registry, review queues and expanded analytics. Add automatic deployment, automated quality gates for content/model changes, expanded monitoring and alerting, one-command rollback and recovery exercises.

Add personal comparison with historical passing scores and clarifying questions. An embedded widget on nsu.ru is conditional on agreement with the website owners. Public applicant channels for Release 1 remain Telegram and MAX.

### Release 3 — admission campaign

Add admission-ranking tracking and notifications, the ranking parser, updated admission-year facts and campaign-load validation. Functions assigned to later releases are checked when that release is accepted.

**Release 1 scope and requirements freeze: 13 November 2026** (agreed with Marat). Fix the scope, FR/NFR, draft targets and verification methods, then list remaining work with owners and target dates. Set code-completion and launch dates separately. Plan new features for Release 2; agree any change to the frozen scope explicitly.

Each release retains its included scenarios, content/policy confirmations, model configuration and acceptance results. Draft values are identified in section 7. Museum, courses and partner services remain outside the agreed scope.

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
- **Golden dataset** — versioned, anonymised real questions with reference answers, sources and checks. Keep reviewer/date records for internal and expert confirmation separately.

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

- **Actors / release**: Administrator and the team reviewer named in #346; procedure owners confirm domain facts when available. Release 1; automated content/model checks in Release 2.
- **Goal / trigger**: Check selected topics before launch and after relevant corrections.
- **Actions**:
  1. Maintain versioned anonymised questions, stable IDs, topics, sources and confirmed reference answers.
  2. Run the product pipeline, including abbreviation, FAQ, retrieval and tool paths.
  3. Apply deterministic assertions and an LLM judge where specified.
  4. Compare with the reviewed baseline/threshold and retain case outcomes, errors and dataset/model/content configuration.
- **Release 2 extension**: Automatic checks on each content/model change and promotion blocked by regression.
- **Acceptance**: Apply FR-8 and NFR-3/NFR-4. Record per-case results, including dependency errors, malformed judge output and exceeded budgets. Label offline integration and live-quality runs separately. Release 1 accepts a CLI report; dashboards must show its actual values.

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

## 6. Numbered functional requirements

Each requirement applies to the release listed below. UC references point to the scenarios in section 5.

### 6.1 FR-1: Onboarding and grounded answers

- **Release / use-cases**: Release 1, UC-1; historical-score comparison and an agreed nsu.ru widget in Release 2.
- **Requirement**: Telegram/MAX support `/start`, questions and the shared abbreviation → FAQ → retrieval/tool answer path. Use current sources, explain programme differences and leave the choice to the applicant. When evidence is missing or expired, explain the gap and provide a confirmed contact where available. Release 2 adds historical-score comparison with year, programme and missing-data clarification.
- **Verification**: In each released channel check onboarding, supported/unsupported questions, missing or expired sources/routes, ambiguous scores and dependency failures. Fabricated facts, routes, unapproved predictions and programme recommendations fail the check.

### 6.2 FR-2: Curated FAQ answers

- **Release / use-cases**: Release 1, UC-2.
- **Requirement**: A suitable semantic match returns a current confirmed FAQ answer. Weak or ambiguous matches continue to retrieval or an explanation of the missing information. A FAQ hit skips generation and the tool loop.
- **Verification**: Check exact and neighbouring meanings, expired answers and fallback. Inspect the provider trace: count embeddings under NFR-4 and verify that a hit makes no generation calls.

### 6.3 FR-3: Ranking subscriptions and notifications

- **Release / use-cases**: Release 3, UC-3.
- **Requirement**: Validate the 7-character applicant ID, keep subscriptions and pending notifications, compare source lists with the last successful snapshot and support unsubscribe. Preserve the last valid data during a source failure. Meet NFR-2's delivery limit.
- **Verification**: Check valid/missing IDs, changed/unchanged lists, source failure, retries and unsubscribe. Measure from a timestamped source update to notification delivery.

### 6.4 FR-4: Confirmed source collection and publication

- **Release / use-cases**: Release 1, UC-4; approval, immutable history and rollback in Release 2.
- **Requirement**: Staff record the source, confirmer, confirmation date and validity of procedural answers and contacts. An authorised administrator publishes a confirmed correction through the panel and checks its effect in Telegram/MAX. Retain the source and preserve the last valid version if indexing fails. Release 2 follows SAD's full publication lifecycle.
- **Verification**: Follow one correction from confirmation to answers in both messengers. Check missing confirmation, expiry and failed indexing; in Release 2 check approval, history and restoration of a valid previous revision.

### 6.5 FR-5: Shared content and policy maintenance

- **Release / use-cases**: Release 1, UC-5; content-only editing, policy versions and rollback in Release 2.
- **Requirement**: Authorised staff edit FAQ, abbreviations, sources and routes in the panel. Keep each policy's source and approval status. Every bot/API process must load the published changes, including after restart.
- **Verification**: Compare serving revisions and answers across processes after update/restart. Check denied edits and exclusion of expired/unconfirmed records. Exercise SAD's publication and recovery procedure for the release being accepted.

### 6.6 FR-6: Reviewed document and URL ingestion

- **Release / use-cases**: Release 1 for selected topics, UC-6; extended workflow in Release 2.
- **Requirement**: Accept supported PDF/CSV files and URLs. Validate input, review extraction and provenance, and obtain confirmation before publication. Report parser/index failures and preserve usable confirmed content.
- **Verification**: Check valid, invalid and boundary inputs against the recorded file/URL limits. Reproduce parser/index failures and obtain an answer from an accepted source. Add parsers as required by the selected release topics.

### 6.7 FR-7: Feedback and measured usage

- **Release / use-cases**: Release 1, UC-7; dedicated queues, one-action feedback and expanded analytics in Release 2.
- **Requirement**: Staff can inspect authorised traces, unanswered/disputed questions and feedback with personal data minimised. Report unique users, question count, unanswered rate and feedback rate over a stated period. Release 1 requires more than one real public user and a staff content correction.
- **Verification**: Compare aggregates with anonymised source events. Record the period, timezone and user-counting key; exclude tests/service traffic and verify distinct real users. Divide unanswered questions by all eligible questions, and feedback entries by all delivered answers. Mark missing data as unavailable.

### 6.8 FR-8: Versioned quality checks and release evidence

- **Release / use-cases**: Release 1, UC-8; automated content/model checks in Release 2.
- **Requirement**: Keep anonymised reference questions with stable IDs, topics, sources and review records. Run the product pipeline and retain assertions, judge results and comparison with the baseline and NFR-3/NFR-4. Record dataset, application, content and provider/model versions. Under #346, team confirmation is labelled internal; later expert/procedure-owner confirmation gets a separate record.
- **Verification**: Inspect the dataset manifest and per-case report, reproduce the pass rate and reject incomplete runs. Run the release cases before launch and after relevant corrections. Label offline integration and live answer-quality results separately. Check automated promotion gates in Release 2.

The [reference-set plan](Эталонный-набор) defines the draft topic allocation,
campaign context, sources, team owner and temporary review register for #346.

### 6.9 FR-9: Staff authentication and role enforcement

- **Release / use-cases**: Release 1, UC-9; content-only editor in Release 2.
- **Requirement**: Authenticate active staff accounts, validate JWTs and enforce the role matrix on the server. Viewers have read-only access; Release 2 editors can change content only. Public messenger questions are available without staff credentials.
- **Verification**: Check valid/invalid credentials, expired tokens, deactivated accounts, denied mutations and session isolation under NFR-7.

### 6.10 FR-10: Controlled staff onboarding

- **Release / use-cases**: Release 1, UC-10.
- **Requirement**: Create the first superadministrator through controlled setup. Subsequent staff accounts require authorised, single-use invitations carrying an allowed role.
- **Verification**: Check invitation validity/expiry, role assignment, single use and concurrent reuse/bootstrap attempts. Failed attempts must leave no extra accounts.

## 7. Numbered non-functional requirements

The following targets are **drafts to be checked and refined by measurements**:
50 reviewed questions, 90% correct answers, at most 3 provider calls per question,
recovery within 4 hours and data loss of at most 24 hours. Keep actual results with each acceptance report.

### 7.1 NFR-1: Runtime and deployment constraints

- **Release**: Release 1; ranking scheduler in Release 3 and an agreed widget in Release 2.
- **Requirement**: Use Linux x86-64, Python >=3.12 (reviewed CI: 3.13), the backend stack in SAD and the Nuxt/TypeScript staff client. Frontend tools are pinned in `abitur-web/.mise.toml`: Node.js 24.18.1, Bun 1.4.4, Task 3.54.0 and Lefthook 2.2.2; `package.json` also pins Bun. Keep PostgreSQL/Redis internal, staff HTTP behind HTTPS and authorisation, and required outbound messenger/provider connections available.
- **Verification**: Inspect manifests, locks and network configuration. Run isolated startup and channel/panel smoke checks; record deployed versions and approved routes. Check the scheduler/widget when accepting their release.

### 7.2 NFR-2: Response and notification time

- **Release**: Release 1 for questions; Release 3 for ranking notifications.
- **Requirement**: Deliver a complete answer or an honest limitation within **30 seconds**, including queueing, retrieval, retries and delivery. Longer responses fail the check. Deliver ranking notifications within **1 hour** of the source-list update.
- **Verification**: Record reception/delivery timestamps for each messenger with a fixed request mix, concurrency and model configuration. Include FAQ, RAG/tools and failure paths. For notifications, inject timestamped updates and measure detection through delivery, including retries. Record launch-load and campaign-load results separately.

### 7.3 NFR-3: Reference-set readiness and answer quality

- **Release**: Release 1; repeat on the included topics for later releases.
- **Draft requirement**: Before launch, freeze a manifest of **50 unique reviewed questions**. At least **90% (45 of 50)** must pass every required check. Record each source, reviewer, review date and confirmation level; internal team review is allowed under #346. The 13 November requirements freeze records the target and remaining collection work.
- **Verification**: Check IDs, manifest size, sources and review records. Calculate `100 × passed cases / 50`. Count timeouts, dependency/judge errors and skipped cases as failures. An undersized or unreviewed dataset fails readiness. Fabricated facts/routes and programme-choice recommendations fail a separate safety check regardless of the percentage. Apply each case's assertions and judge rubric.
- **Evidence**: Retain the exact manifest/version, run mode and per-case results. #346 records the actual number collected and reviewed.

### 7.4 NFR-4: Request-wide model budget and accounting

- **Release**: Release 1 and later releases.
- **Draft requirement**: At most **3 model-provider calls per user question**. Count generation, tool-loop continuation, CRAG grading/reformulation, embeddings, classification, retries and asynchronous work caused by that question. Each provider request/retry counts once; a cache hit without a provider request counts zero. SQL/tool execution itself uses no model call.
- **Verification**: Count requests at provider boundaries and join them by request ID across processes. Check each FAQ, retrieval, tool, retry and failure case against the cap. Require complete telemetry before accepting the result. Apply the call cap and quality threshold independently.
- **Cost evidence**: Report provider/model, batch size, input/output/embedding tokens, quotas and configured execution limits. Report dataset judging, ingestion and indexing costs separately from interactive answers and include them in the total cost report. A numerical token cap still needs a separate decision.

### 7.5 NFR-5: Availability and failure inspection

- **Release**: Release 1; expanded monitoring/alerts in Release 2.
- **Requirement**: **99.0% availability per full calendar month for each messenger channel**. Count planned and unplanned downtime and record the timezone. Generic error replies, backend 5xx and responses exceeding NFR-2 are failures; a grounded refusal is a valid answer.
- **Verification**: Establish end-to-end channel probes and timestamped failure/recovery logs before launch. Record the probe schedule and configuration. Calculate `100 × (month duration − unavailable time) / month duration`. Missing monitoring intervals leave the monthly result unverified. Retain FR-7/FR-8 evidence and check safe limited operation during dependency failures.

### 7.6 NFR-6: Recovery and data-loss objectives

- **Release**: Release 1 for manual SQL/LightRAG restore; extended rebuild/rollback exercises in Release 2.
- **Draft requirement**: **RTO <=4 hours; RPO <=24 hours**. Restore authoritative SQL/content and matching LightRAG data. Before launch appoint an operator with backup/runbook access. Release 2 adds one-command rollback, at least two alert recipients and verified index rebuilding.
- **Verification**: In an isolated environment, create synthetic timestamped data, take a matching backup set and trigger a controlled failure. Measure RTO from failure through detection, operator response, restore and successful channel/content smoke checks. Measure RPO from failure to the newest consistent recovered data point. Verify SQL/index agreement, source validity and deletion/withdrawal rules. Keep backup timestamps and the recovery timeline. Check operator access; for Release 2 send a controlled alert to at least two named recipients and verify their runbook access.

### 7.7 NFR-7: Access, data protection and isolation

- **Release**: Release 1; content-only role and publication controls in Release 2.
- **Requirement**: Enforce FR-9/FR-10 on the server and isolate channel/user/session identities. Validate user/source inputs, tools, files and URLs; apply request limits and injection protection. Define collected fields, external-LLM transfers, access, retention, deletion and backup handling. Exclude credentials and minimise personal data in logs and reference cases.
- **Verification**: Use the role matrix and adversarial cases for tokens/invitations, session collisions, uploads, tools and untrusted text. Inspect data-handling rules and test deletion/restore in isolated fixtures, including derived indexes and backups. Cover all retained data, beyond chat reset/unsubscribe.

### 7.8 NFR-8: Maintainability, delivery and extension

- **Release**: Release 1; automatic deployment, expanded observability and full content workflow in Release 2.
- **Requirement**: Separate adapters, orchestration, retrieval, structured-data tools and content maintenance. Keep staff API/client contracts aligned and reuse answer/policy logic for an agreed widget. Extend the dataset for new topics/tools/channels. Release 1 uses repeatable manual deployment/recovery and basic inspection. Release 2 adds automatic promotion, content/model checks, alerts and one-command rollback. Retain real-use and staff-correction evidence; review emergency releases after the campaign for maintenance gaps.
- **Verification**: Review interfaces, layer dependencies and contract/regression checks. Follow a staff correction without a code release and walk through the release's delivery/recovery procedure. At each freeze record configuration, quality evidence and remaining work with owners and target dates.
