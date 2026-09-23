# Vision

## Project Topic and Description

A consultant for NSU applicants and first-year students, available in Telegram, MAX and on the web, with an administration panel for the people who maintain its content.

The bot answers questions about admission and about what happens right after it — enrolment paperwork, dormitory check-in, how classes are organised. It also lets an applicant track their position in the admission ranking lists. The administration panel is how the knowledge base, the FAQ, abbreviation expansions and answer policy are kept correct — by university staff, not only by the development team.

## What Problem Are We Solving?

Entering a university is a stressful stage, and the information an applicant needs is not in one place. That much was clear from the start. What we learned by working the admissions consultation phone line in summer 2026 is more specific, and it changes the problem statement.

**In the calls we handled in summer 2026, roughly half of the questions had no answer on the NSU website.** Not "hard to find" — absent from that public source. Where to go first when checking into the dormitory, what to bring from the military registration office, how to sign a tuition contract, whether there is someone in the study group to contact when you fall ill. This knowledge is often missing from public sources and known primarily to the staff who perform these procedures. No amount of improving search over the website will surface it; it has to be collected from the people responsible, confirmed and written down.

The second finding: **passing scores are almost never the reason someone calls.** They are looked up on the website. What people ask instead is personal — "I have this many points, where do I get in?" That is a different question, and answering it requires computing against structured data rather than retrieving a document.

Third: tracking one's position in the ranking lists is a routine chore. The applicant opens the website several times a day, finds the page, enters their identifier and checks whether anything moved. It raises anxiety and adds nothing.

And for the people maintaining the product: keeping answers correct must not require a developer. Every correction that goes through a pull request is a correction that waits.

## What Scenario Is Proposed to Solve the Problem

### Answering a question

The answer is assembled in layers, cheapest first:

1. A curated exact answer from the FAQ, if the question is one of the frequent ones.
2. Retrieval over the knowledge base (RAG) for everything documented.
3. Generation by a language model with access to structured data through tools — for example, passing scores are read from the database, not invented.

If none of the layers has grounds for an answer, the bot says so. It offers a route to a responsible department only when that route has been confirmed and is current; otherwise it explicitly says that it does not know whom to contact. An invented route is more dangerous than an invented fact, because nobody can check it against a document.

### Personal questions about chances

The bot has a structural advantage here over both the website and a human consultant: it can compare an applicant's score against previous years' passing scores across all programmes instantly. The feature shows historical passing scores and the gap between them and the applicant's score, without predicting the outcome. Qualitative estimates such as "high" or "low" chances require separately agreed wording and criteria from the admissions office before they can be offered. Paid enrolment may be shown as an available option where the data supports it; it is not a mandatory recommendation triggered by a score threshold.

### Tracking position in the ranking list

The applicant gives their identifier once and receives notifications when their position changes. No repeated visits to the website.

### Maintaining content

University staff — not only the development team — edit answers through the administration panel: drafts, approval, publication and version history. For each procedure, the team identifies its owner, obtains an answer, records its source, the person and date of confirmation, and its validity period. The same fields are kept for routing records: topic, responsible department or role, contact channel, source, confirmation and expiry. An expired record cannot be used as confirmed until it is checked again. Automatic extraction may fill empty records and propose changes for review, but never overwrites a record a human has confirmed. Published records update the retrieval index; previous versions can be restored.

## Answer Policy

Some questions require not a correct fact but a correct way of answering, and this is a product requirement rather than a matter of tone.

The admissions office asked explicitly that consultants **not recommend** which programme to choose — only describe how the options differ. This is the confirmed rule. The same restraint applies to the bot, more strictly: it speaks on behalf of the university, to thousands of people, verbatim, and its answer can be screenshotted and forwarded.

Other rules have a different status. Showing historical scores without predicting admission reflects the practice observed on the consultation line and is the conservative product proposal until the admissions office confirms exact wording. Mentioning paid enrolment when appropriate is also a proposed response pattern, not an approved mandatory assertion. Each rule in the content platform must state whether it is **confirmed**, **observed practice** or **proposed**, with its source, confirmer and date where applicable. Only confirmed rules become mandatory answer checks. Anything outside what has been confirmed is answered with grounded facts or an honest statement of uncertainty; a hand-off is offered only through a confirmed route.

## What Is the Expected Result of the Project?

The previous year produced a working system that never reached a single real user. So the result is not stated as a list of features this time.

**The result is a product people use.** Concretely: it works publicly with live users well before the admission campaign, on topics that matter year-round; content is corrected by university staff without a release; answer quality is measured automatically on every change rather than reviewed by hand; and by the time the campaign starts, the system has been running for months instead of debuting.

## Key Features

1. Answering questions about admission and about the first weeks that follow, in Telegram, MAX and on the web.
2. Procedural knowledge missing from public sources — collected and confirmed with the staff who own each procedure.
3. Personal comparison of an applicant's scores against previous years' passing scores.
4. Notifications about changes in position in the ranking lists.
5. A content platform where university staff maintain answers themselves, with provenance and approval.
6. Automatic evaluation of answer quality, and guardrails that make the bot decline and route rather than improvise.
