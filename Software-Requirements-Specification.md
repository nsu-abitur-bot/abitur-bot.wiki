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

**Release 1 scope and requirements freeze: 13 November 2026** (agreed with Marat). At this checkpoint record the included scope, FR/NFR, draft numerical criteria and verification methods, plus remaining work with responsible people and target dates. Code completion, launch and evidence of meeting the goals are separate milestones. After this freeze, new features are planned for Release 2; changes to the agreed scope require a separate decision.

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
- **Golden dataset** — versioned, anonymised real questions, reviewed reference answers and explicit checks. Record source, actual reviewer, date and confirmation level. Interim team review is labelled internal; expert/procedure-owner confirmation is recorded separately when obtained.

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

- **Actors / release**: Administrator and named team reviewers under the interim #346 policy; procedure owners confirm domain facts when available; Release 1. Automated content/model gates expand in Release 2.
- **Goal / trigger**: Check selected topics before launch and after relevant corrections.
- **Actions**:
  1. Maintain versioned anonymised questions, stable IDs, topics, sources and confirmed reference answers.
  2. Run the product pipeline, including abbreviation, FAQ, retrieval and tool paths.
  3. Apply deterministic assertions and an LLM judge where specified.
  4. Compare with the reviewed baseline/threshold and retain case outcomes, errors and dataset/model/content configuration.
- **Release 2 extension**: Automatic checks on each content/model change and promotion blocked by regression.
- **Acceptance**: Apply FR-8 and the draft targets in NFR-3/NFR-4. Record actual results; count dependency failures, malformed judge output and exceeded budgets as failures. Distinguish offline integration checks from controlled live-quality evaluation. A command-line report is sufficient for Release 1; dashboards must display actual report values when used.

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

Each requirement below is mandatory for its stated release. The linked use-cases specify the detailed actions and exceptions; their identifiers are retained.

### 6.1 FR-1: Onboarding and grounded answers

- **Release / use-cases**: Release 1, UC-1; historical-score comparison and the conditional nsu.ru widget extend it in Release 2.
- **Requirement**: Telegram/MAX provide onboarding, question input, abbreviation expansion and the shared FAQ/retrieval/tool answer path. Answer from applicable evidence; explain programme differences without choosing a programme for the applicant. On missing evidence or expired records, give an honest limitation and only a current confirmed contact route. Compare historical scores with year/context and clarifying questions in Release 2.
- **Verification**: Run onboarding, supported/unsupported questions, expired/missing routes, ambiguous scores and dependency-failure cases in the applicable release/channel. Reject fabricated facts/routes, unapproved predictions and programme-choice recommendations.

### 6.2 FR-2: Curated FAQ answers

- **Release / use-cases**: Release 1, UC-2.
- **Requirement**: Return the eligible confirmed FAQ answer on a suitable semantic match. Apply policy/validity checks; weak or ambiguous matches continue to retrieval or an honest limitation. A hit skips answer generation and the tool loop.
- **Verification**: Check correct/neighbouring meanings, expired entries, fallback and a provider-call trace showing no generation on a hit. Count embedding work under NFR-4.

### 6.3 FR-3: Ranking subscriptions and notifications

- **Release / use-cases**: Release 3, UC-3.
- **Requirement**: Validate the 7-character applicant ID, maintain subscriptions and durable pending notifications, compare with the last successful source snapshot and support unsubscribe. Preserve valid data on source failure. Meet the notification interval in NFR-2.
- **Verification**: Exercise valid/missing IDs, unchanged/changed lists, retry, source failure and unsubscribe; measure from the controlled source update to delivery.

### 6.4 FR-4: Confirmed source collection and publication

- **Release / use-cases**: Release 1, UC-4; extended approval/history/rollback in Release 2.
- **Requirement**: Staff collect procedural answers and routes with source, confirmer, dates and validity. An authorised administrator publishes a confirmed correction through the panel without a code release and verifies the result in both messengers. Retain authoritative sources; preserve the last valid version on a failed update. Release 2 adds immutable source revisions and the full publication lifecycle in SAD.
- **Verification**: Follow a correction from confirmation to the changed answer in Telegram/MAX. Check missing confirmation, expiry and failed indexing; in Release 2 also exercise approval, history and restoration of a still-valid revision.

### 6.5 FR-5: Shared content and policy maintenance

- **Release / use-cases**: Release 1, UC-5; content-only editing and versioned policy/history in Release 2.
- **Requirement**: Authorised staff maintain FAQ, abbreviations, knowledge and routing records through the panel. Record policy sources/statuses and propagate published changes to every serving bot/API process, including after restart. Release 2 adds policy-version audit and content rollback.
- **Verification**: Compare serving revisions and answers across processes after update/restart; reject unauthorised edits and expired/unconfirmed records. Verify the release-specific publication/recovery protocol described in SAD.

### 6.6 FR-6: Reviewed document and URL ingestion

- **Release / use-cases**: Release 1 for selected topics, UC-6; extended workflow in Release 2.
- **Requirement**: Accept supported PDF/CSV files and URLs, validate input, review extracted content/provenance and obtain required confirmation before ingestion. Report extraction/index failures with a recoverable state and preserve usable confirmed content.
- **Verification**: Use valid, invalid and boundary inputs against the recorded file/URL limits; exercise parser/index failure and an answer from the accepted source. Additional parsers are scoped to the topics of the corresponding release.

### 6.7 FR-7: Feedback and measured usage

- **Release / use-cases**: Release 1, UC-7; dedicated queues, one-action feedback and expanded analytics in Release 2.
- **Requirement**: Staff inspect authorised traces, unanswered/disputed questions and feedback with personal data minimised. Report unique users, question count, unanswered rate and feedback rate over explicit windows. Release 1 must demonstrate more than one real public user and a staff correction.
- **Verification**: Check permissions and aggregates against source events. Record the observation interval/timezone and user-counting key, exclude test/service traffic and verify distinct real pilot users using anonymised evidence. An unanswered-rate denominator is all eligible questions; a feedback-rate denominator is all delivered answers in that window. Missing observations are shown as unavailable.

### 6.8 FR-8: Versioned quality checks and release evidence

- **Release / use-cases**: Release 1, UC-8; automated content/model-change gates in Release 2.
- **Requirement**: Maintain anonymised, versioned reference cases with stable IDs, topics, sources and actual review metadata. Run the product pipeline, retain deterministic/judge results and compare with the baseline and NFR-3/NFR-4. Record dataset, application, content, provider/model configuration and included release scenarios. Apply the temporary team-review policy from #346; procedure-owner/expert confirmation is a distinct recorded level.
- **Verification**: Inspect the dataset manifest and report, reproduce the pass-rate calculation and fail incomplete/error runs. Confirm that a code/configuration/fixture-only offline check is distinguished from controlled live answer-quality evidence. Run the recorded cases before launch and after relevant corrections; check automatic promotion gates in Release 2.

The [reference-set plan](Эталонный-набор) defines the draft topic allocation,
campaign context, sources, team owner and temporary review register for #346.

### 6.9 FR-9: Staff authentication and role enforcement

- **Release / use-cases**: Release 1, UC-9; content editor in Release 2.
- **Requirement**: Authenticate active staff accounts, issue/validate JWTs and enforce permissions on server operations. Viewers have read-only authorised access; content editors in Release 2 have content-only permissions. Public messenger questions do not require staff credentials.
- **Verification**: Exercise successful/failed login, invalid/expired tokens, deactivated accounts and the role/action matrix, including denied mutations and cross-channel/session isolation under NFR-7.

### 6.10 FR-10: Controlled staff onboarding

- **Release / use-cases**: Release 1, UC-10.
- **Requirement**: Provision the first superadministrator under controlled setup and restrict subsequent staff registration to authorised one-time invitations carrying an allowed role.
- **Verification**: Check invitation validity/expiry, single use and concurrent reuse/initial-account attempts; confirm that unsuccessful attempts create no extra authorised accounts.

## 7. Numbered non-functional requirements

The 50-question/90% quality target, 3-call budget and 4-hour/24-hour recovery objectives below are **draft targets to be refined by measurements**. They are acceptance goals, not measured results. Preserve failed/incomplete measurements in the evidence rather than marking an unmeasured goal as achieved.

### 7.1 NFR-1: Runtime and deployment constraints

- **Release**: Release 1; ranking scheduler in Release 3 and a conditional website widget in Release 2.
- **Requirement**: Pin the selected runtime/dependencies for Linux x86-64 deployment: Python >=3.12 (reviewed CI: 3.13), Node.js 24 and pnpm 9.15.4 for the staff frontend. Retain the Python/FastAPI/SQLAlchemy/LightRAG and Nuxt/TypeScript stacks described in SAD. Keep PostgreSQL/Redis internal, protect staff HTTP access with HTTPS and controlled authorisation, and allow the required outbound messenger/provider connections.
- **Verification**: Inspect release manifests/locks and deployment/network configuration; run isolated startup and channel/staff-panel smoke checks. Record the exact deployed versions and approved routes. Evaluate scheduler and widget readiness only in their release scopes.

### 7.2 NFR-2: Response and notification time

- **Release**: Release 1 for questions; Release 3 for ranking notifications.
- **Requirement**: Deliver a complete public answer or honest limitation within **30 seconds** of receiving the question, including queueing, retrieval, retries and delivery. Over 30 seconds is a failure. Ranking notifications arrive within **1 hour** of the source-list update.
- **Verification**: Record reception/delivery timestamps for each messenger under a fixed, reported request mix/concurrency/model configuration, including FAQ, RAG/tool and failure paths. Check each request against the limit. For notifications, inject timestamped source changes and measure the entire detection-to-delivery interval, including retries. Record basic launch-load checks separately from campaign-load validation.

### 7.3 NFR-3: Reference-set readiness and answer quality

- **Release**: Release 1; repeat for later releases on their included topics.
- **Draft requirement**: At launch acceptance, the fixed release-quality manifest contains **50 unique reviewed questions** covering the selected topics. At least **90%** must pass all checks required for their case: **45 of 50**. Each case records source, actual reviewer, date and confirmation level; temporary team review is allowed under #346 and is labelled internal. Expert/owner confirmation is recorded only when obtained. The 13 November requirements freeze records this target and remaining collection work; it does not assert that the dataset is already complete.
- **Verification**: Verify manifest size/IDs, provenance and review metadata before running. Compute pass rate as 100 × passed cases / 50 on the fixed manifest. Timeouts, dependency/judge errors and skipped cases remain failures in that denominator; missing/unreviewed cases fail dataset readiness. Apply all required deterministic assertions and any declared judge rubric. A fabricated route/fact or a violation of the confirmed programme-choice rule fails the safety gate regardless of the overall percentage.
- **Evidence**: Keep per-case outcomes, the manifest/version and run mode. The numerical goal and a written plan do not establish that all questions have been collected or confirmed; #346 records the actual prepared/reviewed volume.

### 7.4 NFR-4: Request-wide model budget and accounting

- **Release**: Release 1 and subsequent releases.
- **Draft requirement**: A user question triggers at most **3 model-provider calls** across its full processing trace. Count generation, tool-loop continuation, CRAG grading/reformulation, embeddings, auxiliary classification and retries, including asynchronous work attributable to that question. A provider request counts once; a provider retry counts again, and a cache hit with no provider request counts zero. SQL/tool execution itself is not a model call.
- **Verification**: Instrument provider boundaries and correlate work by request ID across processes. Check the maximum count for each measured question, including FAQ, retrieval, tool, retry and failure cases. Incomplete instrumentation is an incomplete measurement, not proof that the limit passed. The 90% quality threshold does not relax this independent per-request gate.
- **Cost evidence**: Report provider/model, batch sizes and actual input/output/embedding tokens by operation against the recorded provider quotas and configured execution limits. No unsupported universal token average is assumed. Dataset judging, ingestion and index-building are separately labelled workloads; their cost must not be hidden in interactive-answer totals or omitted from the overall cost report.

### 7.5 NFR-5: Availability and failure inspection

- **Release**: Release 1; expanded monitoring/alerting in Release 2.
- **Requirement**: Target **99.0% availability per calendar month for each public messenger channel**. Count planned and unplanned unavailability and record the observation timezone. Generic error replies, backend 5xx and responses beyond NFR-2 count as failed service; a grounded refusal is valid behaviour.
- **Verification**: Before launch establish a repeatable channel probe and timestamped failure/recovery records; record the probe schedule and collection configuration with the report. Compute each channel's availability as 100 × (observed interval − unavailable interval) / observed interval over the whole calendar month. Missing monitoring intervals are unverified and prevent claiming the monthly target. Pilot-window or API-health-only results do not establish a full-month end-to-end channel result. Retain quality/usage evidence from FR-7/FR-8 and exercise safe limited operation when dependencies fail.

### 7.6 NFR-6: Recovery and data-loss objectives

- **Release**: Release 1 for SQL/LightRAG backup restoration and manual recovery; extended rebuild/rollback exercises in Release 2.
- **Draft requirement**: Recovery time objective **RTO <=4 hours**; recovery point objective **RPO <=24 hours**. Recover both authoritative content/SQL and the matching LightRAG data needed by the accepted release. Appoint a responsible operator with access to the runbook and backups before launch. Release 2 adds one-command rollback, at least two alert recipients and verified index rebuilding.
- **Verification**: In an isolated environment, use synthetic timestamped writes, a controlled failure and a matching backup set. Measure RTO from the recorded service failure to successful channel/content smoke checks, including detection, operator action, restore and validation. Measure RPO from failure time to the newest consistent recoverable data point. Check SQL/index agreement, source validity and deletion/withdrawal rules before resuming answers; keep backup timestamps, the recovery timeline and results. Check the appointed operator's recovery access; for Release 2 verify that at least two named recipients receive a controlled alert and can use the runbook. This specification does not perform a production restore.

### 7.7 NFR-7: Access, data protection and isolation

- **Release**: Release 1, extended with the content-only role and publication controls in Release 2.
- **Requirement**: Enforce FR-9/FR-10 server-side and isolate channel/user/session identities. Validate user/source inputs, tool arguments and file/URL limits; apply request limits and protect against prompt/source injection. Define collected fields, external-LLM transfers, authorised access, retention/deletion and backup handling for identifiers, histories, feedback and datasets. Keep credentials out of source, public content and logs; minimise personal data in traces and reference cases.
- **Verification**: Use the role matrix and adversarial/boundary cases for token/invitation misuse, session collisions, uploads, tools and untrusted source text. Inspect the release data-handling rules and verify deletion/restoration in isolated fixtures, including derived indexes and backups. Chat reset/unsubscribe alone does not establish complete data deletion.

### 7.8 NFR-8: Maintainability, delivery and extension

- **Release**: Release 1; automated deployment, expanded observability and full content workflow in Release 2.
- **Requirement**: Separate messenger/provider adapters, answer orchestration, retrieval, structured-data tools and content maintenance. Reuse the answer/policy logic for any agreed nsu.ru widget. Keep API contracts and the staff client consistent and extend the dataset when adding topics/tools/channels. Release 1 has repeatable manual deployment/recovery and basic inspection; Release 2 adds automatic promotion, content/model gates, alerting and one-command rollback. Preserve real-use and staff-correction evidence; assess emergency releases caused by gaps in ordinary content/routing/configuration maintenance after the campaign.
- **Verification**: Review interfaces/layer dependencies, applicable contract/regression checks and a staff correction without a code release. Walk through the release-specific delivery/recovery procedure; keep configuration and quality evidence with each freeze. Record the remaining implementation work with responsible people and target dates rather than treating this requirements freeze as proof that development is finished.
